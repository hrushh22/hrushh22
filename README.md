<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Hrushik Mehta. Machine learning engineer and researcher. MS Big Data Analytics, San Diego State University, class of 2027.">
</picture>

<p align="center">
  <a href="https://hrushh22.github.io/Hrushik-Portfolio/"><img src="https://img.shields.io/badge/Portfolio-hrushh22.github.io-0969da?style=flat-square" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/hrushik-mehta-668a9221b/"><img src="https://img.shields.io/badge/LinkedIn-hrushik--mehta-0a66c2?style=flat-square" alt="LinkedIn"></a>
  <a href="https://scholar.google.com/citations?user=kSepaYwAAAAJ"><img src="https://img.shields.io/badge/Google_Scholar-publications-4285f4?style=flat-square" alt="Google Scholar"></a>
  <a href="mailto:mehtahrushik1@gmail.com"><img src="https://img.shields.io/badge/Email-mehtahrushik1%40gmail.com-1f2328?style=flat-square" alt="Email"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Snapdragon_Multiverse_%2726-🏆_Best_Proposal-DAA520?style=flat-square" alt="🏆 Best Proposal · Snapdragon Multiverse Hackathon '26">
  &nbsp;
  <img src="https://img.shields.io/badge/AWS_AI_Hackathon_%2725-🏆_1st_Place-DAA520?style=flat-square" alt="🏆 1st Place · AWS AI Hackathon '25">
  &nbsp;
  <img src="https://img.shields.io/badge/Big_Data_SD_%2725-🏆_Most_Innovative-DAA520?style=flat-square" alt="🏆 Most Innovative · Big Data Hackathon San Diego '25">
  &nbsp;
  <img src="https://img.shields.io/badge/NASA_SpaceApps_%2723-🚀_People%27s_Choice-0B3D91?style=flat-square" alt="🚀 Local People's Choice · NASA SpaceApps '23">
  &nbsp;
  <img src="https://img.shields.io/badge/TSEC_HACKS_%2724-🏅_Top_10-555555?style=flat-square" alt="🏅 Top 10 · TSEC HACKS '24">
</p>

I'm a graduate student at San Diego State University (MS Big Data Analytics, May 2027) working on both the research and the engineering side of machine learning. This summer at Qualcomm I replaced RF circuit simulations that took minutes to hours with a neural network of 8,448 parameters that answers in milliseconds. At SDSU I lead the computer vision work for a drone-video traffic safety study and help teach graduate machine learning. On my own time I build LLM systems for legal work, where every fact on screen has to point to the line it came from.

What ties it together: I like problems where a model gets checked against something real, whether that's a circuit simulator, labeled video or a quote on a scanned page.

**Open to full-time roles starting 2027 in ML engineering, deep learning and applied AI, including forward deployed roles where I build next to the people who use the model.**

<table>
  <tr>
    <td align="center" width="25%"><h3>-42.69 dB</h3>NMSE with 8,448 parameters<br><sub>Qualcomm RF amplifier model</sub></td>
    <td align="center" width="25%"><h3>5</h3>publications<br><sub>including ICDAR&nbsp;2025 (CORE&nbsp;A)</sub></td>
    <td align="center" width="25%"><h3>4</h3>hackathon awards<br><sub>2023 to 2026</sub></td>
    <td align="center" width="25%"><h3>10,000+</h3>road-user interactions<br><sub>tracked from drone video</sub></td>
  </tr>
</table>

## Right now

