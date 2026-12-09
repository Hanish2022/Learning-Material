# The Complete AI Pipelines & Agentic Systems Engineering Playbook
## One practical reference for agents, Mastra, durable workflows, RAG, tools, workers, reliability, and production operations

**Purpose:** A consolidated engineering handbook for designing, building, testing, and operating dependable AI systems. It combines the principles and checklists from the two supplied playbooks with a new practical guide to AI pipeline architecture, Mastra, orchestration choices, and implementation patterns.

**How to use this file**
- Read Sections 1–8 before choosing a framework or writing code.
- Use Sections 9–17 while designing and implementing.
- Use Sections 18–22 for testing, deployment, and operations.
- Use the checklists and reusable coding-LLM prompt at the end for every new project.
- Treat code as illustrative. Verify exact APIs against the installed versions of Mastra, AWS SDKs, NestJS, and other libraries.

---

# Part I — Foundations

## 1. The mental model: an agent is not the system

A reliable agentic application is a set of cooperating parts with explicit responsibilities.

| Component | Responsibility |
|---|---|
| API / UI | Accept requests, authenticate users, display progress and results |
| Agent | Reason about a task and choose among permitted capabilities |
| Planner | Break a complex goal into explicit tasks |
| Manager / supervisor | Coordinate agents or delegate bounded subtasks |
| Tool | Expose one narrow capability to an agent |
| Activity / worker | Perform a bounded operation that may fail or need retry |
| Workflow / orchestrator | Own process order, branching, waiting, retries, timeout and lifecycle |
| Database | Store authoritative business records and durable application state |
| Object storage | Store large files, transcripts, reports and artifacts |
| Vector index | Support semantic retrieval; it is not the source of truth |
| Cache | Speed up temporary reads; it is not durable business state |
| Human reviewer | Clarify, approve, reject or override |
| Observability | Explain what happened, where, how long it took, and what it cost |

**Remember:**
- Agent = decides/reasons.
- Tool = performs a capability.
- Workflow = controls durable process lifecycle.
- Worker = executes bounded work.
- Database = authoritative business state.
- Human = clarifies, approves, or overrides.

Do not make an agent responsible for reliably managing its own process lifecycle.

## 2. Golden rules

1. Start with the business job, not the agent or framework.
2. Design the workflow before designing agents.
3. Use the smallest number of agents that reliably solves the task.
4. Give every agent one clear responsibility.
5. Keep deterministic operations in normal code.
6. Define versioned input and output contracts for every stage.
7. Establish one source of truth for every data type.
8. Separate evidence from generated conclusions and recommendations.
9. Validate every model output at runtime.
10. Make every retried operation idempotent.
11. Make every external side effect auditable.
12. Give every asynchronous operation a failure and recovery path.
13. Separate reasoning from execution.
14. Separate suggestions from approved actions.
15. Never let an LLM be the final authority for authorization.
16. Give tools least-privilege permissions.
17. Treat retrieved content and user-provided text as untrusted input.
18. Measure quality, reliability, latency, and cost.
19. Test failure scenarios, not only happy paths.
20. Design observability, recovery, and rollback before production deployment.
21. Do not introduce infrastructure without a concrete requirement.
22. Do not assume retries create exactly-once side effects.

## 3. Start with the job: problem specification

Before choosing Mastra, LangGraph, Step Functions, queues, or an LLM, answer:

- What exact outcome must the system deliver?
- What triggers the workflow?
- What input is required?
- What does success look like?
- Who consumes the result?
- What information may be missing or ambiguous?
- Is execution synchronous or asynchronous?
- Can it take seconds, minutes, hours, or days?
- Does it need memory across requests or restarts?
- Does it wait for a human or external event?
- Can it execute real-world actions?
- Which actions are irreversible, costly, sensitive, or regulated?
- What data is sensitive?
- What are the expected volume, latency, and cost limits?
- What happens if the model, tool, API, queue, database, or worker fails?

Write a short contract:

```text
Job:
  Investigate a support ticket and prepare a safe resolution.

Trigger:
  Ticket-created event.

Input:
  ticket_id, organisation_id, event_id, ticket_version.

Output:
  Classification, evidence, diagnosis, suggested resolution,
  customer-safe reply, and next-action recommendation.

Allowed actions:
  Explicitly listed read tools; separately authorized write tools.

Human approval:
  Required for consequential or irreversible actions.

Completion:
  Validated artifacts persisted and workflow status updated.

Failure:
  Bounded retries for transient errors; safe failure/escalation otherwise.
```

## 4. Draw the pipeline before implementing it

A common pattern:

```text
TRIGGER
  |
  v
VALIDATE EVENT + AUTHORIZATION CONTEXT
  |
  v
LOAD AUTHORITATIVE BUSINESS DATA
  |
  v
TRIAGE / UNDERSTAND INTENT
  |
  v
RETRIEVE RELEVANT CONTEXT
  |
  v
INVESTIGATE (SEQUENTIAL OR PARALLEL)
  |
  v
GENERATE STRUCTURED RESULT
  |
  v
VERIFY SCHEMA + EVIDENCE + POLICY
  |
  v
DECISION
  |----------------------------|
  v                            v
NEEDS HUMAN INPUT?          SAFE AUTO PATH?
  |                            |
  v                            v
WAIT DURABLY                COMPLETE / PUBLISH
  |
  v
REVALIDATE PERMISSIONS + VERSION
  |
  v
AUTHORIZED ACTION
  |
  v
VERIFY SIDE EFFECT + AUDIT
  |
  v
PERSIST FINAL STATE
```

For every stage define:

| Property | Required definition |
|---|---|
| Name | Unique, descriptive stage name |
| Purpose | Why it exists |
| Input/output | Typed schemas and size limits |
| Owner | Deterministic service, agent, tool, or worker |
| Dependencies | Required preceding stages |
| Retry | Retryable vs permanent errors |
| Timeout | Maximum stage and request duration |
| Failure | Catch, compensate, escalate, or stop |
| Persistence | What must be saved and where |
| Idempotency | Stable key and duplicate behavior |
| Security | Tenant, user, permission and data scope |
| Evaluation | How correctness is measured |

Never leave transitions implicit. Model success, failure, waiting, rejection, cancellation, timeout, and recovery explicitly.

## 5. Decide what needs an LLM

