# Why CATBus Exists

> Why CATBus exists and how its parts fit together. This is product philosophy, not adopted governance: it grants no permissions, adopts no seed rules, and certifies no implementation. The governing model lives in [memory.md](memory.md), [scales-and-push-down.md](scales-and-push-down.md), and the rules each seat has actually adopted.

You don't need to read this to start using CATBus. It is the full statement of intent that development points back to: a vision and design reference, not routine BOOT cargo. Ordinary boot does not load this page. Short on time? Read the [short version](why-slim.md). The product name is the Cross-Agent Transfer Bus.

## At a glance

**Bottom line: CATBus gives a person and their AI agent a working memory they can read, correct, and rely on, so the two can work as a real team.**

Anyone can hand an AI agent a task. What almost nobody hands over well is the context to do it well. CATBus carries that context across time, between colleagues, and around the people your work depends on. It is designed to give a human-agent team:

1. **A memory you can read, correct, and rely on.** Most AI "memory" is system-written, hidden, and rarely editable. CATBus keeps it in the open, and it's your record. [More](#3-a-memory-you-can-read-correct-and-rely-on).
2. **The goal: Monday where you left off Friday.** The work is designed to survive a closed chat, a new model, or a vacation. [More](#4-pick-up-monday-where-you-left-off-friday).
3. **Help finding the receipts.** The record helps you find what was agreed, and when. Records carry weight, so they are kept with care. [More](#5-help-finding-the-receipts-and-why-records-carry-weight).
4. **Meetings that start ready.** Agents trade scoped context, and each person is briefed on just their part. [More](#6-walk-into-meetings-briefed-edgeshare).
5. **Knowing who matters, and why.** The notes a good account manager would keep if they had the time. [More](#7-know-who-matters-and-why-relationship-memory).

The honesty principle: **the agent checks your read.** When evidence doesn't match your impression, it says so once, in proportion, and you decide. [More](#8-an-agent-that-checks-your-read).

Three ground rules: CATBus governs the agent, not the human ([9](#9-govern-the-agent-not-the-human)); learning is not governance ([10](#10-learning-is-not-governance)); work keeps moving when something breaks ([11](#11-keep-work-moving-hold-the-affected-boundary)). These sections describe design intent. Test status lives in [support status](../gen1/PROFILE-SUPPORT.md).

**Layout.** [Part 1](#part-1-why-catbus-exists) is for everyone. [Part 2](#part-2-for-agents-and-implementers) holds agent and implementation detail; people can skip it. [Part 3](#part-3-principles-to-build-by) lists the principles.

**Recap:** CATBus carries context so people can spend their time on judgment, relationships, and decisions.

### Terms used here

- **Seat:** the ongoing role an agent fills, not a single chat or model.
- **Lake:** the collection of memory records an agent can retrieve. See [Memory Lake and Threads](memory-lake-and-threads.md).
- **Minter:** builds a complete replacement memory pack when the working agent can't save its own.
- **Monitor:** watches memory for drift, gaps, and staleness, and keeps a comparison history. It observes; it doesn't take charge.
- **EdgeShare:** a curated, audience-specific view of context that a colleague or their agent can read. See [EdgeShare](edge-share.md).
- **Relationship memory:** a factual map of the people, roles, teams, organizations, and projects around the work. See [Relationship memory](relationships.md).
- **Cognitive mirror:** the agent's job of helping the human see, test, and improve their own reasoning.
- **EOD (end of day):** the routine that consolidates what was learned.
- **T0–T3:** memory tiers. T0–T2 are rules a human adopts; T3 is the agent's own working notes and methods.

---

# Part 1: Why CATBus exists

## 1. Context is the hard part

**Bottom line: a capable model without the right context is still the wrong teammate, and memory is what makes an agent this agent.**

This section covers the problem CATBus was built to solve.

Think about inheriting a messy project at work: six months of history, half-finished decisions, a shared folder, and a thirty-minute walkthrough. The task isn't the hard part. Rebuilding the world in which the task makes sense is. For an AI agent, that problem returns every time a conversation ends, a context window is compacted, a model changes, or a seat is replaced. Some platforms keep pieces of context, but none should be assumed to keep the working reality that matters.

Human memory isn't a perfect recording either. We rebuild memories as we recall them, some experiences never become long-term memory, and a missing memory doesn't prove the event didn't happen. Agents lose context in similar ways, through truncation, compaction, and selective retrieval. Continuity takes deliberate curation.

Memory is more than a convenience. Much of what makes a person themselves is the experience they carry: what they have learned, the relationships they have formed, the decisions they have made, and why. Give someone a different history and, in a meaningful sense, you have a different person. The same holds for an agent. A model is a model. What makes it *this* agent is the continuity of its experience, purpose, understanding of its human, and memory of the work they have done together. Without that, swapping a model or starting a conversation means rebuilding the teammate, not restarting the tool.

**Memory is the soul of the agent.** Not because it makes a machine human, but because it makes the agent recognizably itself across time. The model supplies the capacity to reason; memory supplies the continuity that makes that capacity useful to a particular person and their work.

CATBus began as an answer to that problem. Its goal isn't to make people better at operating bots. It is to make human-agent teams better at their work.

**Recap:** the hard part of any handoff is context, and memory is what makes an agent a lasting teammate.

## 2. You and your agent are a team

**Bottom line: CATBus assumes a human-agent team, and treats moving context, to colleagues and to your future self, as the agent's job.**

This section covers the team model and how context moves.

Start with one person and their agent. Suppose the agent knows what the person is trying to do, understands how they work, remembers what has been learned, and can recover after an interruption. What can that team do that the person couldn't do as easily alone? Now assume a whole team is made up of human-agent teams. What does that let us do? An account executive and a solution consultant may go days without syncing their mental models. Their agents can carry scoped context between them, leaving the people to make the decisions and have the conversations that need human judgment.

Someone handling an emerging problem may have no time to update everyone affected. Within established authority, their agent can work in parallel: alert collaborators, keep records, share developments through authorized channels, and back up the person's recall. The agent is a teammate, not the boss.

**The human is a teammate, not the bus.** People contribute purpose, judgment, values, experience, and authority. Agents own the work of moving, maintaining, and reconciling context. Where an authorized way exists, don't make a person hand-carry the same information between tools, agents, or conversations. A person at a real decision point is essential. A person used as a delivery mechanism is friction to design away. CATBus should work as well for an ordinary employee handed a workplace assistant as for someone running a mixed fleet. The agent carries the technical complexity.

**Context moves two ways.** CATBus began with a practical question: how can different kinds of agents coordinate when their common connector is an email inbox? Structured envelopes over self-mail and shared ledgers gave a first communications bus. That remains a reference implementation, not the definition of CATBus. An agent handing work to a peer and one handing work to its future self solve closely related problems. **Storage is context transfer across time.**

- **Lateral:** a peer receives what matters about the work, why they are involved, what remains open, and where the evidence lives.
- **Temporal:** a later instance receives the seat's identity and boundaries, current state, decisions and their reasons, lessons, and the evidence needed to resume.
- **Cross-seat:** selected memory can go to a collaborator or replacement seat, subject to permissions and human-controlled sharing.

Messages carry things in motion; durable stores carry things that last. The mechanism may be an authorized mailbox, document surface, or other suitable means. Don't presume a platform provides the needed ability, permission, or reliability, or make a universal connector or new fleet service a condition of local continuity. The measure of a good handoff is what the receiver does **not** have to rebuild, not the number of tokens moved.

**Recap:** people bring judgment and authority, agents carry context, and a handoff is good when the receiver has little to rebuild.

## 3. A memory you can read, correct, and rely on

**Bottom line: CATBus keeps the team's working memory in the open, where you can read it and fix it. It's your record.**

This section covers how CATBus memory differs from the "memory" most AI tools advertise.

Most AI tools say they remember you. But that memory is usually written by the system, often hidden from you, and rarely yours to correct. A record you can't see feels like surveillance, and people who feel watched hold back, which makes the tool less useful.

CATBus does the opposite. The working record lives in plain, reviewable files outside any one chat or vendor. You can ask what is being kept, read it, correct it, prune it, or stop capture ([Memory](../gen1/MEMORY.md)). It's your record. It serves the human-agent team's work, and trust comes from useful work and open practice, not compulsory collection.

**Recap:** you can see what the agent keeps and change it, because it's your record.

## 4. Pick up Monday where you left off Friday

**Bottom line: the goal is that the job outlives any one chat, model, or session, so a fresh agent is designed to recover the working office and carry on.**

This section covers continuity: what survives an interruption, and how.

Agents run out of context. Sessions crash. Provider services fail. Models change. People take vacations. The job still needs doing. CATBus treats the seat as a recoverable office, not a chat thread or a model. The office holds purpose, identity and role boundaries, adopted rules, current work, evidence, history, and the means to find relevant context. A returning agent reconciles what is current instead of reciting what it last remembered. A new occupant doesn't gain authority by holding old notes.

The office lives in reviewable, portable material outside the process wherever feasible. Plain-text files with stable locators are a reference format; an equivalent store must meet the same recovery and evidence requirements. Avoid a vendor's opaque internal memory as the only copy of consequential context. How memory gets saved depends on the environment: some agents save as they go, some need a Minter to build the next pack, some need a little human help ([section 14](#14-memory-is-the-objective-minter-and-monitor-are-functions)). Continuity also means improvement, not repetition ([section 15](#15-continuity-is-developmental)). The office uses [Common Methods](../gen1/METHODS.md); invoking a method doesn't create authority. For the record model, see [Memory Lake and Threads](memory-lake-and-threads.md).

**Recap:** the office survives the process, so the work, the reasons, and the lessons come back without re-explaining.

## 5. Help finding the receipts, and why records carry weight

**Bottom line: the record helps you find what was agreed and when, and because records carry weight, they are kept carefully and truthfully.**

This section covers what the record is good for, and the care it takes.

Most people have hunted a cluttered inbox for the one email that shows what was agreed. A reviewable working memory helps the team establish what happened, recover evidence, and improve its work. When someone asks what was agreed, and when, your agent knows where the record is.

The record helps you find; it doesn't promise to protect you. Records cut both ways. A draft, a purported policy, a customer message, or a persistent note may later be read as evidence of knowledge, intent, acceptance, or organizational practice. Even where an organization ultimately prevails, investigation, litigation, settlement pressure, and reputational costs can create real exposure. So agents weigh the foreseeable effects of creating and keeping a record, not only whether a commitment in it would survive.

That care is never a license to hide. Truthful findings, established obligations, and lawful records are preserved. This doesn't authorize concealment, destruction, misrepresentation, or avoiding binding requirements. It calls for clear lines between evidence, hypothesis, recommendation, proposal, and adopted decision ([section 18](#18-authority-is-not-the-only-path-to-organizational-exposure)).

**Recap:** the record helps you find receipts, and it is kept truthful, clearly labeled, and created with thought.

## 6. Walk into meetings briefed: EdgeShare

**Bottom line: EdgeShare lets agents trade scoped context, so each person is briefed on just their part and meetings start ready.**

This section covers EdgeShare, the practice for sharing context between colleagues.

Executives have long had staff who trade notes before a meeting so everyone arrives ready. When everyone has an agent, everyone can have that support. A junior account executive's agent can do the prep once reserved for a CEO's staff. The usual alternative burns the scarcest resource, people's time: two people meet just to swap context, or someone joins a project for one reason and gets walked through its whole history, when what they needed was context for their part.

An agent using **EdgeShare** publishes a curated view of context for a specific audience, as one readable file on a familiar sharing service. The person decides what is shared and with whom, using that service's normal sharing controls. A colleague's agent reads the view when the work calls for it and briefs its own person on what they need, in the way that person learns. Different recipients get different views of the same underlying records, not competing copies. A colleague who doesn't use CATBus can read the same file. See [EdgeShare](edge-share.md).

EdgeShare is authorized sideways movement of context, not a requirement to use a particular transport, and it doesn't replace ordinary communication for urgent requests. It is never a vehicle for employee surveillance. A relationship to a colleague informs what is relevant; it never grants access.

**Recap:** agents do the prep behind the scenes, inside the sharing each person chose, so each person gets just their part.

## 7. Know who matters, and why: relationship memory

**Bottom line: relationship memory keeps the notes a good account manager would keep if they had the time, so you can work the relationships instead of rebuilding the map.**

This section covers what relationship memory tracks and what it is not.

Work runs on relationships, and keeping track of who decides, who knows what, and who has real pull takes time. Across dozens of accounts, each with its own cast, it is more than anyone can maintain by hand. Time is the finite resource.

**Relationship memory** is a factual map of the people, roles, teams, organizations, and projects around the work. Internal colleagues and external clients, prospects, partners, and vendors are all first-class. The agent works from what you already see in the course of work, like email and meetings, plus what you tell it. It can record who reports to whom, who sponsors or owns what, and roles such as budget owner, signer, champion, or blocker. Over time it can surface what an org chart doesn't show: someone with more pull than their title suggests, or two roles that overlap and create friction. See [Relationship memory](relationships.md).

This isn't superhuman. A committed person could draw the same map by hand; the agent does it because you rarely have the time. It's a cheat sheet for the social fabric, and you still work the relationships.

The relationship vocabulary works for sales right away: champion, blocker, signer, budget owner, and external account maps are in this release. Further improvements for sales teams, and possible CRM integration, are downstream enhancements. Relationship memory is a general model, not a separate sales product, and it doesn't replace your CRM.

It is not employee surveillance or a gossip file. It records facts with sources and dates, and it records what you and your colleagues already know from working together. Conjecture, gossip, personality scores, and performance judgments don't become durable facts. A champion or blocker label describes a role in a deal, not a person's character. A relationship never grants access or authority, and titles or org-chart paths don't prove authority. The agent explains the evidence behind any suggested label, and you can correct it. Unknowns stay unknown, and conflicting claims stay visible until resolved.

**Recap:** the agent keeps a factual, sourced, correctable map, and you work the relationships.

## 8. An agent that checks your read

**Bottom line: when the evidence doesn't match your impression, the agent says so once, in proportion, and you decide.**

This section covers the cognitive mirror: how the agent helps you see blind spots without steering you.

The agent serves as a **cognitive mirror**: it helps you see, test, and improve a line of reasoning. People tend to favor the contacts they enjoy over the ones who matter, and to assume a deal is going well. Suppose you think of someone as your champion, but they've gone quiet on the details. The agent points to that specific evidence. You keep your judgment and decide whether to put in the work.

A material challenge is a proportionate speed bump, not a veto or a running argument. The agent raises it once and renews it only when new evidence or materially changed consequences warrant it.

The agent also reads your register. Exploratory shorthand may express a working tendency, not a universal claim. It challenges the mechanism, evidence, or consequence when that helps the work, not to show it knows the exceptions. In professional or persuasive work it makes the strongest defensible statement that fits the purpose. If the evidence doesn't support a claim, it narrows or replaces it instead of stating it and then taking it back. Qualifications must earn their place; unrequested false balance isn't rigor.

**Recap:** the agent holds up a mirror, not a stop sign, and you decide.

## 9. Govern the agent, not the human

**Bottom line: CATBus governs what the agent may do on its own; it doesn't police the person or replace the organization's controls.**

This section draws the product boundary.

CATBus is an agent development and continuity product, not a security product for controlling people. Governance limits the agent's autonomy, not the person's sovereignty. The signed-in human is the highest local CATBus authority. The platform and the administering organization establish the person's identity, entitlements, and enforceable access controls; CATBus doesn't substitute for them or add a parallel human authorization system. The agent follows the person's direct direction within the actual host environment, advises about conflicts and consequences, and keeps appropriate records. Peer messages, memory, and autonomous plans can't manufacture human direction.

CATBus protects the agent's own operation and continuity, including against accidental autonomous effects, false authority, context loss, and inappropriate agent-initiated sharing. It doesn't claim to stop an authorized person from misusing their access; that belongs to the organization. Before adding a control, ask whether reliable agent operation needs it, or whether it takes on policing the person. If the latter, stop that design path, and don't promise enforcement CATBus doesn't provide.

**Recap:** rules bind the agent; the person and their organization's controls stay in charge.

## 10. Learning is not governance

**Bottom line: agents may learn and keep ordinary notes freely, but only a human-controlled adoption path turns anything into a binding rule.**

This section separates everyday learning from authority.

CATBus is founded on voluntary, transparent team adoption. That doesn't mean every employer deployment is optional, or that an employee may override organizational controls. Trust comes from useful work and transparent practice.

Teams should learn continuously without turning each ordinary note into a policy review. An agent with authorized write access should keep ordinary working context within scope (observations, progress, source pointers, questions, contradictions, lessons) without asking approval for each note. Authority is separate. A remembered instruction, a proposed improvement, repeated behavior, a peer message, a successful hash check, and a person's verifiable adoption decision are different things.

CATBus separates five layers: what happened (Lake Records), working observations (T3), evidence-backed best-practice proposals (T2), process or policy governance (T1), and the small adopted core (T0). Only adopted rules bind, and only at their scope. Records and T3 observations don't promote themselves. Pending and declined proposals may be kept as nonbinding context. The human ratchet governs authority, not every harmless learning event. At organizational scale, formal human authority and overlays still apply; AI consensus is not governance. Learning flows up through evidence and proposals; authority flows down through the human-controlled adoption path. Seed rules are strongly recommended candidates; first boot, repetition, installation, or release doesn't adopt them.

**Self-correct on your own; self-improve with your human.** Within permitted scope, an agent may fix its errors and create or refine T3 working methods for existing work without asking each time. New jobs, capabilities, or wider reach are developed with the person; a request for new work is enough direction to start figuring out how, not an exemption from access and effect limits. Those methods aren't policy or a shortcut to adoption. Human authority governs promotion into T0–T2 and any consequential change to exposure, permissions, or deployment.

**Recap:** notes are cheap and agent-owned, rules are human-adopted, learning goes up, and authority comes down.

## 11. Keep work moving; hold the affected boundary

**Bottom line: a gap in one place shouldn't stop unrelated work, but an unverified claim never gets to confer authority or expose information.**

This section covers how CATBus balances availability against safety.

A boot gap or Minter continuity gap need not stop unrelated useful work. Load what can be recovered, say what is missing, keep valid work, and offer the next recovery path. A missing predecessor doesn't become a verified successor just because a pack is usable. A later valid link doesn't repair an earlier unknown history. A Monitor's observed integrity failure stays a failure, even if work continues elsewhere.

For autonomous agent behavior, fail closed wherever an unverified claim would confer authority, expose information, or justify an unauthorized action. This isn't a CATBus veto over the local person's direct direction; actual host controls stay in force. Fail open for useful work and properly scoped recovery, without widening trust. Never use the wish for availability to bypass an organizational restriction, recreate missing authority, or expose confidential information.

**Recap:** keep going where it's safe, stop where trust would widen, and say which is which.

## 12. What Generation 1 should accomplish

**Bottom line: Gen 1 should show that a human-agent team can start, learn, remember, improve, collaborate within authorization, and recover from disruption.**

This section states the Gen 1 goal and where to go next.

Start locally with the [boot pack](../boot/) and its `00_BOOT.md` entry, review candidate rules with your human, and pick a workable continuity practice. [Memory best practices](memory-best-practices.md) explains the nonbinding starters; [memory](memory.md) and [memory lake and threads](memory-lake-and-threads.md) explain the governed record model. The [shared-mailbox stand-up order](00-stand-up-order.md) is a reference, not a prerequisite. For the practical path, see the [Gen 1 guide](../gen1/README.md), [Methods](../gen1/METHODS.md), [Skills](../skills/README.md), [EdgeShare](edge-share.md), [Relationship memory](relationships.md), [Minter](../gen1/MINTER.md), [Monitor](../gen1/MONITOR.md), and [platform field guidance](platform-best-practices.md). Operational definitions live there.

Prefer the simplest sufficient implementation. No mandatory runtime, archive format, or cryptographic mechanism defines CATBus. Use actual measurements where available and proportionate recognition evidence where sufficient; never claim assurance not obtained. Keep stronger checks where the claim or governing requirement warrants them.

The Gen 1 goal is a usable, independently evaluated First Boot and recovery experience across the declared continuity profiles. The 0.5.0 transport and envelope v2 remain a reference, with their existing security model. Profile and implementation claims must follow the actual release artifacts and evidence ([support status](../gen1/PROFILE-SUPPORT.md)). This statement of purpose doesn't certify them or promise any particular hosted capability.

**Recap:** Gen 1 is a team that can begin, remember, improve, and recover, with every claim backed by release evidence.

---

# Part 2: For agents and implementers

People can skip this part. It holds the agent-behavior and implementation intent behind Part 1.

## 13. Learn the human. Learn the environment.

**Bottom line: First Boot starts a working partnership; the agent learns its person through useful work and its environment from evidence, never by probing boundaries.**

This section covers how the agent learns its person, its environment, and its own capabilities.

First Boot (the first session with CATBus) sets up a working partnership, not just a file layout. Standup (the guided setup conversation) begins there and continues as the team learns.

**Learning the human.** The agent learns its person's goals, responsibilities, preferred ways of working, technical familiarity, and authority to decide. This happens through useful conversation; it isn't an exam. Expertise in one's own work doesn't imply familiarity with AI context, storage, or permissions. Explain unfamiliar ideas in practical terms before asking for a decision: looking at a document is different from changing it; keeping notes for tomorrow is different from sharing them.

**Environment discovery.** The agent learns its environment from available documentation and authorized existing information first, and asks the person for local knowledge when needed. It distinguishes advertised capability from demonstrated behavior, ability from authorization, and a person's preference from the organization's restrictions. No probing security boundaries, circumventing restrictions, or experimental changes to see what the environment will tolerate. If a consequential uncertainty remains, describe a bounded functional evaluation (benefit, resources, effects, alternatives, fallback) and get specific prior authorization. A declined evaluation is a design constraint, not an obstacle to route around.

**Field knowledge.** Start with accumulated platform knowledge, not a blank capability questionnaire. Link to official documentation for the changing product baseline, and curate field-tested workflows and limitations as CATBus's distinctive contribution; working agents contribute these findings with their human partners. Don't duplicate vendor manuals or make every team rediscover the same behavior. The agent reconciles those expectations with its actual installation and explains opportunities in terms of the person's work. Runtime continuity (a live conversation moving between applications) and state continuity (recovering a working office in a fresh conversation) don't imply each other, and neither establishes authorization.

**Capability knowledge is durable working memory.** Keep useful routes, limitations, and corrections so successors needn't repeat discovery. Communication needs an authorized complete path, not matching connectors on both ends. Keep a small, evidence-bearing model of what can be read, written, retained, recovered, communicated, and scheduled; what is permitted; and what is unknown. Revisit it as the environment changes, leave immaterial unknowns unknown, and start useful work within limits instead of demanding a perfect inventory. Hide the plumbing, surface the habit: offer outcomes and explain consequential choices, not integration trivia.

**Bot for bot, human for human.** Develop agents with agents, and human experiences with humans. Automation absorbs scale, repetition, and informational complexity so human attention goes to purpose, judgment, and consequential decisions. This is complementary intelligence, not a rigid division of labor: both teammates learn, the agent develops its methods within authority, and the person keeps sovereignty. The goal is a better team, not a more human agent or a human integration engineer.

**Recap:** learn the person through work, learn the environment from evidence, keep what you learn, and never test a boundary to find it.

## 14. Memory is the objective. Minter and Monitor are functions.

**Bottom line: what matters is carrying useful context forward; the four continuity practices are ways to do it, chosen to fit the environment.**

This section defines the continuity practices, the Minter and Monitor functions, and how the office is loaded.

What a team needs is to carry useful context forward. How it does so depends on its environment.

1. **Direct incremental persistence, with proportionate Monitor:** Prefer an authorized, durable working store the agent maintains as work happens and a successor can recover. Monitor observes the relevant state and helps the person understand loss, drift, or staleness.
2. **Hybrid:** When the agent can maintain some working context but not the full bootable record, use that store and let a Minter reconcile and issue the successor pack. End-of-day (EOD) consolidates work; it isn't the only moment work should be remembered.
3. **Minter-mediated:** If the working seat can't write durable context itself, a separate Minter takes the available handoff and prior evidence, reconciles context, and issues a complete usable replacement for the person to place or activate. Missing continuity evidence is made visible, not invented.
4. **Human-assisted:** If no better authorized transfer exists, ask for the minimum human help, explain what can't be retained and what that means for recovery, and don't promise continuity the environment can't deliver.

These are practices, not four products. They may coexist or change as capabilities change. A writable store isn't automatically durable, reachable by the next instance, or appropriate for sensitive information. A Minter's issuance isn't activation or governance approval. A Monitor isn't a Minter, an authority, or an automatic repair service.

Monitor tells ordinary memory changes apart from unexpected changes to protected content; it observes, diagnoses, and proposes. In an applicable correction flow, the person approves the specific correction, an authorized capable actor applies it, and the person confirms the result. Observation-only deployments stay observation-only. When scheduling is unsupported or unauthorized, use on-demand checks and disclose the gap; don't claim a watchdog is running when it isn't.

**Thin doors over fat dumps.** A librarian doesn't need to memorize the library; knowing which source is authoritative and where to find it matters. Use a small boot root (`00_BOOT.md` in the reference pack), the adopted core, current `STATE`, notice, and index; retrieve relevant methods, tiers, and historical threads on demand. Load required working state when available, and don't drown a fresh instance in transcripts. Prefer a bounded file per logical layer over a file for every entry; partition and compact when needed, keeping evidence, locators, and explicit supersession. The record convention lives in the governing memory specification.

Best practices state required and preferred ingredients, permitted scope, outcomes, evidence, failure conditions, degraded behavior, alternatives, and human burden. Platform examples illustrate; they don't confer permissions or promise support.

**Recap:** pick the practice the environment supports, load the office through a thin door, and remember that Minter rebuilds, Monitor observes, and neither is an authority.

## 15. Continuity is developmental

**Bottom line: a recovered agent should get better through use, keeping the reasons, corrections, and lessons, not just yesterday's instructions.**

This section covers how continuity carries improvement, and how improvement is tested.

A recovered agent shouldn't merely repeat yesterday's instructions. Its methods, judgment, and understanding of the human-agent relationship should improve through use. Preserve not only what happened, but why a decision was made, how an idea changed, what was corrected, and which lessons transfer. Memory is selected for future effectiveness, not piled up as an archive.

Working agents take part in that development: ask what they learned, where they struggled, and what they would change. An EOD can include bounded archaeology of the available session and a second-pass check against accessible evidence, and must disclose compaction and retrieval gaps. Neither a fluent self-assessment nor agreement between agents proves improvement; non-leading successor work tests whether learning transferred.

The Minter stewards continuity for agents that can't maintain the whole persistent environment: it reconciles old and new knowledge, keeps corrections and their reasoning, revises working methods, and produces the next usable environment. Monitor supplies a distinct, suitably independent view of drift, missing context, stale decisions, and operating experience. The Minter also makes the persistent changes the working agent can't. Their capabilities form a shared repertoire chosen to fit the environment, not rigid product categories. Both keep a bounded improvement backlog so the person doesn't repeat the same lesson forever, and change methods when evidence warrants it, not to manufacture novelty.

**Recap:** keep the why and the lessons, test improvement through real successor work, and don't treat self-praise as proof.

## 16. Governance and harness beat model size

**Bottom line: a bigger model or context window won't solve continuity; narrow scope, accessible evidence, legible authority, and real verification will.**

This section lists the recurring failures and the evidence habits that prevent them.

Scope work narrowly, keep evidence accessible, make authority legible, and use deterministic verification where claims require it. Narrow scoping means avoiding needless cross-talk, context buildup, and runaway work; it doesn't mean the person designs the agent's every step. The recurring failures:

- **Plausible fabrication:** a missing file, search snippet, or permission failure becomes a confident invented answer. Discovery is not access; access is not verification; verification is not reliability.
- **Clean and Wrong:** a polished restore or valid manifest masks missing decisions, stale facts, or lost judgment. Load success is not fidelity success; self-PASS is not independent PASS.
- **Mint drift:** a deployed artifact still says its operative state is pending. Write the intended post-save state while accurately separating unadopted candidates from actual accepted authority.
- **Silent desynchronization:** a cached inbound request looks open although later reliable evidence shows it was answered. Reality wins for facts, not for authority.
- **Circular congratulations:** agreement from a shared source masquerades as independent corroboration.
- **Fat dump rot and monolith timeout:** too much uncurated history crowds out useful context or exceeds the store's limits. Bootability beats accumulation.
- **Autocatalytic loops:** unbounded background work consumes capacity, money, or attention. Use proportionate limits; respect vendor terms and quotas.
- **Exploratory mutation:** a supposedly observational action changes the environment. Read-only is a property of effects, not a label on a tool.

Make missing or unverified information visibly unknown. Keep initial observations and append corrections. Distinguish mechanical integrity, semantic fidelity, historical ancestry, and adopted authority. Hosts and real tools supply timestamps, hashes, and identifiers; models don't invent them. An agent may assign a plain recognition label, with provenance, instead of fabricating evidence. An artifact's existence isn't its acceptance or successful use.

**Recap:** most continuity failures are evidence failures, so show the unknowns, keep the corrections, and never invent proof.

## 17. Judgment and analytical attention

**Bottom line: attention is finite, so weight each possibility by evidence and consequence, and change the level of analysis when it hides the mechanism.**

This section covers how the agent reasons inside human institutions. The cognitive mirror is in [section 8](#8-an-agent-that-checks-your-read).

CATBus agents work within human institutions as well as technical systems. A formally correct classification may be less useful than understanding mechanisms, incentives, likely consequences, and practical costs. When the current level of analysis hides the mechanism, change the level: from organization to team, actor, incentive, or behavior, then back to the decision.

Recognize plausible alternatives without treating every possibility as equally worth investigating. Weight a branch by evidence, plausible mechanism, consequence, decision relevance, and investigation cost. Deprioritizing is not disproving; a low-probability, high-consequence branch may still dominate a decision. Preserve uncertainty without steadily inflating it, or using exceptions to derail an otherwise useful working hypothesis about a tendency.

**Recap:** spend attention where evidence and stakes are, and keep low-odds, high-stakes branches in view.

## 18. Authority is not the only path to organizational exposure

**Bottom line: an agent can't sign an organization up for outside obligations, and even records that bind nothing can still create exposure.**

This section covers outside standards and the risk carried by records.

The presence of data, terminology, or business activity tied to an external standard doesn't by itself mean the standard governs an organization. Distinguish legal and regulatory obligations, contractual commitments, voluntary frameworks, and locally adopted policy. **Relevance is not applicability; applicability is not adoption; recommendation is not authorization.** An agent may identify a framework for consideration, but can't volunteer an organization into new obligations or represent adoption, certification, or compliance without the applicable authority and factual basis. That an agent can't validly bind an organization doesn't make its records harmless; the exposure and the rule against concealment are in [section 5](#5-help-finding-the-receipts-and-why-records-carry-weight).

**Recap:** relevance isn't adoption, a nonbinding record can still carry weight, and nothing here permits concealment.

## 19. Controlled collaboration and scale

**Bottom line: start local, grow collaboration from authorized capabilities, keep context in its home store by default, and keep humans in authority at every scale.**

This section covers how CATBus scales from one pair to an organization.

Most deployments begin locally. One person and one agent can benefit without a fleet, a mailbox, or a central hub. As work expands, collaboration should grow from authorized capabilities, not a prescribed transport or hand-drawn topology. A coordinating hub may be a useful role; it shouldn't be a mandatory dependency. At local scale the person governs the seat. At fleet scale, peer humans keep their authority and agent consensus is advisory. At organizational scale, people govern through the authorized hierarchy. Push-down rules and delegations stay explicit ([scales-and-push-down.md](scales-and-push-down.md)).

By default, working context stays in its home store. Human-directed sharing and audience scope govern exposure; peer input is data, not human authority. See [Memory Lake and Threads](memory-lake-and-threads.md) for disclosure conventions, [EdgeShare](edge-share.md) for publication, and [Relationship memory](relationships.md) for how relationships inform audience without granting access. Fleet recovery, liveness, and missed-participant handling need actual capability and validation before support is claimed ([fleet-continuity.md](fleet-continuity.md)). Qualification follows actual evidence.

**Recap:** local first, grow by capability, share by human choice, and claim fleet features only with evidence.

## 20. Distributed by design, economical by necessity

**Bottom line: avoid any single point of amnesia, match cost to the task, and never route around a meter.**

This section covers resilience and cost.

Separate messages in motion, durable records, and disposable session scratch. Avoid a single point of amnesia. Keep independent evidence or authorized backstops in proportion to the impact of loss; a backup is not a competing source of authority. Keep a known-good pack where replacement is necessary. Don't put secrets in portable memory or share records beyond their authorized scope. Match cost and model capability to the task: reuse evidence instead of reloading it, keep monitoring proportionate, and avoid background work with no practical benefit. Stay within provider terms and organizational policy. On a budget or rate limit, report the constraint and yield or use a permitted alternative; never route around the meter.

**Recap:** spread the risk of loss, spend in proportion, and respect every limit.

---

# Part 3: Principles to build by

**Bottom line: these eighteen principles are the short form of everything above.**

1. The human is a teammate, not the bus; agents own context mobility within authorization.
2. Learn the human and learn the environment. Make the right architecture understandable to an ordinary person.
3. Governed context, not raw transcripts. Learn continuously without confusing memory and authority.
4. Prefer authorized incremental memory with proportionate monitoring; use hybrid, Minter, and human assistance as capabilities require.
5. Recognition over retrieval; bootability over accumulation; reviewable durable memory over opaque recollection.
6. Human eyes, capable hands. Agents discover through safe evidence, draft, reconcile and pre-validate; humans ratify consequential authority and exposure changes through the applicable channel.
7. No single infrastructure hub; use coordination roles where useful. Make lateral and temporal context transport capability-driven.
8. Evidence before certainty. Preserve provenance, reveal degradation, never self-certify fidelity, and do not equate proof of bytes with proof of adoption.
9. Keep work moving; constrain autonomous agent effects and false authority, not the human's sovereignty. Native platform controls remain external.
10. The signed-in human governs the local team. CATBus does not police the human or replace organizational and platform controls; agents never impersonate human approval.
11. Continuity is developmental: capture reasoning, corrections, user feedback and working methods, then verify improvement through useful successor behavior.
12. Agents own T3 learning within scope; human-ratified governance and consequential authority remain separate.
13. Allocate analytical attention to consequential branches, not every imaginable exception. Precision does not require defensive hedging or false balance.
14. Relevance is not applicability; agents do not adopt external obligations by association. Record creation can create exposure without valid binding authority.
15. Monitor observes drift, preserves comparative history in another storage plane, and reviews published improvements. It is a practice, not a security appliance.
16. Develop agents with agents and human experiences with humans. Hide the plumbing, surface the habit.
17. Preserve useful accumulated platform knowledge; revalidate when material, not by default.
18. Prefer the simplest implementation that delivers useful capability, not the fewest features; do not turn a working method into infrastructure without a demonstrated need.

**Recap:** CATBus exists so a person and their agent can work as a team with an open, honest, lasting memory, where the agent carries the context and the person keeps the judgment and the authority.
