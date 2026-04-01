# hyh-claude-plugins

[![Claude Code Marketplace](https://img.shields.io/badge/Claude%20Code-Marketplace-blue)](https://claude.ai/code/plugins)

Claude Code 插件市场，包含标准开发流程工具和代码分析工具集合。

## 概述

本市场提供以下插件：

- **hyhflow**: 完整的开发工作流插件，集成 gitnexus、codex 和 superpowers，实现从需求分析到代码归档的七阶段开发流程

## 快速开始

### 安装 Marketplace

```bash
# 添加市场
/plugin marketplace add afuka/hyh-claude-plugins
```

### 安装 hyhflow 插件

```bash
# 安装 hyhflow 插件
/plugin install hyhflow@afuka
```

### 验证安装

```bash
# 列出已安装的插件
/plugin list

# 列出可用的技能
/skills list
```

---

## hyhflow - 开发工作流插件

完整的开发工作流插件，集成 gitnexus、codex 和 superpowers，实现从需求分析到代码归档的七阶段开发流程。

### 工作流阶段

| 阶段 | 技能命令 | 描述 |
|------|----------|------|
| 1 | `/hyhflow:explore` | 头脑风暴 - 初始化代码库索引，分析并完善需求文档 |
| 2 | `/hyhflow:propose <name>` | 提案生成 - 基于需求生成变更计划、设计文档和任务清单 |
| 3 | `/hyhflow:disassembly-task` | 任务拆解 - 将任务拆解为 TDD 三阶段（RED → GREEN → REFACTOR) |
| 4 | `/hyhflow:review-propose` | 提案校验 - 使用 codex adversarial review 检查提案合理性 |
| 5 | `/hyhflow:exec` | 任务执行 - 使用 superpowers 执行 TDD 计划 |
| 6 | `/hyhflow:code-review` | 代码审查 - 使用 codex 进行代码审查 |
| 7 | `/hyhflow:archive` | 归档 - 将变更归档并生成报告 |

### 功能特性

- **完整的七阶段工作流**: 从需求分析到代码归档的标准化流程
- **TDD 支持**: 将每个任务拆解为 RED（测试）→ GREEN（实现）→ REFACTOR（优化）三阶段
- **代码库分析**: 集成 gitnexus 进行代码库索引和分析
- **代码审查**: 集成 codex 进行提案审查和代码审查
- **执行引擎**: 集成 superpowers 执行计划和任务
- **状态管理**: 完整的变更状态跟踪和管理
- **自动归档**: 自动生成变更报告和归档

### 使用方法

#### 1. 头脑风暴阶段

```bash
/hyhflow:explore
```

初始化 gitnexus 索引并通过对话分析完善需求文档。

#### 2. 提案生成阶段

```bash
/hyhflow:propose feature-user-auth
```

基于需求生成变更计划，包括设计文档、规格文档和任务计划。

#### 3. 任务拆解阶段

```bash
/hyhflow:disassembly-task
```

将任务拆解为 TDD 三阶段（RED → GREEN → REFACTOR），生成执行计划。

#### 4. 提案校验阶段

```bash
/hyhflow:review-propose
```

使用 codex adversarial review 检查提案的合理性和完整性。

#### 5. 任务执行阶段

```bash
/hyhflow:exec
```

使用 superpowers 执行 TDD 计划，按 RED → GREEN → REFACTOR 顺序执行每个任务。

#### 6. 代码审查阶段

```bash
/hyhflow:code-review
```

使用 codex 进行代码审查，自动根据变更规模选择适当的审查方式。

#### 7. 归档阶段

```bash
/hyhflow:archive
```

将完成的变更归档并生成变更报告。

### 工作流状态

工作流状态存储在 `.hyhflow/` 目录：

```
.hyhflow/
├── requirements.md              # 需求文档
├── current-change.txt          # 当前变更名称
├── changes/                    # 活跃变更
│   └── <change-name>/
│       ├── design.md           # 设计文档
│       ├── spec.md             # 规格文档
│       ├── tasks.md            # 任务清单
│       ├── execution-plan.md   # TDD 执行计划
│       ├── review-report.md    # 提案审查报告
│       ├── code-review-report.md # 代码审查报告
│       └── execution-status.json # 执行状态
└── archive/                    # 已归档变更
    ├── index.md                # 归档索引
    └── <change-name>/          # 归档的变更
```

### 独立执行

各工作流阶段可以独立执行，但需要确保前置条件满足。部分阶段会自动读取当前变更名称。

### 依赖

- **gitnexus-cli**: 代码库分析和索引工具
- **superpowers**: 任务执行和计划管理引擎
- **codex**: 代码审查工具

### 许可证

MIT License

---

## 贡献

欢迎贡献！请提交 Issue 或 Pull Request。

## 许可证

MIT License
