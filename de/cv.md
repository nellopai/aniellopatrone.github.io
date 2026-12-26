---
description: "Werdegang und Ausbildung von Aniello R. Patrone: Lead AI Scientist bei piur imaging, Doktorat in Computer Vision an der Universität Wien."
title: "Werdegang"
permalink: "/de/cv/"
layout: page
lang: de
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
    <b>Eigene Forschung</b> im Bereich Robot Learning: Preprint als alleiniger Autor, <a href="https://arxiv.org/abs/2612.05650" target="_blank" rel="noopener">&bdquo;When Does a Small VLA Pay Off? A Controlled Study of SmolVLA, Diffusion Policy and ACT on PushT and ALOHA&ldquo;</a> (arXiv, cs.CV, cs.RO und cs.LG).
    <ul>
      <li>Vergleich des vortrainierten Vision-Language-Action-Modells SmolVLA (450M Parameter) mit von Grund auf trainierten Policies (Diffusion Policy und ACT) auf einer Laptop-GPU, mit drei Trainings-Seeds für jede zentrale Konfiguration und gepaarten Signifikanztests</li>
      <li>Auf PushT erreicht SmolVLA bei gleicher Anzahl an Trainingsschritten 42&nbsp;% Erfolgsquote gegenüber 10&nbsp;%; wird nur sein Vision-Encoder angepasst, ist es die genaueste und robusteste Policy der Studie (68&nbsp;%, 54&ndash;61&nbsp;% bei visuellen Störungen)</li>
      <li>Auf ALOHA Transfer Cube (gerenderte 3D-Szenen) ist SmolVLA mit eingefrorenem Vision-Encoder so gut wie das aufgabenspezifische ACT; ein Weichzeichnen der Eingabebilder hebt die Erfolgsquote von 74&nbsp;% auf 89&nbsp;%</li>
      <li>Ein DDIM-Sampler mit 10 Schritten senkt die Latenz der Diffusion Policy um das Zehnfache auf 212&nbsp;ms pro Action-Chunk; Code und Ergebnisse pro Episode gibt es auf <a href="https://github.com/nellopai/pusht-vla" target="_blank" rel="noopener">GitHub</a></li>
    </ul>
    Folgestudie <a href="https://github.com/nellopai/vla-listen" target="_blank" rel="noopener">vla-listen</a> (laufend): Versteht ein kleines VLA-Modell seine Anweisung, oder erkennt es sie nur wieder?
    <ul>
      <li>Auf LIBERO-Goal (eine Küchenszene, zehn Aufgaben, nur der Satz sagt, welche) erreicht SmolVLA mit dem Trainingssatz 88&nbsp;%, mit umformulierten Sätzen 21&ndash;40&nbsp;%, auf Deutsch oder Italienisch etwa 0&nbsp;% und mit einem einzigen Tippfehler 16&nbsp;%</li>
      <li>Ein eingefrorener mehrsprachiger Satz-Encoder als Spracheingabe, nur auf Englisch trainiert, hebt Deutsch, Italienisch, Französisch und Chinesisch zero-shot von 0&nbsp;% auf 54&ndash;66&nbsp;%</li>
      <li>Ein kleines lokales LLM (4B, 4-Bit), das die Anfrage einem Trainingssatz zuordnet, bringt alle vier Sprachen auf 75&ndash;90&nbsp;%, und hebt unverändert auch pi0.5 und einen zweiten SmolVLA-Checkpoint auf 82&ndash;95&nbsp;%; drei Trainings-Seeds und gepaarte Signifikanztests</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2021&ndash;heute</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><img src="/assets/images/piur-logo.png" alt="Logo von piur imaging" width="201" height="102" loading="lazy" decoding="async"></div>
  </div>
  <div class="desc">
    <div class="role">
      <b>Lead AI Scientist</b> (seit 2023) bei <a href="https://piurimaging.com/" target="_blank" rel="noopener">piur imaging GmbH</a> in Wien.
      <ul>
        <li>Aufbau und Leitung eines Teams von drei AI Engineers; Planung und Priorisierung der KI-Roadmap im Einklang mit den Unternehmenszielen</li>
        <li>Modelle in Produktion gebracht für die Segmentierung von Schilddrüse, Venen und Karotisplaque-Volumen (CPV) sowie die Seitenerkennung der Schilddrüse; außerdem Entwicklung einer TI-RADS-Klassifikation</li>
        <li>Sensorloses 3D-Tracking: Schätzung von 3D-Rotationen und -Translationen allein aus transversalen Ultraschallbildern; an klinischen Daten evaluiert, erreicht das aktuelle Modell einen Fehler von 5&nbsp;% der mittleren Scanlänge über Geräte und Organe hinweg</li>
        <li>3D-Volumetrie der Schilddrüse, bisher nicht verfügbar (klinisch nur 2D-Ultraschall): Segmentierung per Klick in 20&nbsp;s statt 3&nbsp;Minuten manueller Annotation</li>
        <li>Fine-Tuning von Foundation Models (SAM, MedSAM) auf eigenen Ultraschalldaten für Zero-Shot-Segmentierung von Organen, die nicht im Training enthalten waren</li>
        <li>Federated Learning mit NVIDIA FLARE in einem FFG-geförderten Projekt</li>
        <li>Automatisierung der zuvor manuellen Modellfreigabe: ClearML markiert das neue Modell in der Model Registry als ausgeliefert und legt es in einer strukturierten Ordnerablage im Git-Repository auf einem neuen Branch ab, den ein Entwickler über einen geprüften Pull Request übernimmt; Claude-basierte Code-Reviews in die Bitbucket-CI-Pipeline integriert</li>
        <li>Technische KI-Dokumentation für MDR- und FDA-Einreichungen</li>
      </ul>
    </div>
    <div class="role">
      <b>Senior Deep Learning Scientist</b> (2021&ndash;2023) bei piur imaging GmbH.
      <ul>
        <li>Einstieg in ein Unternehmen ohne bisherige KI und Aufbau der KI-Entwicklung von Grund auf</li>
        <li>Entwicklung der ersten produktiven Deep-Learning-Modelle des Unternehmens für 3D-Tracking sowie Schilddrüsen- und Karotissegmentierung</li>
        <li>Aufbau eines DICOM-Client-Server-Systems</li>
        <li>Aufbau des MLOps-Stacks (Airflow, später ClearML) für nachvollziehbare und reproduzierbare Experimente; Festlegung von Datenformaten und Coding-Richtlinien für maschinelles Lernen; automatisierte Tests mit Bitbucket Pipelines</li>
        <li>Schneller Weg von der Forschung in die Produktion: Die KI-Software ist ein eigenständiges, testbares Python-Repository, unabhängig von der Produktoberfläche</li>
      </ul>
    </div>
  </div>
