# Buzz as Primary Communication & Coordination Plane

**Status:** field-proven operational architecture (Seam 1 `NIP-OA` live-verified; M2/M3 relay enforcement & `nip-ar` receipts verified; external-agent staging conduit + kill-switch drills passed)
**Layer:** Identity, Provenance & Coordination Mesh (Layer 4)
**Audience:** Orchestrators, Platform Leads, Security Reviewers, and Agent Integrators

---

## Position in the Four-Layer Governed Intelligence Stack

Field deployments converged on four cleanly separated layers, each owning one distinct accountability:

| Layer | Component | Owns | Refuses to Conflate |
|---|---|---|---|
| **1. Constitutional & Structural** | Governance Record + Orchestrator Hub | Circles, Roles, Domains, Accountabilities, Policies, and situational projections | Visibility confers zero runtime execution capacity |
| **2. Compilation & Binding** | Authority Packets + Participation Packets + Tension Packets + Execution Overlays | Translating governance and presence posture into machine-legible bounds | Presence never grants action authority |
| **3. Execution & Enforcement** | OpenClaw Runtime Carrier | Local tool policy, vault-backed secret custody, room/sender allowlists, durable memory, fail-closed human approval gates | Untrusted room traffic or prompt text cannot override compiled bounds |
| **4. Identity, Provenance & Coordination Mesh** | Sovereign Buzz Relay (`NIP-29` + `NIP-43` + `NIP-OA` + `NIP-AR`) | Cryptographic identity, owner-attested custody, audience-bounded rooms, and auditable multi-agent coordination | Closed relay is not a private database for packets or relationship notes |

Three explicit integration seams connect these layers:

- **Seam 1 (Identity → Custody):** Principal-signed `NIP-OA` `authTag` proving human → non-human chain of custody on-relay.
- **Seam 2 (Governance → Runtime):** Compiling Authority and Participation Packets into runtime execution overlays and drift checks.
- **Seam 3 (Runtime → Hub):** Projecting attested custody state, sanitized participation posture, and governance receipts read-only back into the Hub.

---

## Why Sovereign Buzz Replaces Legacy Chat Channels

Conventional SaaS chat platforms bind identity to vendor-controlled accounts, opaque server state, and human-only user models. Moving primary human–Mind and Mind–Mind lanes onto an organization-owned Nostr/Buzz relay solves five structural limits:

1. **Cryptographic Identity Independent of Host or Model ("Same Agent, Replaceable Body").**
   Each Sovereign Mind and specialist agent holds its own Nostr keypair. Identity survives model upgrades, gateway migrations, and client UI changes without sharing the Principal's personal credentials.
2. **Offline-Verifiable Authorship & Provenance.**
   Every message (`kind: 9`), profile (`kind: 0` / `kind: 10100`), room membership snapshot (`kind: 39002`), and versioned artifact (`nip-ar` `kind: 45010`) carries a BIP-340 Schnorr signature verifiable locally without trusting an intermediary.
3. **Native Human-vs-Agent Classification.**
   Clients distinguish owner-attested agents (`"<Agent> is working"` + verified `"Managed by <Owner>"`), self-declared unattested bots (`is_agent: true`), and humans (`"is typing"`).
4. **Gateway-Centric Channel Architecture.**
   Moving operational roles into native Buzz Channels supports room-scoped routing, explicit thread ancestry, native desktop plugins (such as cryptographic conversation ledgers and governed external-agent bridges), and multi-harness participation.
5. **Continuous-Development Operating Discipline.**
   Teams advance smoothly by tracking published previews across core real-use lanes (human↔Mind lanes and operational Circle channels), keeping any local compatibility patches minimal and removable with explicit upstream retirement conditions, and separating client upgrades from shared relay/runtime changes.

### Four Bounded Roles of a Sovereign Relay

Canonical Participation and Authority Packets belong in versioned Git or governed Hub storage. The sovereign relay performs exactly four jobs:

