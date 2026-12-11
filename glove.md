---
layout: portfolio
project_stylesheet: project-evidence
title: Gesture-classification glove
description: A glove that classifies six hand gestures on an ESP32-S3 using muscle activity, finger flexion, and hand motion without a camera.
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell photo-hero case-hero--photo-first"><div class="case-heading">
<p class="eyebrow">Embedded machine learning</p>
<h1>Gesture-classification<br>glove</h1>
</div>
<figure class="case-picture prototype-photo"><a href="assets/glove/class-prototype.jpeg" aria-label="Enlarge the glove prototype photo"><img src="assets/glove/class-prototype.jpeg" width="688" height="914" alt="Two flex sensors on the fingers of the glove connect to breadboards mounted along the wrist."></a><figcaption>We used this prototype to record the gestures for our Embedded Machine Learning course.</figcaption></figure>
<div class="case-description">
<p class="case-intro">Our team built a glove that classifies six gestures from forearm muscle activity, finger flexion, and hand motion. I contributed to the C firmware and sensor wiring, collected training data, and helped evaluate and deploy the classifier on the ESP32-S3.</p>
<div class="tags"><span>C</span><span>ESP32-S3</span><span>EMG &amp; motion sensing</span><span>Edge Impulse</span></div>
</div></section>
<section class="project-overview shell" aria-labelledby="inference-title"><div class="section-heading"><div><h2 id="inference-title">From sensor samples to a gesture label</h2></div></div><div class="data-flow inference-flow"><div><span class="eyebrow">Sample</span><h3>100 Hz</h3><p>Sensor sampling rate</p></div><span aria-hidden="true">→</span><div><span class="eyebrow">Window</span><h3>1,000 ms</h3><p>New window every 300 ms</p></div><span aria-hidden="true">→</span><div><span class="eyebrow">Classify</span><h3>ESP32-S3</h3><p>Return <code>UNCERTAIN</code> at low confidence</p></div></div></section>
<div class="case-body shell"><aside class="case-nav" aria-label="On this page"><p class="eyebrow">On this page</p><a href="#section-1">Sensor inputs</a><a href="#section-2">Gesture classification</a><a href="#section-3">Classification errors</a><a href="#section-4">Revised hardware</a><a href="#section-5">Proposed evaluation</a></aside><div class="case-sections">
<section id="section-1"><h2>Sensor inputs</h2>
<p>We designed the glove as a gesture input for assistive communication. Two flex sensors measured finger bend, and surface electromyography (EMG) electrodes measured forearm muscle activity. An inertial measurement unit (IMU) and a magnetometer tracked movement and orientation. I connected the sensors to the microcontroller’s analog inputs and I²C bus and documented their calibration procedures.</p>
<details class="artifact"><summary>Sensor connections<span aria-hidden="true">+</span></summary><div class="artifact-content"><figure class="case-picture"><a href="assets/glove/demo_page_03.png" aria-label="Enlarge the sensor interface diagram"><img src="assets/glove/demo_page_03.png" alt="Flex, muscle, and motion sensors feed a microcontroller connected to a computer over USB." loading="lazy"></a><figcaption>The ESP32-S3 ran the classifier and sent its predictions over USB for display on the laptop.</figcaption></figure></div></details>
<details class="artifact"><summary>Glove assembly<span aria-hidden="true">+</span></summary><div class="artifact-content"><figure class="case-picture"><a href="assets/glove/demo_page_07.png" aria-label="Enlarge the glove assembly photograph"><img src="assets/glove/demo_page_07.png" alt="A participant wears the instrumented glove beside the laptop used for the demonstration." loading="lazy"></a><figcaption>We sewed several versions of the glove as the sensor layout changed.</figcaption></figure></div></details>
</section>
<section id="section-2"><h2>Gesture classification</h2>
<p>Several gestures produced similar signals in our early recordings. The six gestures we selected were hello, goodbye, please, thank you, yes, and I love you. To represent the intervals between gestures, we also recorded the hand at rest (<code>IDLE</code>) and movements outside that vocabulary (<code>OTHER</code>).</p>
<p>We recorded at least 50 samples per gesture and used Edge Impulse to extract spectral features from one-second windows. Consecutive windows overlap, so the firmware enforces a cooldown between repeated outputs. We did not measure the end-to-end delay between a gesture and its appearance on the display.</p>
<details class="artifact"><summary>Training the classifier in Edge Impulse<span aria-hidden="true">+</span></summary><div class="artifact-content"><figure class="case-picture"><a href="assets/glove/demo_page_04.png" aria-label="Enlarge the Edge Impulse implementation slide"><img src="assets/glove/demo_page_04.png" alt="Slide outlining data collection, spectral analysis, classification, and the demonstration interface." loading="lazy"></a><figcaption>Each training window included all sensor channels. The classifier used their frequency-domain features to assign one of eight labels.</figcaption></figure></div></details>
</section>
<section id="section-3"><h2>Classification errors on held-out recordings</h2>
<p>The prototype with flex sensors classified <strong>93.06%</strong> of the held-out recordings correctly. The errors had different consequences for the wearer. The glove reported <code>GOODBYE</code> for 12% of the ordinary movements labeled <code>OTHER</code>. For <code>PLEASE</code>, it recognized 88% of the samples and returned <code>UNCERTAIN</code> for the remaining 12%.</p>
<div class="gesture-matrix" role="region" aria-label="Held-out gesture classification results" tabindex="0">
  <table>
    <caption>Held-out test results. Rows identify the recorded class and columns identify the predicted output. Percentages are relative to each row. A dash indicates 0%.</caption>
    <thead><tr><th scope="col">Actual</th><th scope="col"><span>I love you</span></th><th scope="col"><span>Goodbye</span></th><th scope="col"><span>Hello</span></th><th scope="col"><span>Idle</span></th><th scope="col"><span>Other</span></th><th scope="col"><span>Please</span></th><th scope="col"><span>Thank you</span></th><th scope="col"><span>Yes</span></th><th scope="col"><span>Uncertain</span></th></tr></thead>
    <tbody>
    <tr><th scope="row">I love you</th><td class="hit">100</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td></tr>
    <tr><th scope="row">Goodbye</th><td>–</td><td class="hit">89.5</td><td>–</td><td>–</td><td class="miss">5.3</td><td>–</td><td>–</td><td>–</td><td class="miss">5.3</td></tr>
    <tr><th scope="row">Hello</th><td>–</td><td>–</td><td class="hit">100</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td></tr>
    <tr><th scope="row">Idle</th><td>–</td><td>–</td><td>–</td><td class="hit">95.2</td><td>–</td><td>–</td><td>–</td><td>–</td><td class="miss">4.8</td></tr>
    <tr><th scope="row">Other</th><td>–</td><td class="miss">12</td><td>–</td><td>–</td><td class="hit">76</td><td class="miss">4</td><td class="miss">4</td><td>–</td><td class="miss">4</td></tr>
    <tr><th scope="row">Please</th><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td class="hit">88</td><td>–</td><td>–</td><td class="miss">12</td></tr>
    <tr><th scope="row">Thank you</th><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td class="hit">100</td><td>–</td><td>–</td></tr>
    <tr><th scope="row">Yes</th><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td>–</td><td class="hit">100</td><td>–</td></tr>
    </tbody>
  </table>
