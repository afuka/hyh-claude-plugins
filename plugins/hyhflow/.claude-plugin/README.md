# hyhflow - Claude Code Workflow Plugin

完整的工作流插件，集成 gitnexus、openspec、codex 和 superpowers，实现从需求分析到代码归档的开发工作流。

## 功能特性

- 7 个完整的工作流阶段
- TDD 三阶段执行支持（RED → GREEN → REFACTOR）
- 集成 gitnexus 代码库分析
- 集成 codex 代码审查
- 集成 superpowers 执行引擎
- 变更状态管理
- 自动归档和报告生成

## 安装

将插件目录复制到 Claude Code 插件目录：

```bash
cp -r hyhflow ~/.claude/plugins/
```

## 使用方法

### 1. 头脑风暴阶段

```bash
/hyhflow:explore
```

初始化 gitnexus 索引并通过对话分析完善需求文档。

### 2. 提案生成阶段

```bash
/hyhflow:propose <change-name>
```

基于需求生成变更计划，包括设计文档和任务计划。

### 3. 任务拆解阶段

```bash
/hyhflow:disassembly-task
```

将任务拆解为 TDD 三阶段（RED → GREEN → REFACTOR）。

### 4. 方案评审阶段

```bash
/hyhflow:review-propose
```

使用 codex adversarial review 检查提案的合理性。

### 5. 任务执行阶段

```bash
/hyhflow:exec
```

使用 superpowers 执行 TDD 计划。

### 6. 代码review阶段

```bash
/hyhflow:code-review
```

使用 codex 进行代码审查，自动选择审查方式。

### 7. 归档阶段

```bash
/hyhflow:archive
```

将完成的变更归档并生成报告。

## 工作流状态

工作流状态存储在 `.hyhflow/` 目录：

```
.hyhflow/
├── requirements.md           # 需求文档
├── current-change.txt       # 当前变更名称
├── changes/                 # 活跃变更
│   └── <change-name>/
│       ├── design.md
│       ├── spec.md
│       ├── tasks.md
│       ├── execution-plan.md
│       ├── review-report.md
│       ├── code-review-report.md
│       └── execution-status.json
└── archive/                 # 已归档变更
    ├── index.md
    └── <change-name>/
```

## 独立执行

各工作流阶段可独立执行，但需要指定变更计划名称（部分阶段自动读取）。

## 依赖

- gitnexus-cli
- openspec
- superpowers

## License

MIT