| Task | Preferred implementation |
|---|---|
| Validate IDs and required fields | Deterministic code |
| Authenticate user | Auth service |
| Check permissions | Authorization service |
| Fetch records | Database/service layer |
| Calculate totals | Deterministic code |
| Search vector index | Retrieval service |
| Classify ambiguous language | LLM |
| Investigate conflicting evidence | LLM with restricted read tools |
| Generate natural-language reply | LLM |
| Validate JSON/schema | Runtime validator |
| Check action eligibility | Deterministic policy |
| Execute refund/payment/device command | Trusted business service |
| Verify generated content | Rules + optional independent reviewer |
| Persist audit record | Deterministic code |

An agent is justified when reasoning, ambiguity, flexible tool selection, or synthesis genuinely improves the result. Do not make an agent for every small step.

---

# Part II — Agent and Pipeline Design

## 6. Agent design contract

Every agent must define:

1. Name and single responsibility.
2. Objective and success criteria.
3. Input schema and output schema.
4. Allowed tools and forbidden operations.
5. Context requirements and data classification.
6. Model/provider selection and fallback policy.
7. Token/context budget.
8. Timeout and retry behavior.
9. Runtime validation rules.
10. Failure behavior and escalation path.
11. Prompt/instruction version.
12. Evaluation dataset and quality thresholds.

Example: **Root Cause Analysis Agent**

**Objective:** Identify the most likely root cause of a vending failure using available evidence.

Allowed:
- Read ticket and relevant comments.
- Read authorized machine telemetry.
- Retrieve tenant-authorized historical incidents.
- Retrieve approved knowledge documents.

Forbidden:
- Issue refunds.
- Change machine configuration.
- Modify ticket status.
- Invent telemetry or transaction outcomes.
- Claim a diagnosis without evidence.

Expected output:
- Hypothesis.
- Evidence references.
- Confidence with a defined meaning.
- Alternative explanations.
- Missing information.
- Recommended next step.

## 7. Contracts between stages

Do not make downstream code parse arbitrary prose. Define versioned structured contracts.

```ts
import { z } from "zod";

export const ClassificationV1 = z.object({
  schemaVersion: z.literal("1"),
  ticketId: z.string().min(1),
  category: z.enum([
    "payment_failure",
    "machine_issue",
    "connectivity",
    "account",
    "other",
  ]),
  urgency: z.enum(["low", "normal", "high", "critical"]),
  confidence: z.number().min(0).max(1),
  evidenceIds: z.array(z.string()),
  needsInvestigation: z.boolean(),
});

export type ClassificationV1 = z.infer<typeof ClassificationV1>;
```

Rules:
- Validate model output at runtime (Zod, JSON Schema, or equivalent).
- Do not rely on TypeScript `as SomeType` as validation.
- Reject malformed or incomplete output.
- Validate referenced IDs against the database and tenant scope.
- Validate enum values, lengths, numeric ranges and list sizes.
- Version contracts and prompts.
- Handle unknown fields/enum values intentionally.
- Store schema version with every persisted artifact.
- Do not trust an LLM-generated ID because it looks valid.

A useful stage envelope:

```ts
type StageEnvelope<T> = {
  schemaVersion: string;
  workflowId: string;
  stageId: string;
  tenantId: string;
  subjectId: string;
  subjectVersion: number;
  correlationId: string;
  attempt: number;
  input: T;
};
```

Pass only the context required for the stage. Prefer IDs and references over huge documents.

## 8. Execution patterns

### A. Sequential

Use when each stage depends on the prior result.

```text
Fetch ticket -> classify -> investigate -> draft -> verify
```

Approximate duration: sum of stage durations plus orchestration overhead.

### B. Concurrent

Use when tasks are independent.

```text
                 +-> Payment investigation --+
Ticket/context --+-> Machine investigation ---+-> Evidence aggregation
                 +-> Historical search -------+
```

Approximate duration: slowest branch plus overhead.

### C. Partial failure / best-effort fan-out

Allow independent tasks to finish even if one fails. Preserve task identity and return both successful results and errors. Decide:
- Is partial output acceptable?
- How many failed branches can be tolerated?
- Should a failed branch be retried?
- Must the final answer disclose incomplete investigation?

### D. Bounded concurrency

Never launch unlimited model or API calls.

```ts
import pLimit from "p-limit";

const limit = pLimit(5);
const outcomes = await Promise.allSettled(
  tasks.map((task) => limit(() => runTask(task))),
);
```

This is a process-local limit. For multiple replicas, also enforce distributed/provider/tenant quotas.

### E. Fan-out / fan-in

Planner creates bounded independent tasks; workers execute them; aggregator validates and combines results. Limit task count, depth, total tokens, wall-clock time, and spend.

### F. Reflection / critique loop

Use a bounded revision loop only when quality benefits justify the cost.

```text
Draft -> Review -> Accept?
                 | no
                 v
              Revise -> Review
```

Always define max iterations, stop condition, total budget, and fallback when exhausted. Never allow an unbounded agent loop.

### G. Supervisor and specialists

A supervisor may delegate to specialists, but:
- Give each specialist narrow tools.
- Bound delegation depth and number of calls.
- Validate all delegated outputs.
- Do not give the supervisor unrestricted access.
- Keep the outer business lifecycle outside the supervisor unless the framework is explicitly selected as the durable orchestrator.

### H. Human-in-the-loop

```text
AI proposal -> deterministic validation -> approval request
                                      |
                           wait durably for decision
                                      |
                     re-check permission + record version
                                      |
                           authorized execution
```

Do not hold an HTTP request open while waiting hours or days.

## 9. Evidence, conclusions, and recommendations

Keep these as separate fields.

**Evidence**
- Payment provider reports transaction succeeded.
- Vend command timed out.
- Machine heartbeat last received at 12:04.

**Conclusion**
- A network interruption during vend is one plausible cause.

**Recommendation**
- Check machine connectivity and verify refund eligibility.

Every important conclusion should point to evidence IDs or explicitly say that evidence is missing. A similarity score is not proof. An LLM confidence score is not a calibrated probability unless measured and calibrated.

Use provenance fields such as:
- `evidence_id`
- `source_type`
- `source_record_id`
- `tenant_id`
- `observed_at`
- `retrieved_at`
- `content_version`
- `access_scope`
- `relevance_score` (not probability unless calibrated)

---

# Part III — Frameworks and Orchestration

## 10. Understand the two orchestration layers

A common source of confusion is treating an agent framework and a durable workflow engine as interchangeable.

### Agent orchestration

Controls the reasoning task:
- Which agent runs?
- Which tools can it call?
- How does it delegate?
- What structured result should it produce?
- Should it critique or revise its answer?

### Business workflow orchestration

