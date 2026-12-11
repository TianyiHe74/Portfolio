---
layout: portfolio
title: Embedded systems portfolio
description: C and Python, embedded firmware, hardware bring-up, and sensor systems. Engineering projects by Tianyi He, CMU M.S. ECE.
home: true
---

<div class="project-home">
<section class="home-intro shell">
  <p class="home-context">Carnegie Mellon University · M.S. ECE · May 2027</p>
  <div class="home-intro-columns">
    <h1>Embedded firmware<br>&amp; hardware bring-up</h1>
    <p class="home-description">I write C firmware for sensors and motor controllers. On the bench, I use Python to log readings and check their timing.</p>
  </div>
</section>

<section class="home-projects shell" id="projects" aria-labelledby="work-title">
  <span id="selected-projects" aria-hidden="true"></span>
  <div class="home-section-heading"><h2 id="work-title">Projects</h2></div>
  <div class="project-gallery">
    <a class="gallery-project" href="automotive_can.html">
      <div class="project-visual visual-can">
        <img src="assets/automotive-can/assembled-car.jpg" alt="Assembled drive-by-wire car with the green controller board mounted above the Raspberry Pi." width="1280" height="960" loading="lazy">
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">CMU 18-649 · Team project</p>
        <div class="gallery-title"><h3>Drive-by-wire over redundant CAN</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I designed the car’s four-layer controller board. In one test, I traced how pedal commands reached the rear controller with two CAN links disconnected.</p>
        <p class="gallery-tools">C / Zephyr · STM32 + Pi · CAN / Raft · KiCad</p>
      </div>
    </a>
    <a class="gallery-project" href="esab.html">
      <div class="project-visual visual-research">
        <div class="research-map" role="img" aria-label="Three areas of contribution: sensor firmware, hardware integration, and testbed development.">
          <div><svg viewBox="0 0 48 48" aria-hidden="true"><rect x="12" y="12" width="24" height="24" rx="3"/><path d="M18 12V6m12 6V6M18 36v6m12-6v6M12 18H6m6 12H6m30-12h6m-6 12h6"/><path d="m22 19-5 5 5 5m4-10 5 5-5 5"/></svg><span>Sensor<br>firmware</span></div>
          <div><svg viewBox="0 0 48 48" aria-hidden="true"><rect x="8" y="8" width="32" height="32" rx="3"/><rect x="15" y="14" width="12" height="12" rx="1"/><path d="M27 19h7v14H18v-7M8 32h10"/><circle cx="34" cy="14" r="1.5"/><circle cx="14" cy="33" r="1.5"/></svg><span>Hardware<br>integration</span></div>
          <div><svg viewBox="0 0 48 48" aria-hidden="true"><rect x="6" y="9" width="36" height="25" rx="3"/><path d="M11 24h7l4-9 5 14 3-8h7M18 40h12M24 34v6"/></svg><span>Testbed<br>development</span></div>
        </div>
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">CMU Biorobotics Lab × ESAB</p>
        <div class="gallery-title"><h3>Medical-gas pipeline monitoring</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">We’re developing a way to monitor medical-gas pipelines in hospitals. I write sensor firmware and built the testbed for evaluating components.</p>
        <p class="gallery-tools">Sensor systems · PCB design · Hardware testing</p>
      </div>
    </a>
    <a class="gallery-project" href="resp_ecmo_monitoring.html">
      <div class="project-visual visual-acquisition">
        <div class="acquisition-map" role="img" aria-label="SDP pressure and BME sensors feed the PSoC 5LP, which sends USB telemetry to Python tools.">
          <div class="sensor-inputs"><span>SDP pressure</span><span>BME</span></div><span class="diagram-arrow" aria-hidden="true">→</span>
          <div class="acquisition-node"><strong>PSoC 5LP</strong><span>Hardware timers</span></div><span class="diagram-arrow" aria-hidden="true">→</span>
          <div class="acquisition-output"><strong>Python</strong><span>Logs &amp; tests</span></div>
        </div>
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">CMU Biorobotics Lab</p>
        <div class="gallery-title"><h3>TeleLine: gas-flow sensing</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I replaced software delays with a hardware timer and brought the BME sensor from roughly 15 Hz to a steady 21.7 Hz in synchronous mode.</p>
        <p class="gallery-tools">C · PSoC 5LP · USB serial · Python</p>
      </div>
    </a>
    <a class="gallery-project" href="embedded_real_time_systems.html">
      <div class="project-visual visual-linux">
        <span class="visual-label">Raspberry Pi 4 / Linux</span>
        <div class="kernel-map" role="img" aria-label="User-space C workloads, kernel modules and system calls, and execution analysis using trace-cmd and KernelShark.">
          <div><span>User space</span><strong>Periodic C workloads</strong></div>
          <div><span>Kernel space</span><strong>Modules &amp; system calls</strong></div>
          <div><span>Analysis</span><strong>trace-cmd / KernelShark</strong></div>
        </div>
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">CMU coursework</p>
        <div class="gallery-title"><h3>Embedded Linux &amp; real-time scheduling</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I wrote periodic C workloads on a Raspberry Pi 4 and used KernelShark to inspect when Linux scheduled them.</p>
        <p class="gallery-tools">C · Linux kernel modules · System calls · Execution tracing</p>
      </div>
    </a>
    <a class="gallery-project" href="glove.html">
      <div class="project-visual visual-glove">
        <img src="assets/glove/class-prototype.jpeg" width="688" height="914" alt="Our wearable prototype with sensors and wiring on a glove, connected to a laptop during a demonstration." loading="lazy">
        <div class="glove-path" aria-hidden="true"><span>Sensor inputs</span><i>↓</i><strong>ESP32-S3</strong><i>↓</i><span>On-device<br>classification</span></div>
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">Team course project</p>
        <div class="gallery-title"><h3>Gesture-classification glove</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">Our glove classifies six hand gestures on an ESP32-S3. I worked on the sensor firmware, collected training data, and helped get the model running on the glove.</p>
        <p class="gallery-tools">C · ESP32-S3 · EMG and motion sensors · Edge Impulse</p>
      </div>
    </a>
    <a class="gallery-project" href="postpartum_health.html">
      <div class="project-visual visual-environment">
        <div class="environment-map" role="img" aria-label="A Pico 2 W sensor node sends data over Wi-Fi and HTTP to a Raspberry Pi 5 receiver, followed by periodic uploads to DynamoDB.">
          <div><svg viewBox="0 0 48 48" aria-hidden="true"><rect x="10" y="8" width="28" height="32" rx="3"/><rect x="17" y="17" width="14" height="14"/><path d="M6 15h4m-4 9h4m-4 9h4m28-18h4m-4 9h4m-4 9h4"/></svg><strong>Pico 2 W</strong><span>Sensor node</span></div>
          <span class="diagram-arrow" aria-hidden="true">→</span>
          <div><svg viewBox="0 0 48 48" aria-hidden="true"><rect x="8" y="10" width="32" height="28" rx="3"/><path d="M14 17h20M14 24h20M14 31h10"/></svg><strong>Pi 5</strong><span>HTTP receiver</span></div>
          <span class="diagram-arrow" aria-hidden="true">→</span>
          <div><svg viewBox="0 0 48 48" aria-hidden="true"><ellipse cx="24" cy="12" rx="15" ry="6"/><path d="M9 12v23c0 8 30 8 30 0V12M9 24c0 8 30 8 30 0"/></svg><strong>DynamoDB</strong><span>Records</span></div>
        </div>
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">Team course project</p>
        <div class="gallery-title"><h3>Environmental sensing for home health</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">On our Raspberry Pi base station, I wrote the receiver that waits for both particulate and gas readings before uploading a record to DynamoDB.</p>
        <p class="gallery-tools">Python · Raspberry Pi · Wi-Fi / HTTP · DynamoDB</p>
      </div>
    </a>
    <a class="gallery-project" href="stm32_freertos.html">
      <div class="project-visual visual-control">
        <span class="visual-label">Position control / STM32</span>
        <img src="assets/stm32/control-study.svg" width="540" height="340" alt="Conceptual control loop: encoder feedback enters a FreeRTOS PID task, which drives the motor using PWM." loading="lazy">
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">CMU coursework</p>
        <div class="gallery-title"><h3>STM32 firmware &amp; motor control</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I laid out the controller board from the course schematic and wrote its firmware. A keypad let me adjust the motor’s PID gains while it was running.</p>
        <p class="gallery-tools">C · Device drivers · PCB layout · FreeRTOS</p>
      </div>
    </a>
  </div>
</section>
<section class="home-about shell" id="about" aria-labelledby="about-title">
  <img class="about-photo" src="assets/profile/tianyi-he.jpg" width="480" height="719" alt="Portrait of Tianyi He." loading="lazy" decoding="async">
  <h2 id="about-title">About me</h2>
  <div class="home-about-copy"><p>I like joining a project when we’re still deciding what the hardware needs to measure. At CMU’s Biorobotics Lab, I’ve helped choose sensors for a medical-gas pipeline monitor and built the testbed we use to compare them.</p><p>After my master’s, I’m looking for embedded firmware work where I can write the drivers and be at the bench when the board first powers up.</p><a class="text-link" href="mailto:hetianyi74@gmail.com">Contact me <span aria-hidden="true">↗</span></a></div>
</section>
</div>
