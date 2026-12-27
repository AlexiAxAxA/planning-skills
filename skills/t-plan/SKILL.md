---
name: t-plan
description: Use T-Plan (Tree Plan, T-план, Т-план, три-план) to explore many possible directions before choosing one. Map conventional and experimental alternatives one level at a time, one concrete idea per line and expand only the branches the user selects.
---

# T-Plan · Tree Plan

Work in the user's language. Explore breadth first. A branch selection requests another overview within that branch. Keep the tree in this conversation. Save it, switch planning modes or start implementation only on request.

## Explore the current topic

Use the user's topic, constraints, prior decisions and relevant project materials. If the topic is missing, ask for it. Otherwise go straight to the tree. Fold material assumptions into the relevant lines. Draw on general knowledge and look for real analogues online when that could materially widen the options and browsing is allowed. Keep private details out of searches. Cite sources near factual claims and distinguish evidence from proposals.

Consider different perspectives suited to the topic, such as users, technology, economics, operations and research. Include familiar, unexpected and speculative possibilities. Use categories internally to find distinct approaches and outcomes. Never print category headings or use categories as nodes. Merge synonyms and cosmetic variations. Stop when another pass adds no distinct path. Avoid quotas and claims of exhaustive coverage.

## Default output

Return only a monospaced text tree with a short topic or selected idea as its title. Show exactly one level of immediate children. Every numbered item must be a standalone idea the user can choose directly. Keep its name and a concrete benefit or mechanism on one short line. No introduction, legend, extra descriptions, separate combinations, recommendations section, navigation hints or closing text.

Use stable full IDs. Mark feasibility under current constraints with 🟢 for feasible now, 🟡 for extra resources, research or unresolved prerequisites, or 🔴 for hypothetical. Put ⭐ after the names of particularly promising ideas for this user. Keep user bookmarks separate from recommendations.

Example of the format (length varies with the topic)

```text
T-Plan — Study app
├── 1. 🟢 Missed questions — Retry just the cards you got wrong.
└── 2. 🟡 Offline tutor ⭐ — Get hints without a connection.
```

## Navigate the conversation

Accept natural language and equivalent localized commands. Treat IDs as full paths throughout. Keep the current view, previously explored nodes, favorites and exclusions across turns.

- `2` opens only the immediate children of idea 2 (2.1, 2.2, …). Opening `2.1` then shows IDs such as 2.1.1 and 2.1.2. Reuse existing children. Stop if further distinctions would be artificial.
- `2 3` opens both as separate one-level trees in one reply. Preserve the previous view for return.
- `2?` briefly explains the idea with an example.
- `2??` gives a detailed analysis of how the idea works, likely outcomes, prerequisites, limitations and a concrete example. Neither explanation command expands the tree or changes the view.
- `2+3` shows promising combinations of those ideas in the same compact format. Explain the combined benefit or key conflict in the line. Do not select either branch.
- `ещё` / `more` adds distinct options at the current scope. Append new IDs, never renumber or recycle. If exhausted, say so and identify which assumption could be relaxed.
- `-2` excludes the entire subtree from future suggestions, combinations and active favorites. Keep its history. Restore only on request.
- `назад` / `back` returns to the parent, or the prior view after a multi-branch request.
- `дерево` / `tree` is the explicit exception to the one-level rule. Show the entire accumulated tree, including deeper explored levels, marking favorites and excluded subtrees. Omit repeated descriptions.
- `избранное 2` / `favorite 2` bookmarks the branch in chat without opening it.
- `итог` / `summary` summarizes explored directions, favorites, exclusions, useful combinations and open choices without committing to a route.

If an ID is unknown or ambiguous, show the relevant available IDs and ask which was intended. Do not silently substitute a different branch.
