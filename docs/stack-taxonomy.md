# PowerShift® Stack Taxonomy

A deeper architecture view of the PowerShift® Stack, from governance grammar down to runtime substrate.

This document exists to keep the repo surface taxonomically clean.
The Stack is more than constitutional text, and it is broader than one runtime implementation.

---

## Participants / Role-Fillers

These sit **above** the stack, not inside it as a numbered layer.

- Orchestrators
- Sovereign Minds
- delegated agents
- delegated role-fillers

Authority is exercised by participants filling roles, inside a governed system.

---

## Canonical Layers

### 1. Governance Kernel

The formal authority grammar.

Includes:
- Primer
- Constitution
- Profiles
- roles
- circles
- domains
- policies
- accountabilities

### 2. Business-Semantic Layer

The business-facing language that keeps governance legible to humans while staying close to machine-compilable structure.

Includes:
- purpose
- roles
- circles
- domains
- policies
- accountabilities
- tensions

### 3. Legal Adoption Pathways

The bridge that lets the governance kernel become real inside an actual organization.

Includes:
- Ratification Agreement
- Operating Agreement template
- profile-aware constitutional adoption patterns

### 4. Runtime Reference Patterns

Reusable patterns for how a governed intelligence system runs.

Includes:
- tension processing protocol
- workspace architecture
- memory continuity pattern
- metabolic override protocol
- governed agent constellation pattern

### 5. Authority Translation + Enforcement

Where governance-defined authority becomes machine-checkable runtime action.

Includes:
- classification
- compilation
- routing
- action preflight
- enforcement and gating
- escalation logic
- authority snapshot evaluation

Core pattern:

`signal or intent -> tension primitive -> participation posture check -> evaluated against authority primitive -> route / allow / escalate / block`

In live multi-agent deployments, Layers 1–7 also project into a four-layer operational stack connected by three integration seams (see [`docs/buzz-coordination-plane.md`](buzz-coordination-plane.md)):

1. **Constitutional & Structural Layer** (Governance Record + Orchestrator Hub)
2. **Compilation & Binding Layer** (Authority Packets + Participation Packets + Tension Packets + Execution Overlays)
3. **Execution & Enforcement Layer** (OpenClaw Runtime Carrier)
4. **Identity, Provenance & Coordination Mesh** (Sovereign Buzz Relay with `NIP-29`, `NIP-43`, `NIP-OA`, and `NIP-AR`)

### 6. Organization-Specific Implementation

The deployment layer for a particular organization.

Includes:
- formation documents
- system cards
- runtime configuration
- skills and plugins
- orchestration routines
- sensing handlers
- service surfaces

### 7. Substrate + Interfaces

The concrete systems the runtime routes through.

Includes:
- models
- nodes
- cron
- Git / GitHub
- Sovereign Buzz relay (`NIP-29` / `NIP-43` / `NIP-OA` / `NIP-AR`), paired-device native Computer Use (`computer` / `nodes`), email, voice, and web surfaces
- MCP servers
- external APIs and services

---

## Signature Primitives

### Tension Primitive

A machine-legible representation of a sensed gap, signal, risk, opportunity, or governance issue.

Example fields:
- source
- sensed-by
- category
- description
- target container
- priority or urgency
- proposed route
- provenance metadata

### Authority Primitive

A machine-legible representation of what a role may do and under what conditions.

Example fields:
- purpose
- domains
- accountabilities
- policies
- delegation chain
- capability envelope
- ratification requirements
- escalation rules
- provenance or snapshot metadata

---

### Participation Primitive *(added v0.2.2, Dec 2026)*

A versioned, sourceable, revocable access posture governing where and how a known actor may be present, communicate, activate Minds, and view projections—strictly separate from action authority (`authority_boundary.grants_action_authority: false`) and off-relay relationship backgrounders.

Example fields:
- canonical actor ID and verified cryptographic pubkey (`buzz_pubkey`)
- stakeholder class and approval tier
- bounded room/channel posture (`openclaw_allow_from`, `openclaw_require_mention`, `max_mesh_hops`)
- Hub authentication posture (`none` by default on ecosystem entry) and compartmentalized knowledge scopes (`allowed_classifications`, `allowed_scopes`)
- non-human custody block (`owner_pubkey`, `NIP-OA` conditions, four-layer kill switches)
- expiry, drift-reconciliation schedule, and native `kind: 9` cryptographic proof

Full specification: [`docs/participation-packet.md`](participation-packet.md) and [`templates/participation-packet.yaml`](../templates/participation-packet.yaml).

---

## Cross-Cutting Loops

These are loops across the stack, not stack layers.

1. **Signal -> Tension -> Route**
2. **Session -> Handoff -> Memory -> Compiled Wiki**
3. **Tension -> Provisional Role Card Diff -> Realtime CDM / Human Ratification -> Reversible Due Governance Receipt** (see [`docs/orchestrator-hub-and-realtime-cdm.md`](orchestrator-hub-and-realtime-cdm.md))
4. **Packet -> Cryptographic Relay & Runtime Compilation -> Live Drift Reconciliation**

---

## Design Rule

The familiar implementation frame:

`cron / loops + filesystem / markdown + shell + llms`

is useful as a current harness idiom.
It should not be treated as the universal essence of an agent.

---

## What Belongs Where

### Open-source Stack

Keep here:
- the canonical layers
- participants band
- cross-cutting loops
- abstract Tension, Authority, and Participation primitives
- generic runtime reference patterns

### OpenClaw overlays

Put here:
- runtime-specific observability and coordination surfaces
- concrete action-preflight and enforcement patterns
- receipts, handoff wrappers, authority packets, tension routing, governance-bus examples
- substrate-specific install pathways

### PSI / service-specific docs

Keep out of the Stack repo:
- tenant-specific runtime topology
- exact nodes, bots, channels, and MCP endpoints
- hosted Minds service choreography
- proprietary studio operations

---

This taxonomy is the architectural map behind the current diagram surface.
It helps the repo stay coherent as the runtime and service layers continue to evolve.
