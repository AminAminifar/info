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
/* Publication page: featured papers and consistently structured full list */
.selected-publications { display:grid; gap:1rem; margin:1.2rem 0 2.2rem; }
.selected-publication { display:flex; align-items:flex-start; gap:1.15rem; border:1px solid #e5e7eb; border-radius:8px; padding:1rem 1.2rem; }
.selected-publication .paper-thumb { flex:0 0 160px; width:160px; height:110px; object-fit:contain; border-radius:6px; background:#f7f8fa; }
.selected-publication .paper-content { flex:1; min-width:0; }
.selected-publication h3 { font-size:1.05rem; line-height:1.4; margin:0 0 .45rem; }
.selected-publication p { margin:.25rem 0; line-height:1.55; }
.selected-publication .venue { color:inherit; opacity:.8; font-size:.92em; }
.selected-publication .links { margin-top:.55rem; font-size:.92em; }
.publication-list { display:grid; gap:0; }
.publication-entry { padding:1rem 0; border-bottom:1px solid #e5e7eb; text-align:left; }
.publication-entry:last-child { border-bottom:0; }
.publication-entry h3 { font-size:1.02rem; line-height:1.4; margin:0 0 .35rem; }
.publication-entry p { margin:.18rem 0; line-height:1.5; }
.publication-entry .pub-venue { font-size:.91em; opacity:.85; }
.publication-entry .pub-actions { display:flex; flex-wrap:wrap; align-items:center; gap:.55rem; margin-top:.4rem; font-size:.88em; }
.publication-entry .pub-type { border-radius:100px; padding:.12rem .6rem; background:rgba(127,127,127,.13); font-weight:600; }
.publication-entry .pub-actions a { text-decoration:none; }
.publication-entry .bibtex-details { display:inline-block; position:relative; }
.publication-entry .bibtex-details summary { cursor:pointer; color:#2980a6; list-style:none; }
.publication-entry .bibtex-details summary::-webkit-details-marker { display:none; }
.publication-entry .bibtex-details[open] { flex-basis:100%; }
.publication-entry .bibtex-details pre { white-space:pre-wrap; overflow-wrap:anywhere; font-size:.83em; padding:.75rem; background:rgba(127,127,127,.08); border-radius:5px; }
@media (max-width:600px) {
  .selected-publication { flex-direction:column; }
  .selected-publication .paper-thumb { width:100%; max-width:260px; height:145px; flex-basis:auto; }
}

/* Compact typography: override the academic theme's heading defaults */
.page__content .selected-publications h3,
.page__content .publication-list h3 { font-size:17px !important; line-height:1.35 !important; margin:0 0 7px !important; font-weight:650; }
.page__content .selected-publications p,
.page__content .publication-list p { font-size:15px !important; line-height:1.45 !important; margin:3px 0 !important; }
.page__content .selected-publications .venue,
.page__content .publication-list .pub-venue { font-size:14px !important; }
.page__content .selected-publications .links,
.page__content .publication-list .pub-actions { font-size:14px !important; }
.page__content .selected-publication { padding:13px 15px; gap:17px; }
.page__content .selected-publication .paper-thumb { width:160px; height:110px; object-fit:contain; }
.page__content .publication-entry { padding:12px 0; }
.page__content h2 { font-size:23px; }
</style>


## Selected Publications

<div class="selected-publications">
  <div class="selected-publication">
    <img class="paper-thumb" src="https://aminaminifar.github.io/info/files/my_papers_html/images/FGCS2024_visual_abstract.png" alt="Privacy-preserving edge federated learning research figure" loading="lazy">
    <div class="paper-content">
    <h3>Privacy-Preserving Edge Federated Learning for Intelligent Mobile-Health Systems</h3>
    <p><b>Amin Aminifar</b>, Matin Shokri, Amir Aminifar</p>
    <p class="venue">Future Generation Computer Systems · 2024 · Journal</p>
    <p class="links"><a href="https://aminaminifar.github.io/info/files/my_papers_html/FGCS2024.html">Details</a></p>
    </div>
  </div>
  <div class="selected-publication">
    <img class="paper-thumb" src="https://aminaminifar.github.io/info/files/my_papers_html/images/ECAI2024_visual_abstract.png" alt="LightFF research figure" loading="lazy">
    <div class="paper-content">
    <h3>LightFF: Lightweight Inference for Forward-Forward Algorithm</h3>
    <p><b>Amin Aminifar</b>, Baichuan Huang, Azra Abtahi, Amir Aminifar</p>
    <p class="venue">27th European Conference on Artificial Intelligence (ECAI) · 2024 · Conference</p>
    <p class="links"><a href="https://aminaminifar.github.io/info/files/my_papers_html/ECAI2024.html">Details</a></p>
    </div>
  </div>
  <div class="selected-publication">
    <img class="paper-thumb" src="https://aminaminifar.github.io/info/files/my_papers_html/images/IJCNN2025_1_visual_abstract.png" alt="Federated learning for epilepsy detection research figure" loading="lazy">
    <div class="paper-content">
    <h3>Federated Learning with Patient-Annotated Data in Epileptic Seizure Detection</h3>
    <p><b>Amin Aminifar</b>, Jonathan Dan, David Atienza</p>
    <p class="venue">International Joint Conference on Neural Networks (IJCNN) · 2025 · Conference</p>
    <p class="links"><a href="https://aminaminifar.github.io/info/files/my_papers_html/IJCNN2025_1.html">Details</a></p>
    </div>
  </div>
</div>

## All Publications

<div class="publication-list">
<article class="publication-entry">
  <h3>Federated Learning under Unreliable Clients for Water Monitoring</h3>
  <p><b>Amin Aminifar</b>, Denisa-Andreea Constantinescu, David Atienza.</p>
  <p class="pub-venue">IEEE International Smart Cities Conference (ISC2), 2026</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://aminaminifar.github.io/info/files/my_papers/ISC2_2026.pdf">PDF ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2026federated,
  title     = {Federated Learning under Unreliable Clients for Water Monitoring},
  author    = {Aminifar, Amin and Constantinescu, Denisa-Andreea and Atienza, David},
  booktitle = {2026 International Smart Cities Conference (ISC2)},
  year      = {2026},
  pages     = {1--8},    
  organization={IEEE}
  }
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Federated Learning with Patient-Annotated Data in Epileptic Seizure Detection</h3>
  <p><b>Amin Aminifar</b>, Jonathan Dan, David Atienza.</p>
  <p class="pub-venue">International Joint Conference on Neural Networks (IJCNN), 2025</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://aminaminifar.github.io/info/files/my_papers/IJCNN2025_1.pdf">PDF ↗</a> <a href="https://doi.org/10.1109/IJCNN64981.2025.11229372">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2025federated,
  title={Federated Learning with Patient-Annotated Data in Epileptic Seizure Detection},
  author={Aminifar, Amin and Dan, Jonathan and Atienza, David},
  booktitle={2025 International Joint Conference on Neural Networks (IJCNN)},
  pages={1--10},
  year={2025},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Robustness and Privacy Interplay in Patient Membership Inference</h3>
  <p>Anahita Baninajjar, <b>Amin Aminifar</b>, Kamran Hosseini, Amir Aminifar, Ahmed Rezine.</p>
  <p class="pub-venue">International Joint Conference on Neural Networks (IJCNN), 2025</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://portal.research.lu.se/files/227035246/RobustnessPrivacy_IJCNN25.pdf">PDF ↗</a> <a href="https://doi.org/10.1109/IJCNN64981.2025.11227914">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{baninajjar2025robustness,
  title={Robustness and Privacy Interplay in Patient Membership Inference},
  author={Baninajjar, Anahita and Aminifar, Amin and Hosseini, Kamran and Aminifar, Amir and Rezine, Ahmed},
  booktitle={2025 International Joint Conference on Neural Networks (IJCNN)},
  pages={1--8},
  year={2025},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Federated Learning for Obstacle Detection to Assist the Visually-Impaired Using Augmented Reality</h3>
  <p>Fatemeh Akbarian, Robbe Vlaeminck, Joran Verheijen, <b>Amin Aminifar</b>, Amir Aminifar.</p>
  <p class="pub-venue">28th Euromicro Conference on Digital System Design (DSD), 2025</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{akbarian2025federated,
  title={Federated Learning for Obstacle Detection to Assist the Visually-Impaired Using Augmented Reality},
  author={Akbarian, Fatemeh and Vlaeminck, Robbe and Verheijen, Joran and Aminifar, Amin and Aminifar, Amir},
  booktitle={2025 28th Euromicro Conference on Digital System Design (DSD)},
  pages={486--490},
  year={2025},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>IDNoise: Resource-Aware Machine Learning-Based Noise and SNR Detection in Electrocardiogram Signals</h3>
  <p>Soheil Khooyooz, Vimala Bauer, Anice Jahanjoo, Mostafa Haghi, <b>Amin Aminifar</b>, Nima TaheriNejad.</p>
  <p class="pub-venue">47th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC), 2025</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{khooyooz2025idnoise,
  title={IDNoise: Resource-Aware Machine Learning-Based Noise and SNR Detection in Electrocardiogram Signals},
  author={Khooyooz, Soheil and Bauer, Vimala and Jahanjoo, Anice and Haghi, Mostafa and Aminifar, Amin and TaheriNejad, Nima},
  booktitle={2025 47th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)},
  pages={1--7},
  year={2025},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Privacy-Preserving Edge Federated Learning for Intelligent Mobile-Health Systems</h3>
  <p><b>Amin Aminifar</b>, Matin Shokri, Amir Aminifar.</p>
  <p class="pub-venue">Future Generation Computer Systems, 2024</p>
  <div class="pub-actions"><span class="pub-type">Journal</span> <a href="https://www.sciencedirect.com/science/article/pii/S0167739X24003972/pdfft?md5=967d2951f36ac1c92466c6a4ee5f41a2&pid=1-s2.0-S0167739X24003972-main.pdf">PDF ↗</a> <a href="https://doi.org/10.1016/j.future.2024.07.035">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@article{aminifar2024privacy,
  title={Privacy-preserving edge federated learning for intelligent mobile-health systems},
  author={Aminifar, Amin and Shokri, Matin and Aminifar, Amir},
  journal={Future Generation Computer Systems},
  volume={161},
  pages={625--637},
  year={2024},
  publisher={Elsevier}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>LightFF: Lightweight Inference for Forward-Forward Algorithm</h3>
  <p><b>Amin Aminifar</b>, Baichuan Huang, Azra Abtahi, Amir Aminifar.</p>
  <p class="pub-venue">27th European Conference on Artificial Intelligence, 2024</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://aminaminifar.github.io/info/files/my_papers/ECAI2024.pdf">PDF ↗</a> <a href="https://doi.org/10.3233/FAIA240682">DOI ↗</a>  <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2024lightff,
  title={LightFF: Lightweight Inference for Forward-Forward Algorithm},
  author={Aminifar, Amin and Huang, Baichuan and Fahliani, Azra Abtahi and Aminifar, Amir},
  booktitle={27th European Conference on Artificial Intelligence, ECAI-2024},
  pages={1728--1735},
  year={2024},
  organization={IOS Press}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>RecogNoise: Machine-Learning-Based Recognition of Noisy Segments in Electrocardiogram Signals</h3>
  <p><b>Amin Aminifar</b>, Khooyooz, Soheil, Jahanjoo, Anice, Shakibhamedan, Salar, TaheriNejad, Nima.</p>
  <p class="pub-venue">IEEE International Symposium on Circuits and Systems (ISCAS), 2024</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://aminaminifar.github.io/info/files/my_papers/ISCAS2024.pdf">PDF ↗</a> <a href="https://doi.org/10.1109/ISCAS58744.2024.10558670">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2024recognoise,
  title={Recognoise: Machine-learning-based recognition of noisy segments in electrocardiogram signals},
  author={Aminifar, Amin and Khooyooz, Soheil and Jahanjoo, Anice and Shakibhamedan, Salar and TaheriNejad, Nima},
  booktitle={2024 IEEE International Symposium on Circuits and Systems (ISCAS)},
  pages={1--5},
  year={2024},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Privacy-Preserving Federated Interpretability</h3>
  <p>Abtahi, Azra, <b>Amin Aminifar</b>, Amir Aminifar.</p>
  <p class="pub-venue">IEEE International Conference on Big Data (BigData), 2024</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://lup.lub.lu.se/search/files/200283700/BigData2024_12_.pdf">PDF ↗</a> <a href="https://doi.org/10.1109/BigData62323.2024.10825590">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{abtahi2024privacy,
  title={Privacy-preserving federated interpretability},
  author={Abtahi, Azra and Aminifar, Amin and Aminifar, Amir},
  booktitle={2024 IEEE International Conference on Big Data (BigData)},
  pages={7592--7601},
  year={2024},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Harnessing Approximate Computing for Machine Learning</h3>
  <p>Shakibhamedan, Salar, <b>Amin Aminifar</b> and Luke Vassallo and Nima TaheriNejad.</p>
  <p class="pub-venue">IEEE Computer Society Annual Symposium on VLSI (ISVLSI), 2024</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{shakibhamedan2024harnessing,
  title={Harnessing approximate computing for machine learning},
  author={Shakibhamedan, Salar and Aminifar, Amin and Vassallo, Luke and TaheriNejad, Nima},
  booktitle={2024 IEEE Computer Society Annual Symposium on VLSI (ISVLSI)},
  pages={585--591},
  year={2024},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>A Novel Machine-Learning-Based Noise Detection Method for Photoplethysmography Signals</h3>
  <p>Khooyooz, Soheil, Jahanjoo, Anice, <b>Amin Aminifar</b>, TaheriNejad, Nima.</p>
  <p class="pub-venue">2024 46th Annual International Conference of the IEEE Engineering in Medicine & Biology Society (EMBC), 2024</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{khooyooz2024novel,
  title={A novel machine-learning-based noise detection method for photoplethysmography signals},
  author={Khooyooz, Soheil and Jahanjoo, Anice and Aminifar, Amin and TaheriNejad, Nima},
  booktitle={2024 46th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)},
  pages={1--5},
  year={2024},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>High-Accuracy Stress Detection Using Wrist-Worn PPG Sensors</h3>
  <p>Jahanjoo, Anice, TaheriNejad, Nima, <b>Amin Aminifar</b>.</p>
  <p class="pub-venue">IEEE International Symposium on Circuits and Systems (ISCAS), 2024</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{jahanjoo2024high,
  title={High-accuracy stress detection using wrist-worn ppg sensors},
  author={Jahanjoo, Anice and TaheriNejad, Nima and Aminifar, Amin},
  booktitle={2024 IEEE International Symposium on Circuits and Systems (ISCAS)},
  pages={1--5},
  year={2024},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>An Analytical Approach to Enhancing DNN Efficiency and Accuracy Using Approximate Multiplication</h3>
  <p>Shakibhamedan, Salar, Anice Jahanjoo, <b>Amin Aminifar</b>, Nima Amirafshar, Nima TaheriNejad, Axel Jantsch.</p>
  <p class="pub-venue">Workshop on Advancing Neural Network Training: Computational Efficiency, Scalability, and Resource Optimization (WANT@ICML), 2024</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{shakibhamedan2024analytical,
  title={An analytical approach to enhancing dnn efficiency and accuracy using approximate multiplication},
  author={Shakibhamedan, Salar and Jahanjoo, Anice and Aminifar, Amin and Amirafshar, Nima and TaheriNejad, Nima and Jantsch, Axel},
  booktitle={2nd Workshop on Advancing Neural Network Training: Computational Efficiency, Scalability, and Resource Optimization (WANT@ ICML 2024)},
  year={2024}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Extremely Randomized Trees With Privacy Preservation for Distributed Structured Health Data</h3>
  <p><b>Amin Aminifar</b>, Shokri, Matin, Rabbi, Fazle, Pun, Violet Ka I, Lamo, Yngve.</p>
  <p class="pub-venue">IEEE Access, 2022</p>
  <div class="pub-actions"><span class="pub-type">Journal</span> <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9676691">PDF ↗</a> <a href="https://doi.org/10.1109/ACCESS.2022.3141709">DOI ↗</a>  <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@article{aminifar2022extremely,
  title={Extremely randomized trees with privacy preservation for distributed structured health data},
  author={Aminifar, Amin and Shokri, Matin and Rabbi, Fazle and Pun, Violet Ka I and Lamo, Yngve},
  journal={IEEE Access},
  volume={10},
  pages={6010--6027},
  year={2022},
  publisher={IEEE}
}}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Privacy-Preserving Machine Learning and Data Sharing in Healthcare Applications</h3>
  <p><b>Amin Aminifar</b>.</p>
  <p class="pub-venue">Ph.D. Thesis, 2022</p>
  <div class="pub-actions"><span class="pub-type">Thesis</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@misc{aminifar2022privacy,
  title={Privacy-Preserving Machine Learning and Data Sharing in Healthcare Applications},
  author={Aminifar, Amin},
  year={2022},
  publisher={H{\o}gskulen p{\aa} Vestlandet}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Towards adaptive technology in routine mental health care</h3>
  <p>Lamo, Yngve, et al.</p>
  <p class="pub-venue">DIGITAL HEALTH, 2022</p>
  <div class="pub-actions"><span class="pub-type">Journal</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@article{lamo2022towards,
  title={Towards adaptive technology in routine mental health care},
  author={Lamo, Yngve and Mukhiya, Suresh K and Rabbi, Fazle and Aminifar, Amin and Lillehaug, Svein I and T{\o}rresen, Jim and H Pham, Minh and C{\^o}t{\`e}-Allard, Ulysse and Noori, Farzan M and Guribye, Frode and others},
  journal={Digital Health},
  volume={8},
  pages={20552076221128678},
  year={2022},
  publisher={SAGE Publications, Sage UK: London, England}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Privacy preserving distributed extremely randomized trees</h3>
  <p><b>Amin Aminifar</b>, Rabbi, Fazle, Pun, Ka I, Lamo, Yngve.</p>
  <p class="pub-venue">Proceedings of the 36th Annual ACM Symposium on Applied Computing (SAC), 2021</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://aminaminifar.github.io/info/files/my_papers/SAC2021.pdf">PDF ↗</a> <a href="https://doi.org/10.1145/3412841.3442110">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2021privacy,
  title={Privacy preserving distributed extremely randomized trees},
  author={Aminifar, Amin and Rabbi, Fazle and Pun, Ka I and Lamo, Yngve},
  booktitle={Proceedings of the 36th annual acm symposium on applied computing},
  pages={1102--1105},
  year={2021}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Scalable Privacy-Preserving Distributed Extremely Randomized Trees for Structured Data With Multiple Colluding Parties</h3>
  <p><b>Amin Aminifar</b>, Rabbi, Fazle, Lamo, Yngve.</p>
  <p class="pub-venue">ICASSP 2021-2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), 2021</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://aminaminifar.github.io/info/files/my_papers/ICASSP2021.pdf">PDF ↗</a> <a href="https://doi.org/10.1109/ICASSP39728.2021.9413632">DOI ↗</a>  <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2021scalable,
  title={Scalable privacy-preserving distributed extremely randomized trees for structured data with multiple colluding parties},
  author={Aminifar, Amin and Rabbi, Fazle and Lamo, Yngve},
  booktitle={ICASSP 2021-2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages={2655--2659},
  year={2021},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Diversity-Aware Anonymization for Structured Health Data</h3>
  <p><b>Amin Aminifar</b>, Rabbi, Fazle, Pun, Violet Ka I, Lamo, Yngve.</p>
  <p class="pub-venue">2021 43rd Annual International Conference of the IEEE Engineering in Medicine & Biology Society (EMBC), 2021</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://aminaminifar.github.io/info/files/my_papers/EMBC2021_2.pdf">PDF ↗</a> <a href="https://doi.org/10.1109/EMBC46164.2021.9629918">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2021diversity,
  title={Diversity-aware anonymization for structured health data},
  author={Aminifar, Amin and Rabbi, Fazle and Pun, Violet Ka I and Lamo, Yngve},
  booktitle={2021 43rd Annual International Conference of the IEEE Engineering in Medicine \& Biology Society (EMBC)},
  pages={2148--2154},
  year={2021},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Monitoring Motor Activity Data for Detecting Patients’ Depression Using Data Augmentation and Privacy-Preserving Distributed Learning</h3>
  <p><b>Amin Aminifar</b>, Rabbi, Fazle, Pun, Violet Ka I, Lamo, Yngve.</p>
  <p class="pub-venue">2021 43rd Annual International Conference of the IEEE Engineering in Medicine & Biology Society (EMBC), 2021</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://aminaminifar.github.io/info/files/my_papers/EMBC2021_1.pdf">PDF ↗</a> <a href="https://doi.org/10.1109/EMBC46164.2021.9630592">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2021monitoring,
  title={Monitoring motor activity data for detecting patients’ depression using data augmentation and privacy-preserving distributed learning},
  author={Aminifar, Amin and Rabbi, Fazle and Pun, Violet Ka I and Lamo, Yngve},
  booktitle={2021 43rd Annual International Conference of the IEEE Engineering in Medicine \& Biology Society (EMBC)},
  pages={2163--2169},
  year={2021},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Self-Aware Anomaly-Detection for Epilepsy Monitoring on Low-Power Wearable Electrocardiographic Devices</h3>
  <p>Forooghifar, Farnaz, <b>Amin Aminifar</b>, Teijeiro, Tomas, Aminifar, Amir, Jeppesen, Jesper, Beniczky, Sandor, Atienza, David.</p>
  <p class="pub-venue">2021 IEEE 3rd International Conference on Artificial Intelligence Circuits and Systems (AICAS), 2021</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://www.researchgate.net/profile/David-Atienza-2/publication/352701942_Self-Aware_Anomaly-Detection_for_Epilepsy_Monitoring_on_Low-Power_Wearable_Electrocardiographic_Devices/links/60f098c50859317dbde5f905/Self-Aware-Anomaly-Detection-for-Epilepsy-Monitoring-on-Low-Power-Wearable-Electrocardiographic-Devices.pdf">PDF ↗</a> <a href="https://doi.org/10.1109/AICAS51828.2021.9458555">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{forooghifar2021self,
  title={Self-aware anomaly-detection for epilepsy monitoring on low-power wearable electrocardiographic devices},
  author={Forooghifar, Farnaz and Aminifar, Amin and Teijeiro, Tomas and Aminifar, Amir and Jeppesen, Jesper and Beniczky, Sandor and Atienza, David},
  booktitle={2021 IEEE 3rd International Conference on Artificial Intelligence Circuits and Systems (AICAS)},
  pages={1--4},
  year={2021},
  organization={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Challenges and possible solutions in cross-disciplinary and cross-sectorial research teams within the domain of e-mental health</h3>
  <p>Nordgreen, Tine, et al.</p>
  <p class="pub-venue">Journal of Enabling Technologies, 2021</p>
  <div class="pub-actions"><span class="pub-type">Journal</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@article{nordgreen2021challenges,
  title={Challenges and possible solutions in cross-disciplinary and cross-sectorial research teams within the domain of e-mental health},
  author={Nordgreen, Tine and Rabbi, Fazle and Torresen, Jim and Skar, Yngvar Sigmund and Guribye, Frode and Inal, Yavuz and Flobakk, Eivind and Wake, Jo Dugstad and Mukhiya, Suresh Kumar and Aminifar, Amin and others},
  journal={Journal of Enabling Technologies},
  volume={15},
  number={4},
  pages={241--251},
  year={2021},
  publisher={Emerald Publishing Limited}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Artificial Intelligence in Mental Health</h3>
  <p>Mukhiya, Suresh Kumar, <b>Amin Aminifar</b>, Rabbi, Fazle, Pun, Violet Ka I, Lamo, Yngve.</p>
  <p class="pub-venue">Artificial Intelligence: Models, Algorithms and Applications, 2021</p>
  <div class="pub-actions"><span class="pub-type">Book Chapter</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@incollection{mukhiya2021artificial,
  title={Artificial Intelligence in Mental Health},
  author={Mukhiya, Suresh Kumar and Aminifar, Amin and Rabbi, Fazle and Pun, Violet Ka I and Lamo, Yngve},
  booktitle={Artificial Intelligence: Models, Algorithms and Applications},
  pages={13--34},
  year={2021},
  publisher={Bentham Science Publishers}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>A Practical Methodology for Anonymization of Structured Health Data</h3>
  <p><b>Amin Aminifar</b>, Lamo, Yngve, Pun, Ka I, Rabbi, Fazle.</p>
  <p class="pub-venue">2019 17th Scandinavian Conference on Health Informatics (SHI), 2019</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{aminifar2019practical,
  title={A practical methodology for anonymization of structured health data},
  author={Aminifar, Amin and Lamo, Yngve and Pun, Ka I and Rabbi, Fazle},
  booktitle={Proceedings of the 17th Scandinavian Conference on Health Informatics},
  volume={12},
  pages={13},
  year={2019}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Adaptive Fuzzy Watkins: A New Adaptive Approach for Eligibility Traces in Reinforcement Learning</h3>
  <p>Shokri, Matin, Khasteh, Seyed Hossein, <b>Amin Aminifar</b>.</p>
  <p class="pub-venue">International Journal of Fuzzy Systems, 2019</p>
  <div class="pub-actions"><span class="pub-type">Journal</span> <a href="https://link.springer.com/content/pdf/10.1007/s40815-019-00633-x.pdf">PDF ↗</a> <a href="https://doi.org/10.1007/s40815-019-00633-x">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@article{shokri2019adaptive,
  title={Adaptive Fuzzy Watkins: A New Adaptive Approach for Eligibility Traces in Reinforcement Learning: M. Shokri et al.},
  author={Shokri, Matin and Khasteh, Seyed Hossein and Aminifar, Amin},
  journal={International Journal of Fuzzy Systems},
  volume={21},
  number={5},
  pages={1443--1454},
  year={2019},
  publisher={Springer}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Real-Time Event-Driven Classification Technique for Early Detection and Prevention of Myocardial Infarction on Wearable Systems</h3>
  <p>Sopic, Dionisije, <b>Amin Aminifar</b>, Aminifar, Amir, Atienza, David.</p>
  <p class="pub-venue">IEEE Transactions on Biomedical Circuits and Systems (TBioCAS), 2018</p>
  <div class="pub-actions"><span class="pub-type">Journal</span> <a href="https://infoscience.epfl.ch/server/api/core/bitstreams/5e4f7522-77bb-4483-9f93-b5390c880296/content">PDF ↗</a> <a href="https://doi.org/10.1109/TBCAS.2018.2848477">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@article{sopic2018real,
  title={Real-time event-driven classification technique for early detection and prevention of myocardial infarction on wearable systems},
  author={Sopic, Dionisije and Aminifar, Amin and Aminifar, Amir and Atienza, David},
  journal={IEEE transactions on biomedical circuits and systems},
  volume={12},
  number={5},
  pages={982--992},
  year={2018},
  publisher={IEEE}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Real-time classification technique for early detection and prevention of myocardial infarction on wearable devices</h3>
  <p>Sopic, Dionisije, <b>Amin Aminifar</b>, Aminifar, Amir, Atienza, David.</p>
  <p class="pub-venue">2017 IEEE Biomedical Circuits and Systems Conference (BioCAS), 2017</p>
  <div class="pub-actions"><span class="pub-type">Conference</span> <a href="https://infoscience.epfl.ch/bitstreams/ce6cf7bf-8f4a-4a9f-a1a6-8c1122d93419/download">PDF ↗</a> <a href="https://doi.org/10.1109/BIOCAS.2017.8325140">DOI ↗</a> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@inproceedings{Aminifar2017Realtime27,
  title = {Real-time classification technique for early detection and prevention of myocardial infarction on wearable devices},
  author = {Sopic and Dionisije and Amin Aminifar and Aminifar and Amir and Atienza and David},
  booktitle = {2017 IEEE Biomedical Circuits and Systems Conference (BioCAS)},
  year = {2017},
  doi = {10.1109/BIOCAS.2017.8325140}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>EASE: Energy Optimization through Adaptation – A Review of Runtime Energy-Aware Approximate Deep Learning Algorithms</h3>
  <p>Shakibhamedan, Salar, <b>Amin Aminifar</b>, Nima Taherinejad, Axel Jantsch.</p>
  <p class="pub-venue">TechRxiv, 2024. DOI: 10.36227/techrxiv.170723230.09169589/v1</p>
  <div class="pub-actions"><span class="pub-type">Preprint</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@misc{Aminifar2024EASE28,
  title = {EASE: Energy Optimization through Adaptation – A Review of Runtime Energy-Aware Approximate Deep Learning Algorithms},
  author = {Shakibhamedan and Salar and Amin Aminifar and Nima Taherinejad and Axel Jantsch},
  howpublished = {TechRxiv},
  year = {2024}
}</pre></details></div>
</article>
<article class="publication-entry">
  <h3>Wearable Healthcare Devices for Monitoring Stress and Concentration Level in Workplace Environments</h3>
  <p>Traunmueller, Peter, Anice Jahanjoo, Soheil Khooyooz, <b>Amin Aminifar</b>, Nima TaheriNejad.</p>
  <p class="pub-venue">arXiv 2406.05813, 2024</p>
  <div class="pub-actions"><span class="pub-type">Preprint</span> <details class="bibtex-details"><summary>BibTeX ↗</summary><pre>@misc{Aminifar2024Wearable29,
  title = {Wearable Healthcare Devices for Monitoring Stress and Concentration Level in Workplace Environments},
  author = {Traunmueller and Peter and Anice Jahanjoo and Soheil Khooyooz and Amin Aminifar and Nima TaheriNejad},
  howpublished = {arXiv 2406.05813},
  year = {2024}
}</pre></details></div>
</article>
</div>
