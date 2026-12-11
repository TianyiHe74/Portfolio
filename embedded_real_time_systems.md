---
layout: portfolio
title: Embedded Linux and real-time scheduling
description: Measuring periodic workloads and inspecting scheduler traces on a Raspberry Pi 4.
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell" id="linux-scope"><div>
  <p class="eyebrow">CMU · Embedded Real-Time Systems</p>
  <h1>Embedded Linux<br>&amp; real-time scheduling</h1>
  <p class="case-intro">When a timer wakes a periodic task, how long does the task wait for a CPU? On a Raspberry Pi 4, I wrote C programs to generate and measure periodic workloads and used Linux scheduler traces to see when those tasks ran.</p>
</div></section>
<div class="case-body shell">
  <aside class="case-nav" aria-label="On this page"><a href="#section-1">Setting up the workloads</a><a href="#section-2">Reading a scheduler trace</a></aside>
  <div class="case-sections">
    <section id="section-1"><h2>Setting up the workloads</h2>
      <p>I used high-resolution timers for periodic wakeups. On the kernel side, I wrote loadable modules with <code>ioctl</code> interfaces for monitoring and controlling tasks. I also implemented custom system calls for real-time task management.</p>
      <p>Two settings matter when reading those traces. CPU affinity limits which cores a task can use. If two real-time tasks of equal priority share one core, <code>SCHED_RR</code> gives each a time slice. Under <code>SCHED_FIFO</code>, the second can stay ready while the first keeps running.</p>
    </section>
    <section id="section-2"><h2>Reading a scheduler trace</h2>
      <p>I recorded scheduler activity with <code>trace-cmd</code> and inspected the CPU timelines in KernelShark. A wakeup marks when a task becomes ready. The context switch into that task marks when it gets the CPU. The gap between the two gives me its scheduling delay, including time spent waiting while another task ran.</p>
      <p id="section-3">The course solution code is private.</p>
    </section>
  </div>
</div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="glove.html"><h2>Gesture-classification glove</h2><span aria-hidden="true">↗</span></a><p>Sensor acquisition and on-device inference on ESP32-S3.</p></section>
