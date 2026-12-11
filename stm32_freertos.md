---
layout: portfolio
title: STM32 firmware & motor control
description: "An STM32 motor position controller with quadrature encoder feedback and PID gains that I could adjust from the board’s keypad."
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell">
  <p class="eyebrow">CMU 18-349 / Introduction to Embedded Systems</p>
  <h1>STM32 firmware<br>&amp; motor control</h1>
  <p class="case-intro">I built an STM32 board that turns a DC motor to a target angle. I could set the angle with two buttons and change the PID gains from a keypad while the controller was running.</p>
  <div class="tags"><span>STM32 / Cortex-M</span><span>C</span><span>FreeRTOS</span><span>PCB bring-up</span></div>
</section>

<section class="loop-section shell" aria-labelledby="loop-title">
  <div class="loop-heading"><h2 id="loop-title">How the motor finds its target</h2></div>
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
  <p>The motor controller used a 15 ms sample interval. I put keypad entry and LCD updates in a separate FreeRTOS task so they could run on a slower schedule.</p>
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
  <h2>Changing the gains at the bench</h2>
  <p>The LCD prompted me for the proportional, integral, and derivative gains in turn. As I entered each value, the keypad task updated the shared gain inside a FreeRTOS critical section and displayed the new setting. I could then step the target angle and observe the motor’s response without reflashing the board.</p>
</section>
<section id="evidence">
  <h2>Measuring timing and position response</h2>
  <p>I returned the hardware kit without a step-response trace or a measurement of control-loop jitter. With the board back on the bench, I would log the setpoint, encoder position, and drive command over UART with a timestamp for each update. One setpoint change would show both how the shaft settled and how closely the task followed its 15 ms interval.</p>
  <p>I would also try triggering the PID task from a periodic timer and limiting integral buildup while the PWM output is saturated.</p>
</section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="resp_ecmo_monitoring.html"><h2>TeleLine: gas-flow sensing<br>&amp; data acquisition</h2><span aria-hidden="true">↗</span></a><p>Timer-driven sampling, telemetry, and reference-instrument testing.</p></section>
