---
name: exec
description: 任务执行阶段 - 使用 superpowers 执行 TDD 计划
type: workflow-stage
stage: 5
---

# hyhflow:exec - 任务执行阶段

## 目标
依照变更计划使用 superpowers:executing-plans 执行 TDD 任务。

## 执行步骤

1. **读取当前变更名称**

读取 `.hyhflow/current-change.txt` 获取变更名称。

2. **读取执行计划**

读取 `.hyhflow/changes/<change-name>/execution-plan.md`。

3. **检查前置条件**

确认：
- 执行计划已生成
- Git 工作区干净（无未提交更改）

4. **使用 superpowers 执行**

使用 `/superpowers:executing-plans` 命令，传入执行计划内容。

**执行模式:**
- 按任务顺序执行
- 每个任务内按 RED → GREEN → REFACTOR 顺序执行
- 每个阶段完成后等待用户确认
- 测试失败时停止并报告

5. **更新执行状态**

在执行过程中更新 `.hyhflow/changes/<change-name>/execution-status.json`：

```json
{
  "current_task": N,
  "current_stage": "[RED|GREEN|REFACTOR]",
  "completed": [
    {"task": 1, "stage": "RED"},
    {"task": 1, "stage": "GREEN"},
    {"task": 1, "stage": "REFACTOR"}
  ],
  "status": "[in_progress|completed|paused]"
}
```

6. **执行完成处理**

- 生成执行摘要报告
- 统计完成的任务数量
- 记录耗时

## 下一步
使用 `/hyhflow:code-review` 进行代码 review。
