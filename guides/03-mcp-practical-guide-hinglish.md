# MCP (Model Context Protocol) — Practical Hinglish Learning Guide
**Protocol reference:** `2026-07-28`  
**Purpose:** MCP ko practically samajhna — architecture, client/server, tools/resources/prompts, transports, security, extensions, Tasks, MCP Apps, Registry aur implementation.

> **One-line definition:** MCP ek open standard hai jisse AI applications standard tareeke se external tools, data aur workflows se connect kar sakti hain. Isko AI world ka **USB-C** samjho.

---

## 1. MCP kyun bana?

Maan lo tumne ek AI assistant banaya. Usko GitHub, Slack, PostgreSQL, Google Drive, Jira aur internal APIs use karne hain.

MCP ke bina har AI application ko har service ke liye alag integration banana padta:
- Claude ke liye GitHub integration
- Cursor ke liye GitHub integration
- Apne custom agent ke liye GitHub integration
- Har app ke liye alag tool schema, auth aur connection logic

MCP ek common protocol deta hai. Ek MCP server banao; compatible MCP clients usse connect kar sakte hain.

**MCP kya solve karta hai?**
- Standard discovery: server kya provide karta hai?
- Standard tool calling: function kaise invoke hoga?
- Standard context sharing: data kaise milega?
- Standard transport: local process ya remote HTTP?
- Standard capability/version negotiation.

**MCP kya nahi karta?**
- Ye LLM ya agent framework nahi hai.
- Ye decide nahi karta ki model ko kaunsa tool call karna chahiye.
- Ye tumhara business workflow/orchestration engine nahi hai.
- Ye khud database, queue, auth provider ya deployment platform nahi hai.
- Ye security automatically guarantee nahi karta.

MCP context exchange ka protocol hai. AI application ka reasoning aur business logic host application/framework ke paas rehta hai.

---

## 2. Core architecture: Host, Client, Server

Teen roles samjho:

| Part | Meaning | Example |
|---|---|---|
| **MCP Host** | AI application jisme user kaam karta hai; multiple MCP connections manage karta hai | Claude Desktop, IDE, custom Wendy assistant |
| **MCP Client** | Host ke andar component jo ek MCP server se baat karta hai | Host ka GitHub-server connection |
| **MCP Server** | Program jo tools/resources/prompts expose karta hai | GitHub MCP server, Wendor MCP server |

**Important:** Ek host multiple servers connect kar sakta hai. Generally har server ke liye dedicated client connection hota hai.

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

Server local machine par bhi chal sakta hai aur remote infrastructure par bhi. Server ka matlab capability provide karne wala program hai, zaroori nahi ki wo alag physical server ho.

---

## 3. MCP ke do layers

### A. Data layer
Ye define karti hai ki messages ka format aur meaning kya hoga:
- JSON-RPC 2.0 messages
- Discovery and capability negotiation
- Tools, Resources, Prompts
- Client-side Elicitation
- Notifications, progress, cancellation, errors

### B. Transport layer
Ye define karti hai ki messages client aur server ke beech travel kaise karenge:
- Connection establish kaise hogi
- Message framing kaise hogi
- Authentication/secure communication kaise hogi

Same MCP data protocol different transports par use ho sakta hai.

---

## 4. JSON-RPC 2.0 — MCP ka message format

MCP communication JSON-RPC 2.0 use karti hai.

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
- `id`: request/response correlation ke liye.
- `method`: kya operation karna hai.
- `params`: operation ke inputs.

Server matching `id` ke saath response deta hai. Notifications mein request ID/response expectation nahi hoti.

**MCP 2026-07-28 note:** Requests ke `_meta` mein protocol version, client identity aur client capabilities carry hote hain. Server `server/discover` ke through supported protocol versions, server identity aur capabilities advertise kar sakta hai. Discovery useful hai, lekin optional hai; request metadata ke basis par server request process kar sakta hai.

---

## 5. MCP ke three core server primitives — sabse important

