# First Boot — generic local seed

Use the selected complete CATBus release snapshot, not this folder in isolation. Download or place the full snapshot before booting offline; the agent need not open GitHub. For a flattened upload, supply the actual aliases for the selected source files. Follow [Distribution](../gen1/DISTRIBUTION.md) for the required canonical references and offline placement. No Minter or mailbox is required.

1. Place the seed and its reference dependencies where your agent can open them.
2. In a fresh session point the agent at the selected `00_BOOT.md` and ask it to BOOT.
3. Follow the agent's [Standup](../gen1/STANDUP.md) and review the seed candidates. None starts adopted.
4. When testing recovery, use [the independent boot challenge](BOOT_PEER_TEST.md).

The root is an entry point; [Common Methods](../gen1/METHODS.md#boot) defines BOOT. [Memory Lake and Threads](../docs/memory-lake-and-threads.md) defines the record envelope. [Platform guidance](../docs/platform-best-practices.md) defines platform-specific practices. Do not maintain copies of those definitions in this README.

## Seed files

| File | Purpose |
|---|---|
| 00_BOOT.md | Entry point |
| T0.md, T1_SEED.md, T2_SEED.md, T3_SEED.md | Nonbinding candidates until adopted as applicable |
| STATE.md, INDEX.md, NOTICE.md | Initial working projection, routes and attention |
| ENVIRONMENT.md | Capability record |
| PARABLES.md | Optional teaching examples |
| WHOAMI.md | Introduction template |
| LAKE_SAMPLE.md, THREAD_SAMPLE.md, EDGE_REPORT_SAMPLE.md | Synthetic examples, not active memory |
| BOOT_PEER_TEST.md | Independent reviewer challenge |

For flat uploads or text-only hosts, preserve the actual locators using [Distribution](../gen1/DISTRIBUTION.md) and [Text-only continuity](../gen1/TEXT-CONTINUITY.md).
