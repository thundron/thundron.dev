---
layout: default
title: Papers
description: Technical papers and preprints on distributed systems and peer-to-peer runtimes.
permalink: /papers/
---

<header class="page-header">
  <h1>Papers</h1>
  <p class="page-subtitle">Technical papers and preprints on distributed systems and peer-to-peer runtimes.</p>
</header>

<article class="paper-entry">
  <p class="paper-entry-meta">Preprint &middot; December 2026 &middot; 10 pages</p>
  <h2 class="paper-entry-title">
    <a href="/papers/tiny-logs-disposable-state/">Tiny Logs, Disposable State: Designing Interactive Systems for Distributed Topologies</a>
  </h2>
  <p class="paper-entry-authors">Lorenzo Alberto Maria Ambrosi</p>
  <p class="paper-entry-summary">
    Separating a tiny quorum-replicated transition log (9&ndash;26 B/tic on DoomSwarm's loopback quorum controller, 256 B&ndash;6.1 KB of 4 B token IDs in <code>swarm-inference</code>) from 2,500&times; to 118,000&times; larger per-session disposable state keeps interactive workloads responsive and fault-tolerant across heterogeneous P2P topologies without a single coordinator or continuous state mirroring. We evaluate both systems under single-host Docker/<code>tc netem</code> emulation and across eight physical hosts on three continents over public HyperDHT.
  </p>
  <div class="entry-actions">
    <a class="btn btn-primary" href="/papers/tiny-logs-disposable-state/">Read Web Paper</a>
    <a class="btn" href="/papers/tiny-logs-disposable-state.pdf">Download PDF (10 pages)</a>
    <a class="btn" href="https://github.com/thundron/doom-distributed-rendering" target="_blank" rel="noopener">DoomSwarm Code</a>
    <a class="btn" href="https://github.com/thundron/swarm-inference" target="_blank" rel="noopener">swarm-inference Code</a>
  </div>
</article>
