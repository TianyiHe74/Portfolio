---
layout: portfolio
title: STM32 firmware & motor control
description: "An STM32 motor position controller with quadrature encoder feedback and PID gains that I could adjust from the board’s keypad."
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell">
  <p class="eyebrow">CMU 18-349 / Introduction to Embedded Systems</p>
  <h1>STM32 firmware<br>&amp; motor control</h1>
  <p class="case-intro">I laid out and assembled an STM32 board and wrote its FreeRTOS firmware for DC motor position control. The controller uses quadrature encoder feedback. I could step the target angle with two buttons and tune the PID gains from the keypad while the motor was running.</p>
  <div class="tags"><span>STM32 / Cortex-M</span><span>C</span><span>FreeRTOS</span><span>PCB bring-up</span></div>
</section>

<section class="loop-section shell" aria-labelledby="loop-title">
  <div class="loop-heading"><h2 id="loop-title">Encoder feedback and motor drive</h2></div>
  <div class="loop-explorer">
    <div class="loop-diagram"><img src="assets/stm32/control-study.svg" width="540" height="340" alt="An encoder feeds the measured shaft position back to the PID task. The task sets the motor’s PWM duty cycle and direction."></div>
    <div class="explorer-detail">
      <div class="loop-tabs" role="tablist" aria-label="Control-loop stages"><button id="tab-feedback" role="tab" aria-selected="true" aria-controls="panel-feedback" data-stage="feedback">Feedback</button><button id="tab-control" role="tab" aria-selected="false" aria-controls="panel-control" data-stage="control" tabindex="-1">Control</button><button id="tab-drive" role="tab" aria-selected="false" aria-controls="panel-drive" data-stage="drive" tabindex="-1">Drive</button></div>
      <div id="panel-feedback" class="stage-panel" role="tabpanel" aria-labelledby="tab-feedback" tabindex="0"><h3>Reading the shaft angle</h3><p>An external interrupt handler decodes the quadrature encoder. One revolution is 1,200 ticks, so the count wraps from 1,199 to zero when the shaft turns forward.</p></div>
      <div id="panel-control" class="stage-panel" role="tabpanel" aria-labelledby="tab-control" tabindex="0" hidden><h3>Choosing the shorter turn</h3><p>The buttons move the target forward or backward by 200 ticks, or 60°. The PID task computes the signed error along the shorter path. For example, when the encoder reads 1,150 and the target is zero, the motor needs only 50 ticks of forward travel.</p></div>
      <div id="panel-drive" class="stage-panel" role="tabpanel" aria-labelledby="tab-drive" tabindex="0" hidden><h3>Driving and stopping the motor</h3><p>The sign of the PID output selects the direction through IN1 and IN2. Outside the 30-tick deadband, the firmware limits the PWM duty command to 14–90. Once the shaft is within 30 ticks of the target, it stops driving the motor.</p></div>
    </div>
  </div>
</section>

<div class="case-body shell"><aside class="case-nav" aria-label="On this page"><p class="eyebrow">On this page</p><a href="#hardware">Board and drivers</a><a href="#timing">Task timing</a><a href="#tuning">Tuning the gains</a><a href="#evidence">Timing and response measurements</a></aside><div class="case-sections">
<section id="hardware">
  <h2>Bringing up the board</h2>
  <p>I captured the schematic supplied by the course, laid out the PCB, and assembled it. I used a bench supply, multimeter, and oscilloscope to bring up the board.</p>
  <p>I wrote the C drivers for external interrupts, timers, PWM, UART, I²C, and the ADC. Together they supported the keypad, LCD, servo, encoder, and DC motor. I used the UART at 115,200 baud for debugging.</p>
  <details class="artifact"><summary>Board interface notes <span aria-hidden="true">+</span></summary><figure><img src="assets/stm32/system_block_diagram.png" alt="Wiring and signal notes for the encoder interrupt, PWM motor driver, buttons, keypad, LCD, and debug UART." loading="lazy"></figure></details>
</section>
<section id="timing">
  <h2>Scheduling the control loop</h2>
  <p>I configured the PID task for a 15 ms sample interval. A separate FreeRTOS task handled keypad entry and LCD updates so the user interface could run on a slower schedule.</p>
  <div class="table-scroll"><table><caption>Tasks created in <code>lab6_main</code></caption><thead><tr><th scope="col">Task</th><th scope="col">Function</th><th scope="col">Configured interval</th></tr></thead><tbody>
    <tr><th scope="row"><code>PIDControl</code></th><td>Update motor drive from position error</td><td>15 ms sample time</td></tr>
    <tr><th scope="row"><code>pid</code></th><td>Read gains from the keypad and update the LCD</td><td>1,000 ms LCD refresh</td></tr>
    <tr><th scope="row"><code>changeSetpoint</code></th><td>Poll the setpoint buttons</td><td>200 ms</td></tr>
    <tr><th scope="row"><code>ledToggle</code></th><td>Toggle the heartbeat LED</td><td>250 ms</td></tr>
    <tr><th scope="row"><code>servoTask</code></th><td>Exercise the servo</td><td>Undocumented</td></tr>
  </tbody></table></div>
  <details class="artifact"><summary>FreeRTOS task notes <span aria-hidden="true">+</span></summary><figure><img src="assets/stm32/rtos_task_breakdown.png" alt="Task notes for the motor controller, keypad and display, setpoint buttons, LED, and servo." loading="lazy"></figure></details>
</section>
<section id="tuning">
  <h2>Runtime PID tuning</h2>
  <p>The LCD prompted me for the proportional, integral, and derivative gains in turn. As I entered each value, the keypad task updated the shared gain inside a FreeRTOS critical section and displayed the new setting. I could then step the target angle and observe the motor’s response without reflashing the board.</p>
</section>
<section id="evidence">
  <h2>Step response and timing jitter</h2>
  <p>I did not measure the motor’s step response or control-loop jitter before returning the hardware kit. To characterize both, I would log timestamped setpoints, encoder positions, and drive commands over UART. A setpoint step would show how long the shaft took to settle. The intervals between updates would show how closely the task followed its configured 15 ms period.</p>
  <p>I would also try triggering the PID task from a periodic timer and limiting integral buildup while the PWM output is saturated.</p>
</section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="resp_ecmo_monitoring.html"><h2>TeleLine: gas-flow sensing<br>&amp; data acquisition</h2><span aria-hidden="true">↗</span></a><p>Timer-driven sampling, telemetry, and reference-instrument testing.</p></section>
