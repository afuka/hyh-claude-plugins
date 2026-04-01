---
name: code-review
description: 代码review阶段 - 使用 codex 进行代码 review
type: workflow-stage
stage: 6
---

# hyhflow:code-review - 代码review阶段

## 目标
使用 codex 进行代码 review，判断变更规模并选择适当的 review 方式。

## 执行步骤

1. **读取当前变更名称**

读取 `.hyhflow/current-change.txt` 获取变更名称。

2. **统计变更规模**

使用 git 统计变更：
```bash
git diff --stat
```

统计：
- 变更的文件数量
- 新增/删除的行数
- 影响的接口数量

3. **选择 review 方式**

根据变更规模选择：

**标准 review (默认):**
- 适用于中小规模变更
- 使用 `/codex:review` 命令
- 检查代码质量、最佳实践、潜在问题

**Adversarial review:**
- 适用于大规模变更
- 使用 `/codex:adversarial-review` 命令
- 进行更严格的安全性和架构审查

**触发条件（用户可配置）:**
- 接口变更数量 > 3
- 总变更行数 > 500
- 安全敏感的模块

4. **执行代码 review**

使用 `run_in_background` 模式执行 review 命令，不阻塞当前会话。

5. **生成 review 报告**

将 review 结果保存到 `.hyhflow/changes/<change-name>/code-review-report.md`：

```markdown
# <change-name> - 代码 Review 报告

## Review 日期
[日期时间]

## 变更统计
- 文件数: [数量]
- 新增行数: [数量]
- 删除行数: [数量]
- 接口变更: [数量]

## Review 方式
[adversarial review / standard review]

## Review 结果

### 代码质量
[评价]

### 发现的问题
- [问题1]
- [问题2]

### 建议改进
- [建议1]
- [建议2]

## 结论
- [通过/需要修改]
```

6. **报告结果**

向用户展示 review 结果摘要。

## 下一步
使用 `/hyhflow:archive` 归档变更。
