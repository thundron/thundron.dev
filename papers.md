---
layout: default
title: Papers
description: Technical papers and preprints on distributed systems and peer-to-peer runtimes.
permalink: /papers/
---

# Papers

2026 Dec 17 - [**Tiny Logs, Disposable State: Designing Interactive Systems for Distributed Topologies**](/papers/tiny-logs-disposable-state/)

Lorenzo Alberto Maria Ambrosi · Preprint (9 pages)

Separating a tiny quorum-replicated transition log (9–26 B/tic in DoomSwarm; 256 B–6.1 KB of 4 B token IDs in swarm-inference) from 2,500× to 118,000× larger disposable runtime state keeps interactive workloads responsive and fault-tolerant across heterogeneous P2P topologies without a single coordinator or continuous state mirroring. We evaluate both systems under single-host Docker/`tc netem` emulation and across eight physical hosts on three continents over public HyperDHT.

[Web Paper (HTML)](/papers/tiny-logs-disposable-state/) · [PDF (9 pages)](/papers/tiny-logs-disposable-state.pdf) · [DoomSwarm Code](https://github.com/thundron/doom-distributed-rendering) · [swarm-inference Code](https://github.com/thundron/swarm-inference)
