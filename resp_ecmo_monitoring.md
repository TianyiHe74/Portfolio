---
layout: portfolio
title: TeleLine gas-flow sensing
description: Acquisition firmware and Python test tools for a PSoC 5LP gas-flow prototype, including comparison with a TSI 4040 reference flow meter.
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell"><div>
  <p class="eyebrow">CMU Biorobotics Lab · June–December 2025</p>
  <h1>TeleLine<br>gas-flow sensing</h1>
  <p class="case-intro">I developed the acquisition firmware and Python test tools for TeleLine, a gas-flow sensing prototype. To compare its readings with a reference flow meter, I used hardware timers to schedule sampling and recorded when the PSoC acquired each measurement.</p>
</div></section>
<section class="project-overview shell" aria-labelledby="sampling-title" id="section-1">
  <div class="section-heading"><div><h2 id="sampling-title">Sampling modes on the PSoC 5LP</h2></div><p>In SYNC mode, both sensors follow the same sampling schedule. I added FAST mode so the differential-pressure sensor could update independently of the BME sensor.</p></div>
  <div class="mode-grid">
    <div class="mode-card"><p class="eyebrow">SYNC mode · BME sampling rate</p><div class="rate-change"><span>~15 <small>Hz</small></span><span class="rate-arrow" aria-label="increased to">→</span><strong>21.7 <small>Hz</small></strong></div><p>The BME sampling rate increased when I replaced software delay loops with a hardware timer.</p></div>
    <div class="mode-card mode-dark"><p class="eyebrow">FAST mode · independent sampling rates</p><div class="dual-rate"><div><strong>100 <small>Hz</small></strong><span>SDP differential pressure</span></div><div><strong>20.8 <small>Hz</small></strong><span>BME</span></div></div><p>At these rates, the pressure sensor produced about five samples per BME update.</p></div>
  </div>
  <div class="data-flow" aria-label="Sensor data acquisition and logging">
    <div><h3>PSoC 5LP</h3><p>Reads sensors and timestamps samples</p></div><span aria-hidden="true">→</span>
    <div><h3>USB serial</h3><p>Carries measurements in binary frames</p></div><span aria-hidden="true">→</span>
    <div><h3>Raspberry Pi</h3><p>Decodes and logs samples in Python</p></div>
  </div>
</section>
<div class="case-body shell">
  <aside class="case-nav" aria-label="On this page"><a href="#section-1">Sampling modes</a><a href="#section-2">USB telemetry and logging</a><a href="#section-3">Flow-meter comparison</a></aside>
  <div class="case-sections">
    <section id="section-2"><h2>USB telemetry and timing checks</h2>
      <p>With the sensors running at different rates, the receiver needed the acquisition time for each sample. I included the device timestamp in each binary USB message. The protocol used a version field, COBS framing to identify message boundaries, a CRC-32 checksum to detect corruption, and diagnostics for missing samples.</p>
      <p>On the Raspberry Pi, my Python tools logged the incoming measurements and plotted them live. For timing checks, I used the device timestamps to inspect sampling intervals. The same tools supported automated rate sweeps and hour-long tests.</p>
    </section>
    <section id="section-3"><h2>Comparison with a reference flow meter</h2>
      <p>I led more than 20 hours of benchtop testing, comparing the prototype’s readings with a TSI 4040 flow meter across several operating settings. For the team developing the dashboard, I documented how to configure the firmware and decode its USB messages.</p>
      <p id="section-4">The lab keeps the research code and raw measurements private.</p>
    </section>
  </div>
</div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="esab.html"><h2>Medical-gas pipeline monitoring</h2><span aria-hidden="true">↗</span></a><p>A sensor testbed for hospital gas-supply research with ESAB.</p></section>
