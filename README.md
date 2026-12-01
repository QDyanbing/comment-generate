# bilingual-comment

起草或润色评论和回复时，生成一份可直接复制的 Markdown 预览。中文在前，对应的英文在后，中间用 `---` 分隔。

## 安装

```bash
npx skills add QDyanbing/bilingual-comment
```

## 使用

安装后，起草评论、回复讨论或润色已有回复时可自动触发。也可以显式调用，例如「用 `$bilingual-comment` 回复：感谢提供复现，问一下最新版本还有没有这个问题。」

预览示例

````markdown
```md
感谢提供复现。这个问题在最新版本中仍然出现吗？

---

Thanks for the reproduction. Does this still happen in the latest version?
```
````
