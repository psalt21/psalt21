# Phil Salter

**Hands-on Software Engineering Manager** · Saratoga Springs, UT · [Career history & recommendations on LinkedIn](https://www.linkedin.com/in/philipsalter)

Engineering management isn't status meetings and ticket hygiene. It's designing the specs, automated quality gates, and developer tooling that let a small team — and the AI coding agents working beside it — ship reliable production software across web, mobile, and native desktop platforms. I lead small teams, still write production code, and build the systems I ask my teams to rely on.

## Start here

Pick a path based on what you want to evaluate and how much time you have:

| Time | If you want to see… | Where to go | What you'll get |
| :--- | :--- | :--- | :--- |
| **~30 sec** | The quick proof | [**▶ Live Interactive Walkthrough**](https://psalt21.github.io/engineering-delivery-playbook/) | Click through a real gate stopping an AI agent from skipping verification or approving its own work |
| **~2 min** | Operating model & quality gates | [**Engineering Delivery Playbook**](https://github.com/psalt21/engineering-delivery-playbook) | Spec-first operating rules, dark/light workflow diagrams, and the CI gate engine |
| **~3 min** | The process in action | [**Built with this process**](#built-with-this-process) | Three shipped architecture showcases spanning B2B SaaS + ERP, native macOS/iOS live show control, and delivery tooling |

## Built with this process

Different industries, different platforms, different failure modes — one disciplined, gate-enforced delivery system shipping real software across all three:

| Showcase | Domain & Platform | What it proves |
| :--- | :--- | :--- |
| [**Field Ops Architecture**](https://github.com/psalt21/field-ops-architecture) | **B2B Field Operations SaaS**<br>Web + Mobile PWA · TypeScript, Next.js, ERP | Production-proven multi-role RBAC scoping, offline-resilient mobile unit rollups, role-gated deficiency workflows, and idempotent ERP billing sync *(44 tests)* |
| [**TechDeck Architecture**](https://github.com/psalt21/techdeck-architecture) | **Live Entertainment & Show Control**<br>Native macOS + iOS · Swift, `AVAudioEngine`, DMX | Real-time audio and lighting cue execution, hardware show-safety isolation, and local-network companion remote sync *(42 tests)* |
| [**RadDash Architecture**](https://github.com/psalt21/raddash-architecture) | **Engineering Productivity & Delivery**<br>API-First Web App · TypeScript | Custom delivery tracker that flexes from fully human-led to maximum AI automation under the same gates: lane preconditions, captioned Prove-It videos, bot vs. human time accounting, and webhook-driven agent loops |

Because a process nobody enforces is just a suggestion, [**RadDash**](https://github.com/psalt21/raddash-architecture) operationalizes the [**Playbook**](https://github.com/psalt21/engineering-delivery-playbook) — and [**Field Ops**](https://github.com/psalt21/field-ops-architecture) and [**TechDeck**](https://github.com/psalt21/techdeck-architecture) show that same system delivering production software across completely different domains and tech stacks.

## RadDash: one system, any level of automation

I designed RadDash, the delivery system and sprint board my team ran on at a construction company. Four engineers, including me, and a product designer used it to manage a mixed human and AI workflow in one place.

Its strength is flexibility. It supports fully human-led development, maximum AI automation inside one engineer's own workflow, and everything in between, with the same quality gates either way.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/cards/raddash-flex-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/cards/raddash-flex-light.png">
  <img alt="One system, any level of automation. Human-led: people write, build, and review. Mixed: developers hand pieces of work to AI agents and keep the rest. AI-automated: an individual contributor lets agents carry a ticket from spec to pull request while a person still approves it. The same gates apply at every level: a written spec, automated QA and security checks, a recorded Prove-It verification, human code review and approval before merge, and a large automated test suite enforced in CI." src="docs/cards/raddash-flex-light.png" width="360">
</picture>

The gates sit in front of a field-operations app that supported 54 active users and tracked tens of millions of dollars across 92 construction projects, backed by a ~9,400-test suite enforced in CI and no production downtime from our code.

It also grew past engineering. Software management, developers, product, stakeholders, and end users all feed the same process. Stakeholders follow project status and raise needs, and the field-operations app has RadDash built in, so end users send feedback, bug reports, and feature requests from inside the app they are reporting on. Each one lands automatically in the RadDash review inbox to be refined before it is pulled into a sprint.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/cards/raddash-feeds-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/cards/raddash-feeds-light.png">
  <img alt="How the process is fed. End users report feedback, bugs, and feature requests from inside the field-operations app, and stakeholders follow status and raise needs. Everything lands automatically in the RadDash review inbox to be refined, then is pulled into the sprint, where software management, developers, and product work it, human-led or AI-automated." src="docs/cards/raddash-feeds-light.png" width="360">
</picture>

The architecture, UI, and tested patterns are in [**RadDash Architecture**](https://github.com/psalt21/raddash-architecture).

## How I lead and build

- **Spec first.** If acceptance criteria aren't written, the work isn't ready to start.
- **Machines check what machines can check.** CI, security scans, and API gates run before a person spends attention.
- **Verify behavior, then review code.** A short recording settles "does it do what we asked?" so code review stays focused on "is it sound?"
- **Fix the system, not the person.** When a defect escapes, tighten the gate that should have caught it.
- **Read the people, not just the numbers.** Hesitation in a standup or friction in a handoff is data too. Reliable metrics free up the time to notice it.

### Why the human side matters more now

Once a team embraces AI-assisted development and a delivery process that guides the flow, metrics stop being the hard part. They're easier to gather and reliably a given. The bottleneck shifts to human communication and disorganization, which leaves more room than ever to pay attention to people.

By "feelings" I don't mean being emotional. I mean human signals (hesitation, friction, alignment, morale) that surface problems before a dashboard does. Reliable data shows what happened. Those signals show why, and what's coming next. Pairing the two is how a team gets better output and reaches the next level of delivery effectiveness.

## Developer utilities *(~1 min each)*

- [**cursorhub**](https://github.com/psalt21/cursorhub) — macOS menu bar app for Cursor IDE that preserves chat history across workspace layouts and gives a team a shared, reusable prompt library.
- [**signal-scout**](https://github.com/psalt21/signal-scout) — macOS menu bar app that tracks RSS feeds on AI engineering processes and productivity systems, summarizes new items, and learns from thumbs up/down feedback.

## Stack

TypeScript · JavaScript · React · Next.js · Node.js · Swift · Python · SQL / MongoDB · GitHub Actions

## Background & contact

For full career history, leadership scope, and 36 peer and leader recommendations, see [linkedin.com/in/philipsalter](https://www.linkedin.com/in/philipsalter).
