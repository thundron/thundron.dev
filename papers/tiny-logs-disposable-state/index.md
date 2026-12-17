---
layout: default
title: "Tiny Logs, Disposable State: Live Failover for Interactive Peer-to-Peer Workloads"
description: "Preprint on replicating tiny epoch-fenced transition logs while treating framebuffers and GPU KV caches as disposable state across P2P nodes."
citation_title: "Tiny Logs, Disposable State: Live Failover for Interactive Peer-to-Peer Workloads"
citation_author: "Ambrosi, Lorenzo Alberto Maria"
citation_date: "2026/12/17"
citation_online_date: "2026/12/17"
citation_pdf_url: "https://thundron.dev/papers/tiny-logs-disposable-state.pdf"
---

# Tiny Logs, Disposable State: Live Failover for Interactive Peer-to-Peer Workloads

<p class="paper-meta">
  <strong>Lorenzo Alberto Maria Ambrosi</strong> (<a href="mailto:la@thundron.dev">la@thundron.dev</a>)<br>
  Independent Researcher &middot; December 17, 2026 &middot; Preprint (8 pages, Distributed Systems &amp; Networking)
</p>

<div class="paper-actions">
  <a class="paper-btn paper-btn-primary" href="/papers/tiny-logs-disposable-state.pdf">PDF (8 pages)</a>
  <a class="paper-btn" href="https://github.com/thundron/doom-distributed-rendering" target="_blank">DoomSwarm Repo</a>
  <a class="paper-btn" href="https://github.com/thundron/swarm-inference" target="_blank">swarm-inference Repo</a>
  <a class="paper-btn" href="#citation">BibTeX</a>
</div>

I didn't set out to write a paper. I built two unrelated peer-to-peer experiments: **DoomSwarm** (splitting 35 Hz Freedoom rendering across remote workers over public HyperDHT) and **swarm-inference** (running distributed LLM inference with live failover). They share zero code and do very different work, yet both ran into the same failures: straggler stalls, multi-second cold recovery, coordinator single points of failure, and clients that shouldn't have to act as servers.

Both converged on the same split. The authoritative transition log is tiny (9–26 B/tic in DoomSwarm; 256 B–6.1 KB of committed token IDs at 4 B/token in swarm-inference), while derived runtime state is 2,500× to 118,000× larger (64.8 KB frames and 30–565 MB active KV caches). The design comes down to four rules:

1. **Tiny authoritative log (I1):** Replicate only the small ordered transition log across a 3-voter epoch-fenced quorum. Nothing is acknowledged externally until it commits under the active epoch.
2. **Checked disposable state (I2):** Treat framebuffers and GPU KV caches purely as accelerators. Pre-stage them on warm spares when possible, check strict runtime and digest envelopes before trusting them, and drop them on any mismatch or crash to fall back to replaying the log.
3. **Serving vs. protected admission (I3):** Resuming output takes fractions of a second, while warming a replacement spare takes seconds. Track active serving separately from spare protection so admission control doesn't over-commit replay capacity under churn.
4. **Client isolation and edge work (I4):** Clients bind no listening sockets and never take on worker roles. Local compute (like WebGL2 FSR 3-style upscaling and optical flow) absorbs lower wire resolution or jitter.

<figure class="paper-figure">
  <img src="/papers/assets/doom_wan_recovery.gif" alt="DoomSwarm live WAN recovery from Mac arm64 plus GCP South Carolina x86_64 to a Frankfurt warm spare over public HyperDHT">
  <figcaption class="paper-figcaption">
    Live 90-tic WAN capture over public HyperDHT with no open inbound ports. A single 320×200 Freedoom frame is split at <code>x = 160</code> between an Apple M4 Max in Europe (<code>arm64</code>) and a GCP VM in South Carolina (<code>x86_64</code>). At tic 46, the right tile cuts over mid-muzzle-flash to a Frankfurt warm spare (~118 ms &rarr; ~22 ms) with zero restart and an exact SHA-256 frame match against a local reference.
  </figcaption>
</figure>

## Headline Results

### Single-Host Emulation (Native Binaries + Docker / `tc netem`)

| System | Scenario | Result |
| --- | --- | --- |
| DoomSwarm | 35 Hz cross-region live warm-spare switch | Median latency **104.7 → 4.4 ms** (23.6×); on-time 0/60 → 60/60, 120/120 exact matches |
| DoomSwarm | 3-voter `SIGKILL` (controller + worker + voter) | **100.7 ms** to first resumed frame (6.04 ms fence, 0.75 ms replay of 540 B); 1.40 ms median commit, 120/120 on-time |
| swarm-inference | Pre-staged KV prefix reuse (6 peers, 5 reps) | Worst inter-token gap **1,652 → 211 ms** (7.8× vs. stop-and-copy; 3.9× vs. 831 ms background copy) |
| swarm-inference | Checked KV restore vs. cold replay (1,536 tokens) | **82.9 ms** restore vs. 5,768.1 ms replay (69.6× faster); 6/6 corrupted envelopes rejected |
| swarm-inference | Live Gemma 2 9B `SIGKILL` (engine + provider + GW + voter) | **133.5 ms** to first resumed token; 12/12 exact IDs, epoch 2, 0 replaced, 0 duplicate tool effects |

### Physical Three-Continent WAN (8 Hosts over Public HyperDHT)

