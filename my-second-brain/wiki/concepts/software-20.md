---
id: software-20
type: concept
title: Software 2.0
created: 2024-01-15
updated: 2024-01-15
tags:
  - software-development
  - ai
  - paradigm
aliases:
  - 软件2.0
  - Neural Network Programming
---

# Software 2.0

## 定义

Software 2.0 是 Andrej Karpathy 在 2017 年提出的概念，指的是由神经网络（而不是人工编写的代码）编写的软件。它代表了编程范式的新转变。

## Software 1.0 vs 2.0

| 维度 | Software 1.0 | Software 2.0 |
|------|--------------|--------------|
| 代码形式 | 人类编写的显式代码 | 神经网络的权重参数 |
| 编程方式 | 程序员写规则 | 用数据训练模型 |
| 调试方式 | print/断点 | 可视化/分析 |
| 硬件 | CPU | GPU/TPU |
| 典型例子 | 传统软件 | 深度学习模型 |

## 核心思想

### 1. 程序员变成数据工程师

传统程序员写代码，Software 2.0 程序员：
- 设计网络架构
- 准备训练数据
- 优化训练过程
- 部署和监控

### 2. 新的「代码」形式

不再是 if-else 规则，而是：
- 神经网络权重
- 存储在 .pth、.h5、.pb 等文件中
- 无法直接阅读，但可以被执行

### 3. 优势

- **更通用**：一个模型可以处理多种任务
- **更高效**：在很多领域超越人工规则
- **可学习**：能从数据中自动提取模式

## 应用场景

### 已被 Software 2.0 主导
- 图像识别（计算机视觉）
- 语音识别
- 自然语言处理
- 机器翻译
- 推荐系统

### 仍在探索
- 自动驾驶
- 机器人控制
- 科学发现

## 挑战与风险

### 挑战
- **可解释性**：模型决策难以解释
- **可靠性**：难以保证确定性行为
- **调试困难**：bug 定位不易

### 风险
- 偏见和歧视
- 对抗攻击
- 数据依赖

## 相关概念

- [[wiki/concepts/llm-wiki|LLM Wiki]]
- [[wiki/concepts/llm-as-os|LLM as OS]]
- [[wiki/entities/andrej-karpathy|Andrej Karpathy]]

## 来源

- [[wiki/sources/karpathy-software-20|Andrej Karpathy - Software 2.0]]
