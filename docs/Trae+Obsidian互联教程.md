# 🔗 Trae + Obsidian 互联教程

> 将 Trae 的 AI 能力与 Obsidian 的知识管理完美结合

---

## 为什么需要互联？

| 工具 | 优势 | 劣势 |
|------|------|------|
| **Obsidian** | 优秀的笔记体验、双向链接、图形视图 | AI 能力有限 |
| **Trae** | 强大的 AI 能力、代码处理、批量操作 | 不是专门的知识管理工具 |

**互联后**：Obsidian 负责知识存储和展示，Trae 负责 AI 处理，实现 1+1>2！

---

## 第一部分：基础配置

### 1.1 在 Trae 中打开 Obsidian Vault

#### 方法一：直接打开文件夹

1. 打开 Trae IDE
2. 点击「打开项目」或 `Ctrl/Cmd + O`
3. 选择你的 Obsidian Vault 文件夹
4. 点击「打开」

#### 方法二：拖拽文件夹

1. 在文件管理器中找到你的 Obsidian Vault
2. 直接拖拽到 Trae 窗口中

#### 方法三：从 Trae 欢迎页面

1. 点击左侧「Explorer」图标
2. 点击「Open Folder」
3. 选择 Obsidian Vault

### 1.2 确认目录结构

在 Trae 中，你应该能看到：

```
📁 my-second-brain/
├── 📄 CLAUDE.md
├── 📁 raw/
│   ├── 📁 articles/
│   ├── 📁 assets/
│   └── 📁 video/
├── 📁 wiki/
│   ├── 📁 sources/
│   ├── 📁 entities/
│   ├── 📁 concepts/
│   ├── 📁 summaries/
│   ├── 📁 syntheses/
│   ├── 📄 index.md
│   └── 📄 log.md
├── 📁 outputs/
└── 📁 docs/
```

---

## 第二部分：核心操作流程

### 2.1 读取文件

在 Trae 中读取 Obsidian 文件：

**方法一：点击文件**
- 在左侧 Explorer 中点击文件名
- 文件内容会在右侧编辑器中打开

**方法二：使用命令**
- `Ctrl/Cmd + P` 打开命令面板
- 输入文件名搜索
- 选择「Go to File」

**方法三：read_file 工具**
- 已知文件路径时，可直接读取
- 支持大文件分页读取

### 2.2 编辑文件

**方法一：直接编辑**
1. 打开文件
2. 像普通编辑器一样编辑
3. `Ctrl/Cmd + S` 保存

**方法二：创建新文件**
1. 右键点击目标文件夹
2. 选择「New File」
3. 输入文件名（如 `test.md`）
4. 编辑内容并保存

**方法三：使用 write_file 工具**
- 已知完整路径和内容时
- 可直接写入新文件

### 2.3 创建文件夹

**方法一：右键创建**
1. 右键点击父文件夹
2. 选择「New Folder」
3. 输入文件夹名

**方法二：命令面板**
1. `Ctrl/Cmd + P`
2. 输入「new folder」
3. 选择「New Folder」命令

---

## 第三部分：Obsidian 特有功能

### 3.1 Wikilinks 语法

Obsidian 使用 `[[链接]]` 语法：

```markdown
# 链接到同目录文件
[[另一个笔记]]

# 链接到子目录文件
[[子目录/文件名]]

# 链接并显示别名
[[链接|显示文本]]

# 链接到标题
[[文件名#标题名]]

# 链接到块
[[文件名#^块ID]]
```

**在 Trae 中使用**：
- 手动输入 `[[` 语法
- Trae 会正确保存文件
- 在 Obsidian 中打开时链接正常工作

### 3.2 YAML Frontmatter

Obsidian 支持 YAML 元数据：

```markdown
---
title: 我的笔记
tags: [tag1, tag2]
created: 2024-01-15
aliases: ["别名1", "别名2"]
---

# 笔记正文
```

**在 Trae 中使用**：
- 正常编辑 YAML 内容
- Obsidian 会自动识别并显示属性

### 3.3 标签

```markdown
# 单个标签
#tag1

# 多级标签
#父标签/子标签

# 在文本中
这是关于 #machine-learning 的笔记
```

---

## 第四部分：工作流程演示

### 场景1：摄入一篇新文章

**Step 1: 在 Obsidian 中准备素材**

1. 打开 Obsidian
2. 在 `raw/articles/` 创建新笔记
3. 粘贴文章内容
4. 保存

**Step 2: 在 Trae 中让 AI 摄入**

1. 在 Trae 中打开 `raw/articles/` 目录
2. 打开对应的文章文件
3. 发送提示词给 AI：

```markdown
请帮我摄入这篇文章：

请执行以下步骤：
1. 阅读 raw/articles/[文章名].md
2. 创建 wiki/sources/[来源标识].md（来源索引）
3. 提取实体到 wiki/entities/[实体名].md
4. 提取概念到 wiki/concepts/[概念名].md
5. 更新 wiki/index.md
6. 在 wiki/log.md 记录本次操作
```

**Step 3: 在 Obsidian 中查看结果**

