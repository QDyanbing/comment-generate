---
name: bilingual-comment
description: Draft or polish comments and replies for GitHub issues, pull requests, discussions, and other conversations. Use when asked to write a comment, reply to someone, or revise a response for posting. Return a copyable Markdown preview with Chinese first and the corresponding English text second, separated by a horizontal rule.
---

# 双语评论与回复

## 撰写

- 根据用户要表达的意思、对方正文和相关讨论起草回复。改写已有稿件时，保留原意、事实、语气和承诺。缺少依据时用条件表述，避免补写未经确认的结论、进度或时间。
- 中英文传达同一组信息，保留相同的链接、代码标识符、版本号和编号。译文用自然的表达，语气与原文一致。

## 预览格式

- 每条草稿只用一个语言标记为 `md` 的围栏代码块呈现。围栏外省略前言、说明和结语。
- 中文在前，英文在后。两段之间只用一行独立的 `---` 分隔，分隔线上下各留一空行。直接写评论正文，省略语言标题和占位符。
- 正文含有反引号代码围栏时，外层用比正文中最长反引号串更长的围栏，语言标记仍为 `md`。

````markdown
```md
感谢提供复现。这个问题在最新版本中仍然出现吗？

---

Thanks for the reproduction. Does this still happen in the latest version?
```
````

## 直接发布

草稿请求只交付预览。用户明确要求发布时，提交正文即可，去掉最外层预览围栏。发布语言以用户要求为准。用户未指定 GitHub 评论的发布语言时，根据对方在正文和后续讨论中使用的语言回复。
