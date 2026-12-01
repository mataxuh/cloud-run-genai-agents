# Redeploy Guide

How to bring the three agents back online on Google Cloud Run. The live services were shut down to avoid cloud costs, so this guide is for a short demo or for learning, not for leaving running.

The commands below come from my lab manual for the three Google Cloud codelabs. Cloud tools change, so check each command with `gcloud ... --help` and check the current pricing before you start. Steps that depend on the codelabs, and are not repeated here, are marked **(codelab)**.

## 0. Before you start: protect yourself from charges

- Use a project with billing linked, and **create a budget alert first** (Billing, Budgets & alerts). A budget alert only sends an email. It does not stop spending.
- Plan to **delete everything straight after the demo** (see section 6).
- The Data Agent depends on a Gemma 4 model service that runs on a **Cloud Run GPU**. GPU time is the most expensive part, so keep that service up for as short a time as possible.
- Set `--min-instances 0` and `--max-instances 1` on every service so an idle service costs nothing and a busy one cannot scale up.

## 1. Set up the workspace (Cloud Shell)

```bash
export PROJECT_ID=$(gcloud config get-value project)
export REGION="us-central1"

gcloud services enable \
  run.googleapis.com \
  aiplatform.googleapis.com \
  cloudbuild.googleapis.com
```

Each task also needs its own APIs, which the codelabs name: Firestore for the vector search version of the barista, BigQuery for the data agent, and the Google Sheets API for the manager assistant **(codelab)**.

## 2. Task 1: Coffee Barista (`task1-coffee-barista/`)

Create the service account and give it access to Vertex AI:

```bash
gcloud iam service-accounts create barista-agent-sa \
  --description="Service account for Coffee Barista ADK agent on Cloud Run" \
  --display-name="Barista Agent Service Account"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:barista-agent-sa@$PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/aiplatform.user"
```

Deploy from the `task1-coffee-barista` folder:

```bash
cd task1-coffee-barista

gcloud run deploy coffee-barista \
  --source . \
  --region $REGION \
  --allow-unauthenticated \
  --labels dev-tutorial=codelab-streamlit-rag-adk \
  --command "/cnb/lifecycle/launcher" \
  --args "sh,-c,python3 -m streamlit run app.py --server.port=$PORT --server.address=0.0.0.0 --server.enableCORS=false --server.enableXsrfProtection=false" \
  --service-account "barista-agent-sa@$PROJECT_ID.iam.gserviceaccount.com" \
  --set-env-vars GOOGLE_GENAI_USE_ENTERPRISE=TRUE,GOOGLE_CLOUD_PROJECT=$PROJECT_ID,GOOGLE_CLOUD_LOCATION=global \
  --min-instances 0 \
  --max-instances 1
```

The last two flags are not in the original lab. I added them for cost control.

**Firestore vector search version (optional):** `seed.py` loads the menu into a Firestore database named `coffee-menu`, using the `text-embedding-005` model. Create that database and its vector index as the codelab describes **(codelab)**, then run `python seed.py` once.

## 3. Task 2: Data Agent with Gemma 4 and BigQuery MCP (`task2-gemma-mcp/`)

This task has two parts.

1. **The Gemma 4 model service (Cloud Run GPU) and the BigQuery MCP server.** Follow the codelab's setup steps **(codelab)**. They are not repeated here because the GPU settings change over time. Note the service URLs they give you.
2. **The ADK agent.** Set the two variables, then deploy with the ADK command line:

```bash
export GOOGLE_CLOUD_PROJECT=$PROJECT_ID
export GOOGLE_CLOUD_REGION=$REGION

uv tool run --from "google-adk>=2.4.0" \
adk deploy cloud_run \
--with_ui \
--project $GOOGLE_CLOUD_PROJECT \
--region $GOOGLE_CLOUD_REGION \
--service_name gemma4-data-agent \
--app_name data_agent \
data_agent \
-- \
--labels dev-tutorial=codelab-cloud-run-adk-bq-mcp \
--allow-unauthenticated \
--max-instances 1 \
--set-env-vars GOOGLE_GENAI_USE_ENTERPRISE=true
```

`--with_ui` and `--allow-unauthenticated` put the ADK developer interface on the public internet, where anyone with the link can run prompts on your bill. For anything longer than a short demo, remove `--allow-unauthenticated`.

## 4. Task 3: Manager Assistant (`task3-manager-assistant/coffee-mgr-agent/`)

Prepare these first **(codelab)**:

- A Google Sheet with the point-of-sale data. The agent reads the `POS-2025` tab and creates the `TODO-2026` tab itself.
- A service account that can use the Sheets API, with the sheet shared to it.
- Two variables: `SPREADSHEET_ID` (the sheet's ID) and `SERVICE_ACCOUNT_ADDRESS` (the service account's email).

Then deploy from the `coffee-mgr-agent` folder:

```bash
cd task3-manager-assistant/coffee-mgr-agent

gcloud beta run deploy coffee-mgr-agent \
  --source=. \
  --region=$REGION \
  --sandbox-launcher \
  --max-instances=1 \
  --session-affinity \
  --allow-unauthenticated \
  --no-cpu-throttling \
  --labels dev-tutorial=codelab-cloud-run-personal-agent-coffee-shop \
  --set-env-vars GOOGLE_GENAI_USE_VERTEXAI=1,GOOGLE_CLOUD_PROJECT=$GOOGLE_CLOUD_PROJECT,SPREADSHEET_ID=$SPREADSHEET_ID \
  --service-account $SERVICE_ACCOUNT_ADDRESS
```

`--no-cpu-throttling` keeps CPU allocated for as long as an instance is running, and Cloud Run bills for it. Another reason to delete the service after the demo.

## 5. Test each agent

Use the same prompts as in the Build Notes:

- **Barista:** ask for something strong and warm, ask for a drink that is not on the menu, and send a lactose intolerance request.
- **Data Agent:** send a plain question and check the Gemma 4 endpoint answers.
- **Manager Assistant:** paste the graduation schedule, then reply yes to approve the suggested tasks, and check the new rows in the `TODO-2026` tab.

## 6. Clean up straight after

These commands delete the services and service accounts:

```bash
gcloud run services delete coffee-barista --region $REGION --quiet
gcloud run services delete gemma4-data-agent --region $REGION --quiet
gcloud run services delete coffee-mgr-agent --region $REGION --quiet
gcloud iam service-accounts delete barista-agent-sa@$PROJECT_ID.iam.gserviceaccount.com --quiet
gcloud iam service-accounts delete $SERVICE_ACCOUNT_ADDRESS --quiet
```

They do **not** remove everything that costs money. Also check and delete:

```bash
gcloud run services list                                # the Gemma 4 GPU model service, and any other service
gcloud artifacts repositories list                      # container images from source deploys
gcloud storage buckets list                             # source and model buckets
gcloud firestore databases list                         # the coffee-menu database
```

Delete what you find with `gcloud run services delete`, `gcloud artifacts repositories delete`, `gcloud storage rm --recursive gs://BUCKET` and `gcloud firestore databases delete`.

**The simplest guaranteed clean-up** is to shut down the whole project: Console, IAM & Admin, Settings, Shut down. Everything in it stops billing, and Google keeps it recoverable for about 30 days. Check Billing the next day to confirm costs stopped.
