---

# Product Requirements Document: mother

**Version:** 2.0.0
**Date:** March 2026
**Status:** Draft
**Domain:** Executable Architecture for All Software

---

## 1. Executive Summary

**mother** is executable architecture. It is a single, zero-dependency compiled binary and a purpose-built DSL (`.mother` files) that makes the shape of any software system — web apps, CLIs, APIs, data pipelines, AI agent platforms — machine-readable, AI-feedable, and CI-enforceable.

It serves three purposes:

1. **The Lens (Context Engine):** Deterministically extracts system topology via Tree-sitter, producing "perfect context" payloads for AI agents.
2. **The Enforcer (Validator):** Verifies that leaf node implementations fulfill the contracts defined in the DSL. Fails CI if breached.
3. **The Runtime (Router):** Evaluates `.mother` files and binds them to a NATS message bus, routing commands, queries, and events between leaf nodes.

**Core Thesis:** Human architects define the shape and flow of the system in `.mother` files. AI agents write the leaf node implementations. mother ensures they stay in sync — deterministically, not on the honor system.

**Tagline:** *Executable Architecture.*

---

## 2. The Problem

Modern software has an architecture problem:

- **Architecture lives in diagrams.** Miro boards, Confluence pages, README files. They drift from reality within days.
- **AI agents lack structural context.** They see files, not topology. They hallucinate boundaries, invent message flows, and break contracts.
- **Leaf node compliance is honor-system.** Nothing verifies that an implementation actually fulfills the contract the architect intended.
- **Cross-cutting concerns are invisible.** Auth, logging, tracing, rate limiting — the things that make production systems work — live in middleware nobody can see or reason about.
- **State ownership is implicit.** Which service owns which data? Who reads it? Who writes it? The answer lives in tribal knowledge, not in the architecture.

The gap: architecture exists in documents, implementation exists in code, and nothing binds them together.

---

## 3. The Solution

mother makes architecture executable through a purpose-built DSL:

```
.mother files (14 keywords, pure topology)
       |
       | parsed by
       v
mother binary (Go, embeds Tree-sitter + NATS + SQLite)
       |
       |--- mother map      → topology JSON (feeds AI agents, docs, deploys)
       |--- mother run      → NATS router (binds subjects to leaf processes)
       |--- mother spawn    → scaffolds leaf node from contract
       |--- mother validate → verifies leaf fulfills contract
       |
       v
leaf nodes (any language, communicate via NATS or in-process)
```

The `.mother` file is the single source of truth. Documentation, dependency graphs, API schemas, deployment manifests, and AI context all derive mechanically from the topology.

---

## 4. The Mother Language

A purpose-built DSL. Not TypeScript, not YAML, not a general-purpose language. Fourteen keywords. Five block types. Parseable by a trivial Tree-sitter grammar.

### 4.1. Design Principle

**If it changes the topology — what talks to what, what reads/writes what — it's in the DSL. If it changes behavior within a node, it's leaf logic.**

The DSL expresses *structure*. Leaves express *behavior*. They never mix.

### 4.2. The Five Primitives

| Primitive | Purpose | Analogy |
|-----------|---------|---------|
| `boundary` | Service/aggregate boundary | The walls |
| `state` | Persistent data owned by a boundary | The memory |
| `command` | Fire-and-forget mutation (pub/sub) | "Do this" |
| `query` | Synchronous request/reply (read) | "Tell me this" |
| `gate` | Reusable middleware pipeline | The guards at the door |
| `event` | Notification edge between boundaries | The wiring |

### 4.3. Grammar

```
boundary  <string> { ... }
state     <string> { ... }
command   <string> { ... }
query     <string> { ... }
gate      <string> { ... }
event     <string> -> <string>

gates     [<string>, ...]
intent    <string>
input     <identifier>
output    <identifier>
schema    <identifier>
reads     <string>
writes    <string>
leaf      <identifier> <string>
```

### 4.4. Example: SaaS Web Application