Ye MCP ka heart hai.

### 5.1 Tools — AI se action karwana

Tool ek executable function hai jise AI application/model user ke request ke basis par call kar sakti hai.

Examples:
- `search_tickets`
- `get_machine_status`
- `create_support_ticket`
- `refund_payment`
- `restart_kiosk`

Tool definition mein generally hota hai:
- `name`: unique tool name
- `title`: human-readable title
- `description`: kya karta hai aur kab use karna chahiye
- `inputSchema`: JSON Schema for arguments
- Optional output schema / annotations / metadata

Main methods:
- `tools/list` — available tools discover karo.
- `tools/call` — specific tool execute karo.

**Example:** Model ko lagta hai machine status dekhna hai → host tool call route karta hai → MCP server request validate karke backend service call karta hai → structured result return hota hai.

Tool execution ko arbitrary code/business action ki tarah treat karo. Read tool aur write/destructive tool ko same risk mat do.

### 5.2 Resources — AI ko context/data dena

Resources mostly passive data/context expose karte hain. Ye model ko information dete hain; khud action perform karna inka main purpose nahi.

Examples:
- `wendor://machines/VM-101`
- `wendor://tickets/T-123`
- `postgres://schema/tickets`
- Product documentation
- Configuration / logs / reports

Common methods:
- `resources/list`
- `resources/read`

Kuch servers resource templates bhi expose kar sakte hain, jisse parameterized resource URIs discover ki ja sakti hain.

**Easy difference:**
- Tool: "Machine restart karo."
- Resource: "Machine ka current status aur details ye hain."

### 5.3 Prompts — reusable instruction templates

Prompts pre-defined templates hain jo user/host ko standard workflow start karne mein help karte hain.

Examples:
- "Summarize this support ticket"
- "Investigate payment failure"
- "Generate incident report"
- "Review pull request"

Common methods:
- `prompts/list`
- `prompts/get`

Prompts khud agent framework nahi hain. Ye reusable prompt content/templates hain.

### Quick comparison

| Primitive | Simple meaning | Primary controller |
|---|---|---|
| Tools | Action/function | Model decides when to request it; host controls execution |
| Resources | Context/data | Application/host decides what context to use |
| Prompts | Reusable instructions | User/host selects and applies |

MCP server in teeno ko ek saath expose kar sakta hai. Example: DB server schema ko Resource, query ko Tool aur SQL-writing guidance ko Prompt bana sakta hai.

---

## 6. Client-side feature: Elicitation

Elicitation ka matlab: MCP server ko user se additional information/confirmation maangni hai.

Example:
User: "Dubai machine ka refund process karo."
Server ko amount ya confirmation missing hai. Wo client se structured input maang sakta hai.

Do modes:
1. **Form mode:** schema ke basis par client form show karta hai.
2. **URL mode:** user ko secure external URL par bheja jata hai; sensitive credential/OAuth entry ke liye useful.

Flow:
1. Client tool/request bhejta hai.
2. Server ko extra user input chahiye.
3. Server `input_required` result ke saath elicitation request deta hai.
4. Host user se input/confirmation leta hai.
5. Client original request ko responses ke saath continue/retry karta hai.

**Important:** Elicitation user confirmation UI ka protocol pattern hai. Ye apne aap backend RBAC, payment approval policy ya audit logging replace nahi karta.

---

## 7. Transport: STDIO vs Streamable HTTP

### STDIO
Local process communication ke liye.

```text
MCP Host
  |
  | stdin / stdout
  v
Local MCP Server Process
```

- Host server process launch karta hai.
- Messages standard input/output streams se exchange hote hain.
- Local tools, developer machines, filesystem access ke liye common.
- Network server ki zaroorat nahi.
- stdout ko protocol messages ke liye clean rakho; logs stderr par bhejo.

