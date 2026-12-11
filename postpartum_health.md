---
layout: portfolio
project_stylesheet: project-evidence
title: Environmental sensing for a home-health prototype
description: Indoor air sensing for the Fourth Trimester Health prototype, with a Pico 2 W sensor node and a Raspberry Pi 5 receiver.
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell air-quality-hero"><div><p class="eyebrow">Fourth Trimester Health</p><h1>Environmental sensing<br>for home health</h1>
<p class="case-intro">Our team developed a home-health prototype with several sensing stations. I worked on the sensor hardware and firmware for indoor air monitoring and wrote the Raspberry Pi receiver that pairs particulate and gas readings for upload to DynamoDB.</p>
<div class="tags"><span>Python</span><span>Pico 2 W</span><span>Raspberry Pi 5</span><span>Wi-Fi / HTTP</span><span>DynamoDB</span></div>
<div class="hero-actions"><a class="button primary" href="https://github.com/CMU-RPCS-2025/Environmental_HW_FW/tree/tianyi_PMCO2_wifi_cloud">Sensor and receiver code <span aria-hidden="true">↗</span></a><a class="text-link" href="https://github.com/CMU-RPCS-2025/Environmental_HW_FW">Team repository <span aria-hidden="true">↗</span></a></div></div></section>
<section class="project-overview shell" aria-labelledby="environment-path"><div class="section-heading"><div><h2 id="environment-path">From a sensor reading to a database record</h2></div></div><div class="data-flow"><div><span class="eyebrow">Sensor node</span><h3>Pico 2 W</h3><p>PMSA003I + MQ-135</p></div><span aria-hidden="true">→</span><div><span class="eyebrow">Wi-Fi / HTTP</span><h3>Raspberry Pi 5</h3><p>Flask receiver</p></div><span aria-hidden="true">→</span><div><span class="eyebrow">Periodic upload</span><h3>DynamoDB</h3><p>Timestamped records</p></div></div></section>
<div class="case-body shell"><aside class="case-nav" aria-label="On this page"><p class="eyebrow">On this page</p><a href="#section-1">Sensor node and base station</a><a href="#section-2">Hardware and wireless selection</a><a href="#section-3">Receiving and storing readings</a><a href="#section-4">Interpreting a record</a><a href="#section-5">Parts, drivers, and wiring</a></aside><div class="case-sections">
<section id="section-1"><h2>Sensor node and base station</h2>
<p>The Pico 2 W reads particle counts and mass concentrations from a PMSA003I and samples the output of an MQ-135 gas sensor. It sends both sets of readings to the team’s Raspberry Pi 5 base station over Wi-Fi.</p>
<div class="table-scroll receiver-comparison"><table>
  <caption>Base-station design and implementation</caption>
  <thead><tr><th scope="col">Function</th><th scope="col">Early design</th><th scope="col">PM/gas prototype</th></tr></thead>
  <tbody>
    <tr><th scope="row">Incoming readings</th><td>MQTT subscription</td><td>HTTP requests to a Flask endpoint</td></tr>
    <tr><th scope="row">Local storage</th><td>Buffer of incoming readings</td><td>Latest reading from each sensor, held in memory</td></tr>
  </tbody>
</table></div>
<p>The team’s separate Enviro+ implementation uses MQTT. <a href="assets/postpartum/architecture_overview.png">See the original architecture drawing</a>.</p>
</section>
<section id="section-2"><h2>Hardware and wireless selection</h2>
<p>We selected the two boards for different workloads. The base station needed to run a web server and a database client. The sensor node needed interfaces for both sensors and a wireless link for short messages. We compared cost, power requirements, and available interfaces before choosing the Pi 5 for the receiver and the Pico 2 W for the sensor node.</p>
<div class="table-scroll wireless-comparison"><table>
  <caption>Our estimates of bandwidth and energy efficiency during protocol selection</caption>
  <thead><tr><th scope="col">Protocol</th><th scope="col">Bandwidth</th><th scope="col">Energy efficient?</th></tr></thead>
  <tbody>
    <tr><th scope="row">Wi-Fi</th><td>High</td><td>No</td></tr>
    <tr><th scope="row">Bluetooth LE</th><td>Moderate (2 Mbps)</td><td>Yes</td></tr>
    <tr><th scope="row">Zigbee</th><td>250 kbps</td><td>Yes</td></tr>
    <tr><th scope="row">LoRa</th><td>27 kbps</td><td>Yes</td></tr>
  </tbody>
