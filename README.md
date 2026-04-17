# AI 周报生成器 | Weekly Report Generator

<details>
<summary>🌐 Read in English</summary>

### Introduction

A Claude Skill that transforms messy work logs into polished weekly reports. Compatible with **Claude Code, OpenClaw**, and other agent platforms that support the Claude Skill protocol. Supports 3 report versions: for your manager, your team, and cross-department collaborators.

### Features

- **3 Report Versions** — Manager-facing / Team sync / Cross-department
- **Result-oriented** — Automatically converts process descriptions to outcome statements
- **Highlight Extraction** — Surfaces your most impactful work automatically
- **Any Input Format** — Stream-of-consciousness / bullet points / voice-to-text

### Installation

```bash
~/.claude/skills/weekly-report/SKILL.md
```

### Usage

```bash
/weekly-report
/weekly-report ~/Desktop/this-week.txt
```

</details>

---

## 简介

把碎片化工作流水账变成结构清晰、亮点突出的专业周报。兼容 **Claude Code、OpenClaw** 等支持 Claude Skill 协议的 Agent 平台。支持3个版本：给老板的、给团队的、给跨部门协作方的。

## 功能特性

- **3种周报版本** — 向上汇报版 / 团队同步版 / 跨部门协作版
- **结果导向** — 自动把过程描述转化为成果陈述（"开了3个会" → "对齐XXX解锁了YYY"）
- **亮点前置** — 自动识别并前置本周最重要的工作
- **任意格式输入** — 流水账/关键词/语音转文字/文件路径

## 安装

**Claude Code**
```bash
~/.claude/skills/weekly-report/SKILL.md
```

## 使用方式

```bash
# 交互式输入
/weekly-report

# 直接指定工作记录文件
/weekly-report ~/Desktop/this-week.txt
```

## 生成流程

```
Phase 0  内容获取     → 直接输入 / 文件 / 引导式问答
Phase 1  内容理解     → 工作摸底确认 + 版本选择
Phase 2  亮点提炼     → 候选亮点确认（避免遗漏重要工作）
Phase 3  周报生成     → 按选择版本输出结构化周报
Phase 4  润色优化     → 亮点增强 / 精简 / 修改
Phase 5  收尾         → 保存 / 生成多版本
```

## 系统要求

- 支持 Claude Skill 协议的 Agent 平台（Claude Code、OpenClaw 等）
- 不依赖任何外部工具或 MCP

## License

MIT
