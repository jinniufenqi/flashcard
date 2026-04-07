---
name: obsidian-flashcards-generator
description: 为Obsidian笔记生成间隔重复学习卡片的技能，基于Flashcards插件格式。支持多种题型：单行卡片、填空题、单选题、判断题、简答题、论述题。自动使用LaTeX格式处理所有科学公式，智能生成章节标题和标签系统。
tags: [obsidian, flashcards, learning, spaced-repetition, latex]
author: [自由派的诗人]
version: 2.0.0
---

# Obsidian Flashcards Generator Skill

## 功能概述
这个技能帮助用户将笔记内容转换为Obsidian兼容的Flashcards插件格式，支持多种题型和智能格式化。

## 触发条件
当用户需要以下操作时触发此技能：
- 生成复习卡片
- 创建间隔重复学习材料
- 将笔记转换为闪卡
- 制作学习卡片
- 生成Obsidian Flashcards

## 核心能力

### 1. 题型支持
- **单行卡片**：`概念::定义`
- **单行翻转卡片**：`定义:::概念`
- **填空题**：`{{答案;提示}}`
- **单选题**：A/B/C/D选项
- **判断题**：对/错判断
- **简答题**：简短回答
- **论述题**：详细论述

### 2. LaTeX公式支持
- **所有科学公式**：数学、物理、化学、生物、医学、工程、金融等
- **行内公式**：`$公式$`
- **独立公式**：`$$公式$$`
- **自动格式化**：变量、百分比、单位等

### 3. 智能章节标题
根据内容类型生成合适的二级标题：
- 记忆类：`概念记忆`、`核心定义`
- 反向类：`逆向回忆`、`反向测试`
- 理解类：`原理剖析`、`逻辑推导`
- 对比类：`易混辨析`、`正误判断`
- 应用类：`实战场景`、`计算练习`

### 4. 标签系统
- 必须包含：`#flashcards`、`#review`
- 主题名称：使用过滤后的文件名
- 卡片类型标签：如`#flashcards/主题/填空题`

## 使用示例

### 基本使用
```
/skill obsidian-flashcards-generator 为这个笔记生成闪卡：[笔记内容]
```

### 完整命令
```
/use obsidian-flashcards-skill
文件名：价值投资
内容：[笔记内容...]
```

## 文件结构
```
obsidian-flashcards-skill/
├── SKILL.md (本文件)
├── prompts/
│   └── generate-flashcards.prompt.md
└── examples/
    └── 价值投资.md
```

## 更新日志
- v1.0.0 (2026-04-07)：初始版本，支持多种题型和LaTeX公式