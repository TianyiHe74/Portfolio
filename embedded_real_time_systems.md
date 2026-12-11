---
layout: portfolio
project_stylesheet: project-notes
title: Embedded Linux and real-time scheduling
description: Measuring periodic workloads and inspecting scheduler traces on a Raspberry Pi 4.
---

<article class="shell project-note scheduler-note">
  <a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a>
  <header id="linux-scope">
    <p class="eyebrow">CMU · Embedded Real-Time Systems</p>
    <h1>Embedded Linux &amp; real-time scheduling</h1>
    <p class="note-intro">A timer can wake a periodic task before the scheduler gives it CPU time. I wrote periodic workloads in C on a Raspberry Pi 4 and used Linux scheduler traces to examine the delay between those two events.</p>
  </header>
  <section id="section-2">
    <h2>Reading a scheduler trace</h2>
    <figure class="scheduler-figure">
      <figcaption>One task waking and running on a CPU, shown schematically</figcaption>
      <div class="scheduler-events">
        <div><code>sched_wakeup</code><span>The task becomes runnable</span></div>
        <div><code>sched_switch</code><span>The CPU switches to the task</span></div>
      </div>
      <div class="scheduler-interval"><span>Scheduling delay</span></div>
    </figure>
    <p>I recorded scheduler activity with <code>trace-cmd</code> and inspected the CPU timelines in KernelShark. To find a task’s scheduling delay, I matched its wakeup to the first switch into that same task. The difference between the timestamps includes any time another task kept the CPU while mine was ready.</p>
  </section>
  <section id="section-1">
    <h2>Setting up the workloads</h2>
    <p>I used high-resolution timers for periodic wakeups. On the kernel side, I wrote loadable modules with <code>ioctl</code> interfaces for monitoring and controlling tasks. I also implemented custom system calls for real-time task management.</p>
    <p>CPU affinity limits which cores a task can use. If two real-time tasks of equal priority share one core, <code>SCHED_RR</code> gives each a time slice. Under <code>SCHED_FIFO</code>, the second can stay ready while the first keeps running.</p>
    <p class="note-access" id="section-3">The course solution code is private.</p>
  </section>
</article>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="glove.html"><h2>Gesture-classification glove</h2><span aria-hidden="true">↗</span></a><p>Sensor acquisition and on-device inference on ESP32-S3.</p></section>
