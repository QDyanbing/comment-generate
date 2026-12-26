---
name: comment-generate
description: Draft, polish, or translate comments and replies for GitHub issues, pull requests, inline review threads, discussions, and other conversations. Use when the user asks how to reply, wants a comment drafted, or explicitly requests that it be posted. Default to a copyable Markdown draft in Chinese and English. Skip requests limited to debugging, code review, or issue triage.
---

# 双语评论与回复

## 确认回复对象

- 「给个回复」「怎么回」等短句承接当前讨论，默认只给草稿。用户指定了某条评论、截图或审查意见时，直接回应那一条。只改写或翻译现成文案时保留原意和语气。
- 需要补充 GitHub 上下文时，用 `gh` 查看正文、目标评论和相关后续讨论。行内审查还要核对对应代码和最新改动。已有材料足够时直接写，不展开整仓巡检。
- 先看对方还在问什么。已给过的复现、版本和尝试不再索取。维护者或机器人已有答复时，核实后只补遗漏、纠正误解或回应追问。

## 写什么

先回答对方最关心的一点，再按需补一句依据或下一步。语气友善、平等，省去客套开场和处理报告。只写有依据的事实，避免替用户承诺合入、排期或发布。

- **问题反馈**。能定位就说明触发条件和影响。缺少证据时只问影响判断的关键信息。区分已复现、修复已合并和已发布，确认包含修复的版本后再建议升级。
- **功能建议或使用问题**。先核对现有能力。能满足时给出具体用法或最小示例，必要时附文档链接。还有差距时说明限制，问清缺少的场景。
- **PR 审查意见**。回应具体顾虑。已修改就说明改了什么、验证到哪一步。保留原方案就简述理由和边界。没有实际修改或验证时，不写成已完成。

单独请求回复时只处理评论。分诊、加标签、关闭 Issue、解决审查对话等操作需要用户另有明确要求。

## 预览格式

- 每条草稿只用一个语言标记为 `md` 的围栏代码块呈现。围栏外省略前言、说明和结语。
- 默认中文在前，英文在后。两段之间只用一行独立的 `---` 分隔，分隔线上下各留一空行。两段保持事实、语气、链接、代码标识符和版本号一致，省略语言标题。用户指定语言或格式时按要求输出。
- 正文含有反引号代码围栏时，外层用比正文中最长反引号串更长的围栏，语言标记仍为 `md`。

````markdown
```md
重新打开 PR 时仍需要构建。这里想避免的是重复发布同一个提交的预览包。

---

We still need to run the build when a PR is reopened. The goal here is to avoid publishing the preview package twice for the same commit.
```
````

## 直接发布

- 用户明确要求发布且目标明确时，发到对应讨论或评论线程，去掉预览围栏。已有定稿时沿用所选内容。重试前检查是否已经发出，避免重复评论。
- 默认只发与回复对象所用语言对应的一版。优先看对方在目标评论中的实际表达，再参考正文和后续交流。忽略模板、机器人和引用内容的语言，不单凭标题判断。用户指定发布语言时遵循其要求。
