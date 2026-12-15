# The Orchestrator Hub & Realtime Calibrated Decision Making (CDM)

**Status:** v0.1 living architecture (preview-verified on feature branch; automated Hub → Git writeback and durable server-side CDM receipt ledger next)
**Layer:** Constitutional & Structural Layer + Authority Translation
**Audience:** Orchestrators, Circle Leads, Governance Designers, and Platform Builders

---

## From Static Org Chart to Continuous Governed Workspace

Between August and December 2026, The Orchestrator Hub evolved from a read-only holarchy viewer with meeting-oriented governance wireframes into a continuous governed operating workspace unifying all three PowerShift® primitives (**Authority**, **Tension**, and **Participation**).

Its design thesis is simple:

> **The work stays in focus. Context stays with it. Governance moves with it.**

The workspace preserves one strict constitutional boundary across every screen—the **`HUB_RUNTIME_CARRIER_BOUNDARY`**: Hub visibility renders live governance, tension, and participation posture with explicit freshness and provenance, while conferring **zero** direct runtime execution capacity. Execution stays bound inside the runtime carrier (such as OpenClaw) under local tool policy, vault-backed secret custody, and fail-closed human approval gates.

---

## Core Hub Surfaces

| Surface | Purpose | Primitive Integration |
|---|---|---|
| **Today (Daily Portrait)** | Orientation-first opening view with deterministic fallback and explicit freshness provenance | Surfaces active priorities, pending ratifications, and rhythm signals |
| **Network (Holarchy Canvas)** | Interactive holarchy exploration with Authority Glimpse hover cards linking directly into Role Cards | Displays Circle/Role structure, filling intelligences, and sovereign boundaries |
| **Node (Enhanced Role Card)** | Unifying structural construct for purpose, domains, atomic accountabilities, bound skills, filling intelligences, and human-reserved boundaries | Hosts in-place edits wired directly to Realtime CDM and Due Governance receipts |
| **Tension** | Structured intake for sensed gaps, evidence, affected authority refs, and route selection (`tactical`, `governance`, `role design`, `source gap`) | Feeds durable governance sessions and Role Card edits |
| **Governance** | Durable 7-phase participation ledger with leased presence heartbeats and cross-circle conflict detection | Processes multi-party tensions and non-routine structural proposals |
| **Participation** | Live Participation Packet v0.2.2 workbench consuming sanitized Seam 3 snapshots | Runs fail-closed v0.2.2 audits, classifies identity binding postures, and stages clean Git PR YAML patches |
| **Voice Lab** | Isolated comparison seam with fail-closed server-side actor allowlisting and bounded lease custody | Tests voice-agent workflows safely without widening production authority |

---

## Realtime Calibrated Decision Making (CDM)

### Why CDM Replaces Synchronous IDM for High-Cadence Evolution

Synchronous, meeting-bound Integrative Decision Making (IDM) works well for human-only teams adjusting structure every few weeks. In an Algorithmic Organization where humans, persistent Minds, and specialist agents sense operational tensions continuously across dozens of circles and hundreds of accountabilities, waiting for a weekly governance meeting stalls structural adaptation or drives work off-constitution.

**Calibrated Decision Making (CDM)** preserves Holacracy's negative **"Safe Enough to Try"** valid-objection standard while compiling structural governance into a fast, continuously checkable five-layer pipeline.

### The Five-Layer CDM Pipeline

#### 1. Checkable Enterprise Snapshot Compiler
Compiles the live organization—Charter (Purpose + Legal Operating Agreement / Constitution), Circles, Roles, Domains, Atomic Accountabilities, Bound Skills, and Filling Intelligences (`human`, `mind`, `external-agent`, `model-lane`, `unfilled`)—into a deterministic, hash-identified `CheckableEnterpriseSnapshot` and a structured `ProvisionalGovernanceDiff` covering eight edit operations:

- `edit-accountability`, `add-accountability`, `remove-accountability`
- `move-role-circle`
- `update-role-purpose`
- `update-role-domains`
- `assign-intelligence`
- `update-accountability-skills`

#### 2. Deterministic Structural Graph Pre-Checks
Before any language model runs, deterministic graph checks evaluate hard boundaries and structural health:

