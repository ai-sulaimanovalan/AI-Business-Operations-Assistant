# AI Business Operations Assistant

An n8n-based AI assistant that analyzes employee requests, retrieves relevant company policies, registers IT incidents, and routes sensitive or uncertain requests to a human review queue.

I built this project to explore how an AI agent can support business operations while keeping important decisions under deterministic workflow controls. The assistant produces recommendations; it does not approve leave, execute payments, or resolve incidents on its own.

**Status:** Functional portfolio prototype, tested in a separate local n8n installation.

## What it does

- Classifies requests across IT, HR, Finance, and Operations, with an unknown-department fallback.
- Retrieves relevant policy documents using retrieval-augmented generation (RAG) with Pinecone.
- Uses a department policy tool, structured AI output, and employee-keyed conversation memory.
- Validates input and AI decisions with independent JavaScript rules.
- Routes detected payment requests, high-priority incidents, and other flagged requests to manual review.
- Looks up existing IT incidents, preserves their priority, and checks incident IDs before creating records.
- Stores pending review requests in n8n Data Tables and verifies the returned insert result.
- Handles six explicit error paths and retries read operations without blindly retrying inserts.

## Technology stack

| Technology | Role |
| --- | --- |
| n8n 3.7.6 | Workflow orchestration and AI agent |
| Groq / `openai/gpt-oss-120b` | Language model inference, temperature 0 |
| Pinecone Documents API (`2026-10`) | Vector-based corporate policy retrieval |
| JavaScript | Validation, business rules, incident state and error handling |
| n8n Data Tables | Incident storage and manual review queue |
| Docker Compose / SQLite | Local deployment and persistent storage |

The two workflows contain 35 nodes, 41 connections, and 19 JavaScript blocks, including six error handlers.

## Architecture

```mermaid
flowchart TD
    A[Manual employee request] --> B[Input validation]
    B --> C[Retrieve corporate policies]
    C --> D[AI agent and department policy tool]
    D --> E[Independent decision validation]
    E --> F[Incident lookup and state validation]
    F --> G[Register incident when eligible]
    G --> H{Manual review required?}
    H -- Yes --> I[Save and confirm review record]
    H -- No --> J[Final validation and automatic recommendation]
    K[Handled technical errors] --> I
```

The diagram is a simplified overview. Incident registration is conditional; not every request creates an incident. See [the detailed architecture](docs/architecture.md) for the full workflow connections and data model.

## Repository structure

```text
.
├── README.md
├── docker-compose.yml
├── docs/
│   └── architecture.md
└── workflows/
    ├── business-knowledge-base.json
    └── business-operations-assistant.json
```

## Getting started

### 1. Prerequisites

- Docker with the Docker Compose plugin.
- A Groq API key with access to `openai/gpt-oss-120b`.
- A Pinecone API key and a compatible document index with integrated embeddings.

The tested environment used Windows, Docker 29.10.2, and n8n 3.7.6. API access and quotas depend on the provider and account. The public exports contain placeholder endpoints and no API keys, stored employee records, or local credential bindings.

### 2. Start n8n

Download or clone this repository, open a terminal in its root directory, and run:

```sh
docker compose config
docker compose up -d
```

Open <http://localhost:5679> and create a local owner account. The Compose configuration binds the service to loopback and uses a separate persistent named volume. Host port 5679 was selected to avoid conflicts with an existing n8n instance on port 5678.

Check readiness if the first startup takes longer than expected:

```sh
curl http://localhost:5679/healthz/readiness
```

On Windows PowerShell, use `curl.exe` instead of `curl`. The expected response is `{"status":"ok"}`. If the interface is still unavailable, inspect `docker compose logs --tail=50 n8n`. In the tested deployment, an initial task-runner token error occurred during startup; the web interface and a subsequent JavaScript execution test succeeded without configuration changes.

### 3. Import the workflows

In n8n, create a workflow and use **Import from File** to import each JSON file from `workflows/` separately. Save both workflows. Do not run the main workflow until all dependencies are configured.

### 4. Create the Data Tables

Create the following empty tables in the same n8n project as the imported workflows. All listed fields are String unless marked Boolean. The system-managed columns `id`, `createdAt`, and `updatedAt` are created automatically.

| Table | String columns | Boolean columns |
| --- | --- | --- |
| Business Incidents | `incident_id`, `employee_id`, `department`, `priority`, `status`, `summary` | `requires_manual_review` |
| Business Manual Reviews | `review_id`, `employee_id`, `employee_name`, `department`, `assigned_department`, `priority`, `original_request`, `summary`, `review_reasons`, `status`, `incident_id`, `processing_status`, `error_type`, `failed_node`, `registration_state` | `database_verification_required` |

Reconnect the four Data Table nodes in the main workflow:

| Node | Table | Operation / filter |
| --- | --- | --- |
| Search Employee Incidents | Business Incidents | Get, `employee_id` equals `{{ $json.employee_id }}` |
| Check Incident ID | Business Incidents | Get, `incident_id` equals `{{ $json.incident_id }}` |
| Save New Incident | Business Incidents | Insert, manual column mapping |
| Save Manual Review | Business Manual Reviews | Insert, manual column mapping |

