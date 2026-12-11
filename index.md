---
layout: portfolio
title: Embedded systems portfolio
description: C and Python, embedded firmware, hardware bring-up, and sensor systems. Engineering projects by Tianyi He, CMU M.S. ECE.
home: true
project_stylesheet: home
---

<div class="project-home">
<section class="home-intro shell">
  <p class="home-context">Carnegie Mellon University · M.S. ECE · May 2027</p>
  <div class="home-intro-columns">
    <h1>Embedded firmware<br>&amp; hardware bring-up</h1>
    <p class="home-description">I work mainly in C and Python, developing device drivers, integrating sensors, and testing hardware and firmware together.</p>
  </div>
</section>

<section class="home-projects shell" id="projects" aria-labelledby="work-title">
  <span id="selected-projects" aria-hidden="true"></span>
  <div class="home-section-heading"><h2 id="work-title">Projects</h2></div>
  <div class="project-gallery">
    <article class="project-feature">
      <a class="feature-photo" href="automotive_can.html" aria-label="See the drive-by-wire car project">
        <img src="assets/automotive-can/assembled-car.jpg" width="1280" height="960" alt="The four-layer controller board and Raspberry Pi mounted above the car’s wheels." fetchpriority="high">
      </a>
      <div class="car-feature-copy">
        <p class="gallery-context">CMU 18-649 · Team project</p>
        <h3>Drive-by-wire over redundant CAN</h3>
        <p class="gallery-description">I designed the four-layer controller board and worked on firmware integration and fault testing. With two CAN links disconnected, I traced pedal commands through the front controller to the rear motor controller.</p>
        <p class="gallery-tools">C / Zephyr · STM32 + Pi · CAN / Raft · KiCad</p>
        <div class="feature-links">
          <a class="text-link" href="automotive_can.html">Read the case study <span aria-hidden="true">→</span></a>
          <a class="feature-video-link" href="automotive_can.html#drive-demo">Watch the 8-second drive</a>
        </div>
      </div>
    </article>
    <a class="gallery-project" href="glove.html" aria-labelledby="title-glove">
      <div class="project-visual visual-glove">
        <img src="assets/glove/class-prototype.jpeg" width="688" height="914" alt="Two flex sensors sewn to the fingers of our glove, wired to a breadboard on the wrist." loading="lazy">
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">Team course project</p>
        <div class="gallery-title"><h3 id="title-glove">Gesture-classification glove</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">Our team developed a glove that classifies six hand gestures on an ESP32-S3. I contributed to the sensor firmware, training data collection, and deployment of the classifier.</p>
        <p class="gallery-tools">C · ESP32-S3 · EMG and motion sensors · Edge Impulse</p>
      </div>
    </a>
    <a class="gallery-project" href="resp_ecmo_monitoring.html" aria-labelledby="title-resp-ecmo-monitoring">
      <div class="project-visual visual-rate">
        <div class="rate-comparison" role="img" aria-label="BME sampling in synchronous mode increased from roughly 15 hertz with software delays to 21.7 hertz with a hardware timer.">
          <p>BME sampling rate <span>SYNC mode</span></p>
          <div class="rate-reading"><span>Software delay</span><strong>~15 Hz</strong></div>
          <div class="rate-bar rate-before"></div>
          <div class="rate-reading"><span>Hardware timer</span><strong>21.7 Hz</strong></div>
          <div class="rate-bar rate-after"></div>
        </div>
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">CMU Biorobotics Lab</p>
        <div class="gallery-title"><h3 id="title-resp-ecmo-monitoring">TeleLine: gas-flow sensing</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I replaced software delays with hardware timers on the PSoC 5LP and developed Python tools to log and plot sensor readings during tests against a reference flow meter.</p>
        <p class="gallery-tools">C · PSoC 5LP · USB serial · Python</p>
      </div>
    </a>
    <a class="gallery-project project-note-link" href="esab.html" aria-labelledby="title-esab">
      <div class="gallery-copy">
        <p class="gallery-context">CMU Biorobotics Lab × ESAB</p>
        <div class="gallery-title"><h3 id="title-esab">Medical-gas pipeline monitoring</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I develop sensor firmware for a hospital medical-gas monitoring prototype and designed the testbed we use to evaluate candidate sensors.</p>
        <p class="gallery-tools">Sensor systems · PCB design · Hardware testing</p>
      </div>
    </a>
    <a class="gallery-project project-note-link" href="embedded_real_time_systems.html" aria-labelledby="title-embedded-real-time-systems">
      <div class="gallery-copy">
        <p class="gallery-context">CMU coursework</p>
        <div class="gallery-title"><h3 id="title-embedded-real-time-systems">Embedded Linux &amp; real-time scheduling</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I built periodic C workloads and kernel modules on a Raspberry Pi 4, then used KernelShark to examine the delay between a task waking and receiving CPU time.</p>
        <p class="gallery-tools">C · Linux kernel modules · System calls · Execution tracing</p>
      </div>
    </a>
    <a class="gallery-project" href="postpartum_health.html" aria-labelledby="title-postpartum-health">
      <div class="project-visual visual-receiver">
        <div class="receiver-code">
          <p>PM/gas receiver <span>Python</span></p>
          <pre><code>if latest_mq and latest_pm:
    item = {
        "device_id": "raspi-pico-2w",
        "timestamp": (
            datetime.utcnow()
            .isoformat() + "Z"
        ),
        **latest_mq,
        **latest_pm
    }</code></pre>
        </div>
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">Team course project</p>
        <div class="gallery-title"><h3 id="title-postpartum-health">Environmental sensing for home health</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I wrote the Raspberry Pi receiver that pairs the latest particulate and gas readings from our sensing station and stores them in DynamoDB.</p>
        <p class="gallery-tools">Python · Raspberry Pi · Wi-Fi / HTTP · DynamoDB</p>
      </div>
    </a>
    <a class="gallery-project" href="stm32_freertos.html" aria-labelledby="title-stm32-freertos">
      <div class="project-visual visual-control">
        <span class="visual-label">Position control / STM32</span>
        <img src="assets/stm32/control-study.svg" width="540" height="340" alt="Conceptual control loop: encoder feedback enters a FreeRTOS PID task, which drives the motor using PWM." loading="lazy">
      </div>
      <div class="gallery-copy">
        <p class="gallery-context">CMU coursework</p>
        <div class="gallery-title"><h3 id="title-stm32-freertos">STM32 firmware &amp; motor control</h3><span aria-hidden="true">↗</span></div>
        <p class="gallery-description">I laid out and brought up the controller board from a course-provided schematic, then wrote the motor-control firmware in C. I used a keypad to tune the PID gains while the controller was running.</p>
        <p class="gallery-tools">C · Device drivers · PCB layout · FreeRTOS</p>
      </div>
    </a>
  </div>
</section>
<section class="home-about shell" id="about" aria-labelledby="about-title">
  <img class="about-photo" src="assets/profile/tianyi-he.jpg" width="480" height="719" alt="Portrait of Tianyi He." loading="lazy" decoding="async">
  <h2 id="about-title">About me</h2>
  <div class="home-about-copy"><p>What interests me most about sensor development is deciding what a system needs to measure and how to test it. At CMU’s Biorobotics Lab, I helped select sensors for a medical-gas pipeline monitor and built the testbed we use to compare them.</p><p>After completing my master’s, I’m seeking an embedded firmware role that combines driver development with board bring-up and testing.</p><a class="text-link" href="mailto:hetianyi74@gmail.com">Contact me <span aria-hidden="true">↗</span></a></div>
</section>
</div>