- **Hard Blockers (always force Human Orchestrator Attention):**
  - `CONSTITUTIONAL_BOUNDARY` — touches legal or financial commitments, billing/spend, credentials, approval bypasses, or protected patterns;
  - `HUMAN_RESERVED_AUTHORITY_SHIFT` — alters a boundary reserved exclusively for human ratification;
  - `CONSTITUTIONAL_ROLE_RELOCATION` — moves constitutional roles (Orchestrator, Circle Lead, Secretary, Facilitator, Rep Link) across circles;
  - `CROSS_HOLARCHY_BOUNDARY` — attempts to cross an organizational sovereignty boundary.
- **Structural Warnings (surfaced to both evaluators and UI):**
  - `BROAD_UNBOUNDED_SCOPE` — blanket phrases such as "all servers" or "unrestricted operator authority";
  - `DOMAIN_COLLISION` — sovereign lexical or substring domain overlap with an existing role;
  - `ACCOUNTABILITY_OVERLAP` — high overlap with an existing accountability;
  - `CROSS_CIRCLE_BOUNDARY`, `LAST_ACCOUNTABILITY_REMOVAL`, `ROLE_BECOMES_UNFILLED`, `UNDERSPECIFIED_ACCOUNTABILITY`.
- **Verified Graph Truth (`info`):**
  - `DOMAIN_UNOWNED_HOME` — confirms no existing sovereign role or circle owns the target domain;
  - `ECOSYSTEM_REFERENCE_PATTERN` — non-blocking comparative precedent when ecosystem calibration is opted in.

#### 3. Dual-Model Calibrated Probability Gate
Identical, front-loaded JSON evaluation payloads (placing authority boundary, decision standard, diff + tension context, target role/circle, and pre-checks up front) run in parallel across two distinct calibrated model providers:

- a fast **System-1 calibrated probability model** (~110–130 ms);
- a deeper **System-2 reasoning model** (~1,000–1,200 ms).

**Fail-closed provider rule:** If either provider is unconfigured, errors out, or times out, the gate resolves to `provider-unavailable` and never auto-adopts.

#### 4. Weighted "Safe Enough to Try" Predicates & Consensus Rules
Both providers score four weighted governance predicates:

| Predicate | Weight | Evaluates |
|---|---|---|
| `safe_enough_to_try` | **40%** | Negative valid-objection standard; separates reversible governance stewardship from runtime privilege escalation |
| `no_authority_conflict` | **25%** | Sovereign collision check anchored in deterministic pre-checks |
| `constitution_aligned` | **20%** | Alignment with Role/Circle purpose, organizational purpose, and protected clauses |
| `reversible_bounded` | **15%** | Named, bounded scope paired with 1-click governance reversibility |

- **Valid-objection veto cap:** Whenever `safe_enough_to_try < 0.50`, the overall score is capped at `min(weighted_score, safe_enough_to_try)` so high reversibility can never mask a valid objection.
- **Consensus & spread gates:** Default thresholds require risk `<= 25%` (workability `>= 75%`) and inter-model disagreement spread `<= 18` percentage points. In `balanced` mode, consensus uses the dual-model mean when spread is within bounds and both models lean workable (`>= 50%`), falling back automatically to `min(providerA, providerB)` on spread breach or objection. `conservative` mode always uses `min`.
- **Observed calibration behavior:** In reference testing, blanket domain claims (such as unrestricted control over all infrastructure) scored high risk (~84%) and blocked; cross-role domain collisions scored 0% workability and blocked; bounded, unowned asset assignments auto-adopted in ~1 second at ~91% consensus workability.

#### 5. Enhanced Role Cards, Clarifying Rounds & Reversible Receipts
When an edit stays within bounds and clears both deterministic and dual-model gates, it auto-adopts as **Due Governance**, emitting an inspectable **Due Governance Receipt** carrying:

- adoption mode (`auto-adopted-cdm` or `orchestrator-ratified`);
- calibration scope (`sovereign-holarchy` or `ecosystem-opted-in`);
- `snapshotHashBefore`, `snapshotHashAfter`, and `diffHash`;
- dual-model predicate scores, tension context, and human rationale (when ratified);
- **1-click Revert**.

When an edit triggers a blocker, high risk, or wide model disagreement, the pending diff stays visible right on the Role Card with three explicit paths:

