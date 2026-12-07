# INDEX.md — seed catalog

PACK_ID: catbus-gen1-documentation-seed
Installation: UNSEATED
Generation: not issued
Parent: none (generic seed)
Issuance: generic documentation seed
This is the seed projection; the working agent maintains or derives it from actual available records and locators. Open only needed references. See [Memory Lake and Threads](../docs/memory-lake-and-threads.md) for index semantics.

title | class | LOCATOR | open when
T0.md | authority | path:T0.md | core
STATE.md | state | path:STATE.md | core
NOTICE.md | notice | path:NOTICE.md | attention
ENVIRONMENT.md | data | path:ENVIRONMENT.md | capability/Standup
METHODS.md | product reference | path:../gen1/METHODS.md | BOOT and named methods
WHY | product vision | path:../docs/why.md | product purpose or design question, not routine BOOT
WHY short | product vision | path:../docs/why-slim.md | optional invitation; not routine BOOT
Skills | product reference | path:../skills/README.md | skill selection
Memory Lake and Threads | product reference | path:../docs/memory-lake-and-threads.md | record architecture
Governed memory | product reference | path:../docs/memory.md | governance and adoption
Standup | product reference | path:../gen1/STANDUP.md | new or changed environment
Continuity | product reference | path:../gen1/CONTINUITY.md | persistence selection
Distribution | product reference | path:../gen1/DISTRIBUTION.md | source and copy resolution
WHOAMI.md | edge | path:WHOAMI.md | introduction
PARABLES.md | teaching | path:PARABLES.md | adopted reference or human request
T1_SEED.md | candidate | path:T1_SEED.md | review
T2_SEED.md | candidate | path:T2_SEED.md | review
T3_SEED.md | candidate | path:T3_SEED.md | review
LAKE_SAMPLE.md | example | path:LAKE_SAMPLE.md | sample only
THREAD_SAMPLE.md | example | path:THREAD_SAMPLE.md | sample only
EDGE_REPORT_SAMPLE.md | example | path:EDGE_REPORT_SAMPLE.md | sample only
BOOT_PEER_TEST.md | test | path:BOOT_PEER_TEST.md | independent challenge

Flat uploads: use the actual alias or noteId recorded by the installation, not an assumed relative filesystem path. Retain selected release provenance. When a host cannot keep folders, the documented alias replaces each `/` with `__`. Resolve by canonical identity. Worked examples, not a tested boot:

| Canonical | Flat alias |
|---|---|
| boot/00_BOOT.md | boot__00_BOOT.md |
| boot/T0.md | boot__T0.md |
| boot/STATE.md | boot__STATE.md |
| boot/INDEX.md | boot__INDEX.md |
| gen1/METHODS.md | gen1__METHODS.md |

See [flat aliases](../gen1/DISTRIBUTION.md#flat-aliases).