</div>
<div class="item">
  <div class="timespan">2024&ndash;2026</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/imc-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/imc-logo.png" alt="Logo der IMC Krems" width="441" height="453" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <b>Lektor</b> (nebenberuflich) an der <a href="https://www.imc.ac.at" target="_blank" rel="noopener">IMC Krems</a>, Österreich.
    <ul>
      <li>Lehrveranstaltung Data Mining</li>
      <li>Lehrveranstaltung &bdquo;Image Processing and Visual Computing in Biology and Medicine&ldquo; im Bachelorstudium Bioinformatik, mit klassischer Bildverarbeitung und Deep Learning</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2018&ndash;2020</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/anyline-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/anyline-logo.png" alt="Logo von Anyline" width="367" height="137" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <div class="role">
      <b>Senior Computer Vision Engineer</b> (2019&ndash;2020) bei <a href="https://anyline.com/" target="_blank" rel="noopener">Anyline GmbH</a> in Wien.
      <ul>
        <li>Forschung und Entwicklung von On-Device-Deep-Learning-Modellen für Zählerablesung, Kennzeichen- und Ausweiserkennung, ausgeliefert im Anyline Mobile SDK, das alle Anyline-Kunden nutzen</li>
        <li>Miterfinder eines in den USA und Europa erteilten Patents zur Anonymisierung von Text in Trainingsbildern von Ausweisdokumenten (siehe <a href="/de/publications/">Publikationen</a>)</li>
        <li>Projektmanager für zwei Kundenprojekte</li>
      </ul>
    </div>
    <div class="role">
      <b>Computer Vision Engineer</b> (2018&ndash;2019) bei Anyline GmbH.
      <ul>
        <li>Entwicklung von Deep-Learning-Modellen für mobile Geräte zur Dokumentenerkennung auf unterschiedlichen Hintergründen (20&nbsp;% höhere Scan-Genauigkeit und -Geschwindigkeit), zur Schärfeerkennung und zur Klassifizierung von Ausweistypen</li>
        <li>Verbesserung der agilen Prozesse des Mobile-SDK-Teams als Scrum Master</li>
        <li>Einarbeitung neuer Kolleginnen und Kollegen</li>
      </ul>
    </div>
  </div>
