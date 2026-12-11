---
layout: portfolio
project_stylesheet: project-evidence
title: Drive-by-wire over redundant CAN
description: "A three-person CMU team built a drive-by-wire car with a Raspberry Pi and two STM32s. I designed the controller PCB and traced faults across its two CAN buses."
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell can-hero case-hero--photo-first">
  <div class="case-heading"><p class="eyebrow">CMU 18-649 / Fall 2026</p><h1>Drive-by-wire<br>over redundant CAN</h1></div>
  <figure class="case-picture can-car-photo">
    <a href="assets/automotive-can/assembled-car.jpg" aria-label="Open the photograph of the assembled vehicle"><img src="assets/automotive-can/assembled-car.jpg" width="1280" height="960" alt="The four-layer controller PCB mounted on standoffs above the Raspberry Pi on the four-wheel chassis."></a>
    <figcaption>The controller PCB sits above the Raspberry Pi on the chassis. <a href="#drive-demo">Watch the car drive ↓</a></figcaption>
  </figure>
  <div class="case-description">
    <p class="case-intro">Our three-person team built a drive-by-wire car with two CAN buses. A Raspberry Pi routes steering and pedal inputs to the front and rear STM32 controllers. I designed the four-layer controller PCB, co-developed the firmware, and traced how commands reached the controllers when individual CAN links were disconnected.</p>
    <div class="tags"><span>C / Zephyr</span><span>STM32F4</span><span>Raspberry Pi / Linux</span><span>Dual CAN</span><span>KiCad</span></div>
  </div>
</section>

<section class="project-overview shell" aria-labelledby="route-title">
  <div class="section-heading"><h2 id="route-title">Reaching the rear controller through the front</h2><p>All three nodes normally connect to both buses. With the Pi disconnected from CAN B and the rear controller disconnected from CAN A, only the front controller can carry commands between them.</p></div>
  <figure class="can-route-figure"><a href="assets/automotive-can/two-cut-route.svg"><picture><source media="(max-width: 780px)" srcset="assets/automotive-can/two-cut-route-mobile.svg" width="420" height="650"><img src="assets/automotive-can/two-cut-route.svg" width="1000" height="470" alt="The Windows wheel proxy sends UDP commands to the Pi. The Pi reaches the front node, N2, over CAN A. N2 forwards the commands to the rear node, N3, over CAN B." loading="lazy"></picture></a><figcaption>During this bench test the Pi stayed the Raft leader. The front controller forwarded commands between buses.</figcaption></figure>
</section>

<div class="case-body shell"><aside class="case-nav" aria-label="On this page"><p class="eyebrow">On this page</p><a href="#contribution">Firmware integration</a><a href="#pcb">Controller PCB</a><a href="#diagnosis">Rear hazard lights</a><a href="#verification">Car and bench tests</a></aside><div class="case-sections">
<section id="contribution">
  <h2>Tracing a wheel command across three nodes</h2>
  <p>I coordinated the firmware configurations on the Pi and both STM32 Nucleo development boards. During fault tests, I captured steering and pedal commands on both CAN buses as we disconnected individual links. If a controller missed a command, I compared the bus capture with the firmware’s receive, validation, and forwarding logic to locate the failure. Automated host tests let me check protocol changes independently of the car.</p>
  <p>As a team, we integrated Raft leader election, persistent replicated event logs, and clock synchronization over CAN. My teammates led the oscilloscope timing measurements and additional consensus tests.</p>
</section>

<section id="pcb">
  <h2>Fitting three nodes onto the chassis</h2>
  <p>I designed the schematic and four-layer KiCad layout for the two STM32 controllers, their motor and servo circuits, the battery current sensor and power supplies, and the Pi header. Each node has two CAN interfaces. I placed isolation jumpers where we could reach them on the assembled car so we could disconnect one node from one bus at a time.</p>
  <p>I used our chassis measurements to position the mounting holes, then checked connector access and copper clearances. I added programming headers and test points for bring-up. In the layout below, the motor and battery connectors sit at the top, above the rear controller, Pi interface, and front controller.</p>
  <details class="artifact"><summary>Controller PCB layout <span aria-hidden="true">+</span></summary><figure class="can-layout-image"><a href="assets/automotive-can/pcb-layout.png"><img src="assets/automotive-can/pcb-layout.png" width="1263" height="2600" alt="Top-side fabrication view showing routed copper, component pads, mounting holes, and silkscreen." loading="lazy"></a><figcaption>Top copper and silkscreen from the November 2 fabrication review. <a href="assets/automotive-can/pcb-top.png">Open the KiCad board render</a>.</figcaption></figure></details>
  <p>After assembly, we checked the battery voltage at the pack input with a multimeter. It read 11.82 V. The three ADC readings ranged from 11.844 to 11.883 V, all within 0.6% of the meter at that voltage.</p>
</section>

<section id="diagnosis">
  <h2>Diagnosing the rear hazard lights</h2>
  <p>During setup for the two-link test, the rear hazard lights briefly flashed while the front turn signals stayed in their normal mode. I compared both Nucleo logs with Pi events and CAN captures. Only the rear controller had entered its local error state. That explained why the outputs differed even with synchronized clocks.</p>
  <p>I kept the bench’s 100 ms stale-input timeout fixed while comparing when packets arrived with when the application processed them. We found that the Pi’s transmit buffers were filling on its connected bus. The firmware changes limited retries separately on each bus and logged each bus’s health. The host tests and firmware builds passed. We did not measure how long the rear stayed in its error state on the car after that change.</p>
</section>

<section id="verification">
  <h2>Driving the assembled car</h2>
  <p>On December 9, we raised the drive wheels and armed the car from the steering wheel. Both motors turned forward under throttle and stopped when we released the accelerator. We did not measure stopping distance or the physical battery cutoff in that test. The team later completed the final Lab 6 checkoff.</p>
  <figure id="drive-demo" class="case-picture can-drive-video">
    <video width="640" height="360" controls playsinline preload="none" poster="assets/automotive-can/car-driving-poster.jpg" aria-labelledby="drive-caption">
      <source src="assets/automotive-can/car-driving.mp4" type="video/mp4">
      <a href="assets/automotive-can/car-driving.mp4">Open the driving demonstration (MP4)</a>
    </video>
    <figcaption id="drive-caption">The car turns as it drives across the lab floor. Eight seconds at recorded speed, without audio.</figcaption>
  </figure>
  <h3>Earlier tests with the Pi and two Nucleos</h3>
  <div class="table-scroll"><table><caption>November 10 bench results from CAN captures, serial logs, and saved event histories</caption><thead><tr><th scope="col">Check</th><th scope="col">What we observed</th></tr></thead><tbody>
    <tr><th scope="row">All links connected</th><td>Control values followed the wheel and pedals. The front and rear blinkers responded to left, right, and cancel.</td></tr>
    <tr><th scope="row">Two links disconnected</th><td>With Pi CAN B and rear CAN A open, the front controller relayed the control values and both turn signals.</td></tr>
    <tr><th scope="row">Replicated event</th><td>A diagnostic event from the front controller appeared in all three saved histories during the two-link test.</td></tr>
    <tr><th scope="row">History agreement</th><td>All three exports matched on index, term, and event for entries 1 through 3,566.</td></tr>
  </tbody></table></div>
</section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Related project</p><a href="stm32_freertos.html"><h2>STM32 firmware<br>&amp; motor control</h2><span aria-hidden="true">↗</span></a><p>Device drivers, board bring-up, and a FreeRTOS PID controller.</p></section>
