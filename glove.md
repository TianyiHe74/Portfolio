---
layout: portfolio
project_stylesheet: project-evidence
title: Gesture-classification glove
description: A camera-free glove that recognizes six gestures from muscle activity, finger bend and hand motion.
---

<div class="shell"><a class="back-link" href="index.html#projects"><span aria-hidden="true">←</span> All projects</a></div>
<section class="case-hero shell photo-hero case-hero--photo-first"><div class="case-heading">
<p class="eyebrow">Embedded machine learning</p>
<h1>Gesture-classification<br>glove</h1>
</div>
<figure class="case-picture prototype-photo"><a href="assets/glove/class-prototype.jpeg" aria-label="Enlarge the glove prototype photo"><img src="assets/glove/class-prototype.jpeg" width="688" height="914" alt="The glove on a hand, with two finger-bend sensors wired to breadboards along the wrist."></a><figcaption>The glove we wore to record gestures for our Embedded Machine Learning course.</figcaption></figure>
<div class="case-description">
<p class="case-intro">Our team built a glove that classifies six gestures from forearm muscle activity, finger flexion and hand motion. I contributed to the C firmware and sensor wiring, collected training data, and helped evaluate and deploy the classifier on the ESP32-S3.</p>
<div class="tags"><span>C</span><span>ESP32-S3</span><span>EMG &amp; motion sensing</span><span>Edge Impulse</span></div>
</div></section>
<section class="project-overview shell" aria-labelledby="inference-title"><div class="section-heading"><div><h2 id="inference-title">How the glove makes a prediction</h2></div></div><div class="data-flow inference-flow"><div><span class="eyebrow">Sample</span><h3>100 Hz</h3><p>Across the sensor channels</p></div><span aria-hidden="true">→</span><div><span class="eyebrow">Window</span><h3>1,000 ms</h3><p>Advance by 300 ms</p></div><span aria-hidden="true">→</span><div><span class="eyebrow">Classify</span><h3>On the glove</h3><p>Report a gesture when confidence is high enough</p></div></div></section>
<div class="case-body shell"><aside class="case-nav" aria-label="On this page"><p class="eyebrow">On this page</p><a href="#section-1">Sensor inputs</a><a href="#section-2">Gesture classification</a><a href="#section-3">Classification errors</a><a href="#section-4">Revised hardware</a><a href="#section-5">Cross-session testing</a></aside><div class="case-sections">
<section id="section-1"><h2>Sensor inputs</h2>
<p>Our aim was to use hand gestures as an input for assistive communication. Two flex sensors measured how far two fingers bent. Electrodes picked up electrical activity in the forearm muscles (EMG), and an inertial measurement unit and magnetometer tracked hand motion and orientation. I connected the sensors to the microcontroller through its analog inputs and I²C bus and documented how to calibrate them.</p>
<details class="artifact"><summary>Sensor wiring<span aria-hidden="true">+</span></summary><div class="artifact-content"><figure class="case-picture"><a href="assets/glove/demo_page_03.png" aria-label="Enlarge image: Schematic of the muscle, finger-bend and motion sensors connected to the ESP32-S3."><img src="assets/glove/demo_page_03.png" alt="Schematic of the muscle, finger-bend and motion sensors connected to the ESP32-S3." loading="lazy"></a><figcaption>The classifier ran on the microcontroller. A USB connection carried its output to the computer for the demo.</figcaption></figure></div></details>
<details class="artifact"><summary>The glove on the demo bench<span aria-hidden="true">+</span></summary><div class="artifact-content"><figure class="case-picture"><a href="assets/glove/demo_page_07.png" aria-label="Enlarge image: Photograph of the sewn glove and its electronics connected to a laptop."><img src="assets/glove/demo_page_07.png" alt="Photograph of the sewn glove and its electronics connected to a laptop." loading="lazy"></a><figcaption>We sewed several versions of the glove as the sensor layout changed.</figcaption></figure></div></details>
</section>
<section id="section-2"><h2>Gesture classification</h2>
<p>Some candidate gestures produced similar sensor signals in our early recordings. Our final vocabulary consisted of hello, goodbye, please, thank you, yes and I love you. We also recorded still hands (<code>IDLE</code>) and other movements (<code>OTHER</code>) so the glove could recognize when the wearer was between gestures.</p>
<p>We recorded at least 50 samples per gesture, cut the recordings into one-second windows and used Edge Impulse to extract frequency-domain features. On the glove, the classifier can return <code>UNCERTAIN</code> for a low-confidence window. A cooldown prevents overlapping windows from producing the same output repeatedly. We did not measure the full delay from a hand movement to the displayed result.</p>
<details class="artifact"><summary>Recording and training workflow<span aria-hidden="true">+</span></summary><div class="artifact-content"><figure class="case-picture"><a href="assets/glove/demo_page_04.png" aria-label="Enlarge image: Diagram of data collection, signal processing, model training and deployment."><img src="assets/glove/demo_page_04.png" alt="Diagram of data collection, signal processing, model training and deployment." loading="lazy"></a><figcaption>We used spectral features from all sensor channels to train the model.</figcaption></figure></div></details>
</section>
<section id="section-3"><h2>Classification errors on held-out recordings</h2>
<p>The class prototype with flex sensors achieved <strong>93.06% accuracy</strong> on held-out recordings. The confusion matrix distinguishes false gesture outputs from low-confidence predictions. The classifier labeled 12% of <code>OTHER</code> samples as <code>GOODBYE</code>, turning an ordinary movement into a word. It correctly recognized 88% of <code>PLEASE</code> samples and returned <code>UNCERTAIN</code> for the remaining 12%.</p>
<div class="gesture-matrix" role="region" aria-label="Gesture classification results" tabindex="0">
  <table>
    <caption>Held-out test results. Each row shows how the glove classified samples of one actual gesture, in percent. A dash means zero.</caption>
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
<p><a href="assets/glove/confusion_matrix.png">Original Edge Impulse matrix</a> · <a href="assets/glove/demo_page_06.png">Class test slide</a></p>
<details class="artifact"><summary>Validation results<span aria-hidden="true">+</span></summary><div class="artifact-content"><figure class="case-picture"><a href="assets/glove/demo_page_05.png" aria-label="Enlarge the validation results"><img src="assets/glove/demo_page_05.png" alt="Validation confusion matrix and loss from the original class prototype." loading="lazy"></a><figcaption>Validation accuracy was 94.6%, with a loss of 0.17. The model recognized 75% of the movements labeled OTHER on that set.</figcaption></figure></div></details>
<p><a href="assets/glove/Demo.pdf">Full class demo slides (PDF)</a></p></section>
<section id="section-4"><h2>Revised hardware</h2>
<p>After the course I removed the two flex sensors and replaced the IMU’s internal magnetometer with an external MMC5983MA. The revised glove uses a Seeed XIAO ESP32-S3, a Grove EMG Detector read through an ADS1115 analog-to-digital converter, and an MPU-9255 for acceleration and rotation. I have not published a classification accuracy measurement for the revised sensor set.</p></section>
<section id="section-5"><h2>Testing across recording sessions and wearers</h2>
<p>Electrode placement can shift each time a person puts on the glove. Movement introduces noise in the EMG signal, and nearby magnetic objects can distort orientation estimates. To evaluate how well the classifier generalizes, I would first reserve an entire recording session for testing, then repeat the evaluation with a wearer excluded from training. I would report precision and recall for each gesture and the rate at which ordinary movements trigger a word.</p></section>
</div></div>
<section class="next-project shell"><p class="eyebrow">Next project</p><a href="postpartum_health.html"><h2>Environmental sensing for home health</h2><span aria-hidden="true">↗</span></a><p>Wi-Fi data collection, a Raspberry Pi receiver, and DynamoDB logging.</p></section>
