# Moenotes Blog

Moenotes 博客内容直接读取本仓库中带有 `published` 标签的 GitHub Issues。

## 发布与撤下

- 新建 Issue 并添加 `published` 标签，文章会自动展示在 Moenotes 首页与 `/blog` 页面。
- 移除 `published` 标签即可从站点撤下。

## 多语言文章格式

在一篇 Issue 中使用 HTML 注释 `<!-- locale:<locale> -->` 分隔不同语言版本（在 GitHub 上不会显示注释，语言段之间可用 `---` 分隔）。每个语言段若以一级标题 `# 标题` 开头，该标题会自动作为对应语言的页面标题；未写一级标题时回退到 Issue 标题。

支持的核心语言标记（也接受 `zh` / `zh-tw` / `en` / `ja` / `ko` 简写，及其他站点支持的 locale 代码）：

- `<!-- locale:zh-CN -->`
- `<!-- locale:zh-TW -->`
- `<!-- locale:en-US -->`
- `<!-- locale:ja-JP -->`
- `<!-- locale:ko-KR -->`

示例：

```markdown
<!-- locale:zh-CN -->
# 简体中文标题

简体中文正文。

---

<!-- locale:zh-TW -->
# 繁體中文標題

繁體中文正文。

---

<!-- locale:en-US -->
# English Title

English body.

---

<!-- locale:ja-JP -->
# 日本語タイトル

日本語本文。

---

<!-- locale:ko-KR -->
# 한국어 제목

한국어 본문.
```

未包含 `<!-- locale:... -->` 标记的 Issue 将作为单语言文章直接展示在所有语言页面中。

## 语言回退顺序

- `zh-CN`：`zh-CN` → `zh-TW` → `en-US` → 首个可用语言
- `zh-TW`：`zh-TW` → `zh-CN` → `en-US` → 首个可用语言
- `ja-JP`：`ja-JP` → `en-US` → `zh-CN` → 首个可用语言
- `ko-KR`：`ko-KR` → `en-US` → `zh-CN` → 首个可用语言
- `en-US` 及其他界面语言：目标语言 → `en-US` → `zh-CN` → 首个可用语言