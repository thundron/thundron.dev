---
layout: default
title: Papers
description: Technical papers and preprints on distributed systems and peer-to-peer runtimes.
permalink: /papers/
---

# Papers

2026 Dec 17 - [**Tiny Logs, Disposable State: Live Failover for Interactive Peer-to-Peer Workloads**](/papers/tiny-logs-disposable-state/)

Lorenzo Alberto Maria Ambrosi · Preprint (8 pages)

Separating a tiny quorum-replicated transition log (9–26 B/tic in DoomSwarm; 4 B/token in swarm-inference) from 2,500× to 118,000× larger disposable execution state enables live failover across worker, gateway, and voter kills without a single coordinator or critical-path state migration. Evaluated under single-host Docker/`tc netem` emulation and across eight physical hosts on three continents over public HyperDHT.

[Web Paper (HTML)](/papers/tiny-logs-disposable-state/) · [PDF (8 pages)](/papers/tiny-logs-disposable-state.pdf) · [DoomSwarm Code](https://github.com/thundron/doom-distributed-rendering) · [swarm-inference Code](https://github.com/thundron/swarm-inference)
