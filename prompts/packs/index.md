# Versioned profile packs (prompts index)

Packs are versioned drop-ins for hub/peer seating. **Local primary path:** [First Boot](first-boot.md). The [shared-mailbox stand-up](../../docs/00-stand-up-order.md) applies if that profile has been selected and authorized. Packs below are library copies for humans who prefer fixed files.

| Pack ID | Semver | Files | Notes |
|---------|--------|-------|-------|
| `hub-core` | 0.5.0 | [`../hub.md`](../hub.md) | Hub card; starts interview if unseated |
| `peer-core` | 0.5.0 | [`../peer.md`](../peer.md) | Generic peer |
| `role-orchestrator` | 0.4.1 | [`../orchestrator.md`](../orchestrator.md) | Specialty aligned to hub |
| `role-dispatcher` | 0.4.1 | [`../dispatcher.md`](../dispatcher.md) | Specialty |
| `role-worker` | 0.4.1 | [`../worker-node.md`](../worker-node.md) | Specialty |
| `role-audit` | 0.4.1 | [`../audit-node.md`](../audit-node.md) | Specialty |
| `stand-up` | 0.5.0 | [`../../docs/00-stand-up-order.md`](../../docs/00-stand-up-order.md) | **Preferred single drop-in** |

## Canonical definitions

These are entry points. For selected shared-mailbox transport use [architecture](../../docs/architecture.md) and its scope-specific security and intake references. For memory and governance use [Memory](../../docs/memory.md). Do not repeat their definitions here.

## Gen 1 entry points

| Entry | Source |
|---|---|
| [First Boot](first-boot.md) | [BOOT](../../gen1/METHODS.md#boot) |
| [Minter](minter.md) | [Mint skill](../../skills/mint/SKILL.md) |
| [Monitor](monitor.md) | [Monitor](../../gen1/MONITOR.md) |
| [Common Methods](methods.md) | [Methods](../../gen1/METHODS.md) |
| Skills | [Catalog](../../skills/README.md) |
| Distribution | [Source resolution](../../gen1/DISTRIBUTION.md) |

See [change history](../../CHANGELOG.md) and [support status](../../gen1/PROFILE-SUPPORT.md). Version packaging separately from the wire protocol.
