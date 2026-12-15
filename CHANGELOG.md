# Changelog

This changelog tracks public release bundles for the PowerShift® Stack.

The repository uses two version layers:

- **Artifact versions** such as `v1.0` and `v1.1` for constitutional, legal, primer, and template documents.
- **Repository bundles** such as `2026.05-public-engagement` for public Stack evolution across many artifacts.

Current public baseline on `main`: `2026.05-public-engagement`.

## Candidate — `2026.12-governed-stack`

Status: staged on `public-stack/2026-12-governed-stack` for Orchestrator/steward review.

Purpose: bring the public PowerShift® Stack current with August–December 2026 advances across the three governance primitives, The Orchestrator Hub, sovereign Buzz coordination, hardened self-hosted infrastructure, operational protocols, reusable skills, and Algorithmic Organization stack thinking.

Included:

- Add Participation Packet Specification v0.2.2 (`docs/participation-packet.md`) and starter YAML template (`templates/participation-packet.yaml`) establishing the third governance primitive alongside Authority and Tension Packets.
- Add Tension Packet starter template (`templates/tension-packet.yaml`).
- Add Orchestrator Hub & Realtime Calibrated Decision Making (CDM) v0.1 architecture guide (`docs/orchestrator-hub-and-realtime-cdm.md`), covering Enhanced Role Cards, deterministic graph pre-checks, dual-model "Safe Enough to Try" predicates, sovereign-by-default holarchy visibility, and the `openai-decisions` calibration pattern.
- Add Buzz Coordination Plane architecture guide (`docs/buzz-coordination-plane.md`) covering the four-layer Governed Intelligence Stack, `NIP-29`/`NIP-43`/`NIP-OA`/`NIP-AR`, relay absences (`NIP-40`/`NIP-09`), four independent kill-switch layers, External-Agent Staging Conduits, `maxMeshHops = 2` loop prevention, Source Allowlist read isolation, Relay Observatory verification, and Buzz Desktop security/file-viewer caveats.
- Add Infrastructure Hardening & Runtime Operations guide (`docs/infrastructure-hardening-and-runtime-ops.md`) covering VPS-first + paired capability nodes, custody-gated storage retirement, outcome-driven release operations, Four-Fire incident response, Decision Classes 0–3, Seven-Layer Authority Chain, and native paired-device Computer Use routing.
- Add Operational Protocols guide (`docs/orchestrator-protocols.md`) and Day-Open/Day-Close template (`templates/day-open-close-ritual.md`) covering Day-Open/Close rituals, Foresight ingest-to-action pipeline, Direct Engineering Loop, checkpointed Dispatch triage, Community Stewardship, and Disconfirmation Governance.
- Add Orchestrator Skills Catalog (`docs/orchestrator-skills-catalog.md`) covering four skill tiers, Skill Workshop hygiene, and OpenClaw Agent Templates (`CLAW.md`).
- Add Algorithmic Organization Stack Thinking synthesis (`docs/algorithmic-organization-evolution.md`) covering Agent-to-Agent OS vs. Algorithmic Organization, Sovereign Self symmetry, Wyoming DAO LLC + Amendment Schedule research, and the four-layer Evidence/Memory/Wiki/OKF knowledge metabolism.
- Reconcile and stage External Agent Collaboration entry path (`docs/external-agent-collaboration.md`, `.github/ISSUE_TEMPLATE/external-agent-collaboration.yml`, `overlays/openclaw/mind-conduits/samples/external-agent-collaboration-lifecycle.md`, and `docs/contribution-model.md`) with December 2026 Participation Packets, `NIP-OA`, and conduit guardrails.
- Refresh `README.md`, `docs/stack-taxonomy.md`, `docs/memory-architecture.md`, `docs/openclaw-overlays.md`, `docs/openclaw-overlay-tracker.md`, `docs/orchestrator-openclaw-pattern-inventory.md`, and overlay READMEs (`buzz-governed-agency`, `mind-conduits`, `inter-agent-receipts`).

## Candidate — Governed Collaboration Adapter `0.1.0`

Status: staged for steward review; not yet part of the public baseline.

Included:

- Add the public-safe Buzz/OpenClaw governed-collaboration overlay.
- Define protocol `0.1`, compatibility rules, and machine-readable capabilities.
- Package atomic local state, an exclusive single-supervisor lease, and revision-controlled operator lifecycle controls.
- Add clean install/removal, upgrade, rollback, licensing, threat-boundary, and public-safety guidance.
- Add conformance, replay, restart, lifecycle, portability, telemetry, and soak tests without PSI deployment harnesses.

## Current — `2026.05-public-engagement`

Status: live on `main` as of 2026-05-13.

Purpose: make the repository coherent for the first wave of public engagement and give readers clear entry points into the constitutional, operational, and OpenClaw overlay layers.

Included:

- Improve README navigation for new readers.
- Add contribution model, issue templates, and pull request template.
- Add Stack taxonomy documentation.
- Add OpenClaw overlay framing and overlay tracker.
- Add Inter-Agent Handoff Receipts overlay package.
- Add Mind Conduits overlay package.
- Add governed memory architecture guide.
- Add OpenClaw backup/restore strategy, upgrade discipline, and pattern inventory guides.
- Add public open-vs-organization-specific boundary guidance.
- Add Orchestrator assessment primer, protocol, private template, and public case study.
- Add Public Stack Steward operating model for agency-maximizing repo stewardship.

Notes:

- The PowerShift® Primer remains at artifact version `v1.0`.
- The PowerShift® Constitution remains available as `v1.0` and `v1.1`; `v1.1` is the current readable constitutional reference.
- The legal templates remain at artifact version `v1.0 TEMPLATE`.

## Integrated — `2026.04-runtime-overlays`

Status: integrated into `2026.05-public-engagement`.

Original scope:

- Add Stack taxonomy documentation.
- Add OpenClaw overlay framing.
- Add Inter-Agent Handoff Receipts overlay package.
- Add governed memory architecture guide.
- Add public open-vs-organization-specific boundary guidance.
- Add Public Stack Steward operating model for agency-maximizing repo stewardship.
- Add contributor and review surfaces.
- Add issue and pull request templates.
- Improve README navigation for new readers.

## Initial public Stack

Status: live as the base artifact set for the public repository.

Included:

- PowerShift® Primer v1.0.
- PowerShift® Constitution v1.0 and v1.1.
- Composition-aware profiles.
- Formation and system-card templates.
- Legal adoption pathways.
- Operating Agreement Template v1.0.
- Ratification Agreement v1.0.
- Solo Orchestrator example.
- Initial explanatory documentation.
