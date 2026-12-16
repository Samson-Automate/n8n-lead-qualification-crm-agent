# 🚀 AI Inbound Lead Qualification & CRM Sync Agent (n8n)

An automated, production-ready **n8n AI workflow** that captures inbound website leads via Webhook, scrapes and cleans the prospect's company website for context, qualifies and scores the lead using an AI Agent (LLM), syncs structured data to a CRM (Google Sheets / HubSpot), and sends instant, actionable alerts to the sales team via Gmail/Slack.

---

## 📌 Business Problem & Solution

### The Problem
B2B companies, agencies, and service providers often lose high-intent inbound leads due to slow manual triage, incomplete context about the prospect's company, and repetitive CRM data entry.

### The Solution
This workflow automates the entire inbound qualification pipeline in seconds:
1. **Captures** inbound form submissions in real time via a `POST` Webhook.
2. **Enriches** the lead by fetching and stripping raw HTML from the prospect's company website into clean, readable text.
3. **Qualifies & Scores** the lead (`Hot`, `Warm`, or `Cold` with a `1–100` score) using an AI Agent that evaluates purchase intent, company fit, pain points, and timeline.
4. **Syncs** all raw and AI-enriched fields directly into the CRM (**Google Sheets** / **HubSpot**).
5. **Notifies** the sales team immediately via **Gmail** (or **Slack**) with a structured summary and recommended next step.
6. **Monitors Failures** via a dedicated global **Error Trigger** workflow for reliability.

---

## 🏗️ Workflow Architecture

```text
[Webhook (POST)]
       │
       ▼
[HTTP Request: Fetch Company Website] ──(On Error: Continue)──┐
       │                                                       │
       ▼                                                       ▼
[Code Node: Clean HTML & Merge Lead Fields] ◄──────────────────┘
       │
       ▼
[AI Agent (LLM): Qualify, Score & Extract Insights]
       │
       ▼
[Code Node: Parse & Validate JSON Output]
       │
       ▼
[CRM Sync: Google Sheets / HubSpot]
       │
       ▼
[Sales Alert: Gmail / Slack Notification]
```

![Workflow Canvas](./screenshots/workflow-canvas.png)

---

## ✨ Key Features

- **Real-Time Webhook Ingestion:** Accepts standard JSON payloads (`name`, `email`, `company`, `website`, `message`) from any website form, landing page, or webhook forwarder.
- **Fault-Tolerant Web Enrichment:** Uses an `HTTP Request` node with `Continue` error handling so unreachable or invalid websites never break the pipeline.
- **Token-Optimized HTML Cleaning:** Strips `<script>`, `<style>`, comments, and HTML tags via JavaScript and trims content to ~3,500 characters to keep LLM inference fast and cost-effective.
- **Structured AI Lead Scoring:** Evaluates company context alongside user intent and outputs strict JSON containing:
  - `tier` (`Hot` | `Warm` | `Cold`)
  - `score` (`1–100`)
  - `company_summary`
  - `pain_point`
  - `reason`
  - `next_action`
- **Safe JSON Parsing with Fallback:** Sanitizes markdown fences and safely parses LLM output with fallback defaults if malformed output ever occurs.
- **Automated CRM & Sales Alerts:** Logs structured lead records into Google Sheets/HubSpot and emails an instant sales brief.
- **Production Error Handling:** Connected to a dedicated `Error Trigger` workflow that alerts the admin with the failed workflow name, node name, error message, and execution link.

---

## 🛠️ Tech Stack & n8n Nodes Used

- **Orchestration:** n8n (Cloud / Self-Hosted)
- **Trigger:** `Webhook` (`POST`)
- **Enrichment & Processing:** `HTTP Request`, `Code` (JavaScript)
- **AI / LLM:** `AI Agent` connected to Google Gemini / OpenAI / Anthropic Chat Model
- **CRM Integration:** `Google Sheets` (`Append Row`) / `HubSpot`
- **Notifications:** `Gmail` (`Send Message`) / `Slack`
- **Reliability:** `Error Trigger` + `Gmail` (Global Error Handler Workflow)

