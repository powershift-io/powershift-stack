# Orchestrator Skills Catalog & Packaging Patterns

**Status:** living public catalog (curated from live multi-Mind workspaces, Dec 2026)
**Layer:** Organization-Specific Implementation → Reusable Runtime Skills
**Audience:** Orchestrators, Mind Builders, and Skill Authors

---

Skills package recurring, domain-specific workflows—instructions, guardrails, scripts, and verification rubrics—so any Mind or specialist agent can execute them repeatably without bloating root system prompts.

This catalog maps field-proven Orchestrator skill patterns across four readiness tiers, separating portable community patterns from organization-private workflows.

---

## Skill Supply-Chain & Workshop Discipline

Executable skills are code and behavioral authority surfaces. Apply four hygiene rules before enabling any skill:

1. **Run-card before packaging:** Prove a workflow manually with an explicit run card first; promote it into a reusable skill only once the steps, failure modes, and boundaries stabilize.
2. **Trusted sources and pinned versions:** Audit scripts, network origins, and credential boundaries before installation; avoid unreviewed auto-installs from public registries.
3. **Benchmark and variance test:** Use a structured authoring lifecycle (`skill-creator` pattern) combining qualitative inspection, quantitative trigger checks, and repeated variance runs.
4. **Separate capability from authority:** Installing a skill teaches a Mind *how* to perform a task; the Mind's Authority Packet and Participation Packet still govern *whether* and *where* it may act.

---

## Tier 1 — Core Orchestrator & Governance Skills

High-leverage, organization-portable skills suited for almost any PowerShift® deployment:

| Skill Pattern | Purpose | Key Governance / Design Value |
|---|---|---|
| **`live-internal-practice-provisioning`** | Scaffolds an approved emerging agent or Mind into bounded `live_internal_practice` | Enforces four distinct truths—Constitutional, Formation, Operational, and Trust-path—without fabricating ratified standing |
| **`openai-decisions`** | Typed calibrated decision primitives (`predicate`, `choice`, `score`) | Preserves model `refusal` as unanswered (never `false`/`0`); strictly advisory calibration input feeding CDM and triage |
| **`resonance-dissonance`** | Four-part strategic evaluator (Summary, Highlights, Resonance & Dissonance against Principles, Strategic Assessment) | Parameterized evaluative lens supporting grounded critique while preserving the Idea vs. Idea-Holder distinction |
| **`chatgpt-share-capture`** | Captures public shared-conversation links into clean Markdown + structured JSON | Universal Foresight and research intake with deterministic provenance |
| **`session-process-review`** | Converts long working sessions, pivots, and assumptions into structured after-action process reviews | Turns operational friction into concrete system improvements |
| **`obsidian-vault-maintainer` / `wiki-maintainer`** | Maintains compiled Obsidian-friendly wiki vaults with frontmatter, wikilinks, and managed blocks | Direct companion to the Four-Layer Context & Knowledge Architecture |
| **`skill-creator`** | End-to-end drafting, evaluation, variance testing, and trigger optimization for new skills | Keeps skill libraries crisp and empirically verified |
| **`excalidraw` / `diagram-maker`** | Generates editable Excalidraw JSON, PNGs, and SVG/HTML architecture schematics | Turns complex governance and runtime topologies into clear visual artifacts |
| **`frontend-design` / `pdf-generation`** | Intentional anti-generic web UI craft and flow-based HTML/CSS-to-PDF layout controls | Produces crisp review surfaces and publication-grade documents without orphan whitespace |

---

## Tier 2 — Self-Hosted Infrastructure & Integration Skills

Reusable operational patterns for Orchestrators running self-hosted OpenClaw gateways and governed external channels:

| Skill Pattern | Purpose | Public Adaptation Boundary |
|---|---|---|
| **`openclaw-incident-response`** | Terminal-first, evidence-preserving diagnostics and bounded repair across Linux VPS + paired macOS hosts | Uses the Four-Fire model and Decision-Class guardrails; strip host-specific paths when adapting |
| **`openclaw-release-operations`** | Outcome-driven upstream release intake, offline overlay rebase, semantic-invariant gating, and rollback custody | Keep Release State independent from Operations Health |
| **`openclaw-mind-deployment`** | Repeatable VPS Mind deployment with verified acceptance checklist | Parameterize hostnames, vault pointers, and channel bindings |
| **`storage-retirement` & `engine-room-ops-readiness`** | Custody-gated archive retirement and readiness checks separating upload freshness from restore proof | Preserve hard disk-headroom admission floors |
| **`buzz-role-migration`** | Bounded role-lane migration from legacy chat rooms into native Buzz Channels | Verify native channel ID, admitted holder, and live human-visible exchange before declaring completion |
| **`linkedin-account-management`** | Compliance-safe social publishing via official APIs + local MCP skeleton with external draft/approval queues | Bans scraping and browser automation; preserves human ratification on outward posts |
| **`here-now-publishing`** | Three-lane lightweight HTML review-surface publishing (anonymous preview, authenticated working draft, custom domain) | Separates working previews from durable public surfaces |
| **`acp-router` / `canvas` / `conversation-email-cta`** | Coding-harness routing, paired-desktop Canvas widget presentation, and standardized scheduling CTAs | Keep local harness paths and booking links configurable |

---

## Tier 3 — Community Stewardship Role Skills (Run-Card Ready)

Six first-order role skills defined in the Community Stewardship protocol, ready for workshop packaging:

1. **`community-surface-review`** — audits community promises against actual member experience;
2. **`member-arrival-and-welcome`** — warm, plain-language hospitality onboarding;
3. **`community-activity-triage`** — spots unanswered questions, friction, and live energy;
4. **`practice-prompt-publishing`** — drafts and stages grounded practice prompts under approved stance;
5. **`community-continuity-synthesis`** — distills recurring practitioner themes into durable community memory;
6. **`community-session-processing`** — turns live calls and workshops into structured follow-through.

---

## Packaging Horizon: OpenClaw Agent Templates (`CLAW.md`)

Alongside individual skills, OpenClaw **Agent Templates (`CLAW.md`)** are emerging as a portable packaging substrate for complete PowerShift® Role bundles—combining role identity, operating contract, skill dependencies, and bounded automation patterns into reviewable, shareable definitions while keeping live credentials, tenant data, and ratified authority strictly bound to the adopting organization.
