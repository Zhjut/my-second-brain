# 🧠 第二大脑 - 个人知识管理系统

> 基于 Karpathy LLM Wiki 理念的完整知识库搭建方案

---

## 📁 目录结构

```
知识库模板/
└── my-second-brain/           # 核心知识库模板
    ├── CLAUDE.md              # 🧠 核心规则文件（最重要！）
    ├── raw/                   # 📂 原始素材（只读）
    │   ├── articles/          # 文章
    │   ├── assets/            # 图片/附件
    │   └── video/             # 视频转录
    ├── wiki/                  # 📚 AI 整理的知识库
    │   ├── sources/          # 来源索引
    │   ├── entities/         # 实体
    │   ├── concepts/         # 概念
    │   ├── summaries/        # 综述
    │   ├── syntheses/        # 深度分析
    │   ├── index.md          # 主索引
    │   └── log.md            # 操作日志
    ├── outputs/              # 📤 AI 生成的回答
    └── docs/                  # 📖 使用文档
        ├── 快速上手指南.md
        ├── Trae+Obsidian互联教程.md
        └── 常用提示词模板.md
```

---

## 🎯 快速开始

### 1️⃣ 阅读文档

**新手必读：**
1. 📖 [docs/快速上手指南.md](docs/快速上手指南.md) - 5分钟快速上手
2. 🔗 [docs/Trae+Obsidian互联教程.md](docs/Trae+Obsidian互联教程.md) - 工具配置
3. 📝 [docs/常用提示词模板.md](docs/常用提示词模板.md) - 提示词库

### 2️⃣ 理解核心

**必读：**
- 📄 [CLAUDE.md](CLAUDE.md) - 整个系统的核心规则

### 3️⃣ 开始使用

1. 安装 **Trae IDE** + **Obsidian**
2. 用 Trae 打开 Obsidian Vault
3. 将 `my-second-brain/` 内容复制到 Vault
4. 开始摄入第一份资料！

---

## 📚 包含内容

| 文件 | 说明 |
|------|------|
| ✅ CLAUDE.md | 完整的规则文件，定义 AI 角色和工作流程 |
| ✅ 目录结构 | 完整的三文件夹结构 |
| ✅ 示例文件 | 展示如何创建 entities/concepts/sources |
| ✅ 快速上手指南 | 5步搭建教程 |
| ✅ 互联教程 | Trae + Obsidian 配置详解 |
| ✅ 提示词模板 | 20+ 可直接使用的提示词 |

---

## 🧠 Karpathy 核心理念

> **"AI 是知识管理员，人类是资料提供者"**

1. **三个核心文件夹**
   - `raw/` → 原始素材（只读）
   - `wiki/` → 整理后的知识
   - `outputs/` → AI 生成的回答

2. **知识复利**
   - 越用越丰富
   - 形成知识网络

3. **分离原则**
   - 原始素材不修改
   - 知识提炼到 wiki

---

## 🔧 推荐工具组合

| 工具 | 用途 |
|------|------|
| **Trae IDE** | AI 处理、批量操作、CLAUDE.md 执行 |
| **Obsidian** | 笔记浏览、双向链接、图形视图 |

**两者读写同一 Vault，实现完美配合！**

---

## 📖 学习资源

- [Karpathy LLM YouTube Playlist](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23vCGc138-7v1uj-blzq)
- [LLM Papers YouTube Playlist](https://www.youtube.com/playlist?list=PLAqhIrjkxbujiBQK3H2pm3L-cq7xK-c9N)
- [Andrej Karpathy Blog](https://karpathy.ai)

---

## 📄 文件清单

```
知识库模板/
├── README.md                      # 本文件
└── my-second-brain/
    ├── CLAUDE.md                  # 核心规则 ⭐
    ├── raw/
    │   ├── README.md
    │   ├── articles/              # [空目录]
    │   ├── assets/                # [空目录]
    │   └── video/                 # [空目录]
    ├── wiki/
    │   ├── README.md              # 知识库主索引
    │   ├── index.md               # 内容索引
    │   ├── log.md                 # 操作日志
    │   ├── sources/
    │   │   ├── README.md
    │   │   └── karpathy-llm-101.md  # 示例
    │   ├── entities/
    │   │   ├── README.md
    │   │   └── andrej-karpathy.md   # 示例
    │   ├── concepts/
    │   │   ├── README.md
    │   │   ├── llm-wiki.md           # 示例
    │   │   └── software-20.md       # 示例
    │   ├── summaries/
    │   │   └── README.md
    │   └── syntheses/
    │       └── README.md
    ├── outputs/
    │   └── README.md
    └── docs/
        ├── README.md
        ├── 快速上手指南.md
        ├── Trae+Obsidian互联教程.md
        └── 常用提示词模板.md
```

---

## 💡 使用提示

1. **先复制模板**：将 `my-second-brain/` 整个复制到你的 Obsidian Vault
2. **理解 CLAUDE.md**：这是 AI 管理员的「说明书」
3. **从简单开始**：先摄入一篇文章，熟悉流程
4. **善用提示词**：docs/常用提示词模板.md 里有可直接使用的模板

---

## 📝 License

本模板基于 Karpathy 的 LLM Wiki 理念创建，可自由使用和修改。

---

*祝你建立强大的第二大脑！ 🚀*
