---
title: Fixing dnf Build-ID Conflicts Between Electron Apps
description: Why Slack and MongoDB Compass (or any two Electron apps) break dnf update with /usr/lib/.build-id file conflicts, and how to fix it.
---

# Fixing dnf `.build-id` Conflicts Between Electron Apps

On Fedora/RHEL, `sudo dnf update` can fail on a Slack update with an error like this:

```text
Running transaction
Transaction failed: Rpm transaction failed.
  - file /usr/lib/.build-id/5a/ef5d30ad9a3afbbdcbd827cce51fbd3b1321c0 from install of
    slack-4.53.292-0.1.el8.x86_64 conflicts with file from package mongodb-compass-1.53.3-1.el8.x86_64
  - file /usr/lib/.build-id/8a/59b10e83a70ed4fbd5e965ee9c8e2188207348 from install of ...
```

Running `dnf update` again won't fix it. It fails the same way every time.

## TL;DR

```bash
dnf download slack                                  # grab the new rpm into the current dir
sudo rpm -Uvh --replacefiles slack-*.x86_64.rpm     # install it, letting it take the shared symlinks
rm slack-*.x86_64.rpm
sudo dnf update                                     # everything else now goes through
```

## Why It Happens

* Slack and MongoDB Compass are both **Electron apps**. Each one bundles its own copy of Electron and Chromium (`libffmpeg.so`, `chrome_crashpad_handler`, `libEGL.so` and so on).
* When an RPM is built, every ELF binary gets a symlink under `/usr/lib/.build-id/<xx>/<hash>`. The hash comes from the binary's contents. Debuggers use these links to find symbols.
* When both apps ship the **exact same Electron binary**, they produce the **same build-id path**. RPM won't let two packages own one file, so the transaction is rejected.
* `dnf` has no option to override file conflicts. Only `rpm --replacefiles` does.

!!! note "Is `--replacefiles` safe here?"
    Yes. The conflicting files are only debug **symlinks**, not the apps themselves, and both packages expect them to point at an identical binary. Neither app reads them at runtime. The worst case is that `gdb` resolves symbols from the other app's copy of the same binary.

## Fix Options

=== "Override the conflict (recommended)"

    ```bash
    dnf download slack
    sudo rpm -Uvh --replacefiles slack-*.x86_64.rpm
    rm slack-*.x86_64.rpm
    sudo dnf update
    ```

    If dnf already downloaded the package during the failed run, you can install it straight from the cache:

    ```bash
    sudo rpm -Uvh --replacefiles $(sudo find /var/cache/libdnf5 -name 'slack-*.rpm' | sort -V | tail -1)
    ```

=== "Skip it for now"

    ```bash
    sudo dnf update --exclude=slack
    ```

    Everything else gets updated. Slack stays on the old version until you deal with it.

=== "Remove one of the apps"

    ```bash
    sudo dnf remove mongodb-compass   # or whichever one you don't need
    sudo dnf update
    ```

## It Will Come Back

The conflict can return whenever **either** app ships an Electron bump that the other one also has. A future Compass update can fail against Slack in the same way. The fix is the same: run `rpm --replacefiles` on whichever package is failing.

To make that a one-liner, add this to `~/.bashrc`:

```bash
# Upgrade a package with rpm --replacefiles when dnf trips on a file conflict.
# Usage: dnf-force-upgrade slack
dnf-force-upgrade() {
    local pkg="$1" tmp
    [ -z "$pkg" ] && { echo "usage: dnf-force-upgrade <package>"; return 1; }
    tmp=$(mktemp -d) || return 1
    ( cd "$tmp" && dnf download "$pkg" && sudo rpm -Uvh --replacefiles ./*.rpm )
    rm -rf "$tmp"
}
```

After that, the full recovery is:

```bash
dnf-force-upgrade slack && sudo dnf update
```

## Spotting It Quickly

* The conflicting path always starts with `/usr/lib/.build-id/`.
* Both packages are Electron apps. Common culprits are Slack, MongoDB Compass, VS Code, Discord, Postman and Obsidian.

If a conflict is on a **real file**, such as something in `/usr/bin` or `/etc`, don't use `--replacefiles` blindly. That's a genuine packaging clash and needs a closer look.

## Side Note: "Skipped OpenPGP checks"

```text
Warning: skipped OpenPGP checks for 1 package from repository: slack
```

This warning is unrelated to the conflict. It means the Slack repo isn't verifying package signatures, usually because of `gpgcheck=0` in `/etc/yum.repos.d/slack*.repo` or a missing signing key. To check it:

```bash
grep -H gpg /etc/yum.repos.d/slack*.repo
```
