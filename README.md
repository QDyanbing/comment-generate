# comment-generate

起草、润色或翻译 GitHub Issue、PR、行内审查和讨论中的回复。默认生成可复制的 Markdown 草稿，中文在前，英文在后，中间用 `---` 分隔。

## 安装

```bash
npx skills add QDyanbing/comment-generate
```

## 使用

在已有讨论里说「给个回复」即可起草。项目里有其他 Issue 管理技能时，也可以直接指定 `$comment-generate`。

> 用 `$comment-generate` 回一下这条审查意见，说明重新打开 PR 仍要构建，只需要避免重复发布。

> 把这段回复改得委婉一点，只给英文。

草稿会结合对方已经提供的信息，避免重复索要复现或把已合并的修复说成已发布。只有明确要求发布时才发送，默认使用回复对象的语言。起草评论不会加标签或关闭 Issue。

预览示例

````markdown
```md
重新打开 PR 时仍需要构建。这里想避免的是重复发布同一个提交的预览包。

---

We still need to run the build when a PR is reopened. The goal here is to avoid publishing the preview package twice for the same commit.
```
````
