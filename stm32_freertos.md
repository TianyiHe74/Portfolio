---
layout: portfolio
title: STM32 firmware & motor control
description: "I laid out and assembled an STM32 board and wrote FreeRTOS firmware for closed-loop motor position control with keypad-adjustable PID gains."
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell">
  <p class="eyebrow">CMU 18-349 / Introduction to Embedded Systems</p>
  <h1>STM32 firmware<br>&amp; motor control</h1>
  <p class="case-intro">I laid out and assembled an STM32 board and wrote its C firmware to control the position of a DC motor. A FreeRTOS task uses quadrature encoder feedback to drive the shaft to a target angle. At the bench, I stepped the target with two pushbuttons and tuned the PID gains from a keypad while the controller was running.</p>
  <div class="tags"><span>STM32 / Cortex-M</span><span>C</span><span>FreeRTOS</span><span>PCB bring-up</span></div>
</section>

<section class="loop-section shell" aria-labelledby="loop-title">
  <div class="loop-heading"><h2 id="loop-title">Encoder feedback and motor drive</h2></div>
  <div class="loop-explorer">
    <div class="loop-diagram"><img src="assets/stm32/control-study.svg" width="540" height="340" alt="An encoder feeds the measured shaft position back to the PID task. The task sets the motor’s PWM duty cycle and direction."></div>
    <div class="explorer-detail">
      <div class="loop-tabs" role="tablist" aria-label="Control-loop stages"><button id="tab-feedback" role="tab" aria-selected="true" aria-controls="panel-feedback" data-stage="feedback">Feedback</button><button id="tab-control" role="tab" aria-selected="false" aria-controls="panel-control" data-stage="control" tabindex="-1">Control</button><button id="tab-drive" role="tab" aria-selected="false" aria-controls="panel-drive" data-stage="drive" tabindex="-1">Drive</button></div>
      <div id="panel-feedback" class="stage-panel" role="tabpanel" aria-labelledby="tab-feedback" tabindex="0"><h3>Shaft position from encoder counts</h3><p>An external interrupt handler decodes the quadrature encoder. One revolution spans 1,200 ticks. As the shaft turns forward through zero, the counter wraps from 1,199 to 0.</p></div>
      <div id="panel-control" class="stage-panel" role="tabpanel" aria-labelledby="tab-control" tabindex="0" hidden><h3>Position error at the zero crossing</h3><p>The two setpoint buttons move the target forward or backward by 200 ticks (60°). The PID task uses the shorter path to the target. For example, when the encoder reads 1,150 and the target is zero, the signed error is +50 ticks.</p></div>
      <div id="panel-drive" class="stage-panel" role="tabpanel" aria-labelledby="tab-drive" tabindex="0" hidden><h3>Motor direction and PWM</h3><p>The sign of the PID output determines the direction commanded on IN1 and IN2. The firmware limits the PWM duty command to 14–90 outside the deadband and turns off the drive when the position error is 30 ticks or less in either direction.</p></div>
    </div>
  </div>
</section>

<div class="case-body shell"><aside class="case-nav" aria-label="On this page"><p class="eyebrow">On this page</p><a href="#hardware">Board and drivers</a><a href="#timing">Task timing</a><a href="#tuning">PID tuning</a><a href="#evidence">Proposed measurements</a></aside><div class="case-sections">
<section id="hardware">
  <h2>Board bring-up and peripheral drivers</h2>
  <p>The course supplied the circuit schematic. I captured it, designed the PCB layout, and assembled the board. During bring-up I used a bench power supply, multimeter, and oscilloscope to check the board’s power and peripheral signals.</p>
  <p>I wrote C drivers for external interrupts, timers, PWM, UART, I²C, and the ADC. The motor controller brought several of those drivers together. The encoder generated interrupts, a timer generated the motor PWM, and a UART link at 115,200 baud carried debug output. The board also supported a servo, keypad, and LCD.</p>
  <details class="artifact"><summary>Board interface notes <span aria-hidden="true">+</span></summary><figure><img src="assets/stm32/system_block_diagram.png" alt="Wiring and signal notes for the encoder interrupt, PWM motor driver, buttons, keypad, LCD, and debug UART." loading="lazy"></figure></details>
</section>
<section id="timing">
  <h2>FreeRTOS task timing</h2>
  <p>I configured the PID task for a 15 ms sample interval and assigned keypad entry and LCD updates to a separate task. That let the display refresh once per second while the motor controller continued to update its drive command.</p>
  <div class="table-scroll"><table><caption>FreeRTOS tasks created in <code>lab6_main</code></caption><thead><tr><th scope="col">Task</th><th scope="col">Function</th><th scope="col">Configured interval</th></tr></thead><tbody>
    <tr><th scope="row"><code>PIDControl</code></th><td>Calculate the motor command from position error</td><td>15 ms sample interval</td></tr>
    <tr><th scope="row"><code>pid</code></th><td>Read gains from the keypad and update the LCD</td><td>1,000 ms LCD refresh</td></tr>
    <tr><th scope="row"><code>changeSetpoint</code></th><td>Poll the setpoint buttons</td><td>200 ms</td></tr>
    <tr><th scope="row"><code>ledToggle</code></th><td>Toggle the heartbeat LED</td><td>250 ms</td></tr>
    <tr><th scope="row"><code>servoTask</code></th><td>Move the servo for testing</td><td>Interval not recorded</td></tr>
  </tbody></table></div>
  <details class="artifact"><summary>Original task notes <span aria-hidden="true">+</span></summary><figure><img src="assets/stm32/rtos_task_breakdown.png" alt="Task notes describing the 15 ms position-control loop, keypad gain updates, setpoint buttons, heartbeat LED, and servo test." loading="lazy"></figure></details>
</section>
<section id="tuning">
  <h2>PID tuning from the keypad</h2>
  <p>The LCD prompted me for the proportional, integral, and derivative gains in sequence. After each entry, the keypad task updated the shared gain inside a FreeRTOS critical section and displayed the new value. I could then step the target angle and observe the motor’s response without reflashing the board.</p>
</section>
<section id="evidence">
  <h2>Proposed measurements of settling time and jitter</h2>
  <p>I observed the motor during tuning but did not record its step response or measure timing jitter before returning the hardware kit. To measure both, I would record a timestamp, setpoint, encoder position, and drive command at each control update and send the records over UART. After a setpoint change, the position trace would give the settling time. The timestamps would show how much the interval between updates varied around 15 ms.</p>
  <p>With those measurements, I would compare the current task schedule with a periodic timer trigger. I would also test whether limiting integral buildup during PWM saturation improves the motor’s response.</p>
</section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="resp_ecmo_monitoring.html"><h2>TeleLine gas-flow sensing</h2><span aria-hidden="true">↗</span></a><p>Timer-driven sampling and comparison with a reference flow meter.</p></section>
