# MCP (Model Context Protocol) — Practical Learning Guide
**Protocol reference:** `2026-07-28`  
**Purpose:** Understand MCP in practical terms — architecture, client/server, tools/resources/prompts, transports, security, extensions, Tasks, MCP Apps, the Registry and implementation.

> **One-line definition:** MCP is an open standard that lets AI applications connect to external tools, data and workflows in a standard way. Think of it as the **USB-C** of the AI world.

---

## 1. Why does MCP exist?

Suppose you have built an AI assistant. It needs to use GitHub, Slack, PostgreSQL, Google Drive, Jira and internal APIs.

Without MCP, every AI application would need a separate integration for every service:
- A GitHub integration for Claude
- A GitHub integration for Cursor
- A GitHub integration for your own custom agent
- A separate tool schema, auth and connection logic for every app

MCP provides one common protocol. Build one MCP server, and any compatible MCP client can connect to it.

**What does MCP solve?**
- Standard discovery: what does the server provide?
- Standard tool calling: how is a function invoked?
- Standard context sharing: how is data obtained?
- Standard transport: local process or remote HTTP?
- Standard capability/version negotiation.

**What does MCP not do?**
- It is not an LLM or an agent framework.
- It does not decide which tool the model should call.
- It is not your business workflow/orchestration engine.
- It is not itself a database, queue, auth provider or deployment platform.
- It does not automatically guarantee security.

MCP is a protocol for exchanging context. The AI application's reasoning and business logic stay with the host application/framework.

---

## 2. Core architecture: Host, Client, Server

There are three roles:

| Part | Meaning | Example |
|---|---|---|
| **MCP Host** | The AI application the user works in; it manages multiple MCP connections | Claude Desktop, an IDE, a custom Wendy assistant |
| **MCP Client** | The component inside the host that talks to one MCP server | The host's connection to the GitHub server |
| **MCP Server** | A program that exposes tools/resources/prompts | GitHub MCP server, Wendor MCP server |

**Important:** One host can connect to multiple servers. Generally there is a dedicated client connection for each server.

### Simple diagram

```text
User
  |
  v
MCP Host (AI app / IDE / Wendy UI)
  |
  +---- MCP Client A ----> GitHub MCP Server ----> GitHub API
  |
  +---- MCP Client B ----> Database MCP Server --> PostgreSQL
  |
  +---- MCP Client C ----> Wendor MCP Server ----> NestJS services / DB
```

A server can run on the local machine or on remote infrastructure. "Server" means a program that provides capabilities; it does not have to be a separate physical server.

---

## 3. The two layers of MCP

### A. Data layer
This defines the format and meaning of messages:
- JSON-RPC 2.0 messages
- Discovery and capability negotiation
- Tools, Resources, Prompts
- Client-side Elicitation
- Notifications, progress, cancellation, errors

### B. Transport layer
This defines how messages travel between client and server:
- How the connection is established
- How messages are framed
- How authentication/secure communication works

The same MCP data protocol can be used over different transports.

---

## 4. JSON-RPC 2.0 — MCP's message format

MCP communication uses JSON-RPC 2.0.