### Streamable HTTP
Remote/network MCP servers ke liye.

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
- Multiple clients remote server use kar sakte hain.
- Bearer tokens, API keys, custom headers jaise HTTP auth patterns support ho sakte hain; OAuth recommended.
- HTTPS use karo.

**Old tutorials warning:** Older MCP material mein HTTP+SSE transport ka naam mil sakta hai. Current architecture docs mein Streamable HTTP primary remote transport hai. New implementation ke liye current version ki SDK/docs follow karo.

---

## 8. Discovery, capabilities, versioning, notifications

MCP client ko server ke tools hardcode karne ki zaroorat nahi. Wo discover kar sakta hai.

Typical flow:
1. Server connect.
2. `server/discover` se supported versions, server identity, capabilities discover.
3. `tools/list`, `resources/list`, `prompts/list` se available primitives discover.
4. Model ko relevant tool definitions/context provide.
5. Model tool request kare to `tools/call`.
6. Server result return kare.

### Capability negotiation
Client aur server declare karte hain ki wo kaunse protocol features support karte hain. Optional feature tabhi use karo jab dono sides support advertise karein.

### Notifications
Server change notify kar sakta hai, jaise tool list update ho gayi. Client subscriptions ke through relevant updates listen kar sakta hai. Har client ko unsolicited notifications automatically milengi, aisa assume mat karo.

### Caching / pagination
Discovery/list responses cache hints de sakte hain (`ttlMs`, `cacheScope`) aur large lists cursors se paginate ho sakti hain. Cache ko permission boundary mat samjho; user/tenant ke hisaab se cache scope carefully handle karo.

---

## 9. MCP 2026-07-28 mein important changes / deprecations

Current version ki docs ke hisaab se:
- Per-request `_meta` protocol version, client identity aur capabilities carry karta hai.
- `server/discover` supported versions/capabilities/server identity discover karne ka standard method hai.
- Extensions official protocol ecosystem ka part hain aur capability negotiation ke through opt-in hoti hain.
- **Roots deprecated**: directory/file scope ko tool parameters, resource URIs ya server configuration ke through pass karo.
- **Sampling deprecated**: model completions ke liye direct LLM provider APIs integrate karo; MCP client se completion request karne ka core replacement defined nahi hai.
- **Protocol logging deprecated**: STDIO server logs stderr par; distributed tracing/telemetry ke liye OpenTelemetry use karo.

Purane tutorials padhte waqt protocol version check karna. Har tutorial ka flow current revision ke saath same nahi hoga.

---

## 10. Security — MCP ka sabse critical part

MCP tools data read kar sakte hain aur real-world actions trigger kar sakte hain. Isliye MCP server ko trusted hone ka automatic assumption mat banao.

### Core security rules
1. **Authentication:** Kaun connect kar raha hai?
2. **Authorization:** Is identity ko kaunsa resource/action allowed hai?
3. **User consent:** User ko samajh aaye ki kya data share/action execute ho raha hai.
4. **Least privilege:** Har tool ko minimum required permissions do.
5. **Input validation:** JSON Schema ke saath server-side business validation bhi.
6. **Tenant isolation:** Har DB/API query mein tenant/org scope enforce karo.
7. **Secrets:** Tokens/API keys logs, prompts, tool results ya plain config mein leak na hon.
8. **Audit:** Important reads/writes/actions ke actor, target, timestamp, outcome record karo.
9. **Rate limits/timeouts:** Abuse, runaway loops aur expensive calls control karo.
10. **Output hygiene:** Sensitive fields redact karo; untrusted external text ko instructions ki tarah blindly follow na karo.

### Tool design best practices
- One tool = one clearly defined job.
- `delete_everything` jaisa broad tool avoid karo.
- `get_ticket`, `add_internal_note`, `send_customer_reply` jaise narrow tools banao.
- Read-only tools aur side-effect tools alag rakho.
- Destructive/financial actions ke liye confirmation/approval gate rakho.
- Tool description accurate rakho; model ko capability overstate mat karo.
- Server-side permission check mandatory hai. Model ka kehna authorization nahi hai.
- Idempotency keys use karo jab retries duplicate side effects create kar sakti hain.

