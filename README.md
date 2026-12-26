# CATBus — Cross-Agent Transfer Bus

**CATBus gives you and your AI agent a memory you can read, correct, and rely on.**

Most AI tools say they remember you. But that memory is written by the system, often hidden from you, and rarely yours to fix. CATBus keeps the record in the open, where you can read it and edit it. It's your record.

CATBus starts from a human and their agent as a team. The further question is what an organization of such human-agent teams can do. The agent carries the context. You bring judgment and decisions, and nobody has to be the bus.

- **The goal: pick up Monday where you left off Friday.** No re-explaining your work every time a chat ends or a tool changes.
- **Have the receipts.** When someone asks what was agreed, and when, your agent knows where the record is. No digging through a cluttered inbox for the one email that proves your point.
- **Walk into every meeting briefed.** Executives have staff who trade notes before a meeting, so it starts ready. With CATBus, everyone's agent can do that. Yours gets the context from your colleague's agent and briefs you on just your part, the way you like to learn.
- **Know who matters, and why.** Your agent works from what you already see, like your email and meetings. It keeps the notes a good account manager would keep if they had the time: who decides, who knows what, and who has more pull than the org chart shows. Those notes are present and usable for sales work in this release. Further sales improvements and CRM integration are enhancements.

And it checks your read. When the evidence doesn't match your impression, like a champion who's gone quiet on the details, your agent says so once, and you decide.

**Status:** Gen 1 is publicly available. Platform qualification is ongoing; see [support status](gen1/PROFILE-SUPPORT.md) for available evidence and limitations.

## Start here

1. **Download the [Gen 1 source ZIP](https://github.com/catbusfleet-org/catbus/archive/58946c09e0bf1f2c55d2625a672d8f3e7b012bab.zip).** Extract it to a folder, keeping the file structure intact. Ordinary boot uses the placed files and does not read GitHub. This is GitHub's source archive of the public Gen 1 revision whose README, change history and Gen 1 guide agree that Gen 1 is publicly available.
2. **Make its files available to your agent.** Upload them, add them to a project or folder it can open, or ask the agent how it can read files. If the host only supports a flat list, follow the [flat alias instructions](gen1/DISTRIBUTION.md#flat-aliases).
3. **Open a new chat and say:** "Boot from these CATBus files and help me get started."

You don't need to read anything else first, choose a storage method, or learn commands. The agent is designed to tell you what it could and couldn't load. It keeps ordinary notes, corrections, and its own working methods without waiting for a rule approval. Candidate governance rules bind only after you adopt them.

## Two doors

This repository is one methodology with two independently usable doors. Existing paths stay where they are. You do not need to learn the repository layout to use either door.

**Memory** is the local door. [Start here](#start-here), then [First Boot](boot/README.md). A first boot does not need a mailbox, hub, scheduler, or wire protocol.

**Transport** is the optional shared-mailbox door. Use it only when you have chosen that profile. Wire protocol 0.5.0 and envelope v2 stay unchanged. See [Collaboration and transport](#collaboration-and-transport).

## Why CATBus exists

Start with the [short version](docs/why-slim.md) if you're curious. The [full version](docs/why.md) is the product vision and design reference. Reading either is optional. They aren't adopted governance and grant no permissions. The full version is not routine boot cargo. CATBus's rules apply to the agent, not to you, and it isn't a security product.

## Terms and details

- **Seat:** the ongoing role your agent fills, not a single chat.
- **Minter:** builds a complete replacement memory pack when the agent can't save its own.
- **Monitor:** watches memory for drift and gaps.
- **EdgeShare:** a curated view of context your agent publishes for a colleague, shared only as you choose. See [edge sharing](docs/edge-share.md).
- **Relationship memory:** your agent's factual map of the people, roles and organizations around your work. See [relationship memory](docs/relationships.md).
- **EOD (end of day):** the routine that consolidates what was learned.
- **T0–T2:** rule tiers that you adopt. **T3:** the agent's own working notes and methods.
- **Lake:** the collection of retrievable memory records.
- **FIRST INSTANCE / REMINT:** set up a new installation / renew a chosen predecessor.

No mailbox, Minter, scheduler or extra permissions are needed for a first boot.

## Choose the appropriate continuity practice

| Practice | Purpose |
|---|---|
| [Direct memory and Monitor](gen1/MONITOR.md) | Persistent memory, drift review, comparative snapshots and improvement tracking |
| [Hybrid](gen1/HYBRID.md) | Combine native persistence with assisted continuity |
| [Minter](gen1/MINTER.md) | Complete replacement memory when the working agent cannot persist it |
| [Text fallback](gen1/TEXT-CONTINUITY.md) | Human-assisted continuity where file delivery is unavailable |

[Gen 1 guide](gen1/README.md) · [Distribution](gen1/DISTRIBUTION.md) · [Memory Lake and Threads](docs/memory-lake-and-threads.md) · [Skills](skills/README.md) · [Platform field guidance](docs/platform-best-practices.md) · [Prompt index](prompts/packs/index.md) · [Support status](gen1/PROFILE-SUPPORT.md)

## Collaboration and transport

Local teams do not require a fleet. For shared-mailbox deployments, consult [architecture](docs/architecture.md), [stand-up order](docs/00-stand-up-order.md), [memory governance](docs/memory.md), [edge sharing](docs/edge-share.md), [fleet continuity](docs/fleet-continuity.md), and [interop conformance](docs/interop-conformance.md).

The existing wire protocol 0.5.0 and envelope v2 are distinct from Gen 1 continuity. Transport-specific trust and security controls apply to that transport, not to generic local human-agent operation. See [threat model](docs/threat-model.md), [secure intake](docs/secure-intake.md), [signing](docs/signing.md), and [secure payload](docs/secure-payload.md).

## Project status

Gen 1 is publicly available; platform qualification remains ongoing. See [change history](CHANGELOG.md). Product generation, installation generation, Minter version and wire version are separate.

## License

[MIT](LICENSE).