</table></div>
<p><a href="assets/postpartum/wireless_protocol_matrix.png">Full wireless design matrix</a> · <a href="assets/postpartum/design_matrices.xlsx">Controller, sensor and wireless comparisons (Excel)</a></p></section>
<section id="section-3"><h2>Receiving and storing readings</h2>
<p>I wrote a Flask endpoint that updates the latest reading from each sensor. Once both sensors have reported, a background task periodically combines their values into a DynamoDB record. The receiver converts the numeric fields to Python <code>Decimal</code> values, including particle counts, mass concentrations, and gas-sensor calibration fields. The table uses <code>device_id</code> as its partition key and <code>timestamp</code> as its sort key.</p>
<p>The receiver logs failed uploads, but it has no persistent retry queue. An outage can therefore leave a gap in the stored readings.</p></section>
<section id="section-4"><h2>Interpreting a record</h2>
<p>The receiver assigns one timestamp when it prepares the combined record. The sensors update independently, so a new particle count can appear alongside a gas reading from an earlier sample. As a result, successive records can contain the same gas sample under different timestamps.</p>
<p>The MQ-135 responds to several gases, so a change in its output cannot identify which gas changed. We did not validate the sensor against a reference CO₂ instrument or evaluate the prototype for clinical use.</p></section>
<section id="section-5"><h2>Parts, drivers, and wiring</h2>
<details class="artifact"><summary>Parts budget, drivers, and sensor comparisons<span aria-hidden="true">+</span></summary><div class="artifact-content">
<h3>Parts budget</h3>
<figure class="case-picture"><a href="assets/postpartum/procurement_list.png" aria-label="Enlarge the parts budget"><img src="assets/postpartum/procurement_list.png" alt="Team budget listing components, quantities, and unit prices." loading="lazy"></a><figcaption>We budgeted $120 for one Raspberry Pi 5 and $7 each for two Pico 2 W boards.</figcaption></figure>
<p><a href="assets/postpartum/procurement_list.xlsx">Procurement workbook</a></p>
<h3>Sensor drivers</h3>
<figure class="case-picture"><a href="assets/postpartum/software_libraries.png" aria-label="Enlarge the sensor driver inventory"><img src="assets/postpartum/software_libraries.png" alt="Software inventory pairing sensor libraries with their target platforms." loading="lazy"></a><figcaption>We compared CircuitPython and Arduino libraries for the particulate sensor when evaluating controller options.</figcaption></figure>
<p><a href="assets/postpartum/software_libraries.xlsx">Software inventory workbook</a></p>
<h3>Gas sensor comparison</h3>
<figure class="case-picture"><a href="assets/postpartum/air_quality_sensor_matrix.png" aria-label="Enlarge the gas sensor comparison"><img src="assets/postpartum/air_quality_sensor_matrix.png" alt="Comparison of six MQ sensor models and the substances each detects." loading="lazy"></a><figcaption>We compared six MQ sensors by the gases each responds to. For particulate measurements, we used a separate optical sensor, the PMSA003I.</figcaption></figure>
</div></details>
<p><a href="assets/postpartum/pico_wiring_pm_mq135.drawio">Pico wiring diagram (draw.io)</a> · <a href="assets/postpartum/topology_mqtt.drawio">Early MQTT system diagram (draw.io)</a></p></section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="stm32_freertos.html"><h2>STM32 firmware &amp; motor control</h2><span aria-hidden="true">↗</span></a><p>PCB layout, board bring-up, C drivers, and FreeRTOS motor control.</p></section>