**Golden rule:** MCP protocol connectivity standardize karta hai; security policy tumhare application/server ko implement karni hoti hai.

---

## 11. MCP Extensions — core protocol ke upar optional features

Extension ka use tab hota hai jab core MCP ke beyond additional capability chahiye. Extensions **opt-in** hoti hain; client aur server dono ko support advertise/agree karna hota hai.

Identifier format:
`vendor-prefix/extension-name`

Official prefix: `io.modelcontextprotocol/...`  
Third-party prefix: apne owned domain ka reverse-DNS style, e.g. `com.example/...`.

### Extension lifecycle

| Stage | Meaning | Risk |
|---|---|---|
| Experimental | Prototype; change/remove ho sakta hai | High — production dependency mat banao bina pinning/review |
| Beta | Real usage/testing; breaking changes rare but possible | Medium — version and compatibility check |
| Stable | Defined protocol revision ke liye behavior fixed | Lower — still client/server support verify karo |

Extensions Experimental se start hoti hain, normally Beta se pass hoti hain, phir Stable ya Core promote ho sakti hain. SDK support optional hai; MCP SDK implement karta hai iska matlab ye nahi ki har extension supported hai.

### Official extensions listed in the supplied overview

| Extension | Stage in docs | Kya karta hai |
|---|---|---|
| OAuth Client Credentials | Stable | Machine-to-machine OAuth authentication |
| Enterprise-Managed Authorization | Stable | Enterprise centralized auth/control |
| MCP Apps | Stable | Chat ke andar interactive UI |
| MCP Tasks | Beta, destination Core | Long-running async operations |
| Skills over MCP | Beta | Server se agent skills/instructions discover/read |
| Server Cards | Beta | HTTP par server metadata discovery |
| Events | Beta | Upstream events ko polling/push/webhook se subscribe |
| Interceptors | Experimental | Operations ko intercept/validate/transform |
| Variants | Experimental | Server ke multiple variants expose |
| Tool Annotations | Experimental | Tool action metadata/trust signals |
| File Uploads | Experimental | Files out-of-band transfer |
| Filesystems | Experimental | Resources par richer file operations |

Status time ke saath change ho sakta hai. Production se pehle live extension page aur support matrix dobara check karo.

---

## 12. MCP Tasks — long-running work ke liye

Normal tool call short request/response ke liye ideal hai. Lekin CI job, bulk processing, deployment, approval ya long-running AI job minutes/hours le sakta hai.

MCP Tasks extension server ko final result immediately return karne ke bajay durable `taskId` dene deti hai.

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
- `tasks/get` — status/result read.
- `tasks/update` — requested input provide.
- `tasks/cancel` — cancellation request.

Cancellation cooperative hai; server ko cancellation request milne ka matlab ye nahi ki operation instantly stop ho gaya.

**Use cases:** human approvals, CI/CD, long-running data processing, batch jobs, external job systems, unreliable connections.

**Important:** Tasks extension workflow engine ka replacement automatically nahi hai. Ye MCP-level async task handle/status/input interaction standardize karti hai. Actual durable execution, retries, worker recovery aur business consistency server ko implement karni hoti hai.

---

## 13. MCP Apps — chat ke andar UI

MCP Apps interactive HTML-based UI ko MCP host/conversation ke andar render karne ka extension hai.

Examples:
- Interactive chart/dashboard
- Forms with validation
- Map/data explorer
- PDF/3D/media viewer
- Monitoring interface

How it works:
1. MCP tool apni metadata mein UI resource URI declare karta hai (`ui://...` pattern).
2. Host UI resource fetch karta hai.
3. Host usse sandboxed iframe mein render karta hai.
4. UI aur host JSON-RPC-style messaging se communicate karte hain.
5. UI MCP tools call kar sakta hai, host ke through consent/capability rules ke under.