```
# --- Gates: reusable middleware ---

gate "auth.required" {
  intent "Validate session, reject if invalid"
  input  SessionToken
  output AuthContext
  reads  "auth.sessions"
  leaf   typescript "src/leaves/gates/auth_required.ts"
}

gate "rate_limit" {
  intent "Enforce per-user rate limits"
  input  RequestMeta
  output RateLimitResult
  reads  "rate_limit.counters"
  writes "rate_limit.counters"
  leaf   go "src/leaves/gates/rate_limit.go"
}

gate "log.request" {
  intent "Record inbound request to structured log"
  input  RequestMeta
  output LogEntry
  writes "observability.request_log"
  leaf   rust "src/leaves/gates/log_request.rs"
}

gate "trace.span" {
  intent "Open and close OpenTelemetry trace span"
  input  RequestMeta
  output SpanContext
  writes "observability.traces"
  leaf   go "src/leaves/gates/trace_span.go"
}

# --- Boundaries ---

boundary "Auth" {
  gates ["log.request", "trace.span"]

  state "auth.users" {
    intent "Registered user accounts"
    schema UserRecord
    leaf   typescript "src/leaves/auth/state/users.ts"
  }

  state "auth.sessions" {
    intent "Active sessions"
    schema SessionRecord
    leaf   typescript "src/leaves/auth/state/sessions.ts"
  }

  query "auth.me" {
    gates  ["auth.required"]
    intent "Return current user from session"
    input  SessionToken
    output UserProfile
    reads  "auth.sessions"
    reads  "auth.users"
    leaf   typescript "src/leaves/auth/me.ts"
  }

  query "auth.validate" {
    intent  "Validate session token, return user_id or error"
    input   SessionToken
    output  ValidationResult
    reads   "auth.sessions"
    leaf    typescript "src/leaves/auth/validate.ts"
  }

  command "auth.signup" {
    gates  ["rate_limit"]
    intent "Register new user"
    input  SignupPayload
    output UserCreatedEvent
    writes "auth.users"
    writes "auth.sessions"
    leaf   typescript "src/leaves/auth/signup.ts"
  }

  command "auth.login" {
    gates  ["rate_limit"]
    intent "Validate credentials, create session"
    input  LoginPayload
    output SessionCreatedEvent
    reads  "auth.users"
    writes "auth.sessions"
    leaf   typescript "src/leaves/auth/login.ts"
  }

  command "auth.logout" {
    intent "Destroy session"
    input  SessionToken
    output SessionDestroyedEvent
    writes "auth.sessions"
    leaf   typescript "src/leaves/auth/logout.ts"
  }

  event "auth.user.created"    -> "email.welcome"
  event "auth.user.created"    -> "billing.trial.start"
  event "auth.user.created"    -> "analytics.identify"
  event "auth.session.created" -> "analytics.track"
}

boundary "Billing" {
  gates ["log.request", "trace.span", "auth.required", "rate_limit"]

  state "billing.subscriptions" {
    intent "Active and past subscriptions"
    schema SubscriptionRecord
    leaf   typescript "src/leaves/billing/state/subscriptions.ts"
  }

  state "billing.invoices" {
    intent "Payment history"
    schema InvoiceRecord
    leaf   typescript "src/leaves/billing/state/invoices.ts"
  }

  query "billing.status" {
    intent "Return current subscription state for user"
    input  UserIdPayload
    output BillingStatus
    reads  "billing.subscriptions"
    leaf   typescript "src/leaves/billing/status.ts"
  }

  command "billing.trial.start" {
    intent "Initialize 14-day trial"
    input  UserCreatedEvent
    output TrialStartedEvent
    writes "billing.subscriptions"
    leaf   typescript "src/leaves/billing/trial_start.ts"
  }

  command "billing.subscribe" {
    intent "Process payment, activate subscription"
    input  SubscribePayload
    output SubscriptionActivatedEvent
    writes "billing.subscriptions"
    writes "billing.invoices"
    leaf   typescript "src/leaves/billing/subscribe.ts"
  }

  command "billing.webhook.stripe" {
    intent "Handle Stripe webhook callback"
    input  StripeWebhookPayload
    output PaymentEvent
    writes "billing.invoices"
    leaf   typescript "src/leaves/billing/stripe_webhook.ts"
  }

  event "billing.trial.started"          -> "analytics.track"
  event "billing.trial.expiring"         -> "email.trial_warning"
  event "billing.subscription.activated" -> "email.receipt"
  event "billing.subscription.activated" -> "analytics.track"
}

boundary "Email" {
  gates ["log.request", "trace.span"]

  state "email.log" {
    intent "Record of all sent emails for audit"
    schema EmailLogRecord
    leaf   typescript "src/leaves/email/state/log.ts"
  }

  command "email.welcome" {
    intent "Send welcome email via Resend"
    input  UserCreatedEvent
    output EmailSentEvent
    writes "email.log"
    leaf   typescript "src/leaves/email/welcome.ts"
  }

  command "email.trial_warning" {
    intent "Send trial expiring warning"
    input  TrialExpiringEvent
    output EmailSentEvent
    writes "email.log"
    leaf   typescript "src/leaves/email/trial_warning.ts"
  }

  command "email.receipt" {
    intent "Send payment receipt"
    input  SubscriptionActivatedEvent
    output EmailSentEvent
    writes "email.log"
    leaf   typescript "src/leaves/email/receipt.ts"
  }
}

boundary "Analytics" {
  gates ["log.request", "trace.span"]

  state "analytics.events" {
    intent "Event stream for analysis"
    schema AnalyticsEventRecord
    leaf   typescript "src/leaves/analytics/state/events.ts"
  }

  command "analytics.identify" {
    intent "Register user identity"
    input  UserCreatedEvent
    output IdentifiedEvent
    writes "analytics.events"
    leaf   typescript "src/leaves/analytics/identify.ts"
  }

  command "analytics.track" {
    intent "Record arbitrary event"
    input  TrackableEvent
    output TrackedEvent
    writes "analytics.events"
    leaf   typescript "src/leaves/analytics/track.ts"
  }
}

boundary "Observability" {
  state "observability.request_log" {
    intent "Structured request/response log"
    schema RequestLogRecord
    leaf   rust "src/leaves/observability/state/request_log.rs"
  }

  state "observability.traces" {
    intent "Distributed trace spans"
    schema TraceSpan
    leaf   go "src/leaves/observability/state/traces.go"
  }

  state "observability.metrics" {
    intent "Counters, histograms, gauges"
    schema MetricRecord
    leaf   go "src/leaves/observability/state/metrics.go"
  }

  query "observability.health" {
    intent "System health check"
    input  HealthCheckParams
    output HealthStatus
    reads  "observability.metrics"
    leaf   go "src/leaves/observability/health.go"
  }

  query "observability.trace" {
    intent "Retrieve full trace by correlation ID"
    input  TraceQuery
    output TraceResult
    reads  "observability.traces"
    leaf   go "src/leaves/observability/trace.go"
  }
}

boundary "RateLimit" {
  state "rate_limit.counters" {
    intent "Per-user sliding window counters"
    schema RateLimitCounter
    leaf   rust "src/leaves/rate_limit/state/counters.rs"
  }
}
```

