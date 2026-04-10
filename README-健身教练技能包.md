# 健身教练技能包总览

## 当前已完成的七套 skill

### 1. fitness-coach-init
用途：给新用户做首次建档和教练初始化。

覆盖内容：
- 用户档案
- 协作规则
- 基线信息模板
- 当前周期计划骨架
- 启动记录
- 首轮教练判断

关键文件：
- `.workbuddy/skills/fitness-coach-init/SKILL.md`
- `.workbuddy/skills/fitness-coach-init/references/初始化流程.md`
- `.workbuddy/skills/fitness-coach-init/assets/templates/`
- `.workbuddy/skills/fitness-coach-init/assets/examples/`

打包文件：
- `.workbuddy/skills/dist/fitness-coach-init.zip`

### 2. fitness-coach-diagnosis
用途：把动作评估和训练动作诊断合并成一个动作模块。

覆盖内容：
- 基础动作模式评估
- 左右差异判断
- 活动范围 / 稳定性 / 控制能力限制点
- 动作复测记录
- 单动作技术诊断
- 主项动作复盘
- 训练视频 / 图片诊断
- 动作修正建议
- 同动作前后对比

关键文件：
- `.workbuddy/skills/fitness-coach-diagnosis/SKILL.md`
- `.workbuddy/skills/fitness-coach-diagnosis/references/动作评估流程.md`
- `.workbuddy/skills/fitness-coach-diagnosis/references/训练动作诊断流程.md`
- `.workbuddy/skills/fitness-coach-diagnosis/assets/templates/`

打包文件：
- `.workbuddy/skills/dist/fitness-coach-diagnosis.zip`

### 3. fitness-coach-cycle
用途：给训练用户做训练周期计划和周期层面的调整。

覆盖内容：
- 周期目标与长度设计
- 每周结构安排
- 主项推进逻辑
- 有氧 / 专项安排
- 减量与回收安排
- 周期层面的调整建议

关键文件：
- `.workbuddy/skills/fitness-coach-cycle/SKILL.md`
- `.workbuddy/skills/fitness-coach-cycle/references/训练周期计划流程.md`
- `.workbuddy/skills/fitness-coach-cycle/assets/templates/`

打包文件：
- `.workbuddy/skills/dist/fitness-coach-cycle.zip`

### 4. fitness-coach-daily
用途：给已经进入执行阶段的用户做日常跟进。

触发时点：
- 每天
- 每个周期结束

覆盖内容：
- 当日训练计划
- 训练后复盘
- 晚间运动日记
- 周期结束总结
- 下周期移交重点

关键文件：
- `.workbuddy/skills/fitness-coach-daily/SKILL.md`
- `.workbuddy/skills/fitness-coach-daily/references/日常跟进流程.md`
- `.workbuddy/skills/fitness-coach-daily/assets/templates/`
- `.workbuddy/skills/fitness-coach-daily/assets/examples/`

打包文件：
- `.workbuddy/skills/dist/fitness-coach-daily.zip`

### 5. fitness-coach-nutrition
用途：给健身用户做营养饮食与体重管理，默认采用碳水循环方法。

覆盖内容：
- 每日饮食记录
- 体重趋势周报
- 饮食调整建议
- 训练日补给检查
- 外食 / 聚餐应对
- 碳水循环周安排

关键文件：
- `.workbuddy/skills/fitness-coach-nutrition/SKILL.md`
- `.workbuddy/skills/fitness-coach-nutrition/references/饮食与体重管理流程.md`
- `.workbuddy/skills/fitness-coach-nutrition/assets/templates/`

打包文件：
- `.workbuddy/skills/dist/fitness-coach-nutrition.zip`

### 6. fitness-coach-recovery
用途：给健身用户做恢复和疼痛管理。

覆盖内容：
- 疼痛跟踪
- 恢复日计划
- 动作替代与回归
- 停练 / 转诊红线提醒

关键文件：
- `.workbuddy/skills/fitness-coach-recovery/SKILL.md`
- `.workbuddy/skills/fitness-coach-recovery/references/恢复与疼痛管理流程.md`
- `.workbuddy/skills/fitness-coach-recovery/assets/templates/`

打包文件：
- `.workbuddy/skills/dist/fitness-coach-recovery.zip`

### 7. fitness-coach-complete
用途：把六个模块合成一个完整入口。

覆盖内容：
- 初始化建档
- 动作评估与训练动作诊断
- 训练周期计划
- 日常跟进
- 营养饮食
- 恢复和疼痛管理
- 跨模块综合输出

关键文件：
- `.workbuddy/skills/fitness-coach-complete/SKILL.md`
- `.workbuddy/skills/fitness-coach-complete/references/全流程协作说明.md`
- `.workbuddy/skills/fitness-coach-complete/references/init/`
- `.workbuddy/skills/fitness-coach-complete/references/diagnosis/`
- `.workbuddy/skills/fitness-coach-complete/references/cycle/`
- `.workbuddy/skills/fitness-coach-complete/references/daily/`
- `.workbuddy/skills/fitness-coach-complete/references/nutrition/`
- `.workbuddy/skills/fitness-coach-complete/references/recovery/`
- `.workbuddy/skills/fitness-coach-complete/assets/`

打包文件：
- `.workbuddy/skills/dist/fitness-coach-complete.zip`

## 推荐使用方式

### 场景 A：新用户第一次接入
先用 `fitness-coach-init`。
目标是把用户背景、目标、限制、当前训练状态和协作节奏建起来。

### 场景 B：建档后，统一进入动作模块
用 `fitness-coach-diagnosis`。
目标是把基础动作模式、左右差异、限制点，以及训练里的动作质量一起看清。

### 场景 C：建立新周期或重排周期
用 `fitness-coach-cycle`。
目标是把周期目标、周结构和推进逻辑定下来。

### 场景 D：进入持续执行
用 `fitness-coach-daily`。
目标是按每天和每个周期结束两个触发点，稳定做计划、复盘、记录和总结。

### 场景 E：出现恢复问题或疼痛反馈
用 `fitness-coach-recovery`。
目标是把“今天还能不能练、怎么降级、怎么替代、什么时候回归”说清楚。

### 场景 F：需要单独管理饮食和体重
用 `fitness-coach-nutrition`。
目标是把营养执行、体重趋势和训练日补给控住。

### 场景 G：不想拆模块
直接用 `fitness-coach-complete`。
目标是让六个模块在同一入口里连续协作。

## 这套拆分的好处
- 初始化、动作模块、周期计划、日常跟进、营养饮食、恢复和疼痛管理边界更清楚。
- 日常跟进只管每天和周期结束，职责更稳。
- 动作评估和训练动作诊断虽然合并到一个 skill，但仍在内部按两类任务区分，少一个入口，使用更顺。
- 周期结构调整回到训练周期计划模块，日常模块不再越权。
- 出现疼痛或恢复问题时，可以直接切进恢复模块，不打乱其他模块结构。