</div>
<div class="item">
  <div class="timespan">2016&ndash;2017</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/kiwi-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/kiwi-logo.png" alt="Logo von KiwiSecurity" width="1417" height="337" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <b>Computer Vision Developer</b> bei <a href="https://www.genetec.com/products/unified-security/omnicast/video-analytics" target="_blank" rel="noopener">KiwiSecurity GmbH (heute die Video-Analytics-Abteilung von Genetec)</a> in Wien.
    <ul>
      <li>Optimierung und Weiterentwicklung von Videoüberwachungsanwendungen</li>
      <li>Neugestaltung der Anwendung Activity Analyzer für GPU-Hardware</li>
      <li>Einführung von Unit-Tests und automatischer Dokumentation für die bestehende Codebasis</li>
      <li>Einarbeitung eines neuen Teammitglieds</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2012&ndash;2016</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/univie-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/univie-logo.png" alt="Siegel der Universität Wien" width="498" height="497" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <b>Doktorat in Informatik</b> mit Schwerpunkt Computer Vision an der <a href="https://www.univie.ac.at/" target="_blank" rel="noopener">Universität Wien</a>, Fakultät für Informatik, betreut von <a href="https://www.csc.univie.ac.at/scherzer/" target="_blank" rel="noopener">Univ.-Prof. Dr. Otmar Scherzer</a>, als Mitglied des Computational Science Center (<a href="https://www.csc.univie.ac.at/" target="_blank" rel="noopener">CSC</a>).
    Titel der Dissertation: <a href="https://utheses.univie.ac.at/detail/38425/" target="_blank" rel="noopener">Variational models of visual attention with a special focus on dynamic sequences</a>.
    <ul>
      <li>Entwicklung und Implementierung mathematischer Modelle zur Schätzung der visuellen Aufmerksamkeit in Videos</li>
      <li>Entwicklung eines Bildverarbeitungsalgorithmus zum Dejittering statischer Bilder</li>
      <li>Präsentation der Forschungsergebnisse auf Konferenzen und Veröffentlichungen in internationalen Fachzeitschriften (siehe <a href="/de/publications/">Publikationen</a>)</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2011&ndash;2012</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/fed2-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/fed2-logo.png" alt="Siegel der Universität Neapel Federico II" width="225" height="224" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <b>Wissenschaftlicher Mitarbeiter</b> im <a href="http://www.smile.unina.it/index.php/eye-tracker" target="_blank" rel="noopener">SMILE-Projekt</a>, einem Spin-off der Universität Neapel, Italien.
    <ul>
      <li>Entwicklung eines kalibrierungsfreien Eye-Trackers mit Methoden des maschinellen Lernens und der Computer Vision, um den Verlauf von Autismus-Spektrum-Störungen bei Kindern zu beurteilen</li>
      <li>Entwicklung von City &amp; Bus, einer iOS-App für Echtzeitinformationen im öffentlichen Verkehr</li>
      <li>Betreuung von Masterstudierenden</li>
    </ul>
  </div>
