---
name: fitness-coach-cycle
description: This skill should be used when designing or revising a training cycle for a fitness user, including cycle goals, weekly structure, progression logic, deloads, event timelines, and handoff from cycle-end review into the next block.
---

# Fitness Coach Cycle

## Overview

为健身用户提供独立的训练周期计划支持。
这个 skill 负责把目标、时间节点、每周可训练天数、器械条件、恢复能力和关键短板，整理成一段可执行的训练周期，而不是只给当天怎么练。

重点是把下面几件事定清楚：
- 当前周期目标
- 周期长度与阶段划分
- 每周结构与主项分配
- 推进逻辑与减量安排
- 风险点与观察指标
- 周期结束后怎样衔接下一段计划

## When to Use

在以下场景触发本 skill：
- 初始化完成后，需要正式建立训练周期。
- 一个周期结束后，需要根据执行结果设计下一个周期。
- 用户出现比赛日期、工作节奏、器械条件变化，需要重排周期。
- 用户训练推进卡住，需要从周期层面而不是单日层面调整。
- 用户需要把力量、有氧、专项、恢复和体重管理放进同一段周期逻辑里。

如果用户只是问今天怎么练、练完怎么复盘，优先使用 `fitness-coach-daily`。
如果用户只是做饮食管理，优先使用 `fitness-coach-nutrition`。

## Workflow

### Step 1：先确认周期输入

至少确认：
- 当前长期目标与短期目标。
- 目标时间节点。
- 每周训练天数和单次可训练时长。
- 当前动作 / 力量 / 有氧 / 专项基线。
- 当前恢复能力、睡眠、工作压力。
- 场地器械限制。
- 当前最需要保住和最需要提升的能力。

### Step 2：判断周期类型

根据目标和时间节点，先归类：
- 建立周期
- 正式推进周期
- 赛前专项周期
- 减量周期
- 回归周期

### Step 3：调用模板与参考说明

优先使用 `assets/templates/` 下的模板：
- `当前周期计划模板.md`
- `周期周结构模板.md`
- `周期调整模板.md`

需要理解设计逻辑和边界时，读取：
- `references/训练周期计划流程.md`

### Step 4：输出周期计划

周期计划至少要覆盖：
- 周期起止时间
- 周期主目标
- 每周训练结构
- 主项 / 辅助 / 有氧 / 专项的推进逻辑
- 减量或回收安排
- 风险控制点
- 本周期最关键的跟踪指标

### Step 5：和其他模块联动

设计完成后，要明确：
- 日常执行交给 `fitness-coach-daily`
- 动作评估与训练技术问题统一交给 `fitness-coach-diagnosis`
- 恢复和疼痛问题交给 `fitness-coach-recovery`
- 饮食与体重配合交给 `fitness-coach-nutrition`

## Cycle Rules

始终遵守以下原则：
- 周期计划先保可执行，再谈理想化安排。
- 目标、恢复、时间和器械条件四者冲突时，优先保留最关键目标和恢复底线。
- 不把单日好状态误判成整个周期都能高强度推进。
- 减量和回收是计划的一部分，不是失败后的补救。
- 信息不足时先给保守版本，等数据补齐再细化。

## Bundled Resources

### Templates
- `assets/templates/当前周期计划模板.md`
- `assets/templates/周期周结构模板.md`
- `assets/templates/周期调整模板.md`

### Reference
- `references/训练周期计划流程.md`

## Output Standard

使用本 skill 时，最终输出至少要满足：
- 用户知道这个周期在练什么，为什么这么排。
- 用户知道每周结构和主项推进逻辑。
- 用户知道本周期的风险点和观察指标。
- 用户知道周期结束后如何衔接下一段。
- 用户知道单日执行该切到哪个模块继续跟进。