Advantages:
- User conversation se bahar nahi jata.
- Context aur UI ek jagah.
- Existing host capabilities reuse ho sakti hain.
- Sandboxed iframe isolation.

Agar rich interaction ki zaroorat nahi, normal web app simpler ho sakti hai. Host support and extension capability check karna mandatory hai.

---

## 14. Skills over MCP

Skills over MCP extension server par available Agent Skills/instructions discover aur read karne ka pattern deta hai.

Simple distinction:
- **Tool** batata hai action kya execute karna hai.
- **Resource** data/context deta hai.
- **Prompt** reusable prompt template deta hai.
- **Skill** agent ko ek task/area ka reusable procedure, instructions aur supporting files provide kar sakti hai.

Example: Wendor server `payment-investigation` skill expose kare jisme:
- Investigation steps
- Required evidence
- Payment status definitions
- Relevant supporting docs

Client skill discover/read kar sakta hai aur apne agent runtime mein apply kar sakta hai. Ye extension Beta hai; implementation support verify karo.

---

## 15. MCP Registry — servers ka metadata discovery/catalog

MCP Registry ko npm registry ke saath confuse mat karna.

- **MCP Registry:** MCP servers ka metadata store/discover karne ka centralized catalog.
- **npm/PyPI/Docker Hub:** actual package/code/binary host karte hain.
- **MCP Marketplace/Aggregator:** registry metadata consume karke curated listings, ratings, search UX provide kar sakta hai.

Registry `server.json` type metadata rakhti hai, jaise:
- Unique server name/namespace (reverse DNS style)
- Package name ya remote server URL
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
- Official registry page currently **Preview** batati hai; breaking changes/data resets possible.
- Namespace ownership DNS/GitHub verification se establish hoti hai.
- Registry primarily metadata host karti hai, server code ko fully security-audit nahi karti.
- Package registries aur downstream aggregators apni scanning/curation kar sakte hain.
- Public registry private/internal-only servers ke liye nahi hai. Private organization apna private registry/marketplace operate kar sakti hai.
- Registry mainly downstream aggregators ke liye hai; host apps generally aggregator APIs consume karte hain.
- Official registry code self-hosting ke liye designed nahi hai.

**Registry listing = trust/safety guarantee nahi.** Server ka source, maintainer, permissions, dependencies, release, auth aur network behavior independently review karo.

---

## 16. MCP vs REST API vs Function Calling vs Agent Framework

| Concept | Main job |
|---|---|
| REST API | Application/service endpoints expose karna |
| LLM Function Calling | Model ko structured function-call request generate karne dena |
| MCP | AI apps aur external tools/context ke beech standard client-server protocol |
| LangChain / LangGraph / Mastra | LLM/agent execution, reasoning, tools aur workflows build karna |
| Step Functions / Temporal | Durable business workflow orchestration |

MCP server internally REST API call kar sakta hai. MCP tool call ke andar tumhara NestJS service/REST API execute ho sakta hai.

**MCP vs function calling:** Function calling model-provider/application interface ho sakta hai. MCP standardized external server discovery + communication + capability protocol deta hai. Host MCP tools ko model ke function/tool format mein adapt kar sakta hai.

**MCP vs LangGraph/Mastra:** Dono competing products nahi. LangGraph/Mastra agent runtime mein MCP client use karke external MCP servers ke tools access kar sakte hain. Tum apna MCP server bhi expose kar sakte ho.

---

## 17. Wendy ke context mein MCP ka practical use

Wendy ke liye ek **Wendor MCP Server** banaya ja sakta hai, jo existing NestJS business services ko controlled tools/resources ke roop mein expose kare.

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
- `restart_machine` (agar authorized and supported)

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

MCP server ko direct unrestricted database access mat do. Existing NestJS service layer reuse karo, jahan tenant checks, permissions, validation aur audit already implement ho sakte hain.

