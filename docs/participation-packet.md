# Participation Packet Specification (v0.2.2)

**Status:** specification v0.2.2 (live relay `NIP-OA`, `NIP-29`, and `NIP-AR` enforcement verified; Hub automated Git writeback and OKF-Wiki enforcement pilot next)
**Layer:** Compilation & Binding Layer (Third Governance Primitive)
**Audience:** Orchestrators, Circle Leads, Platform Engineers, and Sovereign Minds

---

## Why a Third Governance Primitive

Early Algorithmic Organization deployments separated **Tension Packets** (sensed gaps and work) from **Authority Packets** (delegated decision and execution rights). Expanding into multi-party environments—prospective Orchestrators, short-term project collaborators, community members, bootstrap clients, and external specialist agents—exposed a missing boundary.

Many actors need bounded presence in a room, a channel, or a knowledge projection while holding **zero** organizational role authority. Without a dedicated primitive for presence and surface posture:

- chat room membership gets mistaken for Mind activation rights or delegated authority;
- cryptographic owner attestation for non-human agents gets confused with permission to decide, spend, publish, or deploy;
- multi-tenant knowledge vaults lack a fail-closed projection contract;
- outside contacts entering an ecosystem risk polluting authenticated application user tables or keeping silent zombie access after an engagement closes.

The **Participation Packet** closes this gap. It is a versioned, sourceable, revocable access posture for a known actor in a bounded environment. It answers one exact question:

> **Who may be present in which environment, in what posture, with what communication, Mind, context, and projection access?**

---

## Four-Object Separation

PowerShift® keeps four distinct concerns strictly separated so presence, relationship history, sensed work, and authority never blur together:

| Object | Core Question | Primary Steward | Boundary Rule |
|---|---|---|---|
| **Participation Packet** *(3rd Primitive)* | Where and how may this actor be present, communicate, activate Minds, and view projections? | Environment Steward / Platform | Compiles one-way into relay, runtime, Hub, and knowledge filters. **Never grants governed action authority.** |
| **Authority Packet** *(1st Primitive)* | What may this role or actor decide, execute, approve, commit, spend, publish, deploy, or bind? | Governing Circle / Constitutional Record | Compiles constitutional lineage (charter, circle, role, purpose, domains, accountabilities, policies) into machine-legible permission bounds and execution overlays. |
| **Tension Packet** *(2nd Primitive)* | What sensed gap, operational need, evidence, or opportunity is moving through the system? | Sensing Actor / Receiving Process | Captures structured intake and routes it to tactical work, governance evolution, role design, or source gaps. References Participation Packets for visibility and Authority Packets for decision rights. |
| **Relationship Backgrounder / Person Pack** *(Adjacent Context Layer)* | Who is this party to the ecosystem, and what history or hospitality sensitivities matter? | Hospitality / Relationship Steward | Informs packet preparation via an opaque off-relay pointer (`backgrounder_ref`). Never acts as an allowlist, never grants access, and never projects onto relays or public surfaces. |

---

## Non-Negotiable Architectural Invariants

1. **Versioned Git (or Governed Record) Is the Sole Authoritative Store.**
   Canonical Participation Packets live in version-controlled Git repositories (or governed Hub records backed by Git writeback). Closed Nostr/Buzz relays are cryptographic enforcement planes, drift sensors, native proof surfaces, and optional hash-anchored receipt ledgers—never confidential databases for full packets or relationship notes.

2. **Presence ≠ Activation ≠ Custody ≠ Authority.**
   - `NIP-29` room membership (`kind: 39002`) proves room presence only.
   - Runtime allowlists (`openclaw_allow_from`, `openclaw_require_mention`, `allowed_minds`, `max_mesh_hops`) independently control whether a Mind wakes or responds.
   - `NIP-OA` owner attestation proves non-human keypair custody and human accountability only.
   - `authority_boundary.grants_action_authority` must always remain `false` (auditors fail closed with `AUTHORITY_CONFLATION` if set to `true`).

3. **Ecosystem Entry ≠ Platform Authentication Provisioning.**
   Entering an ecosystem creates a canonical Participation Packet (`canonical_actor_id` + verified `buzz_pubkey`) in the packet registry. It does **not** create an authenticated Hub login or application database user.
   - When `surfaces.hub.authenticated_access` is `none`, `actor_identifiers.hub_actor_id` must remain `null`.
   - Promoting an actor above `none` requires an escalated superseding packet revision that issues a revocable access grant while preserving historical actor identity (revoking access never erases governance lineage).
   - Non-human Minds and specialist agents never receive synthetic human login accounts; they bind through a dedicated runtime-identity seam keyed to `canonical_actor_id` and their verified `buzz_pubkey`.

