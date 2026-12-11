---
layout: portfolio
title: TeleLine gas-flow sensing
description: Timer-driven sampling, USB telemetry, and benchtop testing on PSoC 5LP.
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell"><div>
  <p class="eyebrow">CMU Biorobotics Lab · June–December 2025</p>
  <h1>TeleLine<br>gas-flow sensing</h1>
  <p class="case-intro">I developed acquisition firmware for a gas-flow sensor prototype. To compare the prototype’s readings with a reference flow meter, I replaced software delay loops with timer-driven sampling and added device timestamps to the USB measurements.</p>
</div></section>
<section class="project-overview shell" aria-labelledby="sampling-title" id="section-1">
  <div class="section-heading"><div><h2 id="sampling-title">Two sampling modes on the PSoC 5LP</h2></div><p>In synchronous mode, the sensors share a sampling schedule. FAST mode allows the differential-pressure sensor to sample more frequently than the BME sensor.</p></div>
  <div class="mode-grid">
    <div class="mode-card"><p class="eyebrow">SYNC mode · BME sampling rate</p><div class="rate-change"><span>~15 <small>Hz</small></span><span class="rate-arrow" aria-label="increased to">→</span><strong>21.7 <small>Hz</small></strong></div><p>Each sampling period now starts from a hardware timer.</p></div>
    <div class="mode-card mode-dark"><p class="eyebrow">FAST mode · independent sampling rates</p><div class="dual-rate"><div><strong>100 <small>Hz</small></strong><span>SDP differential pressure</span></div><div><strong>20.8 <small>Hz</small></strong><span>BME</span></div></div><p>Several pressure readings arrive between BME updates.</p></div>
  </div>
  <div class="data-flow" aria-label="How a measurement reaches the log">
    <div><h3>PSoC 5LP</h3><p>Read and timestamp the sensors</p></div><span aria-hidden="true">→</span>
    <div><h3>USB serial</h3><p>Transmit a binary frame</p></div><span aria-hidden="true">→</span>
    <div><h3>Raspberry Pi</h3><p>Decode and log readings in Python</p></div>
  </div>
</section>
<div class="case-body shell">
  <aside class="case-nav" aria-label="On this page"><a href="#section-1">Sampling modes</a><a href="#section-2">USB telemetry</a><a href="#section-3">Flow-meter comparison</a></aside>
  <div class="case-sections">
    <section id="section-2"><h2>Following a sample over USB</h2>
      <p>I put device timestamps in the binary USB messages so the receiver could compare sample times even when the two sensors ran at different rates. The protocol included a version field, COBS framing to separate messages, a CRC-32 checksum to detect corruption, and diagnostics for missing samples.</p>
      <p>I wrote Python tools to log sessions and plot measurements live. For timing checks I could sweep through the sampling rates automatically or run an hour-long test.</p>
    </section>
    <section id="section-3"><h2>Testing against a reference flow meter</h2>
      <p>I led more than 20 hours of benchtop gas-flow testing against a TSI 4040 reference flow meter across several parameter settings. I gave the dashboard team the firmware setup instructions and USB protocol documentation so they could interpret the board’s output.</p>
      <p id="section-4">The lab keeps the research code and raw measurements private.</p>
    </section>
  </div>
</div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="esab.html"><h2>Medical-gas pipeline monitoring</h2><span aria-hidden="true">↗</span></a><p>A sensor testbed for hospital gas-supply research with ESAB.</p></section>
