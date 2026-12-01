# Google Cloud Run GenAI Agent Suite

Three AI agents built on Google Cloud Run, from a RAG barista to an MCP data agent and a sandboxed manager assistant for a coffee shop scenario.

Built during Cohort 3 of the Google Cloud Gen AI Academy APAC 2026, Accelerate AI with Cloud Run program (Aug '26 - Sep '26).

> **Live demos retired.** The three agents were deployed on Google Cloud Run during the Accelerate AI with Cloud Run labs (Cohort 3). The live services were shut down to avoid cloud costs.
> Demo videos: [AI Coffee Shop EcoSystem playlist](https://www.youtube.com/playlist?list=PLduyNuVIcABo). To bring them back for a short demo, follow the [Redeploy Guide](docs/REDEPLOY.md).

The agents follow three Google Cloud codelabs. See the [Build Notes](docs/AI_Coffee_Shop_Ecosystem_Build_Notes.pdf) for what I built, changed and tested.

---

## 📂 Repository Structure & Project Showcase

### ☕ [Task 1: Coffee Barista Agent](./task1-coffee-barista/)
* **Focus:** Customer-facing agent with menu RAG capabilities.
* **Tech:** Google ADK, Gemini API, Streamlit UI, Cloud Run.
* **Status:** Live service retired to avoid cloud costs. [Watch the demo](https://youtu.be/OJp-zC0gLdM).

<p align="center">
  <img src="assets/task1-barista%20agent%20image.png" alt="Barista Agent" width="45%" />
  <img src="assets/task1-barista-congrats.png" alt="Task 1 Completion" width="45%" />
</p>

---

### 📊 [Task 2: Data & Analytics Agent](./task2-gemma-mcp/)
* **Focus:** Model Context Protocol (MCP) data agent integration.
* **Tech:** Gemma4, BigQuery MCP server, Google ADK, Cloud Run.
* **Status:** Live service retired to avoid cloud costs. [Watch the demo](https://youtu.be/nMmMtPbwoUg).

<p align="center">
  <img src="assets/task2-gemma4-agent.png" alt="Gemma Agent" width="45%" />
  <img src="assets/task2-gemma4-congrats-.png" alt="Task 2 Completion" width="45%" />
</p>

---

### 💼 [Task 3: Manager Assistant Agent](./task3-manager-assistant/)
* **Focus:** Operational productivity assistant executing Python code in sandboxed environments and managing Google Sheets.
* **Tech:** Google ADK, Python 3.11, Google Sheets API, IAM Service Accounts, Cloud Run Sandboxes.
* **Status:** Live service retired to avoid cloud costs. [Watch the demo](https://youtu.be/Hz1_GDykozw).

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
