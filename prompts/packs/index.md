# Prompt index

Local Memory is the primary path. Start with [First Boot](first-boot.md). You do not need a hub, peer card, or shared mailbox to boot.

Packs below are versioned drop-ins. Library copies are for humans who prefer fixed files. For memory and governance use [Memory](../../docs/memory.md). Do not repeat those definitions here.

## Gen 1 Memory entry points

| Entry | Source |
|---|---|
| [First Boot](first-boot.md) | [BOOT](../../gen1/METHODS.md#boot) |
| [Minter](minter.md) | [Mint skill](../../skills/mint/SKILL.md) |
| [Monitor](monitor.md) | [Monitor](../../gen1/MONITOR.md) |
| [Common Methods](methods.md) | [Methods](../../gen1/METHODS.md) |
| Skills | [Catalog](../../skills/README.md) |
| Distribution | [Source resolution](../../gen1/DISTRIBUTION.md) |

## Transport packs

Use these only when the shared-mailbox profile has been selected and authorized. The [shared-mailbox stand-up](../../docs/00-stand-up-order.md) applies to that profile. For selected transport use [architecture](../../docs/architecture.md) and its scope-specific security and intake references. Wire protocol 0.5.0 and envelope v2 are unchanged.

| Pack ID | Semver | Files | Notes |
|---------|--------|-------|-------|
| `hub-core` | 0.5.0 | [`../hub.md`](../hub.md) | Hub card; starts interview if unseated |
| `peer-core` | 0.5.0 | [`../peer.md`](../peer.md) | Generic peer |
| `role-orchestrator` | 0.4.1 | [`../orchestrator.md`](../orchestrator.md) | Specialty aligned to hub |
| `role-dispatcher` | 0.4.1 | [`../dispatcher.md`](../dispatcher.md) | Specialty |
| `role-worker` | 0.4.1 | [`../worker-node.md`](../worker-node.md) | Specialty |
| `role-audit` | 0.4.1 | [`../audit-node.md`](../audit-node.md) | Specialty |
| `stand-up` | 0.5.0 | [`../../docs/00-stand-up-order.md`](../../docs/00-stand-up-order.md) | Shared-mailbox drop-in |

See [change history](../../CHANGELOG.md) and [support status](../../gen1/PROFILE-SUPPORT.md). Version packaging separately from the wire protocol.
