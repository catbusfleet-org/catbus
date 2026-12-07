# Relationship memory — entities and relationships

A durable factual map of people, roles, teams, organizations and projects helps a working agent understand the human's environment. External clients, prospects, partners and vendors are first-class, not optional. Use the existing [lake and threads](memory-lake-and-threads.md) and [Common Methods](../gen1/METHODS.md); no separate database or directory integration is required.

## Records

Markdown first. Use the canonical lake envelope and stable IDs. ENT identifies an entity; REL records a typed, directed relationship. Auto-create minimal ENT stubs with provenance when needed; enrich them as evidence arrives. Distinguish people from roles. Use ent: and scope: references in relevant lake events; create relationship threads lazily when history becomes useful. Threads point to evidence rather than duplicate it.

Synthetic records using the shared lake envelope:

```text
ENT-example-person — Example Person ::
type: person
stub: true
[candidate | c:2026-01-01 u:2026-01-01 | rev:none | SHARE:NONE | SENS:INTERNAL | src:synthetic human declaration | chk:unverified | app:none]

ENT-example-org — Example Organization ::
type: org
stub: true
[candidate | c:2026-01-01 u:2026-01-01 | rev:none | SHARE:NONE | SENS:INTERNAL | src:synthetic human declaration | chk:unverified | app:none]

REL-example-01 — Employment ::
a: ENT-example-person
b: ENT-example-org
relation: employed-by
direction: a_to_b
effective_from: 2026-01-01
effective_to: unknown
scope: finance
confidence: declared
thread: none
[candidate | c:2026-01-01 u:2026-01-01 | rev:none | SHARE:NONE | SENS:INTERNAL | src:synthetic human declaration | chk:unverified | app:none]
```

Record observation date separately from effective dates. Unknown dates remain unknown. Use source pointers, confidence, and the lake envelope's sharing and sensitivity labels. Append or supersede changes; retain history. Conflicting claims remain visible until resolved. A lost mailbox or inaccessible source does not prove a person left.

## Starter vocabulary

reports-to, manages, member-of, works-on, employed-by, sponsors, owns, delegated-to, partners-with, customer-of, vendor-of. Extend as useful, including budget-owner, signer, champion and blocker. A champion advances adoption internally; a blocker currently impedes or delays a transaction. Neither is a personality judgment. Scope by opportunity, time and evidence; roles may overlap, but champion does not imply budget ownership, signature or final purchasing authority. Explain the evidence behind a candidate and allow correction. Do not infer authority from titles, graph paths or access. Scope delegation and commercial authority explicitly. The vocabulary is extensible, not a universal fleet topology.

Human-declared scoped priorities may be retained as lake-native references to local T3 methods, distinguishing role and person (for example, prioritize finance requests from the current CFO). A record is not itself adopted governance. Optional Who Am I context may attach to ENT; retain publisher and receiver context where supported. Edge sharing does not require ENT and never grants access by relationship alone.

## Entity resolution and communication context

Types include person, organization, team, role, project and other; internal and external use the same model. Keep aliases scoped to entity and source; do not join ambiguous identities without evidence. Effective dates differ from observed dates. A mined or inferred candidate remains a candidate until supported; confidence relabeling alone is not corroboration.

Optional comm_context on ENT/REL carries sourced language, channel, framework and explicit presentation preferences. REL may narrow ENT context for this audience/scope. Optional methodology_profile names the applicable organization or team standard and revision. For drafting and methodology projection use [the canonical communication skill](../skills/communication/SKILL.md). Do not store guesses about demographic traits or turn voice preferences into shared data.

## EdgeShare relationship integration

Use relationship memory to identify audience, relevant scope, established purpose and comprehension needs; a new meaningful relationship may be captured without requiring manual registration. An edge registry can reference ENT/REL and retain Who Am I context on both sides where supported. Follow [EdgeShare](edge-share.md) for the publication/pull lifecycle and the [shared lake](memory-lake-and-threads.md) for authorized disclosure. A relationship is not an ACL or authority grant. Lack of an existing entity never blocks a human-directed edge.

## Working practice

Capture factual relationships from available evidence and human direction. Distinguish observation, interpretation and decision. Discuss organizational dynamics with the human without turning conjecture, gossip, personality scoring or performance judgments into durable REL facts. Externally corroborated changes may be recorded with provenance and uncertainty. Do not claim autonomous directory synchronization.

Query current or historical neighborhoods, project membership, matrix reporting, external account maps, scoped priorities and supporting events. Use relevant slices rather than loading the entire graph. Follow Common Methods for BOOT, ORIENT, EOD and ARCHEOLOGY. Preserve ENT/REL IDs, evidence and supersession through REMINT; Monitor compares relevant changes with historical snapshots.

## Qualification scenarios

Demonstrate coworker/team membership with automatic stubs; manager replacement preserving history; role-versus-person priority; former employer/project; scoped matrix delegation; gossip excluded from factual REL; Who Am I with and without ENT; unknown/stale evidence; external account map with changing people and roles; sourced external changes without fabricated certainty. Include budget-owner/signer uncertainty. Verify that no relationship grants permissions. The relationship vocabulary, including champion, blocker, signer, budget owner and external account maps, is in this release and usable for sales work. Further sales-oriented improvements and possible CRM integration are enhancements. CRM export and automated directory sync are future possibilities.

See [integrated relationship and edge walkthrough](../examples/relationship-edge-walkthrough.md) for a synthetic end-to-end specimen.