1. 刷新 Obsidian（`Ctrl/Cmd + R`）
2. 打开 `wiki/index.md` 查看新内容
3. 点击链接跳转到各个文件
4. 使用图形视图查看知识网络

---

### 场景2：查询知识

**Step 1: 在 Trae 中提问**

```markdown
请基于我的知识库回答：
 Transformer 的注意力机制是如何工作的？
```

**Step 2: AI 检索并回答**

AI 会：
1. 搜索 `wiki/concepts/` 中的相关概念
2. 搜索 `wiki/sources/` 中的相关来源
3. 综合回答并引用来源

**Step 3: 在 Obsidian 中深入**

1. 点击回答中的链接
2. 深入阅读相关概念
3. 使用图谱查看关联

---

### 场景3：生成分析报告

**Step 1: 在 Trae 中请求分析**

```markdown
请基于我的知识库生成一份关于 LLM 训练的深度分析报告。

请：
1. 收集所有相关的 entities、concepts、summaries
2. 综合分析形成洞察
3. 输出到 wiki/syntheses/llm-training-analysis.md
4. 更新 wiki/index.md 和 wiki/syntheses/README.md
```

**Step 2: AI 生成报告**

**Step 3: 在 Obsidian 中审阅**

1. 打开生成的分析报告
2. 检查内容准确性
3. 根据需要修改
4. 添加个人注释

---

## 第五部分：高级技巧

### 5.1 使用模板

在 Obsidian 中创建模板：

1. 创建 `templates/` 文件夹
2. 创建模板文件（如 `entity-template.md`）
3. 使用 Templater 插件插入模板

**模板示例 - 实体**：

```markdown
---
id: {{title}}
type: entity
title: {{title}}
created: {{date}}
tags:
  - 
aliases:
  - 
---

# {{title}}

## 基本信息
- **类型**: 
- **简介**: 

## 详细信息

## 相关
- [[wiki/concepts/...]]
- [[wiki/summaries/...]]

## 来源
- [[wiki/sources/...]]
```

### 5.2 使用 Dataview 查询

在 Obsidian 中使用 Dataview 语法：

```markdown
```dataview
TABLE title, type, created
FROM "wiki/entities"
SORT created DESC
LIMIT 10
```
```

**显示效果**：自动生成实体的表格视图

### 5.3 图形视图

Obsidian 的图形视图可以：
- 可视化所有笔记的链接关系
- 发现隐藏的知识网络
- 探索相关概念

**使用方法**：
1. 点击左侧「Graph View」图标
2. 选择查看范围（全局/本地）
3. 点击节点查看详情

### 5.4 双向链接追踪

**查看引用**：
1. 右键点击任意笔记
2. 选择「Backlinks」
3. 查看所有引用此笔记的文件

**引用计数**：
- Obsidian 显示每个笔记的引用数
- 高引用数说明是核心概念

---

## 第六部分：同步与备份

### 6.1 使用 Obsidian Sync

1. Obsidian 设置 → 第三方服务 → Obsidian Sync
2. 登录账户
3. 选择同步保险库

### 6.2 使用 iCloud/OneDrive

1. 将 Vault 放在云同步文件夹
2. 自动同步到所有设备

### 6.3 使用 Git 版本控制

在 Trae 中初始化 Git：

```bash
# 在终端中执行
cd /path/to/vault
git init
git add .
git commit -m "Initial commit"
```

**优点**：
- 完整的版本历史
- 分支管理
- 多人协作（如果需要）

---

## 第七部分：常见问题

### Q: Trae 和 Obsidian 同时打开同一个文件会冲突吗？

**A**: 
- 不会冲突
- 保存时会自动合并
- 建议：一个工具编辑，另一个审阅

### Q: 如何在两个工具间快速切换？

**A**: 
- 使用系统快捷键切换应用
- Trae 可以用 `Ctrl + Tab`
- Obsidian 可以设置全局快捷键

### Q: 链接在两个工具中都有效吗？

**A**: 
- `[[Wikilinks]]` 语法两者都支持
- 外部 URL 链接两者都支持
- 确保文件名一致（包括大小写）

### Q: Trae 创建的文件在 Obsidian 中需要刷新吗？

**A**: 
- 有时需要按 `Ctrl/Cmd + R` 刷新
- 或者点击左侧「文件夹」图标刷新

---

## 总结

| 操作 | Trae | Obsidian |
|------|------|----------|
| 摄入新资料 | ✅ AI 处理 | ✅ 保存素材 |
| 编辑内容 | ✅ | ✅ |
| 浏览索引 | ⚠️ 一般 | ✅ 优秀 |
| 图形视图 | ❌ | ✅ |
| 双向链接 | ⚠️ 编辑 | ✅ 展示 |
| AI 对话 | ✅ | ❌ |

**最佳实践**：
- 用 Trae 进行 AI 处理和批量操作
- 用 Obsidian 进行知识浏览和手动编辑
- 两者互补，实现最佳体验！

---

*有问题？查看 [快速上手指南.md](快速上手指南.md) 或 CLAUDE.md*
