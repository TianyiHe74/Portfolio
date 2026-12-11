---
layout: portfolio
project_stylesheet: project-evidence
title: Drive-by-wire over redundant CAN
description: "I designed the four-layer controller board for our CMU drive-by-wire car and traced steering and pedal commands across its two CAN buses during fault tests."
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell can-hero case-hero--photo-first">
  <div class="case-heading"><p class="eyebrow">CMU 18-649 / Fall 2026</p><h1>Drive-by-wire<br>over redundant CAN</h1></div>
  <figure class="case-picture can-car-photo">
    <a href="assets/automotive-can/assembled-car.jpg" aria-label="Open the photograph of the assembled vehicle"><img src="assets/automotive-can/assembled-car.jpg" width="1280" height="960" alt="The four-layer controller PCB mounted on standoffs above the Raspberry Pi on the four-wheel chassis."></a>
    <figcaption>The board above the Raspberry Pi carries both STM32 controllers. <a href="#drive-demo">Watch the driving demonstration</a>.</figcaption>
  </figure>
  <div class="case-description">
    <p class="case-intro">Our three-person team built a drive-by-wire car with two CAN buses. A Raspberry Pi routes steering and pedal inputs to the front and rear STM32 controllers. I designed the four-layer controller PCB, co-developed the firmware, and traced how commands reached the controllers when individual CAN links were disconnected.</p>
    <div class="tags"><span>C / Zephyr</span><span>STM32F4</span><span>Raspberry Pi / Linux</span><span>Dual CAN</span><span>KiCad</span></div>
  </div>
</section>

<section class="project-overview shell" aria-labelledby="route-title">
  <div class="section-heading"><h2 id="route-title">Command routing with two CAN links disconnected</h2><p>All three nodes normally connect to both buses. For this bench test, we disconnected the Pi from CAN B and the rear controller from CAN A. Commands from the Pi could then reach the rear controller only through the front controller.</p></div>
  <figure class="can-route-figure"><a href="assets/automotive-can/two-cut-route.svg"><picture><source media="(max-width: 780px)" srcset="assets/automotive-can/two-cut-route-mobile.svg" width="420" height="650"><img src="assets/automotive-can/two-cut-route.svg" width="1000" height="470" alt="The Windows wheel proxy sends UDP commands to the Pi. With the Pi’s CAN B link and the rear controller’s CAN A link open, commands travel over CAN A to the front controller (N2), then over CAN B to the rear controller (N3)." loading="lazy"></picture></a><figcaption>The front controller forwarded commands between buses while the Pi remained the Raft leader.</figcaption></figure>
</section>

<div class="case-body shell"><aside class="case-nav" aria-label="On this page"><p class="eyebrow">On this page</p><a href="#contribution">Firmware integration</a><a href="#pcb">Controller PCB</a><a href="#diagnosis">Rear hazard lights</a><a href="#verification">Car and bench tests</a></aside><div class="case-sections">
<section id="contribution">
  <h2>Tracing commands across the two buses</h2>
  <p>I kept the Pi and both STM32 Nucleo development boards on compatible firmware configurations. As we disconnected individual links, I recorded steering and pedal commands on both buses. When a controller missed a command, I compared the CAN captures with the firmware’s receive, validation, and forwarding logic to locate the failure. I used automated host tests to check protocol changes before trying them on the bench.</p>
  <p>We integrated Raft leader election, persistent replicated event logs, and clock synchronization over CAN. My teammates led the oscilloscope measurements and additional tests of the consensus protocol.</p>
</section>