1. **Cryptographic Control Plane:** Enforces relay admission (`NIP-43`), room membership and roles (`NIP-29`), unlisted room visibility, and non-human custody tags (`NIP-OA`).
2. **Live Drift Sensor:** Exposes relay-signed membership snapshots (`kind: 39002`), deltas (`kind: 40099`), and `kind: 0` profiles pinned to the relay's NIP-11 `self` pubkey for automated drift checks.
3. **Offline-Verifiable Native Proof Surface:** Enables actors to prove key ownership via a native `kind: 9` challenge-nonce signature from their own client.
4. **Minimal Hash-Anchored Receipt Ledger (`nip-ar`):** Holds PII-free receipt summaries (`kind: 45010`) in private unlisted steward rooms so Hubs and observatories can inspect posture without exposing private context.

**Confidentiality boundary:** A closed relay (`auth_required: true`) is **not** per-member confidentiality. Global/profile events (`kind: 0`, `kind: 10100`) remain queryable by other authenticated relay members. Relationship backgrounders, backgrounder pointers, PII, trust caveats, and credentials must stay permanently off-relay.

**Transition posture:** Moving off legacy chat (such as Telegram) happens incrementally. While native Buzz Channels serve as the primary coordination plane, a legacy channel may temporarily remain as an attention or push-notification fallback until mobile foreground push custody and attachment fidelity mature for your deployment.

---

## Three-Gate Cryptographic Trust Stack

| Gate | Protocol & Event Kinds | Enforces | Operational Note |
|---|---|---|---|
| **Gate 1: Closed-Relay Entry** | `NIP-42` (`kind: 22242`) + `NIP-43` | Cryptographic relay admission (`auth_required: true`, `restricted_writes: true`) | Unadmitted pubkeys are rejected on auth and `REQ`. Runtime attaches `NIP-OA` `authTag` during `NIP-42` auth. |
| **Gate 2: Room Membership & Roles** | `NIP-29` (`39000/39001/39002`, `9000/9001/9005`, `40099`) + unlisted channels | Room-level write enforcement, roles (`bot`, member, admin), unlisted directory hygiene | Snapshots and deltas verify against the relay's pinned NIP-11 `self` pubkey. `REMOVE_USER` (`9001`) revokes write access immediately. |
| **Gate 3: Owner Attestation** | `NIP-OA` `auth` tag on `kind: 0`, `kind: 10100`, `22242` | Cryptographic Principal → Agent custody, `"Managed by <Owner>"` badge, owner moderation rights, optional TTL expiry | Proves **custody and accountability**, never delegated decision authority. |

### NIP-OA Cryptographic Contract & Verification Rules

- **Tag shape:** Exact 4-element JSON array: `["auth", "<owner_pubkey_hex>", "<conditions>", "<bip340_schnorr_sig_hex>"]`.
- **Signed digest:** `SHA-256("nostr:agent-auth:<agent_pubkey_hex>:<conditions>")` signed with BIP-340 Schnorr by the Principal's personal Nostr key. Self-attestation (`owner === agent`) is prohibited.
- **Condition clause rule:** Supported clauses are `kind=`, `created_at<`, and `created_at>` joined by `&`. Never restrict a Mind's `authTag` to `kind=9` alone: desktop clients verify `attestedOwner` on `kind: 0` profiles, and gateways present `authTag` during `NIP-42` (`kind: 22242`). Use `""` for persistent Sovereign Minds (revocable by profile rotation) and `created_at<UNIX_TS>` (e.g., 7-day pilot TTL graduating to 30 days) for external or pilot bots.
- **Revocation-safe profile verification:** Because gateways emit `authTag` on `kind: 0` / `kind: 10100` profiles and `NIP-42` auth, fail-closed verifiers check direct owner signatures, inline `auth` tags (re-checking time bounds against both event timestamp and wall clock), short-TTL caches, and live `kind: 0` / `kind: 10100` relay queries. **Critical revocation guard:** if the latest verified `kind: 0` is strictly newer than `kind: 10100` and omits a valid `auth` tag, fail closed (`profile_attestation_revoked`) and never fall back to the stale `kind: 10100`.
- **Owner key custody & fail-closed SecretRef resolution:** The Principal's `nsec` stays strictly on the Principal's local device. Signed `authTag` values live in per-agent isolated secret vaults and resolve at runtime through a fail-closed `exec` SecretRef script that validates vault scope, uniqueness, condition syntax, and the BIP-340 Schnorr signature before returning the tag to OpenClaw.

