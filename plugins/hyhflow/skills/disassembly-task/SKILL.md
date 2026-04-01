---
name: disassembly-task
description: 任务拆解阶段 - 将任务拆解为 TDD 三阶段 RED→GREEN→REFACTOR
type: workflow-stage
stage: 3
---

# hyhflow:disassembly-task - 任务拆解阶段

## 目标
将 tasks.md 中的每个任务拆解为 RED（测试）→ GREEN（实现）→ REFACTOR（优化）三个子阶段，生成符合 superpowers 要求的执行计划。

## 执行步骤

1. **读取当前变更名称**

读取 `.hyhflow/current-change.txt` 获取变更名称。

2. **读取任务清单**

读取 `.hyhflow/changes/<change-name>/tasks.md`。

3. **生成 T TDD 执行计划**

为每个任务创建三阶段子任务，生成 `.hyhflow/changes/<change-name>/execution-plan.md`：

```markdown
# <change-name> - TDD 执行计划

## 任务 1: [任务描述]

### 阶段 1: RED - 编写失败测试

**目标:** 编写失败的测试用例，明确功能期望行为

**步骤:**
1. 分析任务需求，确定测试用例
2. 编写测试代码，预期行为明确
3. 运行测试，确认失败（RED状态）

### 阶段 2: GREEN - 实现最小功能

**目标:** 编写最小可行代码使测试通过

**步骤:**
1. 编写最小实现代码
2. 运行测试，确认通过（GREEN状态）
3. 提交代码

### 阶段 3: REFACTOR - 优化重构

**目标:** 优化代码质量，保持测试通过

**步骤:**
1. 识别可优化点
2. 重构代码，改进结构
3. 运行测试，确保不破坏功能
4. 提交代码

---

[重复其他任务...]
```

4. **更新执行状态**

创建 `.hyhflow/changes/<change-name>/execution-status.json`：

```json
{
  "current_task": 1,
  "current_stage": "RED",
  "completed": [],
  "status": "ready"
}
```

## TDD 原则
1. 先写测试，再写实现
2. 只写足够让测试通过的代码
3. 重构时保持测试通过
4. 严格按 RED → GREEN → REFACTOR 顺序执行

## 下一步
使用 `/hyhflow:exec` 开始执行任务。