Simplified request:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "get_machine_status",
    "arguments": { "machineId": "VM-101" }
  }
}
```

- `jsonrpc`: protocol format version.
- `id`: correlates a request with its response.
- `method`: which operation to perform.
- `params`: the operation's inputs.

The server replies with a response carrying the matching `id`. Notifications have no request ID and expect no response.

**MCP 2026-07-28 note:** The `_meta` field of requests carries the protocol version, client identity and client capabilities. A server can advertise its supported protocol versions, server identity and capabilities through `server/discover`. Discovery is useful but optional; the server can process a request based on the request metadata alone.

---

## 5. The three core server primitives — the most important part

This is the heart of MCP.

### 5.1 Tools — letting the AI take action

A tool is an executable function that the AI application/model can call based on the user's request.

Examples:
- `search_tickets`
- `get_machine_status`
- `create_support_ticket`
- `refund_payment`
- `restart_kiosk`

A tool definition generally contains:
- `name`: unique tool name
- `title`: human-readable title
- `description`: what it does and when to use it
- `inputSchema`: JSON Schema for arguments
- Optional output schema / annotations / metadata

Main methods:
- `tools/list` — discover the available tools.
- `tools/call` — execute a specific tool.

**Example:** The model decides it needs the machine status → the host routes the tool call → the MCP server validates the request and calls the backend service → a structured result is returned.

Treat tool execution like arbitrary code or a business action. Do not assign the same risk to a read tool and a write/destructive tool.

### 5.2 Resources — giving the AI context/data

Resources expose mostly passive data/context. They give the model information; performing actions is not their main purpose.

Examples:
- `wendor://machines/VM-101`
- `wendor://tickets/T-123`
- `postgres://schema/tickets`
- Product documentation
- Configuration / logs / reports

Common methods:
- `resources/list`
- `resources/read`

Some servers also expose resource templates, which let clients discover parameterized resource URIs.

**The easy difference:**
- Tool: "Restart the machine."
- Resource: "Here are the machine's current status and details."

### 5.3 Prompts — reusable instruction templates

Prompts are pre-defined templates that help the user/host start a standard workflow.

Examples:
- "Summarize this support ticket"
- "Investigate payment failure"
- "Generate incident report"
- "Review pull request"

Common methods:
- `prompts/list`
- `prompts/get`

Prompts are not an agent framework. They are reusable prompt content/templates.

### Quick comparison

| Primitive | Simple meaning | Primary controller |
|---|---|---|
| Tools | Action/function | Model decides when to request it; host controls execution |
| Resources | Context/data | Application/host decides what context to use |
| Prompts | Reusable instructions | User/host selects and applies |

An MCP server can expose all three together. Example: a database server can offer the schema as a Resource, querying as a Tool and SQL-writing guidance as a Prompt.

---

## 6. Client-side feature: Elicitation

Elicitation means the MCP server needs to ask the user for additional information or confirmation.

Example:
User: "Process the refund for the Dubai machine."
The server is missing the amount or a confirmation. It can ask the client for structured input.

Two modes:
1. **Form mode:** the client shows a form based on a schema.
2. **URL mode:** the user is sent to a secure external URL; useful for entering sensitive credentials or OAuth.

Flow:
1. The client sends a tool call/request.
2. The server needs extra user input.
3. The server returns an `input_required` result with an elicitation request.
4. The host collects the input/confirmation from the user.
5. The client continues/retries the original request with the responses.

**Important:** Elicitation is a protocol pattern for user-confirmation UI. It does not by itself replace backend RBAC, payment approval policy or audit logging.

---

## 7. Transport: STDIO vs Streamable HTTP

### STDIO
For local process communication.

```text
MCP Host
  |
  | stdin / stdout
  v
Local MCP Server Process
```

- The host launches the server process.
- Messages are exchanged over the standard input/output streams.
- Common for local tools, developer machines and filesystem access.
- No network server is needed.
- Keep stdout clean for protocol messages; send logs to stderr.

### Streamable HTTP
For remote/network MCP servers.

```text
MCP Host / Client
       |
       | HTTPS + JSON-RPC
       v
Remote MCP Server
       |
       v
Internal APIs / DB / Services
```

- HTTP POST request/response.
- Optional Server-Sent Events (SSE) for streaming.
- Multiple clients can use one remote server.
- HTTP auth patterns such as bearer tokens, API keys and custom headers can be supported; OAuth is recommended.
- Use HTTPS.

**Warning about old tutorials:** Older MCP material may refer to an "HTTP+SSE" transport. In the current architecture docs, Streamable HTTP is the primary remote transport. For a new implementation, follow the SDK/docs of the current version.

---

## 8. Discovery, capabilities, versioning, notifications

An MCP client does not need to hardcode a server's tools. It can discover them.

