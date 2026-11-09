---
title: gRPC Load Balancing with a Headless Service
description: How to spread gRPC traffic across Kubernetes pods using a headless Service, client-side round robin and connection recycling.
icon: lucide/network
---

# gRPC Load Balancing with a Headless Service

You scale a gRPC service out to several pods, but the extra pods barely help. One pod stays busy while the others sit idle, because a normal Kubernetes Service does not spread gRPC requests the way it appears to.

This guide documents the approach used here: add a headless Service next to the existing one, make the client balance per request, and make the server recycle its connections. The examples use NestJS with `@grpc/grpc-js`, Helm, Argo CD and Argo Rollouts blue-green. Claims about library behaviour apply to `@grpc/grpc-js`, so check the documentation if you use gRPC in another language.

---

## The Problem

gRPC runs over HTTP/2. HTTP/2 uses **multiplexing**, which means one long-lived TCP connection carries many requests at once.

A ClusterIP Service balances at layer 4, so it picks a pod once per **connection**, not per request. Each client opens a connection, lands on one pod, and sends everything there for the life of that connection. Adding replicas does not spread the existing traffic.

Two more details make this worse:

- `@grpc/grpc-js` defaults to the `pick_first` load balancing policy, which uses a single connection per channel.
- A ClusterIP name resolves to one virtual IP, so the client could not see the individual pods even if it wanted to balance.

This diagram shows the result. All requests share one connection, so they all reach one pod:

```text
Before: one virtual IP, one connection, one busy pod

gateway-api ── single HTTP/2 connection ──> orders-api (ClusterIP) ──> pod A   busy
                                                                       pod B   idle
                                                                       pod C   idle
```

---

## The Fix at a Glance

The fix has three parts. **All three are needed.** Any one of them alone does not balance traffic properly.

| Part | Where | What it does |
|---|---|---|
| Headless Service | Helm chart | DNS returns every ready pod IP instead of one virtual IP |
| `round_robin` policy | gRPC client | Opens a connection to each returned IP and rotates requests across them |
| Max connection age | gRPC server | Closes connections periodically so clients re-resolve DNS and find new pods |

With these in place, the client holds a connection to every pod and chooses one for each request:

```text
After: DNS returns every pod, the client balances per request

gateway-api ── connection ──> pod A
            ── connection ──> pod B     (resolved through orders-api-headless)
            ── connection ──> pod C
```

A local test shows the effect of the client policy. It used `@grpc/grpc-js` 1.14.3 against two servers behind one DNS name:

| Client policy | Calls | Distribution |
|---|---|---|
| `pick_first` (default) | 40 | 40 on one server, 0 on the other |
| `round_robin` | 40 | 20 and 20 |

With a short `grpc.max_connection_age_ms`, calls made after the connections were recycled still succeeded and stayed evenly split.

!!! info "What this test does not show"
    This was a local test. Per-pod traffic in a real cluster, latency and CPU changes were not measured. In a real cluster, the headless Services were created with `CLUSTER-IP: None` and populated EndpointSlices, and the existing ClusterIP Services stayed unchanged.

---

## Why Add a Second Service

Do not convert the existing Service to headless. There are three reasons:

- `spec.clusterIP` is immutable, so changing it means deleting and recreating the Service.
- Other things often depend on the virtual IP. The Tailscale Kubernetes operator's Ingress needs a real ClusterIP for its backend, and a tunnel such as cloudflared points at the ClusterIP Service for HTTP.
- A second Service limited to the gRPC port leaves HTTP, WebSocket, Ingress and the blue-green active and preview Services untouched. It also makes rollback trivial.

---

## The Setup

### Step 1: Add an Optional Template

Create `templates/service-headless.yaml` in the `app` chart of your `helm-charts` repository. The `app.*` names are the chart's standard helpers.

```yaml
{{- if .Values.headlessService.enabled }}
apiVersion: v1
kind: Service
metadata:
  name: {{ include "app.fullname" . }}-headless
  labels:
    {{- include "app.labels" . | nindent 4 }}
spec:
  type: ClusterIP
  clusterIP: None
  ports:
    {{- toYaml .Values.headlessService.ports | nindent 4 }}
  selector:
    {{- include "app.selectorLabels" . | nindent 4 }}
{{- end }}
```

`clusterIP: None` is what makes the Service headless. Reusing the selector labels means it targets the same pods as the main Service.

### Step 2: Default It to Off

Add this to the chart's `values.yaml`. Keeping it off means other apps using the chart do not change.

```yaml
headlessService:
  enabled: false
  ports: []
```

### Step 3: Turn It On for the gRPC Server

Add this to the values for `orders-api` only. It creates `orders-api-headless` and exposes just the gRPC port.

```yaml
headlessService:
  enabled: true
  ports:
    - name: grpc
      port: 50051
      protocol: TCP
      targetPort: 50051
```

`port` must equal the container port. Clients connect straight to pod IPs, so a Service port mapping is not applied.

### Step 4: Configure the Client

