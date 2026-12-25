# Hi, I'm Kevin Hartono 👋

**Backend & Applied AI Systems Engineer** based in Surabaya, Indonesia.

I am an Informatics graduate (AI concentration) from Petra Christian University with six months of Go/Echo/MySQL backend internship experience and hands-on engineering building **evaluated LLM workflows, local hybrid MCP retrieval, sub-300ms real-time speech translation, inference roofline benchmarks, and AI model supply-chain security tools**.

[![Portfolio & Benchmarks](https://img.shields.io/badge/Interactive_Portfolio-khgamerv4tv.github.io-0EA5E9?logo=githubpages&logoColor=white)](https://khgamerv4tv.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kevin_Hartono-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kevin-hartono-a37b61311/)
[![Live Thesis Demo](https://img.shields.io/badge/Live_Demo-UMKM_Ad_Generator-FF4B4B?logo=streamlit&logoColor=white)](https://crtjlpzelkunuukw4ntet8.streamlit.app/)
[![Email](https://img.shields.io/badge/Email-kevinhartono4%40yahoo.co.id-6001D2?logo=yahoo&logoColor=white)](mailto:kevinhartono4@yahoo.co.id)

## About me

- 🎓 Bachelor of Informatics (Artificial Intelligence concentration), Petra Christian University (2026)
- 💼 Former Backend Developer Intern at PT Cross Network Indonesia (`Jul 2025 – Dec 2025`) — built Go, Echo, and MySQL REST APIs for a Public Safety Center platform
- 🤖 Shipped an end-to-end generative AI advertising platform for Indonesian UMKM (84% UAT across 10 respondents)
- ⚙️ Build reproducible, guardrail-backed local AI & systems tools with automated test suites and hardware benchmarks
- 🌏 Open to Backend, Applied AI, LLM Systems, and AI Infrastructure roles (Surabaya, hybrid, or remote)

## Featured Repositories

| Project | Stack | Verified Benchmarks & Highlights |
| :--- | :--- | :--- |
| [**`local-hybrid-rag-mcp`**](https://github.com/KhgamerV4Tv/local-hybrid-rag-mcp) | Python, MCP (`stdio` / Streamable HTTP), SQLite FTS5, Embedded Qdrant, `Qwen3-Embedding`, `Jina Reranker` | **10/10 (100%) Hit@5**, MRR `0.825 → 0.933`, **5/5 ID→EN cross-lingual Top-1**, **0 MB GPU VRAM**, strict path-containment & secret-exclusion guardrails |
| [**`wasapi-live-translator`**](https://github.com/KhgamerV4Tv/wasapi-live-translator) | Python, Windows WASAPI, Silero VAD v6, `SenseVoice-Small`, `Faster-Whisper`, `llama-server` CUDA GGUF (`Hy-MT2`), PyQt5 | **192.9 ms (5.09× speedup)** on `1.8B` & **302.5 ms (3.24×)** on `7B` vs `981.6 ms` baseline on RTX 5070 Ti; `0` pure-BGM hallucinations; 3-layer hot-reload glossary |
| [**`model-audit`**](https://github.com/KhgamerV4Tv/model-audit) | Zero-Dependency Python Stdlib (`struct`, `pickletools`, `zipfile`, `urllib`) | Passive supply-chain scanner for GGUF `v1–v3`, `BASALTMF v2–v3`, Safetensors, Pickle opcodes, `CVE-2024-34359` SSTI, poisoned `chat_template` droppers & HF HTTP `Range` pre-scans (**43 GiB in <1s**) |
| [**`llm-roofline-bench`**](https://github.com/KhgamerV4Tv/llm-roofline-bench) | Zero-Dependency Python Stdlib (`nvidia-smi`, `llama-server` HTTP) | GPU memory-bandwidth roofline calculator + `A1 → B → A2` single-lever harness detecting WDDM VRAM spill cliffs (`147 → 31 tok/s`) & Flash Attention KV regressions |
| [**`manga-batch-orchestrator`**](https://github.com/KhgamerV4Tv/manga-batch-orchestrator) | Python Stdlib, CBZ/`ComicInfo.xml`, Binary Image Header QA | Local-first resumable batch planner, fail-closed paid-API gate (`--approve-paid`), dimension-parity structural QA, and CBZ packager |
| [**`skripsi-generator-iklan`**](https://github.com/KhgamerV4Tv/skripsi-generator-iklan) | Python, Streamlit, Gemini 2.5 Pro, GPT Image 2, Firestore, Pillow | Undergraduate thesis ([Live Demo](https://crtjlpzelkunuukw4ntet8.streamlit.app/)): UMKM ad copy/visual platform with editable revision loops & LLM-as-a-Judge checks (**84% UAT**) |

## Technical Stack

**Backend & Data**  
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![REST API](https://img.shields.io/badge/REST_APIs-005571)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite_FTS5-003B57?logo=sqlite&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C)
![Firestore](https://img.shields.io/badge/Firestore-FFCA28?logo=firebase&logoColor=black)

**Applied AI, Inference & Tooling**  
![MCP](https://img.shields.io/badge/MCP-111827)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA_GGUF-76B900?logo=nvidia&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
