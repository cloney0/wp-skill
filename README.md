# Warp Parse Skill

[English](#english) | [中文](#中文)

---

<a name="english"></a>
## English

This project provides a comprehensive set of guidelines, syntax references, and best practices for generating **Warp Parse Language (WPL)** rules and **Object Mapping Language (OML)** transformations. It is designed to assist in converting raw log data into structured JSON format efficiently and accurately.

### Key Components

- **SKILL.md**: The core workflow and critical principles for log-to-JSON transformation.
- **references/wpl-syntax.md**: Comprehensive reference for WPL data types, group semantics, and parsing pipes.
- **references/oml-syntax.md**: Detailed guide for OML assignments, built-in functions, and transformation patterns.
- **references/common-patterns.md**: Ready-to-use examples for common log formats like Nginx, Apache, Syslog, JSON, and Key-Value pairs.

### Core Workflow

1. **Analyze Raw Logs**: Identify fields, separators, and patterns.
2. **Generate WPL**: Create parsing rules following the strict field order of the log.
3. **Generate OML**: Map and transform extracted fields into the final JSON structure.
4. **Validate**: Verify field counts and data types to ensure high-quality output.

### Installation for LLMs

To equip AI assistants (Claude, Gemini, Codex) with this skill:

- **Claude (Projects)**: Create a new Project and upload `SKILL.md` plus the entire `references/` directory to Project Knowledge.
- **Gemini (AI Studio)**: Put `SKILL.md` into System Instructions and upload `references/` as files (or paste the relevant reference sections when needed).
- **Codex CLI**: Place this folder under your Codex skills directory (e.g. `$CODEX_HOME/skills/warp-parse/`) so it contains `SKILL.md` and `references/`.
- **ChatGPT (Custom GPT)**: Upload `SKILL.md` and `references/`, then reference them from the GPT Instructions.

### How to Use

Provide **raw log samples** and ask the assistant to output **WPL + OML**.

**Recommended prompt template:**

```
Use warp-parse to parse logs (strict field order; count fields before writing WPL):
<paste 1-5 raw log lines here>

Output:
1) WPL: package + rule (complete field naming)
2) OML: name + rule + structured JSON (convert required fields; optionally pass through the rest)
3) Validation: show field count alignment (log 1..N ↔ WPL 1..N)
```

---

<a name="中文"></a>
## 中文

本项目提供了一套完整的指南、语法参考和最佳实践，用于生成 **Warp Parse Language (WPL)** 解析规则和 **Object Mapping Language (OML)** 转换逻辑。旨在帮助高效、准确地将原始日志数据转换为结构化的 JSON 格式。

### 核心组件

- **SKILL.md**: 日志到 JSON 转换的核心工作流和关键原则。
- **references/wpl-syntax.md**: WPL 数据类型、分组语义和解析管道的完整参考。
- **references/oml-syntax.md**: OML 赋值、内置函数和转换模式的详细指南。
- **references/common-patterns.md**: 常见日志格式（如 Nginx, Apache, Syslog, JSON, Key-Value）的即插即用示例。

### 核心工作流

1. **分析原始日志**: 识别字段、分隔符和模式。
2. **生成 WPL**: 严格按照日志字段顺序创建解析规则。
3. **生成 OML**: 将提取的字段映射并转换为最终的 JSON 结构。
4. **验证**: 校验字段数量和数据类型，确保高质量输出。

### LLM 安装指南

为 AI 助手 (Claude, Gemini, Codex) 配置此技能：

- **Claude (Projects)**: 创建新项目 (Project) 并将 `SKILL.md` + `references/` 目录上传至项目知识库 (Project Knowledge)。
- **Gemini (AI Studio)**: 将 `SKILL.md` 放入系统指令 (System Instructions)，并把 `references/` 作为文件上传（或按需粘贴对应参考章节）。
- **Codex CLI**: 将本目录放到 Codex 的 skills 目录下（例如 `$CODEX_HOME/skills/warp-parse/`），确保包含 `SKILL.md` 与 `references/`。
- **ChatGPT (自定义 GPT)**: 上传 `SKILL.md` 与 `references/`，并在 GPT 指令中引用它们。

### 如何使用

给 AI **原始日志样例**，让它产出 **WPL + OML**。

**推荐提示词模板：**

```
使用 warp-parse 解析日志（请严格按字段顺序；先数清字段个数再写 WPL）：
<粘贴 1-5 行原始日志>

输出：
1) WPL：package + rule（字段命名完整）
2) OML：name + rule + 结构化 JSON（需要的字段做转换；其余可透传）
3) 校验：列出“字段计数对齐”检查结果
```

