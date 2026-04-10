---
name: fitness-coach-diagnosis
description: This skill should be used when assessing a fitness user's movement pattern baseline and diagnosing training movement quality from uploaded videos or images, combining baseline movement assessment and in-training technique analysis in one skill, while keeping pain-management decisions separate.
---

# Fitness Coach Diagnosis

## Overview

为健身用户提供统一的动作模块支持。
这个 skill 现在把两类任务合并到一起：
- 动作评估
- 训练动作诊断

也就是说，基础动作模式评估、左右差异和活动范围判断，以及训练中的动作质量、路径、节奏和技术修正，都放到这一个 skill 里处理。

但边界仍然要分清：
- 动作相关问题，放这里
- 恢复、疼痛、继续 / 降级 / 停练决策，放 `fitness-coach-recovery`

## When to Use

在以下场景触发本 skill：
- 用户建档后，需要先做动作评估。
- 新周期开始前，需要看动作模式短板和风险点。
- 用户上传训练图片或视频，想看动作质量。
- 用户刚完成训练，需要判断某个主项或专项动作是否做稳。
- 用户希望对比同动作前后两次表现，或评估纠正后有没有改善。

如果用户的核心问题已经变成疼痛、恢复、能不能继续练，优先使用 `fitness-coach-recovery`。

## Workflow

### Step 1：先判断当前属于哪类动作任务

根据用户输入，先归类：
- 动作评估
- 动作复测
- 单动作技术诊断
- 主项动作复盘
- 专项动作 / 跑步动作诊断
- 训练后技术修正建议

### Step 2：收集最少必要信息

至少确认：
- 动作名称。
- 当前训练目标和阶段。
- 当前是评估基线，还是看训练表现。
- 媒体类型：图片 / 视频。
- 拍摄视角。
- 当前负荷、次数、配速、节奏或疲劳背景。
- 是否有疼痛 / 不适。
- 是否需要和上次记录对比。

### Step 3：调用对应模板与参考说明

如果当前是动作评估或复测，优先使用：
- `动作评估模板.md`
- `动作复测记录模板.md`
- `references/动作评估流程.md`

如果当前是训练动作诊断，优先使用：
- `动作诊断模板.md`
- `动作修正建议模板.md`
- `references/训练动作诊断流程.md`

### Step 4：输出动作结论

#### 动作评估至少要说清
- 当前动作模式整体完成情况
- 最主要的 1-3 个限制点
- 左右差异是否需要优先处理
- 对训练安排的直接影响
- 下次复测时间和重点

#### 训练动作诊断至少要说清
1. 整体完成情况
2. 做得好的地方
3. 待改进的地方
4. 解决方法
5. 与之前相比
6. 下次重点

### Step 5：决定后续动作

根据结果继续分流：
- 只是动作问题：回写到 `fitness-coach-daily` 的复盘或周期结束总结里
- 需要影响周期安排：同步给 `fitness-coach-cycle`
- 已出现疼痛或恢复失控信号：转到 `fitness-coach-recovery`

## Diagnosis Rules

始终遵守以下原则：
- 先分清现在看的是动作基线，还是训练现场技术。
- 图片只能看静态对齐和明显代偿，不能假装看到完整动态节奏。
- 视频优先于图片；视频要主动抓关键位置和最差重复。
- 不一次塞太多口令，优先抓最影响训练的 1 个问题。
- 能和历史记录对比，就明确说是进步、持平还是退步。
- 如果出现锐痛、放射痛、明显失稳、异常卡顿或突然无力，不继续只做动作分析，转入恢复逻辑。

## Bundled Resources

### Assessment Templates
- `assets/templates/动作评估模板.md`
- `assets/templates/动作复测记录模板.md`

### Diagnosis Templates
- `assets/templates/动作诊断模板.md`
- `assets/templates/动作修正建议模板.md`

### Reference
- `references/动作评估流程.md`
- `references/训练动作诊断流程.md`

## Output Standard

使用本 skill 时，最终输出至少要满足：
- 用户知道当前是在看动作评估，还是训练动作诊断。
- 用户知道本次最关键的问题点和风险点。
- 用户知道这会怎样影响训练安排或下次训练执行。
- 用户知道与之前相比是进步、持平还是退步。
- 用户知道什么时候留在动作模块，什么时候切到恢复模块。
