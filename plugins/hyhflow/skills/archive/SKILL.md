---
name: archive
description: 归档阶段 - 将变更归档并生成报告
type: workflow-stage
stage: 7
---

# hyhflow:archive - 归档阶段

## 目标
将完成的变更归档，生成变更报告，清理工作状态。

## 执行步骤

1. **读取当前变更名称**

读取 `.hyhflow/current-change.txt` 获取变更名称。

2. **验证完成状态**

检查所有阶段是否完成：
- execution-plan.md 存在
- execution-status.json 状态为 completed
- code-review-report.md 存在

3. **创建归档目录**

```bash
mkdir -p .hyhflow/archive
```

4. **生成变更报告**

生成 `.hyhflow/changes/<change-name>/summary.md`：

```markdown
# <change-name> - 变更摘要

## 变更名称
<change-name>

## 创建日期
[日期时间]

## 完成日期
[日期时间]

## 需求摘要
[从 requirements.md 提取摘要]

## 实施统计
- 任务总数: [数量]
- 完成任务数: [数量]
- 执行耗时: [时间]

## Review 结果
[从 review-report.md 提取]

## 代码 Review 结果
[从 code-review-report.md 提取]

## 相关文件
- design.md
- spec.md
- tasks.md
- execution-plan.md
- review-report.md
- code-review-report.md
```

5. **移动到归档目录**

```bash
mv .hyhflow/changes/<change-name> .hyhflow/archive/
```

6. **更新归档索引**

更新 `.hyhflow/archive/index.md`：

```markdown
# hyhflow 归档索引

## 已归档变更

### <change-name>
- 完成日期: [日期]
- 摘要: [摘要]
- 链接: [详细报告链接]
```

7. **清理当前状态**

删除 `.hyhflow/current-change.txt`（如果存在）。

8. **生成归档报告**

向用户展示归档完成信息：
- 变更名称
- 归档位置
- 相关文档链接

## 工作流完成

整个工作流已完成，可以开始新的变更。
