# Google Cloud Run GenAI Agent Suite

This repository contains a full multi-agent ecosystem built on Google Cloud Run, showcasing the full lifecycle of AI agents evolving from basic deployment to professional multi-agent orchestration for a coffee shop business.


Built during Cohort 3 of the Google Cloud Gen AI Academy APAC 2026, Accelerate AI with Cloud Run program (Aug '26 - Sep '26).

> **Live demos retired.** The three agents were deployed on Google Cloud Run during the Accelerate AI with Cloud Run labs (Cohort 3). The live services were shut down to avoid cloud costs.
> Demo videos: [AI Coffee Shop EcoSystem playlist](https://www.youtube.com/playlist?list=PLduyNuVIcABo). To redeploy, follow the Build Notes in `docs/`.

The agents follow three Google Cloud codelabs. See the [Build Notes](docs/AI_Coffee_Shop_Ecosystem_Build_Notes.pdf) for what I built, changed and tested.


---

## 📂 Repository Structure & Project Showcase

### ☕ [Task 1: Coffee Barista Agent](./task1-coffee-barista/)
* **Focus:** Customer-facing agent with menu RAG capabilities.
* **Tech:** Google ADK, Gemini API, Streamlit UI, Cloud Run.
* **The** live services were shut down to avoid cloud costs.
* **> Demo videos: [AI Coffee Shop EcoSystem playlist](https://www.youtube.com/playlist?list=PLduyNuVIcABo). To redeploy, follow the Build Notes in `docs/`.

<p align="center">
  <img src="assets/task1-barista%20agent%20image.png" alt="Barista Agent" width="45%" />
  <img src="assets/task1-barista-congrats.png" alt="Task 1 Completion" width="45%" />
</p>

---

### 📊 [Task 2: Data & Analytics Agent](./task2-gemma-mcp/)
* **Focus:** Model Context Protocol (MCP) data agent integration.
* **Tech:** Gemma4, BigQuery MCP server, Google ADK, Cloud Run.

<p align="center">
  <img src="assets/task2-gemma4-agent.png" alt="Gemma Agent" width="45%" />
  <img src="assets/task2-gemma4-congrats-.png" alt="Task 2 Completion" width="45%" />
</p>

---

### 💼 [Task 3: Manager Assistant Agent](./task3-manager-assistant/)
* **Focus:** Operational productivity assistant executing python code in sandboxed environments and managing Google Sheets.
* **Tech:** Google ADK, Python 3.11, Google Sheets API, IAM Service Accounts, Cloud Run Sandboxes.

<p align="center">
  <img src="assets/task3-shopmonior-agant.png" alt="Shop Monitor Agent" width="30%" />
  <img src="assets/task3-manager-sheet.png" alt="Google Sheet Integration" width="30%" />
  <img src="assets/task3-congrats.png" alt="Task 3 Completion" width="30%" />
</p>

---

## 🛠️ Tech Stack
* **Cloud Platform:** Google Cloud Platform (Cloud Run, Vertex AI / Gemini API, Artifact Registry)
* **Frameworks:** Google Agent Development Kit (ADK), FastAPI, Uvicorn, Streamlit
* **Integrations:** Google Sheets API, Service Account Token Delegation
