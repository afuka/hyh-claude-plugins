---
name: propose
description: 提案生成阶段 - 基于需求生成变更计划，包含设计文档和任务计划
type: workflow-stage
stage: 2
---

# hyhflow:propose - 提案生成阶段

## 用法
`/hyhflow:propose <change-name>`

## 目标
基于 requirements.md 生成变更计划，创建变更目录并生成相关文档。

## 执行步骤

1. **获取变更名称**

检查是否提供了 `<change-name>` 参数。
- 如果未提供，提示用户输入变更计划名称
- 验证名称格式（仅限字母、数字、连字符和下划线）

2. **创建变更目录**

```bash
mkdir -p .hyhflow/changes/<change-name>
```

3. **读取需求文档**

读取 `.hyhflow/requirements.md` 文件内容。

4. **生成设计文档**

基于需求生成 `.hyhflow/changes/<change-name>/design.md`：

```markdown
# <change-name> - 设计文档

## 架构设计
[整体架构说明]

## 组件设计
- [组件1]: [职责说明]
- [组件2]: [职责说明]

## 接口设计
[新增/修改的接口说明]

## 数据流
[数据流转说明]
```

5. **生成初始任务清单**

生成 `.hyhflow/changes/<change-name>/tasks.md`：

```markdown
# <change-name> - 任务清单

## 待完成任务

- [ ] [任务1描述]
- [ ] [任务2描述]
- [ ] [任务3描述]

## 完成任务

- [x] [已完成任务]
```

6. **生成规格文档**

生成 `.hyhflow/changes/<change-name>/spec.md`：

```markdown
# <change-name> - 规格文档

## 功能规格
[详细功能规格说明]

## 性能要求
[性能指标]

## 兼容性要求
[兼容性说明]
```

7. **保存当前变更名称**

将 `<change-name>` 保存到 `.hyhflow/current-change.txt`。

## 下一步
- 使用 `/hyhflow:disassembly-task` 拆解任务
- 使用 `/hyhflow:review-propose` 检查提案
