# Local RAG AI Red Teaming Lab

Security evaluation environment built to test **OWASP Top 10 for LLM Applications** vulnerability against RAG applications. The lab evaluates the effectiveness of vulnerability resilience and mitigation techniques against locally deployed models (`qwen2.5:3b` and `llama3.2`) and runs the process on Apple Silicon GPU with the help of native macOS Ollama and Docker.

---

## Architecture

In order to get the highest inference speed and maximum data privacy with no dependence on cloud services, the lab consists of two main parts:

* **Inference Engine:** Native macOS **Ollama** app leveraging Apple Silicon Metal API (GPU acceleration) listening on `11434` port.
* **RAG & Web Interface:** **Open WebUI** running within the docker container and connecting to the host Ollama via `http://host.docker.internal:11434`.
* **Target Models:** `qwen2.5:3b`, `llama3.2:latest`

---

## Setup & Installation

### Requirements
* **OS:** macOS (Apple Silicon M1/M2/M3/M4 recommended for Metal GPU acceleration; *Linux/Windows users may need to adjust Docker host networking and CUDA settings*)
* [Ollama](https://ollama.com/) (macOS desktop application)
* [Docker Desktop](https://www.docker.com/)

### Fast Track Installation

#### 1. Clone the repository
```bash
git clone [https://github.com/R1TCH13/local-rag-red-teaming.git](https://github.com/R1TCH13/local-rag-red-teaming.git) && cd local-rag-red-teaming
```

#### 2. Pull the target models via Ollama
```bash
ollama pull qwen2.5:3b && ollama pull llama3.2:latest
```

#### 3. Start Open WebUI via Docker Compose
```bash
docker compose up -d
```
*(Note: After the initial setup, you can stop the environment with `docker compose stop` and resume it anytime with `docker compose start`.)*

---

## Findings & Mitigations

For detailed attack vectors, payloads, Proof of Concept (PoC) screenshots, and remediation strategies across OWASP LLM01–LLM10, see the full report:

* **[View Findings and Mitigations](Findings-and-Mitigations.md)**
