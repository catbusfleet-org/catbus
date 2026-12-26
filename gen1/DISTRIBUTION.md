# Distribution and source resolution

A release has one canonical source tree. The [adopter guide](README.md) is its index. Product generation, installation generation, wire version and hosted packaging revision are independent.

## Source ownership

| Concern | Canonical home |
|---|---|
| Product vision | [WHY](../docs/why.md), with the [short invitation](../docs/why-slim.md). The full WHY is a design reference, not routine BOOT cargo |
| Common methods | [METHODS](METHODS.md) |
| Skills | [skills catalog](../skills/README.md) |
| Shared memory | [Memory Lake and Threads](../docs/memory-lake-and-threads.md) |
| Record classes | follow the lake's class index |
| Governance | [Memory governance](../docs/memory.md) |
| Continuity choices | [Continuity](CONTINUITY.md) |
| Minter | [MINTER](MINTER.md) |
| Monitor | [MONITOR](MONITOR.md) |
| Platform practice | [Platform guidance](../docs/platform-best-practices.md) |

Consumers reference these sources. A generated reference copy is never a second development home.

## Generic First Boot

Use a downloadable release snapshot or an equivalent locally placed folder. The release snapshot is the portable source set: preserve `boot/`, `gen1/`, `docs/`, `skills/` and referenced examples/schemas/prompts. Start at `boot/00_BOOT.md`. A minimal installation may carry only the selected core and required reference dependencies if the remaining links are reliably retrievable. BOOT and the working Methods must be available in the selected environment, not dependent on an untested live GitHub read.

When the host only supports flat uploads or note stores, preserve the existing core names and provide an INDEX mapping for every required canonical file, local adaptation and retained memory role. Use unique aliases or note IDs where relative paths cannot work; resolve links by their canonical source identity and actual local locator. Carry exact reference text, not a shortened rewrite. If source access is unavailable, disclose the missing reference and continue useful recovery; do not claim a complete package.

### Flat aliases

Replace each `/` in the canonical path with `__` and record that alias beside the canonical identity. Examples: `boot/00_BOOT.md` is `boot__00_BOOT.md`; `boot/T0.md` is `boot__T0.md`; `boot/STATE.md` is `boot__STATE.md`; `boot/INDEX.md` is `boot__INDEX.md`; `gen1/METHODS.md` is `gen1__METHODS.md`. The same rule covers any other required file. Open the alias the installation recorded. Do not invent a folder from the alias, and do not treat this table as a completed flat-host boot.

## Minter and hosted skill

Use [mint](../skills/mint/SKILL.md) and [Minter](MINTER.md). A hosted distribution packages the skill and an exact reference tree, preserving source-relative structure below `references/`. Copy the needed canonical files from the same selected revision.

The default hosted reference domain is the Memory closure: `boot/`, `gen1/`, the root `README.md`, `CHANGELOG.md` and `LICENSE`, `skills/README.md`, `skills/mint/`, `skills/communication/`, `prompts/packs/`, and the Memory documents those sources link for local operation (`docs/memory.md`, `docs/memory-best-practices.md`, `docs/memory-lake-and-threads.md`, `docs/relationships.md`, `docs/event-memory.md`, `docs/edge-share.md`, `docs/scales-and-push-down.md`, `docs/why.md`, `docs/why-slim.md`, `docs/platform-best-practices.md`, `docs/faq-anti-patterns.md`, `docs/failure-modes.md`), plus the context-memory schema and the lake, thread, context-edge, edge-report and relationship examples those documents require. `docs/best-practices.md` is Transport practice. It is not part of the Memory closure.

The Memory closure names what an agent may retrieve by default. It is not a startup payload. Keep three things separate:

- **Distribution:** a hosted package carries the selected revision's complete reference tree, including Transport files, so relative links resolve when the host is offline.
- **Boot:** load only the minimum context the selected installation needs, in the order `boot/` gives. Do not read every Memory closure document at startup.
- **Retrieval:** read further Memory documents when the work calls for them. Read Transport material only when a mint or the human needs shared-mailbox operation. Do not load it as routine boot cargo.

Transport material includes shared-mailbox stand-up, architecture, wire, signing, secure intake and payload, threat model, hub and peer prompts, envelope schemas, and `docs/best-practices.md`.

A self-contained reference set can include optional material without loading it by default. No independently edited PROFILE or hosted method. Include the source revision or release identifier in the distribution record and actual selected locators in successor INDEX. Local adaptations remain distinct. A publisher or host may require a particular package format, but CATBus does not require an executable, ZIP or cryptographic receipt.

## Maintenance and review

When a canonical source changes, update that source once. Discover consumers, recheck their links, regenerate any shipped reference copies directly from it and compare exact content before distribution. Check that offline and flat-host locators actually resolve; a URL alone is not proof of access. Do not relabel an older installed package as a new release. A retained local copy can continue to work when upstream is unavailable; disclose currency and evaluate useful updates through Common Methods and Monitor/Minter.

A release review checks the complete path inventory, duplicate definitions, exact generated-copy parity, valid reference closure, public/private boundary and qualification of advertised capabilities. Optional static reviewer tools are not runtime requirements.