Eight machines across Europe, North America, and Asia (Apple M4 Max running Metal, Google Colab Tesla T4 running CUDA, and six GCP `e2-small` VMs in Frankfurt, South Carolina, and Tokyo) connected over Noise-encrypted public HyperDHT with no VPN and no open inbound ports.

| System | Placement / Run | Result |
| --- | --- | --- |
| DoomSwarm | Intra-region cloud (EU / US / Asia, 35 Hz) | **3.34 / 3.81 / 3.47 ms** p50, 0 deadline misses, 100% SHA-256 match |
| DoomSwarm | Mac `arm64` + Frankfurt `x86_64` (split & live switch) | **21.79 ms** p50 (0 misses); live EU1 → EU2 switch 21.7 → 21.1 ms (0 misses) |
| DoomSwarm | Mac + South Carolina → Frankfurt spare (35 Hz) | **119.8 → 21.5 ms**; 60/60 misses → 60/60 on-time, 120/120 exact matches |
| swarm-inference | Local High Power Metal + 3-voter quorum vs. Colab T4 WAN stream | **16.53 tok/s** High Power (7.70 Low Power); 6.14–6.56 tok/s streaming from Colab over 1 persistent DHT link |
| swarm-inference | Live `SIGKILL` of all 7 Mac processes → Colab CUDA | **958.6 ms** High Power (1,274.0 ms Low Power) resume at epoch 2; 48/48 tokens, 0 replaced despite Metal vs. CUDA float drift at token 18 |
| swarm-inference | Live 3-continent quorum `SIGKILL` (`[EU1, US1, Asia1]`) | **48/48** contiguous tokens at epoch 2 via South Carolina GW + Colab T4; 0 replaced, 0 duplicates |
| swarm-inference | Transport control: unpooled DHT dials vs. VPC voters | **1.09–1.10 → 27.8–34.3 tok/s** (25–31×) keeping 1 persistent client DHT stream |

## Charts

<figure class="paper-figure">
  <img src="/papers/assets/wan_multiregion_throughput.png" alt="Three-continent WAN measurements for swarm-inference throughput and DoomSwarm frame latency over public HyperDHT">
  <figcaption class="paper-figcaption">
    Three-continent WAN sweep over public HyperDHT: Gemma 2 9B throughput and deterministic transport controls on the left, cross-architecture DoomSwarm split and warm-spare latencies on the right.
  </figcaption>
</figure>

<figure class="paper-figure">
  <img src="/papers/assets/kv_economics_speculation.png" alt="KV snapshot restore vs cold replay latency and speculative decoding crossover at 0 ms vs 200 ms RTT">
  <figcaption class="paper-figcaption">
    Cache economics on Inkling 2 Mini (a Q8 MoE GGUF model on native <code>llama.cpp</code>): flat ~83 ms verified KV restore vs. linear cold log replay, and the speculative decoding crossover between 0 ms and 200 ms RTT.
  </figcaption>
</figure>

## What Broke (Five Negative Results)

1. **Speculative decoding slows down at low RTT:** Drafting 8 tokens gains +51% at 200 ms RTT (4.82 → 7.28 tok/s), but cuts throughput 4.4× at 0 ms RTT (1,386 → 318 tok/s; 2.2× even at k = 2). Speculation has to be gated on measured link RTT.
2. **Cold migration loses to staying put:** Switching without a pre-staged standby caused a 1,027 ms worst gap vs. 207 ms for staying on the slow link; a heuristic migration policy also lost to pre-staged prefix reuse in 5 of 5 pairs (1,446 vs. 211 ms).
3. **Synchronous tile splits amplify any straggler:** One +100 ms tile in 35 Hz split mode pushes p95 latency to 316.25 ms and misses every frame. Racing hides the straggler only by multiplying worker compute.
4. **Speculative expert prefetch and reactive KV eviction hurt neighbors:** Bounded MoE prefetch wasted 12 of 16 prefetches (raising misses and evictions), and reactive KV eviction stalled recovery to 1.22 s with a 0.77 s neighbor gap (vs. 0.43 s and 0.07 s when retaining cache).
5. **Unpooled overlay RPCs tank regional throughput:** Dialing a fresh HyperDHT stream per HTTP/1.1 voter commit behind cloud NAT takes 314–360 ms even inside the same GCP zone, cutting regional throughput 25–31× compared with persistent connections.

## Code & Reproducibility

Both systems, benchmark scripts, and raw JSON results are open source:

- **DoomSwarm (GPL-2.0-or-later):** [github.com/thundron/doom-distributed-rendering](https://github.com/thundron/doom-distributed-rendering)
- **swarm-inference (MIT):** [github.com/thundron/swarm-inference](https://github.com/thundron/swarm-inference)

## Citation

```bibtex
@misc{ambrosi2026tinylogs,
  title        = {Tiny Logs, Disposable State: Live Failover for Interactive Peer-to-Peer Workloads},
  author       = {Ambrosi, Lorenzo Alberto Maria},
  year         = {2026},
  month        = dec,
  howpublished = {Preprint, thundron.dev},
  url          = {https://thundron.dev/papers/tiny-logs-disposable-state/},
  note         = {PDF available at https://thundron.dev/papers/tiny-logs-disposable-state.pdf}
}
```

<p style="margin-top: 2rem;">
  <a href="/papers/">&larr; Back to Papers</a>
</p>