4. **Hub Awareness Without Hub Login.**
   The Orchestrator Hub can render ecosystem-wide participation posture (roster, expiry countdowns, drift status, `NIP-OA` badges) read-only from sanitized Seam 3 feeds (Git registry + hash-anchored `nip-ar` receipts) without provisioning logins or granting Hub access.

5. **Compartmentalized Knowledge Projection (`surfaces.okf_wiki`).**
   Knowledge visibility uses explicit compartment filters aligned with an 8-tier privacy model (`public`, `internal`, `community`, `tenant`, `client`, `prospect`, `personal`, `restricted`): `allowed_classifications`, `allowed_scopes` (such as `community:orchestrators` or `tenant:<id>`), `hydration_allowed: false` (blocking silent global embedding leakage), and `fail_closed: true`.

6. **Engineered Around Relay Protocol Absences (`NIP-40` and `NIP-09`).**
   - Baseline Buzz relays do not auto-expire memberships via `NIP-40`. Time-bound expiry must be enforced by a scheduled external compiler reconciler (paired with `NIP-OA` `created_at<UNIX_TS>` conditions as a cryptographic backstop for non-humans).
   - Baseline relays reject client-side `NIP-09` (`kind: 5`) deletion. This preserves audit history: revocation removes future access (`NIP-29` `kind: 9001`, `NIP-43` removal, runtime allowlist stripping, Hub grant revocation, `nip-ar` `op=delete`) while keeping historical proof receipts intact.

---

## Lifecycle State Machine & Two-Gate Promotion

```text
draft ──(Gate 1: Approval Tier)──▶ proposed ──(Gate 2: Cryptographic Proof)──▶ active
                                                                                │  ▲
                                                                  (suspend)     ▼  │  (reinstate)
                                                                             suspended
                                                                                │
                                                                                ▼
                                                                 expired | revoked | superseded
```

### Gate 1: `draft → proposed` (Approval Tier Routing)

- **Environment Steward (routine template):** Authorized for `prospective_orchestrator`, `professional_collaborator` (including `collaborator-lite`), and `community_participant` strictly within pre-ratified guardrails (unlisted or open community rooms, `hub: none`, `okf_wiki` at `none` or `public`, `openclaw_require_mention: true`).
- **Engine Room / Orchestrator Escalation (mandatory):** Required for `existing_orchestrator`, `bootstrap_client`, and `mind_agent_bot_role`, and for any exception requesting Hub access above `none`, OKF clearance above `public`, or `openclaw_require_mention: false`.
- **Stage Transitions Prevent Privilege Creep:** Moving across stakeholder classes requires a superseding packet revision, destination-tier approval, and fresh cryptographic proof for newly added surfaces.

### Gate 2: `proposed → active` (Native Cryptographic Proof)

Screenshots and admin proxies are prohibited as proof of identity ownership:

1. The compiler generates a single-use `challenge_nonce` (for example, `ppkt-proof-<short-id>-<random-8hex>`).
2. The actor signs and posts a native `kind: 9` message from **their own client** inside the target room containing that nonce.
3. The verifier validates offline: `event.kind === 9`, `event.pubkey === buzz_pubkey`, matching room `h` tag, matching nonce, and valid BIP-340 Schnorr signature.
4. For non-human actors (`mind_agent_bot_role`), live `NIP-OA` `kind: 0` profile attestation against `custody.owner_pubkey` and active condition bounds is mandatory before leaving `draft`.

---

## Stakeholder Classes & Standing Review Cadences

