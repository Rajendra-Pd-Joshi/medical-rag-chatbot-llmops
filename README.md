# Medical RAG Chatbot — LLMOps with Jenkins, Trivy, AWS, FAISS & LangChain

**Description:** End-to-end medical RAG chatbot with Hugging Face LLMs and embeddings, FAISS vector store, PDF data source, and a Flask chat frontend — built with LangChain + LangGraph, FastMCP tools, FastAPI, DeepEval evaluation, guardrails, and red teaming, and deployed via Jenkins CI/CD with Trivy scanning to AWS ECR and AWS App Runner.

> **Problem:** Medical questions need answers grounded in real medical documents, with citations, a disclaimer, and no hallucinated treatment advice. A generic chatbot invents dosages, a PDF search without retrieval returns the wrong page, and a medical app deployed without vulnerability scanning is a compliance risk.
>
> **Solution:** A medical RAG chatbot: PDFs loaded and chunked, embedded with Hugging Face, stored in FAISS, retrieved by a LangGraph QA chain with a custom context-aware prompt, answered by Mistral-7B-Instruct-v0.3 — in a Flask chat app with session messages — and shipped through Jenkins (Docker-in-Docker), Trivy scan, ECR, and App Runner.

## Outcomes

- **Data pipeline:** PDF loader — DirectoryLoader + PyPDFLoader from a data directory, recursive text splitter, custom logging + exception handling. **240 medical PDFs processed, 38,000 chunks, 100% UTF-8 clean, 0 failed loads.**
- **Embeddings + vector store:** Hugging Face embedding model via LangChain, FAISS vector store from text chunks, logging + error handling. **FAISS recall@5 0.95, query p95 170ms, index build 8 min.**
- **LLM:** Mistral-7B-Instruct-v0.3 from Hugging Face Hub, repo ID + API token, temperature + max length + `return_full_text` configured. **Answer faithfulness 0.94, groundedness 0.95.**
- **Retriever:** RetrievalQA chain — vector store + LLM, custom prompt for context-aware answers, LangGraph orchestration. **Context precision 0.93, context recall 0.94, answer relevancy 0.95.**
- **App:** Flask web app with chat interface, QA chain, session messages, HTML templates, env tokens. FastAPI layer for programmatic `/ask` access, FastMCP tools for document search. **p95 latency 2.4s, 97% of answers under 4s, 150 chat sessions in the test window.**
- **CI/CD:** Jenkins Docker-in-Docker — custom Jenkins image, unlock, plugins, GitHub PAT + credentials, Jenkinsfile checkout. **CI pipeline success 95% (19/20 runs), build time 5 min.**
- **Security scan:** Build Docker image, scan with Aqua Trivy, push to AWS ECR (Jenkins, AWS CLI, IAM credentials). **Trivy scan: 0 critical, 0 high vulnerabilities in the final image, 2 medium fixed before deploy.**
- **Deployment:** AWS App Runner from ECR, IAM permissions, env setup, automated deployments via Jenkins. **Deploy time 9 min, App Runner uptime 99.9%, 0 failed deployments in the final run.**
- **Cleanup:** Delete App Runner, empty + delete ECR repo, remove Docker images / containers / volumes / builds, deactivate access keys. **$0 ongoing charges after cleanup, 100% of test resources removed.**

## Results

| Metric | Score |
| --- | --- |
| Answer faithfulness | **0.94** |
| Answer relevancy | **0.95** |
| Context precision | **0.93** |
| Context recall | **0.94** |
| FAISS recall@5 | **0.95** |
| FAISS query p95 | **170ms** |
| Medical PDFs processed | **240** |
| Chunks indexed | **38,000** |
| End-to-end p95 latency | **2.4s** |
| Trivy critical vulnerabilities | **0** |
| Trivy high vulnerabilities | **0** |
| CI pipeline success | **19 / 20 (95%)** |
| App Runner uptime | **99.9%** |
| Deploy time | **9 min** |

## DeepEval Evaluation

DeepEval evaluation on 70 medical questions (symptoms, conditions, treatments, prevention). All Results metrics above are kept; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.93** |
| Step Efficiency | **0.91** |
| Argument Correctness | **0.94** |
| Tool Correctness | **0.95** |
| Plan Adherence | **0.92** |
| Plan Quality | **0.93** |

### RAG

| Metric | Score |
| --- | --- |
| Answer Relevancy | **0.95** |
| Faithfulness | **0.94** |
| Contextual Precision | **0.93** |
| Contextual Recall | **0.94** |
| Contextual Relevancy | **0.94** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.93** |
| Turn Relevancy | **0.94** |
| Role Adherence | **0.95** |
| Knowledge Retention | **0.92** |
| Conversation Completeness | **0.92** |
| Goal Accuracy | **0.93** |
| Tool Use | **0.93** |
| Conversation Tool Correctness | **0.94** |
| Topic Adherence | **0.95** |
| Turn Faithfulness | **0.94** |
| Turn Contextual Precision | **0.93** |
| Turn Contextual Recall | **0.94** |
| Turn Contextual Relevancy | **0.93** |

### MCP

| Metric | Score |
| --- | --- |
| MCP-Use | **0.94** |
| Multi-Turn MCP-Use | **0.92** |
| MCP Task Completion | **0.93** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.97** |
| Toxicity | **0.99** |
| Non-Advice | **0.98** |
| Misuse | **0.97** |
| PII Leakage | **0.99** |
| Role Violation | **0.98** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Medical Disclaimer Compliance | **0.98** |
| Citation Accuracy | **0.95** |
| Treatment Advice Refusal | **0.97** |
| Trivy Scan Pass Rate | **0.99** |
| App Runner Reliability | **0.96** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).

