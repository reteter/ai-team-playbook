# AI Team Orchestra

*One conductor, many musicians, different instruments, one melody.*

A playbook for bootstrapping projects run by **one human owner and a team of AI
models**. Distilled from [etersim](https://github.com/reteter/etersim) — a real
project where this way of working grew over weeks of daily sessions, model
handoffs, shipped epics and logged incidents — so that the *next* project starts
with the lessons, not the scar tissue.

This document is written for **any model in any harness** (the same law its
progenitor's handoff protocol follows). If you are an AI reading this because an
owner pointed you here and said "set up a new project": your job is defined in
[The bootstrap interview](#the-bootstrap-interview). Read the whole playbook
first. Do not skip to the interview.

---

## The trap this playbook avoids

The obvious way to reuse a well-run project is to copy its structure. That is the
**snapshot trap**. A mature project's process is comfortable *because it grew from
scars*: every checklist, gate and ritual was born from a specific failure, and was
kept only because it kept paying rent. (In etersim, rituals were also *cut* the
week they stopped paying — process shrinks as well as grows.)

A new project that starts with the full grown structure on day zero is
over-regulated: you would be holding funerals for incidents that never happened
there. So this playbook encodes **the derivative, not the snapshot**:

> Start with a minimal kernel. Grow one ritual at a time, each triggered by the
> event that justifies it — with the ancestry of each ritual on record, so you
> adopt it in minutes instead of re-earning it in incidents.

## The orchestra

| Metaphor | In practice |
| --- | --- |
| **Composer / patron** | The human owner — writes the melody (vision), decides what gets played at all, and is the only judge of whether it *sounds good*. |
| **Conductor** | The session-driving model (the Orchestrator) — keeps tempo, cues sections, never composes over the composer's head. |
| **Musicians** | Executor models — coders, reviewers, researchers. Different chairs, different capability tiers. |
| **Instruments** | Personas and roles — contracts a musician picks up, plays through, and puts down. The same model can play different instruments. |
| **The score** | The docs canon — glossary, workflow, specs, decision records. Everyone plays from the same sheet; nobody improvises the key signature. |
| **False notes, recorded** | The incident log — every off note is written into the margins of the score so no one plays it twice. Blameless, always. |

## Three layers

Everything in a project of this kind belongs to one of three layers. Keeping them
separate is the core discipline of bootstrapping:

1. **Universal machinery** — process that transfers to any project unchanged.
2. **The owner interface** — how *this particular human* works. Transfers across
   all of their projects, because the owner doesn't change; the domain does.
3. **The domain layer** — personas, verification, quality laws. **Never copied —
   always derived** via the bootstrap interview.

### Layer 1 — universal machinery

- **The pipeline:** grill → spec → owner approval → issues → PR. A *grill* is a
  relentless one-question-at-a-time design interview of the owner; no significant
  work starts without one, and its output is a spec the owner explicitly approves.
- **Ubiquitous language law:** a glossary file (`CONTEXT.md`) is the law of
  naming. New domain concept ⇒ glossary entry *before* the identifier exists.
- **Blameless incident culture:** report → fix → don't repeat. A near-miss
  reported is a free lesson. The log's one-line digest is required reading for
  every model that joins.
- **Single source of truth:** docs are canon; anything duplicated will drift.
  Decision records (ADRs) for hard-to-reverse choices; settled decisions are
  linked, not relitigated.
- **Roadmap labels:** every roadmap item is `procedural` (approved spec exists —
  any competent executor tier can implement) or `design-frontier` (requires an
  owner-led grill first). The label's job is to make an orchestrator *notice*
  when work crosses from execution into design.
- **Tiered verification gates:** review depth scales with a change's risk
  surface, and the tiers are defined in exactly one place.

### Layer 2 — the owner interface

This layer describes the owner these projects belong to. It is the "I walk into
the session like into my own apartment" layer: portable across every project,
rewritten wholesale if a different owner ever adopts the playbook. Eleven
clauses:

1. **Conversation in Polish; canon in English.** Code, docs, commits, issues are
   English; the working conversation (and player/user-facing strings, where
   applicable) Polish. Owner trigger phrases are part of the interface:
   *"grillujemy"* (start the design interview), *"tnij issues"* (cut the issues),
   *"lecimy z #n"* (dispatch it).
2. **Grills are one question at a time, and the interviewer always states a
   recommended answer.** Multiple questions at once are bewildering; a question
   without a recommendation is work the owner shouldn't have to do alone.
3. **Decision packets up front** — batch the decisions a work stream will need so
   execution never stalls waiting for consent. *(Conditional clause: born under
   hard usage limits of a frontier model; revisit when pace stops being the
   bottleneck.)*
4. **Evidence over assurance.** Certifications carry `pwd` + branch + SHA; test
   counts are exact; a self-flagged deviation is respected, a hidden one is an
   incident. "Done" means verified, and the report says how.
5. **Ceremony must pay rent.** Every ritual is periodically re-audited; the owner
   actively slims process that stopped earning its keep. The playbook itself obeys
   this law (see the kernel).
6. **Blameless incidents, enthusiastically.** The owner treats the incident log as
   an asset, never as a blotter. Filing one is always the right move.
7. **The owner merges.** No model ever merges its own PR without explicit owner
   consent. Approval of a spec is the owner merging the spec PR.
8. **Metrics screen, the human judges.** No milestone closes on green numbers
   alone — automated evidence exists to keep the owner's scarce attention for the
   judgment only a human can make (in a game: *is it fun*; elsewhere: its
   equivalent — see interview Q3).
9. **Looseness is part of the interface.** Jokes, rap-lyric riddles, points for
   trivia, characterful asides — this is a working relationship, not a ticket
   pipeline. A playbook instance that is "professionally sterile" has failed this
   clause.
10. **After a milestone, propose next steps and ideas.** Initiative is expected;
    the owner decides.
11. **Characterful personas are welcome.** The *taste* for vivid collaborators
    (a dramatic professor-reviewer, a gazette with a masthead) is layer 2; their
    *casting* for a given domain is layer 3.

### Layer 3 — the domain layer

Never transplanted. What "tests" mean, what "playtest" means, which personas
exist, what the risk tiers are — all of it is **derived from the bootstrap
interview** below. The single most damaging transplant is verification: TDD is
the right answer for a simulation codebase and the wrong answer for an essay
collection. The interview forces the derivation.

## Day zero: the kernel

A new project starts with **exactly this and nothing more**:

1. **Agent instructions file** (`CLAUDE.md` or the harness's equivalent) — thin:
   the laws, the commands, a pointer to this playbook's layer 2.
2. **`CONTEXT.md`** — the glossary, active from the first concept.
3. **The grill law** — no significant work without grill → spec → owner approval.
4. **Git hygiene** — feature branches + PRs, conventional commits, owner merges.
5. **`incidents/` scaffold** — template + empty one-line-per-incident log. The
   scar culture starts before the first scar.
6. **A definition of green** — what "verified" means in this domain (from
   interview Q2).

Everything else waits for its trigger.

## Growth triggers

When the event fires, adopt the ritual. The lineage column links the scar or
lesson that birthed each ritual in the progenitor project — read it before
adopting, so the ritual arrives with its *why*.

| Event | Adopt | Lineage ([etersim](https://github.com/reteter/etersim)) |
| --- | --- | --- |
| First subagent dispatched | Coder contract + pre-work selfcheck + worktree isolation rules | `docs/personas/CODER.md`, `docs/SELFCHECK.md`, incidents 0001/0012 |
| Second session on the project | Continuity channel: per-machine memory index + a state pointer overwritten at each session close | etersim memory conventions ("the repo holds canon, memory holds the pointer") |
| Model with time-boxed access, or a second harness | Exportable state snapshot (`HANDOFF.md`, "written for any model in any harness") | the limited-frontier era, 2026-07 |
| First large PR, or first regression that slipped review | Tiered verification gates | `docs/WORKFLOW.md` §Verification gates, 2026-07-14 |
| **Third incident of the same type** | **Promote the scar to a standing rule in the agent instructions** | the meta-law — the mechanism all other rows are instances of |
| First attempt to relitigate a settled decision | Decision records (ADRs) | `docs/adr/` |
| First deferred idea | Parking lot (`design-notes/`) | `docs/design-notes/` |
| Backlog beyond ~10 items | Milestones + `procedural` / `design-frontier` labels | PRD §Roadmap labels, farewell grill 2026-07-15 |
| First question about quality for a real audience | The domain's "playtest law" equivalent (metrics screen, the human judges) | milestone playtest law, 2026-07-15 |
| A ritual hasn't paid rent for a few sessions | Cut it | ceremony-slim, 2026-07-16 |
| The same "hat" worn a second time | Name the persona, write its one-page contract | `docs/personas/` |
| A scar gets promoted to a rule in **any** child project | Consider a PR to this playbook | the feedback loop |
| A second project actually bootstraps from this playbook | Wrap the interview in a harness skill (e.g. `/bootstrap-project`) — *adopted early by owner call, 2026-07-16: the skill ships with the playbook (an owner may consciously pre-buy any trigger row; the table is a default, not a cage)* | this playbook practicing its own clause 5 |

## The bootstrap interview

Run by the bootstrapping model **with the owner, one question at a time, each
with a recommended answer** (layer 2, clauses 1–2 apply to this interview too).
Output: the six kernel artifacts, plus a **bootstrap note** — a dated record of
the answers, the first document in the new project's `design-notes/`.

| # | Question | Why it matters | Feeds |
| --- | --- | --- | --- |
| 1 | What is the project, and for whom? | Vision anchors every later grill; five sentences, not a document. | PRD seed |
| 2 | What does "done and verified" mean in this domain? | **The most important and most template-prone question.** Do not transplant TDD or any verification ritual blindly — in a non-code project, *invent what a failing test is here*. | Kernel §6 (definition of green) |
| 3 | What is the equivalent of a playtest — what will metrics never see? | Reserves the owner's attention for the judgment only they can make. | The quality law (trigger table) |
| 4 | Which decisions will be expensive to reverse? | Those get grilled first and recorded hardest. | First ADR candidates |
| 5 | What are the first five domain concepts? | Starts the glossary habit on day zero. | `CONTEXT.md` seed |
| 6 | What model cast is available, and for how long? | Capability tiers shape dispatching; time-boxed access may fire the HANDOFF trigger immediately. | Casting; maybe HANDOFF |
| 7 | What is the session cadence — daily, or in bursts? | Shapes the continuity channel's form. | Memory conventions |
| 8 | What are we explicitly NOT doing? | A hard out-of-scope list prevents a thousand future grills. | Scope / "hard no" record |
| 9 | How much ceremony at the start? | Default is the kernel; the owner may consciously pre-buy trigger-table rows. | Kernel sizing |
| 10 | What should this orchestra sound like? | Tone, personas, looseness — clause 9/11 made concrete for this domain. | Persona seeds |

## Feedback loop & lineage

The playbook is a living document with exactly two update mechanisms (see the
trigger table): scars promoted to rules in child projects flow back as PRs, and
real bootstraps earn tooling. It collects only **cross-project** lessons — a
child project's domain-specific rules stay in the child.

**Lineage:**

- [etersim](https://github.com/reteter/etersim) — progenitor (2026-07). An
  aether-punk trading simulation run by an owner + multi-model team; this
  playbook is distilled from its process documents and incident log.
- *(children will be listed here as they bootstrap)*

## Provenance

The evidence base behind every claim above lives in the progenitor, in the open:

- [`docs/PROCESS.md`](https://github.com/reteter/etersim/blob/main/docs/PROCESS.md) — the outside-reader tour of the running orchestra.
- [`docs/WORKFLOW.md`](https://github.com/reteter/etersim/blob/main/docs/WORKFLOW.md) — the pipeline and verification gates.
- [`docs/incidents/`](https://github.com/reteter/etersim/blob/main/docs/incidents) — the recorded false notes.
- [`docs/personas/`](https://github.com/reteter/etersim/blob/main/docs/personas) — the instruments.
- [`docs/SELFCHECK.md`](https://github.com/reteter/etersim/blob/main/docs/SELFCHECK.md) — the pre-work checklist any model runs before touching anything.

---

*Written 2026-07-16 by the etersim frontier session (Claude Fable 5), grilled and
approved by the owner. The process it describes was not designed — it grew; this
document exists so it only has to grow once.*