---

## 📥 Sample Input & Output

### Sample Webhook Payload (`POST`)

```json
{
  "name": "Ali Khan",
  "email": "ali@techscale.io",
  "company": "TechScale Solutions",
  "website": "https://techscale.io",
  "message": "We need an AI automation workflow for our 15-person sales team to qualify inbound leads and sync with HubSpot. Looking to start this month."
}
```

### Sample AI Qualification Output

```json
{
  "tier": "Hot",
  "score": 95,
  "company_summary": "TechScale Solutions provides on-demand developer teams and product development services to help startups and enterprises scale their software engineering capacity.",
  "pain_point": "Inefficient inbound lead qualification process for their internal 15-person sales team and lack of automated syncing with HubSpot.",
  "reason": "The lead specifies a clear use case, internal team size, specific integration requirement (HubSpot), and an immediate timeline (this month), indicating high purchase intent.",
  "next_action": "Schedule a discovery call within 24 hours to map their current lead flow and demonstrate a tailored AI automation workflow for HubSpot."
}
```

---

## ⚙️ Setup & Installation

### Prerequisites
- An **n8n** instance (n8n Cloud or self-hosted via Docker/Railway/Render)
- An API key for an LLM chat model (Google Gemini, OpenAI, or Anthropic) connected to the `AI Agent` node
- A **Google Sheets** account (with a sheet created) or a **HubSpot** account
- A **Gmail** (or **Slack**) account for sales team notifications

### Step 1: Import the Main Workflow
1. Download `workflow.json` from this repository.
2. Open your n8n dashboard and create a new workflow.
3. Click the top-right menu (`...`) and select **Import from File**, then choose `workflow.json`.

### Step 2: Configure the Webhook Node
1. Open the **Webhook** node and verify that **HTTP Method** is set to `POST`.
2. Copy the **Test URL** while building, and switch to the **Production URL** once the workflow is activated.

### Step 3: Connect AI Model & CRM Credentials
1. **Chat Model:** Click the chat model attached to the `AI Agent` node and select/create your API credential.
2. **Google Sheets (CRM):**
   - Create a spreadsheet with header columns: `name`, `email`, `company`, `website`, `message`, `tier`, `score`, `company_summary`, `pain_point`, `reason`, `next_action`.
   - Open the **Google Sheets** node, connect your Google account credential, select your Document and Sheet, and map each field from the previous `Code` node.
   - *(Alternatively, connect a **HubSpot** node to create/update contacts or leads.)*

### Step 4: Configure Sales Alert Notifications
1. Open the **Gmail** (or **Slack**) node.
2. Connect your account credential, set the recipient email address (or Slack channel), and map the lead qualification fields (`tier`, `score`, `name`, `email`, `company`, `website`, `company_summary`, `pain_point`, `reason`, `next_action`).

### Step 5: Set Up Global Error Handling
1. Import `error-handler-workflow.json` (containing an `Error Trigger` node connected to a `Gmail` node).
2. Open your main workflow, go to **Settings (`...` → Settings)**, select that error workflow under **Error Workflow**, and save.

### Step 6: Test & Activate
1. Click **Listen for test event** on the **Webhook** node and send a sample `POST` request with lead JSON data.
2. Verify that every node executes cleanly, data appears in your CRM/sheet, and the summary email arrives.
3. Toggle the workflow **Active** for live production traffic.
   
![Global Error Handler](./screenshots/error-handler.png)
---

## 📁 Repository Structure

```text
├── .gitignore
├── LICENSE
├── README.md
├── workflow.json
├── error-handler-workflow.json
├── examples/
│   ├── sample-hot-lead.json
│   ├── sample-warm-lead.json
│   └── sample-cold-lead.json
└── screenshots/
    └── workflow-canvas.png
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