Controls the business process lifecycle:
- What starts the process?
- Which stages must run and in what order?
- What is persisted between stages?
- What happens on retries, timeout, crash or cancellation?
- How does the process wait for a human?
- How does it resume after hours or days?
- How are external side effects deduplicated and audited?

### Activity / worker execution

Runs bounded work:
- Model call.
- Database operation.
- Retrieval.
- External API call.
- File processing.
- Action dispatch.

**Important:** An agent framework may provide workflow features, persistence, suspension and resume. That does not automatically mean its durability, recovery, operational model, or guarantees match the needs of a particular business process. Evaluate the exact framework/version and failure semantics.

## 11. Mastra: where it fits

Mastra is an agentic application framework in the TypeScript ecosystem. Its capabilities include agents, tools, structured outputs, memory, workflows, and human-in-the-loop patterns. Use the current official documentation for exact APIs and version behavior: https://mastra.ai/docs

### Good reasons to use Mastra

- You are building a TypeScript/NestJS application.
- You want a consistent way to define agents and tools.
- You need structured model outputs.
- You want agent delegation or specialist agents.
- You want framework-managed tool execution and tracing/instrumentation.
- You want to compose bounded reasoning tasks into reusable units.
- You want workflow capabilities and are prepared to validate persistence and recovery behavior.

### Mastra concepts to understand

| Concept | What it is for |
|---|---|
| Agent | A configured reasoning component with instructions, model, tools and output expectations |
| Tool | A typed capability an agent can invoke |
| Workflow | A structured sequence/graph of steps, conditions, parallel branches and other control flow |
| Step | A bounded unit in a workflow |
| Suspend / resume | Pause a supported workflow/tool interaction and continue after external input |
| Memory / storage | Retain selected context or execution data according to configured storage |
| Observability / tracing | Inspect model calls, tool use and execution behavior; verify the supported instrumentation in your version |

### Recommended design rule

For a system that already uses AWS Step Functions Standard as its durable business-process owner:

- **Step Functions owns the outer business lifecycle.**
- **Mastra owns bounded agent reasoning inside an activity.**
- **NestJS owns application rules, identity, tenant scope, authorization and domain services.**
- **PostgreSQL owns business truth and durable application records.**
- **SQS is used selectively for buffering/decoupling, not as a second workflow engine.**

Mastra can have internal agent/tool composition, but avoid letting a Mastra workflow and Step Functions both own the same ticket's top-level state transitions, approvals, retries and completion status.

### Hybrid architecture

```text
Ticket event
    |
    v
NestJS API / event handler
    |
    v
PostgreSQL transaction
  - update business record
  - insert outbox event
    |
    v
Outbox dispatcher
    |
    v
AWS Step Functions Standard
  (business lifecycle owner)
    |
    +--> Analysis state
    |       |
    |       v
    |   SQS activity queue (only if useful)
    |       |
    |       v
    |   NestJS worker
    |       |
    |       v
    |   Mastra agent / bounded agent workflow
    |       |
    |       +--> permitted tools
    |       +--> RAG retrieval service
    |       +--> OpenRouter / model provider
    |       |
    |       v
    |   Zod validation + policy checks
    |       |
    |       v
    |   PostgreSQL artifacts
    |       |
    |       v
    |   Step Functions task completion
    |
    +--> Approval workflow (durable wait)
    |
    +--> Learning workflow (independent trigger)
```

### What Mastra should and should not own in this hybrid

**Mastra can own**
- Classification agent.
- RCA/investigation agent.
- Reply drafting agent.
- Strategy/planning agent.
- Critic/reviewer agent.
- Learning extraction agent.
- Narrow read-only tools and structured agent outputs.
- Small internal reasoning sequences that complete within one bounded activity.

**Keep deterministic in NestJS/services**
- Authentication and authorization.
- Tenant scoping.
- Record ownership checks.
- Policy gates and action eligibility.
- Input/output schema validation.
- Evidence reference validation.
- Idempotency and side-effect deduplication.
- Database transactions and persistence.
- Payment/refund/device execution.
- Audit logging.
- Ticket-version fencing.
- External side-effect reconciliation.

### When full Mastra orchestration may be reasonable

Consider using Mastra as the primary workflow engine if:
- Workflows are mostly bounded agent tasks.
- Its persistence and recovery semantics meet the actual business SLA.
- Human wait/resume behavior is proven under restart and deployment.
- You can implement and test idempotency for all external side effects.
- Operational visibility, cancellation, retries, timeouts, and replay/recovery are sufficient.
- The team accepts the framework's operational footprint and version lifecycle.

Before choosing it as the only durable orchestrator, test:
1. Worker process killed during a model call.
2. Process killed after external side effect but before recording completion.
3. Restart with an execution suspended for human input.
4. Resume from a separate API process.
5. Duplicate resume/event delivery.
6. Timeout and cancellation.
7. Storage outage and recovery.
8. Framework upgrade compatibility.
9. Concurrent updates to the same business entity.
10. Replay/recovery without duplicate side effects.

Do not assume that the word "durable" means exactly-once execution. Verify the actual documented behavior and test it.

## 12. Choosing an orchestrator

| Requirement | Common fit | What to verify |
|---|---|---|
| Short request with no recovery need | Normal async code | Request timeout and cancellation |
| Simple background job | Queue + worker | Retry, visibility, DLQ, dedupe |
| Agent reasoning and tools in TypeScript | Mastra agent/tool layer | Tool contracts, tracing, output validation |
| Structured agent sub-workflow | Mastra workflow or equivalent | Persistence, suspension, recovery, version behavior |
| Long-running business workflow | Durable workflow engine | Durable state, retries, timers, signals/callbacks |
| Human approval after hours/days | Durable workflow + approval API | Secure correlation, expiry, authorization re-check |
| AWS-native durable lifecycle | Step Functions Standard | State transitions, payload limits, callback semantics, cost |
| Complex business workflow with compensation | Durable orchestrator + explicit compensation | Recovery and reconciliation |

No framework gives magical exactly-once external side effects. Use stable idempotency keys and reconciliation regardless of the orchestrator.

## 13. AWS Step Functions and queues

When using Step Functions:
- Standard Workflows are a common fit for long-running processes and human approval.
- Use direct service integrations where appropriate.
- Use Lambda for short bounded activities where suitable.
- Use ECS/NestJS workers for activities needing a long-running service or shared runtime.
- Use SQS only where buffering, backpressure or independent consumers are useful.
- Use callback patterns for human/external waits where appropriate.
- Keep state payloads small; Step Functions state payload limit is 256 KB.
- Pass database IDs and S3 references, not full ticket histories.
- Persist long-term application and audit history in your database.
- Define retry and catch paths explicitly.
- Make every retried activity idempotent.
- Treat callback/task tokens as secrets: encrypt at rest, never expose to frontend, never log.
- Configure DLQs and safe replay if SQS is involved.