</div>
<p><a href="assets/glove/confusion_matrix.png">Original Edge Impulse matrix</a> · <a href="assets/glove/demo_page_06.png">Test results slide</a></p>
<details class="artifact"><summary>Validation results<span aria-hidden="true">+</span></summary><div class="artifact-content"><figure class="case-picture"><a href="assets/glove/demo_page_05.png" aria-label="Enlarge the validation results"><img src="assets/glove/demo_page_05.png" alt="Validation confusion matrix and loss from the original class prototype." loading="lazy"></a><figcaption>On the validation set, the classifier achieved 94.6% accuracy and a loss of 0.17. It correctly classified 75% of the movements labeled <code>OTHER</code>.</figcaption></figure></div></details>
<p><a href="assets/glove/Demo.pdf">Course presentation (PDF)</a></p></section>
<section id="section-4"><h2>Revised hardware</h2>
<p>After the course, I removed both flex sensors and replaced the IMU’s internal magnetometer with an external MMC5983MA. In the revised glove, a Seeed XIAO ESP32-S3 reads the Grove EMG Detector through an ADS1115 analog-to-digital converter. An MPU-9255 measures acceleration and angular velocity. I have not published accuracy results for this configuration.</p></section>
<section id="section-5"><h2>Proposed tests across sessions and wearers</h2>
<p>Electrode placement can shift each time someone puts on the glove. Movement can introduce noise into the EMG signal, and nearby magnetic objects can distort orientation estimates. To test sensitivity to those changes, I would hold out an entire recording session, then repeat the evaluation with a wearer excluded from training. Alongside precision and recall for each gesture, I would report how often the glove assigns a gesture to an ordinary movement.</p></section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="postpartum_health.html"><h2>Environmental sensing for home health</h2><span aria-hidden="true">↗</span></a><p>Wi-Fi data collection, a Raspberry Pi receiver, and DynamoDB logging.</p></section>
