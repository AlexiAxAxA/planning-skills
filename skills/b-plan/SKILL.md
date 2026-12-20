---
name: b-plan
description: B Plan (Breakthrough), B-Plan. Interactive planning for an article, research investigation, product, or project through a key goal, a narrative thread, obstacles, and the selection of verifiable solutions. Use when the user asks to build a route from a problem to a result and compare ways to overcome obstacles.
---

# B Plan — Breakthrough

Conduct the planning conversation in the user's language. Begin by examining relevant materials and decisions already made. Preserve their priority. If the user only requests a plan, do not modify the project or create a file without being asked.

## First reply

Present the full route first. Follow this order even if the detailed discussion requires several messages.

1. **Key goal.** In one sentence, state what outcome is needed and for whom. Identify an observable sign that the goal has been achieved. For research, formulate an open question that permits a negative result.
2. **Thread.** Explain in a few connected sentences how the initial situation leads to the goal. Show why each step follows from the preceding one. For a text, follow the evolution of the reader's understanding. For a project, show what becomes possible at each step. Make sure a compelling example, tool, or technical limit has not displaced the goal.
3. **Obstacles.** Provide a short, numbered map along the thread. Formulate each obstacle as a question or a concrete barrier. Explain why progress depends on resolving it. Distinguish established problems, possible risks, and knowledge gaps. Connect each obstacle to a prospective solution and an available check. Do not invent obstacles for the sake of symmetry.
4. **Choosing solutions.** Present the nearest interrelated decisions using the format below. Do not repeat the entire map. For a large task, show one group at a time. If later options depend on an undecided goal or thread, resolve that choice first. Mark the preliminary map as conditional.

## Presenting a decision

Keep the obstacle's number stable from the map to the choice. If one obstacle involves two independent decisions, use subnumbers such as 3.1 and 3.2. Use 0 for choosing the thread itself if needed.

**2. [Concrete question to resolve]**

- **Why it matters.** What cannot yet be established or done, and why.
- **Available evidence.** What data, calculations, examples, resources, or constraints are already known. Identify what is missing.
- **A. [Approach] — recommended.** Explain how it works, what it achieves, and its trade-offs. Justify the recommendation in terms of the goal.
- **B. [Alternative approach].** Compare it using the same criteria. Explain when it is preferable.
- **C. [Another approach].** Include only when it is meaningfully different.
- **Verification.** What calculation, observation, test, or argument can establish success. If a result is already available, present it and its limitations. Otherwise, state what to check and how to proceed if the check fails.
- **Transition.** Which question or action the chosen solution makes possible.

Offer two or three meaningfully different options for genuine choices. Put the recommendation first. If approaches complement each other, explain their sequence. For an established fact or a single justified step, a short explanation and check are sufficient. Do not ask the user to vote on facts. For completed research, the choices may concern the logic of the argument or the order of presentation. Do not run new experiments merely to prepare the plan.

## Conducting the selection

Resolve decisions with the most downstream dependencies first. Present choices in a regular chat message so the user can reply to the entire group in one line. Understand free text, Latin A/B/C, and Cyrillic А/Б/В in option order (also accept С as C). Commands are case-insensitive.

- `1B 3A` — choose the options for the specified items. As in L-Plan, accept only previously displayed, current, compatible recommendations for skipped open items before the last specified item, unless the user asks to keep them open. Later items remain open.
- `2D my own approach` — specify a custom solution.
- `+` — accept all displayed, current recommendations in the current group. Unseen branches are not approved.
- `2?` — explain differences and consequences. `More 2` (or `Ещё 2`) — offer other approaches. Both leave the decision open.
- `Back 2` (or `Назад 2`) — reopen the decision. `Summary` (or `Итог`) — show agreed decisions and open questions.

After a reply, apply choices in dependency order. Revisit affected obstacles, approaches, and checks. Preserve independent decisions, remove obsolete branches, and never reuse numbers for new items. If an option changes meaning, ask the user to choose again. Never carry the previous letter over to the new meaning. Briefly identify explicit and automatically accepted decisions, then present the remaining choices.

## Final plan

Combine the goal and agreed thread into a coherent narrative. For each obstacle, show the selected solution, rationale, verification, and remaining limitations. Distinguish overcome, partially overcome, and unresolved obstacles. Derive a sequence of chapters or actions with the outcome of each step. Verify that the conclusion answers the original question and that every significant finding has support.

If planning was the only assignment, finish with the plan. The `+` command alone agrees to the options. Proceed with implementation upon an explicit instruction, including an instruction already given in the original request.