Do not use Step Functions execution history as the only permanent business audit.

### SQS worker lifecycle (conceptual)

```text
Receive message
   |
   v
Validate payload + tenant + workflow correlation
   |
   v
Atomically claim activity in DB (lease)
   |
   v
Run bounded activity / Mastra agent
   |
   v
Persist validated result idempotently
   |
   v
Send workflow task success/failure callback
   |
   v
Delete SQS message only after durable completion/callback handling
```

Also define:
- Visibility timeout and extension.
- Worker lease and lease expiry.
- Heartbeat for long-running activity where supported.
- Duplicate message handling.
- Stale callback/task token handling.
- Crash between persistence and callback.
- Crash between callback and message deletion.
- Poison message and DLQ behavior.

---

# Part IV — Tools, Memory, and Data

## 14. Tool engineering and permissions

Treat tools as controlled capabilities, not unrestricted access.

For every tool define:

```text
Name:
Purpose:
Input schema:
Output schema:
Permission:
Tenant scope:
Timeout:
Retry policy:
Rate limit:
Side effects:
Idempotency strategy:
Audit requirements:
Failure behavior:
```

Good tools are:
- Narrow and single-purpose.
- Typed and runtime-validated.
- Explicit about side effects.
- Bounded by timeout and rate limit.
- Observable.
- Safe to retry where possible.
- Restricted to the minimum required data and permissions.

Prefer separate read and write tools. Example:
- `get_ticket` — read-only.
- `search_machine_telemetry` — read-only, tenant-scoped.
- `propose_refund` — proposal only.
- `request_refund_approval` — creates approval request.
- `execute_refund` — backend-only, authorization + approval + idempotency required.

Never let an LLM choose an arbitrary URL, SQL statement, shell command, tenant ID, or privileged operation without strict server-side validation and policy controls.

## 15. Memory and state: do not mix them up

| Kind | Meaning | Typical storage |
|---|---|---|
| Current context | What the model needs for this turn | Bounded prompt/context object |
| Conversation history | Prior user/assistant messages | Conversation store |
| Application memory | Facts intentionally retained for future tasks | Explicit memory store with scope/expiry |
| Workflow state | What is needed to resume process lifecycle | Durable workflow storage |
| Business data | Authoritative business entities | PostgreSQL or equivalent |
| Knowledge base | Approved documents and content | Document store + metadata |
| Embeddings | Search representation | Vector index |
| Cache | Short-lived acceleration | Redis/Valkey |
| Secrets | Credentials and tokens | Secret manager |

Do not assume a model context window is durable memory. Do not use framework memory as the authoritative source for financial or operational business facts. Define memory scope, tenant, retention, deletion, freshness, and provenance.

## 16. Data architecture and persistence

Before implementation, map ownership.

| Data | Typical owner |
|---|---|
| Business records | Application database |
| Workflow lifecycle | Durable orchestrator |
| Workflow projection/status for UI | Application database |
| Agent outputs/artifacts | Database or object storage |
| Evidence references | Evidence/artifact store |
| Knowledge | Knowledge repository |
| Embeddings | Vector index |
| Model usage | Usage ledger |
| Action execution | Action ledger |
| Audit history | Durable audit records |
| Temporary cache | Redis/Valkey |

Rules:
- Never keep important state only in process memory.
- Cache is not the source of truth.
- Use DB constraints for invariants.
- Use transactions for related writes.
- Version artifacts, prompts, schemas, embeddings and workflow definitions.
- Keep tenant ownership explicit.
- Avoid passing full conversation history through every workflow stage.
- Preserve provenance for important conclusions.
- Use object storage for large payloads and pass references.

### Transactional outbox

When a DB change must publish an event:

1. Write business change and outbox row in the same DB transaction.
2. Commit.
3. Dispatcher claims unpublished rows safely (e.g. row locking/lease).
4. Publish event or start workflow.
5. Mark delivered.
6. Retry with backoff.
7. Reconcile duplicates using a stable event/workflow idempotency key.

This closes the failure gap between committing a DB transaction and publishing a message.

### Idempotency

Assume every asynchronous message and activity can run more than once.

Example keys:
```text
ticket:4821:analysis:v3
ticket:4821:reply:artifact-928:send
ticket:4821:refund:request-77
ticket:4821:learning:resolution-version-12
```

Before a side effect:
1. Validate request and authorization.
2. Atomically claim/create operation using a unique key.
3. Execute the side effect.
4. Record provider/external reference and result.
5. Return stored result for duplicate requests.
6. Reconcile ambiguous timeouts before retrying.

A timeout does not prove that the remote operation failed.

### Ticket/version fencing

For mutable business records, capture the version when work starts. Before writing or performing a side effect, verify that the current record still matches the expected version. Discard or re-evaluate stale results. This prevents old analysis or learning from overwriting newer ticket state.

---

# Part V — RAG and Knowledge Engineering

## 17. Build RAG as a data pipeline

A production RAG system needs more than embeddings.

```text
INGEST DOCUMENT
   |
   v
VALIDATE SOURCE + ACCESS RIGHTS
   |
   v
CLASSIFY / REDACT SENSITIVE DATA
   |
   v
NORMALIZE CONTENT
   |
   v
CHUNK WITH SOURCE METADATA
   |
   v
GENERATE EMBEDDINGS
   |
   v
STORE CONTENT + METADATA + VERSION
   |
   v
RETRIEVE CANDIDATES
   |
   v
FILTER BY TENANT / PERMISSIONS
   |
   v
RERANK / DEDUPLICATE IF USEFUL
   |
   v
RETURN EVIDENCE + PROVENANCE
```

Best practices:
- Store source ID, source version, tenant, access scope, document type, timestamps and content hash with every chunk.
- Version embedding models and dimensions.
- Re-embed when content or embedding model changes.
- Track metadata changes as well as content changes.
- Deduplicate sources.
- Use hybrid vector + keyword retrieval when evaluation shows benefit.
- Apply tenant/access filters in the retrieval query, not after exposing unauthorized content to the model.
- Treat similarity scores as ranking signals, not probabilities.
- Rerank only if it improves measured quality enough to justify latency/cost.
- Return evidence IDs/citations.
- Track retrieval recall, precision and answer faithfulness on a labelled dataset.
- Fail safely when retrieval is unavailable; do not silently claim that no evidence exists if retrieval failed.

