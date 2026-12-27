[简体中文](README.zh-CN.md)　·　[English](README.md)　·　[Русский](README.ru.md)

# T-Plan · L-Plan · B-Plan · G-Plan

Use **T-Plan** to explore possible directions before choosing one. Use **L-Plan** to decide how a feature should work. Use **B-Plan** to work out how to reach a goal and check your progress. Use **G-Plan** to specify exactly what the agent may change and how to verify it.

## Copy this into your agent

```text
Install the skills listed below from https://github.com/AlexiAxAxA/planning-skills
Default branch folders: skills/t-plan, skills/l-plan, skills/b-plan, skills/g-plan.
Use your supported skill installer or personal skills directory.
Ask before replacing existing copies. Verify each installation and report any reload needed.
Explain each installed skill in English and give one starter prompt per skill.
For L-Plan or B-Plan, demonstrate 1B, + and 2?. For G-Plan, show a contract and a stop condition.
If installation is unavailable, explain what is missing and give manual steps for this agent.
```

To install just one skill, keep only its folder in the prompt. The agent needs access to GitHub and permission to install skills.

[![L-Plan & B-Plan](assets/preview.gif)](https://github.com/AlexiAxAxA/planning-skills/raw/refs/heads/main/assets/planning-skills.mp4)

[▶ L-Plan & B-Plan · Watch the walkthrough · MP4 · 30 s](assets/planning-skills.mp4?raw=true)　·　[PNG](assets/cover.png)　·　[MIT](LICENSE)

## [T-Plan · Tree Plan](skills/t-plan/SKILL.md)

T-Plan shows one level at a time without category headings. Each line gives one concrete idea and a short explanation. 🟢 means feasible now, 🟡 needs resources or research, and 🔴 is hypothetical. ⭐ marks recommendations. Enter `2` to see options 2.1, 2.2 and so on, `2?` for a brief explanation or `2??` for a detailed analysis. Use `2+3` to combine ideas, `favorite 2` to bookmark one and `tree` to see the full map.

> Use $t-plan to explore how a flashcard app could evolve. Include ideas for teachers and independent learners.

## [L-Plan](skills/l-plan/SKILL.md)

The agent reads relevant project files and asks about choices that affect the outcome. It recommends an option for each question. Change an earlier answer and the agent revisits the dependent choices. After reviewing the summary, say **start** to begin implementation.

> Use $l-plan to decide what Close should do in our editor. Drafts already save automatically.

![L-Plan](assets/l-plan.png)

## [B-Plan · Breakthrough](skills/b-plan/SKILL.md)

Start with a goal for an article, study or product. The agent maps the steps, identifies obstacles and suggests ways to check each solution. For completed research, it can organize existing evidence and flag open questions. A planning-only request ends with the plan.

> Use $b-plan to help readers understand our chart. How can we check whether they can tell which group improved?

![B-Plan](assets/b-plan.png)

## [G-Plan · Genie Plan](skills/g-plan/SKILL.md)

Give G-Plan a task or an agreed plan. It spells out the intended outcome, allowed actions, resource limits, checks and reasons to stop. Ask for a contract alone or explicitly request execution. If a hard limit cannot be tracked, the agent should flag it before proceeding. Enforcing network and spending limits requires controls in the host environment.

> Use $g-plan to update only the title in guide.md to “Quick start”. Work locally, make at most one edit and verify that the body is identical. Stop if the title is ambiguous.

## L-Plan & B-Plan · Reply in plain language or use shortcuts

- `1B 3C` — Choose B for 1 and C for 3. A skipped earlier item uses its displayed recommendation if still valid and compatible. Later items stay open.
- `2D …` — Describe your own option for item 2.
- `+` — Accept the current visible recommendations. This alone does not start implementation.
- `2?` — Compare the consequences of the options for 2.
- `More 2` — Ask for alternatives.
- `Back 2` — Reopen decision 2.
- `Summary` — Review agreed and open decisions.

---

**Manual installation** · Copy each complete skill folder into your agent’s skills directory, reload if required and try a prompt above. Both skills use Markdown instructions and optional agent metadata.

[skills/t-plan](skills/t-plan/)　·　[skills/l-plan](skills/l-plan/)　·　[skills/b-plan](skills/b-plan/)　·　[skills/g-plan](skills/g-plan/)　·　[MIT License](LICENSE)
