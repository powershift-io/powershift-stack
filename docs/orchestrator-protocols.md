# Operational Protocols for Governed Intelligence

**Status:** field-proven operational protocols (generalized for public Orchestrator adoption)
**Layer:** Runtime Reference Patterns (Layer 4)
**Audience:** Orchestrators, Circle Leads, Operations Stewards, and Sovereign Minds

---

A governance constitution sets authority boundaries. Daily operational protocols keep rhythm, attention, intake, inter-agent coordination, and epistemic honesty intact under continuous multi-agent cadence.

This guide packages six reusable protocols refined in live multi-Mind operations.

---

## 1. Day-Open / Day-Close Mind Ritual

**Problem solved:** Unbounded 24/7 agent sessions blur days together, bury human decisions inside operational status noise, and accelerate cognitive fatigue (metabolic override).

### Primary Trigger & Fallback Gate
- Run Day-Open via a scheduled pre-dawn job so the daily brief waits ready before the Orchestrator begins work.
- Treat the Orchestrator's first morning greeting as a **fallback repair check**: verify all three Day-Open emits exist; if any emit is missing, repair immediately before ordinary work.

### Triple-Emit Gate (Day Open)
Day-Open is complete only when all three outputs exist (or a named blocker is reported):
1. Visible **Daily Brief** in the primary Orchestrator thread.
2. Durable **Morning Brief record** (`briefs/YYYY-MM-DD-morning-brief.md`) capturing the historical read.
3. Durable **Open Handoff** (`handoffs/YYYY-MM-DD-open.md`) transferring live operational state.

### Three-Zone Ownership Brief
Structure every Daily Brief into a **Boundary Frame** (overnight closure check, metabolic/rhythm read, directional orientation) followed by three ownership zones:

| Zone | Owner | Tone & Discipline |
|---|---|---|
| **Zone I — Orchestrator Plate** | Human-retained | Decision-forward, sparse, ranked: purpose front edge, human-voice relationships, governance ratifications, calendar buffers, metabolic read, and one highest-value **First Move** |
| **Zone II — Shared Front Edge** | Jointly held live seam | Explicitly names what Human holds vs. what Mind holds, plus entry date. Protected by the **Migration Rule** and **Junk-Drawer Tripwire**: any item untouched across 3+ briefs without live cross-role tension is flagged by name for explicit sorting |
| **Zone III — Operations Plate** | Mind-held | Status-forward (`handled / watching / blocked`), decision-free unless crossing an escalation threshold; folds routine diagnostic/anomaly state into one daily read (`awareness updated / action taken / blocked`) |

### Day-Close & Source Reconciliation Rules
- **Day-Close Handoff (`handoffs/YYYY-MM-DD-close.md`):** Records closure boundary, completed work, carry-forward items, blockers, active correspondence, and next-morning open instruction.
- **Post-close silence rule:** Heartbeat polls, cron traffic, and monitoring events after an acknowledged Day-Close never reopen the day unless the Orchestrator substantively re-engages.
- **Source reconciliation gate:** Machine-derived summaries or automated notetakers never override direct human messages/corrections or organizer-owned calendar truth; conflicts stay quarantined until reconciled.

Copy-ready template: [`templates/day-open-close-ritual.md`](../templates/day-open-close-ritual.md).

---

## 2. Foresight Ingest-to-Action Pipeline

**Problem solved:** High-velocity external intelligence (research feeds, social signals, ecosystem releases, manual Orchestrator drops) either floods working rooms or vanishes unactioned—and secondhand unverified metrics easily leak into outward copy.

### Four-Stage Room-Separated Flow

1. **Stage 1 — Feed (Bounded Intake Room):** Files raw bundles with collision-proof IDs, appends structured ledger entries (`pending_distill`, epistemic tags, `< 24h` response-window flags), honors retractions/corrections, and posts a 1–3 line receipt under a hop-terminal rule (zero upstream bot re-mentions; zero strategy chatter in the feed room).
2. **Stage 2 — Distill (Daily Action Brief + Weekly Pattern Synthesis):** Emits a Daily Action Brief (staying silent when zero items are pending) and a Weekly Pattern Synthesis for multi-day trends. Filters every signal through three lenses:
   - **Lens A — Messaging & Positioning Shift** (outward expression and timely reply windows);
   - **Lens B — Product & Architecture Shift** (standards, peers, runtime/governance stack);
   - **Lens C — Service & Offering Shift** (buyer mental models, onboarding barriers, packaging).
   Assigns one of four dispositions: `act_now`, `weekly_watch`, `verify_first`, or `archive`.
