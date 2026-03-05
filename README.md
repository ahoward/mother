# mother

Executable Architecture.

mother is a single binary and a purpose-built DSL that makes software architecture machine-readable, AI-feedable, and CI-enforceable. Human architects define the shape of the system in `.mother` files. AI agents write the leaf node implementations. mother ensures they stay in sync — deterministically, not on the honor system.

## The Problem

Architecture lives in diagrams. They drift from reality within days. AI agents see files, not topology — they hallucinate boundaries, invent message flows, and break contracts. Nothing verifies that an implementation actually fulfills the contract the architect intended.

## The Solution

A 14-keyword DSL that expresses the complete topology of any software system — boundaries, state ownership, commands, queries, event flow, and middleware — parsed by a trivial Tree-sitter grammar and enforced at CI time.

```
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

  event "auth.user.created"    -> "email.welcome"
  event "auth.user.created"    -> "billing.trial.start"
  event "auth.session.created" -> "analytics.track"
}
```

## Five Primitives

| Primitive | Purpose | Analogy |
|-----------|---------|---------|
| `boundary` | Service or aggregate boundary | The walls |
| `state` | Persistent data owned by a boundary | The memory |
| `command` | Fire-and-forget mutation (pub/sub) | "Do this" |
| `query` | Synchronous request/reply (read) | "Tell me this" |
| `gate` | Reusable middleware pipeline | The guards at the door |

Plus `event` edges: `event "a" -> "b"` wires boundaries together.

## What It Does

```
.mother files (14 keywords, pure topology)
       |
       | parsed by
       v
mother binary (Go, embeds Tree-sitter + NATS + SQLite)
       |
       |--- mother map      : topology JSON (feeds AI agents, docs, deploys)
       |--- mother validate  : verify leaf nodes fulfill their contracts
       |--- mother run       : bind to NATS, route messages between leaves
       |--- mother spawn     : scaffold a leaf node from its contract
       |--- mother viz       : generate diagrams from the topology
```

### `mother map`

Deterministic structural extraction. No LLM. Parses `.mother` files with Tree-sitter and outputs the complete system topology as JSON.

```bash
mother map                              # full system topology
mother map --boundary Auth              # single boundary
mother map --trace "billing.subscribe"  # full execution path with gates + state
mother map --impact "auth.users"        # what breaks if this state goes down
mother map --state                      # all state declarations and ownership
```

The topology JSON feeds AI agents, generates documentation, drives deployment, and powers observability — all derived mechanically from the same source of truth.

### `mother validate`

Parses leaf implementations with language-specific Tree-sitter parsers. Verifies NATS subscribe/publish calls match the contract. Checks state access patterns against `reads`/`writes` declarations. Enforces boundary purity — no cross-boundary state access. Fails CI if the contract is breached.

### `mother run`

Evaluates `.mother` files, connects to NATS, and routes commands, queries, and events between leaf nodes. Executes gate pipelines. Supports distributed (NATS) and local (in-process) transport modes.

## The Key Insight

`reads` and `writes` make state ownership visible in the architecture:

```
command "billing.subscribe" {
  intent "Process payment, activate subscription"
  input  SubscribePayload
  output SubscriptionActivatedEvent
  writes "billing.subscriptions"
  writes "billing.invoices"
  leaf   typescript "src/leaves/billing/subscribe.ts"
}
```

Now `mother map --trace` shows the complete picture — every gate that runs, every state mutation, every downstream event. An AI agent gets perfect context. An architect gets a system diagram that's always in sync. CI gets enforceable contracts.

```
mother map --trace "billing.subscribe"

  gate: log.request
    writes observability.request_log
  gate: trace.span
    writes observability.traces
  gate: auth.required
    reads auth.sessions (can short-circuit: 401)
  gate: rate_limit
    reads/writes rate_limit.counters (can short-circuit: 429)
  command: billing.subscribe
    writes billing.subscriptions
    writes billing.invoices
    emits billing.subscription.activated
      -> email.receipt (writes email.log)
      -> analytics.track (writes analytics.events)
```

## Gates: Middleware as Architecture

Cross-cutting concerns — auth, rate limiting, logging, tracing — are visible in the topology, not hidden in middleware stacks:

```
gate "auth.required" {
  intent "Validate session, reject if invalid"
  input  SessionToken
  output AuthContext
  reads  "auth.sessions"
  leaf   typescript "src/leaves/gates/auth_required.ts"
}

boundary "Billing" {
  gates ["log.request", "trace.span", "auth.required", "rate_limit"]
  # every command and query in this boundary runs through these gates
}
```

## Design Principles

- **Topology only.** If it changes what talks to what, it's in the DSL. If it changes behavior within a node, it's leaf logic.
- **Fractal.** The pattern for a microservice boundary is identical to the pattern for an aggregate's internal state machine. Commands in, events out, state owned.
- **Total decoupling.** The DSL dictates *what* and *when*. Leaves dictate *how*.
- **Architecture is the prompt.** The `.mother` file is the AI agent's complete specification.
- **Deterministic.** Tree-sitter, not LLMs. Same input, same output, every time.

## What mother Is Not

- **Not a framework.** It's a binary. Leaves don't import mother.
- **Not a workflow engine.** No sagas, no retries. That's leaf logic.
- **Not a service mesh.** No sidecars. Just NATS subjects.
- **Not an LLM tool.** No inference. No hallucination.

## Status

Early development. See [`dna/product/prd.md`](dna/product/prd.md) for the full PRD.
