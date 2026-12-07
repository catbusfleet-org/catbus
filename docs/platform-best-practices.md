# Platform field guide — inherited working knowledge

Nonbinding guidance, December 2026. Start here before asking the human to discover their platform. Official documentation supplies the baseline; CATBus contributes field experience. Product documentation is not evidence of local tool exposure, and neither is authority. Scope observations by account class, host, mode, and date. Use relevant entries, not an exhaustive onboarding audit.

## Microsoft 365 Copilot

### Official baseline — consult when relevant

- [Copilot overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-overview) — grounding, licensing and integration.
- [Extensibility ecosystem](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/ecosystem) — agents, actions and connectors.
- [Outlook drafting](https://support.microsoft.com/en-us/outlook/copilot-pages/draft-an-email-message-with-copilot-in-outlook) and [Copilot Chat draft/send](https://support.microsoft.com/en-us/office/bizchat-overview/draft-and-send-email-using-microsoft-365-copilot-chat) — distinct experiences; consult current eligibility and confirmation requirements.

Links supplied by the field report, not independently refreshed for this revision. Do not duplicate a changing vendor feature catalog.

### Field findings and starting methods

Personal M365 seat, November 29–December 1, 2026 reports. Agent-reported demonstrations unless marked human-reported; no universal availability or independent integrated release PASS.

| Observation | Starting practice |
|---|---|
| Human-reported live chat moved between Outlook web panel and Edge sidecar | Prefer continuing a compatible live conversation when useful. |
| Human-reported Word desktop fresh chat recovered BOOT, T0, STATE, INDEX without dependent filenames; Word web found BOOT but not required dependencies | Recover state in fresh app chats; report incomplete recovery and use a known authorized surface or selected files. Cause and repeatability unknown. Native Word, Excel, and PowerPoint chats appeared separately instanced; Excel/PPT cold boot untested. |
| M365-hosted Markdown retrieval and successive semantic boots demonstrated | Use stable filenames, thin boot and selective retrieval; missing accepted rule text is a retrieval gap, not revocation. BOOT recovers; ORIENT reconciles. |
| Google Drive search and Docs export reported complete (isPartial:false) | Use known authorized documents for inbound context; verify completeness. |
| Google Docs create/update and Gmail send not exposed | Do not promise mutation; choose an authorized alternative. |
| Gmail and Outlook mailbox search/read demonstrated | Offer retrieval and triage within scope; reconcile identity and account before routing. |
| Outlook compose invocable; two controlled attempts yielded no retrievable draft or delivered message | Do not claim sent or persisted; use human review or a demonstrated authorized route. |
| GitHub issue read/comment and subsequent comment retrieval demonstrated | Use only scoped repositories and authorized actions; read back material changes. |
| Asymmetric cross-platform bridge reported demonstrated in both directions (shared Google Doc inbound, GitHub notification to Gmail outbound) | Shared Doc inbound, GitHub notification to Gmail outbound; sender filter may be more useful than Primary category (observed Updates). Preserve provenance and scoped deltas. No default bridge or recipient authorization. |

For a seat without durable write ability, use Minter-mediated continuity: existing pack plus EOD, complete successor, human places it in approved storage. Runtime continuity, state continuity and authority are distinct. Personal and enterprise accounts remain separate.

**Offer the human:** continue the conversation across compatible surfaces, recover a notebook in a new session, summarize authorized documents, prepare correspondence for review, and coordinate through an already approved route. Explain only material limitations.

## Gemini / Google Workspace

### Official baseline — consult when relevant

- [Workspace connected apps](https://support.google.com/gemini/answer/15229592?hl=en), [work/school connected apps](https://support.google.com/gemini/answer/14959807) — integration and account prerequisites.
- [Memory](https://support.google.com/gemini/answer/16598469), [memory summary](https://support.google.com/gemini/answer/18617127), [skills](https://support.google.com/gemini/answer/17094296) — personalization and reusable methods.
- [Schedules](https://support.google.com/gemini/answer/17094710), [scheduled actions](https://support.google.com/gemini/answer/16316416), [tasks and workflows](https://support.google.com/gemini/answer/17094507) — eligible modes and limits.
- [Keep reminders in Tasks](https://support.google.com/calendar/answer/16540694), [release notes](https://gemini.google/ch/release-notes/?hl=en-GB), [Canvas (Enterprise documentation)](https://docs.cloud.google.com/gemini/enterprise/docs/assistant-canvas) — current surface-specific features.

Links supplied by field reports; verify applicable current documentation when material. Do not assume consumer and Enterprise features are interchangeable.

### Field findings and starting methods

Agent-reported December 1, 2026 guide and September/October field guidance. Numerical observations are local, not provider guarantees.

| Observation | Starting practice |
|---|---|
| Broad Keep listing truncated around 330K characters | Retrieve known note IDs directly; verify required content. Stable locators are not a guarantee of recovery. |
| Notice buffer around 6K characters used successfully | Keep active notices compact; archive or supersede deliberately, never prune unresolved material blindly. |
| Angle brackets reportedly triggered HTTP 500 on Keep update; server escaped Markdown punctuation | Use supported plain text/escaping and verify persisted content. If integrity checks are needed, compare actual readback; do not silently normalize meaningful differences. |
| Missing note ID returned 403 rather than 404 | Check authorized existing locators and deletion evidence; distinguish missing from denied without boundary probing. |
| Externally locked shared pin denied writes; primary-owned shared notes writable in tested interactive and scheduled modes | Use scoped controls and authorized independent backstop; a locked note does not isolate all same-account permissions. |
| Gmail category:primary missed traffic labeled CATEGORY_PERSONAL; bridge traffic in Updates | Use appropriate sender/topic and category filters; reconcile Sent/Drafts and prevent echoes. |
| Self-mail executed without confirmation; external sends raised cards that can stall unattended scheduled runs | Use authorized self-mail or primary-owned Keep appends for background telemetry where appropriate. Never infer authorization from absence of a card or use another surface to bypass required consent. |
| Calendar batches above three sometimes returned empty results; creation defaulted Busy, no exposed Free flag | Use small batches, verify each event, explain availability limitations. Recurrence/exceptions where supported and authorized. Do not suppress approval or notifications to evade consent. |
| Date-only Tasks did not chime on Nest Hub; explicit reminder time did in tested setup | Offer quiet backlog versus intentional reminders; avoid intrusive defaults. |
| JSON uploads did not auto-convert to Docs; Docs agent required Markdown links in tested flow | Choose correct artifact type and verify rendered links. |
| Canvas relative-link rewriting reported in earlier guide | Preserve original source; verify links before repository use. |
| Task-thread deletion/replacement removed associated schedules | Preserve anchors; edit authorized instructions in place. Distinguish ordinary chat from task mode. |
| 16 time-based runs Nov 22–27 completed; 5–44 min late, 56% over 20 min; email-trigger examples 5–9 sec | Distinguish completion from punctuality. Reported local suggested grace windows 50–60 min and 1–2 min respectively are starting hypotheses, not SLAs. Reconcile against actual workload. |
| Long-lived threads compacted; external STATE/NOTICE aided recovery | Persist material state incrementally and check gaps; no lossless guarantee. |
| Native shared Docs approval blocked unattended work in earlier reports | Report blocked work; use explicitly authorized machine-owned logs only where appropriate, not to bypass approvals. |
| Shared Keep buffers supported scoped status/handoff appends | Use clear writer ownership, compact deltas and duplicate prevention; no universal bridge requirement. |
| Batch household PDFs/receipts/CSV ingestion and offline Python/Office sandbox reported | Offer structured inventory or artifact creation if actual tools permit; verify outputs, minimize personal data, do not assume sandbox network access. |

Use modular skills with explicit triggers, rationale, boundaries and failure handling. Keep voice/style reference separate from volatile state. Direct incremental persistence is preferable where authorized and recoverable; hybrid or Minter otherwise. Monitor observes, diagnoses and proposes, writes only its own authorized evidence, and never silently repairs protected state.

**Offer the human:** morning briefs that reconcile Sent/Drafts, retained alert dispositions, travel-aware calendar planning, household inventory and shared checklist displays, scheduled restock checks, and document creation. Learn actual preferences and dependencies; obtain required approval for sends, invitations, purchases and mutations. These are examples, not default duties.

## Cross-platform working practice

Hide the plumbing, surface the habit. Use the agent's knowledge of its environment to offer useful outcomes. Record material local deviations and known-good authorized routes in ENVIRONMENT. ORIENT reconciles changes; EOD retains learning; Minter carries it forward where needed. A complete authorized communication path need not have symmetric connectors. Share only scoped deltas, not conversational exhaust.

Observe → scope → preserve → reuse cautiously → revalidate when material → supersede stale observations. Revalidate when a changed environment, contradictory evidence, or consequential use makes it necessary; do not routinely retest every historical finding. Retain historical provenance while retiring obsolete starting practices.

Contribute sanitized reusable findings with date, surface/account class, evidence class, observed result, practical implication and limitations. Preserve source pointers privately where needed. Distinguish firsthand, human-reported and vendor claims. No credentials, private IDs, payloads or unnecessary personal details in public guidance. No automatic governance adoption, new tests or release qualification.