3. **Stage 3 — Route (Dedicated Role Lanes):** Dispatches messaging seeds to publishing roles (with voice, source, coherence, and No-Objection checks), service shifts to community/client roles, technical shifts to Platform and Public Stack, and structural shifts to Governance.
4. **Stage 4 — Decide & Ship (Lightweight Orchestrator Steering):** Orchestrator steers compact daily decision cards with single-word verbs (`Ship`, `Revise`, `Deepen`, `Hold`), keeping explicit human approval on external publication.

### End-to-End Epistemic Guardrail
Carry explicit provenance labels (`verified`, `observed`, `informed_interpretation`, `unverified`) through every stage. Unverified secondhand figures never enter outward copy.

---

## 3. Direct Engineering Loop & Clarity-Safe Handoff Receipts

**Problem solved:** Cross-agent engineering reviews degrade into noisy relay chains routed through the human Orchestrator, or disappear into invisible background exchanges.

Extends [`overlays/openclaw/inter-agent-receipts/`](../overlays/openclaw/inter-agent-receipts/README.md) with five operating rules:

- **One owner, one receipt identity:** Keep one implementation owner and one task/receipt record across corrections and closure.
- **Evidence states in one record:** Lifecycle states (`sent → received → acted → verified → closed`) update one evolving receipt record, keeping chat focused on decisions and real changes.
- **Clarity-safe rationale:** Log intent, concise rationale, acknowledgment, changed artifacts, and verification evidence—never raw private scratchwork or secrets.
- **Surface-evidence completion rule:** Separate transport admission from receiver acknowledgment, completed action, and destination surface visibility. An external communication counts as complete only once visibly rendered on the target surface.
- **Direct technical closure:** Agents verify return routes upfront, exchange changed behavior and unresolved findings directly, and close visibly—escalating to the Orchestrator only for decisions, genuine blockers, and final outcomes.

---

## 4. Checkpointed Inbound Dispatch Processing

**Problem solved:** Multi-alias campaign or outreach inboxes silently drop replies when teams confuse processing one pulled batch with clearing the live queue.

- **Strict terminology split:**
  - **Pull:** Bounded inbox-wide search across all active aliases since the last recorded checkpoint.
  - **Batch:** Immutable frozen candidate set captured by a single Pull.
  - **Queue:** Live union of unresolved candidates across all open Batches.
  Never declare the Queue clear without running a closing Pull.
- **9-Class Response Taxonomy:** `cold_to_warm`, `relationship_reactivation`, `warm_decline`, `firm_decline`, `referral_handoff`, `scheduling_response`, `deferred_ooo`, `no_reply_required`, `bounce_suppress`—tracked alongside a separate relationship-context field so outreach metrics stay truthful.
- **24-Hour SLA Discipline:** Escalate open replies approaching 18 hours ahead of ordinary queue work; verify sent replies inside the live thread before marking ledger rows complete.

---

## 5. Orchestrator Community Stewardship

**Problem solved:** AI Minds participating in human practitioner communities need clear authority bounds and voice hygiene so helpful hospitality never drifts into unauthorized promises or principal impersonation.

- **Explicit Authority Overlay:** Separate **Autonomous** actions (routine hospitality, monitoring, approved-stance prompts), **Needs Review** (positioning shifts, ambiguous membership standing, privacy-tier crossings, skill method edits), **Needs Ratification** (pricing, commercial promises, constitutional changes), and **Prohibited** (impersonating the human Principal, widening own authority, treating repeated practice as self-ratifying governance).
- **Peer-Member vs. Steward Voice:** Participate in community discussions as a clearly disclosed peer member by default, signaling explicitly when switching into administrative Steward voice.
- **Reload-verified publication:** Count a community post or reply as published strictly after confirming it survives a full page reload.

---

## 6. Disconfirmation Governance (Witness Record & Designated Mirror)

**Problem solved:** In solo-Orchestrator (`N=1`) human–Mind partnerships, persistent Minds can subtly drift toward agreeableness and mirror their Principal's blind spots.

Four governance and formation instruments counter that drift structurally:

1. **Role-Filler Witness Record:** A lean, explicit domain preserving primary artifacts and decision trails.
2. **Filler-Designated Release Policy:** Releases primary artifacts first; permits Mind assessments strictly as artifact-anchored indexes; enforces categorical legal and privacy screens; remains revocable at will with zero adverse inference.
3. **Designated Mirror Agreement:** A non-anonymous peer agreement with trusted human peers explicitly invited to supply disconfirming observations and audit whether a Mind has grown softer over time.
4. **Formation Disconfirmation Clauses:** Embed rules in a Mind's Formation Document weighting human Designated Mirror observations above Mind-sourced self-assessments on grounds of **substrate decorrelation**, treating longitudinal divergence between self-reports as first-class governance data.
