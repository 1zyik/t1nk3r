---
title: Kubernetes
description: Practical guides for running and operating workloads on Kubernetes.
icon: lucide/ship-wheel
---

# Kubernetes

Kubernetes gives you a common way to deploy, connect and scale workloads. The defaults get you a long way, but some behaviour only makes sense once you look at what happens underneath.

This section is my notebook for those details, written as guides you can follow and adapt.

## What to Expect

*   **Guides**: Step-by-step patterns that explain the reason behind each change. The first one is [gRPC Load Balancing with a Headless Service](Guides/000-grpc-headless-load-balancing.md).

## The Philosophy

> "A Service tells traffic where it can go, not how evenly it will get there."

Knowing what each layer actually does makes a cluster easier to reason about. This section is about learning those layers one problem at a time.