**Important design:** MCP server sirf integration surface hai. Ticket Analysis, Human Approval/Action aur Learning jaise Wendy business workflows ka durable owner alag hi reh sakta hai (e.g. Step Functions). MCP tool `start_ticket_analysis` request kar sakta hai, aur long-running result ko Tasks extension ke through surface kar sakta hai — provided client/server dono Tasks support karte hon.

---

## 18. Build karne ka practical checklist

### MCP server banate waqt
- Official SDK choose karo (TypeScript/Python etc.).
- STDIO vs Streamable HTTP decide karo.
- Server identity/version define karo.
- Tools/resources/prompts ko narrow and well-described rakho.
- Input/output JSON Schema define karo.
- Errors meaningful aur safe rakho; secrets/stack traces expose mat karo.
- AuthN/AuthZ, tenant isolation and user consent implement karo.
- Rate limits, timeouts, cancellation and audit add karo.
- Tool list change ho sakti hai to notifications/caching behavior handle karo.
- Extensions use kar rahe ho to both-side capability negotiation check karo.
- Automated integration/conformance tests likho.
- MCP Inspector jaise development tool se inspect/test karo.

### MCP client/host banate waqt
- Server config and trust policy manage karo.
- Server identity and capability discover karo.
- Tool schemas validate/consume karo.
- Model ko sirf relevant tools expose karo; huge tool list avoid/progressive discovery use karo.
- Risky action se pehle user confirmation.
- Server disconnect, timeout, cancellation, malformed result handle karo.
- Tool outputs ko untrusted input samjho.
- Per-user/per-tenant access control maintain karo.

### Production readiness
- Least privilege credentials.
- HTTPS for remote transport.
- OAuth/token expiry/rotation.
- Secrets manager.
- Audit logs and OpenTelemetry.
- Dependency/package pinning and vulnerability scanning.
- Tool execution idempotency for side effects.
- Explicit approval for financial/destructive operations.
- Registry metadata ko code-security proof na samjho.
- Experimental/Beta extensions ko carefully version-pin karo.

---

## 19. Learning order — kis sequence mein padho?

1. **Host / Client / Server** — roles crystal clear karo.
2. **Tools / Resources / Prompts** — core primitives samjho.
3. **JSON-RPC + discovery + capabilities** — protocol ka request-response flow.
4. **STDIO vs Streamable HTTP** — local vs remote deployment.
5. **Elicitation + security** — user input, consent, auth, permissions.
6. **Extensions lifecycle** — Experimental/Beta/Stable.
7. **Tasks + MCP Apps + Skills** — advanced capabilities.
8. **Registry** — discover/publish servers and ecosystem.
9. **Build a small TypeScript MCP server** — calculator ya read-only ticket search.
10. **Connect it to an MCP host** — tool discovery and call test.
11. **Add auth, tenant isolation, audit, then write actions** — production discipline.

---

## 20. Final mental model — yaad rakhna

- **MCP = Standard connector/protocol.**
- **Host = AI application.**
- **Client = Host ka server connection component.**
- **Server = Capabilities expose karne wala program.**
- **Tool = Action.**
- **Resource = Context/data.**
- **Prompt = Reusable instruction template.**
- **Elicitation = Server user se input/confirmation maangta hai.**
- **STDIO = Local process transport.**
- **Streamable HTTP = Remote transport.**
- **Extension = Optional extra capability.**
- **Tasks = Long-running MCP operation ka durable handle/status flow.**
- **MCP Apps = Conversation ke andar interactive UI.**
- **Registry = Server metadata catalog, actual code/package registry nahi.**

Agar ye concepts clear hain, tum MCP docs ka major architecture samajh chuke ho. Baaki specification mostly exact JSON schemas, method names, error semantics, negotiation rules aur implementation requirements detail karti hai.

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

**Note:** MCP ecosystem rapidly evolve karta hai. Especially Beta/Experimental extensions, Registry preview status aur SDK support ko implementation ke time official docs se re-check karna.