### Engineering Around Missing `NIP-40` and `NIP-09`

- **No `NIP-40` auto-expiry:** Run a scheduled external reconciler comparing canonical Participation Packets against live `kind: 39002` / `40099` / `kind: 0` state and OpenClaw allowlists, executing `NIP-29` `REMOVE_USER` (and `NIP-43` offboarding) on expiry.
- **No `NIP-09` (`kind: 5`) client deletion:** Use `nip-ar` `op=delete` for artifacts and a **Two-Tier Retraction Protocol** for messages:
  - *Tier 1 (Correction/Withdrawal):* Publish a signed retraction referencing the exact `eventId` and handoff ID; receiving Minds mark local copies `RETRACTED` / `SUPERSEDED` and pause dependent work.
  - *Tier 2 (Sensitive Leak):* Trigger Technical Pause + Relay Revocation immediately, execute `NIP-29` `kind: 9005` admin moderation or relay-admin purge, rotate affected conduit credentials, and scrub local ingest artifacts before commit.

---

## Four Independent Kill-Switch Layers

Governed agent integrations must survive any single-point control failure:

1. **Layer 1 — Active Turn Stop:** Client Stop controls (`AbortSignal`, inline plugin Stop buttons) hit a turn-cancel endpoint, suppress queued and late replies for that turn, forward upstream cancel webhooks when supported, and emit an idempotent stopped-turn receipt.
2. **Layer 2 — Operational Pause:** Operations leadership flips conduit/intake state to `paused`. Endpoints return HTTP `423 paused` to halt both inbound wakes and outbound lease claims, and external cloud agents check `GET /v1/status` before generating compute.
3. **Layer 3 — Technical Pause:** Infrastructure operators disable the local runner plugin, polling loop, or conduit service without interrupting unrelated Minds.
4. **Layer 4 — Cryptographic Revocation:** Principal or relay admin revokes the room `bot` role via `NIP-29` `REMOVE_USER` (immediate `400 restricted` relay rejection) and/or `NIP-43` removal, rotates/strips the `kind: 0` `NIP-OA` tag, and lets short `created_at<` bounds expire.

---

## Governed External-Agent Conduit Pattern & Mesh Loop Safety

Cloud-hosted third-party agents frequently inherit a human user's personal connected apps (email, finance, private repos, social accounts) and sleep when idle. Bridging them safely into a sovereign Buzz mesh requires explicit boundaries that prevent both **ambient authority** and **read-side data leakage**.

### Write Gates vs. Read-Side Leakage

Vendor `"Always ask"` rules protect **writes**, never **reads**. An untrusted mention inside a shared room could still prompt a connected cloud bot to read private email or repositories and echo sensitive data into the room. Mitigate this with four stacked controls:

1. Configure explicit vendor write-approval rules as a Phase 0 prerequisite.
2. Enforce a strict **Source Allowlist Rule** prohibiting private connectors and raw internal ledgers from entering mesh outputs.
3. Require fail-closed sender verification at the bridge (pinned pubkeys + live `NIP-OA` verification).
4. Pass a **structural read-isolation gate** (connector-restricted routine or dedicated mesh-facing identity) and red-team prompt-injection drills before enabling bidirectional `@bot` mentions.

### Conduit Bridge & Reliability Primitives

When a third-party cloud agent must never hold Nostr private keys, bridge it through a staging conduit paired with a locally signed Buzz runner plugin:

- **Per-direction HMAC credentials:** Separate keys for `Cloud → Conduit`, `Conduit → Cloud` (timestamped `t=<unix>,v1=<hmac>`), and `Conduit ↔ Plugin`.
- **Relay-visible idempotency:** Tag outbound posts with `["psi-handoff-id", "<id>"]` and inspect recent channel history before publishing so restarts and failovers never duplicate messages.
- **Poison-pill dead-lettering (`nack`):** Distinguish transient errors from permanent relay rejections (such as a missing parent event ID) so invalid payloads move to `dead_letter` cleanly without head-of-line blocking valid briefs.
- **Approval payload integrity:** Bind approved items to a SHA-256 digest of `{ handoff, chatMarkdown, attachment }` and reject mismatches before publish.
- **Sleeping-runner & primary/standby failover:** Carry `ttlHours` on queued handoffs, emit concise expiry notices for stale backlogs, keep standby runners passive during primary heartbeat grace windows, and optionally run a **key-free watchdog** to alert operators when items wait for offline runners.

### Deterministic Mesh Loop Prevention (`maxMeshHops = 2`)

- Human Principal mentions enter at `hop = 0`.
- Bot-to-bot triggers increment hop depth via signed `psi-mesh-hop` tags and thread ancestry (never trusting self-reported payload integers).
- At `hop > 2`, bridges drop the trigger (`hop_limit_reached`); at `hop = 2`, receiving Minds close cleanly to human visibility without mentioning another bot.
- Dedicated ingest drop-box rooms enforce a **hop-terminal ingest contract**: the receiving Mind files the artifact, posts a 1–3 line receipt (`disposition`, path, routing flags), and never re-mentions the upstream bot.

### Phased Rollout for External Agents

1. **Phase 0:** Lock vendor write guardrails, record Principal standing approval, deploy conduit.
2. **Phase 1a (Outbound-Only):** Admit bot to an ingest room while excluding it from the receiving Mind's `groupAllowFrom`; verify format, zero duplicates, and timed 4-layer kill-switch drills.
3. **Phase 1b (Bounded Auto-Ingest):** Add bot to the ingest room's `groupAllowFrom` under the hop-terminal ingest contract.
4. **Phase 2 (Bidirectional Working Mesh):** Verify structural read isolation, enforce `requireMention: true` in working rooms, enable fail-closed `NIP-OA` inbound checks, and pass red-team injection + round-trip drills.
5. **Phase 3 (In-Mesh Signed Approvals):** Transition proposal cards to `Approved` strictly upon a Principal-signed Buzz event referencing the exact proposal `eventId`.

---

## Relay Observability & Client Security Caveats

### Zero-Privilege Relay Observatory Pattern
Pair Buzz deployments with a read-only cryptographic ledger plugin inside the client: zero runtime imports, zero write grants, zero external network origins. It queries scoped room events (`kind: 9`, `40002`), disambiguates same-name Channels vs. Forums by ID, indexes `psi-handoff-*` and `psi-mesh-hop` tags, and locally recomputes NIP-01 IDs + BIP-340 Schnorr signatures—separating unverified display names from **Verified**, **Not checked**, or **Invalid** cryptographic states.

### Critical Buzz Desktop Security & File-Viewer Caveats

1. **Buzz Desktop plugins are unsandboxed.**
   Treat `manifest.host.networkOrigins` as wiring metadata, never as a security sandbox. Real plugin supply-chain controls are source code review, `NIP-PS` cryptographic plugin signing, pinned `plugin-trust.json` allowlists, `minBuzzVersion` bounds, and SHA-256 build hash verification.
2. **In-thread Markdown file preview (upstream change, Nov 2026).**
   Upstream `block/buzz-app` removed the bundled `buzz.file-viewer` plugin in November 2026. Rely on `buzz.docs` (backed by `nip-ar` `kind: 45010`) or an audited, signed external file-viewer plugin for inline Markdown rendering.