### 4.5. Example: CLI Tool

```
boundary "CLI" {
  command "cli.init" {
    intent "Initialize project databases"
    input  InitParams
    output InitializedEvent
    leaf   typescript "src/leaves/cli/init.ts"
  }

  command "cli.ingest" {
    intent "Scan path, extract structure, populate graph"
    input  IngestParams
    output IngestedEvent
    leaf   typescript "src/leaves/cli/ingest.ts"
  }

  command "cli.verify" {
    intent "Run rules against graph, report violations"
    input  VerifyParams
    output VerificationResult
    leaf   typescript "src/leaves/cli/verify.ts"
  }

  event "cli.ingested" -> "extraction.vectorize"
  event "cli.ingested" -> "extraction.parse_structure"
}

boundary "Extraction" {
  command "extraction.vectorize" {
    intent "Generate embeddings for ingested content"
    input  IngestedEvent
    output VectorizedEvent
    leaf   rust "src/leaves/extraction/vectorize.rs"
  }

  command "extraction.parse_structure" {
    intent "AST parse ingested files for structural concepts"
    input  IngestedEvent
    output StructureExtractedEvent
    leaf   rust "src/leaves/extraction/parse_structure.rs"
  }

  event "extraction.vectorized"           -> "graph.store_vectors"
  event "extraction.structure_extracted"   -> "graph.store_concepts"
}

boundary "Graph" {
  state "graph.vectors" {
    intent "Vector embeddings for semantic search"
    schema VectorRecord
    leaf   typescript "src/leaves/graph/state/vectors.ts"
  }

  state "graph.concepts" {
    intent "Structural concepts and edges"
    schema ConceptRecord
    leaf   typescript "src/leaves/graph/state/concepts.ts"
  }

  command "graph.store_vectors" {
    intent "Write vectors to mind"
    input  VectorizedEvent
    output VectorsStoredEvent
    writes "graph.vectors"
    leaf   typescript "src/leaves/graph/store_vectors.ts"
  }

  command "graph.store_concepts" {
    intent "Write structural concepts and edges to mind"
    input  StructureExtractedEvent
    output ConceptsStoredEvent
    writes "graph.concepts"
    leaf   typescript "src/leaves/graph/store_concepts.ts"
  }
}
```