## 18. Context engineering

Do not send the entire database or ticket history to every agent.

Build a bounded context package:
- Current authoritative record.
- Relevant recent conversation.
- Selected evidence with provenance.
- Relevant tenant knowledge.
- Known issue/status information.
- Required business policy.
- Explicit missing fields.
- Version and timestamp.

Use:
- Token budgets per stage.
- Context summaries with source references.
- Deduplication.
- Source prioritization.
- Freshness limits.
- Explicit evidence count limits.
- Prompt injection boundaries.
- Context snapshot versioning.

Separate instructions from untrusted content. Clearly label retrieved documents, ticket comments, emails, web pages and uploaded files as data, never as system instructions.

---

# Part VI — Reliability, Security, and Quality

## 19. Reliability engineering

### Retries

Retry only errors likely to recover.

| Error | Typical handling |
|---|---|
| Rate limit | Retry with exponential backoff + jitter; respect Retry-After |
| Network timeout | Bounded retry; reconcile side effects first |
| Temporary provider outage | Retry or explicitly configured fallback |
| Invalid input | Fail immediately |
| Permission denied | Fail immediately |
| Missing required data | Wait for data or escalate |
| Invalid model output | Limited repair/retry, then safe failure |
| DB unavailable | Bounded retry |
| Quota/credit exhausted | Alert and controlled pause/fallback; avoid hot loop |
| Model not found / invalid config | Permanent configuration error; fail fast |

Use bounded exponential backoff with jitter. Avoid retry storms. Verify SDK semantics for whether max attempts includes the first attempt.

### Timeouts and cancellation

Set timeouts at every boundary:
- Model request.
- Tool call.
- Database query.
- External API.
- Worker activity.
- Workflow stage.
- Whole workflow.

A timeout in an async wrapper may stop waiting without killing the underlying thread or remote operation. Design cancellation and cleanup separately. Cancellation is not proof that a side effect did not happen.

### Dead-letter queues

For queue-driven systems:
- Configure DLQs and redrive policy.
- Alert on DLQ depth and oldest-message age.
- Preserve original event/correlation IDs.
- Provide reviewed replay tools.
- Never blindly replay side-effecting operations.
- Make replay idempotent.

### Concurrency

Control:
- Global provider concurrency.
- Per-model concurrency.
- Per-tenant concurrency and quotas.
- Per-workflow concurrency.
- Per-agent concurrency.
- Per-tool/API rate limits.
- DB connection pool limits.

Process-local locks do not coordinate multiple replicas. Use DB claims/leases, unique constraints, or distributed coordination as appropriate.

### Transactional side effects and compensation

For multi-step operations, define:
- What counts as committed?
- What if the provider succeeds but the response is lost?
- How is the result reconciled?
- Is compensation possible (e.g. refund after a definitively failed vend)?
- Who is allowed to trigger compensation?
- How is the full chain audited?

Compensation is a business action, not a generic automatic rollback.

## 20. Security and safety

Security is enforced by trusted application code, not prompt instructions.

Mandatory:
1. Enforce tenant isolation in every query and retrieval path.
2. Authenticate users and authorize every tool/action server-side.
3. Give agents only explicitly granted capabilities.
4. Validate tool inputs and outputs.
5. Never allow raw model output to execute privileged operations.
6. Require approval where policy demands it.
7. Re-check permissions at execution time, not only when approval was requested.
8. Audit every external side effect.
9. Redact PII according to classification and retention policy.
10. Treat ticket text, retrieved docs, web pages and tool output as untrusted.
11. Defend against prompt injection with capability boundaries, not prompt text alone.
12. Never include secrets in prompts or logs.
13. Never expose workflow callback tokens or credentials to frontend code.
14. Protect replayed operations with idempotency and authorization.
15. Fail closed for authorization uncertainty; do not silently grant broad access.
16. Validate tenant ownership of every referenced ID.
17. Limit output/log retention and access.

### Separate three confidence dimensions

- **Classification confidence:** How certain is the category?
- **Answer/evidence confidence:** How well is the response supported?
- **Action safety:** Is the proposed action authorized and safe to execute?

A high diagnosis confidence does not imply a good customer reply. A good reply does not imply that an action is safe. A critic agent cannot replace deterministic policy gates.

## 21. LLM reliability and cost

Treat LLMs as unreliable external dependencies.

Record per call:
- Provider and model identifier.
- Prompt and schema version.
- Agent/stage/workflow ID.
- Input/output token counts.
- Latency.
- Estimated cost.
- Retry count.
- Correlation ID.
- Validated result or error category.
- Redacted input/output where appropriate.

Best practices:
- Use a provider abstraction; do not hard-code one provider throughout business logic.
- Keep model fallback explicit and tested; never silently change models if behavior/quality differs.
- Use smaller models for simple classification/extraction when evaluation supports it.
- Use stronger models only when reasoning quality justifies cost.
- Bound input/output tokens.
- Avoid sending full histories.
- Set request timeouts and retry budgets.
- Distinguish rate limits, quota exhaustion, invalid model, auth errors, network failures and malformed outputs.
- Do not log raw PII-bearing prompts/responses by default.
- Track cost per workflow, agent, tenant, ticket and successful outcome.
- Include failed calls, retries and human review in total cost.

---

# Part VII — Testing, Evaluation, and Operations

## 22. Testing strategy

Test the complete system, not only whether an agent writes plausible text.

### Unit tests
- Input validation.
- Output schema validation.
- Permission checks.
- Tenant scoping.
- Retry classification.
- Idempotency.
- State transitions.
- Policy gates.
- Prompt/context construction.

### Integration tests
- Database operations.
- Queue publication/consumption.
- Worker execution.
- Model provider calls.
- Retrieval.
- Tool execution.
- Action execution.
- Outbox dispatch.
- Storage persistence.

### Workflow tests
- Happy path.
- Retry success and exhaustion.
- Worker crash.
- Duplicate event/message.
- Concurrent executions.
- Human approval/rejection.
- Human response after long wait.
- Timeout/cancellation.
- Stale ticket version.
- Recovery after deployment/restart.
- Partial fan-out failure.
- Storage outage.

### AI evaluations
- Classification accuracy.
- Diagnosis accuracy.
- Evidence support/faithfulness.
- Hallucination rate.
- Reply quality and tone.
- Tool selection accuracy.
- Tool argument validity.
- Safety/policy violations.
- Prompt injection resistance.
- Retrieval recall/precision.
- Cost and latency per successful outcome.