Add these options to the NestJS gRPC client in `gateway-api`. They switch the client to round robin and let it look up DNS more often.

```ts
channelOptions: {
  'grpc.service_config': JSON.stringify({
    loadBalancingConfig: [{ round_robin: {} }],
  }),
  'grpc.dns_min_time_between_resolutions_ms': 10000,
},
```

#### Client Options Breakdown

| Option | Effect |
|---|---|
| `loadBalancingConfig: round_robin` | Connects to every resolved address and rotates requests across them |
| `grpc.dns_min_time_between_resolutions_ms` | Lowers the minimum gap between DNS lookups from the default of 30 seconds to 10 seconds, so the client recovers faster |

This is harmless on a normal ClusterIP URL, which resolves to one address. That is why the code can ship before the URL changes.

### Step 5: Configure the Server

Add these options to the NestJS gRPC microservice in `orders-api`. They make the server retire each connection after a set age.

```ts
channelOptions: {
  'grpc.max_connection_age_ms': 300000,
  'grpc.max_connection_age_grace_ms': 90000,
},
```

#### Server Options Breakdown

| Option | Effect |
|---|---|
| `grpc.max_connection_age_ms` | Asks clients to reconnect after 5 minutes, with a random jitter of plus or minus 10% so they do not all reconnect at once |
| `grpc.max_connection_age_grace_ms` | Gives in-flight requests 90 seconds to finish before the connection is forced closed |

`grpc-js` does not poll DNS on a timer. It re-resolves when a connection drops, so without this setting a client may never discover a new pod. Based on these settings, a new pod can take up to about 5.5 minutes to receive traffic from an existing client. That figure is an upper estimate worked out from the settings, not a measurement.

The grace period must be longer than your slowest RPC. In this setup the slowest call could take about 60 seconds (a 30-second upstream timeout, then a token refresh and retry), so 90 seconds leaves headroom. Raise it if your timeouts go up.

### Step 6: Point Clients at the Headless Name

Only the client's setting changes. The server keeps its bind address, such as `0.0.0.0:50051`. This value gives `gateway-api` the headless DNS name, so it can resolve every pod:

```yaml
ORDERS_GRPC_URL: "orders-api-headless.dev.svc.cluster.local:50051"
```

---

## Testing a Chart Branch Before Merging

Argo CD's `targetRevision` accepts a tag, a branch or a commit SHA. If an ApplicationSet feeds the chart version from a per-app `config.json`, you can point one app at the unmerged chart branch:

```json
{
  "name": "orders-api",
  "namespace": "dev",
  "chart": "app",
  "chartVersion": "feat/grpc-headless-service"
}
```

Keep these points in mind while the app tracks a branch:

- The ApplicationSet reads `config.json` and `values.yaml` from the GitOps repository's tracked branch, so this change itself must land there. Limit it to one non-production app.
- Any new push to the chart branch goes live automatically. Use the commit SHA to freeze it.
- Before deleting the branch, merge, tag, and point the app at the tag. Otherwise the app stops rendering.
- Run at least two replicas during the test, or DNS has only one IP to return.

Check the render before committing. This command renders only the new template and pipes it to the API server. `--dry-run=server` validates against the API server without creating anything.

```bash
helm template orders-api ./app -n dev \
  -f <path-to>/values.yaml \
  -s templates/service-headless.yaml \
  | kubectl apply -n dev --dry-run=server -f -
```

---

## Rolling It Out

The order matters, because each step is safe only if the one before it is done.

1. Merge and tag the chart. The tag has to exist before any app references it.
2. Ship the client and server code to every environment. It changes nothing while clients still use the ClusterIP URL.
3. Enable the headless Service for the server app in the first environment, and confirm it exists with endpoints.
4. Change the client URL and restart the clients. Environment values from a ConfigMap (`envFrom`) do not reach running pods.
5. Verify, then repeat one environment at a time, with `prod` last.

For step 4, this command restarts the clients when they are managed by Argo Rollouts:

```bash
kubectl argo rollouts restart gateway-api -n dev
```

Bumping a shared chart version is its own risk. Render each app against the new chart version first, because values written for an older chart can fail to render or silently stop applying. In a setup I worked on, a template's values format changed between chart versions. One app failed with a nil pointer on an older tag, and on newer tags the old Ingress values would have been ignored and the Ingress pruned.

---

## Verification

### Confirm the Service

These commands show both Services and the endpoints behind the new one:

```bash
kubectl -n dev get svc orders-api orders-api-headless
kubectl -n dev get endpointslices -l kubernetes.io/service-name=orders-api-headless
```

`CLUSTER-IP` should be `None` for the headless Service, and the original should keep its IP.

### Check DNS and the Port

This starts a temporary pod that looks up the headless name and tests the gRPC port from inside the cluster:

```bash
kubectl -n dev run dnscheck --rm -it --restart=Never --image=busybox:1.36 -- sh -c \
  'nslookup orders-api-headless.dev.svc.cluster.local; nc -zv -w 3 orders-api-headless.dev.svc.cluster.local 50051'
```

