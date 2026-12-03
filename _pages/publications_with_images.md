---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if author.googlescholar %}
You can also find my articles on <a href="{{ author.googlescholar }}">Google Scholar</a>.
{% endif %}

<style>
/* Compact academic publication list; no year headings required. */
.selected-publications { display: grid; gap: 1rem; margin: 1.2rem 0 2.2rem; }
.selected-publication { border: 1px solid #e5e7eb; border-radius: 8px; padding: 1rem 1.2rem; }
/* Featured paper thumbnails use existing repository visual abstracts. */
.selected-publication { display: flex; align-items: flex-start; gap: 1.15rem; }
.selected-publication .paper-thumb { flex: 0 0 160px; width: 160px; height: 110px; object-fit: contain; border-radius: 6px; background: #f7f8fa; }
.selected-publication .paper-content { flex: 1; min-width: 0; }
@media (max-width: 600px) {
  .selected-publication { flex-direction: column; }
  .selected-publication .paper-thumb { width: 100%; max-width: 260px; height: 145px; flex-basis: auto; }
}
.selected-publication h3 { font-size: 1.05rem; line-height: 1.4; margin: 0 0 .45rem; }
.selected-publication p { margin: .25rem 0; line-height: 1.55; }
.selected-publication .venue { color: #666; font-size: .92em; }
.selected-publication .links { margin-top: .55rem; font-size: .92em; }
.publication-list { list-style: none; padding-left: 0; margin-left: 0; }
.publication-list > li { padding: .8rem 0; margin: 0; border-bottom: 1px solid #eaeaea; line-height: 1.6; text-align: left; }
.publication-list > li:last-child { border-bottom: none; }
.publication-list > li > p { margin: 0; }
</style>

## Selected Publications

<div class="selected-publications">
  <div class="selected-publication">
    <img class="paper-thumb" src="{{ "/files/my_papers_html/images/FGCS2024_visual_abstract.png" | relative_url }}" alt="Privacy-preserving edge federated learning research figure" loading="lazy">
    <div class="paper-content">
    <h3>Privacy-Preserving Edge Federated Learning for Intelligent Mobile-Health Systems</h3>
    <p><b>Amin Aminifar</b>, Matin Shokri, Amir Aminifar</p>
    <p class="venue">Future Generation Computer Systems · 2024 · Journal</p>
    <p class="links"><a href="https://aminaminifar.github.io/info/files/my_papers_html/FGCS2024.html">Details</a></p>
    </div>
  </div>
  <div class="selected-publication">
    <img class="paper-thumb" src="{{ "/files/my_papers_html/images/ECAI2024_visual_abstract.png" | relative_url }}" alt="LightFF research figure" loading="lazy">
    <div class="paper-content">
    <h3>LightFF: Lightweight Inference for Forward-Forward Algorithm</h3>
    <p><b>Amin Aminifar</b>, Baichuan Huang, Azra Abtahi, Amir Aminifar</p>
    <p class="venue">27th European Conference on Artificial Intelligence (ECAI) · 2024 · Conference</p>
    <p class="links"><a href="https://aminaminifar.github.io/info/files/my_papers_html/ECAI2024.html">Details</a></p>
    </div>
  </div>
  <div class="selected-publication">
    <img class="paper-thumb" src="{{ "/files/my_papers_html/images/IJCNN2025_1_visual_abstract.png" | relative_url }}" alt="Federated learning for epilepsy detection research figure" loading="lazy">
    <div class="paper-content">
    <h3>Federated Learning with Patient-Annotated Data in Epileptic Seizure Detection</h3>
    <p><b>Amin Aminifar</b>, Jonathan Dan, David Atienza</p>
    <p class="venue">International Joint Conference on Neural Networks (IJCNN) · 2025 · Conference</p>
    <p class="links"><a href="https://aminaminifar.github.io/info/files/my_papers_html/IJCNN2025_1.html">Details</a></p>
    </div>
  </div>
</div>

## All Publications

* <b>Amin Aminifar</b>, Denisa-Andreea Constantinescu, David Atienza. **Federated Learning under Unreliable Clients for Water Monitoring.** In IEEE International Smart Cities Conference (ISC2), 2026.
* <b>Amin Aminifar</b>, Jonathan Dan, David Atienza. **Federated Learning with Patient-Annotated Data in Epileptic Seizure Detection.** In International Joint Conference on Neural Networks (IJCNN), 2025.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/IJCNN2025_1.html)]
* Anahita Baninajjar, <b>Amin Aminifar</b>, Kamran Hosseini, Amir Aminifar, Ahmed Rezine. **Robustness and Privacy Interplay in Patient Membership Inference.** In International Joint Conference on Neural Networks (IJCNN), 2025.
[[<img src="https://github.com/AminAminifar/info/blob/master/files/icons/pdf-icon.png?raw=true" alt=" PDF" width="16" />](https://portal.research.lu.se/files/227035246/RobustnessPrivacy_IJCNN25.pdf) | [DOI](https://doi.org/10.1109/IJCNN64981.2025.11227914)]
* Fatemeh Akbarian, Robbe Vlaeminck, Joran Verheijen, <b>Amin Aminifar</b>, Amir Aminifar. **Federated Learning for Obstacle Detection to Assist the Visually-Impaired Using Augmented Reality.** In 28th Euromicro Conference on Digital System Design (DSD), 2025.
* Soheil Khooyooz, Vimala Bauer, Anice Jahanjoo, Mostafa Haghi, <b>Amin Aminifar</b>, Nima TaheriNejad. **IDNoise: Resource-Aware Machine Learning-Based Noise and SNR Detection in Electrocardiogram Signals.** In 47th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC), 2025.
* <b>Amin Aminifar</b>, Matin Shokri, Amir Aminifar. **Privacy-Preserving Edge Federated Learning for Intelligent Mobile-Health Systems.** In Future Generation Computer Systems (<i>Impact Factor: 6.1</i>), 2024.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/FGCS2024.html)]
* <b>Amin Aminifar</b>, Baichuan Huang, Azra Abtahi, Amir Aminifar. **LightFF: Lightweight Inference for Forward-Forward Algorithm.** In 27th European Conference on Artificial Intelligence (<i>Acceptance Rate: 23%</i>), 2024.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/ECAI2024.html)]
* <b>Amin Aminifar</b>, Khooyooz, Soheil, Jahanjoo, Anice, Shakibhamedan, Salar, TaheriNejad, Nima. **RecogNoise: Machine-Learning-Based Recognition of Noisy Segments in Electrocardiogram Signals.** IEEE International Symposium on Circuits and Systems (ISCAS), 2024.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/ISCAS2024.html)]
* Abtahi, Azra, <b>Amin Aminifar</b>, Amir Aminifar. **Privacy-Preserving Federated Interpretability.** In IEEE International Conference on Big Data (BigData), 2024.
[[<img src="https://github.com/AminAminifar/info/blob/master/files/icons/pdf-icon.png?raw=true" alt=" PDF" width="16" />](https://lup.lub.lu.se/search/files/200283700/BigData2024_12_.pdf) | [DOI](https://doi.org/10.1109/BigData62323.2024.10825590)]
* Shakibhamedan, Salar, <b>Amin Aminifar</b> and Luke Vassallo and Nima TaheriNejad. **Harnessing Approximate Computing for Machine Learning.** IEEE Computer Society Annual Symposium on VLSI (ISVLSI), 2024.
* Khooyooz, Soheil, Jahanjoo, Anice, <b>Amin Aminifar</b>, TaheriNejad, Nima. **A Novel Machine-Learning-Based Noise Detection Method for Photoplethysmography Signals.** 2024 46th Annual International Conference of the IEEE Engineering in Medicine & Biology Society (EMBC), 2024.
* Jahanjoo, Anice, TaheriNejad, Nima, <b>Amin Aminifar</b>. **High-Accuracy Stress Detection Using Wrist-Worn PPG Sensors.** IEEE International Symposium on Circuits and Systems (ISCAS), 2024.
* Shakibhamedan, Salar, Anice Jahanjoo, <b>Amin Aminifar</b>, Nima Amirafshar, Nima TaheriNejad, Axel Jantsch. **An Analytical Approach to Enhancing DNN Efficiency and Accuracy Using Approximate Multiplication** Workshop on Advancing Neural Network Training: Computational Efficiency, Scalability, and Resource Optimization (WANT@ICML), 2024.
* <b>Amin Aminifar</b>, Shokri, Matin, Rabbi, Fazle, Pun, Violet Ka I, Lamo, Yngve. **Extremely Randomized Trees With Privacy Preservation for Distributed Structured Health Data.** IEEE Access, 2022.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/Access2022.html)]
* <b>Amin Aminifar</b>. **Privacy-Preserving Machine Learning and Data Sharing in Healthcare Applications.** Ph.D. Thesis, 2022.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/Thesis2022.html)]
* Lamo, Yngve, et al. **Towards adaptive technology in routine mental health care.** DIGITAL HEALTH, 2022.
* <b>Amin Aminifar</b>, Rabbi, Fazle, Pun, Ka I, Lamo, Yngve. **Privacy preserving distributed extremely randomized trees.** Proceedings of the 36th Annual ACM Symposium on Applied Computing (SAC), 2021.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/SAC2021.html)]
* <b>Amin Aminifar</b>, Rabbi, Fazle, Lamo, Yngve. **Scalable Privacy-Preserving Distributed Extremely Randomized Trees for Structured Data With Multiple Colluding Parties.** ICASSP 2021-2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), 2021.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/ICASSP2021.html)]
* <b>Amin Aminifar</b>, Rabbi, Fazle, Pun, Violet Ka I, Lamo, Yngve. **Diversity-Aware Anonymization for Structured Health Data.** 2021 43rd Annual International Conference of the IEEE Engineering in Medicine & Biology Society (EMBC), 2021.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/EMBC_2_2021.html)]
* <b>Amin Aminifar</b>, Rabbi, Fazle, Pun, Violet Ka I, Lamo, Yngve. **Monitoring Motor Activity Data for Detecting Patients’ Depression Using Data Augmentation and Privacy-Preserving Distributed Learning.** 2021 43rd Annual International Conference of the IEEE Engineering in Medicine & Biology Society (EMBC), 2021.
[[Details](https://aminaminifar.github.io/info/files/my_papers_html/EMBC_1_2021.html)]
* Forooghifar, Farnaz, <b>Amin Aminifar</b>, Teijeiro, Tomas, Aminifar, Amir, Jeppesen, Jesper, Beniczky, Sandor, Atienza, David. **Self-Aware Anomaly-Detection for Epilepsy Monitoring on Low-Power Wearable Electrocardiographic Devices.** 2021 IEEE 3rd International Conference on Artificial Intelligence Circuits and Systems (AICAS), 2021.
[[<img src="https://github.com/AminAminifar/info/blob/master/files/icons/pdf-icon.png?raw=true" alt=" PDF" width="16" />](https://www.researchgate.net/profile/David-Atienza-2/publication/352701942_Self-Aware_Anomaly-Detection_for_Epilepsy_Monitoring_on_Low-Power_Wearable_Electrocardiographic_Devices/links/60f098c50859317dbde5f905/Self-Aware-Anomaly-Detection-for-Epilepsy-Monitoring-on-Low-Power-Wearable-Electrocardiographic-Devices.pdf) | [DOI](https://doi.org/10.1109/AICAS51828.2021.9458555)]
* Nordgreen, Tine, et al. **Challenges and possible solutions in cross-disciplinary and cross-sectorial research teams within the domain of e-mental health.** Journal of Enabling Technologies, 2021.
* Mukhiya, Suresh Kumar, <b>Amin Aminifar</b>, Rabbi, Fazle, Pun, Violet Ka I, Lamo, Yngve. **Artificial Intelligence in Mental Health.** Artificial Intelligence: Models, Algorithms and Applications, 2021.
* <b>Amin Aminifar</b>, Lamo, Yngve, Pun, Ka I, Rabbi, Fazle. **A Practical Methodology for Anonymization of Structured Health Data.** 2019 17th Scandinavian Conference on Health Informatics (SHI), 2019.
* Shokri, Matin, Khasteh, Seyed Hossein, <b>Amin Aminifar</b>. **Adaptive Fuzzy Watkins: A New Adaptive Approach for Eligibility Traces in Reinforcement Learning.** International Journal of Fuzzy Systems, 2019.
[[<img src="https://github.com/AminAminifar/info/blob/master/files/icons/pdf-icon.png?raw=true" alt=" PDF" width="16" />](https://link.springer.com/content/pdf/10.1007/s40815-019-00633-x.pdf) | [DOI](https://doi.org/10.1007/s40815-019-00633-x)]
* Sopic, Dionisije, <b>Amin Aminifar</b>, Aminifar, Amir, Atienza, David. **Real-Time Event-Driven Classification Technique for Early Detection and Prevention of Myocardial Infarction on Wearable Systems.** IEEE Transactions on Biomedical Circuits and Systems (TBioCAS), 2018.
<!--[<img src="https://github.com/AminAminifar/info/blob/master/files/icons/pdf-icon.png?raw=true" alt=" PDF" width="16" />]() | -->
[[<img src="https://github.com/AminAminifar/info/blob/master/files/icons/pdf-icon.png?raw=true" alt=" PDF" width="16" />](https://infoscience.epfl.ch/server/api/core/bitstreams/5e4f7522-77bb-4483-9f93-b5390c880296/content) | [DOI](https://doi.org/10.1109/TBCAS.2018.2848477)]
* Sopic, Dionisije, <b>Amin Aminifar</b>, Aminifar, Amir, Atienza, David. **Real-time classification technique for early detection and prevention of myocardial infarction on wearable devices.** 2017 IEEE Biomedical Circuits and Systems Conference (BioCAS), 2017.
<!--[<img src="https://github.com/AminAminifar/info/blob/master/files/icons/pdf-icon.png?raw=true" alt=" PDF" width="16" />]() | -->
[[<img src="https://github.com/AminAminifar/info/blob/master/files/icons/pdf-icon.png?raw=true" alt=" PDF" width="16" />](https://infoscience.epfl.ch/bitstreams/ce6cf7bf-8f4a-4a9f-a1a6-8c1122d93419/download) | [DOI](https://doi.org/10.1109/BIOCAS.2017.8325140)]
* Shakibhamedan, Salar, <b>Amin Aminifar</b>, Nima Taherinejad, Axel Jantsch. **EASE: Energy Optimization through Adaptation – A Review of Runtime Energy-Aware Approximate Deep Learning Algorithms.** TechRxiv, 2024. DOI: 10.36227/techrxiv.170723230.09169589/v1
* Traunmueller, Peter, Anice Jahanjoo, Soheil Khooyooz, <b>Amin Aminifar</b>, Nima TaheriNejad. **Wearable Healthcare Devices for Monitoring Stress and Concentration Level in Workplace Environments.** arXiv 2406.05813, 2024.
{: .publication-list }
