# AttendWise AI — Comprehensive System Architecture & Technical Report

**Document Purpose:** Exhaustive engineering reference and technical guide for AttendWise AI.  
**Author / Project Lead:** Anikesh (Dayforce AI Innovation Challenge)  
**Target Audience:** Personal reference, technical interviews, architecture defenses, and deep-dive evaluations.

---

## Table of Contents
1. [Executive Summary & Problem Statement](#1-executive-summary--problem-statement)
2. [System Architecture Overview](#2-system-architecture-overview)
3. [End-to-End Data Flow & Lifecycle](#3-end-to-end-data-flow--lifecycle)
4. [Data Storage & Relational Database Schema](#4-data-storage--relational-database-schema)
5. [Deterministic Exception Detection Engine](#5-deterministic-exception-detection-engine)
6. [Python AI Microservice Architecture](#6-python-ai-microservice-architecture)
7. [LangGraph Multi-Agent Investigation Pipeline](#7-langgraph-multi-agent-investigation-pipeline)
8. [Policy Retrieval-Augmented Generation (RAG)](#8-policy-retrieval-augmented-generation-rag)
9. [LLM Integration & Prompt Engineering](#9-llm-integration--prompt-engineering)
10. [Enterprise Safety Guardrails & Field Whitelisting](#10-enterprise-safety-guardrails--field-whitelisting)
11. [Durable Orchestration (Inngest Worker)](#11-durable-orchestration-inngest-worker)
12. [Human-in-the-Loop (HITL) & Approval Execution](#12-human-in-the-loop-hitl--approval-execution)
13. [Frontend Architecture & Role-Based Access Control](#13-frontend-architecture--role-based-access-control)
14. [Interview & Technical Defense Cheat Sheet](#14-interview--technical-defense-cheat-sheet)

---

## 1. Executive Summary & Problem Statement

### 1.1 The Industry Problem
In modern workforce management (WFM) platforms such as Dayforce, Kronos, and UKG, millions of employees clock in and out daily. Unavoidably, discrepancies happen every shift:
* Employees forget to clock out at the end of their shifts.
* Bad weather or transit disruptions cause late arrivals.
* Unplanned overtime accumulates without prior authorization.
* Overlapping leave entries conflict with scheduled shifts.

Historically, resolving these attendance exceptions requires human supervisors and HR administrators to spend **thousands of manual hours** each payroll cycle:
1. Digging through raw badge logs, Wi-Fi logs, and shift rosters.
2. Cross-referencing disparate internal company policy manuals (PDFs) spanning dozens of pages.
3. Guessing or manually negotiating punch adjustments.
4. Risking compliance audits, unfair wage deductions, and labor violations due to human error and lack of audit trails.

### 1.2 The AttendWise AI Solution
**AttendWise AI** is an autonomous, audit-grade attendance exception management system. It pairs:
* **Deterministic Rule-Based Detection Engine**: Zero-hallucination scanning of shift and punch records.
* **LangGraph-Powered Multi-Agent Reasoning**: A directed acyclic graph (DAG) pipeline that evaluates facts, checks employee historical patterns, retrieves authoritative policy clauses via RAG, and formulates compliant recommendations.
* **Reviewer Guardrails**: Strict field whitelisting and citation verification to eliminate hallucinations.
* **Human-in-the-Loop (HITL) Governance**: AI proposes — humans decide. No timecard or payroll record is ever mutated without an authorized manager's cryptographic or role-validated sign-off.
* **Immutable Audit Trail**: Every raw punch, AI inference step, supervisor approval, and timecard update is captured with before/after state snapshots.

---

## 2. System Architecture Overview

AttendWise AI is structured as a **distributed, multi-tier microservices architecture** operating across four core subsystems:

```mermaid
graph TD
    User["Web Browser / Client (Next.js 15 UI)"]

    subgraph "Frontend Layer (:3000)"
        NextApp["Next.js App Router (React 19, TailwindCSS v4)"]
        PunchWidget["Live Time Clock Widget"]
        Inbox["Manager Approval Inbox"]
        ExceptionsUI["Exception Investigation Dashboard"]
    end

    subgraph "Core API Service (:3001)"
        Express["Node.js / Express + TypeScript"]
        Detector["Deterministic Exception Detector Engine"]
        Runner["Investigation Runner (Sync & Event Bus)"]
        DB[(SQLite / better-sqlite3 : dev.db)]
        Guardrail["Payload & Field Whitelist Guardrail"]
    end

    subgraph "AI Microservice (:8000)"
        FastAPI["Python 3.12 / FastAPI"]
        LangGraph["LangGraph Multi-Agent Pipeline"]
        RAG["Qdrant Vector Store / RAG Engine"]
        Groq["Groq Cloud API (Llama-3.3-70B-Versatile)"]
    end

    subgraph "Durable Workflow Worker (:3002)"
        Inngest["Inngest Workflow Engine (Background Worker)"]
    end

    User --> NextApp
    NextApp --> Express
    Express --> DB
    Detector --> DB
    Express --> Runner
    Runner --> Guardrail
    Runner -->|HTTP POST /internal/v1/investigate| FastAPI
    Runner -->|Event Publish| Inngest
    Inngest -->|Step 3: Investigate| FastAPI
    Inngest -->|Step 4: Persist| Express
    FastAPI --> LangGraph
    LangGraph --> RAG
    LangGraph --> Groq
```

### Component Breakdown
| Service | Tech Stack | Port | Primary Responsibility |
| :--- | :--- | :--- | :--- |
| **`apps/web`** | Next.js 15, React 19, Tailwind CSS v4, Lucide Icons | `3000` | Multi-role dashboard (Employee, Manager, HR Admin), live punch clock, exception cards, interactive investigation modal, approval inbox. |
| **`apps/core-api`** | Node.js, Express, TypeScript, `better-sqlite3`, Zod | `3001` | System of record. JWT authentication, punch management, deterministic exception scanner, audit log writer, optimistic concurrency control. |
| **`apps/ai-service`** | Python 3.12, FastAPI, LangGraph, LangChain, Pydantic v2 | `8000` | Reasoning brain. Orchestrates multi-node agent graph, vector semantic retrieval via Qdrant, prompt generation, Groq LLM inference, and verification. |
| **`apps/workflow-worker`** | Node.js, Inngest SDK, TypeScript | `3002` | Distributed, step-based background workflow engine. Provides retries, exponential backoffs, 48-hour approval suspension, and event handling. |

---

## 3. End-to-End Data Flow & Lifecycle

The following sequence details how an exception is born, investigated, reviewed, and finalized:

```mermaid
sequenceDiagram
    autonumber
    actor Emp as Employee (Alice)
    participant Core as Core API (:3001)
    participant DB as SQLite (dev.db)
    participant AI as AI Service (:8000)
    participant LLM as Groq (Llama-3.3-70B)
    actor Mgr as Manager (Marcus)

    Emp->>Core: POST /api/v1/attendance/punch (CLOCK_IN 09:35 AM)
    Core->>DB: INSERT attendance_record (clock_in_utc)
    Note over Core: Shift started at 09:00 AM (Grace: 10m)
    
    Core->>Core: Run ExceptionDetector.scanShiftExceptions()
    Core->>DB: INSERT exception_cases (LATE_ARRIVAL, lateness: 35m)
    
    Core->>AI: POST /internal/v1/investigate (Payload with Shift, Record, Employee)
    
    rect rgb(240, 248, 255)
        Note over AI,LLM: LangGraph State Graph Execution
        AI->>AI: Node 1 (Investigate): Extract facts & compute confidence
        AI->>AI: Node 2 (Retrieve Policies): Semantic search over HR policy chunks
        AI->>LLM: Prompt with grounding context & CoT constraints
        LLM-->>AI: Professional summary & rationale
        AI->>AI: Node 3 (Plan Resolution): Propose action, risk, required role
        AI->>AI: Node 4 (Review): Whitelist check & citation validation
    end

    AI-->>Core: FullInvestigationResponse (Verdict: PASS)
    Core->>Core: Local Guardrail Validation (Whitelist check)
    Core->>DB: Transaction: Save investigation, recommendation, approval (PENDING)
    Core->>DB: Send in-app notification to Manager
    
    Mgr->>Core: GET /api/v1/approvals (Loads pending cards)
    Mgr->>Core: POST /api/v1/approvals/:id/decision (APPROVE)
    Core->>DB: Atomic Transaction:
    Note over Core,DB: 1. Update attendance_records (source: SYSTEM_ADJUSTMENT)<br/>2. Update approvals (status: APPROVED)<br/>3. Update exception_cases (status: RESOLVED)<br/>4. Insert immutable audit_logs record
    Core-->>Mgr: 200 OK (Resolved & Audited)
```

---

## 4. Data Storage & Relational Database Schema

The database is an enterprise relational schema managed by `better-sqlite3` in `apps/core-api/dev.db`. It consists of **13 interconnected tables** designed for zero data loss, audit compliance, and strict multi-tenancy.

### 4.1 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    TENANTS ||--o{ USERS : owns
    TENANTS ||--o{ EMPLOYEES : employs
    EMPLOYEES ||--o{ SHIFTS : assigned_to
    SHIFTS ||--o{ ATTENDANCE_RECORDS : tracked_in
    EMPLOYEES ||--o{ ATTENDANCE_RECORDS : punches
    EMPLOYEES ||--o{ EXCEPTION_CASES : incurs
    SHIFTS ||--o{ EXCEPTION_CASES : flags
    EXCEPTION_CASES ||--o{ INVESTIGATIONS : triggers
    INVESTIGATIONS ||--o{ RECOMMENDATIONS : produces
    RECOMMENDATIONS ||--o{ APPROVALS : requires
    USERS ||--o{ APPROVALS : reviews
    TENANTS ||--o{ AUDIT_LOGS : records
    TENANTS ||--o{ POLICY_DOCUMENTS : configures
    POLICY_DOCUMENTS ||--o{ POLICY_CHUNKS : splits_into
```

### 4.2 Key Tables and Column Breakdown

#### 1. `exception_cases`
Holds identified timecard deviations.
* `id` (`TEXT PRIMARY KEY`): UUID (e.g., `exc-abc12345`).
* `tenant_id` (`TEXT NOT NULL`): Foreign key to `tenants`.
* `employee_id` (`TEXT NOT NULL`): Foreign key to `employees`.
* `shift_id` (`TEXT`): Foreign key to scheduled `shifts`.
* `attendance_record_id` (`TEXT`): Link to the raw punch record.
* `exception_type` (`TEXT NOT NULL`): Enum: `MISSING_CLOCK_IN`, `MISSING_CLOCK_OUT`, `LATE_ARRIVAL`, `EARLY_DEPARTURE`, `OVERTIME_REVIEW`.
* `severity` (`TEXT NOT NULL`): `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
* `status` (`TEXT NOT NULL`): `DETECTED` → `INVESTIGATING` → `WAITING_FOR_APPROVAL` → `RESOLVED` / `DISMISSED`.
* `dedup_key` (`TEXT UNIQUE`): `${tenantId}|${employeeId}|${shiftId}|${exceptionType}` — prevents duplicate exceptions from ever being created for the same shift.
* `version` (`INTEGER DEFAULT 1`): Optimistic concurrency control counter.

#### 2. `investigations`
Captures the automated discovery phase.
* `id` (`TEXT PRIMARY KEY`): e.g., `inv-xyz98765`.
* `exception_id` (`TEXT NOT NULL`): Link to `exception_cases`.
* `summary` (`TEXT NOT NULL`): Concise narrative of facts.
* `confirmed_facts_json` (`TEXT`): JSON array of verified system truths.
* `missing_info_json` (`TEXT`): JSON array of data gaps (e.g., "Actual departure unrecorded").
* `confidence_score` (`REAL`): Mathematical confidence score between 0.0 and 1.0.

#### 3. `recommendations`
Stores the resolution proposed by the AI.
* `id` (`TEXT PRIMARY KEY`): e.g., `rec-11223344`.
* `recommendation_type` (`TEXT`): `ADJUST_CLOCK_OUT`, `EXCUSE_LATE_ARRIVAL`, `APPROVE_OVERTIME`, etc.
* `proposed_action` (`TEXT`): Concrete instruction for the human manager.
* `proposed_changes_json` (`TEXT`): JSON array containing targeted fields, e.g.:
  `[{"field":"clock_out_utc","proposedValue":"2026-11-24T17:00:00Z","rationale":"Match shift end"}]`
* `rationale` (`TEXT`): Grounded explanation incorporating policy citations.
* `citations_json` (`TEXT`): Policy clauses referenced during inference.
* `risk_level` (`TEXT`): `LOW`, `MEDIUM`, `HIGH`.
* `status` (`TEXT`): `PENDING` → `ACCEPTED` → `REJECTED`.

#### 4. `approvals`
The gating entity for Human-in-the-Loop decision-making.
* `id` (`TEXT PRIMARY KEY`): e.g., `appr-44556677`.
* `approval_idempotency_key` (`TEXT UNIQUE`): `appr:exc-<id>` (Guarantees strictly 1 pending approval per exception).
* `required_role` (`TEXT`): `MANAGER` or `HR_ADMIN`.
* `assigned_approver_id` (`TEXT`): Specific user assigned to review.
* `status` (`TEXT`): `PENDING`, `APPROVED`, `REJECTED`, `EXPIRED`.
* `expires_at` (`TEXT`): ISO 8601 timestamp (48-hour default TTL).
* `consumed_at` (`TEXT`): Timestamp when decision was executed.

#### 5. `attendance_records`
Physical or virtual punch entries.
* `id` (`TEXT PRIMARY KEY`): `att-xxx`.
* `clock_in_utc` / `clock_out_utc`: Timestamps of work interval.
* `source` (`TEXT`): `WEB`, `MOBILE`, `BIOMETRIC`, or `SYSTEM_ADJUSTMENT`.
* `version` (`INTEGER`): Incremented on every punch or manager adjustment to prevent race conditions.

#### 6. `audit_logs`
SOC2 / ISO27001-compliant immutable historical log.
* `id` (`TEXT PRIMARY KEY`): Unique audit ID.
* `actor_type` (`TEXT`): `USER`, `SYSTEM`, or `WORKFLOW`.
* `actor_id` (`TEXT`): ID of user or AI agent taking action.
* `action` (`TEXT`): `EXCEPTION_DETECTED`, `INVESTIGATION_COMPLETED`, `APPROVAL_DECISION`, `ATTENDANCE_CORRECTED`.
* `before_json` / `after_json`: Complete serialized delta snapshots of the affected record.

---

## 5. Deterministic Exception Detection Engine

Located at `apps/core-api/src/domain/exceptionDetector.ts`.

To ensure reliability, **exceptions are never guessed by an LLM**. They are identified mathematically through deterministic scanning logic comparing `shifts` against `attendance_records`.

### 5.1 Exception Classification Matrix

| Exception Type | Trigger Condition | Severity Classification |
| :--- | :--- | :--- |
| **`MISSING_CLOCK_IN`** | Shift start + Grace Period (10 min) passed with NO clock-in punch recorded. | `MEDIUM` |
| **`LATE_ARRIVAL`** | Actual `clock_in_utc` > Scheduled `scheduled_start_utc` + Grace Period (10 min). | • `LOW`: ≤ 15 min late<br/>• `MEDIUM`: 16–30 min late<br/>• `HIGH`: > 30 min late |
| **`MISSING_CLOCK_OUT`** | Employee clocked in, but `clock_out_utc` is null, and current time > Shift End + 60 min (or > 1.5x Shift Duration). | `MEDIUM` |
| **`EARLY_DEPARTURE`** | Actual `clock_out_utc` < Scheduled `scheduled_end_utc` - Early Threshold (15 min). | • `LOW`: ≤ 30 min early<br/>• `MEDIUM`: 31–60 min early<br/>• `HIGH`: > 60 min early |
| **`OVERTIME_REVIEW`** | Net worked hours (`clock_out` - `clock_in` - `break_duration`) > Daily Threshold (8.0 hrs). | `MEDIUM` |

### 5.2 Elimination of Row Multiplication via SQL Window Functions
In earlier builds, doing a naive `LEFT JOIN attendance_records ON shifts.id = attendance_records.shift_id` caused duplicate exceptions if an employee had multiple punch attempts. 

AttendWise AI solved this using a SQLite window function subquery:
```sql
SELECT 
    s.*,
    ar.id as attendance_record_id,
    ar.clock_in_utc,
    ar.clock_out_utc,
    ar.version as attendance_version
FROM shifts s
LEFT JOIN (
    SELECT id, shift_id, clock_in_utc, clock_out_utc, version,
           ROW_NUMBER() OVER (PARTITION BY shift_id ORDER BY created_at DESC) as rn
    FROM attendance_records
) ar ON s.id = ar.shift_id AND ar.rn = 1
WHERE s.tenant_id = ?;
```
This guarantees that **exactly one latest attendance record** is linked to each shift.

---

## 6. Python AI Microservice Architecture

Located at `apps/ai-service/`.

The AI service is an enterprise Python 3.12 application built on **FastAPI** and **LangGraph**, utilizing **Pydantic v2** for strict type contracts.

### Service Entry & Security
* **Port**: `8000`
* **Internal Authentication**: Every incoming request must provide a `Bearer` token matching the internal shared secret (`INTERNAL_SERVICE_TOKEN`), preventing unauthorized access from outside the private network mesh.
* **Routing**: `POST /internal/v1/investigate` receives the standardized `InvestigateRequest` payload.
* **Resilience**: The service boots even if external dependencies (Groq or Qdrant) are temporarily offline by maintaining deterministic fallback handlers for all graph stages.

---

## 7. LangGraph Multi-Agent Investigation Pipeline

Located at `apps/ai-service/app/agents/investigation_graph.py`.

AttendWise AI models exception analysis as a **StateGraph**. Instead of relying on a monolithic prompt that is prone to hallucination, reasoning is broken into four distinct, bounded nodes:

```mermaid
flowchart LR
    Start([START]) --> Node1["Node 1: investigate"]
    Node1 --> Node2["Node 2: retrieve_policies"]
    Node2 --> Node3["Node 3: plan_resolution"]
    Node3 --> Node4["Node 4: review"]
    Node4 --> Finish([END])

    style Node1 fill:#e0f2fe,stroke:#0284c7,stroke-width:2px
    style Node2 fill:#e0e7ff,stroke:#4338ca,stroke-width:2px
    style Node3 fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style Node4 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

### 7.1 Shared State Definition (`GraphState`)
The state dictionary passed between nodes:
```python
class GraphState(TypedDict):
    request:          InvestigateRequest
    investigation:    Optional[InvestigationResult]
    policy_evidence:  Optional[PolicyRetrievalResult]
    recommendation:   Optional[ResolutionResult]
    reviewer_verdict: str        # 'PASS' | 'NEEDS_REVISION' | 'ESCALATE'
    reviewer_issues:  list[str]
    error:            Optional[str]
```

---

### 7.2 Node-by-Node Deep Dive

#### Node 1: `investigate` (Fact Extraction & Synthesis)
* **Goal**: Validate and assemble unambiguous system facts while isolating information gaps.
* **Logic**:
  1. Compares shift schedule to recorded clock times.
  2. Extracts mathematical lateness, missing punch flags, or overtime excess.
  3. Checks historical attendance patterns for repeated infractions in the past 30 days.
  4. Formulates a list of `confirmed_facts`, `missing_information`, and `suggested_follow_up_questions`.
  5. Computes a deterministic baseline confidence score:
     * `LATE_ARRIVAL`: 0.85
     * `MISSING_CLOCK_OUT`: 0.80
     * `EARLY_DEPARTURE`: 0.80
     * `OVERTIME_REVIEW`: 0.78
     * `MISSING_CLOCK_IN`: 0.65 (Lower because physical presence is completely unverified).
  6. Calls the Groq LLM with strict Chain-of-Thought constraints to synthesize a crisp, audit-ready 2-sentence summary.

#### Node 2: `retrieve_policies` (Policy RAG)
* **Goal**: Ground the case in corporate compliance documents.
* **Logic**:
  1. Maps the exception type to a policy category (`MISSING_PUNCH`, `LATE_ARRIVAL`, `OVERTIME`).
  2. Executes vector cosine similarity search against Qdrant (`COLLECTION_NAME = "attendwise_policies"`).
  3. Formulates a structured `PolicyRetrievalResult` containing document titles, sections, exact text snippets, and relevance explanations.
  4. If the vector store returns zero hits, gracefully falls back to deterministic, legally vetted baseline corporate policies to ensure the system never crashes in offline or zero-network conditions.

#### Node 3: `plan_resolution` (Remediation Planning)
* **Goal**: Synthesize facts and policy clauses to formulate an actionable proposal.
* **Logic**:
  1. Determines the `recommendation_type`:
     * Missing Clock-Out $\rightarrow$ `ADJUST_CLOCK_OUT`
     * Minor Lateness $\rightarrow$ `EXCUSE_LATE_ARRIVAL`
     * Overtime $\rightarrow$ `APPROVE_OVERTIME`
  2. Generates precise `proposed_changes` records (e.g., setting `clock_out_utc` equal to `scheduled_end_utc`).
  3. Assigns minimum required approval authority:
     * Routine adjustments $\rightarrow$ `MANAGER`
     * Lateness > 60 mins or Early Departure > 60 mins $\rightarrow$ `HR_ADMIN`
     * High uncertainty or missing evidence $\rightarrow$ `HR_ADMIN`
  4. Invokes Groq LLM to write an auditable, professional rationale explaining the business and policy justification under 80 words.

#### Node 4: `review` (The AI Guardrail & Critic Node)
* **Goal**: Catch hallucinations, invalid fields, and logic violations before data reaches the Core API.
* **Logic & Invariants**:
  1. **Citation Check**: Verifies that all citations in the recommendation actually exist in the retrieved policy chunks. Any invented chunk ID flags a hallucination alert.
  2. **Field Whitelist Verification**: Ensures proposed adjustments ONLY target permitted fields (`clock_out_utc`, `clock_in_utc`, `worked_hours`, `break_duration_mins`).
  3. **Critical Field Shield**: Instantly rejects any attempt to modify forbidden enterprise fields (`salary`, `hourly_rate`, `role`, `department`, `manager_id`, `bank_account`).
  4. **Confidence Floor**: Any recommendation with a confidence score $< 0.35$ is marked `NEEDS_REVISION`.
  5. **Risk Escalation**: Guarantees that any case categorized as `HIGH` risk is assigned to `HR_ADMIN`.
  6. Outputs final verdict: `PASS`, `NEEDS_REVISION`, or `ESCALATE`.

---

## 8. Policy Retrieval-Augmented Generation (RAG)

Located at `apps/ai-service/app/services/rag_service.py`.

To ensure recommendations comply with company rules, AttendWise AI leverages a lightweight, production-grade vector search architecture:

```
Policy Document (Markdown / Text)
       ↓
Chunking Engine (Section-based, 400-char snippets)
       ↓
Vector Embedding Generation (384-dimensional space)
       ↓
Qdrant Vector Database (Cosine Metric)
       ↓
Metadata Filtering (tenant_id + category)
       ↓
Top-K Relevant Policy Citations
```

### Key RAG Implementation Details:
* **Vector Store**: Qdrant Cloud or local in-memory instance (`:memory:`).
* **Embedding Strategy**:
  * Production mode: OpenAI `text-embedding-3-small` (1536-dim).
  * Demo / Local mode: Deterministic 384-dimensional MD5-normalized pseudo-embedding engine. This enables offline vector similarity search without requiring an external embedding API key, maintaining full test portability.
* **Metadata Filtering**: Searches strictly enforce tenant separation (`tenant_id = req.tenant_id`) to prevent cross-tenant data leakage in multi-tenant enterprise deployments.

---

## 9. LLM Integration & Prompt Engineering

Located at `apps/ai-service/app/services/llm_provider.py`.

### 9.1 Model Selection
* **Primary Model**: Groq `llama-3.3-70b-versatile`
* **Inference Speed**: ~250–320 tokens per second.
* **Temperature**: `0.10` (Extremely low temperature to minimize creativity and maximize factual determinism).

### 9.2 Strict Grounding System Prompt
```text
You are an enterprise HR compliance & workforce intelligence analyst for AttendWise AI.
Analyze facts using strict Chain-of-Thought (CoT) reasoning.
GROUNDING CONSTRAINTS:
1. Strictly use ONLY confirmed facts and provided policy citations.
2. Never hallucinate, extrapolate, or invent employee actions or rules.
3. If evidence is ambiguous or missing, explicitly state uncertainty and mandate human verification.
4. Keep language factual, objective, concise, and audit-ready.
```

---

## 10. Enterprise Safety Guardrails & Field Whitelisting

AttendWise AI implements **defense-in-depth**: safety is checked at the AI layer AND double-checked at the Core API backend layer.

```mermaid
flowchart TD
    AI["AI Recommendation Generated"] --> G1["AI Reviewer Node (Python)"]
    G1 -->|Checks Allowed Fields & Citations| API["Transmitted to Core API (Node.js)"]
    API --> G2["Local Guardrail Validator"]
    
    subgraph "Backend Whitelist Check"
        G2 --> Check{"Field in Whitelist?"}
        Check -->|Yes: clock_in/out, hours| DB[(SQLite Commit)]
        Check -->|No: salary, role, bank| Reject["Strip Field & Mark NEEDS_REVISION"]
    end
```

### Whitelist Definition (`apps/core-api/src/domain/investigationRunner.ts`):
```typescript
const ALLOWED_ATTENDANCE_FIELDS = [
  'clock_in_utc',
  'clock_out_utc',
  'worked_hours',
  'break_duration_mins'
];

const PROHIBITED_FIELDS = [
  'salary', 'hourly_rate', 'role', 'department', 'manager_id', 'bank_account'
];
```
If an LLM were ever compromised or hallucinated an adjustment to an employee's salary or bank account, the backend validator intercepts and strips the invalid field, logging a security alert to `audit_logs`.

---

## 11. Durable Orchestration (Inngest Worker)

Located at `apps/workflow-worker/src/inngest/workflows/investigateException.ts`.

For asynchronous enterprise processing, AttendWise AI implements an **Inngest event-driven workflow**:

### Workflow Functions:
1. `attendance/exception.detected`:
   * Step 1: Loads case data from Core API.
   * Step 2: Updates exception status to `INVESTIGATING`.
   * Step 3: Invokes Python LangGraph AI microservice (`POST /internal/v1/investigate`).
   * Step 4: Persists investigation & recommendation records atomically.
   * Step 5: Creates an approval entity with a 48-hour expiration date.
   * Step 6: **`step.waitForEvent`**: Suspends workflow execution for up to 48 hours waiting for `attendance/approval.decision-submitted`.
   * Step 7: On human approval, commits punch adjustments and notifies the employee.
2. **Graceful Fallback Mode**: If Inngest is not active, `investigationRunner.ts` in Core API automatically falls back to synchronous transaction execution, ensuring zero downtime for developers and demos.

---

## 12. Human-in-the-Loop (HITL) & Approval Execution

Located at `apps/core-api/src/routes/approvals.ts`.

### 12.1 Atomic Decision Transaction
When a manager clicks **Approve** in the web dashboard, the Core API runs an atomic SQLite transaction:

```typescript
transaction(() => {
  // 1. Apply verified punch adjustment
  execute(`
    UPDATE attendance_records
    SET clock_out_utc = COALESCE(?, clock_out_utc),
        source = 'SYSTEM_ADJUSTMENT',
        status = 'RESOLVED',
        version = version + 1
    WHERE id = ? AND version = ?
  `, [updates.clockOutUtc, exc.attendance_record_id, ar.version]);

  // 2. Mark approval resolved
  execute(`
    UPDATE approvals 
    SET status = 'APPROVED', decision = 'APPROVE', decided_at = datetime('now') 
    WHERE id = ?
  `, [approvalId]);

  // 3. Mark exception resolved
  execute(`
    UPDATE exception_cases 
    SET status = 'RESOLVED', resolved_at = datetime('now'), version = version + 1 
    WHERE id = ?
  `, [approval.exception_id]);

  // 4. Accept recommendation
  execute("UPDATE recommendations SET status = 'ACCEPTED' WHERE id = ?", [approval.recommendation_id]);

  // 5. Write before/after state diff to audit log
  execute(`
    INSERT INTO audit_logs (...) VALUES (...)
  `);
});
```

### 12.2 Concurrency Safeguards
* **Optimistic Concurrency Control**: Uses the `version` column. If another administrator adjusted the attendance record during the investigation, the `version` check fails, rolling back the transaction and preventing dirty writes.
* **Idempotency Keys**: Approvals are bound by `approval_idempotency_key = appr:exc-<id>`, ensuring that rapid network retries or duplicate button clicks cannot generate multiple pending approvals.

---

## 13. Frontend Architecture & Role-Based Access Control

Located at `apps/web/`.

### 13.1 User Roles & Permissions Matrix

| Feature / Route | `EMPLOYEE` | `MANAGER` | `HR_ADMIN` |
| :--- | :---: | :---: | :---: |
| **Punch Clock Widget** (`/dashboard`) | Read / Write (Self) | Read (Self) | Read (Self) |
| **View Exceptions** (`/exceptions`) | Own exceptions only | Department exceptions | Tenant-wide |
| **Run AI Scan Button** | Hidden | Visible | Visible |
| **Approve Exceptions** (`/approvals`) | None | Routine (`LOW`/`MEDIUM`) | All (including `HIGH` risk) |
| **Audit Logs Viewer** (`/audit`) | Hidden | Department summary | Full immutable audit log |
| **Policy Knowledge Base** (`/policies`) | Read only | Read only | Read / Edit / Ingest |

### 13.2 Demo Personas (Pre-seeded in DB, Password: `demo1234`)
* **HR Admin**: `hr.admin@acme.com` (Full tenant administrative privileges)
* **Manager**: `mgr.ops@acme.com` (Department operations supervisor)
* **Employee**: `alice.johnson@acme.com` (Engineering staff member)

---

## 14. Interview & Technical Defense Cheat Sheet

### Common Interview Questions & Answers

#### Q1: "Why use LangGraph instead of a simple OpenAI or Groq prompt?"
> *"Attendance exceptions impact employee pay and corporate labor compliance. A monolithic prompt is a black box that frequently hallucinates policies, invents departure times, and fails validation. With LangGraph, we decompose the task into a deterministic StateGraph. Node 1 gathers facts, Node 2 retrieves vector-grounded policy chunks, Node 3 plans the remediation, and Node 4 acts as an independent Critic/Guardrail that validates citations and verifies field whitelisting. If any step fails, we have full diagnostic visibility."*

#### Q2: "How do you prevent the AI from modifying employee salaries or fabricating punches?"
> *"We implement defense-in-depth across three layers:
> 1. Prompt Constraints: The LLM is instructed under strict Chain-of-Thought guidelines to only evaluate existing facts.
> 2. LangGraph Reviewer Node: Checks all proposed modifications against `ALLOWED_ATTENDANCE_FIELDS` (`clock_in_utc`, `clock_out_utc`, `worked_hours`, `break_duration_mins`) and flags forbidden fields (`salary`, `bank_account`).
> 3. Backend Express Guardrail: Even if an adversarial prompt bypasses the AI node, the Node.js API rejects any database write to unauthorized columns.
> 4. Mandatory Human Approval: The AI can only create a pending recommendation; it cannot commit changes directly."*

#### Q3: "Why did you use SQLite and Groq instead of PostgreSQL and OpenAI?"
> *"For the Dayforce AI Challenge, our design goals were sub-second responsiveness, zero external operational dependencies, and 100% reproducible local execution.
> * SQLite with `better-sqlite3` provides synchronous, zero-latency atomic transactions with full support for SQL window functions and ACID guarantees.
> * Groq Cloud provides Llama-3.3-70B inference at ~300 tokens/sec with sub-second time-to-first-token (TTFT), making our multi-agent investigation feel instantaneous compared to traditional 8-12 second LLM calls."*

#### Q4: "How does the system handle high-volume punch surges at shift change?"
> *"Exception detection uses SQL window functions with `ROW_NUMBER() OVER (PARTITION BY shift_id ORDER BY created_at DESC)` to eliminate row multiplication and deduplication keys (`${tenantId}|${employeeId}|${shiftId}|${exceptionType}`) to prevent duplicate exceptions. For processing, we use Inngest workflows with configurable concurrency limits (`concurrency: { limit: 5 }`) and retry policies to throttle and buffer downstream AI inference without dropping events."*

---

*AttendWise AI Architecture Report — Compiled for Anikesh | Dayforce AI Innovation Challenge*