Typical flow:
1. Connect to the server.
2. Discover supported versions, server identity and capabilities via `server/discover`.
3. Discover the available primitives via `tools/list`, `resources/list`, `prompts/list`.
4. Provide the relevant tool definitions/context to the model.
5. When the model requests a tool, send `tools/call`.
6. The server returns the result.

### Capability negotiation
Client and server each declare which protocol features they support. Use an optional feature only when both sides advertise support for it.

### Notifications
A server can notify clients of changes, for example that the tool list has been updated. A client can listen for relevant updates through subscriptions. Do not assume every client automatically receives unsolicited notifications.

### Caching / pagination
Discovery/list responses can carry cache hints (`ttlMs`, `cacheScope`), and large lists can be paginated with cursors. Do not treat a cache as a permission boundary; handle cache scope carefully per user/tenant.

---

## 9. Important changes / deprecations in MCP 2026-07-28

According to the current version's docs:
- Per-request `_meta` carries the protocol version, client identity and capabilities.
- `server/discover` is the standard method for discovering supported versions, capabilities and server identity.
- Extensions are part of the official protocol ecosystem and are opt-in through capability negotiation.
- **Roots deprecated**: pass directory/file scope through tool parameters, resource URIs or server configuration.
- **Sampling deprecated**: integrate LLM provider APIs directly for model completions; no core replacement is defined for requesting completions from the MCP client.
- **Protocol logging deprecated**: STDIO server logs go to stderr; use OpenTelemetry for distributed tracing/telemetry.

When reading older tutorials, check the protocol version. Not every tutorial's flow matches the current revision.

---

## 10. Security — the most critical part of MCP

MCP tools can read data and trigger real-world actions. So never assume by default that an MCP server is trusted.

### Core security rules
1. **Authentication:** Who is connecting?
2. **Authorization:** Which resources/actions is this identity allowed?
3. **User consent:** The user must understand what data is being shared and what action is being executed.
4. **Least privilege:** Give each tool the minimum permissions it needs.
5. **Input validation:** JSON Schema plus server-side business validation.
6. **Tenant isolation:** Enforce tenant/org scope in every DB/API query.
7. **Secrets:** Tokens/API keys must not leak into logs, prompts, tool results or plain config.
8. **Audit:** Record the actor, target, timestamp and outcome of important reads/writes/actions.
9. **Rate limits/timeouts:** Control abuse, runaway loops and expensive calls.
10. **Output hygiene:** Redact sensitive fields; never blindly follow untrusted external text as instructions.

### Tool design best practices
- One tool = one clearly defined job.
- Avoid broad tools like `delete_everything`.
- Build narrow tools like `get_ticket`, `add_internal_note`, `send_customer_reply`.
- Keep read-only tools separate from tools with side effects.
- Put a confirmation/approval gate in front of destructive/financial actions.
- Keep tool descriptions accurate; do not overstate a capability to the model.
- A server-side permission check is mandatory. The model saying so is not authorization.
- Use idempotency keys wherever retries could create duplicate side effects.

**Golden rule:** The MCP protocol standardizes connectivity; the security policy is something your application/server must implement.

---

## 11. MCP Extensions — optional features on top of the core protocol

Extensions are used when you need a capability beyond core MCP. Extensions are **opt-in**; both client and server must advertise/agree on support.

Identifier format:
`vendor-prefix/extension-name`

Official prefix: `io.modelcontextprotocol/...`  
Third-party prefix: reverse-DNS style from a domain you own, e.g. `com.example/...`.

### Extension lifecycle

| Stage | Meaning | Risk |
|---|---|---|
| Experimental | Prototype; may change or be removed | High — do not make it a production dependency without pinning/review |
| Beta | Real usage/testing; breaking changes rare but possible | Medium — check version and compatibility |
| Stable | Behavior fixed for a defined protocol revision | Lower — still verify client/server support |

Extensions start as Experimental, normally pass through Beta, and can then be promoted to Stable or to Core. SDK support is optional; an SDK implementing MCP does not mean it supports every extension.

