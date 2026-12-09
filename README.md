<h1 align="center">Hi, I'm Sathvika 👋</h1>
<h3 align="center">AI Engineer · LLM Systems · Healthcare AI · Azure AI Foundry · RAG · MLOps</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/sathvikareddy6678" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://sathvikaportfolio.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/>
  </a>
  <a href="mailto:sathvikareddy507@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

---

## 🧠 About Me

I'm an **AI Engineer** with 5+ years of experience across healthcare, telecom and fintech, building AI, ML and data systems that run in production.

- 🏥 **Healthcare AI (current):** I build LLM services for healthcare revenue recovery in a HIPAA-regulated environment, including PHI de-identification, on-prem GPU model serving with **vLLM**, and moving AI workloads to **Azure AI Foundry**.
- 🧩 **Reliable LLM design:** I keep LLMs to the language work (reading and interpreting text) and put calculations and decision rules in deterministic Python, so results can be traced and checked.
- 🔍 **RAG & document intelligence:** I build retrieval pipelines with FAISS and Azure AI Search, plus document summarization, Q&A and extraction.
- ☁️ **Cloud & MLOps:** I deploy on Azure (Function Apps, Container Apps, DevOps CI/CD, Key Vault, managed identity) and AWS, using Docker, Kubernetes and MLflow.

📍 Currently: **AI Engineer @ ERISA Recovery** · Previously: **Verizon**, **Molina Healthcare**, **PayPal**

---

## 🚀 Featured Work

### 🗂️ AI Backlog Triage & Recommendation Engine
`Python` `SQL Server` `LLM` `Prompt Engineering`
> **Flow:** records open 90+ days → LLM reads the case notes → Python applies the calculations and decision rules → close / reassign / follow-up recommendation → daily leadership report

The LLM only interprets free text, and every decision rule lives in Python. I validated the success-rate logic against 30,000+ historical records, and the tool was approved for daily leadership reporting.

### 🩺 Medical Document Timeline Summarizer (On-Prem + Azure AI Foundry)
`FastAPI` `vLLM` `SSE` `Azure AI Foundry` `Document Intelligence` `De-identification Service` `Function Apps`
> **Flow:** scanned documents + medical record notes → OCR → PHI de-identification → LLM → real values restored → dated event timeline + analysis report

The model only ever sees de-identified text. Coverage is under the HIPAA BAA, and a Data Zone deployment keeps inference in the US. I benchmarked Foundry models against the on-prem version and run a nightly shadow job to compare accuracy and speed with production.

### 🎯 Similar-Case Scoring Engine
`Python` `SQL Server` `Data Warehouse`
> **Flow:** new case → search historical cases → match across 3 tiers → apply 29 reason-code weights → ranked similar cases with outcomes

A deterministic scoring pipeline, so results can be repeated and explained. Scores were validated against warehouse records and expert feedback.

### 📞 LLM-Powered Call Summarization Pipeline
`Python` `vLLM` `Ollama`
> **Flow:** call transcript → LLM summary → two-tier verification → summary linked to the correct record

I fixed calls being linked to the wrong records by adding two-tier verification, tested on 305 calls, and migrated model serving from Ollama to vLLM.

<sub>These systems were built in a professional setting. The code is proprietary and not public.</sub>

---

## 🛠️ Tech Stack

### 🤖 Generative AI & LLMs
![Azure AI Foundry](https://img.shields.io/badge/Azure%20AI%20Foundry-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

**Techniques:** RAG, LLM agents, prompt engineering (zero-shot, few-shot, CoT), embeddings, vector search, LLM evaluation, guardrails, fine-tuning (LoRA/PEFT)

### 💻 Languages & Backend
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Libraries:** Pandas, NumPy, PyTorch, TensorFlow, Keras · **Serving:** GPU model serving, REST APIs, SSE streaming

### ☁️ Cloud
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white)

**Azure:** AI Foundry, OpenAI, Function Apps, Container Apps, AI Document Intelligence, De-identification Service, AI Search, Key Vault, managed identity, DevOps CI/CD · **AWS:** S3, Lambda, Glue · **GCP:** Vertex AI

### 🗄️ Data & Vector Stores
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoft-sql-server&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apache-spark&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apache-airflow&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)

**Vector DBs:** FAISS, Azure AI Search, Pinecone, Weaviate, ChromaDB

### ⚙️ MLOps & Monitoring
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square&logo=azure-devops&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**Responsible AI & compliance:** SHAP, LIME, PHI de-identification, HIPAA

---

## 💼 Experience

| Role | Company | Dates |
|---|---|---|
| AI Engineer | ERISA Recovery (Healthcare Revenue Solutions) | Jun 2026 – Present |
| Gen AI Engineer | Verizon | Nov 2025 – May 2026 |
| AI/ML Engineer | Molina Healthcare | Aug 2023 – Oct 2025 |
| Data Scientist | PayPal | Jun 2020 – Jul 2022 |

---

## 🏅 Certifications

- 🧠 Microsoft Certified: Azure AI Engineer Associate
- ☁️ AWS Certified Cloud Practitioner
- 📊 Business Analytics & Data Science, Missouri University of Science and Technology

## 🎓 Education

| Degree | Institution | GPA |
|---|---|---|
| M.S. Information Science | Missouri University of Science & Technology | 3.7 |
| B.Tech Computer Science | Teegala Krishna Reddy Engineering College | 3.6 |
