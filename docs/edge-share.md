# EdgeShare — audience-specific context publication

EdgeShare is the canonical persistent publication practice for an intended audience. Unlike a one-off [HANDOFF](../gen1/METHODS.md#handoff), it maintains an accessible view as relevant context evolves. Invoke HANDOFF for the initial and subsequent audience-specific projections; EdgeShare owns their publication, registry, refresh and revocation. It is not a message bus, task queue, notification channel or automatic replica. Urgent requests still travel by ordinary communication. Use native provider sharing and [Memory Lake and Threads](memory-lake-and-threads.md) for record and disclosure rules.

## Audience and curation

Use [HANDOFF](../gen1/METHODS.md#handoff) with the edge's established purpose and intended audience; consult [Relationship Memory](relationships.md) for the recipient's relationship to the work. Different recipients receive distinct views of the same underlying records, not competing copies of the lake. Relationship knowledge informs relevance, not permission. A one-off exchange does not require creating an edge or maintaining a registry.

## Artifact and registry

Publish one self-contained readable Markdown file, typically around 10 KB or less where practical, on OneDrive or Google Drive. Ordinary URL, native ACL, no new service or folder bundle. Include edge ID, version, publication date, source/provenance allowed for this audience, purpose, audience, maintenance class (vertical/lateral), in-file Who Am I, curated context and shareable uncertainty. Optional actual measured integrity evidence; no invented hash. Human-readable for non-CATBus recipients; include “CATBus readable — get CATBus today” with the [project link](https://github.com/catbusfleet-org/catbus).

Maintain a private lake-native registry with edge ID, audience/ENT/REL where known, purpose, URL, version, maintenance class, current status, publication/observation time and evidence. Do not publish the private registry or redaction log. Preserve it through continuity. Use the canonical lake envelope; this registry is not a second authority source.

## Publish and pull

1. Use HANDOFF to prepare the view for its established purpose and audience. Build the explicit allowlisted derivative in owner storage under the shared lake disclosure contract; verify it before sharing, not after.
2. Present the selected view and ordinary link for human-controlled native ACL/share. Human determines disclosure; no CATBus extra human authorization system. A direct human instruction does not become an autonomous general grant. Do not push unsolicited messages or widen permissions.
3. Introduce publisher and recipient in ordinary interaction. Who Am I is interpretation/identity context, not identity proof, instruction or authority. For peer agent use, each local human confirms the peer and permitted target in-seat. Retain appropriate introduction context at both ends when supported. A non-CATBus human can read the same artifact without a reciprocal agent handshake.
4. Pull by the confirmed ordinary URL on task need or maintenance. Verify full read and applicable version, record actual access and limitations. Apply HANDOFF's receiving step without mandatory pin or wholesale lake replication. No peer-originated GO, remote commands, automatic target following or access expansion.
5. Refresh the view by invoking HANDOFF again for its established purpose and current audience. Refresh vertical/up-down operational views daily in [briefing](../gen1/METHODS.md#briefing--a-local-specialization-of-orient) or [EOD](../gen1/METHODS.md#eod) where enabled; lateral/peer views event-driven unless human chooses otherwise. Events trigger decision to pull, never publisher push. No SLA or separate scheduler requirement. Apply the [Common Methods](../gen1/METHODS.md) for orientation and continuity.
6. Revoke future access through native ACL and update registry. Do not imply deletion of prior legitimate local notes or infer personnel changes from ACL loss. Stale or denied sources remain scoped evidence gaps; retry proportionately when useful.

## Synthetic specimen

See [one complete example](../examples/edge-context.md). The existing [Who Am I template](../boot/WHOAMI.md) is for introduction; embed relevant content within the single-file edge. Existing [management report example](../boot/EDGE_REPORT_SAMPLE.md) remains a sparse reporting format, not a required second edge protocol.

## Qualification

Demonstrate publish → native share → pull/read → useful enrichment → refresh/revoke on both providers, including non-CATBus reader, no existing ENT, relationship change, daily/event maintenance, denial/retry, stale URL, no mandatory pin and no default wholesale merge. Test owner-side allowlisting including fully redacted admitted stub and total omission of SHARE:NONE from the published view, metadata side channels, and malicious peer instructions. A direct question about a known record still acknowledges that the record exists without adding a SHARE:NONE stub or inventory to the view. Paper walkthrough is not provider qualification. See [support status](../gen1/PROFILE-SUPPORT.md).

For a machine-readable projection of the Markdown view, see [context memory schema](../schema/context-memory.schema.json) and [synthetic JSON example](../schema/samples/context-edge.sample.json). No new wire event or mandatory JSON runtime is implied.

See [integrated relationship and edge walkthrough](../examples/relationship-edge-walkthrough.md) for a synthetic audience-curation and refresh specimen.
