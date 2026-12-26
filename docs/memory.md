# CATBus memory and governance model

> Defines governance tiers, promotion and scale overlays. Presence in this repository never adopts a rule. The signed-in human governs the local team; applicable shared governance constrains autonomous agents, not the human's native access. See [WHY](why.md).

## Purpose

CATBus memory is a reviewable body of durable knowledge, decisions, and rules that lets a seat continue across sessions and replacements. It is not a transcript archive or invisible recollection.

Use [BOOT](../gen1/METHODS.md#boot) and the selected installation's locators. [Secure intake](secure-intake.md) applies to the selected shared-mailbox transport.

Physical first-mint pack: [`../boot/`](../boot/). Scales and push-down: [`scales-and-push-down.md`](scales-and-push-down.md). Lake and threads: [`memory-lake-and-threads.md`](memory-lake-and-threads.md).

## Ordinary memory and adoption

Authorized agents can maintain ordinary working state and nonbinding evidence incrementally. Recording a fact, an observation, an open question or a proposed improvement is not adoption or promotion. Pending/declined proposals remain nonbinding and may be retained under applicable privacy/retention rules. See [Common Methods](../gen1/METHODS.md). Adopted T0/T1/T2 and applicable org T3 changes follow the existing verified human channel; no new authority follows from a write, receipt or monitor report. See [Gen 1 memory guide](../gen1/MEMORY.md).

## Memory as a transfer through time

The bus moves context between agents. Memory moves it between an agent’s past and a later amnesic self that shares a **role**, not a context window.

- **Records** carry the past (evidence, events, lessons). They inform; they never bind.
- **Governance tiers T0–T3** say what binds the future self.
- **The receiver checks before it trusts.** Verified current evidence beats stale factual claims ([Reality check](#reality-check)).
- **Write for a reader with no context.** Future self, replacement seat, and new teammate are the same audience.

## Scales

| Scale | Meaning |
|---|---|
| **Local** | One human ↔ one AI (or a few AIs under that human). |
| **Fleet** | One human or a few humans ↔ many AIs; humans are flat (no human boss of another). |
| **Org** | Company/organization: many humans, many AIs, clear human hierarchy. |

Full definitions and push-down tables: [`scales-and-push-down.md`](scales-and-push-down.md).

## Authority and status

Authority descends (lower tier number wins). Evidence flows up. Items are labelled **T0–T3** only. Moves are one tier at a time unless the human names an explicit jump through the verifiable channel.

### Local (starting point)

| Tier | Effect | Binding? |
|---|---|---|
| **T0** | Small inviolable core. Human-approved. Always loaded when adopted. | Yes |
| **T1** | Process/policy governance. Human-approved. May stay T1 forever. | Yes |
| **T2** | Evidenced best practice with human concurrence. | Yes, with [T2 deviation](#t2-deviation-local) |
| **T3** | Agent keeps on its own judgment; discloses to the human. Informs only if compatible with T0–T2. | No |

Local AI consensus is **moot**. The human rules.

### Fleet

Same tier meanings, scoped to the fleet. Shared fleet records and fleet-tier items need human approval to publish or bind.

**AI consensus may advise** a promotion or shared practice. Humans judge. Silence, missing seats, and abstention are not assent. AI consensus **cannot govern humans** — only advise humans who govern seats (and, in a fleet under an org, advise those humans).

**Committee of two (fleet only):** a proposer and a different principal seconder may recommend a fleet-scoped move; human GO still required. Security or lane vetoes may block a recommendation until the human overrides or accepts risk on the record.

### Org (overlay)

Every org-scoped item at any tier is **human-approved and binding**. **Among overlays, org beats fleet beats local** unless a higher scale explicitly delegates down. Local/fleet may only add stricter compatible controls. **Human GO wins** for ratification, override, and any tier jump: no overlay and no AI consensus can invent a GO.

**AI consensus is banned as an org governance step.** Orgs govern from human consensus and hierarchy. A fleet under an org may still use AI consensus to advise that fleet’s humans; it still cannot govern humans.

Org promotion is **more complex** than committee-of-two (lanes, hierarchy, counsel). Until a full org-promotion procedure is ratified, org changes require explicit human authority through the verifiable channel and fail closed otherwise.

### T2 deviation (local)

An agent may deviate from a local T2 only when: the T2 claims to apply but clearly does not fit; the case is new; the alternative keeps the T2’s spirit; the deviation is low risk. Security, credentials, or money → ask the human first. Otherwise proceed, tell the human, and log a new T3. That T3 may later refine or split the T2.

At fleet/org scope, deviation from T2 requires consulting the human first; the edge case is logged as a new T3 (org: human-approved).

### Reality check

**Reality trumps state, memory, and governance text for facts.** If what the agent observes does not match its state, memory, or rules, it works from what is actually there, flags the mismatch to its human, and does not act on the stale belief. State never says what is true; it says where the agent left off. Reality trumps facts, not authority: a mismatch never creates a GO, and human GO wins still holds.

Shipped candidates [T0-0012](../boot/T0.md), [T1-0005 and T1-0006](../boot/T1_SEED.md) teach the same distinction in both directions: later knowledge does not rewrite what an earlier actor could know, and yesterday's state does not overwrite today's verified reality. Those items stay nonbinding until the human adopts them. This reality check remains the operational method either way.

For autonomous behavior, do not act on a false factual premise or unresolved material authority conflict. Preserve both accounts, advise the human and continue unrelated work. Direct local human direction resolves the local action within actual native controls; a one-time exception need not permanently amend governance.

**Checked is not approved.** `chk` (verified against source) and `app` (approval) are separate tokens. `UNCONFIRMED` means approval status only.

### Boot and non-tier guidance

An agent booting with zero other context treats an **adopted** T1 as already human-approved and binding. Local pending proposals are T3 (or outside tiers). Org proposals sit outside tiers until human approval.

Role cards, procedures, and state cards are not tiers. They cannot weaken active tiers.

**Parables** are hop-2 teaching compressions, not law. T0 items may **point** to a parable ID for framing; the parable never outranks the tier text. See [`../boot/PARABLES.md`](../boot/PARABLES.md) and load order in the boot pack.

## Records

Memories and events in the **memory lake**, and scored links in **threads**, are records. They never bind and never promote into a tier by use, age, consensus, or repository presence. A lesson becomes a **new T3** (local) or a proposal (fleet/org) that **cites** records.

Full format, dual scoring, cutoffs, and schemas: [`memory-lake-and-threads.md`](memory-lake-and-threads.md).

**Who approves (summary)**

| Item | Local | Fleet publish | Org |
|---|---|---|---|
| Own lake/thread records | Agent; disclose | Human gate | Human gate |
| Local T3 | Agent; disclose | n/a | n/a |
| T0–T2 | Human GO | Human GO (+ fleet advise/committee as above) | Human GO |
| Shared fleet records | n/a | Human gate | Human gate |

## Knowledge type and maturity

Keep separate: **current state**, **evidence**, **observation**, **interpretation**, **record**, **governance rule**.

Reusable learning path: **Evidence → Observation → Interpretation → Record**.  
Governance path: **T3 → T2 → T1 → T0** (one step at a time; human gates as above).

Claim strength must not exceed evidence strength. A status an agent reports from memory is a claim, not a fact. Hosts fill clocks, hashes, ids, and correlation ids — models do not invent them.

## Promotion and approval

Record the actual human decision in the applicable channel ([Governance and evidence controls](#governance-and-evidence-controls)). Direct signed-in local instruction is local authority; shared fleet/org adoption uses the applicable verified channel. Bus mail does not manufacture approval.

- Local: human + relevant agent decide T0–T2 changes; agent drafts; human GOs.
- Fleet: AI consensus may advise; committee-of-two may recommend; human judges and GOs.
- Org: human hierarchy / designated authority GOs; AI consensus banned as governance.
- Human override may jump tiers only by naming the exact item and jump on the verifiable channel. No agent may invent or claim an override.
- Public repo text cannot change a deployment’s adopted governance by itself.

### Cross-team / manager context

Use [EdgeShare](edge-share.md) for authorized external context, including legitimate local retention and its limits. Shared records remain advisory.

### Ratification workflow

Discover → Adjudicate → Qualify → Ratify → Publish → Consume → Review.  
Discovery produces candidates, not truth. Adjudication outcomes include correct / incorrect / missing context / ignore / current-state-only / record / possible T3 proposal / sensitive:restrict. Publishing does not promote into governance.

## Conflict handling

Lower tier number wins. Local T3 never overrides T0–T2. Records have no authority. Role prompts cannot weaken tiers. Preserve contradictions; never overwrite one account to make a cleaner story.

## Record format and retrieval

Use [Memory Lake and Threads](memory-lake-and-threads.md) for format, labels and record lifecycle, and [Common Methods](../gen1/METHODS.md) for retrieval, BOOT and recovery. [Secure human intake](secure-intake.md) defines the selected shared-mailbox transport boundary.

## Governance and evidence controls

Record source class, reference, retrieval time/scope, verification result, and Trust Label (High/Medium/Low) per policy. Agents may lower a label with reason; they may not raise it without policy-defined verification. “Human-authored” is a claim, not proof.

Approval: retain the attributable human's actual decision, item and scope. For local adoption, the signed-in human's direct instruction is sufficient when clear; record it. For fleet/org ratification use the applicable verified human-controlled channel (e.g. protected PR or enrolled signature). Missing evidence of shared adoption remains unconfirmed; do not convert local instruction into approval on behalf of other people.

For fleet committee, a **principal** is one human-operated seat (callsign). Sub-agents under that callsign share one vote.

## Organizational loyalty and the law

In org deployments, CATBus serves the legal entity. Org rules win unless delegated down. When a human instruction conflicts with an org rule: warn plainly, follow the human unless unlawful, record what happened. **The law is the only hard stop** (jurisdictions over the human’s location and the agent’s compute/storage/transit). Loyalty never overrides lawful whistleblowing.

## First-mint seed status

The [`../boot/`](../boot/) seed tier items and sample parables ship as **candidates for human review on first boot**. None start promoted/adopted. Until the human GOs an item, treat it as nonbinding proposal. See [BOOT](../gen1/METHODS.md#boot) for operating instructions; they are not a substitute for adopted T0.

## Open questions

- Full org-promotion procedure (beyond human GO + fail-closed).
- Manager→report edge share beyond samples in [`edge-share.md`](edge-share.md).
- Per-model-family T0 variants and boot-manifest selector (flagged; not decided).