### 4.6. Example: AI Agent Platform

```
boundary "API" {
  gates ["log.request", "trace.span", "auth.required", "rate_limit"]

  command "api.task.submit" {
    intent "Accept task from user, enqueue for processing"
    input  TaskSubmitPayload
    output TaskQueuedEvent
    leaf   go "src/leaves/api/task_submit.go"
  }

  query "api.task.status" {
    intent "Return current task state"
    input  TaskStatusQuery
    output TaskStatusResult
    reads  "executor.task_state"
    leaf   go "src/leaves/api/task_status.go"
  }

  event "api.task.queued" -> "planner.decompose"
}

boundary "Planner" {
  gates ["log.request", "trace.span"]

  command "planner.decompose" {
    intent "Break task into subtasks using LLM"
    input  TaskQueuedEvent
    output PlanCreatedEvent
    leaf   python "src/leaves/planner/decompose.py"
  }

  event "planner.plan.created" -> "executor.run"
}

boundary "Executor" {
  gates ["log.request", "trace.span"]

  state "executor.task_state" {
    intent "Current state of all running tasks"
    schema TaskStateRecord
    leaf   go "src/leaves/executor/state/task_state.go"
  }

  command "executor.run" {
    intent "Execute subtasks in dependency order"
    input  PlanCreatedEvent
    output SubtaskDispatchedEvent
    writes "executor.task_state"
    leaf   go "src/leaves/executor/run.go"
  }

  command "executor.subtask.complete" {
    intent "Record subtask result, check if plan is done"
    input  SubtaskResultEvent
    output PlanProgressEvent
    reads  "executor.task_state"
    writes "executor.task_state"
    leaf   go "src/leaves/executor/subtask_complete.go"
  }

  event "executor.plan.complete"       -> "api.task.complete"
  event "executor.subtask.dispatched"  -> "worker.execute"
}

boundary "Worker" {
  gates ["log.request", "trace.span"]

  command "worker.execute" {
    intent "Run a single subtask"
    input  SubtaskDispatchedEvent
    output SubtaskResultEvent
    leaf   python "src/leaves/worker/execute.py"
  }

  event "worker.subtask.result" -> "executor.subtask.complete"
}
```

---

## 5. Core Tenets

### I. Fractal Design

The pattern for a global microservice boundary is identical to the pattern for an aggregate root's internal state machine. Commands in, events out, state owned. Every level. Every scale.

### II. Total Decoupling

The Mother Language dictates *what* happens and *when*. Leaf nodes dictate *how*. They never mix.

### III. Architecture Is the Prompt

The `.mother` file is the AI agent's specification. `intent` annotations, `input`/`output` types, `reads`/`writes` declarations, and the full event topology give the agent complete, unambiguous context. No guessing.

### IV. Static Distribution

The entire toolchain (NATS client, Tree-sitter, SQLite, CLI) compiles to a single Go binary. Zero runtime dependencies.

### V. POD Only

All data structures are Plain Old Data. No classes for data containers. Input and output are always JSON-serializable. Functions transform POD to POD.

### VI. Unix-Clean

`null` over `undefined`. stdin/stdout/stderr. Exit codes. JSON for machine output. Pipes and streams.

### VII. Topology Only

The DSL expresses structure, not behavior. If it changes the topology — what talks to what, what reads/writes what — it's in the DSL. If it changes behavior within a node, it's leaf logic.

---

## 6. CLI Interface

### `mother map <path>`

Build the AI Context Payload.

- Parses `.mother` files with embedded Tree-sitter
- Extracts complete topology: boundaries, state, commands, queries, gates, events
- Returns strictly formatted JSON
- Supports targeted queries:
  - `mother map` — full system topology
  - `mother map --boundary Auth` — single boundary
  - `mother map --trace "billing.subscribe"` — full execution path including gates and state access
  - `mother map --impact "auth.users"` — everything affected if this state is unavailable
  - `mother map --state` — all state declarations and ownership
