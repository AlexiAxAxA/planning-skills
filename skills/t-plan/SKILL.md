---
name: t-plan
description: Use T-Plan (Tree Plan, T-план, Т-план, три-план) to explore many possible directions before choosing one. Map conventional and experimental alternatives in a shallow numbered tree and expand only the branches the user selects.
---

# T-Plan · Tree Plan

Work in the user's language. Explore breadth first. A branch selection requests another overview within that branch. Keep the tree in this conversation. Save it, switch planning modes or start implementation only on request.

## Build the first map

Use the user's topic, constraints, prior decisions and relevant project materials. If the topic is missing, ask for it. Otherwise start with the map whenever possible, stating material assumptions briefly. Draw on general knowledge and look for real analogues online when that could materially widen the options and browsing is allowed. Keep private details out of searches. Cite sources near factual claims and distinguish evidence from proposals.

Consider different perspectives suited to the topic, such as users, technology, economics, operations and research. Include familiar, unexpected and speculative possibilities. Group by meaningful differences in approach or outcome. Merge synonyms and cosmetic variations. Stop when another pass adds no distinct path. Avoid quotas and claims of exhaustive coverage.

1. Show the complete overview first in a monospaced text tree. Below the topic use two levels only, directions and variants. Give each node a stable ID such as 2 or 2.1. Mark each variant with its feasibility under current constraints. Use 🟢 for feasible now, 🟡 for extra resources, research or unresolved prerequisites, and 🔴 for hypothetical. Explain the legend once. Flag uncertainty instead of guessing.
2. Follow tree order. For each variant give its ID and a few short sentences covering the idea, possible outcome, main limitation and a concrete example. Skip implementation steps.
3. Separately suggest promising combinations across branches. Identify their IDs, what the combination adds and any important conflict. Skip forced pairings.
4. Only now highlight the most interesting options and briefly explain why they fit the user's goals. Leave the choice open. Offer a short navigation hint.

## Navigate the conversation

Accept natural language and equivalent localized commands. Treat IDs as full paths throughout. Keep the current view, previously explored nodes, favorites and exclusions across turns.

- `2` or `2.1` opens that subtree. Reuse existing children and fill in missing levels, at most two below the selected node per view. For example, opening 2.1 gives 2.1.1 and variants such as 2.1.1.1. Stop if further distinctions would be artificial.
- `2 3` opens both as separate views in one reply. Preserve the previous view for return.
- `2?` explains the branch with an example without expanding or changing the view.
- `2+3` explores combinations of those branches without selecting either.
- `ещё` / `more` adds distinct options at the current scope. Append new IDs, never renumber or recycle. If exhausted, say so and identify which assumption could be relaxed.
- `-2` excludes the entire subtree from future suggestions, combinations and active favorites. Keep its history. Restore only on request.
- `назад` / `back` returns to the parent, or the prior view after a multi-branch request.
- `дерево` / `tree` shows the entire accumulated tree, including deeper explored levels, marking favorites and excluded subtrees. Omit repeated descriptions.
- `избранное 2` / `favorite 2` bookmarks the branch in chat without opening it.
- `итог` / `summary` summarizes explored directions, favorites, exclusions, useful combinations and open choices without committing to a route.

If an ID is unknown or ambiguous, show the relevant available IDs and ask which was intended. Do not silently substitute a different branch.
