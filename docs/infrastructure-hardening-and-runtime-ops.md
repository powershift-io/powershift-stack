# Infrastructure Hardening & Runtime Operations for Governed Deployments

**Status:** field-proven operational architecture (generalized from continuous multi-Mind deployments, Aug–Dec 2026)
**Layer:** Execution & Enforcement Layer + Substrate Operations
**Audience:** Self-Hosted Orchestrators, Infrastructure Leads, and Engine Room Operators

---

## VPS-First Topology + Paired Capability Nodes + Independent Off-Host Recovery

Reliable multi-Mind operations separate three distinct host duties:

| Host Class | Role | Hardening Baseline |
|---|---|---|
| **Primary Serving VPS (Linux / `systemd`)** | Runs the 24/7 agent Gateway, memory stores, scheduled automations, and canonical sync writer | Dedicated least-privilege service user, mount/namespace confinement, `NoNewPrivileges=yes`, atomic versioned release directories, locked rollback copies |
| **Paired Workstation Nodes (e.g., macOS laptops)** | Provide interactive UI/Computer Use, local browser access, native desktop tools, and offline reading vaults over authenticated loopback tunnels | Retire legacy local CLI node daemons so schema versions stay aligned with native desktop clients |
| **Dedicated Off-Host Recovery Host** | Runs independent `systemd` timers for liveness watching and recurring bounded restore drills | Holds strictly read-only encrypted repository credentials so the recovery host can never mutate or prune production archives |
| **Isolated Client/Tenant Runtimes** | Separately owned VPSs or containerized lanes for customer deployments | Treat cloud-provider "Running" badges as insufficient; verify live application health and guest-shell reachability independently |

### Out-of-Band Administration & Per-Mind Vault Isolation

- **Independent admin path:** Never rely on a running Gateway to restart or repair itself. Run host administration through an independently admitted SSH path and a root-owned launcher that discovers the live service PID, enters only its mount namespace, drops privileges to the service account, and acts against the intended state directory without writing root-owned files into service state.
- **Supervised restart qualification:** Configure `Restart=always` paired with `RestartPreventExitStatus=78` (reserved for fail-closed policy denial exits) so clean supervised restarts respawn reliably while policy denials stay safely stopped.
- **Per-Mind isolated credential vaults:** Give every Sovereign Mind its own scoped secret vault and service account. Zero cross-Mind credential sharing.

---

## Two-Host Storage Hygiene, Layered Backup & Custody-Gated Retirement

> *Memory is identity. Sessions are training ore. Backups are the immune system.*

This builds directly on [`docs/orchestrator-backup-restore-strategy.md`](orchestrator-backup-restore-strategy.md) with four field-hardened operational rules:

1. **Measure both service-user and root storage:** Root-owned qualification trees, pre-migration database `.bak` files, repair receipts, and sparse container VM images frequently dominate disk usage. Avoid double-counting bind-mount aliases or trusting OS "purgeable" estimates.
2. **Enforce hard free-space admission floors:** Set an operating reserve floor plus a higher automation launch gate on primary serving hosts, and a dedicated reserve on recovery hosts. Fail closed when breached.
3. **Separate upload freshness from bounded restore proof:** Schedule daily encrypted offsite backups via OS timers (independent of Gateway health), pair whole generations (manifest, base state, host config, database snapshots), and run recurring bounded sample restore drills (`flock`-serialized, capped sample sizes, byte-hash plus SQLite integrity/schema/foreign-key checks).
4. **Custody-gated retirement:** Never auto-delete historical archives by filename age alone. Retire local payloads strictly after manifest hashing, verified full-byte off-host archival, consumer/hold verification, and bounded approval—retaining compact manifests and receipts locally.

---

## Outcome-Driven Release Operations & Private Overlay Protection

Governing maxim: **Evaluate frequently; adopt selectively.** Aggregate awareness must never turn into aggregate mutation. Every upstream release evaluation ends in a plain disposition—**RETAIN**, **DEFER**, **QUALIFY**, or **REJECT**—kept strictly separate from execution **GO/NO-GO**.

### Two Independent Status Fields

- **Release state:** `ASSESSING → READY FOR GO → EXECUTING → ACCEPTANCE PENDING → CLOSED` (or `BACKED OUT`). `CLOSED` means agreed core acceptance and recovery predicates passed and any remaining findings have named owners.
- **Operations health:** `GREEN / YELLOW / RED`, tracked continuously on its own axis.

### Four-Layer Proof Separation

Never collapse distinct operational claims into one green check. Verify separately:

1. **Installation / service provenance** (exact binary/version and clean `systemd` target);
2. **Model execution** (live turn completion on the intended provider/auth path);
3. **Transport delivery** (event admitted to relay/channel without silent suppression);
4. **Client display** (message actually rendered on the target client UI).

### Release Hardening Practices