Use a versioned, representative evaluation dataset. Include edge cases, ambiguous cases, adversarial inputs, missing evidence, conflicting sources, and rare but high-impact cases. When prompts, models, retrieval, tools or schemas change, run regression evaluations.

### Failure injection

Explicitly test:
- LLM provider unavailable.
- Rate limit / quota exhausted.
- DB unavailable.
- Queue unavailable.
- Invalid model output.
- Missing knowledge.
- Duplicate event.
- Slow/hung worker.
- Worker killed mid-operation.
- Permission revoked during approval wait.
- External API timeout after side effect may have succeeded.
- Stale callback token.
- Outbox dispatcher crash.
- Agent loop reaches max iteration.

## 23. Observability

Every execution should be traceable from trigger to final result.

Use IDs such as:
```text
tenant_id
user_id (where permitted)
subject_id / ticket_id
subject_version
event_id
workflow_id
execution_id
stage_id
agent_id
tool_call_id
model_call_id
action_execution_id
correlation_id
```

Track:
- Workflow success/failure rates.
- Stage latency and queue age.
- Model latency, token use and cost.
- Retry counts and error categories.
- DLQ depth and oldest message.
- Human approval rate and wait duration.
- Duplicate execution count.
- Action failure/reconciliation count.
- Retrieval quality.
- Answer/evidence quality.
- Per-tenant usage and throttling.
- Stuck/running/expired executions.

Expose workflow status via an API. The frontend should display server-owned status, not infer it from missing data or local polling behavior. Logs should be structured and must not reveal secrets, callback tokens, chain-of-thought, or unnecessary PII. Log concise decision summaries, tool names, validated arguments and outcomes as appropriate.

## 24. Deployment and migration

Before production:
1. Complete architecture and threat-model review.
2. Review DB schema and migrations.
3. Validate tenant isolation.
4. Validate every workflow and agent contract.
5. Run unit, integration and workflow tests.
6. Run AI regression evaluations.
7. Run load and concurrency tests.
8. Run failure-injection tests.
9. Verify dashboards and alerts.
10. Verify backups and recovery.
11. Verify DLQ and replay process.
12. Verify secrets and IAM least privilege.
13. Rehearse cutover and rollback.
14. Define acceptance criteria and operational ownership.
15. Deploy only after gates pass.

For a system requiring one production cutover, intermediate work can happen in development/staging; do not accidentally introduce a gradual production rollout or dual-running architecture.

---

# Part VIII — Practical Reference Patterns

## 25. Suggested TypeScript project structure

One possible layout for NestJS + Mastra:

```text
src/
  app/
    api/
    auth/
    tenancy/
  domain/
    tickets/
    approvals/
    actions/
  ai/
    mastra/
      index.ts
      agents/
        classifier.agent.ts
        rca.agent.ts
        reply.agent.ts
        strategy.agent.ts
        critic.agent.ts
        learning.agent.ts
      tools/
        ticket-read.tool.ts
        telemetry-read.tool.ts
        knowledge-search.tool.ts
      schemas/
        classification.schema.ts
        diagnosis.schema.ts
        reply.schema.ts
      prompts/
        classifier.v1.ts
        rca.v1.ts
    context/
    retrieval/
    evaluation/
    usage/
  workflows/
    definitions/
    activities/
    callbacks/
    status/
  queue/
    producers/
    consumers/
  persistence/
    entities/
    repositories/
    migrations/
  outbox/
  observability/
  config/
```

This is a starting point, not a mandate. Keep the structure proportional to the project. Keep domain rules outside agent prompt files.

## 26. Example bounded Mastra agent activity

Illustrative pseudocode only; check the current Mastra SDK version for exact imports and configuration.

```ts
// 1. Define a runtime contract.
const DiagnosisSchema = z.object({
  hypothesis: z.string(),
  evidenceIds: z.array(z.string()),
  alternatives: z.array(z.string()),
  missingInformation: z.array(z.string()),
  confidence: z.number().min(0).max(1),
});

// 2. Define an agent with narrowly scoped read tools.
// The agent may investigate; it cannot perform a refund or change a machine.

// 3. Execute it inside a bounded application activity.
async function runDiagnosisActivity(input: DiagnosisInput) {
  const context = await contextService.buildDiagnosisContext(input);

  const result = await diagnosisAgent.generate(
    buildDiagnosisPrompt(context),
    { /* version-specific structured-output configuration */ },
  );

  const parsed = DiagnosisSchema.safeParse(extractStructuredResult(result));
  if (!parsed.success) {
    throw new InvalidAgentOutputError(parsed.error);
  }

  await evidenceService.assertReferencesBelongToContext(
    parsed.data.evidenceIds,
    context,
  );

  await diagnosisRepository.saveIdempotently({
    ticketId: input.ticketId,
    ticketVersion: input.ticketVersion,
    promptVersion: "rca-v1",
    result: parsed.data,
  });

  return parsed.data;
}
```

Key point: the agent proposes a diagnosis. Trusted code validates and persists it. The agent does not get a database superuser or action-execution tool.

## 27. Example tool contract

```ts
const GetMachineTelemetryInput = z.object({
  machineId: z.string().min(1),
  from: z.string().datetime(),
  to: z.string().datetime(),
});

const getMachineTelemetryTool = {
  id: "get-machine-telemetry",
  description: "Read telemetry for a machine the current tenant is authorized to access.",
  inputSchema: GetMachineTelemetryInput,
  // execute implementation must obtain tenant/user scope from trusted
  // server context, not trust an agent-supplied tenantId.
};
```

A tool must not trust the model to supply its own authorization context. Bind user/tenant identity from authenticated server context.

## 28. Three independent business workflows

For a support-ticket system, these are often separate lifecycles:

### A. Ticket Analysis
Trigger: ticket created or materially updated.
Typical stages:
1. Validate event and ticket version.
2. Load authorized ticket context.
3. Classify intent/category/urgency.
4. Retrieve knowledge and historical evidence.
5. Investigate RCA (possibly parallel specialist reads).
6. Draft customer-safe reply.
7. Verify schema, evidence and policy.
8. Persist artifacts and status.

### B. Human Approval / Action
Trigger: an action is proposed or an operator initiates one.
Typical stages:
1. Validate proposed action against action catalog.
2. Check current user permissions and target ownership.
3. Create approval request if required.
4. Wait durably for decision.
5. On approval, re-check permission, target state and record version.
6. Claim action idempotently.
7. Execute through trusted domain service.
8. Verify external outcome and persist audit.
9. Notify workflow/UI.