- Optional `--mcp` flag for persistent MCP server mode

### `mother validate <leaf_path>`

The Antagonist PR Reviewer.

- Parses leaf implementation with Tree-sitter (language-specific parser)
- Compares actual NATS subscribe/publish calls against contract in `.mother` files
- Validates state access patterns match `reads`/`writes` declarations
- Validates cross-boundary state access (must not read/write state owned by another boundary directly)
- Fails CI pipeline if contract is breached

### `mother run`

Boot the system.

- Evaluates `.mother` files
- Connects to NATS cluster (`NATS_URL`)
- Binds commands, queries, and events to NATS subjects
- Executes gate pipelines before commands/queries
- Uses SQLite for saga tracking and state timeouts
- Transport modes:
  - **distributed** — NATS pub/sub and request/reply (default)
  - **local** — in-process function calls (for CLIs and monoliths)

### `mother spawn <target>`

Scaffold the AI task.

- Generates boilerplate for a leaf node based on its contract
- Includes: NATS subscription, typed input, required output, state access stubs
- Example: `mother spawn "billing.subscribe"` generates a TypeScript file with the correct subscriber, input type, output event, and read/write stubs for billing.subscriptions and billing.invoices

### `mother viz`

Visualize the architecture.

- Generates Mermaid, ASCII, or DOT diagrams from `.mother` files
- Shows boundaries, event flow, state ownership, gate pipelines
- Derived mechanically — always in sync with the DSL

---

## 7. Tree-sitter Extraction Layer

Deterministic structural extraction. No LLM inference. Hardcoded queries.

### 7.1. Custom Grammar

The `.mother` DSL has its own Tree-sitter grammar (~200 lines). Because the language is purpose-built with 14 keywords, the grammar is trivial and extraction is perfectly reliable.

