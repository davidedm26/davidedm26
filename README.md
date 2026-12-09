# Davide Di Matteo

**Machine Learning & AI Engineer · Inference, Edge AI & Multimodal Systems**  
M.Sc. Computer Engineering Candidate @ University of Naples Federico II

[Portfolio & CV](https://davidedm26.github.io/) · [LinkedIn](https://www.linkedin.com/in/davide-di-matteo-4b383a267) · [Email](mailto:davidedimatteo2206@gmail.com)

---

I design, optimize, and deploy machine learning systems with a focus on **hardware-aware VLM/LLM inference on edge devices**, **multi-agent RAG pipelines**, and **reproducible MLOps & data engineering**. Previously **Junior Data Engineer at Midas Analytics** (Hong Kong, remote), building containerized Python ETL and scraping pipelines on AWS.

### Featured Work

| Project | Scope | Highlights | Access |
| :--- | :--- | :--- | :--- |
| **Edge VLM Inference Optimization & `vlm-dim`** | M.Sc. Thesis | Hardware-aware optimization of 2B–9B VLMs on **NVIDIA Jetson Orin NX (8 GB)** with `llama.cpp` (language K-quants/`imatrix`, vision encoder & KV-cache quantization, visual-token budgets, roofline & memory-wall profiling) + **`vlm-dim`**, a custom CLI/TUI for GGUF inspection, edge RAM sizing, mixed-precision quantization, and live `tegrastats` probing. | [Case Study](https://davidedm26.github.io/#thesis-vlm) *(Private)* |
| [**MedFactCheck**](https://github.com/davidedm26/med-fact-check) | Team Project · Multi-Agent AI | Stateful LangGraph Map-Reduce pipeline for biomedical claim verification with async hybrid retrieval (BM25 + INT8 MedCPT) over Europe PMC & UniProt, FastAPI SSE, MongoDB, Docker; benchmarked on BioASQ, SciFact & HealthFC. | [Repository](https://github.com/davidedm26/med-fact-check) |
| [**LegalAIze**](https://github.com/davidedm26/LegalAIze) | Course Prototype · MLOps & RAG | Automated EU AI Act & ISO/IEC 42001 compliance auditing pipeline using pre-computed RAG, Qdrant, MLflow, DagsHub, DVC, FastAPI, Streamlit, and Docker. | [Repository](https://github.com/davidedm26/LegalAIze) |
| **XAI & Adversarial Analysis for Edge IIoT** | Co-Authored Research | Continual Learning (FACIL/BiC) on CNN & `BiflowTransformer` intrusion detection in PyTorch; Gradient SHAP, UMAP & adversarial perturbations to study robustness and shortcut learning. | [Case Study](https://davidedm26.github.io/#xai-iiot) *(Private)* |
| **Production Data Pipelines & Scrapers** | Industry · Midas Analytics | 15+ containerized Python ETL pipelines & web scrapers (`docker buildx` ARM64) for Asian & global corporate/financial sources feeding MongoDB and Amazon S3 on AWS EC2. | [Case Study](https://davidedm26.github.io/#midas-pipelines) *(Private)* |

### Technical Stack

- **LLM / VLM & Inference:** `llama.cpp`, GGUF, quantization (`Q8`/`Q4`/`Q3`/`Q2`, `imatrix`), KV-cache & vision-encoder precision, multimodal prefill/decode & roofline profiling, LangGraph, Hybrid RAG, ONNX Runtime, MLflow
- **ML & Deep Learning:** PyTorch, Keras, Hugging Face, Computer Vision, NLP, XAI (SHAP, UMAP), Continual Learning
- **Data, Systems & Cloud:** Linux, Docker, Git, GitHub Actions, AWS (EC2, S3), FastAPI, MongoDB, Qdrant, ChromaDB, Apache Spark, Neo4j
- **Languages:** Python, C/C++, SQL, TypeScript/JavaScript, Bash

### Focus & Availability

- Finishing my **M.Sc. in Computer Engineering** at University of Naples Federico II (expected Feb 2027, minimum expected grade 110/110).
- Open to **Machine Learning Engineer**, **AI Engineer**, and **Inference / Edge AI** roles (full-time or thesis-to-hire).
- Full project case studies, academic work, and CV available at **[davidedm26.github.io](https://davidedm26.github.io/)**.