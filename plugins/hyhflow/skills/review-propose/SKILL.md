---
name: review-propose
description: 提案校验阶段 - 使用 codex 对设计文档、任务计划和规格文档进行 review
type: workflow-stage
stage: 4
---

# hyhflow:review-propose - 提案校验阶段

## 目标
使用 codex adversarial review 检查当前变更计划的所有文档，验证方案合理性。

## 执行步骤

1. **读取当前变更名称**

读取 `.hyhflow/current-change.txt` 获取变更名称。

2. **检查文档存在性**

确认以下文件存在：
- `.hyhflow/changes/<change-name>/design.md`
- `.hyhflow/changes/<change-name>/tasks.md`
- `.hyhflow/changes/<change-name>/spec.md`
- `.hyhflow/changes/<change-name>/execution-plan.md`

3. **执行 adversarial review**

使用 `/codex:adversarial-review` 对以下内容进行检查：

**检查项目:**
- 设计文档的完整性和一致性
- 任务计划的可行性和覆盖度
- 规格文档的准确性
- 执行计划的 TDD 规范性
- 架构设计的合理性

**Review 问题:**
- 设计是否存在技术风险？
- 任务拆解是否合理，是否有遗漏？
- 规格是否可验证？
- 是否存在性能瓶颈？
- 安全性考虑是否充分？

4. **生成 review 报告**

将 review 结果保存到 `.hyhflow/changes/<change-name>/review-report.md`：

```markdown
# <change-name> - Review 报告

## Review 日期
[日期时间]

## Review 结果
[总体评价]

## 发现的问题

### 严重问题
- [问题1]
- [问题2]

### 建议改进
- [建议1]
- [建议2]

## 结论
- [通过/需要修改]

## 修改建议
如果发现问题，建议用户使用 `/hyhflow:propose <change-name>` 优化提案
```

5. **报告结果**

向用户展示 review 报告摘要，并提供修改建议。

## 下一步
- 如果 review 通过：使用 `/hyhflow:exec` 开始执行
- 如果需要修改：使用 `/hyhflow:propose <change-name>` 重新生成提案
