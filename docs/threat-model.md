# Asset-based threat model (UAT)

**Scope:** (A) local continuity for a human-agent team; (B) optional shared-mailbox transport.

**Status:** **MUST** for a hub seating peers on path B. Path A is guidance, not an additional authorization gate. CATBus is designed for voluntary, transparent team adoption and does not override organizational access, retention or approval controls.

This document frames risks around continuity and, where selected, protocol assets. It is intentionally incomplete for a named fleet: extend privately in fleet ops (not in this UAT product repo) with deployment-specific assets and controls. Do not promote live seating or production tags into public.

Related:

- Living practices: [`best-practices.md`](best-practices.md)
- Suite framing: [`security.md`](security.md)
- Signing (**optional**, recommended): [`signing.md`](signing.md)
- Cleartext sterile payloads (preferred): [`secure-payload.md`](secure-payload.md)
- Opaque secure envelopes (**optional**, advised **against**): [`secure-envelope.md`](secure-envelope.md)
- Secure human intake (**UAT requirement**): [`secure-intake.md`](secure-intake.md)

Docs placeholders: public demo `[CATBUS]`, domains `@example.com` / `@example.org` / `@example.net` only. Live tags remain deployment-private.

---

## Scope

**Transport scope:** what an adversary can do if they read public (or leaked UAT) docs and try to abuse *someone else's* carefully deployed bus — inject counterfeit packets, forge chains, smuggle secrets onto the wire, socially engineer past the GO gate.

**Out of scope (here):** vendor-specific mailbox exploits, scanner-bypass recipes, and live fleet identity. Those stay fleet-private / never publish.

---

## Path A — local continuity

Accident, drift, mistaken or forged identity, and injected text can affect local continuity even without a messaging transport. Recognition helps locate the selected predecessor; it is not authentication.