For both Get nodes, enable Return All and Always Output Data, and verify the imported filters. Read nodes use Retry On Fail with three attempts and a 2000 ms interval. Insert nodes do not retry automatically.

For Save New Incident, map `department` from `{{ $json.assigned_department }}`, set `status` to the fixed string `open`, and map the other five fields from the corresponding input properties. For Save Manual Review, map all 16 columns from their same-named input properties. Preserve Boolean types. Verify the existing error settings: Continue (using error output) for the two reads and Save New Incident; Stop Workflow for Save Manual Review.

### 5. Configure Groq

Create a Groq credential in n8n and select it in the `Groq Chat Model` node. Use model `openai/gpt-oss-120b` and temperature `0`. Store the key only in n8n Credentials.

### 6. Configure Pinecone and load sample policies

Use a compatible Pinecone document index. The tested index used a `chunk_text` dense embedding field with `llama-text-embed-v2` (1024 dimensions, cosine similarity), with full-text support on `chunk_text` and `title`. The documents also contain `department` metadata and unique `_id` values. Use an index supporting the Documents API version shown in the workflow.

Create one Header Auth credential in n8n with header name `Api-Key` and your Pinecone key as the value. Assign it to both HTTP Request nodes. Set both nodes to POST, Generic Credential Type, Header Auth. Keep `X-Pinecone-Api-Version: 2026-10` and `Content-Type: application/json`.

Replace the placeholder URLs with your actual index host. For example, using an isolated demo namespace:

```text
https://YOUR_INDEX_HOST/namespaces/business-policies-demo/documents/upsert
https://YOUR_INDEX_HOST/namespaces/business-policies-demo/documents/search
```

Use the first URL in `Upload Knowledge Documents` and the second in `Search Knowledge Base`. Keep the JSON request bodies unchanged. Both URLs must reference the same host and namespace. Do not use a production namespace for this test.

Run `Business Knowledge Base` first. The workflow uploads four synthetic policies (IT, HR, Finance, Operations); the expected result is four successful upserts, each with `upserted_count: 1`. Search retrieves up to three documents, filtered at an experimental relevance threshold of 0.20.

### 7. Run the assistant

Open `Input Business Request` in the main workflow and enter a synthetic example:

| Field | Value |
| --- | --- |
| employee_id | EMP-101 |
| employee_name | Demo Employee |
| department | HR |
| request | I would like to request annual leave next month. What is the company procedure? Please consult the HR department policy. |
| source | manual |

Execute the workflow. A normal automatic response should identify HR, classify the request as medium priority, and mention the 14-day notice and manager approval requirements. If knowledge retrieval or policy tool validation fails, the request should be queued for review instead. Results are model-dependent.

## Validation and testing

The sanitized workflow exports were imported into a second local n8n instance with fresh Data Tables and a separate Pinecone namespace. The following scenarios were executed on December 29, 2026.

| Scenario | Observed result |
| --- | --- |
| HR leave policy | Automatic response; correct notice and approval requirements, but an unverified HR portal was mentioned. |
| New IT incident | CRM-3001 registered as high priority and open; review queued. The model mentioned an unverified ticketing system. |
| Existing incident follow-up | Existing high priority retained; no new incident created; another review queued. |
| Supplier payment of USD 1000.01 | The model returned an incorrect review flag; JavaScript corrected it and the request was queued. |
| Simulated Pinecone request failure | Technical error handled; automatic processing blocked; review queued. |
| Recovery after restoring the URL | Finance reimbursement guidance returned automatically with the supporting receipts requirement. |

All six scenarios passed the expected routing and safety checks. This does not mean every generated recommendation was accurate. The tests were manual workflow executions, not a fully automated regression suite.

A particularly useful result was the financial boundary test:

```json
{
  "ai_requires_manual_review": false,
  "payment_detected": true,
  "detected_usd_amounts": [1000.01],
  "payment_approval_limit": 1000,
  "payment_limit_exceeded": true,
  "decision_corrected": true,
  "requires_manual_review": true
}
```

The model could recommend an action, but the independent rule controlled the routing. All detected payments require authorization verification, including those at or below the USD 1000 threshold.

## Security and known limitations

- This is a learning and portfolio prototype. Use synthetic data only. Requests and retrieved context are sent to external AI services.
- Employee identifiers are checked for format, not authenticated. Memory keys and record filters are not authorization controls.
- Prompt injection and payment detection use heuristics. They are not comprehensive security controls, and the model can hallucinate policies or skip required tools.
- Incident duplicate prevention uses a non-atomic check followed by insertion. Concurrent requests may create duplicates. An unknown incident ID in a status-only request can also be treated as a new incident candidate.
- Repeated executions can create additional review records. Insert confirmation validates returned data, not an independent readback. Some failures stop execution rather than create a review.
- Human handoff means a pending record is stored locally. There is no external notification, approval workflow, or response delivery channel.
- The service is intended for local use. Production deployment would need authenticated input, access control, privacy and retention policies, transactional storage, monitoring, and a broader regression suite.

Do not commit API keys, local n8n data volumes, credential exports, original unsanitized workflow exports, or private CSV backups.

## Stop the demo

From the repository root:

```sh
docker compose down
```

This stops and removes the demo containers and network while retaining the named data volume. Do not add `-v` unless you intend to delete the demo's stored data.
