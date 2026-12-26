---
description: "Career and education of Aniello R. Patrone: Lead AI Scientist at piur imaging, PhD in computer vision from the University of Vienna."
title: "Biography"
permalink: "/cv/"
layout: page
lang: en
ref: cv
---
<section>
<div class="biography">
<div class="item">
  <div class="timespan">2026</div>
  <div class="pic">
    <div class="dot"></div>
  </div>
  <div class="desc">
    <b>Independent research</b> in robot learning: sole-author preprint <a href="https://arxiv.org/abs/2612.05650" target="_blank" rel="noopener">&ldquo;When Does a Small VLA Pay Off? A Controlled Study of SmolVLA, Diffusion Policy and ACT on PushT and ALOHA&rdquo;</a> (arXiv, cs.CV, cs.RO and cs.LG).
    <ul>
      <li>Compared the pretrained vision-language-action model SmolVLA (450M parameters) with Diffusion Policy and ACT trained from scratch on a consumer laptop GPU, with three training seeds for every headline configuration and paired significance tests</li>
      <li>On PushT, at equal training steps SmolVLA reaches 42% success vs. 10%; adapting only its vision encoder makes it the most accurate and robust policy in the study (68%, 54&ndash;61% under visual perturbations)</li>
      <li>On ALOHA transfer cube (rendered 3D scenes), SmolVLA's frozen default recipe matches the task-specific ACT, and blurring the input raises it from 74% to 89%</li>
      <li>A 10-step DDIM sampler cuts Diffusion Policy latency 10&times; to 212&nbsp;ms per action chunk; code and per-episode results are on <a href="https://github.com/nellopai/pusht-vla" target="_blank" rel="noopener">GitHub</a></li>
    </ul>
    Follow-up study, <a href="https://github.com/nellopai/vla-listen" target="_blank" rel="noopener">vla-listen</a> (in progress): does a small VLA understand its instruction, or only recognise it?
    <ul>
      <li>On LIBERO-Goal (one kitchen scene, ten tasks, only the sentence says which), SmolVLA reaches 88% with its training sentence, but 21&ndash;40% when the sentence is reworded, about 0% in German or Italian, and 16% with a single typo</li>
      <li>A frozen multilingual sentence encoder as the language input, trained on English only, raises German, Italian, French and Chinese from 0% to 54&ndash;66% zero-shot</li>
      <li>A small local LLM (4B, 4-bit) that maps the request to a training sentence brings all four languages to 75&ndash;90%, and unchanged it lifts pi0.5 and a second SmolVLA checkpoint to 82&ndash;95%; three training seeds and paired significance tests</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2021&ndash;today</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><img src="/assets/images/piur-logo.png" alt="piur imaging logo" width="201" height="102" loading="lazy" decoding="async"></div>
  </div>
  <div class="desc">
    <div class="role">
      <b>Lead AI Scientist</b> (2023&ndash;today) at <a href="https://piurimaging.com/" target="_blank" rel="noopener">piur imaging GmbH</a> in Vienna, Austria.
      <ul>
        <li>Recruited and lead a team of three AI engineers; define and prioritize the AI roadmap in alignment with company goals</li>
        <li>Took models into production for thyroid, vein and carotid plaque volume (CPV) segmentation and thyroid side identification; also developed TI-RADS classification</li>
        <li>Sensorless 3D tracking: estimating 3D rotations and translations from transverse ultrasound images alone; evaluated on clinical data, the latest model reaches an error of 5% of the mean scan length across devices and organs</li>
        <li>3D thyroid volumetry, previously unavailable (clinicians used 2D ultrasound only): one-click segmentation in 20&nbsp;s instead of 3&nbsp;minutes of manual labelling</li>
        <li>Fine-tuned foundation models (SAM, MedSAM) on in-house ultrasound data for zero-shot segmentation of organs not seen in training</li>
        <li>Federated learning with NVIDIA FLARE in an FFG-funded project</li>
        <li>Automated the previously manual model release: ClearML marks the new model as deployed in its Model Registry and commits it to a structured folder in the git repository on a new branch, which a developer merges through a reviewed pull request; added Claude-based code reviews to the Bitbucket CI pipeline</li>
        <li>Technical AI documentation for MDR and FDA submissions</li>
      </ul>
    </div>
    <div class="role">
      <b>Senior Deep Learning Scientist</b> (2021&ndash;2023) at piur imaging GmbH.
      <ul>
        <li>Joined a company with no prior AI and established its AI development from scratch</li>
        <li>Built the company's production deep learning models for 3D tracking and for thyroid and carotid segmentation</li>
        <li>Created a DICOM client&ndash;server system</li>
        <li>Set up the MLOps stack (Airflow, later ClearML) for traceable, reproducible experiments; defined data formats and machine learning coding practices; set up automated testing on Bitbucket Pipelines</li>
        <li>Ensured research code moves to production quickly: the AI software is a standalone, testable Python repository, independent of the product UI</li>
      </ul>
    </div>
  </div>
