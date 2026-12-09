## Sathvika Reddy K

**Senior AI Engineer** building production LLM systems for healthcare.
5+ years across healthcare, telecom and fintech, currently at **ERISA Recovery**.

[LinkedIn](https://www.linkedin.com/in/sathvikareddy6678) · [Email](mailto:sathvikareddy507@gmail.com)

---

### What I do

I design and ship LLM services that people rely on for real decisions, in regulated environments where accuracy and data protection matter more than demos.

- **LLM systems in production:** on-prem GPU serving with vLLM, FastAPI and SSE streaming, and Azure AI Foundry deployments under the HIPAA BAA.
- **PHI-safe pipelines:** OCR, de-identification before any model call, and real values restored afterwards.
- **Reliable by design:** the model reads and interprets text, while calculations and business rules live in tested Python. New logic is validated on historical data and run in shadow next to production before anyone depends on it.
- **Platform work:** migrating AI workloads from on-prem to Azure with Function Apps, Container Apps, Key Vault, managed identity and Azure DevOps CI/CD.

### Selected work

| System | What it does | Result |
|---|---|---|
| AI Backlog Triage & Recommendation Engine | Reviews records open 90+ days and recommends close, reassign or follow up. LLM reads notes, Python decides. | Validated on 30,000+ records; approved for daily leadership reporting |
| Medical Document Timeline Summarizer | Builds dated event timelines and analysis reports from scanned documents and medical notes. | Model only sees de-identified text; nightly shadow runs compare against production |
| Similar-Case Scoring Engine | Ranks historical cases most like a new one using 3 matching tiers and 29 reason-code weights. | Fully deterministic and explainable |
| LLM-Powered Call Summarization Pipeline | Summarizes calls and links each summary to the correct record. | Two-tier verification tested on 305 calls; serving moved from Ollama to vLLM |

Earlier: a RAG assistant on Azure OpenAI at Verizon (27% lower latency, 31% higher answer accuracy), healthcare ML at Molina Healthcare (29% better prediction accuracy) and fraud detection at PayPal.

<sub>These systems were built for employers, so the code is private. I'm glad to walk through the design in an interview.</sub>

### Tech

| Area | Tools |
|---|---|
| LLMs | Azure OpenAI, Azure AI Foundry, vLLM, Ollama, LangChain, RAG, prompt engineering, LLM evaluation |
| Backend | Python, FastAPI, SSE streaming, REST APIs, SQL Server |
| Cloud | Azure (Function Apps, Container Apps, AI Document Intelligence, De-identification Service, AI Search, Key Vault), AWS (S3, Lambda, Glue) |
| ML and data | PyTorch, TensorFlow, scikit-learn, Spark, Airflow, FAISS |
| Delivery | Docker, Kubernetes, Azure DevOps CI/CD, GitHub Actions, MLflow |

### Experience

| Role | Company | Dates |
|---|---|---|
| AI Engineer | ERISA Recovery | 2026 – present |
| Gen AI Engineer | Verizon | 2025 – 2026 |
| AI/ML Engineer | Molina Healthcare | 2023 – 2025 |
| Data Scientist | PayPal | 2020 – 2022 |

M.S. Information Science, Missouri University of Science and Technology · Microsoft Certified: Azure AI Engineer Associate
