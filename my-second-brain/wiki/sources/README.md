---
title: 来源索引
description: 知识库中的原始资料索引
type: index
---

# 📚 Sources（来源）

> 所有摄入的原始素材的索引。

---

## 文件列表

*暂无来源文件*

---

## 创建来源索引

每摄入一份新素材，在 `wiki/sources/` 创建索引：

```markdown
---
id: source-unique-id
type: source
title: 资料标题
created: 2024-01-15
source_url: https://...
source_type: article|video|podcast|book|note
author: 作者名
tags:
  - tag1
---

# 资料标题

## 元信息
- **来源**: [来源名称]
- **作者**: 作者名
- **日期**: YYYY-MM-DD
- **类型**: [文章/视频/播客/书籍/笔记]

## 核心观点
> 3-5 个核心观点

## 关键引用
> 值得记录的重要引用

## 提取的知识
- [[wiki/entities/...]]
- [[wiki/concepts/...]]

## 个人笔记

## 原始文件
- `raw/articles/xxx.md`
- `raw/video/xxx.md`
```

---

## 来源类型

| 类型 | 存储位置 | 说明 |
|------|----------|------|
| article | raw/articles/ | 文章、博客、网页 |
| video | raw/video/ | 视频转录 |
| podcast | raw/video/ | 播客转录 |
| book | raw/articles/ | 书籍摘录 |
| note | raw/articles/ | 个人笔记 |

---

## 最佳实践

1. **保留原始文件**：始终保留 raw/ 中的原始素材
2. **记录 URL**：方便追溯原始来源
3. **提取精华**：在 source 文件中提取核心内容
4. **建立链接**：链接到提取的 entities 和 concepts

---

*由 AI 管理员维护*
