[简体中文](README.zh-CN.md)　·　[English](README.md)　·　[Русский](README.ru.md)

# L-Plan & B-Plan

Use **L-Plan** to decide how a feature should work. Use **B-Plan** to work out how to reach a goal and check your progress.

## Copy this into your agent

```text
Install both skills from https://github.com/AlexiAxAxA/planning-skills
Use the default branch and the folders skills/l-plan and skills/b-plan.
Use your supported skill installer or personal skills directory.
Ask before replacing existing copies. Verify both installations and report any reload needed.
Then explain in English when to use each skill, show one starter prompt for each,
and demonstrate how to reply with 1B, + and 2?. If installation is unavailable,
tell me what is missing and show the manual steps for this agent.
```

To install just one skill, keep only its folder in the prompt. The agent needs access to GitHub and permission to install skills.

[![L-Plan & B-Plan](assets/preview.gif)](https://github.com/AlexiAxAxA/planning-skills/raw/refs/heads/main/assets/planning-skills.mp4)

[▶ Watch the walkthrough · MP4 · 30 s](assets/planning-skills.mp4?raw=true)　·　[PNG](assets/cover.png)　·　[MIT](LICENSE)

## [L-Plan](skills/l-plan/SKILL.md)

The agent reads relevant project files and asks about choices that affect the outcome. It recommends an option for each question. Change an earlier answer and the agent revisits the dependent choices. After reviewing the summary, say **start** to begin implementation.

> Use $l-plan to decide what Close should do in our editor. Drafts already save automatically.

![L-Plan](assets/l-plan.png)

## [B-Plan · Breakthrough](skills/b-plan/SKILL.md)

Start with a goal for an article, study or product. The agent maps the steps, identifies obstacles and suggests ways to check each solution. For completed research, it can organize existing evidence and flag open questions. A planning-only request ends with the plan.

> Use $b-plan to help readers understand our chart. How can we check whether they can tell which group improved?

![B-Plan](assets/b-plan.png)

## Reply in plain language or use shortcuts

- `1B 3C` — Choose B for 1 and C for 3. A skipped earlier item uses its displayed recommendation if still valid and compatible. Later items stay open.
- `2D …` — Describe your own option for item 2.
- `+` — Accept the current visible recommendations. This alone does not start implementation.
- `2?` — Compare the consequences of the options for 2.
- `More 2` — Ask for alternatives.
- `Back 2` — Reopen decision 2.
- `Summary` — Review agreed and open decisions.

---

**Manual installation** · Copy each complete skill folder into your agent’s skills directory, reload if required and try a prompt above. Both skills use Markdown instructions and optional agent metadata.

[skills/l-plan](skills/l-plan/)　·　[skills/b-plan](skills/b-plan/)　·　[MIT License](LICENSE)