| `stakeholder_class` | Default Posture | Approval Tier | Cadence & Expiry | Default Context & Knowledge Boundary |
|---|---|---|---|---|
| `prospective_orchestrator` | `sandbox_participant` | Environment Steward | 30d check-in; mandatory `expires_at` (30–90d) | `okf_wiki: none` / `["public"]`; `backgrounder: none` or `summary_only` |
| `professional_collaborator` | `project_collaborator` | Environment Steward | Milestone check; mandatory `expires_at` (30–60d default, 90d hard cap) | Project scope only; `collaborator-lite` locks Hub, OKF, Mind access, and backgrounder off |
| `community_participant` | `community_discovery` | Environment Steward | 90d community sweep | `["public"]` only; `backgrounder: none`; Mind activation off |
| `existing_orchestrator` | `sovereign_operator` | Engine Room / Orchestrator | 90d light hash/posture check + annual full review | Scoped OKF compartments; zero cross-tenant leakage |
| `bootstrap_client` | `service_transition` | Engine Room / Orchestrator | 30d review + mandatory sovereignty handover | Tenant-isolated scope (`tenant:<id>`) |
| `mind_agent_bot_role` | `scoped_non_human` | Engine Room / Orchestrator | 30d operational review (7d pilot `NIP-OA` TTL where used) | Mandatory `custody` block (`NIP-OA`, 4-layer kill switches, `max_mesh_hops`) |

### The `collaborator-lite` Preset

For fast, low-friction unlisted project rooms, the `collaborator-lite` preset locks an external participant into a fail-closed minimal envelope eligible for routine Environment Steward approval:

- `dm_policy: none`, `visibility: unlisted`, `openclaw_allow_from: false`, `mind_access.allowed_minds: []`
- `surfaces.hub.authenticated_access: none`, `surfaces.okf_wiki.projection_scope: none`, `hydration_allowed: false`
- `context_access.relationship_backgrounder: none`, `backgrounder_ref: null`
- Mandatory `duration.expires_at` (30–60 days default, **90-day hard cap**), named `steward.sponsor` (receiving a 7-day pre-expiry reminder), and native `kind: 9` nonce proof.

---

## Non-Human Custody & Four-Layer Kill Switches

Every packet with `stakeholder_class: mind_agent_bot_role` must include a `custody` block declaring:

- `owner_pubkey`: 64-character hex pubkey of the accountable human Principal;
- `nip_oa_required: true` and `nip_oa_conditions` (`""` reserved for persistent Sovereign Minds; `created_at<UNIX_TS>` for pilot or specialist bots);
- `auth_tag_secret_ref`: secret-vault pointer only (never the raw `authTag` or owner `nsec`);
- `key_custody_boundary`: where the agent key lives (`openclaw_secret_store`, `1password_exec`, `buzz_desktop_local`, or `external_conduit`);
- `kill_switches`: four independent stop controls (`turn_stop`, `operational_pause`, `technical_pause`, `relay_revocation`).

The human Principal's personal `nsec` never resides on a server, gateway, or conduit. Signing happens locally on the Principal's own device over `SHA-256("nostr:agent-auth:<agent_pubkey_hex>:<conditions>")`.

---

## Relay Projection Hygiene & Opaque Review Triggers

### Strictly Prohibited On-Relay Fields

Every compiler, receipt publisher, and Hub projection snapshot must strip these six fields before leaving private canonical storage:

- `context_access.relationship_backgrounder`
- `context_access.backgrounder_ref`
- `actor_identifiers.hub_user_id`
- `actor_identifiers.email_hash`
- `source_refs`
- `offboarding.revocation_reason`

### Opaque Hospitality & Drift Triggers

- **Passive hash-drift watch:** Compares the live SHA-256 hash of a referenced backgrounder or Person Pack against `backgrounder_ref.sha256` and emits `backgrounder_changed_review_due` without reading or logging prose content.
- **Active opaque trigger enum:** `relationship_posture_shift`, `sensitivity_boundary_change`, `stage_transition`, `engagement_end_or_pause`, and `steward_safety_hold` (immediate `active → suspended` transition pending private review; rationale stays out of packet YAML and off-relay).

---

## Copy-Ready Template

Use [`templates/participation-packet.yaml`](../templates/participation-packet.yaml) as the starter specification for human participants, `collaborator-lite` rooms, and non-human Minds or specialist agents.

---

## Current Verification Posture

- **Verified live (M1–M3):** Canonical Git packet registry and read-only drift/hash auditor against live `kind: 39002`, `kind: 0` `NIP-OA`, runtime allowlists, and backgrounder hashes; fail-closed BIP-340 Schnorr `NIP-OA` enforcement with negative-case rejection; unlisted steward-room `nip-ar` (`kind: 45010`) PII-free receipt lifecycle (`create → update → delete`) and outsider `NIP-42` denial.
- **Next implementation seam (M4):** Hub server-side `HubRuntimeIdentityBindingSeam` migration, automated Hub → Git PR writeback, and fail-closed OKF-Wiki projection enforcement pilot.
