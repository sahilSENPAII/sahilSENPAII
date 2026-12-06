<h1 align="center">Hi, I'm Sahil Ray</h1>

<h3 align="center">Software Engineer · LLM Infrastructure & AI Systems · Python · C++ · FastAPI</h3>

<p align="center">
  <code>B.Tech ECE @ BIT Mesra</code>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sahil-ray-36362b312/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:sahilray2007@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://komarev.com/ghpvc/?username=sahilSENPAII&label=Profile%20views&color=0e75b6&style=for-the-badge" alt="Profile views"/>
</p>

---

## About Me

- Pre-final year B.Tech, Electronics & Communication Engineering, **BIT Mesra**
- Former **SWE Intern @ NETSCOUT**, where I built a production LLM routing gateway
- Interested in **LLM infrastructure**: gateways, routing, agent orchestration and reliable AI systems
- Contributing to open source: 4 merged PRs in **Apache Airflow**

---

## Experience

| Role | What I built |
|---|---|
| **SWE Intern, NETSCOUT** | Production LLM routing gateway in **FastAPI** and **asyncio**, with circuit breakers, rate limiting and multi-strategy load balancing across LLM providers (proprietary) |

---

## Featured Projects

| Project | Description | Highlights |
|---|---|---|
| **LLM Routing Gateway** <br/><sub>internship project, NETSCOUT (proprietary)</sub> | Production gateway that routes requests across multiple LLM providers | FastAPI, asyncio, circuit breakers, rate limiting, multi-strategy load balancing |
| [**Murmur**](https://github.com/sahilSENPAII/murmur) | Event-driven AI agent orchestrator: a planner builds a task graph, worker agents run in parallel, validators request revisions, a synthesizer produces the answer | Next.js, Go, PostgreSQL, Redis, Temporal |
| [**Leash**](https://github.com/sahilSENPAII/LEASH-Spending-Firewall-for-AI-agents) | Spending firewall between AI agents and PayPal: every agent payment is checked against user-signed limits and gets ALLOW, STEP_UP (human approval) or BLOCK, to stop prompt-injected agents from overspending | FastAPI, MCP server, Ed25519-signed mandates, Groq LLM intent judge, XGBoost anomaly model, hash-chained audit log, PostgreSQL, React + AG Grid, deployed on Render |
| [**SpecFirewall**](https://github.com/sahilSENPAII/SpecFirewall) <br/><sub>in progress</sub> | Turns Confluence ADRs and Jira specs into enforced guardrails for coding agents: changes are checked over MCP before push and by Bitbucket merge checks, with findings citing the exact ADR text and diff lines | FastAPI, Atlassian Forge, MCP, deterministic checks before an LLM judge, hash-chained waiver log |
| [**Marg (Smart India Hackathon 2026)**](https://github.com/ranjesh24/sih-tracker) <br/><sub>4-person team project, I owned the backend and the ML workflow</sub> | City-wide multi-camera vehicle tracking and re-identification for Indian roads, fusing plate OCR, visual Re-ID and a spatio-temporal feasibility gate | YOLOv8 + ByteTrack, OSNet Re-ID, EasyOCR, FastAPI + SQLite + FAISS, React + TypeScript + Leaflet. Cleared the BIT Mesra internal round |
| [**UPI Fraud Detection**](https://github.com/sahilSENPAII/upi-fraud-detection) | End-to-end fraud detection system on the PaySim dataset (6.3M transactions) | XGBoost, SMOTE for class imbalance, SHAP explanations, FastAPI + React, Dockerized |
| [**Medical QA with LoRA**](https://github.com/sahilSENPAII/medical-qa-lora) | Fine-tuned LLaMA-3.2-1B-Instruct on MedQuAD with LoRA / PEFT on a Colab T4 | ROUGE-L 0.180 → 0.195, BERTScore-F1 0.839 → 0.841 |

---

## Open Source

| Project | Contribution | Status |
|---|---|---|
| [**Apache Airflow**](https://github.com/apache/airflow) | [Prevent bulk pool delete from removing default_pool](https://github.com/apache/airflow/pull/76566) | Merged |
| [**Apache Airflow**](https://github.com/apache/airflow) | [Fix mapped XCom slices with out-of-range bounds returning wrong rows](https://github.com/apache/airflow/pull/75015) | Merged |
| [**Apache Airflow**](https://github.com/apache/airflow) | [Apply note before state in bulk Dag run update so listeners see it](https://github.com/apache/airflow/pull/74890) | Merged |
| [**Apache Airflow**](https://github.com/apache/airflow) | [Fix duplicated asset events when name_prefix_pattern matches all](https://github.com/apache/airflow/pull/74816) | Merged |

---

## Tech Stack

**Languages**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go"/>
</p>

**Backend & Infra**

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Apache Kafka"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
</p>

**ML & LLMs**

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/LoRA%20%2F%20PEFT-6E40C9?style=for-the-badge" alt="LoRA / PEFT"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge" alt="YOLOv8"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge" alt="FAISS"/>
</p>

**Frontend**

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
</p>

**Tools**

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>
</p>

---

## GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=sahilSENPAII&show_icons=true&theme=github_dark&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://streak-stats.demolab.com?user=sahilSENPAII&theme=github-dark-blue&hide_border=true" alt="GitHub streak"/>
</p>