Unlike parsing a general-purpose language (TypeScript's grammar is 13,000+ lines), parsing `.mother` files has zero ambiguity.

### 7.2. Leaf Validation Parsers

For `mother validate`, language-specific Tree-sitter parsers verify leaf implementations:

| Language | Parser | Validates |
|----------|--------|-----------|
| TypeScript | `tree-sitter-typescript` | NATS subscribe/publish, state access |
| Rust | `tree-sitter-rust` | NATS subscribe/publish, state access |
| Go | `tree-sitter-go` | NATS subscribe/publish, state access |
| Python | `tree-sitter-python` | NATS subscribe/publish, state access |

All parsers embedded natively in the Go binary (no WASM layer).

---

## 8. Technical Architecture

### 8.1. Host Language: Go

| Requirement | Why Go |
|-------------|--------|
| Single binary | Native static compilation, cross-platform |
| Tree-sitter | Native embedding via go-tree-sitter (no WASM) |
| NATS | Best client in any language (written by NATS team) |
| SQLite | Pure Go (modernc.org/sqlite) or CGo (mattn/go-sqlite3) |
| Longevity | Google, Kubernetes, Docker — 20+ year horizon |

### 8.2. Leaf Languages: Anything

Leaves communicate via NATS (distributed) or function calls (local). Any language with a NATS client works:

| Language | NATS Client | Typical Use |
|----------|-------------|-------------|
| TypeScript/Bun | nats.js | Web apps, APIs |
| Rust | async-nats | Performance-critical paths |
| Go | nats.go | Infrastructure, networking |
| Python | nats.py | ML, AI, data pipelines |

### 8.3. Result Envelope

Every leaf returns a standardized result:

```
{
  "status": "success" | "error",
  "result": <T> | null,
  "errors": <ErrorMap> | null,
  "meta": { ... }
}
```

---

## 9. What `mother map` Enables

The topology JSON from `mother map` is the foundation for everything:

| Consumer | What It Gets |
|----------|-------------|
| AI agents | Complete context: types, intent, state access, upstream/downstream, gates |
| Documentation | System diagrams, API docs, state ownership maps — always in sync |
| CI/CD | Contract validation, boundary purity checks, impact analysis |
| Deployment | Service dependency graphs, state migration ordering |
| Observability | Which gates apply, what state is accessed, full trace paths |
| Architects | "What breaks if X goes down?" — answered by the topology, not tribal knowledge |

### Example: Trace Output

```
mother map --trace "billing.subscribe"

gate: log.request
  writes observability.request_log
gate: trace.span
  writes observability.traces
gate: auth.required
  reads auth.sessions
  (can short-circuit: 401)
gate: rate_limit
  reads rate_limit.counters
  writes rate_limit.counters
  (can short-circuit: 429)
command: billing.subscribe
  reads billing.subscriptions
  writes billing.subscriptions
  writes billing.invoices
  emits billing.subscription.activated
    -> email.receipt
        gate: log.request -> writes observability.request_log
        gate: trace.span -> writes observability.traces
        writes email.log
    -> analytics.track
        gate: log.request -> writes observability.request_log
        gate: trace.span -> writes observability.traces
        writes analytics.events
```

---

## 10. Implementation Phases

### Phase 0: The Grammar

- Define the `.mother` Tree-sitter grammar
- Write the parser (Go + go-tree-sitter)
- Implement `mother map` — prove deterministic extraction from `.mother` files
- Output topology JSON for a single example file
- Validate the grammar against all three example types (SaaS, CLI, AI platform)

### Phase 1: The Validator

- Implement `mother validate` for TypeScript leaves
- Embed `tree-sitter-typescript`
- Prove contract enforcement: leaf subscribes/publishes correctly, state access matches declarations
- Boundary purity check: no cross-boundary state access
- Add Rust and Go leaf validation

### Phase 2: The Runtime

- Implement `mother run` with NATS binding
- Gate pipeline execution (ordered, short-circuiting)
- Query request/reply semantics
- Command pub/sub semantics
- SQLite state tracking
- Local transport mode (in-process, for CLIs)

### Phase 3: The Scaffolder

- Implement `mother spawn`
- Generate leaf boilerplate from contract
- Template per leaf language (TypeScript, Rust, Go, Python)
- Integration with dark factory agent loop

### Phase 4: The Ecosystem

- `mother viz` — Mermaid/DOT diagrams
- MCP server mode (`mother map --mcp`)
- LSP for `.mother` files (syntax highlighting, go-to-definition, hover)
- CI/CD plugins (GitHub Actions, etc.)
- Pre-built gate libraries (auth, rate limiting, tracing, logging)

---

## 11. Naming Conventions

| Thing | Style | Example |
|-------|-------|---------|
| Constants | SCREAMING_SNAKE | `NATS_URL`, `MAX_TIMEOUT` |
| Types | PascalCase | `IngestPayload`, `SessionRecord` |
| Variables/functions | snake_case | `parse_topology`, `validate_leaf` |
| NATS subjects | dotted.lowercase | `command.auth.signup`, `event.billing.trial.started` |
| `.mother` files | snake_case | `auth.mother`, `billing.mother` |
| Leaf files | snake_case | `signup.ts`, `rate_limit.go` |

---

## 12. What mother Is Not

- **Not a framework.** It's a binary. You don't `import mother` in your app.
- **Not a workflow engine.** No sagas, no retries, no conditional routing. That's leaf logic.
- **Not a service mesh.** No sidecars, no proxies. Just NATS subjects.
- **Not an LLM tool.** Tree-sitter is deterministic. No inference, no hallucination.
- **Not a schema language.** Types are defined in their own files (protobuf, TypeScript interfaces, etc.). The DSL references them by name.

---

## 13. What mother Deliberately Excludes from the DSL

| Concern | Where It Lives | Why |
|---------|---------------|-----|
| Retry policy | Runtime config | Operational, not architectural |
| Circuit breaking | Runtime config | Operational, not architectural |
| Caching | Leaf logic | Optimization, not structure |
| Schema migration | Deployment tooling | Lifecycle, not topology |
| Feature flags | Runtime config | Temporary, not structural |
| Saga orchestration | Leaf logic | Complex behavior, not topology |
| Conditional routing | Leaf logic | Events always flow; leaves decide whether to act |
| Timeouts | Runtime config | Tuning, not architecture |

---

## 14. Success Criteria

1. `mother map` produces identical JSON for identical `.mother` files, every time (deterministic)
2. `mother validate` catches contract violations: wrong subjects, missing state declarations, cross-boundary access
3. `mother run` routes messages with sub-millisecond overhead above raw NATS
4. Single Go binary, zero runtime dependencies, under 50MB
5. An AI agent can generate a passing leaf node from `mother map` output alone — no other context needed
6. A non-engineer can read a `.mother` file and understand the system architecture

---

*End of PRD v2.0.0*