### Official extensions listed in the supplied overview

| Extension | Stage in docs | What it does |
|---|---|---|
| OAuth Client Credentials | Stable | Machine-to-machine OAuth authentication |
| Enterprise-Managed Authorization | Stable | Centralized enterprise auth/control |
| MCP Apps | Stable | Interactive UI inside the chat |
| MCP Tasks | Beta, destination Core | Long-running async operations |
| Skills over MCP | Beta | Discover/read agent skills/instructions from a server |
| Server Cards | Beta | Server metadata discovery over HTTP |
| Events | Beta | Subscribe to upstream events via polling/push/webhook |
| Interceptors | Experimental | Intercept/validate/transform operations |
| Variants | Experimental | Expose multiple variants of a server |
| Tool Annotations | Experimental | Tool action metadata/trust signals |
| File Uploads | Experimental | Out-of-band file transfer |
| Filesystems | Experimental | Richer file operations on resources |

Status can change over time. Re-check the live extension page and support matrix before going to production.

---

## 12. MCP Tasks — for long-running work

A normal tool call is ideal for a short request/response. But a CI job, bulk processing, a deployment, an approval or a long-running AI job can take minutes or hours.

The MCP Tasks extension lets a server return a durable `taskId` instead of returning the final result immediately.

### Lifecycle
```text
Client calls tool
      |
      v
Server creates durable task
      |
      v
Returns taskId + status
      |
      v
Client polls tasks/get
      |
      +---- working
      |
      +---- input_required --> user input --> tasks/update
      |
      +---- completed --> final result
      |
      +---- failed / cancelled
```

Statuses:
- `working`
- `input_required`
- `completed`
- `failed`
- `cancelled`

Methods include:
- `tasks/get` — read status/result.
- `tasks/update` — provide the requested input.
- `tasks/cancel` — request cancellation.

Cancellation is cooperative; the server receiving a cancellation request does not mean the operation stopped instantly.

**Use cases:** human approvals, CI/CD, long-running data processing, batch jobs, external job systems, unreliable connections.

**Important:** The Tasks extension is not automatically a replacement for a workflow engine. It standardizes the MCP-level async task handle, status and input interaction. The actual durable execution, retries, worker recovery and business consistency must be implemented by the server.

---

## 13. MCP Apps — UI inside the chat

MCP Apps is an extension for rendering interactive HTML-based UI inside the MCP host/conversation.

Examples:
- Interactive chart/dashboard
- Forms with validation
- Map/data explorer
- PDF/3D/media viewer
- Monitoring interface

How it works:
1. An MCP tool declares a UI resource URI in its metadata (`ui://...` pattern).
2. The host fetches the UI resource.
3. The host renders it in a sandboxed iframe.
4. The UI and host communicate using JSON-RPC-style messaging.
5. The UI can call MCP tools through the host, under its consent/capability rules.

Advantages:
- The user does not leave the conversation.
- Context and UI live in one place.
- Existing host capabilities can be reused.
- Sandboxed iframe isolation.

If you do not need rich interaction, a normal web app may be simpler. Checking host support and the extension capability is mandatory.

---

## 14. Skills over MCP

The Skills over MCP extension provides a pattern for discovering and reading the Agent Skills/instructions available on a server.

Simple distinction:
- A **Tool** says which action to execute.
- A **Resource** provides data/context.
- A **Prompt** provides a reusable prompt template.
- A **Skill** can give an agent a reusable procedure, instructions and supporting files for a task or area.

Example: a Wendor server exposes a `payment-investigation` skill containing:
- Investigation steps
- Required evidence
- Payment status definitions
- Relevant supporting docs

A client can discover/read the skill and apply it in its own agent runtime. This extension is Beta; verify implementation support.

---

## 15. MCP Registry — a metadata discovery catalog for servers

Do not confuse the MCP Registry with the npm registry.