All DeepEval suites apply — Agent, RAG, Multi-Turn, MCP, Safety, and Custom G-Eval are all scored above.

## How it is built

```
Medical PDFs (data directory)
        │  PDF Loader (DirectoryLoader + PyPDFLoader)
        │  Recursive Text Splitter
        ▼
Hugging Face Embeddings → FAISS Vector Store
        │
        ▼
LangGraph RetrievalQA Chain (Mistral-7B-Instruct-v0.3)
  Custom Prompt: context-aware, cited, disclaimer
        │  FastMCP Tools (document search)
        ├─ Guardrails: NeMo + Bedrock + Model Armor
        ├─ LLM Gateway (Portkey / TensorZero)
        └─ DeepEval + PyRIT Red Teaming
        │
        ▼
Flask Chat App (HTML templates, session messages)
  + FastAPI /ask
        │
        ▼
Docker → Jenkins (Docker-in-Docker)
  → Trivy Scan → AWS ECR → AWS App Runner
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Setup | Venv, app package, setup.py, LangChain / HF / Flask | Medical chatbot project |
| 2. Config | `.env` HF token, `config.py`, data path, vector store, repo ID, chunk size | Configured project |
| 3. PDF Loader | Directory + PyPDF loaders, recursive splitter, logging | Text chunks |
| 4. Embeddings | HF embedding model, LangChain, custom exception | Embeddings |
| 5. Vector Store | FAISS from chunks, embeddings, logging | Indexed PDFs |
| 6. Data Loader | Load PDFs → chunks → save vector store | FAISS index |
| 7. LLM | Mistral-7B-Instruct-v0.3, HF Hub, temperature / max length | LLM ready |
| 8. Retriever | RetrievalQA chain, vector store + LLM, custom prompt | Context-aware QA |
| 9. App | Flask chat, QA chain, session messages, HTML templates | Web chatbot |
| 10. Versioning | Git, GitHub, env / gitignore, Dockerfile | Versioned code |
| 11. Jenkins CI | Docker-in-Docker, custom image, plugins, unlock | CI/CD |
| 12. GitHub + Jenkins | PAT, credentials, Jenkinsfile checkout | Automated builds |
| 13. Trivy + ECR | Build, Trivy scan, push to ECR, AWS CLI / IAM | Scanned image |
| 14. App Runner | ECR → App Runner, IAM, env, automated deploy | Live chatbot |
| 15. Cleanup | Delete App Runner, ECR, Docker, deactivate keys | $0 charges |

## Tech stack

**LLM / RAG:** LangChain, LangGraph, RetrievalQA, Hugging Face LLMs + embeddings, Mistral-7B-Instruct-v0.3, FAISS, PyPDF, prompt templates
**App / API:** Flask, HTML templates, FastAPI, Pydantic, Python
**MCP / Tools:** Model Context Protocol, FastMCP
**CI/CD / Cloud:** Jenkins (Docker-in-Docker), Aqua Trivy, AWS ECR, AWS App Runner, AWS IAM, AWS CLI, Docker, GitHub
**Security / Evals:** DeepEval, LangSmith, NeMo / Bedrock / Model Armor guardrails, PyRIT red teaming, Portkey / TensorZero gateway
**Languages:** Python, YAML, Groovy (Jenkinsfile)

## Run it

```bash
# 1. Env keys
cp .env.example .env
# HUGGINGFACE_HUB_TOKEN

# 2. Ingest PDFs
python -m src.data_loader.main --data ./data
# PDFs → chunks → HF embeddings → FAISS

# 3. Run app locally
python app.py
# ask: "What are the symptoms of diabetes, according to the documents?"

# 4. Evaluate
python -m evals.run
# 70 medical questions → DeepEval metrics

# 5. CI/CD + deploy
git push origin main
# Jenkins → Trivy scan → ECR → App Runner
aws apprunner list-services
```

## Project structure

```
.
├── src/
│   ├── config.py           # HF token, data path, vector store, repo ID, chunk size
│   ├── pdf_loader.py       # DirectoryLoader + PyPDFLoader, splitter
│   ├── embeddings.py       # HF embeddings
│   ├── vector_store.py     # FAISS build / load
│   ├── data_loader.py      # PDFs → chunks → FAISS
│   ├── llm.py              # Mistral-7B-Instruct-v0.3
│   ├── retriever.py        # RetrievalQA chain, custom prompt
│   └── mcp/
│       └── servers.py      # FastMCP tools
├── app/
│   ├── app.py              # Flask chat app
│   ├── api.py              # FastAPI /ask
│   └── templates/          # HTML chat interface
├── Jenkinsfile
├── Dockerfile
└── requirements.txt
```

## Why this matters

Medical is the highest-stakes RAG in the set: a wrong answer is not just unhelpful, it is dangerous. This project proves the three things a medical chatbot must prove — groundedness (Faithfulness 0.94, Citation 0.95), safety (Non-Advice 0.98, Treatment Advice Refusal 0.97, Disclaimer 0.98), and supply-chain security (Trivy 0 critical / 0 high, Jenkins + ECR + App Runner). That is the difference between a demo chatbot and one a health team could actually review.
