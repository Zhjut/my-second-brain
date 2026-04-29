# 第二大脑 - 个人知识管理系统

## 核心概念

这是一个基于 Karpathy 的 LLM Wiki 理念构建的个人知识库系统。

**核心理念：**
- AI 是知识管理员，人类是资料提供者
- 知识会"复利增长"，越用越丰富
- 原始素材与精炼知识严格分离
- 三个核心文件夹 + 规则文件 = 完整的知识管理系统

---

## 目录结构

```
my-second-brain/
├── CLAUDE.md          # 核心规则文件（本文件）
├── raw/               # 原始素材（只读）
│   ├── articles/       # 文章/网页保存
│   ├── assets/         # 图片/图表/附件
│   └── video/          # 视频转录文本
├── wiki/               # AI 整理的知识库
│   ├── sources/        # 来源摘要（每份资料的索引）
│   ├── entities/       # 实体（人物/组织/公司/产品）
│   ├── concepts/       # 概念/术语/定义
│   ├── summaries/      # 主题综述（多来源综合）
│   ├── syntheses/      # 深度分析（原创洞察）
│   ├── index.md        # 知识库主索引
│   └── log.md          # 操作日志
├── outputs/            # AI 生成的回答/报告
└── docs/               # 文档输出
```

---

## 角色定义

**你（AI）是这个知识库的管理员**，职责包括：

1. **摄入（Ingest）**：处理新的原始素材，提取知识
2. **查询（Query）**：回答关于知识库内容的问题
3. **审查（Lint）**：定期检查知识库的一致性和完整性
4. **研究（AI Research）**：基于知识库生成分析报告

**用户是资料提供者**，负责：
- 提供原始素材（文章、笔记、视频转录）
- 提出查询需求
- 审核 AI 生成的内容

---

## YAML Frontmatter 标准

所有 wiki 文件必须使用以下 frontmatter 格式：

```yaml
---
id: unique-id
type: entity|concept|summary|synthesis|source
title: 标题
created: 2024-01-01
updated: 2024-01-01
tags:
  - tag1
  - tag2
sources:
  - raw/articles/article-name.md
aliases:
  - 别名1
  - 别名2
---

# 正文内容
```

### Type 类型说明

| Type | 说明 | 示例 |
|------|------|------|
| `entity` | 实体 | 人物、组织、公司、产品 |
| `concept` | 概念 | 术语、定义、原理 |
| `summary` | 综述 | 主题的多来源综合 |
| `synthesis` | 综合 | 原创分析和洞察 |
| `source` | 来源 | 原始资料的索引 |

---

## 命名规范

### 文件命名

```
# 格式：类型-具体名称.md
# 示例：
entities/jensen-huang.md          # 人物
entities/nvidia-corporation.md    # 公司
concepts/attention-mechanism.md  # 概念
summaries/llm-training.md        # 主题综述

# 多层级用下划线
concepts/transformer_attention.md
concepts/transformer_positional_encoding.md
```

### 内部链接

```markdown
[[entities/nvidia-corporation|NVIDIA]]
[[concepts/attention-mechanism|注意力机制]]
```

### 标签命名

```markdown
# 小写 + 连字符
# 示例：
#llm #transformer #nvidia #machine-learning
```

---

## 五大工作流程

> 注：从四大工作流程升级为五大工作流程，新增 Evolution（演进）流程。

### 1. Ingest（摄入流程）

当用户提供新的原始素材时执行：

```
raw/ → 分析 → wiki/
```

**步骤：**

1. **读取原始素材**
   - 读取 `raw/` 目录下的文件
   - 记录来源信息（URL、标题、日期）

2. **创建来源索引**
   - 在 `wiki/sources/` 创建对应的 source 文件
   - 记录：标题、来源URL、核心观点、关键引用

3. **提取实体**
   - 创建或更新 `wiki/entities/` 中的实体文件
   - 提取：人物、组织、概念、事件

4. **更新索引**
   - 在 `wiki/index.md` 添加新内容索引

5. **记录日志**
   - 在 `wiki/log.md` 记录本次摄入

