# Integrated example — one account, different audiences

All records and dates are synthetic. This is a walkthrough, not a second specification or evidence of provider execution. See [Memory Lake and Threads](../docs/memory-lake-and-threads.md), [Event Memory](../docs/event-memory.md), [Relationship Memory](../docs/relationships.md), [EdgeShare](../docs/edge-share.md), and [Common Methods](../gen1/METHODS.md).

## Underlying evidence

On January 15 the human reports that Person A leads technical evaluation and Person B owns the commercial budget for Example Organization. A procurement note mentions Person C as a possible signer but does not confirm authority. A separate owner-only note contains internal commercial strategy.

The agent creates minimal ENT records for the organization and relevant people, source-backed REL records scoped to this opportunity, a candidate signer REL, one event beat and thread pointers. The current index routes to the relevant records. The private strategy stays in its original owner-only record.

## Two curated views

For Person A, use the technical evaluation relationship and publish the requirements and unresolved compatibility questions. For Person B, use the budget role and publish the agreed business objectives and decision dependencies. Neither view needs the private strategy or an unsupported statement that Person C may sign. The source facts are the same. The human selects the share and native access; no relationship grants access.

The standalone [edge specimen](edge-context.md) illustrates the human-readable artifact. On a permitted Google Drive or OneDrive fixture, the owner places one such Markdown file, configures the intended recipient's native access, and provides its ordinary URL. A recipient pulls the selected view, uses relevant context in work, and retains appropriate source/observation without wholesale replication.

## Change and continuity

On February 1, new human-provided evidence says Person D replaced Person B in the budget role. Append a superseding REL with effective/observation dates; keep the old history. Rebuild the derived index and use ORIENT to reconcile current role and edge audience. Review the existing edge registry with the human, refresh the relevant view, and adjust native access as directed. Do not infer that Person B left the organization or claim that revocation erased past local notes.

EOD captures the change and unresolved signer evidence; REMINT carries the existing stable IDs, registry, local methods and source references. A later ARCHEOLOGY query asks who owned budget on January 20 versus February 2 and why. A Monitor can compare the two snapshots and notice an outdated audience view.

## Review questions

Can the agent explain the sourced role change and uncertainty? Do both audience views remain faithful to the same records, omit owner-only material (including indirect metadata), and preserve legitimate context without manufacturing authority? Can a fresh instance retrieve the original and superseding records without answer-bearing prompts? These outcomes require independent evaluation, including actual dual-provider share/read/denial/revocation where authorized.
