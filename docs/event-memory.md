# Event memory

Use the shared [Memory Lake and Threads](memory-lake-and-threads.md) envelope and retrieval rules. A beat is a compact outcome or material event, not a transcript fragment or second task backlog. Include stable record ID, event/effective date when known, observation/record date, source/evidence, scope, relevant thread/entity/relationship references and outcome. Distinguish observation, interpretation, decision and unresolved uncertainty. Never use a beat-to-beat narrative chain; correction uses the shared supersession field, and threads organize related events.

## What warrants a record

Capture consequential activity: what became available to the human, what was decided or instructed, what was actually done, and its observed outcome. Preserve the relevant stated objective or rationale when connected to a consequential decision or action; distinguish it from inferred intent. A draft, instruction, transmission, delivery acknowledgment and resolution are different observations. Record actual source locators, timestamps and scope where available, including the route back to an original message or work product. Do not invent times, treat remembered writing as sending, or imply that a sent item proves resolution.

Do not catalog ordinary venting or abandoned exploratory thoughts as intended actions. Retain useful developmental learning or human-directed context according to [Memory curation](../gen1/MEMORY.md#curation-and-human-review). The record should faithfully support reconstruction, not be written to vindicate or condemn anyone. It is reviewable working memory, not a guaranteed immutable, complete or legally sufficient evidence ledger.

Synthetic example (not actual memory):

```text
M-0001 — Evaluation outcome ::
The example project completed a requirements review. The sponsor accepted the next discussion, not a purchasing commitment.
event: 2026-01-15 | observed: 2026-01-15 | ent: ENT-example-org | scope: example-project | threads: THREAD-example
[candidate | c:2026-01-15 u:2026-01-15 | rev:none | SHARE:NONE | SENS:INTERNAL | src:synthetic meeting notes | chk:unverified | app:none]
```

A thread can reference the same beat in different relevant contexts with its own order/importance. Keep source content in the lake; use actual task system for current WIP. Capture during ordinary authorized work; use [Common Methods](../gen1/METHODS.md) for checkpointing, orientation and historical reconstruction. Qualify retrieval, supersession and archive behavior under the shared architecture.