</div>
<div class="item">
  <div class="timespan">2008&ndash;2011</div>
  <div class="pic">
    <div class="dot"></div>
    <div class="logo"><picture><source srcset="/assets/images/fed2-logo-dark.png" media="(prefers-color-scheme: dark)"><img src="/assets/images/fed2-logo.png" alt="Siegel der Universität Neapel Federico II" width="225" height="224" loading="lazy" decoding="async"></picture></div>
  </div>
  <div class="desc">
    <b>Masterstudium Informatik (MSc)</b> an der <a href="http://www.unina.it/en_GB/home" target="_blank" rel="noopener">Universität Neapel Federico II</a>, Italien. Masterarbeit zum Thema &bdquo;Uncalibrated eye-tracking system using Machine Learning for the prediction of the Point of Gaze&ldquo;, hauptsächlich betreut von <a href="https://www.docenti.unina.it/#!/professor/4652414e434553434f495347524f27534752464e4336365432364732373341/riferimenti" target="_blank" rel="noopener">Univ.-Prof. Dr. Francesco Isgr&ograve;</a>. Davor Bachelorstudium Informatik (BSc).
  </div>
</div>
<div class="item">
  <div class="timespan">2007&ndash;2011</div>
  <div class="pic">
    <div class="dot"></div>
  </div>
  <div class="desc">
    <b>Softwareentwickler</b> (Praktikum und freiberufliche Tätigkeit), Italien.
    <ul>
      <li>Entwicklung eines Echtzeit-Webservers zum Streaming von Bild- und Audioinhalten mobiler Geräte für das ICAR-CNR</li>
      <li>Entwicklung von iOS-Apps für Start-ups</li>
    </ul>
  </div>
</div>
</div>
</section>
<section>
<h2>Kenntnisse</h2>
<ul class="skills">
  <li><b>Deep Learning:</b> PyTorch, torchvision, TensorFlow</li>
  <li><b>Foundation Models:</b> SAM, MedSAM (Fine-Tuning auf Ultraschall, Zero-Shot-Segmentierung)</li>
  <li><b>Computer Vision:</b> OpenCV, scikit-image, Albumentations</li>
  <li><b>Medizinische Bildgebung:</b> Ultraschall (2D/3D), DICOM, MONAI, SimpleITK, pydicom, pynetdicom</li>
  <li><b>Federated Learning:</b> NVIDIA FLARE</li>
  <li><b>Modell-Deployment:</b> ONNX / ONNX Runtime, TensorRT, OpenVINO</li>
  <li><b>MLOps:</b> ClearML, MLflow, DVC, Airflow, TensorBoard</li>
  <li><b>Maschinelles Lernen und Daten:</b> scikit-learn, NumPy, Pandas, Pydantic, Jupyter</li>
  <li><b>KI-gestützte Entwicklung:</b> Claude Code, GitHub Copilot</li>
  <li><b>Programmiersprachen:</b> Python, C++, C</li>
  <li><b>Entwicklungswerkzeuge:</b> Git, Docker, pytest, CMake, Linux, Bitbucket Pipelines</li>
  <li><b>Datenbanken:</b> PostgreSQL, MySQL</li>
  <li><b>Arbeitsweise:</b> Scrum (ehemaliger Scrum Master), Agile, Jira</li>
</ul>
</section>
<section>
<h2>Zertifikate</h2>
<ul class="skills">
  <li><b>Claude Code in Action</b>, Anthropic (2026)</li>
</ul>
</section>
<section>
<h2>Sprachen</h2>
<p>Italienisch (Muttersprache), Englisch (verhandlungssicher), Deutsch (gute Kenntnisse), Rumänisch (Grundkenntnisse).</p>
<p>Ausführlicher Lebenslauf auf Anfrage.</p>
</section>