You should see one IP per ready pod.

### Make a Real gRPC Call to Every Pod

Save this as `grpc-check.js` on your machine. It resolves the headless name, then calls each pod IP directly and reports the result. Pick a cheap read-only method for the placeholders.

```js
const grpc = require("@grpc/grpc-js");
const loader = require("@grpc/proto-loader");
const dns = require("dns").promises;

// Replace these with a cheap, read-only method from your own protos
const PROTO = "<path/to/service.proto>";
const PACKAGE = "<package>";
const SERVICE = "<Service>";
const METHOD = "<Method>";
const REQUEST = {};

const [host, port] = process.argv[1].split(":");
const pkg = grpc.loadPackageDefinition(loader.loadSync(PROTO))[PACKAGE];
const Client = pkg[SERVICE];

(async () => {
  const found = await dns.lookup(host, { all: true, family: 4 });
  const ips = [...new Set(found.map((a) => a.address))];
  console.log("resolved:", ips.join(", "));

  let failed = 0;
  for (const ip of ips) {
    await new Promise((done) => {
      const client = new Client(`${ip}:${port}`, grpc.credentials.createInsecure());
      client[METHOD](REQUEST, { deadline: Date.now() + 5000 }, (err) => {
        if (err) failed++;
        console.log(ip, err ? `FAILED: ${err.message}` : "OK");
        client.close();
        done();
      });
    });
  }
  process.exit(failed ? 1 : 0);
})();
```

The script runs inside a client pod, because that image already has `@grpc/grpc-js` and the proto files. That also avoids needing `grpcurl`, which would need the protos when server reflection is off. These commands find a `gateway-api` pod and run your local script there:

```bash
POD=$(kubectl -n dev get pods -l app.kubernetes.io/instance=gateway-api -o name | head -1)

kubectl -n dev exec "$POD" -- node -e "$(cat grpc-check.js)" \
  orders-api-headless.dev.svc.cluster.local:50051
```

The output should look something like this:

```text
resolved: 10.x.x.1, 10.x.x.2
10.x.x.1 OK
10.x.x.2 OK
```

The exit code is 0 only when every pod answers. If the method returns an application-level error, the transport still worked. Only gRPC status errors count as a failure.

!!! info "This script does not prove balancing"
    The script **calls each pod directly**. It proves the Service, DNS and gRPC work on each pod, but it does not prove that traffic is balanced. To confirm balancing, generate normal traffic and compare requests or CPU per pod.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Only one IP resolved | One replica, or the other pods are not ready | Check the replica count and readiness |
| `14 UNAVAILABLE` on a pod | The pod is not reachable on the gRPC port | Check the container port, and that the server binds to `0.0.0.0` |
| `4 DEADLINE_EXCEEDED` | No reply within the deadline | Check pod load and any NetworkPolicy |
| `ENOTFOUND` | The Service name does not resolve | Check the sync status, namespace and spelling |
| Traffic still lands on one pod | Client lacks `round_robin`, or still uses the ClusterIP URL | Check the running image, and restart clients after URL changes |
| New pods get no traffic | No max connection age on the server | Add it, and wait one connection age |
| URL change has no effect | Clients were not restarted, or a Secret sets the same variable | Restart, and check for an override. With `envFrom`, a later source wins |
| App fails to render after a chart bump | Values format changed between chart versions | Render against the new chart and migrate the values |

---

## Things to Watch Out For

!!! warning "Mixed versions during blue-green deploys"
    Argo Rollouts pins only its active and preview Services to one version. A headless Service you added yourself matches pods from both ReplicaSets, so it can include new pods before promotion and old pods until scale-down, which defaults to 30 seconds. This matters when a deploy changes protos in a way that is not backward compatible, so keep proto changes backward compatible.

!!! warning "The grace period must outlast the slowest RPC"
    If it does not, long calls are cut off when the connection is recycled.

- **Do not `kubectl apply` the Service by hand as a shortcut.** It carries the app's instance label, so Argo CD may treat it as its own and prune it, depending on the resource tracking method.
- **Restart the clients** after a URL change.
- **Only ready pods appear in DNS.** That is the default, because `publishNotReadyAddresses` is false, so a good readiness probe matters.
- **Commit any temporary replica increase in Git.** With self-heal on, a manual scale gets reverted.

---

## When You Don't Need This

- **The server has only one or two replicas, or low gRPC traffic.** In this setup a secondary gRPC service got very little traffic and had few replicas, so it was deliberately left alone.
- **Clients are short-lived jobs.** Each run makes new connections, so a ClusterIP already spreads them reasonably.
- **You already run a service mesh or layer 7 proxy** that balances HTTP/2 per request, such as Linkerd, Istio or Envoy. That moves the logic out of the app. It is an alternative that was not tried here.

---

## Rolling Back

Set the client URL back to the ClusterIP name and restart the clients. The headless Service can stay in place, because nothing else depends on it. The client and server options are safe to leave too.
