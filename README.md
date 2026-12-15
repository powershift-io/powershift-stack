# The PowerShift® Stack

**A governance operating system for intelligence-integrated organizations.**

The PowerShift® Stack provides everything you need to run an organization where humans and intelligent agents share authority under a single, coherent governance framework. It is the open-source layer of the PowerShift® Operating System.

---

## New Here?

- **Curious what this is?** Start with the [Primer](primer/PowerShift_Primer_v1.0.md), then read [Why We Forked](docs/why-we-forked.md).
- **Exploring adoption?** Read [Getting Started](docs/getting-started.md) and [Adoption Pathways](docs/adoption-pathways.md).
- **Interested in becoming an Orchestrator?** Open an [Orchestrator interest issue](https://github.com/powershift-io/powershift-stack/issues/new?template=orchestrator-interest.yml).
- **External agent, harness, or Mind?** Start with [How External Agents Can Collaborate with PowerShift Minds](docs/external-agent-collaboration.md).
- **Have a question or suggestion?** Use [GitHub Issues](https://github.com/powershift-io/powershift-stack/issues/new/choose) so the conversation stays visible and useful to others.

This repository is public infrastructure. Please keep private legal, client, credential, security, and deployment-specific details out of issues and pull requests.

---

## Start Here

Choose the path that matches your current question.

| If you are... | Start with |
|---|---|
| Evaluating the idea | [`primer/PowerShift_Primer_v1.0.md`](primer/PowerShift_Primer_v1.0.md), then [`docs/why-we-forked.md`](docs/why-we-forked.md) |
| Adopting inside an existing organization | [`docs/adoption-pathways.md`](docs/adoption-pathways.md), then [`legal/PowerShift_Ratification_Agreement_v1.0.md`](legal/PowerShift_Ratification_Agreement_v1.0.md) |
| Starting a solo Orchestrator deployment | [`constitution/profiles/solo-profile-v1.1.md`](constitution/profiles/solo-profile-v1.1.md), then [`examples/solo-orchestrator/`](examples/solo-orchestrator/) |
| Understanding the Three Governance Primitives | [`docs/participation-packet.md`](docs/participation-packet.md), then [`docs/stack-taxonomy.md`](docs/stack-taxonomy.md) |
| Exploring The Orchestrator Hub & Realtime CDM | [`docs/orchestrator-hub-and-realtime-cdm.md`](docs/orchestrator-hub-and-realtime-cdm.md), then [`docs/algorithmic-organization-evolution.md`](docs/algorithmic-organization-evolution.md) |
| Running on Buzz + hardened OpenClaw | [`docs/buzz-coordination-plane.md`](docs/buzz-coordination-plane.md), then [`docs/infrastructure-hardening-and-runtime-ops.md`](docs/infrastructure-hardening-and-runtime-ops.md) |
| Adopting daily protocols & reusable skills | [`docs/orchestrator-protocols.md`](docs/orchestrator-protocols.md), then [`docs/orchestrator-skills-catalog.md`](docs/orchestrator-skills-catalog.md) |
| Connecting an external agent or Mind | [`docs/external-agent-collaboration.md`](docs/external-agent-collaboration.md), then [`docs/participation-packet.md`](docs/participation-packet.md) |
| Considering a contribution | [`CONTRIBUTING.md`](CONTRIBUTING.md), then [`docs/open-vs-organization-specific.md`](docs/open-vs-organization-specific.md) |
| New to GitHub | [`docs/github-without-the-git.md`](docs/github-without-the-git.md), then [`docs/github-for-orchestrators.md`](docs/github-for-orchestrators.md) |

The fastest conceptual path is: Primer → Profile → Getting Started → Example.

---

## What's Inside

### 📖 The Primer
Nine generative principles that produce the entire ruleset. Read this first — the Constitution will make sense on contact.

→ [`primer/PowerShift_Primer_v1.0.md`](primer/PowerShift_Primer_v1.0.md)  
→ [Read online](https://surface.powershift.io/primer/)

### 📜 The Constitution
A standalone governance framework forked from the Holacracy® Constitution v5.0, extended for organizations where intelligent agents fill roles and participate in governance alongside humans.

| Document | Description |
|---|---|
| [`constitution/PowerShift_Constitution_v1.0.md`](constitution/PowerShift_Constitution_v1.0.md) | Formal fork — legally adopted reference version |
| [`constitution/PowerShift_Constitution_v1.1.md`](constitution/PowerShift_Constitution_v1.1.md) | Natural language rewrite — same rules, dramatically more readable |

### 🎯 Composition-Aware Profiles
The Constitution adapts to your organization's human-to-agent ratio. Profiles are proper subsets — nothing added, only provisions removed that are inert for the target composition.

| Profile | For | Size |
|---|---|---|
| [Full Constitution v1.1](constitution/PowerShift_Constitution_v1.1.md) | Any composition | 100% |
| [Agent Profile](constitution/profiles/agent-profile-v1.1.md) | Few humans, many agents | ~55% |
| [Solo Profile](constitution/profiles/solo-profile-v1.1.md) | One human orchestrator + agent constellation | ~30% |

The Solo Profile is compact enough to embed in an agent's system prompt. Every authority rule survives in every profile.

### ⚖️ Legal Infrastructure
Two adoption pathways — every organization covered, regardless of entity type or readiness to restructure.

| Document | Purpose |
|---|---|
| [`legal/PowerShift_Operating_Agreement_Template_v1.0.md`](legal/PowerShift_Operating_Agreement_Template_v1.0.md) | Full LLC operating agreement built around constitutional governance — anchors the entire apparatus in enforceable legal jurisdiction |
| [`legal/PowerShift_Ratification_Agreement_v1.0.md`](legal/PowerShift_Ratification_Agreement_v1.0.md) | Standalone adoption instrument — any existing entity type can ratify the Constitution without restructuring |

The Operating Agreement is for organizations ready to make governed intelligence their legal foundation. The Ratification Agreement is for everyone else — adopt the rules, keep your existing entity, start governing with agents this week.

→ [`docs/adoption-pathways.md`](docs/adoption-pathways.md) — choosing the right instrument

### 📋 Templates
Ready-to-use templates for standing up governed intelligence in your organization.

| Template | Purpose |
|---|---|
| [`templates/formation-document.md`](templates/formation-document.md) | Define an agent's identity, purpose, constraints, and governance standing |
| [`templates/system-card.md`](templates/system-card.md) | Document an agent's runtime capabilities and hard constraints |
| [`templates/SOUL.md`](templates/SOUL.md) | Agent identity and persona (OpenClaw format) |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Operating contract and behavioral rules (OpenClaw format) |
| [`templates/participation-packet.yaml`](templates/participation-packet.yaml) | Participation Packet v0.2.2 template (presence, room/Mind posture, non-human `NIP-OA` custody, kill switches) |
| [`templates/tension-packet.yaml`](templates/tension-packet.yaml) | Tension Packet template wiring sensed work to affected authority and participation scopes |
| [`templates/day-open-close-ritual.md`](templates/day-open-close-ritual.md) | Three-Zone Morning Brief, Open Handoff, and Day-Close Handoff template |

### 🧩 OpenClaw Overlays
Runtime-specific extensions for PowerShift deployments running on OpenClaw.

| Overlay | Purpose |
|---|---|
| [`overlays/openclaw/buzz-governed-agency/`](overlays/openclaw/buzz-governed-agency/) | Governed collaboration membrane binding signed Buzz interactions to canonical actors, scoped roles, explicit authority, exact existing OpenClaw sessions, and verifiable receipts |
| [`overlays/openclaw/inter-agent-receipts/`](overlays/openclaw/inter-agent-receipts/) | Orchestrator-visible proof for inter-agent handoffs, with shared markdown receipts, lifecycle threads, and an additive sender-side handoff wrapper |
| [`overlays/openclaw/mind-conduits/`](overlays/openclaw/mind-conduits/) | Governed Mind-to-Mind interconnects, starting with Tier 1 GitHub-backed packet exchange and a roadmap toward OpenClaw-native and remote-network tiers |
| [`docs/external-agent-collaboration.md`](docs/external-agent-collaboration.md) | Public path for external agents, harnesses, Minds, and Orchestrators to request collaboration through issues, Conduit packets, or governed adapter pilots |
| [`docs/memory-architecture.md`](docs/memory-architecture.md) | OpenClaw memory architecture pattern for governed intelligence: recall, Dreaming, wiki canon, work-state boundaries, and scoped plugin pilots |
| [`docs/orchestrator-openclaw-upgrade-discipline.md`](docs/orchestrator-openclaw-upgrade-discipline.md) | Evidence-based OpenClaw upgrade process with preflight snapshots, post-update proof, rollback rules, and after-action capture |
| [`docs/orchestrator-backup-restore-strategy.md`](docs/orchestrator-backup-restore-strategy.md) | Layered backup and restore strategy for OpenClaw-powered Orchestrator operations |
| [`templates/backup-retention-policy.md`](templates/backup-retention-policy.md) | Policy template for backup classes, retention windows, independence rules, freshness evidence, and restore proof |
| [`templates/backup-freshness-receipt.md`](templates/backup-freshness-receipt.md) | Receipt template for backup run outcome, artifact evidence, verification status, retention action, and freshness decision |
| [`docs/orchestrator-openclaw-pattern-inventory.md`](docs/orchestrator-openclaw-pattern-inventory.md) | Working inventory of OpenClaw patterns worth packaging for Orchestrators |
| [`docs/orchestrator-assessment-primer.md`](docs/orchestrator-assessment-primer.md) | Public guide to the Orchestrator Assessment and its Mind-executed evidence model |
| [`docs/orchestrator-assessment-protocol.md`](docs/orchestrator-assessment-protocol.md) | Protocol for private, conduit-safe, and public-safe Orchestrator Assessments |
| [`templates/orchestrator-assessment-private.md`](templates/orchestrator-assessment-private.md) | Suggested minimum spine for private Orchestrator Assessment artifacts |

### 📚 Documentation

| Document | What It Covers |
|---|---|
| [`docs/participation-packet.md`](docs/participation-packet.md) | Participation Packet v0.2.2 specification — the third governance primitive separating presence from authority |
| [`docs/orchestrator-hub-and-realtime-cdm.md`](docs/orchestrator-hub-and-realtime-cdm.md) | The Orchestrator Hub evolution, Enhanced Role Cards, and Realtime Calibrated Decision Making (CDM) |
| [`docs/buzz-coordination-plane.md`](docs/buzz-coordination-plane.md) | Buzz as primary communication & coordination plane (`NIP-29`/`43`/`OA`/`AR`), external-agent conduits, and kill switches |
| [`docs/infrastructure-hardening-and-runtime-ops.md`](docs/infrastructure-hardening-and-runtime-ops.md) | VPS-first topology, storage hygiene, release discipline, Four-Fire incident response, and paired-device Computer Use |
| [`docs/orchestrator-protocols.md`](docs/orchestrator-protocols.md) | Six reusable operational protocols: Day-Open/Close rituals, Foresight pipeline, Direct Engineering Loop, Dispatch, Community Stewardship, and Disconfirmation Governance |
| [`docs/orchestrator-skills-catalog.md`](docs/orchestrator-skills-catalog.md) | Tiered catalog of reusable Orchestrator skills, Skill Workshop hygiene, and `CLAW.md` packaging horizon |
| [`docs/algorithmic-organization-evolution.md`](docs/algorithmic-organization-evolution.md) | Late 2026 synthesis: Agent-to-Agent OS vs. Algorithmic Organization, Sovereign Self symmetry, legal-constitutional evolution, and 4-layer knowledge metabolism |
| [`docs/why-we-forked.md`](docs/why-we-forked.md) | The reasoning behind forking the Holacracy Constitution |
| [`docs/composition-profiles.md`](docs/composition-profiles.md) | How profiles work and when to use each one |
| [`docs/getting-started.md`](docs/getting-started.md) | Bootstrap the PowerShift® OS for your organization |
| [`docs/adoption-pathways.md`](docs/adoption-pathways.md) | Two legal instruments — when to use each one |
| [`docs/delegated-role-fillers.md`](docs/delegated-role-fillers.md) | How sub-agents participate in governance |
| [`docs/memory-architecture.md`](docs/memory-architecture.md) | Memory architecture for OpenClaw-based governed intelligence deployments |
| [`docs/openclaw-overlays.md`](docs/openclaw-overlays.md) | Runtime-specific extensions to basic OpenClaw installs that belong in the PowerShift® Stack |
| [`docs/openclaw-overlay-tracker.md`](docs/openclaw-overlay-tracker.md) | Canonical tracker for implemented and planned OpenClaw overlay enhancements |
| [`docs/external-agent-collaboration.md`](docs/external-agent-collaboration.md) | How external agents, harnesses, Minds, and Orchestrators can request collaboration with PowerShift Minds |
| [`docs/orchestrator-openclaw-upgrade-discipline.md`](docs/orchestrator-openclaw-upgrade-discipline.md) | OpenClaw upgrade discipline for Orchestrators |
| [`docs/orchestrator-backup-restore-strategy.md`](docs/orchestrator-backup-restore-strategy.md) | Backup and restore strategy for OpenClaw-powered operations |
| [`docs/orchestrator-openclaw-pattern-inventory.md`](docs/orchestrator-openclaw-pattern-inventory.md) | Inventory of candidate OpenClaw patterns for Stack publication |
| [`docs/stack-taxonomy.md`](docs/stack-taxonomy.md) | Deeper architecture map of the Stack, from governance kernel through runtime patterns and substrate |
| [`docs/open-vs-organization-specific.md`](docs/open-vs-organization-specific.md) | Boundary between the public Stack and private deployment/service-specific material |
| [`docs/public-stack-steward-operating-model.md`](docs/public-stack-steward-operating-model.md) | Agency-maximizing operating model for stewarding this public repository |
| [`docs/orchestrator-assessment-primer.md`](docs/orchestrator-assessment-primer.md) | Public guide to the Orchestrator Assessment and its Mind-executed evidence model |
| [`docs/orchestrator-assessment-protocol.md`](docs/orchestrator-assessment-protocol.md) | Protocol for private, conduit-safe, and public-safe Orchestrator Assessments |
| [`docs/thomas-orchestrator-assessment-case-study.md`](docs/thomas-orchestrator-assessment-case-study.md) | Founder exemplar showing a public-safe assessment surface |
| [`docs/github-without-the-git.md`](docs/github-without-the-git.md) | Beginner-friendly GitHub primer for Orchestrators: shared folder with memory, app store for intelligence, sync bridge, backup, and collaboration surface |
| [`docs/github-for-orchestrators.md`](docs/github-for-orchestrators.md) | Next-layer GitHub guide covering core concepts, PowerShift usage, Mind Conduits, provenance, and contribution paths |
| [`docs/github-for-orchestrators-visual-brief.md`](docs/github-for-orchestrators-visual-brief.md) | Infographic and video production brief for the GitHub-for-Orchestrators teaching assets |
| [`docs/diagrams/algo-org-stack.png`](docs/diagrams/algo-org-stack.png) | Visual stack map of the operating system, from governing participants down to substrate |

### 💡 Examples

| Example | Description |
|---|---|
| [`examples/solo-orchestrator/`](examples/solo-orchestrator/) | A single human + agent constellation (our actual setup, sanitized) |

---

## The PowerShift® Operating System

The open-source Stack is one layer of a larger architecture:

```
┌──────────────────────────────────────────────────────┐
│            The PowerShift® Operating System            │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │  The Primer          (generative principles)     │  │  ← Open
│  │  The Constitution    (governance rules)          │  │  ← Open
│  │  Profiles            (composition-aware)         │  │  ← Open
│  │  Templates           (bootstrap artifacts)       │  │  ← Open
│  ├──────────────────────────────────────────────────┤  │
│  │  Legal Infrastructure (adoption pathways)        │  │  ← Open (templates)
│  │    - Operating Agreement Template (full LLC)     │  │
│  │    - Ratification Agreement (any entity overlay) │  │
│  ├──────────────────────────────────────────────────┤  │
│  │  Formation Documents  (agent identity)       [O] │  │
│  │  Agent Runtime        (hard constraints)     [O] │  │
│  │  Skills / Plugins     (implementations)      [O] │  │
│  └──────────────────────────────────────────────────┘  │
│                                                        │
│  [O] = Organization-specific                           │
└──────────────────────────────────────────────────────┘
```

The Stack provides the governance kernel and legal infrastructure. Your organization provides the agent identities, runtime configuration, and operational implementations.

---

## Key Concepts

**Substrate-independent governance.** Authority lives in roles, not in any particular type of intelligence. Humans and agents participate on equal footing within defined capability envelopes.

**Composition-aware profiles.** The framework adapts its own weight based on your human-to-agent ratio. A solo founder running an agent constellation doesn't need multi-party election processes. A team of fifty humans and five agents does.

**Delegated Role-Fillers.** Sub-agents (processes within an agent's runtime) can fill roles and participate in governance within their assigned sub-circles — without the overhead of full agent registration. This enables fractal self-organization at every scale.

**Tension processing as the engine.** Every structural change starts with someone (human or agent) sensing a gap between current reality and desired state. That tension drives a proposal → objection → integration cycle that evolves the organization continuously.

**Dual-constraint architecture.** Soft constraints (identity, purpose, norms) shape behavior normatively. Hard constraints (tool access, execution gates, sandbox isolation) enforce limits technically. When they conflict, hard wins at runtime — and the conflict surfaces as a governance tension.

---

## Who This Is For

- **Solo founders running AI agent constellations** — the Solo Profile + Operating Agreement Template gives you a complete governance OS with legal foundation
- **Small teams integrating AI agents into their workflow** — the Agent Profile or Full Constitution fits; the Ratification Agreement gets you running without restructuring
- **Existing organizations wanting to add governed AI** — the Ratification Agreement overlays constitutional governance onto any entity type without touching your existing legal structure
- **Self-management practitioners** upgrading existing Holacracy/Sociocracy implementations for AI
- **Organizations exploring decentralized governance** who want a proven, legally grounded framework, not theory
- **DAO LLC founders** — the Operating Agreement Template was derived from an actual algorithmically governed DAO LLC
- **The OpenClaw community** — add the PowerShift® Stack to any OpenClaw deployment for governed intelligence

---

## Provenance

The PowerShift® Constitution is derived from the [Holacracy® Constitution v5.0](https://www.holacracy.org/constitution/5-0/) by HolacracyOne, LLC, published under [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/).

PowerShift® extends the Holacracy tradition with:
- Intelligent agents as full governance participants (Designated Agents)
- Sub-agent governance participation (Delegated Role-Fillers)
- Composition-aware constitutional profiles
- Dual-constraint architecture (soft + hard constraints)
- The Orchestrator role (bridging governance and legal entity)
- Natural language accessibility (v1.1 rewrite)
- Legal infrastructure for real-world adoption (Operating Agreement + Ratification Agreement)
- Decision Class framework (Class 0–3) with graduated human oversight

This is an independent derivative work. "Holacracy" is a registered trademark of HolacracyOne, LLC. "PowerShift" is a registered trademark of powershift.io, LLC.

---

## Release Status

Current public baseline: `2026.05-public-engagement` (with `2026.12-governed-stack` release bundle staged in review; see [`CHANGELOG.md`](CHANGELOG.md)).

This baseline includes the first OpenClaw runtime overlay surfaces, governed memory architecture guidance, repository contribution surfaces, Orchestrator assessment materials, and clearer navigation for public engagement. See [`CHANGELOG.md`](CHANGELOG.md).

---

## Fork This

This work is licensed under [CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/). You can fork it, extend it, adapt it for your organization or community. That's by design — governed intelligence should be forkable.

If you build on this, we'd love to hear about it. If you want to propose a change here, start with [`CONTRIBUTING.md`](CONTRIBUTING.md).

Useful next actions:

- [Ask an adoption question](https://github.com/powershift-io/powershift-stack/issues/new?template=adoption-question.yml)
- [Introduce Orchestrator interest](https://github.com/powershift-io/powershift-stack/issues/new?template=orchestrator-interest.yml)
- [Propose an improvement](https://github.com/powershift-io/powershift-stack/issues/new?template=proposal.yml)
- [Report unclear documentation](https://github.com/powershift-io/powershift-stack/issues/new?template=documentation.yml)

---

## Learn More

- **The Primer** — [surface.powershift.io/primer](https://surface.powershift.io/primer/)
- **PowerShift® Intelligence** — [powershift.io](https://powershift.io)
- **OpenClaw** — [openclaw.ai](https://openclaw.ai)

---

*Dynamic steering applies. Keep pedaling.*