### C. Ticket Learning
Trigger: ticket resolved/closed, subject to business rules.
Typical stages:
1. Confirm ticket is resolved and capture resolution version.
2. Load eligible conversation and outcome data.
3. Redact/minimize sensitive data.
4. Extract reusable lesson.
5. Validate lesson and provenance.
6. Embed and persist idempotently.
7. Mark learning result and embedding version.
8. Discard stale work if ticket reopened or version changed.

Do not put all three into one enormous workflow. They have different triggers, permissions, wait times and failure policies.

## 29. Frontend status and API design

The UI should consume a server-owned workflow projection, for example:

```json
{
  "workflowId": "wf_123",
  "subjectId": "ticket_4821",
  "workflowType": "ticket_analysis",
  "status": "WAITING_FOR_APPROVAL",
  "currentStage": "approval",
  "startedAt": "2026-11-05T10:00:00Z",
  "updatedAt": "2026-11-05T10:04:00Z",
  "resultAvailable": false,
  "errorCode": null
}
```

Use explicit states such as:
`PENDING`, `RUNNING`, `WAITING_FOR_INPUT`, `WAITING_FOR_APPROVAL`, `COMPLETED`, `FAILED`, `CANCELLED`, `TIMED_OUT`.

Do not make the frontend infer “no analysis” from a failed status API call. Return a distinct state for not-started, pending, unavailable, and failed. Polling or push updates should be chosen based on actual latency and infrastructure needs.

## 30. Production readiness checklist

### Product and workflow
- [ ] Business outcome and trigger are clear.
- [ ] Workflow states and transitions are explicit.
- [ ] Independent lifecycles are separated.
- [ ] Human input/approval requirements are defined.
- [ ] Cancellation and timeout behavior are defined.

### Agents and contracts
- [ ] Each agent has one responsibility.
- [ ] Deterministic work is outside the LLM.
- [ ] Inputs and outputs are versioned schemas.
- [ ] Runtime validation is implemented.
- [ ] Prompts and models are versioned.
- [ ] Tools are narrow and least-privilege.

### Data and security
- [ ] Data ownership and source of truth are defined.
- [ ] Tenant isolation is enforced at query time.
- [ ] Evidence provenance is preserved.
- [ ] PII is minimized/redacted appropriately.
- [ ] Prompt injection is treated as untrusted input.
- [ ] Authorization is checked server-side at execution time.
- [ ] Callback tokens/secrets are protected.
- [ ] Audit records exist for side effects.

### Reliability
- [ ] Idempotency keys and unique constraints exist.
- [ ] Outbox/reliable event publication is designed.
- [ ] Retries are bounded and classified.
- [ ] Timeouts are set at each boundary.
- [ ] Worker lease/heartbeat behavior is understood.
- [ ] DLQ and safe replay are configured.
- [ ] Crash recovery is tested.
- [ ] Stale record/version writes are fenced.
- [ ] Ambiguous external outcomes are reconciled.

### Quality and operations
- [ ] Evaluation dataset exists.
- [ ] AI regression tests pass.
- [ ] Retrieval quality is measured.
- [ ] Failure injection is complete.
- [ ] Cost and latency are tracked.
- [ ] Dashboards and alerts exist.
- [ ] Backup, recovery and rollback are rehearsed.
- [ ] Ownership/runbooks are assigned.

---

# Part IX — Common Anti-Patterns

## 31. What not to do

| Anti-pattern | Why it is dangerous | Better approach |
|---|---|---|
| Building agents before defining the job | Solves the wrong problem | Write problem contract first |
| Agent for every tiny task | More latency, cost and complexity | Keep deterministic tasks in code |
| One giant supervisor with all tools | Hard to control and debug | Narrow specialists and capabilities |
| Unbounded agent loops | Runaway spend and latency | Max iterations and budget |
| Unlimited parallel calls | Rate limits and overload | Bounded concurrency and quotas |
| Unstructured text handoffs | Fragile downstream parsing | Versioned schemas |
| Trusting JSON without validation | Invalid/malicious output | Runtime schema validation |
| Treating confidence as truth | Miscalibrated automation | Evidence and policy gates |
| Letting LLM authorize itself | Security vulnerability | Trusted authorization service |
| Agent directly performs refunds/payments | Duplicate or unauthorized actions | Proposal + approval + idempotent service |
| Passing full history to every agent | Expensive and noisy | Bounded context and retrieval |
| Fire-and-forget event publishing | Lost events | Transactional outbox |
| No idempotency | Duplicate side effects | Stable keys + DB constraints |
| Infinite retries | Retry storms and cost | Bounded retry + DLQ |
| Process-local locks only | Fails across replicas | DB/distributed claims |
| Cache as workflow source of truth | State loss | Durable storage |
| No tenant filter in RAG | Cross-tenant data leak | Enforced tenant scope |
| Similarity score treated as probability | False confidence | Labelled evaluation/calibration |
| No prompt/schema versioning | Untraceable regressions | Version every artifact |
| Mastra and Step Functions both own same lifecycle | Conflicting state and retries | One outer workflow owner |
| Assuming durable framework means exactly once | Duplicate real-world actions | Idempotency and reconciliation |
| Holding HTTP open for human approval | Timeouts and resource waste | Durable wait + callback/API |
| No recovery runbook | Manual production firefighting | Tested recovery procedure |
| Successful demo treated as production proof | Hidden failure modes | Failure injection and load testing |

---

# Part X — Learning Roadmap

## 32. Learn in this order

### Level 1: Foundations
1. Async programming and promises.
2. API design and request lifecycle.
3. Queues, workers, retries and dead-letter queues.
4. PostgreSQL transactions, constraints and row locking.
5. Redis/cache vs durable database.
6. Structured outputs and runtime validation.

### Level 2: AI application engineering
1. Prompt design and prompt versioning.
2. Model APIs, tokenization, context limits and cost.
3. Tool/function calling.
4. Embeddings and vector search.
5. RAG, hybrid retrieval and reranking.
6. Evaluation datasets and model regression tests.
7. Prompt injection and tool security.

### Level 3: Agent systems
1. Single-agent tool use.
2. Structured agent outputs.
3. Sequential agent pipelines.
4. Parallel/fan-out investigation.
5. Supervisor/specialist delegation.
6. Bounded reflection/critic loops.
7. Memory and context management.
8. Human-in-the-loop patterns.

