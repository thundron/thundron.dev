---
layout: default
---

<section class="profile">
  <img class="profile-avatar" src="/header-photo.jpg" alt="thundron" width="124" height="124" />
  <div class="profile-bio">
    <p>Now working as a Tech Lead consultant for ❬REDACTED❭</p>
    <p>Worked as a Tech Lead on <a href="https://source.chromium.org/chromium/chromium/src" target="_blank" rel="noopener">Chromium</a> and <a href="https://github.com/electron/electron" target="_blank" rel="noopener">Electron</a> for the native R&amp;D team at <a href="https://www.postman.com" target="_blank" rel="noopener">Postman</a></p>
    <p>Former maintainer of <a href="https://github.com/balena-io/etcher" target="_blank" rel="noopener">Etcher</a> and <a href="https://balena.io/etcher-pro" target="_blank" rel="noopener">Etcher Pro</a></p>
    <p><a href="https://www.tiktok.com/@matas_valincius/video/7188634272507399429" target="_blank" rel="noopener">Computer Scientist</a> with a passion for innovation, I write to take notes on what I learn.</p>
    <p>Lately more specialized in systems programming, my fixation has always been to optimize everything, including people and processes.</p>
    <p>Also professional shitposter, but that's for another time.</p>
    <div class="profile-actions">
      <a class="btn" href="https://github.com/thundron" target="_blank" rel="noopener">GitHub</a>
      <a class="btn btn-pizza" href="https://donate.stripe.com/14kdRBfCL08U4la144" target="_blank" rel="noopener">Donate a slice of pizza</a>
    </div>
  </div>
</section>

<section aria-labelledby="sec-papers">
  <h2 id="sec-papers">Papers</h2>
  <ul class="entry-list">
    <li class="entry-item">
      <span class="entry-date">2026 Dec 17</span>
      <div class="entry-body">
        <a href="/papers/tiny-logs-disposable-state/">Tiny Logs, Disposable State: Designing Interactive Systems for Distributed Topologies</a>
        <span class="entry-aux">(<a href="/papers/tiny-logs-disposable-state.pdf">PDF</a>)</span>
      </div>
    </li>
  </ul>
</section>

<section aria-labelledby="sec-experiments">
  <h2 id="sec-experiments">Experiments</h2>
  <ul class="simple-list">
    <li>
      <a href="/solar-system.html">Solar System Model</a>
      <span class="item-kind">Demo</span>
    </li>
    <li>
      <a href="https://github.com/thundron/odin-pong" target="_blank" rel="noopener">Pong in Odin + AI enemy</a>
      <span class="item-kind">GitHub</span>
    </li>
    <li>
      <a href="https://github.com/thundron/go-blockchain" target="_blank" rel="noopener">Blockchain in Go</a>
      <span class="item-kind">GitHub</span>
    </li>
    <li>
      <a href="https://github.com/thundron/postman-app-tauri" target="_blank" rel="noopener">Postman App in Tauri</a>
      <span class="item-kind">GitHub</span>
    </li>
    <li>
      <a href="https://github.com/thundron/zig-simple-neural-network" target="_blank" rel="noopener">Simple neural network in Zig</a>
      <span class="item-kind">GitHub</span>
    </li>
  </ul>
</section>

<section aria-labelledby="sec-notes">
  <h2 id="sec-notes">Notes</h2>
  <ul class="entry-list">
{%- for post in site.posts %}
    <li class="entry-item">
      <span class="entry-date">{{ post.date | date: "%Y %b %d" }}</span>
      <div class="entry-body">
        <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      </div>
    </li>
{%- endfor %}
  </ul>
</section>
