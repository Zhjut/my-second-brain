---
title: AI 输出目录
description: 存放 AI 生成的回答和报告
---

# 📤 Outputs（AI 输出）

> 存放 AI 生成的回答、分析报告等输出内容。

---

## 目录说明

这个目录用于存放：

- **回答**：对具体问题的回答
- **报告**：基于知识库的分析报告
- **邮件草稿**：生成的邮件内容
- **其他生成内容**：任何 AI 产生的内容

---

## 文件命名规范

```
# 格式
YYYY-MM-DD-类型-描述.md

# 示例
2024-01-15-query-transformer-explained.md
2024-01-16-analysis-llm-trends.md
2024-01-17-email-followup-newsletter.md
```

---

## 与 Wiki 的区别

| 目录 | 内容 | 来源 |
|------|------|------|
| `wiki/` | 整理后的知识（实体、概念、综述） | 从 raw 提取并结构化 |
| `outputs/` | AI 生成的内容（回答、报告） | 基于 wiki 回答问题 |

---

## 使用流程

1. AI 回答问题后，如果内容有价值，保存到 `outputs/`
2. 如果回答涉及新知识，可考虑创建 `wiki/synthesis/`
3. 定期整理 `outputs/`，删除过时内容

---

## 示例

```markdown
# 文件：2024-01-15-query-transformer-explained.md

---
question: Transformer 的注意力机制是如何工作的？
date: 2024-01-15
confidence: 高
sources:
  - wiki/concepts/attention-mechanism.md
  - wiki/sources/attention-paper.md
---

## 回答

[AI 生成的回答内容]
```

---

*由 AI 管理员维护*
