---
id: llm-wiki
type: concept
title: LLM Wiki
created: 2024-01-15
updated: 2024-01-15
tags:
  - knowledge-management
  - llm
  - methodology
aliases:
  - 第二大脑
  - 知识管理系统
---

# LLM Wiki

## 定义

LLM Wiki 是由 Andrej Karpathy 提出的一种基于大型语言模型（LLM）的个人知识管理系统。它将 LLM 作为知识管理员，帮助人类整理、关联和检索知识。

## 核心理念

1. **AI 是知识管理员，人类是资料提供者**
   - AI 负责整理、提取、关联
   - 人类负责提供素材、审核结果

2. **三个核心文件夹**
   ```
   raw/     → 原始素材（只读）
   wiki/    → 整理后的知识
   outputs/ → AI 生成的回答
   ```

3. **知识复利**
   - 知识会随着使用而增长
   - 越用越有价值
   - 形成知识网络效应

4. **原始与精炼分离**
   - raw/ 保持原始
   - wiki/ 提炼精华

## 系统组件

| 组件 | 说明 |
|------|------|
| `CLAUDE.md` | 核心规则文件，定义 AI 角色和工作流程 |
| `raw/` | 原始素材库 |
| `wiki/` | 知识库，包含 entities、concepts、summaries |
| `outputs/` | AI 生成的输出 |
| `docs/` | 使用文档 |

## 工作流程

### Ingest（摄入）
将 raw/ 中的素材整理到 wiki/

### Query（查询）
基于 wiki/ 回答问题

### Lint（审查）
检查和维护知识库健康

### Research（研究）
基于知识库生成深度分析

## 与传统笔记的区别

| 维度 | 传统笔记 | LLM Wiki |
|------|----------|----------|
| 整理方式 | 手动 | AI 自动 |
| 关联发现 | 手动 | AI 自动发现 |
| 知识复用 | 困难 | 轻松查询 |
| 知识增长 | 线性 | 复利式 |

## 相关概念

- [[wiki/concepts/software-20|Software 2.0]]
- [[wiki/concepts/second-brain|第二大脑]]
- [[wiki/entities/andrej-karpathy|Andrej Karpathy]]

## 实践工具

- **Trae IDE**：AI 编程助手，执行 CLAUDE.md 规则
- **Obsidian**：笔记软件，支持双向链接
- **两者结合**：最佳的知识管理体验

## 来源

- [[wiki/sources/karpathy-llm-101|Karpathy LLM 101 视频]]