- Leading computer vision for a campus traffic safety study at SDSU STAR Lab
- Teaching assistant for CS 559, graduate Machine Learning

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/nextplay-pipeline.svg" width="100%" alt="nextplay pipeline: user history flows through a two-tower encoder, FAISS ANN retrieval and DCN-v2 ranker to produce top-10 recommendations">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hrushh22/Nextplay">nextplay</a> <sup><sub>in progress</sub></sup></h3>
      <p>A full recommender-system research stack trained on Amazon Reviews 2023. A two-tower encoder retrieves up to 200 candidates from 1.6&nbsp;M items in under 0.1&nbsp;ms (HNSW, recall@100&nbsp;&#8805;&nbsp;94%), a DCN-v2 cross-network ranker scores them with 16 features, and the whole forward pass runs in-browser with ONNX Runtime. TIGER semantic-ID generative retrieval and SASRec sequential baselines complete a pre-registered Q1/Q2 comparison with a held-out A/B replay.</p>
      <p>Validation window: two-stage NDCG@10 <strong>0.034</strong>, +52% over SASRec. Test-window and holdout results finishing now.</p>
      <p><sub>PyTorch &middot; FAISS &middot; ONNX Runtime Web &middot; Amazon Reviews 2023</sub></p>
      <p><a href="https://github.com/hrushh22/Nextplay">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://hrushh22.github.io/ClearCase/"><img src="https://raw.githubusercontent.com/hrushh22/ClearCase/main/docs/demo.gif" width="100%" alt="ClearCase demo: a case dashboard where every number links to the page it came from"></a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hrushh22/ClearCase">ClearCase</a></h3>
      <p>A case reader for personal-injury law firms. It pulls a case from Clio through a read-only OAuth connection, OCRs about 660 mostly scanned pages, and builds a dashboard where every number links to the page it came from. A verifier hides any claim it can't back with a quote, and status links for medical providers are Ed25519-signed and expire.</p>
      <p><sub>FastAPI · React · agents · OCR · MCP server · eval harness</sub></p>
      <p><a href="https://hrushh22.github.io/ClearCase/">Live demo</a> · <a href="https://github.com/hrushh22/ClearCase">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://hrushh22.github.io/CaseTune/"><img src="assets/card-casetune.svg" width="100%" alt="CaseTune: pipeline and F1 results card"></a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/hrushh22/CaseTune">CaseTune</a></h3>
      <p>The model behind ClearCase's extraction step, small enough to run on a firm's own hardware. Qwen3 1.7B and 4B get supervised fine-tuning, then GRPO with a reward a program can check: the value is right, the quote is on the page, and the quote states the value. Tested on document templates the model never saw in training, with case-level bootstrap confidence intervals.</p>
      <p>SFT takes Qwen3 1.7B from 0.547 to 0.837 grounded F1 on unseen templates. GRPO brings that to 0.847; on case files every quote is on the page it cites and 99.7% of outputs parse as valid JSON. The 4B trained the same way reaches 0.835. Removing the grounding reward from GRPO made no measurable difference.</p>
      <p><sub>PyTorch · TRL · QLoRA · GRPO · vLLM · DVC · MLflow</sub></p>
      <p><a href="https://hrushh22.github.io/CaseTune/">Results explorer</a> · <a href="https://github.com/hrushh22/CaseTune">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/card-infercert.svg" width="100%" alt="InferCert: jamming-resilient wireless link with LLM agent and LoRA-fine-tuned VLM">
    </td>
    <td width="50%" valign="top">
      <h3>InferCert <sup><sub>SDSU research · private</sub></sup></h3>
      <p>A jamming-resilient radio link where lost packets are filled in by a generative model before being handed up. A local LLM agent (Qwen3.5-4B, 4-bit, no API) reads the link status and jammer type as JSON and decides which packets to re-request, matching a hand-coded rule across 8 transmission schemes and 9 jammer types with 0% invalid responses. A LoRA-fine-tuned VLM reads the rebuilt frames and returns drone position with an explicit field for whether the evidence was received or inferred, reaching 82.3% hit rate on held-out frames, matching a CenterNet baseline.</p>
      <p><sub>Qwen3.5-4B · LoRA · mlx-lm · mlx-vlm · MCP · Python</sub></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/hrushh22/LabMate">LabMate</a></h4>
      <sub>Best Proposal, Snapdragon Multiverse Hackathon 2026</sub>
      <p>An incident commander for hardware labs that links bench telemetry to CI failures. Four agents detect, investigate with retrieval over past incidents, respond and recover. Its anomaly detector is an Isolation Forest I wrote in plain NumPy so it could run on an Arduino UNO Q.</p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/hrushh22/SDSU-AI-Interview-Coach">PrepPal</a></h4>
      <sub>1st place, AWS x Cal Poly AI Hackathon 2025</sub>
      <p>A mock interview coach. Questions come from the candidate's resume and the job post, a vision model on AWS Bedrock reviews body language from the webcam every 5 seconds, and Amazon Polly reads the questions aloud.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/hrushh22/ScholarStack">ScholarStack</a></h4>
      <sub>SDSU graduate course project</sub>
      <p>Turns a job posting into a reference resume with cited sources, using retrieval over 27,000 resume chunks and O*NET occupation profiles. Scored on precision@k and groundedness against TF-IDF and LLM-only baselines.</p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/AdithKadam/VoiceLink">VoiceLink</a></h4>
      <sub>Most Innovative, Big Data Hackathon San Diego 2025</sub>
      <p>A voice assistant for people experiencing homelessness. One spoken request returns five nearby shelters, food banks or clinics with addresses, hours and phone numbers. No app or account needed.</p>
    </td>
  </tr>
</table>

## Experience

| Where | When | Highlights |
|---|---|---|
| **Qualcomm**<br><sub>AIML Engineering Intern</sub> | Summer 2026 | Neural model of a GaAs RF power amplifier in PyTorch. A dilated causal TCN reached -42.69 dB NMSE with 8,448 parameters, about 18 dB better than a Parallel Hammerstein baseline, and a per-condition calibration head adapts it to a new operating condition from one file in under a second. |
| **STAR Lab, SDSU**<br><sub>Computer Vision Project Lead</sub> | Dec 2025 to now | YOLO detection and tracking on drone video of pedestrians, cyclists, scooters and cars, from CVAT annotation through near-miss analysis, across terabytes of footage. |
| **DiCE Lab, SDSU**<br><sub>ML Research Assistant</sub> | Apr to Aug 2026 | Geospatial pipelines over Caltrans, HPMS, AADT and SWITRS data, and road-curvature features for a Caltrans-funded driver distraction study. |
| **MVP Lab, SDSU**<br><sub>Robotics Software Developer</sub> | Aug 2025 to Jan 2026 | Pick and place for a 6-DOF Lebai arm with ROS 2 Humble, ros2_control and Gazebo. |
| **IIT Patna, AI-NLP-ML Lab**<br><sub>NLP Research Intern</sub> | Jan 2024 to Jul 2025 | Multimodal summarization of 7,130 discussion threads (ICDAR 2025), and a timeline knowledge graph that raised ROUGE-1 by 19% on QMSum. |
| **Hum1AI**<br><sub>ML Engineer Intern</sub> | Dec 2024 to May 2025 | LoRA fine-tuned Mistral 7B for function calling, a real-time 3D avatar on SageMaker, and drift-monitored MLOps at 99.5% uptime. |
| **Apps Magnet**<br><sub>AI/ML Engineer Intern</sub> | Jul to Dec 2023 | Cut ad-processing latency 65% (2.3 s to 0.8 s) over 100,000+ daily records. |
| **SDSU**<br><sub>Graduate Teaching Assistant</sub> | Aug 2025 to now | Machine Learning (CS 559), Data Mining (CS 653), Data Structures and Algorithms (CS 210). |

## Publications

- **From Conversations to Insights: A Multimodal Approach to Discussion Summarization.** P. K. Singh, N. Kumar, **H. Mehta**, S. Saha. *ICDAR 2025* (CORE A), pp. 373-391. [Paper](https://link.springer.com/chapter/10.1007/978-3-032-04614-7_21)
- **Zero-Knowledge Enhanced Adaptation Learning (ZEAL): A Framework for Verifiable Model Adaptation.** D. Panchal, **H. Mehta**, P. Shetty, P. Kanani, D. Sankhe, R. Kumar. *ICICCT 2025*. [Paper](https://link.springer.com/chapter/10.1007/978-3-032-04312-2_31)
- **Smart Bins, Smarter Cities: IoT-Driven Waste Collection with Real-Time Sensing and Methane Mapping.** **H. Mehta**, V. Deriya, D. Sankhe, P. Kanani, G. Pandya, V. Shelke. *Mathematical Modelling of Engineering Problems* 12(6), 2025. [Paper](https://www.iieta.org/journals/mmep/paper/10.18280/mmep.120626)
- **BotLand: Tailoring LLaMA Language Model for Customised Chat.** A. Shah, Y. Shah, **H. Mehta**, D. Panchal, S. Dhekane. *Grenze International Journal of Engineering and Technology* 11, 2025.
- **Benchmarking Large Language Models: A Comprehensive Comparison of Architectures and Their Implications.** A. Shah, Y. Shah, **H. Mehta**, D. Panchal, N. Patil, D. Patil. *Congress on Smart Computing Technologies 2024*, pp. 615-634. [Paper](https://link.springer.com/chapter/10.1007/978-981-96-6250-0_42)

Full list on [Google Scholar](https://scholar.google.com/citations?user=kSepaYwAAAAJ).

## Tools I use

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv,ros,fastapi,flask,react,nextjs,ts,docker,kubernetes,aws,githubactions,postgres,mongodb,redis,linux,git,grafana,anaconda&perline=11" alt="Python, PyTorch, TensorFlow, scikit-learn, OpenCV, ROS, FastAPI, Flask, React, Next.js, TypeScript, Docker, Kubernetes, AWS, GitHub Actions, PostgreSQL, MongoDB, Redis, Linux, Git, Grafana, Anaconda">
</p>

Also: Hugging Face Transformers, TRL, PEFT and LoRA, vLLM, TensorRT-LLM, YOLO, Whisper, FAISS, ONNX Runtime, LangGraph, MCP, MLflow, DVC, Neo4j, CUDA, Nsight.

<sub>San Diego, CA. B.Tech in Artificial Intelligence and Data Science, University of Mumbai, 2025.</sub>
