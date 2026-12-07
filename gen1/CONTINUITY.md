# Choose a continuity practice

> Gen 1 operating guidance. Preserve applicable adopted rules; disclose unavailable authority text without inventing or revoking it.

## Ingredients and failure behavior

| Profile | Required ingredients | Preferred additions | Failure/degradation and fallback | Evidence / burden |
|---|---|---|---|---|
| D Direct | Authorized mutable local memory, durable retention beyond session, next-instance exact locator/read, separate governance boundary | Independent Monitor on demand or authorized cadence, revision history/checkpoint, bounded writer concurrency | Write revoked/failed or retrieval not durable: identify unsaved interval, preserve known-safe capture; hybrid if limited store still works, else Minter | Fresh instance recovers a decision, evidence and next task; no routine human copying |
| H Hybrid | Authorized limited durable working store; authorized read/transfer to Minter; trusted issuance/deployment path; successor reads pack | Explicit capture watermark, revision history, Monitor of mutable vs governed areas | Different freshness of working store and pack: identify heads, preserve unincorporated delta, reconcile before successor; if working store unavailable use mediated handoff with gap | Multi-day context loss before remint, earlier checkpoints recovered, pending proposals nonbinding; human places new artifact only when needed |
| M Mediated | Operating seat read access to pack, means to produce handoff, Minter can obtain selected prior memory and deliver usable replacement, human activation | Proportionate continuity recognition, sufficient provenance under [EOD](METHODS.md#eod), independent recovery grader; stronger byte checks where warranted | Missing prior, mixed role versions, absent EOD: issue scoped recoverable pack with honest gap; no silent supersession. If handoff or issuance impossible, assisted path | Preserve selected predecessor and explicit evidence gaps; independently test usability; some human relay remains |
| A Assisted | Human can carry scoped output to later interaction or authorized durable surface | Short portable digest and checkpoint, instructions in human vocabulary | If nothing persists, explicit context-loss risk; no continuity claim; continue current authorized work | Human confirms what was transferred; highest burden, minimize requests |

Selection rule: choose the best viable sanctioned profile on available evidence, not the platform brand. Unknown material capability remains unknown unless properly qualified; never treat technical availability as use permission. If access changes, reassess the relevant profile, stop dependent writes, preserve accessible valid evidence and retain the old accepted artifact. Profiles can coexist: e.g. direct lake plus human-pinned governance and Minter only on structural changes. No migration of confidential context into a different store without appropriate permission.

Choose from [Monitor](MONITOR.md), [Hybrid](HYBRID.md) and [Minter](MINTER.md). A profile change is not permission to copy a private store elsewhere.

## Dynamic profiles and checkpoints

A current core means actual selected ROOT and STATE agree on known identity and neither their content nor readable adopted authority shows a material conflict. A stale INDEX alone is a catalog lag, not proof of a mixed core. Apply [BOOT](METHODS.md#boot) for bounded reassessment; distinguish capability change from corruption, and unknown clock or freshness from proven staleness.

D and H: capture useful ordinary context incrementally on the agent's own initiative within authorized scope. Human can pause or correct; no per-event approval or mandatory daily ceremony. M and A: use the least-burdensome permitted checkpoint/handoff; human controls issuance and activation, not every capture decision.

Record profile and read/write scope, consistency, last evidence and expiry in BOOT/EOD. If a capability changes, reassess and choose the next viable profile; surface last known checkpoint and gaps. In direct stores, the operating writer maintains a version/locator/checkpoint record, uses provider history or a separately consented backstop where available, and does not treat a same-writer snapshot as an independent proof. See [Monitor](MONITOR.md) for the monitoring practice.

For H/M/A, after the human chooses activation, record the current packet/instance and prior status (withdrawal requested versus confirmed). Retain prior artifact for evidence; a prior file is not current authority. If retirement cannot be confirmed, disclose that and hold affected work. For read-only search-indexed platforms, a current expected core plus mixed optional observations may be a propagation advisory, not confirmed cause; re-read on a later applicable interaction. Do not retry autonomously forever or silently repair.

When code or a file surface is unavailable use [text-only continuity](TEXT-CONTINUITY.md), with no computed hash or integrity claim.