</div>
<div class="item">
  <div class="timespan">2024&ndash;2026</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/imc-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/imc-logo.png" alt="IMC Krems logo" width="441" height="453" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <b>Lecturer</b> (part-time) at <a href="https://www.imc.ac.at" target="_blank" rel="noopener">IMC University of Applied Sciences Krems</a>, Austria.
    <ul>
      <li>Taught the Data Mining course</li>
      <li>Taught &ldquo;Image Processing and Visual Computing in Biology and Medicine&rdquo; in the Bioinformatics Bachelor programme, combining classical image processing with deep learning</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2018&ndash;2020</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/anyline-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/anyline-logo.png" alt="Anyline logo" width="367" height="137" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <div class="role">
      <b>Senior Computer Vision Engineer</b> (2019&ndash;2020) at <a href="https://anyline.com/" target="_blank" rel="noopener">Anyline GmbH</a> in Vienna, Austria.
      <ul>
        <li>Researched and developed on-device deep learning models for meter reading, licence plate and ID document recognition, shipped in the Anyline mobile SDK used by all Anyline customers</li>
        <li>Co-inventor of a patent on anonymizing text in ID document training images, granted in the US and Europe (see <a href="/publications/">publications</a>)</li>
        <li>Acted as Project Manager for two customer-facing projects</li>
      </ul>
    </div>
    <div class="role">
      <b>Computer Vision Engineer</b> (2018&ndash;2019) at Anyline GmbH.
      <ul>
        <li>Developed deep learning models for mobile devices to detect documents on different backgrounds (improving scanning accuracy and speed by 20%), detect sharpness and classify ID types</li>
        <li>Improved the agile processes of the Mobile SDK team as Scrum Master</li>
        <li>Trained new employees</li>
      </ul>
    </div>
  </div>
