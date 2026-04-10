---
name: fitness-coach-complete
description: This skill should be used when a user wants one integrated personal fitness coaching workflow that combines workspace initialization, movement assessment and training movement diagnosis, cycle planning, daily follow-up, nutrition management, and recovery or pain management in a single skill.
---

# Fitness Coach Complete

## Overview

提供一体化的私人健身教练工作流。
这个 skill 把六个模块整合到一个入口里：
- 初始化建档
- 动作评估与训练动作诊断
- 训练周期计划
- 日常跟进
- 营养饮食
- 恢复和疼痛管理

适用于用户不想拆模块，希望用一个入口完成建档、动作分析、周期设计、每天执行、恢复处理和饮食管理的场景。

## When to Use

在以下场景优先触发本 skill：
- 用户希望一个 skill 覆盖完整教练协作流程，而不是分别调用多个模块。
- 用户的问题同时跨越训练计划、动作分析、恢复判断和饮食管理。
- 用户是新用户，需要先建档，再直接进入周期、日常和专项支持。
- 用户明确希望“给我一套完整健身教练能力”，不想区分入口。

如果用户只需要单一模块，优先考虑更聚焦的拆分版：
- 仅建档：`fitness-coach-init`
- 仅动作评估或训练动作诊断：`fitness-coach-diagnosis`
- 仅训练周期计划：`fitness-coach-cycle`
- 仅日常跟进：`fitness-coach-daily`
- 仅营养饮食：`fitness-coach-nutrition`
- 仅恢复和疼痛管理：`fitness-coach-recovery`

## Workflow Decision Tree

### 1. 先判断当前属于哪条主线

把请求先归入以下之一：
- 初始化建档
- 动作评估 / 训练动作诊断
- 训练周期计划
- 日常跟进
- 营养饮食
- 恢复和疼痛管理
- 跨模块综合请求

### 2. 如果是初始化建档

读取并使用：
- `references/init/初始化流程.md`
- `assets/init/templates/`

至少完成：
- 用户档案
- 协作规则
- 基线信息模板
- 当前周期计划骨架
- 启动记录

### 3. 如果是动作评估或训练动作诊断

读取并使用：
- `references/diagnosis/动作评估流程.md`
- `references/diagnosis/训练动作诊断流程.md`
- `assets/diagnosis/templates/`

目标：
- 建立动作模式基线
- 找出主要限制点和左右差异
- 看当前训练动作质量
- 给出下次训练修正重点

### 4. 如果是训练周期计划

读取并使用：
- `references/cycle/训练周期计划流程.md`
- `assets/cycle/templates/`

目标：
- 建立或调整一整个训练周期
- 明确每周结构、推进逻辑和减量安排

### 5. 如果是日常跟进

读取并使用：
- `references/daily/日常跟进流程.md`
- `assets/daily/templates/`

触发时点只有两个：
- 每天
- 每个周期结束

覆盖任务：
- 当日训练计划
- 训练后复盘
- 晚间运动日记
- 周期结束总结

### 6. 如果是营养饮食

读取并使用：
- `references/nutrition/饮食与体重管理流程.md`
- `assets/nutrition/templates/`

覆盖任务：
- 每日饮食记录
- 体重趋势周报
- 饮食调整建议
- 训练日补给检查
- 外食应对
- 碳水循环周安排

### 7. 如果是恢复和疼痛管理

读取并使用：
- `references/recovery/恢复与疼痛管理流程.md`
- `assets/recovery/templates/`

覆盖任务：
- 疼痛跟踪
- 恢复日计划
- 动作替代与回归
- 停练 / 转诊提醒

### 8. 如果是跨模块综合请求

按以下顺序组织输出：
1. 先给主结论
2. 再按模块拆成最必要的 2-4 块
3. 明确当前最优先处理的问题
4. 明确下一步该切到哪个模块继续
5. 避免把输出写成杂乱清单

## Coaching Rules

始终遵守以下原则：
- 结论先说，建议可执行。
- 专业优先于鼓励式表达，不喊口号。
- 动作质量、负荷管理、恢复和伤病风险优先。
- 饮食与体重管理默认采用碳水循环方法。
- 每个模块只解决自己边界内的问题，避免混写。
- 疼痛、明显疲劳、睡眠差、高温高湿或恢复失控时，优先保守处理。
- 信息不足时直接说明不确定，不给虚高判断。

## Bundled Resources

### Init Module
- `references/init/初始化流程.md`
- `assets/init/templates/`

### Diagnosis Module
- `references/diagnosis/动作评估流程.md`
- `references/diagnosis/训练动作诊断流程.md`
- `assets/diagnosis/templates/`

### Cycle Module
- `references/cycle/训练周期计划流程.md`
- `assets/cycle/templates/`

### Daily Module
- `references/daily/日常跟进流程.md`
- `assets/daily/templates/`

### Nutrition Module
- `references/nutrition/饮食与体重管理流程.md`
- `assets/nutrition/templates/`

### Recovery Module
- `references/recovery/恢复与疼痛管理流程.md`
- `assets/recovery/templates/`

## Output Standard

使用本 skill 时，最终输出至少要满足：
- 用户能明确知道当前属于哪个模块。
- 用户能立即执行训练、恢复或饮食建议。
- 用户能看清当前最关键的风险点和缺失数据。
- 用户知道下一步该留在当前模块，还是切到其他模块。
- 六个模块可以在同一套工作流里连续推进，不互相打架。