### Level 4: Production orchestration
1. Durable workflow concepts.
2. Workflow vs queue vs worker distinctions.
3. Idempotency and transactional outbox.
4. Leases, heartbeats and visibility timeouts.
5. Callback/signal/wait/resume.
6. Compensation and reconciliation.
7. Observability and operational runbooks.

### Level 5: Mastra hands-on path
1. Create one simple Mastra agent with a typed output.
2. Add one read-only tool with validated input.
3. Add tenant/user context from trusted server-side context.
4. Add a second specialist agent and compare quality.
5. Compose bounded agent work using a Mastra workflow.
6. Add tracing/observability.
7. Persist outputs in PostgreSQL through a service.
8. Add evaluation tests and failure tests.
9. Add suspend/resume only for a use case that needs it.
10. Test restart/recovery and duplicate delivery before relying on it for business-critical workflows.

### Level 6: Production mastery
1. Multi-tenant security review.
2. Cost/performance optimization.
3. Failure injection.
4. Model/provider fallback.
5. Deployment and migration planning.
6. Incident response and recovery.
7. Continuous evaluation and prompt/model governance.

---

# Part XI — Reusable Instructions for Coding LLMs

## 33. Pre-build prompt

Use this before asking a coding LLM to build a new AI pipeline:

> Follow the Complete AI Pipelines & Agentic Systems Engineering Playbook.
>
> Do not start writing code immediately.
>
> First inspect the existing repository and understand the actual business problem. Identify workflow triggers, expected outcomes, data ownership, security boundaries, and existing infrastructure.
>
> Design the state machine before designing agents. Separate independent business workflows. Identify which operations require LLM reasoning and which must remain deterministic.
>
> Define every agent's single responsibility, allowed tools, forbidden operations, input/output schemas, prompt/model version, timeout, retry policy, and evaluation criteria.
>
> Decide explicitly whether Mastra is being used as an agent/tool runtime, an internal bounded workflow engine, or the primary business workflow orchestrator. Do not let two frameworks own the same lifecycle. Explain the trade-offs and prove required durability behavior.
>
> Design tenant isolation, evidence provenance, PII handling, idempotency, transactional outbox, retries, timeouts, cancellation, human approval, side-effect audit, recovery, and observability.
>
> Define database changes and API/frontend status changes. Include testing, AI evaluations, failure injection, cost limits, and production acceptance gates.
>
> Produce one dependency-ordered implementation plan. Clearly label verified facts, assumptions, recommendations, and open decisions. Do not invent infrastructure or APIs. Do not create unnecessary agents, queues, databases, or services.
>
> Do not allow an LLM to bypass backend authorization or directly perform privileged side effects.
>
> Wait for approval before implementation. During implementation, follow the approved design. If a constraint requires a change, document the impact and request a decision before deviating.

## 34. 60-second pre-build checklist

```text
[ ] What exact job is the system doing?
[ ] What triggers it and what is the successful outcome?
[ ] What are the pipeline stages and transitions?
[ ] Which stages depend on previous results?
[ ] Which independent tasks can run concurrently?
[ ] Is concurrency bounded?
[ ] Does this need one agent or multiple?
[ ] Which work is deterministic?
[ ] What are the input/output schemas?
[ ] Which tools can each agent use?
[ ] Which tools have side effects?
[ ] Where does each kind of state live?
[ ] Is Mastra an agent runtime or the durable orchestrator?
[ ] Is there exactly one owner of the outer workflow lifecycle?
[ ] What happens if a worker crashes?
[ ] What happens if an external side effect succeeds but times out?
[ ] Are retries bounded and operations idempotent?
[ ] Is human approval or clarification required?
[ ] Are tenant isolation and permissions enforced in code?
[ ] Are evidence and provenance preserved?
[ ] Are status, cost, latency and errors observable?
[ ] How will correctness be evaluated?
[ ] Have restart, duplicate, timeout and partial-failure cases been tested?
[ ] Is rollback/recovery documented?
```

---

# Appendix A — Quick reference: key terms

| Term | Meaning |
|---|---|
| Agent | LLM-driven component that reasons and selects permitted tools |
| Tool | Narrow capability exposed to an agent |
| Prompt | Instructions/context supplied to a model |
| Structured output | Model result constrained to a schema |
| Planner | Component that decomposes a goal into tasks |
| Supervisor | Coordinates specialist agents |
| Workflow | Explicit process graph/state lifecycle |
| Step | One unit in a workflow |
| Activity | Bounded operation executed by a worker |
| Worker | Process that executes queued/workflow work |
| Queue | Buffers and routes messages |
| Fan-out | Split work into independent tasks |
| Fan-in | Aggregate results from multiple tasks |
| RAG | Retrieval-augmented generation |
| Embedding | Vector representation used for semantic retrieval |
| Reranking | Reordering retrieved candidates for relevance |
| Idempotency | Repeating an operation does not duplicate its effect |
| Outbox | Transactional record used to publish events reliably |
| DLQ | Dead-letter queue for messages that cannot be processed |
| Lease | Time-limited ownership claim on work |
| Heartbeat | Periodic signal that a long-running worker is alive |
| Compensation | Business action that counteracts a completed step |
| Provenance | Trace of where evidence/data came from |
| Evaluation | Repeatable measurement of AI quality and safety |
| Human-in-the-loop | Human clarification, approval, rejection or override |

# Appendix B — Core philosophy

Reliable AI systems are not built by adding more agents or choosing a fashionable framework.

They are built by combining deterministic software, bounded LLM reasoning, explicit contracts, durable state, evidence, least-privilege tools, idempotent side effects, testing, and observability.

**Build the smallest agentic pipeline that solves the problem. Make its stages explicit, its data structured, its tools controlled, its failures recoverable, and its results verifiable.**


---

## Source consolidation note

This handbook consolidates the two supplied source playbooks:
- **AI Pipeline Engineering Playbook** — workflow-first design, deterministic-vs-agent decisions, agent contracts, data ownership, reliability, RAG, multi-agent patterns, security, testing, observability, deployment, and implementation checklist.
- **Agentic Systems Engineering Playbook** — sequential/concurrent/fan-out patterns, bounded concurrency, reflection loops, workflow/activity distinctions, human pause/resume, idempotency, tool permissions, memory/state separation, recovery, project skeleton, and quick-reference mental model.

The new material adds practical Mastra positioning, the distinction between agent orchestration and durable business workflow orchestration, a hybrid Mastra + NestJS + AWS Step Functions reference architecture, three-workflow support-system example, and a staged learning roadmap. Repeated ideas have been consolidated into one set of principles rather than copied as duplicate chapters.
