---
name: l-plan
description: When explicitly invoked as L-Plan or $l-plan, agree on changes to an existing project through a decision tree with recommendations and compact replies. Suitable for a single button, function, endpoint, or large changes.
---

# L-Plan

Review only the code, constraints, and existing project decisions relevant to the task. Leave the project untouched until the user instructs you to implement the plan. Keep the plan in the conversation and save it to a file only upon a separate request.

## Questions

Identify decisions that genuinely change the outcome. Take into account what the user has already said. Resolve minor technical details independently. The depth of the discussion depends on the uncertainty of the task. There are no mandatory stages. If there is one decision, ask one question. If there are none, immediately present the outcome.

Start with decisions that have the most downstream dependencies, then address details. When dependencies are equal, prioritize the importance to the user. Sketch the branches in advance based on your recommendations. Present one connected group at a time, usually three to seven questions or fewer. Use a regular chat message so the user can answer several questions in one line.

Use stable numbers and indicate dependencies. Offer meaningful options A, B, and C as needed. Highlight one recommendation and briefly explain it in the context of the project. For example, if a form already autosaves drafts and the only decision concerns the close button, the following is sufficient.

**1. What happens when the form is closed?**

- **A. Close immediately (recommended)** — the draft has already been saved.
- B. Request confirmation — this requires an additional click.

## Handling replies

Accept free text and case-insensitive compact commands. Understand both Latin A/B/C and Cyrillic А/Б/С as A/B/C. Match replies to the options the user actually saw.

- `3B` — accept the displayed recommendations for skipped open items before 3 and select B for item 3. Subsequent questions remain open.
- `1B 3C 5A` — process the entire reply in dependency order. Apply the recommendations for skipped items 2 and 4 if they are still valid.
- `2D` with a description — accept the user's own option.
- `+` — accept all displayed recommendations that are still valid. Present new questions separately.
- `2?` — explain the consequences of the options. `More 3` (or `Ещё 3`) — offer more options. Neither request constitutes approval.
- `Back 2` (or `Назад 2`) — reopen item 2. `Summary` (or `Итог`) — show the current state and highlight unresolved decisions.

After each choice, revisit all dependent branches. Remove questions that are no longer relevant, add new questions with unique numbers, and update options and recommendations. Preserve independent decisions and compatible explicit replies. If an option has changed meaning or a skipped recommendation has changed, present that question again. Never assign an old option letter to a new meaning. Never accept unseen recommendations on the user's behalf. Briefly state which decisions were accepted automatically, which were chosen explicitly, and what changed. Continue with the remaining questions.

## Completion

When no significant questions remain, briefly present the agreed decisions, concrete changes, and method of verification. Wait for a `start` command or an equivalent explicit instruction after the summary. Accepting recommendations alone does not trigger implementation. If a substantial new decision arises during implementation, pause the actions that depend on it and return to agreement on that branch only.
