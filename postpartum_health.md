---
layout: portfolio
project_stylesheet: project-evidence
title: Environmental sensing for a home-health prototype
description: How our Fourth Trimester Health prototype recorded indoor particle and gas readings from a Pico 2 W.
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell air-quality-hero"><div><p class="eyebrow">Fourth Trimester Health</p><h1>Environmental sensing<br>for home health</h1>
<p class="case-intro">Our team built a home-health prototype with several sensing stations. I worked on the hardware and firmware for indoor air measurements and wrote the Raspberry Pi receiver that stored the particle and gas readings.</p>
<div class="tags"><span>Python</span><span>Pico 2 W</span><span>Raspberry Pi 5</span><span>Wi-Fi / HTTP</span><span>DynamoDB</span></div>
<div class="hero-actions"><a class="button primary" href="https://github.com/CMU-RPCS-2025/Environmental_HW_FW/tree/tianyi_PMCO2_wifi_cloud">PM/gas implementation <span aria-hidden="true">↗</span></a><a class="text-link" href="https://github.com/CMU-RPCS-2025/Environmental_HW_FW">Team repository <span aria-hidden="true">↗</span></a></div></div></section>
<section class="project-overview shell" aria-labelledby="environment-path"><div class="section-heading"><div><h2 id="environment-path">From a sensor reading to a database record</h2></div></div><div class="data-flow"><div><span class="eyebrow">Sensor node</span><h3>Pico 2 W</h3><p>PMSA003I + MQ-135</p></div><span aria-hidden="true">→</span><div><span class="eyebrow">Wi-Fi / HTTP</span><h3>Raspberry Pi 5</h3><p>Flask receiver</p></div><span aria-hidden="true">→</span><div><span class="eyebrow">Periodic upload</span><h3>DynamoDB</h3><p>Timestamped records</p></div></div></section>
<div class="case-body shell"><aside class="case-nav" aria-label="On this page"><p class="eyebrow">On this page</p><a href="#section-1">The environmental station</a><a href="#section-2">Choosing the hardware</a><a href="#section-3">Receiving and storing readings</a><a href="#section-4">Interpreting a record</a><a href="#section-5">Parts, drivers and wiring</a></aside><div class="case-sections">
<section id="section-1"><h2>The environmental station</h2>
<p>The Pico 2 W reads two sensors. The PMSA003I reports airborne particle counts and mass concentrations. The MQ-135 responds to several gases. We used both to capture different changes in the air in a room. The larger system collected readings from several stations at a single Raspberry Pi 5.</p>
<div class="table-scroll receiver-comparison"><table>
  <caption>What changed at the Raspberry Pi base station</caption>
  <thead><tr><th scope="col">Receiver</th><th scope="col">Early design</th><th scope="col">PM/gas prototype</th></tr></thead>
  <tbody>
    <tr><th scope="row">Incoming readings</th><td>Subscribe to MQTT messages</td><td>Accept HTTP requests in Flask</td></tr>
    <tr><th scope="row">Local storage</th><td>Buffer incoming readings</td><td>Keep the latest value from each sensor in memory</td></tr>
  </tbody>
</table></div>
<p>The team’s separate Enviro+ implementation uses MQTT. <a href="assets/postpartum/architecture_overview.png">See the original architecture drawing</a>.</p>
</section>
<section id="section-2"><h2>Choosing the hardware</h2>
<p>The base station had to run a web server and a database client. The boards placed near the sensors only needed to read their inputs and send small messages over Wi-Fi. We compared cost, power, and available interfaces for those two jobs and used the Pi 5 at the base station and a Pico 2 W at the PM/gas node.</p>
<div class="table-scroll wireless-comparison"><table>
  <caption>Wireless options in our design notes · team estimates</caption>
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
<p>My Flask receiver keeps the most recent reading from each sensor. Once both have reported, a periodic task writes their values to DynamoDB. Each record includes particle counts, concentrations, the gas-sensor reading and its calibration fields. The receiver converts numeric values into types DynamoDB accepts. The table groups records by <code>device_id</code> and sorts them by <code>timestamp</code>.</p>
<p>If an upload fails, the receiver logs the failure. It has no persistent queue for retrying that record, so a network outage can leave a gap in the history.</p></section>
<section id="section-4"><h2>Interpreting a record</h2>
<p>The two sensors update independently. If a new particle count arrives while the gas reading is still the same, the next database record pairs a new value with an older one. Its single timestamp therefore cannot tell us whether two changes happened at the same instant.</p>
<p>The MQ-135’s response is also affected by more than one gas. We did not validate it against a reference CO₂ instrument or evaluate the prototype for clinical use.</p></section>
<section id="section-5"><h2>Parts, drivers and wiring</h2>
<details class="artifact"><summary>Hardware comparisons and workbooks<span aria-hidden="true">+</span></summary><div class="artifact-content">
<h3>Parts budget</h3>
<figure class="case-picture"><a href="assets/postpartum/procurement_list.png" aria-label="Enlarge image: Excerpt from the team’s component procurement list."><img src="assets/postpartum/procurement_list.png" alt="Excerpt from the team’s component procurement list." loading="lazy"></a><figcaption>Our budget listed one Raspberry Pi 5 at $120 and two Pico 2 W boards at $7 each.</figcaption></figure>
<p><a href="assets/postpartum/procurement_list.xlsx">Procurement workbook</a></p>
<h3>Sensor drivers</h3>
<figure class="case-picture"><a href="assets/postpartum/software_libraries.png" aria-label="Enlarge image: Software inventory pairing sensor drivers with their target boards."><img src="assets/postpartum/software_libraries.png" alt="Software inventory pairing sensor drivers with their target boards." loading="lazy"></a><figcaption>We tracked the particulate-sensor libraries for CircuitPython and Arduino separately so the board and driver could be selected together.</figcaption></figure>
<p><a href="assets/postpartum/software_libraries.xlsx">Software inventory workbook</a></p>
<h3>Gas sensor comparison</h3>
<figure class="case-picture"><a href="assets/postpartum/air_quality_sensor_matrix.png" aria-label="Enlarge image: Comparison of six MQ gas sensors and the substances they respond to."><img src="assets/postpartum/air_quality_sensor_matrix.png" alt="Comparison of six MQ gas sensors and the substances they respond to." loading="lazy"></a><figcaption>None of the six MQ sensors we compared measures particulate matter. We used the PMSA003I for that reading.</figcaption></figure>
</div></details>
<p><a href="assets/postpartum/pico_wiring_pm_mq135.drawio">Pico wiring diagram (draw.io)</a> · <a href="assets/postpartum/topology_mqtt.drawio">Early MQTT system diagram (draw.io)</a></p></section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="stm32_freertos.html"><h2>STM32 firmware &amp; motor control</h2><span aria-hidden="true">↗</span></a><p>PCB layout, board bring-up, C drivers, and FreeRTOS motor control.</p></section>