<section id="pcb">
  <h2>Controller board layout and bring-up</h2>
  <p>I designed the schematic and four-layer PCB layout in KiCad. One board carries the two STM32 controllers, the motor and servo circuits, battery current sensing, regulated power supplies, and the Raspberry Pi header. Each node has two CAN interfaces. I placed the isolation jumpers where we could disconnect a single link with the board still mounted on the chassis.</p>
  <p>Chassis measurements set the mounting-hole positions. I checked connector access and copper clearances and added programming headers and test points for bring-up.</p>
  <details class="artifact"><summary>Controller PCB layout <span aria-hidden="true">+</span></summary><figure class="can-layout-image"><a href="assets/automotive-can/pcb-layout.png"><img src="assets/automotive-can/pcb-layout.png" width="1263" height="2600" alt="Top-side fabrication view showing routed copper, component pads, mounting holes, and silkscreen." loading="lazy"></a><figcaption>In the November 2 fabrication layout, the motor and battery connectors are at the top, followed by the rear controller, Pi interface, and front controller. <a href="assets/automotive-can/pcb-top.png">Open the KiCad board render</a>.</figcaption></figure></details>
  <p>After assembly, we compared the board’s battery-voltage readings with a multimeter at the pack input. At a meter reading of 11.82 V, the three ADC readings ranged from 11.844 to 11.883 V, a difference of at most 0.6% at that operating point.</p>
</section>

<section id="diagnosis">
  <h2>Why the rear hazard lights flashed</h2>
  <p>During setup for the two-link test, the rear hazard lights briefly flashed while the front turn signals stayed in their normal mode. I compared both Nucleo logs with Pi events and CAN captures. Only the rear controller had entered its local error state, so the two controllers were commanding different light patterns even though their clocks were synchronized.</p>
  <p>I kept the stale-input timeout at 100 ms and compared the time packets arrived with the time the application processed them. We found that the Pi’s transmit buffers were filling on its remaining CAN connection. The revised firmware limits retries and logs interface health separately for each bus. The host tests passed and the firmware built successfully. We did not measure the duration of the rear controller’s error state on the car after that change.</p>
</section>

<section id="verification">
  <h2>Driving the assembled car</h2>
  <p>On December 9, we raised the drive wheels and armed the car from the steering wheel. Both motors turned forward under throttle and stopped when we released the accelerator. We did not measure stopping distance or the physical battery cutoff in that test. We later completed the final Lab 6 checkoff.</p>
  <figure id="drive-demo" class="case-picture can-drive-video">
    <video width="640" height="360" controls playsinline preload="none" poster="assets/automotive-can/car-driving-poster.jpg" aria-labelledby="drive-caption">
      <source src="assets/automotive-can/car-driving.mp4" type="video/mp4">
      <a href="assets/automotive-can/car-driving.mp4">Open the driving demonstration (MP4)</a>
    </video>
    <figcaption id="drive-caption">The car turns as it drives across the lab floor. The eight-second clip plays at its original speed, without audio.</figcaption>
  </figure>
  <h3>Bench results with the Pi and two Nucleo boards</h3>
  <div class="table-scroll"><table><caption>November 10 tests, using CAN captures, serial logs, and saved event histories</caption><thead><tr><th scope="col">Test</th><th scope="col">Observation</th></tr></thead><tbody>
    <tr><th scope="row">All links connected</th><td>Control values tracked the wheel and pedal inputs. The front and rear turn signals responded to left, right, and cancel commands.</td></tr>
    <tr><th scope="row">Two links disconnected</th><td>With Pi CAN B and rear CAN A disconnected, the front controller relayed the control values and both turn-signal commands.</td></tr>
    <tr><th scope="row">Event replication</th><td>A diagnostic event from the front controller appeared in all three saved histories during the two-link test.</td></tr>
    <tr><th scope="row">Log agreement</th><td>All three nodes recorded the same index, term, and event for entries 1 through 3,566.</td></tr>
  </tbody></table></div>
</section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Related project</p><a href="stm32_freertos.html"><h2>STM32 firmware<br>&amp; motor control</h2><span aria-hidden="true">↗</span></a><p>Device drivers, board bring-up, and a FreeRTOS PID controller.</p></section>