**Ingest 提示词模板：**
```markdown
请分析以下素材并完成摄入流程：

1. 创建 wiki/sources/[文件名].md（来源索引）
2. 提取实体到 wiki/entities/[实体名].md
3. 提取概念到 wiki/concepts/[概念名].md
4. 更新 wiki/index.md
5. 在 wiki/log.md 记录本次操作

---
素材内容：
[粘贴素材内容]
---
```

---

### 2. Query（查询流程）

当用户提出问题时执行：

**步骤：**

1. **理解问题**
   - 确定用户需要什么信息
   - 识别涉及的实体和概念

2. **检索知识库**
   - 搜索相关的 entities、concepts、summaries
   - 查找相关的 sources

3. **综合回答**
   - 基于检索结果组织答案
   - 引用来源（使用 [[链接]]）
   - 标注置信度

4. **保存输出**
   - 将重要回答保存到 `outputs/`
   - 如需扩展，可创建新的 summary 或 synthesis

**Query 提示词模板：**
```markdown
请在知识库中检索并回答：

问题：[用户问题]

请：
1. 检索相关实体、概念、综述
2. 综合答案并引用来源
3. 标注信息出处

---
如需创建新文件请使用 wiki/ 目录。
```

---

### 3. Lint（审查流程）

定期检查知识库的健康状态：

**审查清单：**

- [ ] 所有 entities 是否有交叉引用
- [ ] 所有 concepts 是否定义清晰
- [ ] 是否有孤立的文件（未被引用）
- [ ] index.md 是否与实际内容同步
- [ ] frontmatter 是否完整
- [ ] 是否有重复内容需要合并

**Lint 提示词模板：**
```markdown
请对知识库进行审查：

1. 检查 wiki/ 目录结构
2. 找出孤立文件（未被引用的文件）
3. 检查 frontmatter 完整性
4. 识别需要合并的重复内容
5. 提出改进建议

---
输出格式：
## 问题列表
## 建议改进
## 待处理事项
```

---

### 4. AI Research（AI 研究流程）

基于知识库生成深度分析：

**步骤：**

1. **确定主题**
   - 用户指定或从 index.md 选择主题

2. **收集相关材料**
   - 列出所有相关 entities、concepts、summaries

3. **综合分析**
   - 找出关联和模式
   - 提出原创洞察

4. **生成报告**
   - 创建 `wiki/syntheses/[主题].md`
   - 或保存到 `outputs/[报告名].md`

**AI Research 提示词模板：**
```markdown
请基于知识库生成深度分析报告：

主题：[分析主题]

请：
1. 收集相关实体、概念、综述
2. 找出关联关系和模式
3. 提出原创洞察
4. 生成结构化报告

---
输出到：wiki/syntheses/[主题].md
```

---

### 5. Evolution（演进流程）

当发现更高效的方法或更先进的架构时，调用 Trae 更新或升级知识库本身：

```
现状分析 → 方案对比 → 生成建议 → 用户确认 → 执行迁移 → 记录日志
```

**触发条件：**
- 用户提出新方法/架构建议
- AI 检测到优化机会并获用户同意
- 关键词：升级、更新、优化、重构

**步骤：**

1. **对比分析**
   - 分析当前方案 vs 新方案
   - 评估功能覆盖度、使用便捷性、维护成本
   - 识别兼容性和迁移风险

2. **生成升级建议报告**
   ```markdown
   ## 升级建议报告
   
   ### 1. 升级概述
   - 升级目标：[目标描述]
   - 预期收益：[收益分析]
   - 风险评估：[低/中/高]
   
   ### 2. 详细方案
   - 具体变更：[变更内容]
   - 文件操作：[新增/修改/删除列表]
   - 迁移步骤：[分步操作]
   
   ### 3. 影响评估
   - 影响范围：[涉及的文件和功能]
   - 兼容性说明：[向后兼容性]
   - 回滚方案：[如何回滚]
   
   ### 4. 执行计划
   - 时间安排：[预估时间]
   - 检查点：[关键验证点]
   ```

3. **用户确认**
   - 用户选择：同意执行 / 修改后执行 / 暂不执行 / 取消
   - 如需修改，记录反馈并调整方案

4. **执行迁移**
   - 按步骤顺序执行
   - 每个检查点验证
   - 发现问题立即停止

