# L-Plan & B-Plan

![L-Plan and B-Plan: two ways to plan with AI](assets/cover.svg)

Two interactive planning skills for AI agents. Make consequential decisions together, agree on a plan, and move from conversation to action with a clear understanding of what comes next.

[![License: MIT](https://img.shields.io/badge/license-MIT-256d63)](LICENSE)

## Choose your planning method

| | [L-Plan](skills/l-plan/SKILL.md) | [B-Plan (Breakthrough)](skills/b-plan/SKILL.md) |
|---|---|---|
| Best for | Changing an existing project | Developing a path from a problem to a result |
| Structure | A dependency-aware decision tree | Goal, narrative thread, obstacles, solutions and checks |
| Typical use | A feature, button, API endpoint or architectural change | A research paper, product, research question or complex project |
| Outcome | Agreed changes and a verification method | A coherent sequence of actions or chapters with evidence and checks |

## L-Plan

![L-Plan decision tree with a recommendation, branches, review and execution](assets/l-plan.svg)

L-Plan is a conversational method for planning changes to an existing project. It asks only about decisions that materially affect the outcome, recommends a choice with project-specific reasoning, and revisits dependent decisions when an earlier choice changes.

Try:

> Use $l-plan to plan adding a draft-saving feature to this app.

The agent examines the relevant project context and presents the next decision or a small group of related decisions. You can answer several at once, reopen a choice or ask for alternatives. Once all consequential decisions are agreed, the agent summarizes the proposed changes and waits for an explicit instruction to start implementation.

## B-Plan — Breakthrough

![B-Plan path from a goal through obstacles and verifiable solutions](assets/b-plan.svg)

B-Plan is a conversational method for creating an end-to-end route from a problem to a desired result. It starts with a goal and a connected narrative thread, identifies the obstacles along the way and offers evidence-informed ways to overcome them. Every proposed solution has a verification method.

Try:

> Use $b-plan to develop the argument for a research article about limitations of a forecasting model.

The agent identifies what the reader or project needs to achieve, lays out the full route, and then works through the important choices. For research, the goal can be an open question and the checks can lead to negative results. The final plan connects the selected solutions with their evidence and remaining limitations.

## Compact replies

Both skills support natural-language responses as well as a compact decision syntax.

| Reply | Meaning |
|---|---|
| `+` | Accept all currently shown, valid recommendations |
| `3B` | Select option B for decision 3 |
| `1B 3C` | Answer several decisions together, accepting applicable shown recommendations for skipped earlier decisions |
| `2D my own approach` | Propose a custom option |
| `2?` | Ask about the consequences of the options |
| `More 2` | Request additional alternatives |
| `Back 2` | Reopen decision 2 |
| `Summary` | Review decisions and open questions |

Recommendations that have never been shown are not accepted automatically. The agents revise choices when their dependencies change.

## Installation

Each skill is a self-contained directory containing an English-language `SKILL.md`. Copy the desired directory into your agent's skill directory (for example, your Codex skills directory), or use its `SKILL.md` as instructions in an agent that supports custom prompts. Restart or reload the agent if its skill discovery requires it.

- [L-Plan skill](skills/l-plan/)
- [B-Plan skill](skills/b-plan/)

Invoke them explicitly by name, such as `$l-plan` or `$b-plan`. Both skills are instructions for an agent, with no executable scripts or third-party dependencies.

## License

Released under the [MIT License](LICENSE).
