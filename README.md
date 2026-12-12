# Phil Salter

**Hands-on Software Engineering Manager** · Saratoga Springs, UT · [LinkedIn](https://www.linkedin.com/in/philipsalter)

Engineering management isn't status meetings and ticket hygiene. It's designing the specs, automated quality gates, and developer tooling that let a small team, and the AI coding agents working beside it, ship safely at high velocity. I lead small teams, still write code, and build the systems I ask my teams to rely on.

## The story across my repos

### 1. Project and people management: the operating model

**[Engineering Delivery Playbook](https://github.com/psalt21/engineering-delivery-playbook)** is how I run delivery with engineers and AI agents: written specs before work starts, machine-checkable quality gates, a recorded Prove-It that shows behavior before anyone reads the diff, and human approval before anything ships.

**▶ [Try the 30-second interactive walkthrough](https://psalt21.github.io/engineering-delivery-playbook/)** and watch the API stop an agent from skipping proof or approving its own work.

### 2. Hands-on building: enforcing the model in software

A process nobody enforces is a suggestion, so I designed and built the enforcement myself: **[RadDash Architecture](https://github.com/psalt21/raddash-architecture)**. RadDash is a custom API-first delivery tracker with lane preconditions, captioned Prove-It verification videos, bot vs. human time accounting, and webhook-driven agent loops. The production repo is private. The showcase has system architecture diagrams, a sanitized UI walkthrough, and four tested TypeScript patterns taken from production.

### 3. Developer tooling for AI-assisted work and scale AI-assisted work

Good process needs good tooling around the people using it, and I build that too.

| Project | Why it's part of the story |
| --- | --- |
| [**cursorhub**](https://github.com/psalt21/cursorhub) | A macOS menu bar app for [Cursor IDE](https://cursor.sh). It fixes a daily friction point (losing chat history when a project is opened differently) and gives a team a shared, reusable prompt library. That is how good AI-assisted practices spread beyond one person. |
| [**signal-scout**](https://github.com/psalt21/signal-scout) | A macOS menu bar app that watches RSS feeds for one topic, "AI engineering processes and productivity systems", summarizes new items, and learns from thumbs up/down. It keeps my own practice current as the tools change quickly. |

## How I lead and build

- **Spec first.** If acceptance criteria aren't written, the work isn't ready to start.
- **Machines check what machines can check.** CI, security scans, and API gates run before a person spends attention.
- **Verify behavior, then review code.** A short recording settles "does it do what we asked?" so review can focus on "is it sound?"
- **Fix the system, not the person.** When a defect escapes, I tighten the gate that should have caught it.

## Stack

TypeScript · JavaScript · React · Next.js · Node.js · Python · SQL / MongoDB · GitHub Actions

## Contact

[linkedin.com/in/philipsalter](https://www.linkedin.com/in/philipsalter) · [github.com/psalt21](https://github.com/psalt21)