- **MCP Registry:** a centralized catalog for storing/discovering metadata about MCP servers.
- **npm/PyPI/Docker Hub:** host the actual package/code/binary.
- **MCP Marketplace/Aggregator:** can consume registry metadata to provide curated listings, ratings and search UX.

The Registry holds `server.json`-style metadata, such as:
- Unique server name/namespace (reverse DNS style)
- Package name or remote server URL
- Install/run instructions
- Command-line arguments and environment variables
- Description and capabilities

### Registry ecosystem

```text
MCP Server Developer
        |
        | publish metadata
        v
Official MCP Registry
        |
        | REST API / metadata
        v
Marketplace / Aggregator
        |
        v
MCP Host / Developer discovers server

Actual server code/package:
npm / PyPI / Docker / publicly accessible remote endpoint
```

Important points:
- The official registry page currently describes it as a **Preview**; breaking changes/data resets are possible.
- Namespace ownership is established through DNS/GitHub verification.
- The Registry primarily hosts metadata; it does not fully security-audit server code.
- Package registries and downstream aggregators may do their own scanning/curation.
- The public registry is not for private/internal-only servers. A private organization can operate its own private registry/marketplace.
- The Registry is mainly intended for downstream aggregators; host apps generally consume aggregator APIs.
- The official registry code is not designed for self-hosting.

**A registry listing is not a trust/safety guarantee.** Independently review the server's source, maintainer, permissions, dependencies, releases, auth and network behavior.

---

## 16. MCP vs REST API vs Function Calling vs Agent Framework

| Concept | Main job |
|---|---|
| REST API | Expose application/service endpoints |
| LLM Function Calling | Let the model generate a structured function-call request |
| MCP | A standard client-server protocol between AI apps and external tools/context |
| LangChain / LangGraph / Mastra | Build LLM/agent execution, reasoning, tools and workflows |
| Step Functions / Temporal | Durable business workflow orchestration |

An MCP server can call a REST API internally. Inside an MCP tool call, your NestJS service/REST API can be what actually executes.

**MCP vs function calling:** Function calling can be the interface between a model provider and an application. MCP provides a standardized protocol for external server discovery, communication and capabilities. A host can adapt MCP tools into the model's function/tool format.

**MCP vs LangGraph/Mastra:** They are not competing products. A LangGraph/Mastra agent runtime can use an MCP client to access the tools of external MCP servers. You can also expose your own MCP server.

---

## 17. Practical use of MCP in the context of Wendy

For Wendy, a **Wendor MCP Server** could be built that exposes the existing NestJS business services as controlled tools/resources.

### Example tools
Read-only:
- `search_tickets`
- `get_ticket_details`
- `get_machine_status`
- `get_machine_heartbeat_history`
- `get_payment_attempt`
- `search_knowledge_base`

Write/action:
- `add_internal_ticket_note`
- `draft_customer_reply`
- `send_customer_reply`
- `create_refund_request`
- `restart_machine` (if authorized and supported)

### Example resources
- `wendor://tickets/{ticketId}`
- `wendor://machines/{machineId}/status`
- `wendor://payments/{paymentId}`
- `wendor://knowledge/{documentId}`

### Example prompts / skills
- `investigate_payment_failure`
- `diagnose_machine_offline`
- `prepare_customer_safe_reply`

### Recommended architecture

```text
Claude / Cursor / Wendy AI Host
            |
         MCP Client
            |
            v
     Wendor MCP Server
       (NestJS module/service)
            |
      Auth + Tenant Scope
            |
      Tool-level RBAC
            |
     Existing Domain Services
       /       |        \
  Tickets   Payments   Machines
       \       |        /
          PostgreSQL
```

Do not give the MCP server direct, unrestricted database access. Reuse the existing NestJS service layer, where tenant checks, permissions, validation and audit may already be implemented.

**Important design point:** The MCP server is only an integration surface. The durable owner of Wendy business workflows such as Ticket Analysis, Human Approval/Action and Learning can stay separate (e.g. Step Functions). An MCP tool can request `start_ticket_analysis` and surface the long-running result through the Tasks extension — provided both client and server support Tasks.

