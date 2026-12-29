# System Architecture

AI Business Operations Assistant is a locally hosted n8n prototype for analyzing employee requests, recommending policy-based next steps, registering IT incidents and queuing requests for human review. It does not execute payments, approve leave, or notify specialists.

## Components

| Component | Responsibility |
| --- | --- |
| n8n 3.7.6 | Workflow orchestration and manual input |
| Groq (`openai/gpt-oss-120b`, temperature 0) | Request classification and recommendations |
| Pinecone Documents API (`2026-10`) | Retrieval of four synthetic corporate policies |
| JavaScript | Input, AI decision, incident state and final response validation |
| n8n Data Tables | Persistent incidents and manual review queue |
| Docker Compose / SQLite | Local runtime and persistent storage |

The two exported workflows contain 35 nodes, 41 connections and 19 JavaScript blocks in total.

## Main request workflow

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Input Business Request]
    B --> C[Validate Business Input]
    C --> D[Search Knowledge Base]
    D --> E[Validate Knowledge Results]
    E --> F[Analyze Business Request]
    M[Groq Chat Model] -.-> F
    T[Get Department Policy] -.-> F
    P[Structured Output Parser] -.-> F
    S[Simple Memory] -.-> F
    F --> G[Validate AI Decision]
    G --> H[Prepare Incident Context]
    H --> I[Search Employee Incidents]
    I --> J[Restore Incident Context]
    J --> K[Validate Incident State]
    K --> L{Is New Incident?}
    L -- Yes --> N[Check Incident ID]
    N --> O[Validate Incident ID]
    O --> Q{Can Create Incident?}
    Q -- Yes --> R[Save New Incident]
    R --> U[Confirm Incident Registration]
    U --> V{Requires Manual Review?}
    L -- No --> V
    Q -- No --> V
    V -- Yes --> W[Prepare Manual Review]
    W --> X[Save Manual Review]
    X --> Y[Confirm Human Handoff]
    V -- No --> Z[Prepare Automatic Response]
    D -- Error --> E1[Handle Knowledge Error]
    F -- Error --> E2[Handle AI Error]
    G -- Error --> E3[Handle Validation Error]
    I -- Error --> E4[Handle Database Error]
    N -- Error --> E5[Handle Incident ID Error]
    R -- Error --> E6[Handle Incident Save Error]
    E1 --> V
    E2 --> V
    E3 --> V
    E4 --> V
    E5 --> V
    E6 --> V
```

The workflow accepts one manually entered business request at a time. Invalid input stops processing. Pinecone retrieves up to three documents; the validator filters results at an experimental similarity threshold of 0.20. The AI agent uses retrieved context, a department policy tool, structured output and memory keyed by employee ID. Independent rules require review for high/critical priority, unknown department, missing valid knowledge or tool output, detected prompt injection and detected payment requests. Incident handling checks stored state, preserves priority and checks the supplied CRM incident ID before insertion.

The automatic branch prepares a recommendation only. The review branch writes a pending record and verifies the returned saved fields before confirming that it is queued. Both branches distinguish recommendations from completed business actions. Six explicit error branches route failures to manual review; other unhandled errors stop processing. Read operations retry up to three attempts with a two-second delay; insert operations do not automatically retry.

## Knowledge ingestion workflow

```mermaid
flowchart LR
    A[Manual Trigger] --> B[Prepare Knowledge Documents]
    B --> C[Upload Knowledge Documents]
    C --> D[(Pinecone namespace)]
```

| ID | Policy | Department |
| --- | --- | --- |
| KB-001 | IT Support Policy | IT |
| KB-002 | HR Policy | HR |
| KB-003 | Finance Policy | Finance |
| KB-004 | Operations Policy | Operations |

Both HTTP nodes must target the same Pinecone index host and namespace. Use a separate namespace for experiments. Namespaces separate records but share index/account limits.

## Data storage

| Table | User-defined fields |
| --- | --- |
| Business Incidents | `incident_id`, `employee_id`, `department`, `priority`, `status`, `summary`, `requires_manual_review` (Boolean) |
| Business Manual Reviews | `review_id`, `employee_id`, `employee_name`, `department`, `assigned_department`, `priority`, `original_request`, `summary`, `review_reasons`, `status`, `incident_id`, `processing_status`, `error_type`, `failed_node`, `registration_state`, `database_verification_required` (Boolean) |

All other user-defined fields are String. n8n manages `id`, `createdAt` and `updatedAt`. Review reasons are serialized as a JSON string. The public exports contain no stored table records; create tables and reconnect the four Data Table nodes after import.

## Deployment boundary

The demonstration environment was tested on Windows with Docker 29.10.2 and n8n 3.7.6, using SQLite and a named persistent volume. Docker Compose publishes the container's port 5678 on host loopback port 5679. The existing development instance runs separately on port 5678 with its own volume. Groq and Pinecone are external services; requests and relevant context leave the local runtime. Credentials are configured in n8n, not in the public workflow files.

## Design limitations

- The input is manual; employee IDs are validated for format, not authenticated. Memory keys and employee filters are not a security boundary.
- Prompt-injection and payment detection are heuristic, not exhaustive. The AI can produce inaccurate recommendations or skip its required tool.
- The check-then-insert incident logic is not atomic and does not guarantee uniqueness under concurrency. A status-only request with an unknown incident ID can also become a creation candidate.
- Review records are queued locally; no specialist notification, approval workflow or external response delivery is implemented. Repeated executions may create duplicate reviews.
- Confirmation checks returned insert data, not an independent database readback. Some failures stop the workflow, including a failed manual review insert.
- The retrieval threshold is experimental. The model has mentioned an unverified HR portal and IT ticketing system in testing.
- This is a functional portfolio prototype, not a production-ready deployment. Real company data requires authentication, authorization, privacy controls, monitoring and stronger persistence guarantees.
