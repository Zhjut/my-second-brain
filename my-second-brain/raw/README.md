---
title: 原始素材目录
description: 用于存放未处理的原始素材
---

# 📂 Raw（原始素材）

> 这个目录存放所有未处理的原始素材。只读，不要修改！

---

## 目录说明

| 目录 | 说明 | 示例 |
|------|------|------|
| `articles/` | 文章、博客、网页内容 | 保存的网页、读书笔记 |
| `assets/` | 图片、图表、PDF 等附件 | 截图、流程图、PDF 文件 |
| `video/` | 视频转录、播客转录 | YouTube/B站视频的文字稿 |

---

## 使用规则

1. **只读不修改**：原始素材是资料来源，保持原样
2. **文件名规范**：`YYYY-MM-DD-来源-标题.md`
3. **保留元信息**：文件开头记录来源 URL、日期等信息
4. **处理后归档**：处理完成后在 `wiki/sources/` 创建索引

---

## 文件命名规范

```
# 格式
日期-来源-标题.md

# 示例
2024-01-15-youtube-karpathy-llm101.md
2024-01-16-blog-understanding-transformer.md
2024-01-17-paper-attention-is-all-you-need.md
```

---

## 元信息模板

```markdown
---
source_url: https://...
source_type: article|video|podcast|paper
source_date: 2024-01-15
author: 作者名
---

# 文章标题

正文内容...
```

---

## 添加新素材

1. 将文件放入对应的子目录
2. 填写元信息
3. 在 Trae 中使用 Ingest 提示词让 AI 处理
4. AI 会自动创建 `wiki/sources/` 索引

---

*由 AI 管理员维护*