---

## 18. Practical build checklist

### When building an MCP server
- Choose an official SDK (TypeScript, Python, etc.).
- Decide between STDIO and Streamable HTTP.
- Define the server identity/version.
- Keep tools/resources/prompts narrow and well described.
- Define input/output JSON Schemas.
- Keep errors meaningful and safe; do not expose secrets or stack traces.
- Implement AuthN/AuthZ, tenant isolation and user consent.
- Add rate limits, timeouts, cancellation and audit.
- If the tool list can change, handle notifications/caching behavior.
- If you use extensions, check capability negotiation on both sides.
- Write automated integration/conformance tests.
- Inspect/test with a development tool such as MCP Inspector.

### When building an MCP client/host
- Manage server configuration and trust policy.
- Discover server identity and capabilities.
- Validate/consume tool schemas.
- Expose only relevant tools to the model; avoid huge tool lists or use progressive discovery.
- Ask for user confirmation before a risky action.
- Handle server disconnects, timeouts, cancellation and malformed results.
- Treat tool outputs as untrusted input.
- Maintain per-user/per-tenant access control.

### Production readiness
- Least-privilege credentials.
- HTTPS for remote transport.
- OAuth/token expiry/rotation.
- A secrets manager.
- Audit logs and OpenTelemetry.
- Dependency/package pinning and vulnerability scanning.
- Idempotent tool execution for side effects.
- Explicit approval for financial/destructive operations.
- Do not treat registry metadata as proof of code security.
- Carefully version-pin Experimental/Beta extensions.

---

## 19. Learning order — what to read in which sequence

1. **Host / Client / Server** — get the roles crystal clear.
2. **Tools / Resources / Prompts** — understand the core primitives.
3. **JSON-RPC + discovery + capabilities** — the protocol's request-response flow.
4. **STDIO vs Streamable HTTP** — local vs remote deployment.
5. **Elicitation + security** — user input, consent, auth, permissions.
6. **Extensions lifecycle** — Experimental/Beta/Stable.
7. **Tasks + MCP Apps + Skills** — advanced capabilities.
8. **Registry** — discovering/publishing servers and the ecosystem.
9. **Build a small TypeScript MCP server** — a calculator or a read-only ticket search.
10. **Connect it to an MCP host** — test tool discovery and calls.
11. **Add auth, tenant isolation, audit, then write actions** — production discipline.

---

## 20. Final mental model — what to remember

- **MCP = a standard connector/protocol.**
- **Host = the AI application.**
- **Client = the host's connection component for one server.**
- **Server = a program that exposes capabilities.**
- **Tool = action.**
- **Resource = context/data.**
- **Prompt = reusable instruction template.**
- **Elicitation = the server asks the user for input/confirmation.**
- **STDIO = local process transport.**
- **Streamable HTTP = remote transport.**
- **Extension = optional extra capability.**
- **Tasks = a durable handle/status flow for a long-running MCP operation.**
- **MCP Apps = interactive UI inside the conversation.**
- **Registry = a server metadata catalog, not the actual code/package registry.**

If these concepts are clear, you understand the major architecture of the MCP docs. The rest of the specification mostly details exact JSON schemas, method names, error semantics, negotiation rules and implementation requirements.

---

## Official references

- [Getting started — What is MCP?](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
- [Specification — 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [Understanding MCP servers](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)
- [Understanding MCP clients](https://modelcontextprotocol.io/docs/2026-07-28/learn/client-concepts)
- [Extensions overview](https://modelcontextprotocol.io/extensions/overview)
- [MCP Tasks](https://modelcontextprotocol.io/extensions/tasks/overview)
- [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)
- [MCP Registry](https://modelcontextprotocol.io/registry/about)

**Note:** The MCP ecosystem evolves rapidly. Re-check the official docs at implementation time, especially for Beta/Experimental extensions, the Registry's preview status and SDK support.