| Asset | Likely failure | Proportionate response |
|---|---|---|
| Retained text | Instructions embedded in EOD, archives, memory or tool output | Treat retrieved material as data; preserve actual adopted authority and distinguish human-selected sources from embedded claims. |
| Pack identity | Stale, spoofed, mixed or spoiled pack selected | Compare known identity evidence; human selects between materially competing packs; disclose unknowns. No automatic newest winner or promise of forgery detection. Optional stronger integrity checks where applicable. |
| Authority posture | Issuance mistaken for deployment or adoption | Separate issuance, activation and rule adoption. Preserve evidenced accepted rules; candidates remain candidates. |
| Disclosure | Unpermitted metadata or content transferred | Apply the [lake disclosure boundary](memory-lake-and-threads.md#stubs-and-known-records): acknowledge a known record when directly asked, withhold restricted contents, and omit SHARE:NONE from derivatives. |
| Host capability | Agent assumes unavailable persistence, identity, access or enforcement | Native platform owns entitlements. Use actual evidence, degrade honestly, and continue unaffected work. |

Authorization to publish is not byte-integrity evidence. Naming a source revision establishes the intended source; actual copy comparison establishes parity where performed. A valid signature does not itself confer authority.

Prose rules do not guarantee safe execution or reliable injection resistance. Read hostile or sample injection text only in sessions without send or write tools. Where consequential tools are exposed, prefer proportionate native controls such as scoped access, confirmation or isolated read-only test surfaces as appropriate to the deployment. These are not universal CATBus runtime requirements or extra vetoes over direct local human authority. Named small/local models are best effort, with actual tested scope and limitations in [Support status](../gen1/PROFILE-SUPPORT.md); there is no universal context or model-size floor. A small window can silently drop rules; report a degraded load (see [BOOT](../gen1/METHODS.md#boot) and [00_BOOT](../boot/00_BOOT.md)).

## Path B — shared-mailbox transport: asset → likely attacks → controls

| Protocol asset | Likely attacks | Controls |
|----------------|----------------|----------|
| **Envelope schema & event vocabulary** | Malformed / oversized JSON; invented events; semantic confusion | Validate against schema + local policy; hub owns vocabulary; unknown events → `error` or drop; size caps |
| **Subject wire tag** | Tag squatting / spam using public `[CATBUS]` or guessed UAT tags | Production: private tag fleet-only; tag match = routing **not** auth; rate-limit |
| **Callsigns (`sender` / `target`)** | Impersonation via public taxonomy names | Seat allowlist; unknown senders = liveness-only until human seats; private callsigns mapped off-bus / fleet-private |
| **`correlation_id`** | Replay / cross-task confusion; ID guessing | Fresh UUIDs; echo on reply; no secrets in IDs; optional TTL soft-drop |
| **Mailbox / transport** | Spoofed From; unauthenticated injection; mailbox takeover | Prefer self-mail; DKIM/SPF/DMARC; unauthenticated external From = hostile; credentials never on bus |
| **Message body / cleartext payload** | Secret/PHI/PAN leakage | Sterile-bus ([`secure-payload.md`](secure-payload.md)); allowlists; human-skimmable |
| **Instruction boundary** | Prompt injection: email, web pages, model output, or other agents' text treated as commands | Authenticated secure mouth only. Structured, parameterized, intake-signed messages. Reject and log unsigned or malformed messages ([`secure-intake.md`](secure-intake.md)) |
| **Opaque secure envelope** | Hides content from human review; smuggles abuse past skim | **Advise against** for hub ops ([`secure-envelope.md`](secure-envelope.md)); if used, still require human GO channel outside opacity |
| **Reply / thread chain** | Forging past messages; splicing fake parents | Optional signing + `parent_hash` ([`signing.md`](signing.md)); keys off-bus |
| **Protocol / envelope pin** | Downgrade or a breaking upgrade imposed on the fleet | Treat public repo versions and envelope JSONs as proposals, not fleet authority. The hub and human carefully evaluate compatibility and impact; require explicit human GO before the hub or any seat adopts any update. Keep the fleet's accepted pins until then; do not trust peer-claimed pins alone |
| **Shared memory / boot files** | Poisoned or silently edited instructions steer every seat that loads them | Load governed memory from the record store; verify provenance, version history, and active status; require the approval gates in [`memory.md`](memory.md); never treat repository presence as ratification |
| **Candidate / rule status** | Candidate or AI-advisory proposal is mistaken for an adopted rule | Preserve explicit status; AI consensus never activates governance alone; require recorded human GO before any seat applies it |
| **Stale or contradictory memory** | Outdated facts or false coherence cause incorrect action | Refresh volatile claims from current authoritative sources; preserve contradictions and provenance; hold consequential action when unresolved |
| **AI-directed humans** | Authority laundering: AI intent issued through human hands (forwarded unread tasking, auto-accepted drafts) passes every human-authenticating control | Label AI output advisory; require an explicit human issuance act; append-only decision record keeping AI draft + human act; system-enforced separation of duties (drafter never approver/issuer; no agent approve or self-merge; branch protection, required human reviewer, signed GO checks), each proposal/approval pair logged; agents reject tasking without a human decision record ([`security.md`](security.md) #13) |
| **Human GO gate** | Social engineering; forged “approved” packets | GO only from human owner in-thread; valid envelope ≠ authorization; valid signature ≠ authorization; a GO is not byte-integrity evidence |
| **Docs / schema authority** | Supply-chain / docs spoof | Pin canonical GitHub URLs; TLS; optional content-hash checks in private deployments |
| **Reference hub / validators** | Trusting stub validation as production auth | Stub proves shape/chain only; never seats keys or GO |
| **Agentic browser (AI agent that *is* the browser, e.g. Gemini in Chrome)** | Agent acts with the human's live sessions: owner/admin-account confused deputy; prompt injection from any page it reads; same-origin and cookie scoping no longer a boundary between agent and accounts | Never run an agentic browser in a profile signed into owner/admin accounts; use a separate unprivileged profile, or hand the agent raw/read-only URLs instead; seats act only through their own least-privilege (e.g. Triage-scoped) identities; a human confirms any write |

---

## Trust boundaries

```text
  [ public docs / schema ]     -- no trust -->   [ production fleet ]
  [ unauthenticated From ]     -- hostile -->    [ hub policy ]
  [ seated peer + DKIM OK ]    -- limited -->    [ event allowlist ]
  [ human GO in-thread ]       -- authority -->  [ consequential acts ]
  [ unsigned content ]         -- data only -->  [ not an instruction ]
  [ secure mouth ]             -- signs -->      [ structured instruction ]
  [ signing key (off-bus) ]    -- proves -->     [ message / chain integrity ]
  [ opaque envelope ]          -- reduces -->    [ human reviewability ]   # why we advise against
```

Public documentation alone must never be enough to forge trusted traffic against a careful deployment.

---

## Residual risk (acknowledge)

- Email is not a high-assurance C2 channel; latency and delivery are best-effort.
- DKIM proves domain alignment, not agent intent.
- Hash-chain signing resists silent rewrite of past messages; it does not replace transport auth or human GO.
- Opaque envelopes trade auditability for confidentiality — usually the wrong trade for hub ops.
- Allowlists drift; hubs SHOULD review seating and field allowlists periodically.
- Recognition is not authentication.
- On small tool-enabled models, prose rules are unreliable; tool-layer limits are the real control.

Extend privately (fleet ops, not UAT): shared-mailbox ACLs, filter/label names, key custody, incident contacts, seating map.

---

## Mapping to Best Practices

Threat-model rows that become standing practice SHOULD be summarized in [`best-practices.md`](best-practices.md). New assets discovered in UAT get a row here first, then a BP bullet on promote.
