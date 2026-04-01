---
name: explore
description: 头脑风暴阶段 - 初始化 gitnexus 索引，分析需求并完善需求文档
type: workflow-stage
stage: 1
---

# hyhflow:explore - 头脑风暴阶段

## 目标
初始化 gitnexus 索引并通过对话式分析完善需求文档。

## 执行步骤

1. **初始化 gitnexus 索引**

检查 `.hyhflow/.gitnexus-initialized` 文件是否存在。如果不存在：
- 使用 `/gitnexus-cli analyze` 初始化类图索引
- 创建 `.hyhflow/.gitnexus-initialized` 标记文件

2. **创建工作目录**

```bash
mkdir -p .hyhflow
```

3. **需求分析对话**

通过对话式方式收集以下信息：
- 需求背景和目标
- 涉及的功能模块
- 约束条件和技术要求
- 预期成果

不断提问完善需求，直到用户完全认可为止。

4. **保存需求文档**

将完善后的需求保存到 `.hyhflow/requirements.md`，格式如下：

```markdown
# 需求文档

## 背景
[需求背景说明]

## 目标
[主要目标]

## 功能模块
- [模块1]: [描述]
- [模块2]: [描述]

## 约束条件
- [约束1]
- [约束2]

## 预期成果
[成功标准]
```

## 下一步
使用 `/hyhflow:propose <change-name>` 开始提案生成阶段。
