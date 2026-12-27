[简体中文](README.zh-CN.md)　·　[English](README.md)　·　[Русский](README.ru.md)

# T-Plan · L-Plan · B-Plan · G-Plan

用 **T-Plan** 在做选择前了解有哪些发展方向。用 **L-Plan** 决定一项功能应该如何运行。用 **B-Plan** 规划实现目标的步骤，并确定如何验证结果。 用 **G-Plan** 明确智能体的操作范围和验收标准。

## 将以下内容复制到智能体的对话框中

```text
请从 https://github.com/AlexiAxAxA/planning-skills 安装下列技能。
默认分支中的文件夹为 skills/t-plan、skills/l-plan、skills/b-plan、skills/g-plan。
使用你支持的技能安装工具或当前用户的技能目录。覆盖已有版本前请先征求我的同意。
逐一检查安装结果，并说明是否需要重新加载。
用简体中文介绍每个已安装技能的适用场景，各给出一个提示词。
对于 L-Plan 或 B-Plan，演示如何用 1B、+ 和 2? 回复。对于 G-Plan，展示执行约定和停止条件。
如果无法安装，请说明原因并给出手动安装步骤。
```

如果只想安装一个技能，请在提示词中只保留对应的文件夹。智能体需要能够访问 GitHub，并拥有安装技能的权限。

[![L-Plan & B-Plan](assets/preview.gif)](https://github.com/AlexiAxAxA/planning-skills/raw/refs/heads/main/assets/planning-skills.mp4)

[▶ L-Plan & B-Plan · 观看英文演示 · MP4 · 30 s](assets/planning-skills.mp4?raw=true)　·　[PNG](assets/cover.png)　·　[MIT](LICENSE)

## [T-Plan · Tree Plan](skills/t-plan/SKILL.md)

T-Plan 每次只显示一层，不列分类标题。每行包含一个独立的想法和简短说明。🟢 表示现在可行，🟡 表示需要更多资源或研究，🔴 表示尚属设想。⭐ 标出推荐项。输入 `2` 查看 2.1、2.2 等子项，输入 `2?` 查看简要说明，输入 `2??` 查看详细分析。用 `2+3` 探索组合，用 `收藏 2` 标记想法，用 `树` 查看完整树状图。

> 使用 $t-plan 探索学习卡片应用的发展方向，同时考虑教师和自学者的需求。

## [L-Plan](skills/l-plan/SKILL.md)

智能体会查看相关项目文件，就影响结果的选择提问，并给出建议。如果你修改之前的回答，它会重新评估相关选项。确认摘要后，发送 **“开始实施”** 即可进入实施阶段。

> 请用 $l-plan 帮我决定编辑器中的“关闭”按钮应该如何工作。草稿已经会自动保存。

![L-Plan](assets/l-plan.png)

## [B-Plan · Breakthrough](skills/b-plan/SKILL.md)

先说明文章、研究或产品的目标。智能体会梳理步骤，找出障碍，并为每个解决方案设计验证方法。对于已完成的研究，它可以整理现有证据，指出尚未解决的问题。如果你只要求制定计划，任务就到计划为止。

> 请用 $b-plan 帮我改进这张图表。怎样验证读者能否看出哪一组的表现有所改善？

![B-Plan](assets/b-plan.png)

## [G-Plan · Genie Plan](skills/g-plan/SKILL.md)

提供任务或已确认的计划。G-Plan 会列出目标、允许的操作、资源限制、验收方法和停止条件。你可以只要求起草执行约定，也可以明确要求立即执行。如果无法监测硬性限制，智能体应在开始前说明。网络和费用的强制限制需要运行环境提供支持。

> 使用 $g-plan，只把 guide.md 的标题改为“快速入门”。仅限本地操作，最多修改一次，并检查正文是否与原文完全一致。如果无法确定要修改哪个标题，请停止。

## L-Plan 和 B-Plan · 自然语言与快捷指令

- `1B 3C` — 第 1 题选 B，第 3 题选 C。对于跳过的前置问题，只接受已展示且仍然适用的建议。后续问题保持开放。
- `2D …` — 为第 2 题提出自己的方案。
- `+` — 接受当前已展示且仍然有效的建议。该指令本身不会启动实施。
- `2?` — 比较第 2 题各选项的影响。
- `More 2` — 为第 2 题获取更多选项。
- `Back 2` — 重新讨论第 2 题。
- `Summary` — 查看已确定的事项和待解决的问题。

---

**手动安装** · 将所需的技能文件夹完整复制到智能体的技能目录中，按需重新加载，然后试用上面的提示词。每个文件夹都包含 Markdown 指令和智能体元数据。

[skills/t-plan](skills/t-plan/)　·　[skills/l-plan](skills/l-plan/)　·　[skills/b-plan](skills/b-plan/)　·　[skills/g-plan](skills/g-plan/)　·　[MIT License](LICENSE)
