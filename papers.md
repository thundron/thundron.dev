---
layout: default
title: Papers
description: Preprints and technical write-ups on distributed systems, peer-to-peer runtimes, and low-level engineering.
permalink: /papers/
---

# Papers

2026 Dec 17 - [**Tiny Logs, Disposable State: Live Failover for Interactive Peer-to-Peer Workloads**](/papers/tiny-logs-disposable-state/)

How two unrelated side projects (35 Hz remote Freedoom rendering in **DoomSwarm** and P2P LLM serving in **swarm-inference**) ended up with the same failover design: replicate a 4–26 byte transition log across a quorum, treat framebuffers and KV caches as disposable, and keep clients out of server roles. I benchmarked both in single-host Docker/`tc netem` sweeps and across eight physical hosts on three continents over public HyperDHT.

[PDF (8 pages)](/papers/tiny-logs-disposable-state.pdf) · [Summary & BibTeX](/papers/tiny-logs-disposable-state/) · [DoomSwarm Repo](https://github.com/thundron/doom-distributed-rendering) · [swarm-inference Repo](https://github.com/thundron/swarm-inference)
