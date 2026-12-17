# Hi, I'm Alex Picard 👋

I build ML systems end to end: training, serving, drift detection, and retraining. I'm an ML Data Associate II at Amazon in Boston and am completing an MS in Software Development at Boston University (May 2027).

---

## 🛠️ Tech Stack

**Languages:** Python · TypeScript · JavaScript · Java · C/C++

**Frameworks & Libraries:** React · FastAPI · Spring Boot · Node.js/Express · Flask · PyTorch · TensorFlow

**Data & Infrastructure:** PostgreSQL · pgvector · Redis · MongoDB · SQLite · Docker · AWS · Git · GitHub Actions (CI/CD)

**AI / ML:** Retrieval-augmented generation (RAG) · vector search (HNSW) · ONNX Runtime · LightGBM · LLM evaluation · PINNs

---

## 💼 What I'm Up To

- 🤖 **ML Data Associate II at Amazon**, engineering high-quality training datasets for LLMs across classification, ranking, and adversarial testing tasks
- ⚾ **The Bullpen** ran through the 2026 MLB season and is offline for the off-season
- 🎓 **MS in Software Development at Boston University** (2025–2027)
- 🔬 Previously an **ML Research Assistant** at UMaine's Advanced Structures and Composites Center, building multi-fidelity physics-informed neural networks in PyTorch

---

## 🚀 Featured Projects

### [The Bullpen](https://github.com/Alexm-picard/the-bullpen)
Self-hosted baseball analytics platform that served four ML models (LightGBM pitch models and a 30-park multi-head MLP) through the 2026 MLB season from a Java 21 / Spring Boot API with in-process ONNX Runtime. Hand-built ML systems layer: versioned model registry with feature-schema-hash enforcement, shadow A/B routing, PSI and calibration drift detection, and a human-gated retraining queue (one unattended retrain on ~1.2M batted balls in 96.8 minutes). The post-pitch model beat a logistic-regression baseline (Brier 0.104 vs. 0.149). 2,400+ tests, CI-enforced temporal-leakage and ONNX parity checks, 34 Prometheus alerts, and drilled backup restores.

### [StudyForesight](https://studyforesight.com) · [repo](https://github.com/Alexm-picard/studyforesight)
RAG study platform (FastAPI, React 19/TypeScript, Postgres + pgvector, Redis): an LLM tutor that answers only from the user's own uploads (PDFs, image OCR, Whisper audio, Word docs) and cites its source passages. Two-stage retrieval (pgvector HNSW search, then MMR reranking) behind a Redis semantic cache; idempotent ingestion through FastAPI background tasks and a durable QStash queue; per-provider circuit breakers, rate limiting, and prompt-injection hardening. 1,339 backend tests at 86.93% line coverage.

### [Multi-Fidelity PINN](https://github.com/Alexm-picard/Multi-Fidelity-Physics-Informed-Neural-Network)
ECE 491 Deep Learning final project, built with Max Ernenwein: a PyTorch multi-fidelity physics-informed neural network that corrects a model trained on plentiful low-fidelity data with sparse high-fidelity data, applied to concrete compressive strength. Builds on my multi-fidelity active-learning research at the Advanced Structures and Composites Center.

### [Cloud Microservices To-Do App](https://github.com/Alexm-picard/COS-442-Cloud-Computing-Final-Project)
Four Flask services behind an Nginx reverse proxy with three Redis instances, orchestrated with Docker Compose. First deployed on Jetstream2, then migrated to AWS EC2. Final project for COS 442 (Cloud Computing) at UMaine.

---

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexpicard0/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=About.me&logoColor=white)](https://alexpicard.info)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:am.picard03@gmail.com)
