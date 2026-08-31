# Intent Lock Loop

> Lock the real intent before Codex plans or executes.

[中文](README.md) · [Installation](#installation) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Example](#complete-example)

Many AI rework loops are caused by consequential assumptions made while the goal, scope, success criteria, or authorization is still unclear.

**Intent Lock Loop** is a Skill for Codex. It finds ambiguities likely to change the outcome, resolves them through a short sequence of decision-oriented questions, then states a compact requirement contract before it starts work.

```text
Ambiguous request → identify outcome-changing gaps → ask 1–3 high-value questions per round → intent locked → requirement contract → execution
```

## What problem does it solve?

“Add sharing to my workout-tracking app” leaves consequential choices open: what is shared, who can view it, what data needs redaction, and what counts as complete? Starting immediately forces Codex to guess. A fast implementation of the wrong assumption is still rework.

The Skill is not a questionnaire for every request. It activates only when an ambiguity can materially change the goal, scope, deliverable, success criteria, key trade-off, or authorization. Low-risk work with one clear path proceeds directly.

| Direct execution | Intent Lock Loop |
|---|---|
| The model fills in consequential assumptions | Assumptions are surfaced and confirmed |
| Fast work can still be the wrong work | Alignment happens before execution cost |
| Fit is discovered at the end | A checkable requirement contract exists at the start |

## How it works

The Skill checks six areas: goal, deliverable, scope, success criteria, constraints, and authorization. It prioritizes high-risk authorization and goal questions, asks only one to three high-information questions per round, and always offers an “other / clarify” path. Answers accumulate in an intent card. Once no blocking gap remains, it states a requirement contract instead of silently guessing.

## Installation

### Option 1: Download the ZIP

1. Download this repository as a ZIP, or clone it.
2. Place the `intent-lock-loop` folder in the Skills directory for your Codex environment.
3. Restart or refresh Codex so it discovers local Skills again.

```text
intent-lock-loop/
├── SKILL.md
└── agents/
    └── openai.yaml
```

> Skill locations differ by Codex environment. Use the client’s Skill management entry point and preserve the relative locations of `SKILL.md` and `agents/openai.yaml`.

### Option 2: Project instructions

If local Skill installation is unavailable, add `SKILL.md` to project-level agent instructions. Activate it only for consequential ambiguity, so normal work does not become an interview.

## Quick start

Call it explicitly after installation:

```text
Use $intent-lock-loop to clarify my request before execution.
```

Then give it a request with real decision points:

```text
Add sharing to my workout-tracking app.
```

Codex should clarify the shareable content, privacy requirements, and acceptance criteria first. It should state a short requirement contract before planning or editing code.

## Complete example

**User:** “Publish this product for me.”

The Skill should identify that the channel, materials, timing, and external authorization are unknown. It confirms authorization and target channel first, asks only questions that can still change the outcome, and then states a contract such as:

> My understanding: publish a product update for existing users through the agreed channel. The deliverable includes release notes and artwork, but excludes paid promotion. Success means the content is reviewed before publication. I have authorization to publish externally. Unspecified copy follows the existing brand voice.

Only then should the agent enter a publishing workflow.

## When to use it

Good fit: new features, multi-file changes, vague development requests, external publishing or messaging, deletion or payments requiring explicit authorization, and work needing an auditable deliverable.

Not a good fit: a fact lookup, a low-risk change with one path, or a complete request that already specifies the goal, scope, acceptance criteria, and authorization.

## Design principles

- **Ask less, not blindly.** Resolve only blocking ambiguity.
- **Use available context first.** Do not ask for information already present in the conversation or workspace.
- **Ask questions that decide something.** Prefer mutually exclusive, outcome-oriented options.
- **Confirm authority separately.** A choice does not replace authorization for irreversible or external action.
- **Lock before acting.** Show a concise contract before planning or execution.

## License

This project is released under the [MIT License](LICENSE).
