---
layout: portfolio
project_stylesheet: project-notes
title: Embedded Linux and real-time scheduling
description: Periodic C workloads, kernel interfaces, and analysis of Linux scheduling delay on a Raspberry Pi 4.
---

<article class="shell project-note scheduler-note">
  <a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a>
  <header id="linux-scope">
    <p class="eyebrow">CMU · Embedded Real-Time Systems</p>
    <h1>Embedded Linux &amp; real-time scheduling</h1>
    <p class="note-intro">I developed periodic workloads in C on a Raspberry Pi 4 to study how Linux schedules real-time tasks. I used kernel traces to examine how long a task waited for CPU time after a timer woke it.</p>
  </header>
  <section id="section-2">
    <h2>Identifying scheduling delay in a trace</h2>
    <figure class="scheduler-figure">
      <figcaption>Scheduler events for one task, from wakeup to execution (schematic)</figcaption>
      <div class="scheduler-events">
        <div><code>sched_wakeup</code><span>The task becomes runnable</span></div>
        <div><code>sched_switch</code><span>The CPU switches to the task</span></div>
      </div>
      <div class="scheduler-interval"><span>Scheduling delay</span></div>
    </figure>
    <p>I recorded scheduler events with <code>trace-cmd</code> and inspected the per-CPU timelines in KernelShark. For a given task, I paired its wakeup event with the next context switch that selected it to run. Subtracting the wakeup timestamp from the switch timestamp gave the time the task spent waiting for the CPU.</p>
  </section>
  <section id="section-1">
    <h2>Periodic workloads and scheduling policies</h2>
    <p>I used high-resolution timers to wake the periodic tasks. To monitor and control them from user space, I developed loadable kernel modules with <code>ioctl</code> interfaces. I also implemented custom system calls for real-time task management.</p>
    <p>CPU affinity and scheduling policy help explain the wait visible in a trace. Affinity limits the set of cores on which a task can run. When two runnable real-time tasks of equal priority share one core, <code>SCHED_RR</code> rotates between them as their time slices expire. Under <code>SCHED_FIFO</code>, the waiting task can remain runnable until its peer blocks, yields, or exits.</p>
    <p class="note-access" id="section-3">The course solution code is private.</p>
  </section>
</article>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="glove.html"><h2>Gesture-classification glove</h2><span aria-hidden="true">↗</span></a><p>An ESP32-S3 classifies hand gestures from muscle activity, finger flexion, and motion.</p></section>