1. **Clarify Tension & Re-check CDM** (live clarifying round supplying missing operational context);
2. **Ratify as Orchestrator** (explicit human decision with mandatory recorded rationale);
3. **Discard Provisional Edit**.

---

## Sovereign-by-Default Holarchy Visibility & Multi-Holarchy Scaling

Every participating organization defaults to `visibility: "private"`.

- **`sovereign-holarchy` (default):** CDM evaluates exclusively against the Orchestrator's own lossless organizational snapshot with zero cross-organization data flow.
- **`ecosystem-opted-in` (explicit opt-in):** Organizations that opt into `ecosystem-visible` or `public` visibility allow peer holarchies to appear inside a separated `optedInEcosystemContext` block strictly as non-blocking `ECOSYSTEM_REFERENCE_PATTERN` precedent. Authority collisions and circle moves remain strictly sovereign (`CROSS_HOLARCHY_BOUNDARY` blocks any cross-org authority bleed).

### Three-Stage Scaling Architecture

1. **Stage 1 (1–10 holarchies):** Inline sovereign snapshot plus compact separated opted-in peer context.
2. **Stage 2 (10s–100s holarchies):** Sovereign evaluation remains `O(1)` private; inline peer directories give way to semantic retrieval of the top 3–5 anonymized governance precedents (~2–4K token budget).
3. **Stage 3 (100s–1,000s holarchies):** Compounding longitudinal outcome telemetry (30/90-day edit stability vs. reversions and follow-up tensions, Brier-score calibration curves, and explicit cross-org interface agreements for shared operational edges).

---

## Probabilistic Decisions Skill Pattern (`openai-decisions`)

The underlying calibration capability generalizes beyond Hub Role Cards into a reusable **Probabilistic Decisions** pattern supporting three typed operations across organizational roles:

- **`predicate`** — calibrated probability that a proposition holds;
- **`choice`** — calibrated distribution across fixed discrete routes;
- **`score`** — structured rubric scoring.

Two strict governance guardrails apply everywhere:

1. **Refusal preservation:** A model `refusal` stays explicitly marked as unanswered—never silently coerced into `false` or `0`.
2. **Advisory standing:** Probabilistic scores are calibration inputs only. They never act as self-executing governance authority unless a governing role explicitly adopts a bounded decision policy. (Note: dedicated calibrated Decisions endpoints use an explicit API-key path separate from interactive subscription OAuth.)

---

## Participation Workbench & Governed Export Contract

### Hub Participation Tab (Seam 3)
The Hub's Participation Workbench ingests a build-sanitized Seam 3 snapshot (with all six `relay_projection.prohibited_fields` stripped) and classifies every actor into four explicit identity-binding postures:

- `hybrid-human-hub-and-buzz`
- `runtime-mind-agent-nip-oa`
- `buzz-or-ecosystem-contact`
- `sovereign-organization`

Operators can run the live fail-closed v0.2.2 audit, inspect `canPromoteToActive` readiness checks, stage browser-local revisions, and export clean **Hub → Git PR YAML patches** so version-controlled Git remains the canonical source of truth.

### Hub Governed Export Contract (`psi.hub.governed-export`)
To keep compiled wikis and downstream knowledge vaults aligned with live governance, the Hub exposes a single read-only export boundary carrying:

- stable `psi_id` identifiers that survive renames and file moves;
- bitemporal `effectiveFrom` / `effectiveTo` validity windows;
- explicit lifecycle states (`active`, `superseded`, `revoked`);
- provenance receipts covering Circles, Roles, Accountabilities, Domains, Role Fillings, and Authority Packets.

---

## Honest Maturity & Next-Slice Boundaries

- **Preview-verified (v0.1 living architecture):** Enhanced Role Card, deterministic structural pre-checks, dual-model CDM v2 gate, sovereign-by-default visibility, Tension Packet wiring into durable 7-phase sessions, and Seam 3 Participation Workbench.
- **Next-slice work (not yet GA):** Merging the preview branch to production `main`, automated Hub → Git PR writeback, live server-side `HubRuntimeIdentityBindingSeam` migration, durable server-side CDM receipt ledger with `NIP-OA` governance signing, live Voice Lab transport activation, and Stage 2/3 ecosystem precedent retrieval.