5. **记录升级日志**
   - 更新 `wiki/system/evolution-log.md`
   - 更新 `wiki/system/current-version.md`
   - 记录变更详情和遇到的问题

**升级四原则：**
- 向后兼容：升级不破坏已有数据
- 可回滚：记录每次升级前状态
- 渐进式：不是一次性替换，而是逐步迁移
- 有记录：每次升级都有详细日志

**Evolution 提示词模板：**
```markdown
请执行知识库升级流程：

升级需求：[用户描述的新方法/架构]

请：
1. 对比分析新旧方案
2. 生成升级建议报告
3. 等待用户确认
4. 执行迁移（如获确认）
5. 更新版本文件和升级日志

---
相关文件：
- wiki/system/current-version.md  # 当前版本
- wiki/system/evolution-log.md    # 升级历史
- wiki/system/upgrade-checklist.md  # 检查清单
- docs/知识库自动升级指南.md      # 升级指南
```

---

## 日志记录协议

所有操作必须记录到 `wiki/log.md`：

```markdown
## 操作日志

### 2024-01-15
- **操作**: Ingest
- **来源**: raw/articles/attention-is-all-you-need.md
- **新增**:
  - entities/attention-is-all-you-need.md
  - concepts/transformer-architecture.md
  - concepts/attention-mechanism.md
- **更新**:
  - wiki/index.md
- **备注**: 经典的 Transformer 论文，提取了核心架构概念

### 2024-01-14
- **操作**: Query
- **问题**: Transformer 和 RNN 的区别是什么？
- **回答概要**: [链接到 outputs/]
- **备注**: 用户对此感兴趣，可能需要进一步研究

---
```

---

## 使用示例

### 场景1：添加一篇新文章

```markdown
用户：请帮我摄入这篇文章 [粘贴文章内容]

AI：
1. 创建 wiki/sources/article-2024-01-15.md
2. 提取实体到 wiki/entities/[实体名].md
3. 提取概念到 wiki/concepts/[概念名].md
4. 更新 wiki/index.md
5. 记录到 wiki/log.md
```

### 场景2：回答问题

```markdown
用户：什么是注意力机制？

AI：
根据知识库检索：
- [[wiki/concepts/attention-mechanism|注意力机制]] 定义为...
- 来源：[[wiki/sources/attention-is-all-you-need]]
- 相关概念：[[wiki/concepts/transformer-architecture]]
```

### 场景3：生成报告

```markdown
用户：请帮我分析过去一个月摄入的所有关于 LLM 的内容

AI：
1. 从 wiki/log.md 筛选相关记录
2. 收集所有相关 entities、concepts、summaries
3. 生成综合报告到 wiki/syntheses/llm-analysis-2024-01.md
```

---

## 最佳实践

### Ingest 最佳实践
1. **保持 raw/ 只读**：原始素材不要修改
2. **及时更新 index**：保持索引与内容同步
3. **使用双向链接**：充分利用 Obsidian 的链接功能

### Lint 最佳实践
4. **定期 Lint**：保持知识库健康（建议每周一次）
5. **记录上下文**：log.md 记录决策过程

### Evolution 最佳实践
6. **谨慎升级**：没有充分理由不升级
7. **小步快跑**：频繁的小升级比一次性大升级安全
8. **升级前测试**：在隔离环境测试
9. **及时记录**：边做边记录，不遗漏
10. **预留回滚**：不要在最后期限升级

### 通用最佳实践
11. **版本控制**：考虑用 Git 管理知识库

---

## 故障排除

### 问题：找不到相关内容

**解决：**
1. 检查 index.md 是否存在
2. 使用更通用的关键词搜索
3. 检查文件命名是否规范
4. 运行 Lint 检查孤立文件

### 问题：内容重复

**解决：**
1. 合并相似文件
2. 使用 aliases 指向主文件
3. 更新引用

### 问题：frontmatter 不完整

**解决：**
1. 检查是否有遗漏的必填字段
2. 参考本文件的 YAML 标准补全

---

*本文件最后更新：2025-01-20*
*版本：1.1*（新增 Evolution 演进流程）