- **Private overlay protection:** Keep stock auto-updaters disabled whenever local runtime overlays exist. Stage upstream releases offline, rebase local overlays, run build and overlay test suites, confirm backup freshness (`< 24h`) and disk headroom, and cut over only on zero conflicts.
- **Decoupled paired-client sync:** Decouple Linux VPS Gateway upgrades from asynchronous macOS client notarization/appcast lag so desktop signing delays never hold server cutovers.
- **Semantic-invariant config gating:** Validate semantic invariants (fail-closed startup guard exit `0`, default models, custom provider/auth refs, channel bindings, scheduled job counts) across config migrations (`doctor --fix`) while allowing expected formatting changes.
- **Pre-qualify auth changes against unattended OS restarts:** Unattended OS security updates (`needrestart`) can cleanly restart the Gateway at any hour. Any change to authentication references or secret resolvers must be pre-qualified against installed fail-closed startup verifiers immediately, alongside locked hash-verified rollback copies.

---

## Incident Response: The Four-Fire Model

Always **inspect first, mutate second**: capture a read-only, secrets-free evidence bundle (service status, health probes, `doctor --lint`, channel probes, logs, socket/process provenance) before running repairs.

Classify incidents across four distinct failure families before touching runtime state:

| Fire | Symptom Signature | First-Response Posture |
|---|---|---|
| **Fire 1 — Provider / Auth / Routing** | Gateway healthy and channels probe green, while turns fail on upstream auth, billing, or provider errors | Verify active credential path, quota/billing state, and provider status before restarting anything |
| **Fire 2 — Model / Session Route Hygiene** | `doctor --lint` flags legacy model refs, stale session pins, or outdated cron overrides | Clean stale model overrides and session bindings deterministically |
| **Fire 3 — Gateway Lifecycle / Service** | Health probes fail, supervisor stopped/restarting, or exit `78` policy denial fired | Inspect startup verifier logs, unit drop-ins, and rollback copies before restarting |
| **Fire 4 — Browser Target / Ownership** | Gateway healthy, while browser tabs vanish or CDP HTTP/WebSocket readiness diverges | Verify listener process provenance before killing ports or looping `start` |

---

## Proportional Governance: Decision Classes & Seven-Layer Authority Chain

### Decision-Class Runtime Authorization (Classes 0–3)

Classify every operation by its **aggregate effect**, never by individual tool name or command splitting:

- **Class 0 (No-risk operational):** Autonomous; standard tool trace.
- **Class 1 (Low-risk reversible):** Autonomous; logged with a concise local receipt.
- **Class 2 (Material operational):** Autonomous within standing scope and verified recovery bounds; logged and spot-checked after the fact.
- **Class 3 (Legally binding, externally committing, or tenant-boundary crossing):** Requires explicit human ratification before execution.

### Seven-Layer Authority Chain

When an action is denied, diagnose the exact failing layer and give the smallest verified remedy—never launder a refusal through another surface (UI, raw SSH, direct DB write):

1. Human mandate and organizational domain
2. Authenticated requester identity and ingress lane
3. Turn-attached delegation or standing grant
4. Tool/action policy and execution placement
5. Resource ownership and tenant scope
6. OS, service, and provider admission
7. Live execution, transport delivery, and client-observed outcome

### Proportional Delivery Discipline

Optimize **trustworthy visible delivery per hour of Orchestrator attention**:

- Keep one implementation owner, one mutable runbook, and one acceptance checklist; link directly to existing receipts so evidence stays in one canonical place.
- Every added verification check must name an observed failure or credible risk and the decision it changes.
- Reset diagnostic approach after two failed investigations of the same symptom.
- Separate **technical owner** (builds bounded deliverable) from **process owner** (verifies against acceptance criteria, resolves blockers, advances next authorized step), using event-driven completion returns plus dated checkpoint backstops.

---

## Native OpenClaw Computer Use Routing for Paired Devices

When Minds run on a Linux Gateway paired with macOS workstations, local-only skill manuals (such as local `node_repl` backends) can mislead an agent into thinking remote UI work is unavailable. Adopt five routing rules:

1. **Select native `computer` + `nodes` first:** When OpenClaw exposes native remote `computer` and `nodes` tools in an authorized human-origin lane, use them directly without installing alternate UI backends.
2. **Discover live identity and OS permissions explicitly:** Query `nodes` to confirm connectivity, exact node ID, and OS permission flags (`Accessibility`, `Screen Recording`), and target that exact node ID on every `computer` call. Permission readiness is per device.
3. **Preserve the gateway-vs-device filesystem boundary:** A Linux gateway workspace path (even one styled like `/Users/...`) is never a paired macOS filesystem path. Successful remote UI proof never proves local canonical-file synchronization.
4. **Stay inside exposed schemas and fresh frames:** Invoke only actions present in the live `computer` schema using fresh frame references; never use raw RPC or shell workarounds around refused permissions.
5. **Verify acceptance per lane:** Configuration eligibility, proven interaction in one human-origin lane, and acceptance in sibling role lanes are separate claims. Never impersonate human-owner origin via internal injection.
