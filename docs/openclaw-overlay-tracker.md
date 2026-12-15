# OpenClaw Overlay Tracker

A canonical repo surface for runtime-specific PowerShift® Stack enhancements.

Use this document to track what is already packaged, what is the next implementation move, and what overlay families are planned but not yet built.

This tracker is intentionally narrower than the whole Stack.
It covers **runtime-specific enhancements to basic OpenClaw installs**, not constitutional or legal documents.

---

## Status legend

- **Implemented** — packaged in this repo now
- **Planned next** — the next high-probability, low-break-risk implementation move
- **Planned later** — intended, but dependent on earlier implementation or design stabilization
- **Candidate** — named direction, not yet committed to implementation order

---

## Field status: deployed and in flight

| Integration | Runtime field status | Repo status | Packaging surface | Notes |
|---|---|---|---|---|
| Governed Collaboration Adapter for Buzz and OpenClaw, protocol `0.1` | **Supervised reference deployment proven** | **Implemented as release candidate** | `overlays/openclaw/buzz-governed-agency/` | Public-safe TypeScript governance membrane with signed intake, canonical actor binding, authority evaluation, role projection, authorized context, exact-session dispatch, replay control, operator lifecycle controls, durable single-supervisor state, and receipt return. Sits alongside the native OpenClaw Buzz channel, live `NIP-OA` custody, and Participation Packets. |
| Cross-agent constellation coordination via `sessions_send` / `sessions_history` / `sessions_list` | **Deployed in reference harnesses** | Not yet packaged as a distinct overlay | N/A yet | This pattern enables inter-agent asks, background action, and verification across sessions. It is currently represented as operating practice and can later become a packaged Stack surface. |
| Inter-Agent Handoff Receipts, manual emit version | **Deployed live** | **Implemented** | `overlays/openclaw/inter-agent-receipts/` | Live shared receipt ledger and per-thread lifecycle surfaces exist now. Repo packaging includes emitter script, templates, and installation guidance. |
| Inter-Agent Receipt Automation, Phase 1 (`handoff_send` wrapper) | **Implemented in overlay form** | **Implemented** | `overlays/openclaw/inter-agent-receipts/` | Additive `handoff-send.py` shells out to transport, derives a deterministic `receipt_id`, emits the sender-side receipt seed, and verifies the thread exists without changing core OpenClaw behavior. |
| Sessions-send adapter contract | **Implemented in overlay form** | **Implemented** | `overlays/openclaw/inter-agent-receipts/` | `sessions-send-adapter.py` plus its contract doc give the wrapper a stable local CLI boundary while keeping machine-specific `sessions_send` details swappable underneath. |
| Mind Conduits, Tier 1 GitHub-backed packets | **Drafted for reference deployment** | **Implemented as overlay draft** | `overlays/openclaw/mind-conduits/` | Defines governed Mind-to-Mind interconnects using Git/GitHub as canonical packet transport and audit trail. Includes packet, registry, and lifecycle record templates. |
| Mind Conduits, Tier 2 OpenClaw-native tools | **Not deployed yet** | **Planned next** | future OpenClaw Conduit tool/plugin overlay | Planned operations include `conduit_send`, `conduit_inbox`, `conduit_ack`, `conduit_escalate`, and `conduit_close`, backed by a local Conduit registry and authority/escalation checks. |
| Mind Conduits, External-Agent Staging Conduit & Tier 3 broker | **External-agent staging conduit field-proven (Dec 2026); multi-org broker planned later** | **Documented as architecture; package planned next** | `docs/buzz-coordination-plane.md`, `overlays/openclaw/mind-conduits/` | Bidirectional HTTPS/HMAC staging conduit + `NIP-PS`-signed desktop plugin bridge proven with single-consumer leases, dead-lettering, primary/standby failover, `maxMeshHops = 2`, red-team read-isolation, and drilled 4-layer kill switches. Multi-organization broker remains planned later. |
| OpenClaw upgrade discipline | **Used in reference operations** | **Implemented as working guide/template** | `docs/orchestrator-openclaw-upgrade-discipline.md`, `templates/openclaw-upgrade-runbook.md` | Pre/mid/post update process with release classification, pre-change snapshot, proof matrix, rollback trigger review, and after-action capture. |
| OpenClaw backup and restore strategy | **Used in reference operations** | **Implemented as working guide/templates** | `docs/orchestrator-backup-restore-strategy.md`, `templates/pre-change-snapshot-checklist.md`, `templates/backup-retention-policy.md`, `templates/backup-freshness-receipt.md`, `templates/monthly-restore-drill.md` | Layered safety model for hot state, cold corpus, versioned identity, offsite recovery, retention policy, freshness evidence, and restore drills. |
| Orchestrator OpenClaw pattern inventory | **Working steward surface** | **Implemented as working inventory** | `docs/orchestrator-openclaw-pattern-inventory.md` | Source-backed inventory of candidate patterns that may become guides, templates, or overlays. |
| Inter-Agent Receipt Automation, Phase 2 (hook-based lifecycle emission) | **Not deployed yet** | **Planned later** | `overlays/openclaw/inter-agent-receipts/` or companion plugin overlay | Use OpenClaw plugin hooks like `after_tool_call`, `before_agent_reply`, and `agent_end` to emit `sent`, `received`, and `acted` automatically. |
| Authority Preflight / Action Preflight prototype | **Prototype built** | **Candidate for packaging** | future `overlays/openclaw/authority-preflight/` | Advisory prototypes can build machine-readable authority packets and return `allow`, `escalate`, `block`, or `ambiguous_needs_interpretation` decisions. This pattern is not yet packaged or wired into live runtime enforcement. |
| Memory Architecture Guide | **Deployed as reference doctrine; implementation details under active audit** | **Implemented as repo guide** | `docs/memory-architecture.md` | Defines layered memory for governed intelligence: memory-core recall, Dreaming consolidation, memory-wiki canon, explicit work-state outside memory, and scoped pilots for `active-memory` / `lossless-claw`. |
| Installation pathways / manual OpenClaw overlay quickstart framing | **Partially deployed as documentation** | **Implemented as repo framing** | `docs/openclaw-overlays.md`, `docs/getting-started.md`, `README.md` | The repo now explicitly distinguishes governance kernel from runtime overlays and presents overlays as manual quickstart components. |
| Governance Bus / Tension Routing Helpers | **Structured mesh envelopes, `maxMeshHops = 2`, and `nip-ar` (`kind: 45010`) steward receipts verified live** | **Documented; package planned next** | `docs/buzz-coordination-plane.md`, `templates/tension-packet.yaml` | Tension packets wired into durable Hub governance sessions and Role Card CDM diffs; relay-visible handoff tags and steward-room receipts live-verified. |
| Participation Packet Schema, Compiler & Relay Drift Auditor (v0.2.2) | **Ratified spec; M1–M3 live relay, `NIP-OA`, and `nip-ar` verified** | **Documented + template packaged; CLI package planned next** | `docs/participation-packet.md`, `templates/participation-packet.yaml` | Separates presence, Mind activation, non-human custody, and compartmentalized OKF/Hub projection from action authority. Includes `collaborator-lite` preset, `NIP-40`-free expiry reconciler, and native `kind: 9` nonce proof. |
| Buzz `NIP-OA` Owner Attestation & Fail-Closed `SecretRef` Resolver | **Deployed live across persistent Minds & pilot external bot** | **Documented; resolver package planned next** | `docs/buzz-coordination-plane.md` | Local-only Principal BIP-340 Schnorr signing, condition bounds (`""` vs `created_at<`), per-Mind isolated vault resolver with cryptographic self-verification, and revocation-safe `kind: 0` / `kind: 10100` verification. |
| Relay Observatory (Read-Only Cryptographic Conversation Ledger) | **Deployed live on paired desktops** | **Documented; plugin package planned next** | `docs/buzz-coordination-plane.md` | Zero-write, zero-network Buzz plugin inspecting scoped chat turns (`9`, `40002`), handoff/hop tags, reply parents, and local NIP-01 + BIP-340 Schnorr verification. |
| Realtime CDM Role Card & Probabilistic Decisions Pattern (`openai-decisions`) | **Preview-verified (v0.1 living architecture on feature branch)** | **Documented** | `docs/orchestrator-hub-and-realtime-cdm.md` | Deterministic structural pre-checks + dual-model weighted "Safe Enough to Try" predicates + sovereign-by-default holarchy visibility + 1-click reversible Due Governance receipts. |
| Governance Participant Gateway (OpenClaw Native Plugin Adapter) | **Inert local proof green (17/17 tests)** | **Candidate** | future `overlays/openclaw/governance-participant-gateway/` | Six agent-scoped tools for non-Buzz governed HTTP sessions, SecretRef-only 64-hex bootstrap, 5-min memory-only tokens, read-only invitation polling, and 45s leased presence heartbeats. |
| Native OpenClaw Computer Use Routing for Paired Devices | **Adopted operating contract; live paired-device proof passed** | **Documented** | `docs/infrastructure-hardening-and-runtime-ops.md` | Native `computer`/`nodes` selection, explicit node and OS permission discovery, gateway-vs-device filesystem separation, fresh-frame schema bounds, and per-lane owner-origin acceptance. |
| Operational Context Library (`psi-context` exact-pointer pattern) | **Deployed in reference operations** | **Documented; package candidate** | `docs/memory-architecture.md`, `docs/algorithmic-organization-evolution.md` | Offline zero-model-dependency lexical/title/project/path catalog separating path identity from SHA-256 content revision, projecting admitted Markdown into an isolated human reading vault with revision-checked edit returns. |
| OpenClaw Agent Templates (`CLAW.md`) for PowerShift Role Bundles | **Emerging packaging substrate** | **Candidate** | `docs/orchestrator-skills-catalog.md` | Portable packaging direction for reusable PowerShift Role bundles pairing identity, operating contracts, and skills while keeping live credentials and authority local. |

---

## Current implementation rule

When choosing between two possible implementation paths, prefer:

1. the path most likely to be executed soon
2. the path least likely to break a working deployment
3. the path that keeps the governance kernel clean by pushing substrate-specific behavior into overlays

That rule is why the current implementation order for inter-agent receipt automation is:
- **Phase 1:** additive wrapper tool
- **Phase 2:** hook-based automation

---

## Scope boundary

Keep these in the tracker:
- runtime overlays
- observability surfaces
- enforcement helpers
- coordination patterns
- substrate-specific installable enhancements

Keep these out of the tracker:
- constitutional text changes
- legal document revisions
- tenant-specific PSI implementation details
- private hosted service choreography

---

This document is the repo-visible answer to: "What runtime enhancements do we already have, and what are we planning next?"