</div>
<div class="item">
  <div class="timespan">2016&ndash;2017</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/kiwi-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/kiwi-logo.png" alt="KiwiSecurity logo" width="1417" height="337" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <b>Computer Vision Developer</b> at <a href="https://www.genetec.com/products/unified-security/omnicast/video-analytics" target="_blank" rel="noopener">KiwiSecurity GmbH (now the video analytics department of Genetec)</a> in Vienna, Austria.
    <ul>
      <li>Optimized and developed video-surveillance applications</li>
      <li>Redesigned the Activity Analyzer application to suit GPU hardware</li>
      <li>Initiated and implemented unit testing and automatic documentation for the existing code base</li>
      <li>Trained a new employee</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2012&ndash;2016</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/univie-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/univie-logo.png" alt="University of Vienna seal" width="498" height="497" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    I earned a <b>PhD in Computer Science</b> with a focus on Computer Vision from the <a href="https://www.univie.ac.at/" target="_blank" rel="noopener">University of Vienna</a>, Faculty of Informatics, where I was supervised by <a href="https://www.csc.univie.ac.at/scherzer/" target="_blank" rel="noopener">Univ-Prof Dr Otmar Scherzer</a>, as a member of the Computational Science Center (<a href="https://www.csc.univie.ac.at/" target="_blank" rel="noopener">CSC</a>).
    In my thesis I investigated <a href="https://utheses.univie.ac.at/detail/38425/" target="_blank" rel="noopener">Variational models of visual attention with a special focus on dynamic sequences</a>.
    <ul>
      <li>Created and implemented mathematical models for visual attention estimation in videos</li>
      <li>Developed an image processing algorithm for dejittering static images</li>
      <li>Presented research results at conferences and published papers in international scientific journals (see <a href="/publications/">publications</a>)</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2011&ndash;2012</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/fed2-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/fed2-logo.png" alt="University of Naples Federico II seal" width="225" height="224" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <b>Research Associate</b> for the <a href="http://www.smile.unina.it/index.php/eye-tracker" target="_blank" rel="noopener">SMILE Project</a>, a spin-off of the University of Naples, Italy.
    <ul>
      <li>Created an uncalibrated eye-tracker using machine learning and computer vision techniques, assessing the progress of Autism Spectrum Disorder in children</li>
      <li>Developed City &amp; Bus, an iOS application for real-time public transport information</li>
      <li>Coached master's degree students</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2008&ndash;2011</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/fed2-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/fed2-logo.png" alt="University of Naples Federico II seal" width="225" height="224" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    I obtained an <b>MSc in Computer Science</b> from <a href="http://www.unina.it/en_GB/home" target="_blank" rel="noopener">University Federico II of Naples</a>, Italy. My master's thesis was on &ldquo;Uncalibrated eye-tracking system using Machine Learning for the prediction of the Point of Gaze&rdquo; and was primarily supervised by <a href="https://www.docenti.unina.it/#!/professor/4652414e434553434f495347524f27534752464e4336365432364732373341/riferimenti" target="_blank" rel="noopener">Univ-Prof Dr Francesco Isgr&ograve;</a>. Prior to my master's studies I graduated with a BSc in Computer Science.
  </div>
</div>
<div class="item">
  <div class="timespan">2007&ndash;2011</div>
  <div class="pic">
    <div class="dot"></div>
  </div>
  <div class="desc">
    <b>Software Developer</b> (internship and freelance work), Italy.
    <ul>
      <li>Developed a real-time web server for streaming visual and audio content from mobile devices for ICAR-CNR</li>
      <li>Developed iOS applications for start-ups</li>
    </ul>
  </div>
</div>
</div>
</section>
<section>
<h2>Skills</h2>
<ul class="skills">
  <li><b>Deep learning:</b> PyTorch, torchvision, TensorFlow</li>
  <li><b>Foundation models:</b> SAM, MedSAM (fine-tuning on ultrasound, zero-shot segmentation)</li>
  <li><b>Computer vision:</b> OpenCV, scikit-image, Albumentations</li>
  <li><b>Medical imaging:</b> Ultrasound (2D/3D), DICOM, MONAI, SimpleITK, pydicom, pynetdicom</li>
  <li><b>Federated learning:</b> NVIDIA FLARE</li>
  <li><b>Model deployment:</b> ONNX / ONNX Runtime, TensorRT, OpenVINO</li>
  <li><b>MLOps:</b> ClearML, MLflow, DVC, Airflow, TensorBoard</li>
  <li><b>Machine learning and data:</b> scikit-learn, NumPy, Pandas, Pydantic, Jupyter</li>
  <li><b>AI-assisted development:</b> Claude Code, GitHub Copilot</li>
  <li><b>Programming languages:</b> Python, C++, C</li>
  <li><b>Engineering tools:</b> Git, Docker, pytest, CMake, Linux, Bitbucket Pipelines</li>
  <li><b>Databases:</b> PostgreSQL, MySQL</li>
  <li><b>Ways of working:</b> Scrum (former Scrum Master), Agile, Jira</li>
</ul>
</section>
<section>
<h2>Courses</h2>
<ul class="skills">
  <li><b>Claude Code in Action</b>, Anthropic (2026)</li>
</ul>
</section>
<section>
<h2>Languages</h2>
<p>Italian (native), English (C1), German (B2), Romanian (A1).</p>
<p>Full CV available upon request.</p>
</section>
