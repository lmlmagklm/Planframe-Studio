# Planframe Studio｜代码驱动 3D 动画框架 · 总设计圣经与统一提示词（Master Prompt v2.0 · 完整版）

> **更名记录**：本项目原名为 Code3DAnim，2026-12-05 起更名为 Planframe Studio。历史文档中的 Code3DAnim 均指本框架。

> **文件性质**：本文件是项目唯一的顶层事实源（Single Source of Truth），是设计圣经 + 智能体统一提示词。
> **替代关系**：本版为 v2.0 完整版，替代 v1.0 精简版。**以本文件为准**，后续所有代码、Schema、文档从本文件派生。
> **使用方式**：任何智能体、开发者、插件接入本框架时，**第一步必须完整读取本文件**，按其中契约、门控、工作流执行。接收方可以是完全空白的环境——本文件自带全部背景、调研证据、选型理由、数据结构、算法细节、验收标准、行为规范与协作方式。
> **配套文件**（后续按本文件生成，放在项目根目录）：
> 1. `tech-stack-resolution.json` — 技术选型决议（模式化、可切换、可被 AI 读取）
> 2. `director-plan.schema.json` — 导演蓝图 JSON Schema
> 3. `skill-registry.json` — 技能契约注册表（含动画准则、质量门控、验收标准）
> **版本**：v2.0.0 ｜ **日期**：2026-12-05 ｜ **协议**：MIT
> **写作原则**：宁详不略。这是一份会被反复读、会被多智能体当作唯一依据的文档，任何"省略"都会在下游变成错误实现。

---

# 目录

**第一部分 · 问题与目标**
- 0 使用说明与阅读路径
- 1 一句话定位与产品边界
- 2 用户原始需求还原
- 3 质感差距根因分析（五层拆解）
- 4 目标质感的分级定义（0–10 分标尺）
- 5 动画底层公理（12 条，机器可校验化）

**第二部分 · 技术选型**
- 6 选型方法论：为什么选型必须先沉淀成文档
- 7 开源框架全景调研（A/B/C 三类 + 引擎 + 曲线编辑器）
- 8 候选方案对比与淘汰理由
- 9 最终选型决议（三模式 + 分层表）
- 10 选型配置契约（JSON 全文 + 切换流程 + 冲突报告）

**第三部分 · 数据契约**
- 11 参数体系：到底有多少参数
- 12 DirectorPlan 完整结构与字段级说明
- 13 技能契约 Skill Spec
- 14 曲线数据契约（F-Curve）
- 15 分镜数据结构

**第四部分 · 质量门控**
- 16 四层串行门控（逐条展开）
- 17 校验器输出结构与打分算法
- 18 断裂模式识别库

**第五部分 · 执行链路**
- 19 执行器四层架构
- 20 时间求值算法
- 21 绑定解析器
- 22 预编译优化
- 23 离线渲染确定性方案

**第六部分 · 编辑体验**
- 24 可视化编辑器设计
- 25 脚本 DSL 设计
- 26 分镜规划的三种落地方式

**第七部分 · 工具链**
- 27 3D 模型资产工具链
- 28 音频 / 配音 / 字幕
- 29 剪辑与视频输出
- 30 工具链总表与禁用清单

**第八部分 · 工程与协作**
- 31 目录结构
- 32 多智能体分工
- 33 模块接口约定
- 34 标准工作流 12 步
- 35 Demo 验收样例
- 36 测试策略
- 37 长期维护约定

**第九部分 · 附录**
- 38 精简版系统提示词
- 39 术语表
- 40 风险清单与待拍板决策

---

# 第一部分 · 问题与目标

## 0. 使用说明与阅读路径

### 0.1 不同角色的阅读路径

| 角色 | 必读章节 | 可跳过 |
|---|---|---|
| 规划 Agent（写 DirectorPlan） | 1–5、11–15、16（Gate1）、33、34 | 7、8、19–23 |
| 技能编排 Agent | 5、13、16（Gate2）、18 | 7、8、23 |
| 曲线 & 校验 Agent | 5、14、16（Gate3）、18、20 | 7、27–30 |
| 渲染 & 资产 Agent | 9、10、19–23、27–30 | 13、16 |
| 文档 & Demo Agent | 全部（尤其 34–37） | — |
| 新接入的通用智能体 | 0–5、34、38 | 7、8 可后读 |
| 人类技术决策者 | 1–10、40 | — |

### 0.2 三条不可违反的铁律

1. **MD 先行**：代码可以重生，本文件不能丢。任何架构变更先改本文件，再改代码。
2. **选型先行**：任何任务第一步读 `tech-stack-resolution.json`，禁止私自更换渲染器、执行器、编码工具。
3. **规划先行**：先输出 DirectorPlan 并通过 Gate1，才允许写任何渲染代码。

### 0.3 本文件与代码的关系

```
本文件（设计意图、契约、门控）
   ↓ 派生
三份 JSON 契约（选型 / Plan Schema / 技能注册表）
   ↓ 派生
TS 代码（core / renderer / curve / skill / shot / validator / output）
   ↓ 派生
编辑器 UI / CLI / Demo / 测试
```

下游允许改实现，不允许改契约；要改契约，先改本文件并升版本号。

---

## 1. 一句话定位与产品边界

**Planframe Studio** 是一个 **TypeScript + Three.js 为主、数据驱动的程序化 3D 动画框架**（曾用名 Code3DAnim），支持：
- 脚本编写动画（代码优先）
- F-Curve 可视化曲线调参（像 Blender Graph Editor 那样按属性独立绘曲线）
- 分镜规划（镜头表、时间预算、转场、音画锚点）
- 3D 矢量几何（参数化曲线、曲面、线条、程序化网格）
- glTF/GLB 骨骼模型动画（骨骼、形变目标、部件装配）
- 离线确定性渲染成片（无头抓帧 + FFmpeg）

目标是做出接近 **Claude Opus 5.5 级别的程序化动画质感**：连贯、有叙事节奏、动作逻辑自洽、跨镜头连续、音画卡点精准。

### 1.1 它是什么

- 一个**可二次迭代的开源动画底座**（MIT）
- 一套**人和 AI 共用的数据契约**（DirectorPlan 为单一事实源，双向同步）
- 一台**确定性动画求值机**（同一输入必然产出同一结果）
- 一层**把"脑内规划"显式化的中间产物**（这是最难的部分，也是核心创新）

### 1.2 它不是什么（明确排除，避免下游跑偏）

| 不是 | 说明 |
|---|---|
| 一键 AI 文生视频工具 | 不做提示词直接出片；画面由代码与资产确定性生成 |
| 成品动画软件 | 不追求开箱即用的模板库、素材市场、时间线剪辑全功能 |
| 视频非线性剪辑器 | 剪辑精修交给 DaVinci Resolve，本框架只输出成片基础视频 |
| 游戏引擎 | 不做实时交互、物理玩法、联网；渲染只是手段 |
| 通用 3D 建模工具 | 建模交给 Blender，本框架只消费 GLB |
| 可视化优先工具 | **脚本优先，可视化曲线是辅助调参**，不是主入口 |

### 1.3 一句话区分与竞品

> Manim 是"数学讲解动画"，Remotion 是"网页逐帧视频"，Blender 是"全能 3D 套件"，
> Planframe Studio 是"**面向 AI 协作的、规划驱动的 3D 程序化动画底座**"——差异点在 DirectorPlan 这一层与四层门控。

---

## 2. 用户原始需求还原

这一节保留需求原文语义，避免下游"重新发明需求"。

### 2.1 需求演进轨迹（按对话顺序）

1. **第一层需求**：找一个开源代码转动画框架，重点是 3D 矢量动画 + 3D 模型动画，要求可改造（fork 二次开发），不是拿来点按钮出片。
2. **第二层需求**：要能像参考截图那样**可视化控制参数**，包含脚本制作和分镜规划。
   - 参考截图内容：Blender 风格 Graph Editor，多个属性各一条时间-值曲线，标注为 `claw angle`、`eye scale`、`jump offset` 这类**逐属性的独立波形**，可拖拽关键帧。
3. **第三层需求**：需要**一套完整提示词**交给多智能体团队完成改造，提示词要自带需求边界、架构约束、验收标准、分工。
4. **第四层需求（关键洞察）**：技术栈收敛为 **TS**，可用 WebGL / Three.js，建模用 Blender。
   并指出核心痛点：
   > 国产模型（即使旗舰）做这个动画总有一种**卡顿感**。通过分析与 Claude 的源码/行为，发现核心区别在于：**Claude 会先在脑子里把这个动效写出来 → 写这个动效的注释和描述 → 筛选编排成一个脚本 → 根据脚本分配时长、画面元素、各类细节用哪些工具、怎么剪辑、配音、台词，甚至细到那个动效的函数要怎么衔接才连贯。**
   > 所以希望有**可视化的参数**，让模型能连贯地知道动画要怎么串起来、怎么快起来，并且**配套技能**。
5. **第五层需求**：要明白**参数究竟有多少**、怎么**交给执行器/编译器**执行。
6. **第六层需求**：**3D 模型制作和视频剪辑要用哪些工具**。
7. **第七层需求**：智能体进入框架/调用插件时，先**沉淀一份技术选型**，因为不同平台/方案会用不同渲染器、执行器。
8. **第八层需求**：要**对齐 Claude Opus 5.5 的质感**，需要**动画制作验收标准和制作门控**，避免不同模型"不知道也不理解做到什么样才算验收"，要给出**上下文背景**说明"什么样才算更好"，并**写进技能里**。
9. **第九层需求**：要一份**完整、自包含、零上下文可启动**的提示词 MD，不能丢内容。

### 2.2 需求本质抽象（三句话）

1. **要一个底座**（能改造的开源 3D 程序化动画框架）。
2. **要一层规划**（可视化参数 + 分镜 + 脚本，让 AI 有"脑内预演"的载体）。
3. **要一套标准**（门控与验收，让不同模型产出一致达标，消灭卡顿感）。

### 2.3 需求中的隐含约束（容易被忽略）

- 必须**AI 可读**：所有契约是 JSON/结构化文本，不是纯 GUI 状态。
- 必须**人可改**：可视化面板能改，且改动回写到同一份数据。
- 必须**确定性**：同输入同输出，否则无法迭代、无法定位卡顿。
- 必须**可扩展**：技能、参数、模式都能加，不能写死。
- 必须**轻量**：不引入重型 UI 框架，依赖尽量精简。
- 必须**长期维护**：不是一次性交付，MD 会持续增量更新。

---

## 3. 质感差距根因分析（五层拆解）

> 这是全框架的立论基础。**不同层的解法完全不同，混在一起做会哪里都修不好。**

### 3.1 顶级模型的工作方式（Claude 式）

可以把它的隐式流程还原成 7 步：

1. **脑内成形**：先在内部把整段动效"看到"，包括起势、过程、收势。
2. **写描述**：用自然语言把动效写下来（含意图、节奏、情绪）。
3. **编排脚本**：把描述整理成有先后、有时长的脚本（不是代码，是分镜级脚本）。
4. **分配时长**：每个镜头/动作分配时间预算，决定快慢。
5. **分配元素**：这段画面里出现什么、谁先谁后、谁主谁次。
6. **分配工具**：这个效果该用什么手段实现（几何、材质、相机、后期）。
7. **分配衔接**：**函数之间怎么接**——上一段结束状态如何成为下一段起始状态，怎么过渡才不跳。

**关键点在第 7 步**：大多数模型缺的不是"会不会写动画代码"，而是"**没有一张贯穿始终的合约**"，所以每段独立设计，拼起来必断。

### 3.2 卡顿感的五层拆解

| 层级 | 典型表现 | 根因 | 解法归属 |
|---|---|---|---|
| **L1 叙事节奏层** | 镜头忽长忽短；动作没做完就切；一口气说完没有呼吸留白；重点信息一闪而过 | 没有全局时长预算，逐段临时决定 | **规划层（节奏表 + 时长预算）** |
| **L2 动效衔接层** | 两个动作硬切；上一段结束值 ≠ 下一段起始值；姿态跳变；相机瞬移；旋转从 350° 跳到 10°（走了远路） | 技能之间没有衔接契约；边界不做连续性约束；不处理角度环绕 | **技能体系 + 衔接校验（Gate2/Gate3）** |
| **L3 元素进出层** | 元素凭空出现/消失；附属部件不同步跟随；所有部件同一时刻同一起伏（孪生动作 twinning）；没有预备动作 | 只设计主动作，漏了入场/出场/预备/跟随/次要动作 | **技能内置动画准则（§5）** |
| **L4 音画对齐层** | 台词说完了画面才开始动；动作卡在句子中间；音效和撞击不同步；字幕提前消失 | 音频锚点与动作时间轴没有对齐关系，各走各的时钟 | **时间轴 + audioCue 锚点绑定** |
| **L5 渲染执行层** | 预览掉帧；帧间隔不均；着色器编译卡顿；同一段代码两次渲染不一样 | 工程问题（时钟漂移、随机数、非确定性资源加载） | **渲染管线（离线渲染 + 确定性方案可规避）** |

### 3.3 三条结论（决定架构）

1. **连贯感由 L1–L4 决定，L5 只是工程兜底。** 只优化渲染器无法解决卡顿感。
2. **模型需要的不是更多工具，而是一张能读写、能可视化、能校验的"规划表"。**
3. **所以框架最大的创新不是渲染，而是在"意图"和"代码"之间插一层 DirectorPlan。**

### 3.4 为什么"直接写动画代码"必然卡顿

用一个最小例子说明：

```
需求：机械爪张开 → 停顿 → 闭合 → 眼睛眨一下 → 整体跳起落下
```

- **直接写代码的模型**：会分别写 4 段 tween，各自 `duration: 1`，各自 easing，串起来。
  - 结果：四段之间没有状态继承（爪子的张开角度在闭合段重新从 0 开始）；眼睛和跳跃同时起（twinning）；跳起没有下蹲预备；落下没有缓冲；整段耗时 4 秒但台词只有 2.5 秒（音画错位）。
- **有 Plan 的模型**：先写 `shots[{0-3.2s}] + skills[clawOpen(0.6s, anticipation 0.15) → hold(0.4) → clawClose(0.5, followThrough 0.3)] + audioCue[t=2.6 "看这里"]`，衔接校验自动发现 clawOpen.end=45° 与 clawClose.start=0° 不匹配 → 插入过渡或修正参数。
  - 结果：状态继承、时长受台词约束、预备跟随到位、音画对齐。

**这一层差异，就是"卡顿感"与"质感"的分界线。**

---

## 4. 目标质感的分级定义（0–10 分标尺）

> 作用：让所有模型对"什么样才算好"有同一个判断基准，避免"我觉得还行"的扯皮。

### 4.1 四级定义

**0–3 分｜不合格（打回重规划）**
- 存在多个 Gate 阻断项
- 动作孤立、硬切、参数跳变、节奏忽快忽慢
- 音画错位明显
- 校验器输出大量 `continuityErrors` 与 `blockList`

**4–5 分｜勉强可用（观感机械）**
- 能完整播放，无技术错误
- 但大量匀速运动、缺少预备与跟随、所有部件同步起伏
- 动作目的不清，节奏平淡
- 用户能看出"AI 做的"

**6–7 分｜合格（可交付）**
- 时序稳定，无跳变，基础缓动到位
- 音画对齐基本正确
- 但缺少设计感：节奏变化少、次要动作不足、转场理由薄弱、没有留白

**8–10 分｜目标质感（对标 Opus）**
七条同时成立：
1. **顶层 Plan 清晰**：时长分配匹配叙事密度、旁白语速、信息理解难度；每个镜头有存在的理由。
2. **契约衔接平滑**：技能串联满足 input/output 契约；跨镜头参数连续；过渡有设计意图。
3. **曲线有物理观感**：重量、惯性、弧线运动、预备（anticipation）、跟随重叠（follow-through）、挤压伸展使用得当。
4. **镜头有语言**：切换有理由（匹配剪辑、遮挡、淡入、推拉），不无意义频繁切镜；景别有变化。
5. **音画精准卡点**：audioCue 与动作、台词、音效对齐；字幕与语音同步。
6. **渲染确定**：同配置多次渲染完全一致；无闪烁、无破面、无黑帧。
7. **风格统一**：全片曲线语言、配色、材质、节奏策略一致；没有多余干扰动效；**放慢逐帧看，动作逻辑依然通顺**。

### 4.2 分项打分维度（供校验器量化）

| 维度 | 权重 | 主要检测手段 |
|---|---|---:|
| 节奏合理性（时长/留白/快慢变化） | 20% | Gate1 时长预算校验 + 相邻镜头时长比 |
| 衔接连续性（跨技能/跨镜头） | 25% | Gate2 契约匹配 + Gate3 边界差值 |
| 动作质量（预备/跟随/缓动/挤压伸展） | 20% | Gate2 技能参数校验 + 曲线插值检测 |
| 镜头语言 | 10% | Gate1 切换类型与理由字段 |
| 音画同步 | 15% | Gate1 audioCue 落点 + Gate4 抽帧比对 |
| 渲染与风格 | 10% | Gate4 确定性、破面、风格一致性 |

> 总分 = Σ(维度得分 × 权重)，保留一位小数；**< 6 阻断交付，6–7.9 可交付但需标注改进项，≥ 8 达标**。

---

## 5. 动画底层公理（12 条，机器可校验化）

> 迪士尼 12 原则的工程化改写。每条都要能落到**检测方法**与**修复动作**，否则就是空话。
> 这些公理**内置在技能里**，不依赖模型每次记得。

### 5.1 逐条展开

**① 挤压与伸展 Squash & Stretch**
- 含义：运动体现重量与材质弹性；撞击、跳跃、落地优先配套挤压伸展。
- 机器校验：跳跃/撞击类技能是否声明 `squashFactor`/`stretchFactor`；体积变化是否在合理区间（通常各轴乘积偏差 < 20%）。
- 反例：跳起时整体等比缩放（无挤压），落地无回弹。
- 修复：给 `jumpSquash` 技能补 `squashFactor: 0.85, stretchFactor: 1.12`。

**② 预期动作 Anticipation**
- 含义：快速动作前先反向蓄力（要伸爪先收、要跳先蹲、要冲先退）。
- 机器校验：技能 `anticipation > 0` 且 `anticipation / duration` 在 0.1–0.3 之间（视重量调整）。
- 反例：`duration: 0.3s` 的动作直接启动，无预备。
- 修复：拆出 `anticipation` 段，主动作时长相应延长。

**③ 姿态到位 Pose-to-Pose**
- 含义：先定关键姿态与时间点，再补中间；不让参数自由漂移。
- 机器校验：曲线关键帧是否有明确的极值点（拐点）；是否存在长段无关键帧的自由插值。
- 反例：一条曲线只有首尾两帧，中间靠自动插值，导致动作"糊"。

**④ 跟随与重叠 Follow-Through / Overlap**
- 含义：附属部件滞后主动作，惯性衰减；不同部件错峰，不"孪生同步"。
- 机器校验：同父级下多个子属性的关键帧时间戳是否完全相同（twinning 检测）；`followThrough > 0`。
- 反例：爪子和手臂同一帧启动、同一帧停止。
- 修复：附属部件加 2–5 帧延迟 + 更长衰减尾。

**⑤ 缓入缓出 Slow In / Slow Out**
- 含义：自然运动不匀速；除刻意机械风格外禁止线性。
- 机器校验：曲线切线在关键帧处是否为 0（或接近 0）；是否存在长段 `linear`。
- 反例：`easing: "linear"` 全长运动。
- 修复：改贝塞尔并给 in/out 切线；确有机械意图 → 必须写 `intentOverride`。

**⑥ 时序 Timing**
- 含义：重物体慢、轻物体快；讲解动画给观众阅读时间。
- 机器校验：技能 `minDuration` 是否满足；信息密集型镜头是否有 `hold`。
- 反例：3 个新概念挤在 2 秒内；一个 5kg 的物体 0.1 秒完成位移。

**⑦ 弧线运动 Arc**
- 含义：自然运动沿弧线，而非直线硬拐。
- 机器校验：位移曲线是否分轴独立（x/y/z 各有不同相位）；直线运动是否刻意。
- 反例：物体从 A 点直线拉到 B 点，无中间弧。

**⑧ 次要动作 Secondary Action**
- 含义：主动作之外的辅助小动作（眨眼、轻微晃动、附属飘动），丰富但不抢主视觉。
- 机器校验：是否存在振幅远小于主动作的辅助轨道（振幅比 < 0.2）。
- 反例：全片只有主动作，画面死板；或次要动作振幅过大抢戏。

**⑨ 留白 Hold**
- 含义：关键信息姿态停留足够帧数，让观众消化。
- 机器校验：关键极值点是否前后有 ≥ `hold` 时长的平坦段（一阶导数接近 0）。
- 反例：极值点一闪而过，观众看不清。

**⑩ 夸张与舞台布置 Staging / Exaggeration**
- 含义：服务表达的夸张；构图主次分明。
- 机器校验：夸张幅度是否有 `intentOverride` 或技能声明；主体是否在安全框内、是否被遮挡。
- 反例：无理由随机抖动；主体被 UI 挡住。

**⑪ 匹配剪辑 Match Cut**
- 含义：镜头切换保持运动方向、姿态、动量连续，降低跳脱感。
- 机器校验：`outTransition.type === "matchCut"` 时，A 镜头末帧与 B 镜头首帧的关键属性差值是否在阈值内。
- 反例：A 镜头物体向右运动，B 镜头突然向左。

**⑫ 风格统一 Unity**
- 含义：全片曲线语言、缓动体系、配色、材质一致。
- 机器校验：全片 `defaultEasing` 是否统一；配色是否来自同一 palette；是否有孤立风格的镜头。

### 5.2 公理的落地位置

| 公理 | 落在哪 |
|---|---|
| ①②④⑤⑦⑧⑨ | 技能内部实现（默认参数 + 内部曲线结构） |
| ③⑨ | 曲线数据结构（关键帧 + 切线） |
| ⑥⑩⑪⑫ | 规划层（Gate1）与转场层 |

### 5.3 允许破例的唯一通道

```json
{ "intentOverride": "刻意机械感：本段为机器人启动，使用线性运动表达生硬感" }
```
没有这个字段而违反公理 → 直接判不合格（Gate2/Gate3 阻断）。

---

# 第二部分 · 技术选型

## 6. 选型方法论：为什么选型必须先沉淀成文档

### 6.1 问题来源

用户明确指出：**"一开始先让智能体进入这个框架的时候，或者说调用这个插件的时候，先沉淀一份技术选型，因为可能不同的平台或者不同的方案会使用不同的渲染器、执行器。"**

这背后是三个真实风险：

1. **模型乱换组件**：智能体为了"完成当前任务"，会自作主张引入 Babylon、换成 AE、改用某个云服务，导致架构分裂。
2. **跨平台漂移**：浏览器、桌面、服务器三种环境下可用渲染器不同，没有统一约束就会各写一套。
3. **决策不可追溯**：三个月后没人记得"为什么当初选 Three 而不是 Babylon"，于是反复推翻重来。

### 6.2 解法：选型是配置契约，不是代码常量

- 选型写成 **JSON**（可被 AI 读取、可被面板编辑、可版本管理）。
- 三层结构：**【约束策略】（为什么、禁止什么）→【选定实现】（这次用谁）→【回退备选】（什么条件下换谁）**。
- 多模式并存：`web-primary` / `blender-render` / `bevy-native`，按项目切换。
- 切换有**强制流程**：读模式 → 读该模式约束 → 校验任务兼容性 → 冲突则抛报告询问。

### 6.3 判定一条选型是否合格的四问

1. 它解决的是**当前项目**的问题，还是"通用最佳实践"？（要前者）
2. 它的**许可证**是否允许我们改造与分发？
3. 它的**失败模式**是什么？出问题后回退路径是什么？
4. 它是**运行时依赖**还是**生产期工具**？（决定能否进产物）

---

## 7. 开源框架全景调研（A/B/C 三类 + 引擎 + 曲线编辑器）

> 这一节是选型的证据基础。**不要删减**——下游需要知道"有哪些备选、为什么不选"，否则会重复调研或误选。

### 7.1 分类框架

- **A 类：代码驱动程序化动画**（写代码描述图形与时序，非 AI 生成画面）
- **B 类：AI 视频生成框架**（文生视频、图生视频、运动生成）
- **C 类：编排 / 工作流框架**（把模型、渲染、剪辑串起来）
- **D 类：3D 引擎 / 建模内核**（可作渲染或资产生成底座）
- **E 类：曲线编辑器 / 动画值系统**（可作参数编辑层的直接依赖）

### 7.2 A 类：代码驱动程序化动画

#### A1. Manim（Manim Community Edition）
- **定位**：Python 数学/科普动画标杆。
- **特点**：`play`/`animate` 时序模型极适合教学；公式、几何、变换、坐标体系完善；社区版维护活跃，示例多；有 3D 场景能力（ThreeDScene）。
- **局限**：偏数学可视化，通用商业动效很重；渲染慢（尤其 3D）；原生模型加载与骨骼动画弱；矢量输出能力有限。
- **协议**：MIT。
- **可作底座吗**：可作"数学讲解方向"分支底座；不适合作为通用 3D 矢量 + 模型动画主底座。

#### A2. ManimGL（3b1b 原版）
- **特点**：更贴近 3b1b 视频风格，交互式开发体验好。
- **局限**：API 变动快、文档少、生态窄于社区版。

#### A3. ManimGX
- **定位**：Manim 的高性能重写——兼容 Manim API，底层 **Rust + wgpu**。
- **价值**：**这是一个"已经换好高性能渲染后端的 Manim 改造样本"**，如果你想走 Python 数学动画路线又要速度，可以从它起步。
- **注意**：部分分发带 GPL 约束，发布方式要看清。

#### A4. Remotion
- **定位**：React + TypeScript 写视频。
- **特点**：组件即镜头；逐帧确定性渲染；`useCurrentFrame` 时间模型干净；音频/字幕/批量生成强；数据驱动批量出片是强项；可直接嵌 Three.js 画布。
- **局限**：本质是"网页画面录帧"；复杂 3D 矢量几何非其重心；曲线编辑器要自己接。
- **协议**：核心 MIT + 企业版商业。
- **可作底座吗**：**可作视频编排层底座**（我们选它作为"输出层可选方案"）。

#### A5. Motion Canvas
- **定位**：TS + 生成器（generator/yield）式时序动画。
- **特点**：`yield*` 写时序非常直观；内置编辑器实时预览；原生对齐音频与旁白；讲解类动画体验极好。
- **局限**：主线开发放缓，社区有分叉；无独立参数曲线图表；生态小于 Remotion。
- **协议**：MIT。

#### A6. HyperFrames
- **定位**：HTML + CSS + GSAP 驱动的视频生成。
- **特点**：**对 Agent 极友好**——大模型很容易输出 HTML/CSS 动画；无头浏览器捕获 + FFmpeg 输出；确定性渲染。
- **局限**：较新，生态沉淀少；3D 需自行嵌 WebGL。
- **协议**：Apache 2.0。

#### A7. Revideo
- **定位**：Remotion 的同类替代。
- **特点**：TS 模板、预览、CLI 渲染；面向程序化视频自动化；轻量。
- **局限**：生态小于 Remotion。

#### A8. Monocurl
- **定位**：Rust 从零写的数学代码动画框架。
- **特点**：MIT；自带预览时间轴；**场景天然 3D**；架构现代、无历史包袱；理念与 Manim 接近但更干净。
- **局限**：生态极小；模型加载、骨骼动画弱。
- **价值**：**做"干净自研内核"的最佳参考架构**。

#### A9. cmotion
- **定位**：面向运动图形的静态类型语言 + 引擎。
- **特点**：内置 3D 场景、动画值、分层合成；设计目标是确定性离线渲染 + 实时预览；理念最贴合"代码转动画"。
- **局限**：非常小众，生态几乎没有；适合**参考设计**而非直接使用。

#### A10. Kinetickit
- **定位**：独立 2D/3D 动画模型。
- **特点**：自有场景与时间模型，**输出可以是 SVG 矢量、HTML 交互、光栅**——"一套动画描述，多端输出"的思路很有价值。
- **局限**：较新，生态小。

#### A11. EffectCraft
- **定位**：开源 Rust 桌面合成软件，对标 AE。
- **特点**：关键帧曲线、表达式脚本、3D 图层。
- **局限**：3D 模型/骨骼弱；不适合作为 3D 模型动画主干；适合**参考 UI 架构**（曲线面板、图层系统）。

#### A12. Matplotlib Animation / Pygame + FFmpeg
- **定位**：科研常用土办法。
- **特点**：Plotly/Matplotlib 逐帧导出，拼成视频；数据可视化动画够用。
- **局限**：不是框架，无时序抽象、无资产管线。
- **结论**：只适合作为"局部图表生成"工具。

#### A13. OpenSCAD / GeoGebra
- **定位**：参数化实体建模 / 数学几何。
- **特点**：代码驱动几何，适合机械零件、参数曲面、教学几何。
- **局限**：**不适合流畅时序动画**（无时间轴概念）。
- **结论**：只作**几何资产生成子模块**。

#### A14. onetake（feitangyuan/onetake，2026-11 开源，2.0 于 2026-12 发布，约 4.5k stars）
- **定位**：Claude Agent Skill——"用代码做任何视频"：单 HTML 组合物，所有画面值为时间的纯函数。
- **特点**：约 38 种测过速度曲线的运动库；真实快门运动模糊；共享混响的音效板；**oracle 连续性评分**（boundary carry vs replace，自动拒绝"幻灯片式"切换）；Python + Playwright + FFmpeg。
- **协议**：**PolyForm Noncommercial 1.0**（非商业免费，商用受限）——**禁止作为本框架底座或依赖**。
- **与本框架关系**：路线同族（纯函数 + 无头抓帧 + FFmpeg），但层级不同——它是"成品 skill"，没有 DirectorPlan 数据契约层、没有逐属性 F-Curve、没有技能衔接契约、不支持 glTF 骨骼。已吸收三点：① oracle 概念（与本框架 Gate4 同构）；② boundary carry 评分（补 M01 边界跳变检测的量化口径）；③ 实测速度曲线运动库（技能参数标定的参考方法）。

### 7.3 B 类：AI 视频生成框架（本框架不用，但要知道边界）

> 说明：这类是"模型生成像素"，与本框架"代码决定像素"路线不同。列出是为了让下游明确**不要混淆**，同时保留未来"AI 生成素材→人工/程序化精修"的接口可能性。

| 框架 | 特点 | 局限 / 备注 |
|---|---|---|
| **AnimateDiff** | 在 Stable Diffusion 生态上给静态图加运动；可复用海量 SD LoRA/Checkpoint；低显存友好；运动 LoRA 丰富 | 早期偏短片段；更适合"图动起来" |
| **CogVideoX**（THUDM） | DiT/扩散；提示词对齐强；T2V + I2V；支持视频延长；论文配套完善，科研友好 | 需较强算力 |
| **Open-Sora** | 完整可复现训练 + 推理管线；STDiT 时空分离注意力；开源训练数据；支持任意比例与较长片段 | 训练门槛高；科研向 |
| **Wan（万相 2.x）** | 画质与运动一致性强；I2V、轨迹控制（ATI）；ComfyUI 生态完善 | 后续新版可能不再完全开源 |
| **HunyuanVideo**（腾讯混元） | DiT；中文理解好；镜头运动控制强；8.3B 轻量版可跑消费级 GPU | 显存要求仍高 |
| **VideoCrafter** | 早期高质量开源扩散视频框架；T2V + I2V；强调保留原图结构做动画 | 代际较早，画质被超越 |
| **LTX-Video** | 推理速度极快，适合快速迭代；短视频/竖屏 | 长镜头与细节弱 |
| **Mochi 1** | 运动物理感突出，物体交互自然；写实动态 | 算力需求大 |
| **MiniMax H3** | 多模态统一输入（文本/参考图/音频）；支持带声音输出；长片段；ComfyUI 生态成熟 | 闭源倾向，开源程度需确认 |
| **FramePack** | 长视频续写：固定上下文窗口滚动生成，显著降显存 | 面向长镜头连续生成 |
| **LayerAnimate** | 分层可控动画（类似传统动画图层），二次元精细控制 | 专项用途 |
| **SCAIL** | 角色姿态、多人互动的角色一致性 | 影视级角色动画方向 |
| **ATI** | 轨迹驱动控制：手绘运动路径引导物体/相机 | 属"控制能力"而非完整框架 |

**与本框架的关系定位**：
- 短期：**不依赖**，本框架走确定性程序化路线。
- 中期可选：AI 生成**纹理、参考图、概念图、配音**，作为资产输入（不是画面最终来源）。
- 明确禁止：把"调用某个文生视频 API"当作框架核心出片路径。

### 7.4 C 类：编排 / 工作流

| 方案 | 特点 | 与本框架关系 |
|---|---|---|
| **ComfyUI** | 节点式工作流编排平台；可串 AnimateDiff/CogVideo/Wan/补帧/超分；本地部署最主流 | 不采用（面向 AI 生成），但可作"素材生成"外挂 |
| **FFmpeg** | 音视频编解码事实标准：拼接、混音、变速、字幕、补帧、格式转换 | **必选底层**，框架输出层直接封装 |
| **MoneyPrinterTurbo** | 一站式中文短视频自动化：主题→文案→TTS→字幕→画面→成片 | 参考其**流水线编排思路**，不采用其生成方式 |

### 7.5 D 类：3D 引擎 / 建模内核

| 引擎 | 特点 | 局限 | 协议 | 可作底座吗 |
|---|---|---|---|---|
| **Three.js** | WebGL/WebGPU；程序化几何（BufferGeometry/Curve3/Extrude/Parametric）；glTF 加载；骨骼与形变目标；插件生态最大；轻量、可控、易改造 | 不是视频框架：无时间轴、无音频、无帧锁定，需要自己搭 | MIT | ✅ **主选** |
| **Babylon.js** | 更完整的 3D 引擎：动画重定向、骨骼、物理、粒子、PBR、内置动画系统；文档完善 | 体量大、抽象层重；做极简矢量线条偏重 | Apache 2.0 | 备选（偏角色/复杂动画时） |
| **PixiJS（含 3D 扩展）** | 轻量高性能；场景图；支持 glTF/PBR；2D+3D 混合友好 | 3D 生态小于 Three | MIT | 备选（偏 2D 混合） |
| **Bevy** | Rust ECS + wgpu；glTF、骨骼、动画、时间系统成熟；高性能；跨平台；无浏览器依赖 | 是游戏引擎不是视频框架；音频/字幕/成片要自建；UI 编辑器要自研 | MIT/Apache | 备选（`bevy-native` 模式） |
| **Blender** | 最强开源 3D 内核：建模、骨骼、形变、曲线、雕刻、Eevee/Cycles 渲染、VSE、Grease Pencil 故事板、Python 全可编程 | 体量巨大；时序编排不如 Manim 干净；**GPL 传染**（分发修改后的 Blender 本体受限）；启动慢不适合实时预览 | GPL | 资产工具 ✅ / 渲染后端 ⚠️ / 内核 ❌ |

### 7.6 E 类：曲线编辑器 / 动画值系统

| 方案 | 特点 | 局限 | 协议 | 用法 |
|---|---|---|---|---|
| **Theatre.js** | 序列编辑器 + **Graph 曲线编辑器**；任意变量可绑成曲线；原生支持 Three.js；**可视化调曲线 ↔ 代码双向打通**；可导出/同步状态 | 定位是动画工具，不是渲染框架；离线帧输出、音频、成片需自补 | Apache 2.0（core） | ✅ **主选曲线层** |
| **Dollycurve** | Blender 风格 F-Curve 引擎移植到 TS；曲线编辑器组件；自动手柄、循环/噪声修改器；可绑 Three 相机 | 偏曲线数学 + 编辑器组件，不是完整应用 | MIT | ✅ **底层曲线数学参考/替代** |
| **GSAP** | 业界最成熟的 JS 补间引擎；时间轴、easing、stagger 强 | 不是编辑器；无可视化曲线面板 | 标准许可（部分插件商业） | 可作内部补间实现 |
| **anime.js / popmotion** | 轻量补间 | 无时间轴编排 | MIT | 边缘可选 |

### 7.7 调研结论（一句话版）

> **A 类给理念（Manim 的时序、Monocurl 的干净架构、Kinetickit 的多端输出、onetake 的 oracle），D 类给渲染（Three.js），E 类给参数编辑（Theatre.js），C 类给输出（FFmpeg）。**
> 没有任何现成框架同时满足"3D 矢量 + glTF 骨骼 + 曲线可视编辑 + 分镜规划 + 规划层契约 + 确定性离线渲染"，**必须组合并自研中间层**——这就是 Planframe Studio 的存在理由。

---

## 8. 候选方案对比与淘汰理由

> 目的：把"为什么不是 XX"写死，避免下游反复讨论。

### 8.1 三条候选路线（曾评估）

#### 路线 A：Three.js + Theatre.js + 自研时序 + FFmpeg（**最终选择**）
- 优势：模型/线条/曲面/参数几何全成熟；社区资源多；MIT；可渐进加自己的动画语法与矢量导出；浏览器预览开发效率高；Theatre.js 直接给到截图那种逐属性曲线。
- 代价：需要自建时间轴、分镜、离线渲染、音频、确定性保障。

#### 路线 B：ManimGX / Monocurl（数学向）
- 优势：时序语义成熟（`play`/过渡/相机变换），不用重新设计心智模型；适合几何、场、参数曲面。
- 代价：**骨骼模型动画弱**；无逐属性曲线编辑器；生态窄；走 Python/Rust 与"TS 主栈"冲突。

#### 路线 C：Bevy / Blender（重内核）
- Bevy：干净可控、性能强、脱离浏览器；但 UI、曲线编辑器、预览、音频、成片全要自建，工作量数倍。
- Blender：画质上限最高，但 GPL 约束 + 体量 + "代码优先"体验差，只适合做上层编排器，不适合改内核。

### 8.2 逐项淘汰理由

| 候选 | 淘汰/降级理由 |
|---|---|
| **Babylon.js 作主底座** | 功能更全但更重；动画系统抽象厚，做"极简矢量线条 + 精确曲线控制"反而绕；社区 3D 素材生态小于 Three。**降级为备选**（若项目转向角色动画为主）。 |
| **Blender 作内核** | GPL 传染风险；启动与渲染慢，不能做实时预览；Python 生态与 TS 主栈割裂；"代码优先"体验差。**降级为资产工具 + 可选渲染后端**。 |
| **游戏引擎直接当视频框架** | 游戏引擎重实时交互，视频动画重"可复现、时序精确、音频对齐、成片输出"。直接用会陷入：帧率不锁定、随机种子不可控、时间用 delta 而非绝对帧。 |
| **Manim 作主底座** | 数学向假设太强（场景=坐标系），模型动画与骨骼支持弱；Python 与 TS 主栈冲突。 |
| **Remotion 作唯一底座** | 它解决"输出成片"，不解决"3D 场景 + 曲线编辑 + 分镜契约"。**降级为可选输出层**。 |
| **Motion Canvas 作底座** | 主线开发放缓；无独立参数曲线；生成器模型对"可回写的数据驱动"不友好。 |
| **Unreal / Unity** | 闭源许可、体量、无法轻量嵌入、无法作为开源底座分发。 |
| **AE / Premiere 作核心** | 闭源、不可编程、不可确定性批量、许可成本。 |
| **ComfyUI 作核心** | 面向 AI 生成，不可确定性复现精细时序；节点图不适合表达"叙事节奏"。 |
| **自研渲染器（WebGPU 从零）** | 收益极低、风险极高；三年内都追不上 Three 的生态与稳定性。**明确否决**。 |

### 8.3 关键取舍记录（Architecture Decision Record 摘要）

- **ADR-01**：采用 Web 栈（Three.js）而非原生/引擎栈 → 换取开发速度、生态、可嵌入、跨平台预览。
  - 代价：离线渲染依赖无头浏览器，需专门解决确定性（见 §23）。
- **ADR-02**：曲线编辑复用 Theatre.js 而非自研 → 换取数月工作量与成熟交互。
  - 代价：需要做"编辑器 ↔ Plan JSON"的双向同步适配层。
- **ADR-03**：自研 DirectorPlan 层而不复用任何现有 Schema → 因为没有现成方案（这是本项目的核心创新点）。
- **ADR-04**：视频输出用 FFmpeg 而不用浏览器录制 → 换取确定性、可控码率、可混音、可字幕。
- **ADR-05**：Blender 只做资产不做内核 → 规避 GPL 传染与体量问题。
- **ADR-06**：矢量不作为唯一输出格式 → 3D 矢量本质是参数化几何，SVG 只是可选投影产物（见 §11.6）。

---

## 9. 最终选型决议（三模式 + 分层表）

### 9.1 三种运行模式

| 模式 | 定位 | 渲染 | 执行器 | 适用 |
|---|---|---|---|---|
| **`web-primary`**（默认） | Web 主栈，浏览器预览 + 无头离线渲染 | Three.js（WebGL，WebGPU 可用则自动升级） | 自定义时间求值器 | 绝大多数项目 |
| **`blender-render`** | 高画质离线备选 | Blender Eevee / Cycles | Plan → Blender Python 导出器 | 需要电影级光影/材质 |
| **`bevy-native`** | 独立桌面、脱浏览器、极致性能 | Bevy wgpu | Bevy 系统 + egui 曲线编辑器 | 长期自研产品化 |

### 9.2 `web-primary` 分层选型表（完整）

#### 渲染层
| 配置项 | 选定 | 约束 | 备选 | 禁止 |
|---|---|---|---|---|
| 主实时预览渲染器 | Three.js | 资产标准 glTF 2.0/GLB；支持 Curve3/ExtrudeGeometry/ParametricGeometry；骨骼 + shape target；统一右手坐标系 | Blender Eevee（离线）；Bevy wgpu（另一模式） | 私自换 Babylon/Pixi3D |
| 矢量几何管线 | Three 原生几何 + 自定义曲线求值器 | 3D 矢量优先参数化描述，可导出曲线 JSON | OpenSCAD 预生成资产 | 把 2D SVG 当唯一矢量来源 |
| 离线渲染 | Playwright 或 Puppeteer 无头抓帧 | 锁定画布、固定 DPR、关闭随机种子、禁用动画缓存；与预览画面一致 | Blender Python 导出；Bevy headless | 直接截屏交互页面 |
| 后处理 | Three.js EffectComposer | 描边/发光/景深/暗角统一配置 | 调色交 FFmpeg / Resolve | 在曲线层混入后处理逻辑 |

#### 动画与时间执行层
| 配置项 | 选定 | 约束 | 备选 | 禁止 |
|---|---|---|---|---|
| 曲线/时间轴编辑器 | Theatre.js（Graph Editor 改造） | 贝塞尔关键帧 + in/out 切线 + 循环/噪声修改器；可序列化 JSON；双向同步 | Dollycurve 作曲线数学底层 | 从零手写 F-Curve 求值器 |
| 动画执行器 | 自定义时间求值器 | 输入 Plan；给定 t 批量求值；先校验再赋值；**单主时钟** | 预编译优化开关 | 用散装 setTimeout / 各自 rAF |
| 技能系统 | 自定义 Skill 契约体系 | 每技能带 input/output 契约、paramSchema、minDuration、anticipation、followThrough | 注册式扩展 | 技能硬编码进渲染代码 |
| 分镜层 | 自研 Shot 管理器 | 统一在 `DirectorPlan.shots` | Blender 故事板仅作导出物 | 用剪辑软件做运行时分镜调度 |

#### 脚本 & DSL 层
| 配置项 | 选定 | 约束 | 备选 |
|---|---|---|---|
| 语言 | TypeScript | 内核/编辑器/CLI 全 TS；类型即契约 | 导出 DSL 文本给 AI 阅读 |
| AI 中间层 | DirectorPlan（JSON Schema） | 模型先输出 Plan；校验报错回灌迭代 | 导出 TS 脚本作为产物 |
| 脚本执行 | `@planframe/dsl` 运行时 | 与 Plan 双向同步；纯函数式求值 | — |

#### 资产流水线
| 配置项 | 选定 | 约束 | 备选 |
|---|---|---|---|
| 3D 格式 | glTF 2.0（GLB 优先） | 交付前过 gltf-transform + Validator | GLTF 文本便于调试 |
| 优化工具 | gltf-transform | 减面、Draco/Meshopt 压缩、材质合并、去冗余、骨骼修复 | MeshLab 手工修 |
| 音频 | wav（编辑）/ mp3（交付） | audioCue 写入 Plan | — |

#### 视频输出
| 配置项 | 选定 | 约束 | 备选 |
|---|---|---|---|
| 编码合成 | FFmpeg | 图片序列 + 音频 → MP4；H.264/HEVC；可控 CRF | — |
| 字幕 | SRT/ASS 轨道 | FFmpeg 烧录或外挂 | Whisper 生成时间轴 |
| 人工精修 | DaVinci Resolve | 交付后调色/混音 | Kdenlive / Shotcut |

### 9.3 版本与依赖约束（写进 package.json）

- Node ≥ 20，TypeScript ≥ 5.3，Vite ≥ 5
- three ≥ 0.16x（跟随稳定版，锁 minor）
- @theatre/core / @theatre/studio（锁版本，改造层单独包）
- playwright（离线渲染）、ffmpeg-static、fluent-ffmpeg
- gltf-transform/cli
- vitest（测试）
- **禁止引入**：重型 UI 框架（除非编辑器必需且可按需加载）、任何闭源云渲染 SDK

---

## 10. 选型配置契约

### 10.1 完整 JSON（`tech-stack-resolution.json`）

```json
{
  "schemaVersion": "1.0.0",
  "projectName": "Planframe Studio",
  "purpose": "代码驱动 3D 矢量 + glTF 模型动画框架；含 F-Curve 曲线编辑、分镜规划、AI DirectorPlan 规划层",
  "lastUpdated": "2026-12-05",
  "mode": "web-primary",
  "modes": {
    "web-primary": {
      "description": "Web 主栈：浏览器预览 + 无头离线渲染",
      "renderer": {
        "main": "threejs",
        "api": "webgl2",
        "allowWebGPU": true,
        "assetFormat": "glb",
        "offlineRenderer": "playwright",
        "fallbackRenderer": "blender",
        "coordinateSystem": "right-handed"
      },
      "animation": {
        "curveLib": "theatrejs",
        "curveMathLib": "dollycurve",
        "executor": "custom-t-evaluator",
        "executorMode": "interpreted",
        "enablePrecompile": false,
        "masterClock": "single",
        "planSchema": "director-plan-v1",
        "skillContract": "enabled"
      },
      "script": {
        "lang": "typescript",
        "dslPackage": "@planframe/dsl",
        "aiOutputPriority": ["directorPlan", "tsCode"]
      },
      "video": {
        "encoder": "ffmpeg",
        "container": "mp4",
        "videoCodec": "h264",
        "postEditTool": "davinci-resolve",
        "subtitleBurnIn": true
      },
      "assets": {
        "modelProcess": "gltf-transform",
        "modelValidate": "gltf-validator",
        "audioEdit": "wav",
        "audioDeliver": "mp3"
      }
    },
    "blender-render": {
      "description": "高画质离线：Plan 导出 Blender Python",
      "renderer": { "main": "blender-eevee", "optional": "blender-cycles", "assetFormat": "glb" },
      "animation": { "executor": "blender-python-exporter", "planSchema": "director-plan-v1" },
      "video": { "encoder": "ffmpeg", "container": "mp4" }
    },
    "bevy-native": {
      "description": "独立桌面：Rust + wgpu",
      "renderer": { "main": "bevy", "api": "wgpu", "assetFormat": "glb" },
      "animation": { "curveEditor": "egui", "executor": "bevy-system", "scriptLang": "rust-or-lua" },
      "video": { "encoder": "ffmpeg" }
    }
  },
  "rules": {
    "agentMustReadThisFirst": true,
    "forbidArbitraryBackendSwap": true,
    "requireChangeLogOnModeSwitch": true,
    "conflictMustReportBeforeProceed": true
  },
  "forbidden": [
    "babylon-as-primary",
    "blender-as-runtime-kernel",
    "fbx-in-runtime",
    "cloud-only-rendering",
    "setTimeout-based-animation-timeline"
  ]
}
```

### 10.2 字段语义（给 AI 读的说明）

| 字段 | 含义 | AI 该怎么用 |
|---|---|---|
| `mode` | 当前生效模式 | 决定后续读取哪个 `modes.*` 分支 |
| `renderer.assetFormat` | 唯一允许的模型格式 | 生成/引用资产时必须用 `glb`，不得用 fbx |
| `animation.masterClock` | 必须为 `single` | 所有动画只能有一个时间源 |
| `animation.enablePrecompile` | 是否开启预编译 | 默认 false；性能问题才开 |
| `script.aiOutputPriority` | 模型输出优先级 | 先输出 DirectorPlan，不要先输出代码 |
| `rules.forbidArbitraryBackendSwap` | 禁止私自换后端 | 任务要求冲突时**先报告**，不执行 |
| `forbidden[]` | 硬性禁止清单 | 命中即拒绝执行并说明原因 |

### 10.3 模式切换流程（强制）

```
1. 读 mode
2. 读 modes[mode] 全部约束
3. 校验：本次任务所需能力是否在该模式约束内
   ├─ 兼容 → 继续
   └─ 不兼容 → 输出冲突报告（见 10.4），询问确认；不得自行切换
4. 确认切换后：
   a. 修改 mode 字段
   b. 在 CHANGELOG 追加：时间、原因、影响范围、回退方案
   c. 校验资产与脚本是否需迁移（格式/API 差异）
   d. 重跑一遍最小 Demo 验证
```

### 10.4 冲突报告格式

```json
{
  "type": "stackConflict",
  "currentMode": "web-primary",
  "requestedCapability": "电影级次表面散射材质",
  "conflictReason": "WebGL 2 的 PBR 无法达到 Cycles 级别的 SSS 表现",
  "options": [
    {"id": "A", "desc": "保持 web-primary，降低材质要求", "cost": "画质损失"},
    {"id": "B", "desc": "切换 blender-render 模式，仅渲染阶段使用", "cost": "渲染时间 + 无法实时预览"},
    {"id": "C", "desc": "双轨：预览用 web，成片用 blender", "cost": "需维护两套材质映射"}
  ],
  "recommendation": "B",
  "requiresUserConfirm": true
}
```

---

# 第三部分 · 数据契约

## 11. 参数体系：到底有多少参数

### 11.1 先破除一个误解

**框架不穷举所有动画参数组合。**
参数不是枚举常量，而是**按需实例化的数据**。框架只定义"参数如何描述、如何校验、如何求值"，不预定义"爪子应该有多少参数"。

- ✅ 框架定义：`targetPath` 格式、关键帧结构、修改器类型、技能契约字段
- ❌ 框架不定义：`clawWave.amplitude` 的具体数值集合

### 11.2 三层结构总览

```
全局参数（约 18 个，固定）
  └─ 镜头 Shot（每镜头约 18 个固定 + 变长数组）
       └─ 轨道 Curve（每轨道约 8 个元字段 + 变长关键帧）
       └─ 技能实例 SkillInstance（按技能 Schema 决定，动态）
```

### 11.3 第一层：全局参数（固定，全片共用，约 18 个）

| 分类 | 参数 | 类型 | 说明 |
|---|---|---|---|
| 渲染基础 | `fps` | number | 帧率，默认 30 |
| | `width` / `height` | number | 分辨率 |
| | `startTime` / `endTime` | number | 全片时间范围（秒） |
| | `bgColor` | string | 背景色 |
| | `sampleMode` | enum | 抗锯齿/采样模式 |
| 音频全局 | `audio.file` | string | 主音频路径 |
| | `audio.volume` | number | 全局音量 |
| | `audio.offset` | number | 音频相对时间轴偏移 |
| | `audio.bpm` | number | 节拍参考（用于卡点） |
| 节奏策略 | `pacePolicy.speedMultiplier` | number | 全局速度倍率 |
| | `pacePolicy.defaultEasing` | string | 默认缓动 |
| | `pacePolicy.defaultTransition` | number | 默认转场时长 |
| | `pacePolicy.continuityThreshold` | number | 连续性阈值（见 Gate3） |
| 元信息 | `meta.title` / `meta.notes` / `meta.author` | string | 项目元数据 |

### 11.4 第二层：镜头 Shot 参数（每镜头固定约 18 + 变长）

| 分类 | 参数 | 类型 | 说明 |
|---|---|---|---|
| 时间边界 | `tStart` / `tEnd` / `duration` | number | duration 应 = tEnd - tStart |
| 相机 | `camera.cameraId` | string | 引用相机资产 |
| | `camera.override.position` | vec3 | 覆盖位置 |
| | `camera.override.target` | vec3 | 看向点 |
| | `camera.override.fov` | number | 视场角 |
| 镜头策略 | `pace` | enum slow/normal/fast | 节奏标记 |
| | `hold` | number | 镜头内关键姿态停留时长 |
| | `motionBlur` | boolean | 运动模糊 |
| 转场 | `inTransition.type` | enum | hardCut/maskTransition/fade/matchCut |
| | `inTransition.duration` | number | |
| | `inTransition.params` | object | 转场自定义参数 |
| | `outTransition.*` | 同上 | |
| 资产清单 | `activeElements` | string[] | 本镜头激活元素 |
| | `deactiveElements` | string[] | 本镜头停用元素 |
| 音频锚点 | `audioCues[]` | array（**变长**） | 每项见下 |
| | `storyboardNote` | string | 分镜备注 |
| | `intentOverride` | string | 破例说明（可空） |

**audioCue 单项结构**：
```json
{ "t": 2.6, "text": "看这里", "bindAction": "clawWave-1", "offset": 0, "type": "dialogue|sfx|beat" }
```

### 11.5 第三层：轨道 Curve 与技能 Skill（动态，真正"膨胀"的地方）

#### 轨道元字段（约 8 个固定 + 变长关键帧）
```json
{
  "trackId": "claw.angle",
  "targetPath": "model.claw.rotation.z",
  "enabled": true,
  "keyframes": [
    { "t": 0.5, "value": 0, "inTangent": [0, 0], "outTangent": [0.2, 0] }
  ],
  "postProcess": { "loop": "none", "noise": null, "offset": 0 },
  "defaultEasing": "bezier",
  "valueRange": [-180, 180],
  "unit": "deg"
}
```

#### 技能参数（由技能 Schema 决定）
示例（首批技能）：
| 技能 | 自带参数 | minDuration |
|---|---|---:|
| `clawWave` | amplitude, frequency, offset, holdTime | 0.8s |
| `eyeBlink` | blinkSpeed, minScale, times | 0.25s |
| `jumpSquash` | jumpHeight, squashFactor, stretchFactor, anticipation, followThrough | 1.0s |
| `lineGrow` | length, curveSegments, stagger | 0.6s |
| `surfaceUnfold` | unfoldAxis, angle, stagger | 1.2s |
| `partAssemble` | parts[], order, perPartDuration | 按部件数 |
| `cameraOrbit` | radius, height, revolutions, easing | 1.5s |
| `matchCut` | fromShot, toShot, matchedAttrs[] | 0.2s |
| `subtitleIn` | text, charStagger, exitMode | 0.3s |
| `morphTargetSwitch` | fromTarget, toTarget, weightCurve | 0.5s |

### 11.6 数量估算（给下游一个心理预期）

**示例项目**：10 个镜头、30 条参数轨道、25 个技能实例、平均每条轨道 6 个关键帧。

| 项 | 数量 |
|---|---:|
| 全局参数 | ~18 |
| 镜头元参数 | 10 × 18 = 180 |
| audioCue 条目 | 约 40 |
| 轨道元字段 | 30 × 8 = 240 |
| 关键帧 | 30 × 6 = 180 个关键帧对象（每个含 4 个数值） |
| 技能实例参数 | 25 × 平均 4 = 100 |
| **合计字段量级** | **约 600–800 个字段 + 180 个关键帧** |

**一个 3 分钟科普动画的 Plan JSON 文件大小约 200–600 KB。** 完全可被模型一次读取、被 Git 版本管理、被面板加载。

### 11.7 "矢量"的边界澄清（重要）

- 本框架说的 **3D 矢量 = 参数化几何**（曲线、曲面、程序化网格），不是 SVG。
- 可以按需把 3D 投影回 2D 并导出 SVG（用于印刷、教学图），但**这不是默认输出**。
- 不要为了"矢量"而放弃 3D 深度、光照、材质——那是本框架的核心价值。

### 11.8 参数的三条设计约束

1. **可序列化**：所有参数必须是纯数据（无函数、无引用），才能存 JSON、被 AI 读写、被 Git diff。
2. **可校验**：每个参数有类型、值域、单位；错误能被定位到具体字段。
3. **可回写**：面板改参数 → 写回 Plan → 与脚本同步，不能只有 UI 状态。

---

## 12. DirectorPlan 完整结构与字段级说明

### 12.1 顶层结构

```jsonc
{
  "schemaVersion": "director-plan-v1",
  "global": { /* 见 12.2 */ },
  "cameras": [ /* 见 12.3 */ ],
  "assets": { /* 见 12.4 */ },
  "shots": [ /* 见 12.5 */ ],
  "curves": [ /* 见 12.6 */ ],
  "skillInstances": [ /* 见 12.7 */ ],
  "transitions": [ /* 见 12.8 */ ],
  "subtitles": [ /* 见 12.9 */ ],
  "meta": { "generatedBy": "agent", "reviewedBy": "human", "planVersion": 3 }
}
```

### 12.2 `global`

```jsonc
"global": {
  "fps": 30,
  "width": 1920,
  "height": 1080,
  "startTime": 0,
  "endTime": 30,
  "bgColor": "#0b0b0f",
  "sampleMode": "msaa4",
  "audio": { "file": "assets/audio/voice.wav", "volume": 1.0, "offset": 0, "bpm": 120 },
  "pacePolicy": {
    "speedMultiplier": 1.0,
    "defaultEasing": "cubicInOut",
    "defaultTransition": 0.4,
    "continuityThreshold": 10
  },
  "meta": { "title": "机械爪演示", "notes": "", "author": "" }
}
```

**字段约束**：
- `fps` ∈ [12, 120]，默认 30；交付常用 30 或 60
- `endTime` > `startTime`
- `continuityThreshold`：同一属性跨镜头允许的最大差值（单位随属性），默认 10

### 12.3 `cameras`

```jsonc
"cameras": [
  {
    "id": "main",
    "type": "perspective",
    "position": [0, 2, 6],
    "target": [0, 0.5, 0],
    "fov": 50,
    "near": 0.1,
    "far": 200
  },
  {
    "id": "closeup-claw",
    "type": "perspective",
    "position": [1.2, 1.0, 2.0],
    "target": [0, 0.6, 0],
    "fov": 35
  }
]
```

### 12.4 `assets`

```jsonc
"assets": {
  "models": [
    { "id": "robot-arm", "src": "assets/models/robot-arm.glb", "preload": true }
  ],
  "textures": [],
  "audio": [
    { "id": "voice", "src": "assets/audio/voice.wav" },
    { "id": "sfx-clank", "src": "assets/audio/clank.wav" }
  ],
  "fonts": [
    { "id": "title", "src": "assets/fonts/SourceHanSans.otf" }
  ]
}
```

**约束**：所有 `src` 必须是项目内相对路径；模型必须是 `.glb`；字体必须预加载（否则离线渲染会出现字体回退抖动，见 §23）。

### 12.5 `shots`

```jsonc
"shots": [
  {
    "id": "shot-01",
    "tStart": 0,
    "tEnd": 3.2,
    "duration": 3.2,
    "camera": { "cameraId": "closeup-claw" },
    "pace": "normal",
    "hold": 0.4,
    "motionBlur": false,
    "inTransition": { "type": "fade", "duration": 0.3, "params": { "color": "#000" } },
    "outTransition": { "type": "matchCut", "duration": 0.3, "params": {} },
    "activeElements": ["model.robot-arm", "model.robot-arm.claw"],
    "deactiveElements": ["ui.title"],
    "audioCues": [
      { "t": 0.6, "text": "机械爪", "bindAction": "clawWave-1", "offset": 0, "type": "dialogue" },
      { "t": 2.9, "text": "", "bindAction": "clawClose-1", "offset": 0, "type": "sfx" }
    ],
    "storyboardNote": "机械爪特写，展示张开角度变化，配合旁白'机械爪'",
    "intentOverride": ""
  }
]
```

### 12.6 `curves`

```jsonc
"curves": [
  {
    "trackId": "claw.angle",
    "targetPath": "model.robot-arm.claw.rotation.z",
    "enabled": true,
    "unit": "deg",
    "valueRange": [0, 90],
    "keyframes": [
      { "t": 0.0, "value": 0,  "inTangent": [0, 0],   "outTangent": [0.15, 0] },
      { "t": 0.6, "value": 45, "inTangent": [-0.1, 0], "outTangent": [0.05, 0] },
      { "t": 1.0, "value": 45, "inTangent": [0, 0],   "outTangent": [0, 0] },
      { "t": 1.6, "value": 0,  "inTangent": [-0.15, 0], "outTangent": [0, 0] }
    ],
    "postProcess": { "loop": "none", "noise": null, "offset": 0 },
    "defaultEasing": "cubicInOut",
    "ownerSkill": "clawWave-1"
  }
]
```

**关键帧语义**：
- `inTangent` / `outTangent`：`[dx, dy]` 形式的贝塞尔手柄；`dy=0` 表示水平（缓入缓出）。
- `postProcess.loop` ∈ `none | loop | pingpong`
- `postProcess.noise`：`{ "amplitude": 2, "frequency": 0.5 }` 用于轻微抖动/呼吸感
- `ownerSkill`：由技能生成时记录，便于"改技能参数 → 重生成曲线"

### 12.7 `skillInstances`

```jsonc
"skillInstances": [
  {
    "id": "clawWave-1",
    "skillId": "clawWave",
    "span": { "tStart": 0.0, "tEnd": 1.6 },
    "params": { "amplitude": 45, "frequency": 1, "offset": 0, "holdTime": 0.4 },
    "inputContract": { "startValue": 0, "tolerance": 5 },
    "outputContract": { "endValue": 0, "tolerance": 5 },
    "minDuration": 0.8,
    "anticipation": 0.15,
    "followThrough": 0.3,
    "easing": "cubicInOut",
    "affectsTracks": ["claw.angle"],
    "intentOverride": ""
  }
]
```

### 12.8 `transitions`

```jsonc
"transitions": [
  {
    "fromShot": "shot-01",
    "toShot": "shot-02",
    "type": "matchCut",
    "tStart": 3.2,
    "duration": 0.3,
    "matchedAttrs": ["claw.angle", "camera.position"],
    "params": { "tolerance": 8 }
  }
]
```

**转场类型语义**：
| 类型 | 实现 | 适用 |
|---|---|---|
| `hardCut` | 直接切换 | 强节奏、动作连贯时 |
| `fade` | 黑场/白场过渡 | 时间/空间跳跃 |
| `maskTransition` | 元素遮挡（如物体划过画面） | 平滑、有机 |
| `matchCut` | 姿态/位置/运动方向匹配后切换 | 最高级、最连贯 |
| `morph` | 形变过渡 | 形态相关元素 |

### 12.9 `subtitles`

```jsonc
"subtitles": [
  { "tStart": 0.6, "tEnd": 1.4, "text": "机械爪", "style": "title", "position": "bottom-safe" }
]
```

### 12.10 Plan 的完整性校验清单（Gate1 的输入检查）

- [ ] `global.endTime` 覆盖所有 shots 与 audioCues
- [ ] 所有 `targetPath` 能解析到实际对象（或在 bindings 白名单内）
- [ ] 所有 `cameraId` 在 `cameras[]` 中存在
- [ ] 所有 `assets.src` 文件存在
- [ ] 所有 `skillId` 在 `skill-registry.json` 中注册
- [ ] 所有 `audioCues[].bindAction` 指向存在的 skillInstance
- [ ] `shots` 时间不重叠、不空洞（除刻意留白，需 storyboardNote 说明）
- [ ] 每镜头 `duration === tEnd - tStart`
- [ ] 每条曲线属于至少一个 skillInstance 或标记为 `manual`

---

## 13. 技能契约 Skill Spec

### 13.1 技能是什么

技能是**带契约的原子动画单元**。它不是"一段动画代码"，而是：
> 一个可声明的能力：**我要求什么样的起始状态，我产出什么样的结束状态，我最少需要多长时间，我内部如何安排预备与跟随。**

两个技能串联时，框架**先比对契约**：
- 匹配 → 直接接
- 不匹配但在容差内 → 自动补过渡
- 不匹配且超容差 → **阻断**，要求模型/人修复（这是治卡顿的核心机制）

### 13.2 技能注册表结构（`skill-registry.json`）

```jsonc
{
  "schemaVersion": "1.0.0",
  "skills": [
    {
      "skillId": "clawWave",
      "version": "1.0.0",
      "category": "model|vector|camera|transition|text|audio",
      "description": "机械爪开合摆动：先张开、停留、闭合，带预备与跟随",
      "paramSchema": {
        "type": "object",
        "required": ["amplitude", "frequency"],
        "properties": {
          "amplitude":   { "type": "number", "min": 0, "max": 180, "unit": "deg" },
          "frequency":   { "type": "number", "min": 0.1, "max": 10 },
          "offset":      { "type": "number", "default": 0 },
          "holdTime":    { "type": "number", "min": 0, "max": 3, "default": 0.3 }
        }
      },
      "inputContract":  { "attrs": ["claw.angle"], "range": [0, 0], "tolerance": 5 },
      "outputContract": { "attrs": ["claw.angle"], "range": [0, 0], "tolerance": 5 },
      "minDuration": 0.8,
      "defaultAnticipation": 0.15,
      "defaultFollowThrough": 0.30,
      "defaultEasing": "cubicInOut",
      "producesTracks": [
        { "trackIdTemplate": "{skillId}.angle", "targetPathHint": "*.claw.rotation.z" }
      ],
      "principles": ["anticipation", "followThrough", "slowInOut", "hold"],
      "guards": {
        "requiresAnticipation": true,
        "requiresFollowThrough": true,
        "allowLinear": false
      }
    }
  ]
}
```

### 13.3 字段语义

| 字段 | 作用 | 校验时机 |
|---|---|---|
| `paramSchema` | 参数类型/值域/默认值 | Gate2 |
| `inputContract` | 必须满足的起始姿态 | Gate2 + 实例化前 |
| `outputContract` | 承诺的结束姿态 | Gate2 + 下一步衔接前 |
| `minDuration` | 最小时长 | Gate2 |
| `defaultAnticipation` / `defaultFollowThrough` | 默认预备/跟随时长 | 实例化时写入 |
| `producesTracks` | 该技能会生成哪些轨道 | Gate3 |
| `principles[]` | 该技能遵守的公理 | 文档 + 检测 |
| `guards` | 硬性约束（如必须带预备） | Gate2 |

### 13.4 衔接匹配算法（Gate2 核心）

```ts
function canChain(a: SkillInstance, b: SkillInstance): ChainResult {
  const aOut = a.outputContract;
  const bIn  = b.inputContract;

  // 1. 属性集交集
  const common = intersect(aOut.attrs, bIn.attrs);
  if (common.length === 0) return { ok: true, mode: "disjoint" }; // 无关联，各自独立

  // 2. 对每个共同属性比较区间
  const issues = [];
  for (const attr of common) {
    const outVal = aOut.range;
    const inVal  = bIn.range;
    const gap = distanceBetweenRanges(outVal, inVal);
    const tol = Math.min(aOut.tolerance ?? 0, bIn.tolerance ?? 0);
    if (gap > tol) issues.push({ attr, gap, tol });
  }

  if (issues.length === 0) return { ok: true, mode: "exact" };

  // 3. 超容差：尝试自动补过渡
  const transitionDuration = estimateTransitionDuration(issues);
  if (transitionDuration <= MAX_AUTO_TRANSITION) {
    return { ok: true, mode: "autoBridge", duration: transitionDuration, issues };
  }

  // 4. 无法自动修复 → 阻断
  return { ok: false, mode: "blocked", issues, suggestion: "调整参数或插入显式过渡技能" };
```

**`distanceBetweenRanges` 要处理角度环绕**：`|350 - 10| = 340` 是错的，应取 `min(340, 20) = 20`。这是"旋转跳变"的常见根因。

### 13.5 首批技能清单（详细规格）

#### `clawWave`（模型类·摆动）
| 项 | 值 |
|---|---|
| 参数 | amplitude(0–180deg), frequency(0.1–10), offset, holdTime(0–3s) |
| 输入契约 | claw.angle ≈ 0（±5） |
| 输出契约 | claw.angle ≈ 0（±5） |
| minDuration | 0.8s |
| 内部结构 | anticipation(0.15) → open(0.25) → hold(0.3) → close(0.25) → followThrough(0.3) |
| 生成轨道 | `{skillId}.angle`、可选 `{skillId}.tipWobble`（次要动作） |

#### `eyeBlink`（模型类·微动作）
| 项 | 值 |
|---|---|
| 参数 | blinkSpeed, minScale(0.05–0.5), times(1–5) |
| minDuration | 0.25s |
| 内部结构 | 快速闭合(0.08) → 停顿(0.04) → 缓慢睁开(0.13) |
| 备注 | 常用于次要动作，不能抢主视觉 |

#### `jumpSquash`（模型类·位移+形变）
| 项 | 值 |
|---|---|
| 参数 | jumpHeight, squashFactor(0.7–1.0), stretchFactor(1.0–1.4), anticipation, followThrough |
| minDuration | 1.0s |
| 内部结构 | 下蹲预备(0.2) → 起跳（stretch） → 空中 → 落地（squash） → 回弹衰减(0.3) |
| 注意 | 必须分轴：y 位移 + 各轴缩放曲线相位不同 |

#### `lineGrow`（矢量类·线条生长）
| 项 | 值 |
|---|---|
| 参数 | length(0–1), curveSegments, stagger |
| minDuration | 0.6s |
| 实现 | BufferGeometry 逐点 reveal + TubeGeometry 半径渐变 |

#### `surfaceUnfold`（矢量类·曲面展开）
| 项 | 值 |
|---|---|
| 参数 | unfoldAxis, angle(0–180), stagger |
| minDuration | 1.2s |
| 实现 | 顶点着色器或逐帧修改顶点位置 |

#### `partAssemble`（模型类·装配）
| 项 | 值 |
|---|---|
| 参数 | parts[]（id+目标位姿）, order[], perPartDuration |
| minDuration | parts.length × 0.4s |
| 实现 | 按 order 逐个从起始位姿补间到目标位姿，带 stagger 与错峰 |

#### `cameraOrbit`（相机类）
| 项 | 值 |
|---|---|
| 参数 | radius, height, revolutions, easing |
| minDuration | 1.5s |
| 注意 | 相机运动要慢于主体动作，避免抢夺注意力 |

#### `matchCut`（转场类）
| 项 | 值 |
|---|---|
| 参数 | fromShot, toShot, matchedAttrs[], tolerance |
| minDuration | 0.2s |
| 校验 | 匹配属性差值必须在 tolerance 内 |

#### `subtitleIn`（文字类）
| 项 | 值 |
|---|---|
| 参数 | text, charStagger, exitMode |
| minDuration | 0.3s |
| 约束 | 必须在安全框内；与音频锚点对齐 |

#### `morphTargetSwitch`（模型类·形变）
| 项 | 值 |
|---|---|
| 参数 | fromTarget, toTarget, weightCurve |
| minDuration | 0.5s |
| 实现 | glTF morphTargetInfluences 权重曲线 |

### 13.6 技能开发规范（新增技能必须满足）

1. 必须有 `paramSchema` 且所有参数有值域
2. 必须声明 `inputContract` / `outputContract`
3. 必须声明 `minDuration`，且内部结构时长之和 ≤ `duration`
4. 涉及快速动作的必须支持 `anticipation`；涉及停止的必须支持 `followThrough`
5. 必须说明会 `producesTracks` 哪些轨道（便于 Gate3 检查）
6. 必须列出遵守的 `principles[]`
7. 必须提供至少 1 个可运行示例（放 `demos/skills/`）
8. 不得在技能内直接操作全局状态；只通过返回值/轨道影响场景

---

## 14. 曲线数据契约（F-Curve）

### 14.1 为什么用 F-Curve 而不是简单 tween

- **逐属性独立**：`claw.angle`、`eye.scale`、`jump.offset` 各一条曲线，互不干扰——这正是参考截图的样子。
- **可精确控制**：贝塞尔切线决定加速/减速，能表达重量感。
- **可校验**：能检测匀速段、跳变、过密关键帧。
- **可双向编辑**：面板拖动 ↔ JSON 数据 ↔ 脚本。

### 14.2 数据结构

```ts
type Keyframe = {
  t: number;                 // 时间（秒，绝对时间轴）
  value: number;             // 值
  inTangent: [number, number];   // 进入手柄 [dx, dy]
  outTangent: [number, number];  // 离开手柄 [dx, dy]
  easing?: EasingName;       // 可选覆盖
};

type Curve = {
  trackId: string;
  targetPath: string;
  enabled: boolean;
  unit?: string;
  valueRange?: [number, number];
  keyframes: Keyframe[];
  postProcess: {
    loop: "none" | "loop" | "pingpong";
    noise: null | { amplitude: number; frequency: number };
    offset: number;
  };
  defaultEasing: EasingName;
  ownerSkill?: string;
};
```

### 14.3 求值算法

```
value(t):
  1. 若 postProcess.loop 为 loop/pingpong，先把 t 折叠到 [t0, tn] 区间
  2. 若 t 在首帧之前 → 返回首帧值（或按 extrapolate 规则）
  3. 若 t 在末帧之后 → 返回末帧值
  4. 找到 t 所在区间 [k_i, k_{i+1}]
  5. 用三次贝塞尔求值（P0=k_i.value, P3=k_{i+1}.value，手柄由切线算出）
  6. 若 postProcess.noise 非空 → 叠加 noise(t)（带缓动包络，避免生硬）
  7. 加 postProcess.offset
  8. clamp 到 valueRange
```

### 14.4 关键帧的编辑规则（面板行为）

| 操作 | 行为 |
|---|---|
| 拖动关键帧 | 改 t / value；t 不能越过相邻关键帧（除非按住 Alt 允许交换） |
| 拖动手柄 | 改 in/outTangent；默认镜像（按住 Alt 断开） |
| 框选 | 多选批量移动/缩放/删除 |
| 吸附 | 默认吸附到帧网格（1/fps）；按住 Alt 自由 |
| 时间吸附到音频 | 拖到 audioCue 附近自动吸附（阈值 0.05s） |
| 复制粘贴 | 跨轨道复制关键帧（值需按 valueRange 归一化） |
| 曲线简化 | 一键移除冗余关键帧（Ramer–Douglas–Peucker） |

### 14.5 序列化约定

- 时间一律用**秒**（浮点），不用帧号（避免不同 fps 迁移成本）
- 关键帧按 `t` 升序存储
- 空曲线（0 或 1 个关键帧）允许存在，但在 Gate3 告警
- 所有曲线必须有唯一 `trackId`；`targetPath` 可重复（多曲线驱动同一对象不同分量）

---

## 15. 分镜数据结构

### 15.1 分镜的双重身份

分镜既是**叙事单元**（导演视角：这个镜头讲什么），又是**时间单元**（执行视角：占多少秒、谁在哪出现）。所以 Shot 结构要同时承载：

- 叙事字段：`storyboardNote`、`purpose`
- 时间字段：`tStart` / `tEnd` / `duration` / `hold`
- 空间字段：`camera`
- 内容字段：`activeElements` / `deactiveElements`
- 声音字段：`audioCues`
- 边界字段：`inTransition` / `outTransition`

### 15.2 分镜规划的正确做法（给模型的指引）

1. **先定总时长**：由旁白/文案语速决定（中文约 4–5 字/秒，讲解类 3–4 字/秒）。
2. **再分信息块**：一段话 = 一个镜头或一组镜头；一个新概念 = 至少 1 个镜头。
3. **每个镜头问三件事**：观众要看什么？看多久够？看完怎么接到下一段？
4. **留白优先**：宁可少讲一个点，也不要塞满。`hold` 是节奏的呼吸。
5. **镜头切换要有理由**：景别变化 / 主体变化 / 时间跳跃 / 情绪变化。没有理由就不切。
6. **音画对齐**：audioCue 的 `t` 必须落在镜头区间内，`bindAction` 指向具体技能。

### 15.3 节奏模板（可按项目覆盖）

| 内容类型 | 平均镜头时长 | hold 比例 | 备注 |
|---|---:|---:|---|
| 概念讲解 | 4–6s | 30% | 留时间读字幕 |
| 产品展示 | 2–3s | 20% | 快节奏、多角度 |
| 数据可视化 | 5–8s | 40% | 让观众看清趋势 |
| 角色动画 | 1–2s | 15% | 动作驱动 |
| 片头/片尾 | 2–4s | 25% | 品牌感 |

---

# 第四部分 · 质量门控

## 16. 四层串行门控（逐条展开）

> **铁律**：门控串行，不通过**禁止**进入下一阶段。模型必须优先修改上游（Plan/节奏/技能），而不是在下游（曲线）掩盖问题。

### Gate 1｜导演规划门控（Plan 阶段）

**目的**：保证有全局叙事节奏预算，而不是零散动作拼接。

| # | 检查项 | 验收标准 | 失败（Block）条件 | 修复方向 |
|---|---|---|---|---|
| 1.1 | 时间预算 | 每 Shot 时长有理由，匹配旁白字数/语速；关键信息预留 hold | 台词没读完镜头结束；关键姿态停留 < 0.2s | 延长镜头或拆镜头 |
| 1.2 | 总时长 | `global.endTime` 覆盖所有内容，末尾留 0.3–0.5s 收尾 | 结尾硬切黑屏 | 加尾镜头或延后 endTime |
| 1.3 | 镜头序列 | 顺序服务叙事；无时间重叠/空洞 | 相邻镜头时间重叠；中间出现无法解释的空档 | 重排或补镜头 |
| 1.4 | 切换类型 | 每次切换标明类型（hardCut/fade/mask/matchCut/morph） | 缺失类型字段 | 补字段 |
| 1.5 | 切换理由 | `storyboardNote` 说明为什么切（景别/主体/时间/情绪） | 连续 3 次以上无理由切镜 | 合并或补说明 |
| 1.6 | 元素进出 | 元素出现/消失必须绑定入场/出场技能 | 物体凭空出现或消失 | 补 `xxxIn`/`xxxOut` 技能 |
| 1.7 | 资产引用 | 所有 `activeElements` 在 `assets` 中存在 | 引用不存在的模型/字体 | 补资产或删引用 |
| 1.8 | 音频锚点 | audioCue 落在镜头区间内，`bindAction` 存在 | 锚点落镜头外；绑定动作不存在 | 修 t 或补技能 |
| 1.9 | 节奏策略 | 全局 pace 合理；相邻镜头节奏比 ≤ 3:1（除非有 `intentOverride`） | 2s 镜头后接 12s 镜头且无说明 | 调整时长或写 override |
| 1.10 | 镜头数合理性 | 镜头数与总时长匹配（避免 30s 塞 20 个镜头） | 平均镜头 < 1s 且非快剪风格 | 合并镜头 |

**输出**：`Gate1Report`，Block 项必须全部修复才能进 Gate2。

### Gate 2｜技能实例门控（Skill 调用阶段）

**目的**：保证每个动作有目的、有时长、有契约、有预备跟随；技能之间能接上。

| # | 检查项 | 验收标准 | 失败条件 | 修复方向 |
|---|---|---|---|---|
| 2.1 | 技能已注册 | `skillId` 存在于 `skill-registry.json` | 使用未注册技能 | 注册或换技能 |
| 2.2 | 参数合法性 | 所有必填参数存在；类型匹配；值在 `min/max` 内 | 缺参数；类型错；越界 | 修参数 |
| 2.3 | 最小时长 | `duration >= minDuration` | 动作被压到无法辨识 | 延长或换更快的技能 |
| 2.4 | 时长结构完整 | `anticipation + action + hold + followThrough <= duration` | 内部总和超过总时长 | 重新分配 |
| 2.5 | 输入契约 | 起始状态满足 `inputContract` | 起始姿态不符（如从 90° 开始闭爪） | 前置技能或补过渡 |
| 2.6 | 输出契约 | 结束状态符合 `outputContract` | 结束时姿态不符 | 修参数 |
| 2.7 | 衔接匹配 | 相邻技能 `output` 与 `input` 差值 ≤ tolerance；否则有 autoBridge 或显式过渡 | 硬切跳变 | 补过渡/调参 |
| 2.8 | 动作因果 | `purpose` 或 `storyboardNote` 说明动作目的 | 无意义抖动/循环 | 删除或补目的 |
| 2.9 | 预备与跟随 | 冲击/跳跃/摆动类 `anticipation>0 && followThrough>0` | 跳无蹲、落无缓冲、摆停死 | 补时长 |
| 2.10 | 孪生检测 | 同父级多属性关键帧时间戳不得完全相同（除非刻意） | 所有部件同步起伏 | 加 2–5 帧错峰 |
| 2.11 | 轨道覆盖 | 技能声明的 `producesTracks` 都实际生成了曲线 | 声明了但没生成 | 补生成或修声明 |
| 2.12 | 破例声明 | 违反公理处必须有 `intentOverride` | 匀速/硬切无说明 | 补 override 或修正 |

**输出**：`Gate2Report`，含 `skillContractMismatch[]`。

### Gate 3｜F-Curve 与参数连续性门控

**目的**：解决"参数跳变、衔接断裂、曲线难看"，是卡顿感最直接的一层。

| # | 检查项 | 验收标准 | 失败条件 | 修复方向 |
|---|---|---|---|---|
| 3.1 | 插值类型 | 默认贝塞尔；无长段 linear | 连续 > 0.5s 线性且无 override | 改贝塞尔 |
| 3.2 | 切线合理 | 极值点切线接近水平（dy≈0） | 极值处斜切（速度突变） | 修手柄 |
| 3.3 | 跨镜头连续性 | 同一 `targetPath` 在镜头边界差值 ≤ `continuityThreshold` | 边界突变 | 加过渡曲线或调参 |
| 3.4 | 角度环绕 | 角度差取最短路径 | 350° → 10° 走了 340° | 用最短弧插值 |
| 3.5 | 循环首尾 | `loop/pingpong` 首尾值衔接 | 循环接缝跳变 | 修末帧或改 pingpong |
| 3.6 | 噪声幅度 | `noise.amplitude` < 主动作振幅的 20% | 噪声掩盖主动作 | 降幅度 |
| 3.7 | 时间同步 | 所有曲线用同一主时钟，无独立计时 | 出现 `setTimeout` 类逻辑 | 重构为统一求值 |
| 3.8 | 关键帧密度 | 相邻关键帧间隔 ≥ 2 帧（除非刻意） | 每帧一个关键帧（波形杂乱） | 简化曲线 |
| 3.9 | 冗余关键帧 | 共线关键帧应被移除 | 大量无意义点 | 跑简化算法 |
| 3.10 | 值域合规 | 所有值在 `valueRange` 内 | 越界（如缩放为负） | clamp 或调参 |
| 3.11 | 空/单帧曲线 | 无 0 或 1 个关键帧的无效曲线 | 存在无效轨道 | 删除或补帧 |

**输出**：`Gate3Report`，含 `continuityErrors[]`（带 `trackId`、`tBoundary`、`delta`、`threshold`），可直接映射到面板标红。

### Gate 4｜成片 QC 门控（渲染后、交付前）

**目的**：保证技术质量与一致性，避免"跑出来了但没法用"。

| # | 检查项 | 验收标准 | 失败条件 | 修复方向 |
|---|---|---|---|---|
| 4.1 | 渲染确定性 | 同 Plan/配置/帧率渲染两次，帧哈希一致（或 SSIM > 0.999） | 出现随机差异 | 固定种子、禁用随机 |
| 4.2 | 无黑帧/空帧 | 每帧非全黑（除非计划内黑场） | 出现意外黑帧 | 检查加载时序 |
| 4.3 | 无撕裂/破面 | 抽查关键帧无穿模、破面 | 模型穿帮 | 修模型/相机 |
| 4.4 | 材质稳定 | 无闪烁、无 Z-fighting | 出现频闪 | 调深度偏移/材质 |
| 4.5 | 文字安全 | 字幕/标题在安全框内，不被遮挡 | 出框或压主体 | 调整位置 |
| 4.6 | 字体正确 | 使用预加载字体，无回退 | 出现默认字体 | 预加载 + 等待就绪 |
| 4.7 | 音量平稳 | 无爆音、无忽大忽小（LUFS 达标） | 削波 | 归一化/限幅 |
| 4.8 | 音画对齐 | 关键卡点偏差 < 2 帧 | 明显错位 | 修 audioCue 或渲染偏移 |
| 4.9 | 风格统一 | 全片配色/材质/曲线语言一致 | 某镜头画风突变 | 统一参数 |
| 4.10 | 规格匹配 | 分辨率/帧率/编码符合 `tech-stack-resolution.json` | 私自变更 | 改回配置 |
| 4.11 | 时长正确 | 输出时长 = `endTime - startTime`（±1 帧） | 时长偏差 | 检查帧计数 |

**输出**：`Gate4Report`，含关键帧抽检截图路径，便于人工复核。

### 16.5 门控的工程实现位置

```
validator/
├── gate1-plan.ts          # 规划门控
├── gate2-skill.ts         # 技能门控
├── gate3-curve.ts         # 曲线门控
├── gate4-qc.ts            # 成片 QC
├── rules/                 # 每条规则一个文件，便于增删
│   ├── timing.ts
│   ├── continuity.ts
│   ├── anticipation.ts
│   └── ...
└── index.ts               # 串行执行 + 汇总报告
```

**规则可配置**：阈值（如 `continuityThreshold`、`节奏比 3:1`）从 `global.pacePolicy` 读取，不写死在代码。

---

## 17. 校验器输出结构与打分算法

### 17.1 统一报告结构

```jsonc
{
  "passed": false,
  "score": 7.2,
  "gates": {
    "gate1": { "passed": true,  "blocks": [], "warnings": [] },
    "gate2": { "passed": false, "blocks": ["2.7"], "warnings": ["2.10"] },
    "gate3": { "passed": true,  "blocks": [], "warnings": ["3.8"] },
    "gate4": { "passed": null }
  },
  "blockList": [
    { "gate": 2, "rule": "2.7", "message": "clawWave-1 → clawClose-1 衔接跳变 45°", "at": { "t": 1.6 } }
  ],
  "warningList": [
    { "gate": 2, "rule": "2.10", "message": "claw.tip 与 claw.base 关键帧时间戳完全相同（孪生动作）" }
  ],
  "continuityErrors": [
    { "trackId": "claw.angle", "tBoundary": 1.6, "delta": 45, "threshold": 10, "suggestion": "insertBridge(0.3s)" }
  ],
  "skillContractMismatch": [
    { "from": "clawWave-1", "to": "clawClose-1", "attr": "claw.angle", "gap": 45, "tol": 5 }
  ],
  "suggestions": [
    "将 clawClose-1 的起始值改为 45，或插入 0.3s 过渡补间"
  ]
}
```

### 17.2 打分算法

```ts
score = 
  0.20 * gate1Score +   // 节奏合理性
  0.25 * gate2Score +   // 衔接连续性
  0.20 * gate3Score +   // 曲线质量
  0.10 * gate4Score +   // 镜头语言（部分来自 gate1）
  0.15 * audioScore +   // 音画同步
  0.10 * renderScore;   // 渲染与风格

// 各分项：
// 100 分起扣；每个 block 扣 20，每个 warning 扣 5，最低 0
// 最终 score = weightedSum / 10  → 0–10 分
```

### 17.3 模型如何使用报告（迭代闭环）

```
生成 Plan
  → 跑 validator
  → 若 passed=false：
      - 优先看 blockList（必须修）
      - 其次 continuityErrors（有具体 t 和 delta，直接定位）
      - 再 warnings（可选修）
  → 修改 Plan（不是修曲线掩盖）
  → 重新跑 validator
  → 最多迭代 5 轮；5 轮仍不通过 → 输出诊断报告给人
```

---

## 18. 断裂模式识别库

> 这是"卡顿感"的病因字典。校验器按模式检测，模型按模式修复。

| 模式 | 症状 | 检测方法 | 修复动作 |
|---|---|---|---|
| **M01 边界跳变** | 镜头切换时同属性值突变 | 比较 A 末帧与 B 首帧同 `targetPath` 值 | 加过渡曲线 / 调 B 起始值 / 改 matchCut |
| **M02 角度绕远路** | 350° → 10° 转了 340° | 角度差 > 180° 时检查是否取最短弧 | 用最短弧插值 |
| **M03 孪生同步** | 所有部件同起同停，机械感 | 同父级多轨道关键帧时间戳完全相同 | 加 2–5 帧错峰 |
| **M04 匀速直线** | 运动平淡、无重量 | 连续 linear 段 > 0.5s | 改贝塞尔 + 调切线 |
| **M05 预备缺失** | 快速动作突然启动 | `anticipation < 0.1 * duration` | 补预备段 |
| **M06 跟随缺失** | 动作停止太干脆 | `followThrough == 0` | 补衰减尾 |
| **M07 无缓冲落点** | 撞击/落地无挤压 | 缺 `squashFactor` | 补挤压伸展 |
| **M08 镜头过短** | 观众看不清 | `duration < 信息所需时长` | 延长或删信息 |
| **M09 无留白** | 一直在动，无呼吸 | 全片无 `hold > 0.2s` 的段 | 插入 hold |
| **M10 音画错位** | 台词与动作不同步 | audioCue.t 与 bindAction 动作峰值差 > 0.1s | 对齐 |
| **M11 节奏突变** | 忽快忽慢无理由 | 相邻镜头时长比 > 3:1 | 调整或写 override |
| **M12 元素闪现** | 物体突然出现/消失 | activeElements 变化无对应技能 | 补 in/out 技能 |
| **M13 主次不分** | 次要动作抢戏 | 次要轨道振幅 > 主轨道 30% | 降幅 |
| **M14 相机抢夺** | 相机运动盖过主体 | 相机速度 > 主体速度 2 倍 | 降速 |
| **M15 曲线毛刺** | 波形杂乱、抖动 | 关键帧间隔 < 2 帧 | 简化曲线 |
| **M16 值域越界** | 缩放为负、角度超范围 | 值超出 valueRange | clamp |
| **M17 时钟漂移** | 长片后段逐渐错位 | 存在多计时源 | 统一主时钟 |
| **M18 循环接缝** | 循环播放时跳一下 | loop 首尾值不等 | 修末帧或改 pingpong |

---

# 第五部分 · 执行链路

## 19. 执行器四层架构

```
DirectorPlan (JSON)
   │
   ├─[L1] Plan 校验器（Validator）
   │      时间轴合法性 / 连续性 / Schema / 技能契约
   │      输出：cleanPlan + report
   │
   ├─[L2] 绑定解析器（Binder）
   │      字符串 targetPath → 场景对象 + 属性 + 值域转换
   │      输出：bindingMap
   │
   ├─[L3] 时间求值执行器（Evaluator）
   │      evaluate(t) → 所有属性值 → 写入场景
   │      两种模式：预览（交互 scrub） / 离线（逐帧步进）
   │
   └─[L4] 输出层（Output）
          预编译优化（可选） / 无头渲染 / FFmpeg 合成
```

**这不是传统编译器。** 它是**数据驱动的解释型求值器**：Plan 是"程序"，执行器是"解释器"。

### 19.1 L1 校验器的职责边界

- ✅ 做：结构校验、时间校验、契约校验、连续性校验、输出结构化报告
- ❌ 不做：自动修改 Plan（除了明确的 `autoBridge` 建议，必须由上游确认才写入）

### 19.2 L2 绑定解析器的职责

```ts
type Binding = {
  trackId: string;
  targetPath: string;
  object: THREE.Object3D;
  property: string;          // "position.x" / "rotation.z" / "scale.y" / "material.opacity"
  transform?: (v: number) => number;  // 值域转换（如 deg → rad）
  clamp?: [number, number];
};
```

**解析规则**：
1. 按 `.` 分割 `targetPath`
2. 前缀匹配已注册的场景根（`model.robot-arm` → 找到对应 Group）
3. 剩余部分逐级 `getObjectByName` 或属性访问
4. 校验属性存在且可写
5. 若路径含通配（`*.claw`），在技能实例化时展开为具体路径
6. 失败 → `BindingError`，带路径与可用候选列表

### 19.3 L3 求值器的接口

```ts
interface Evaluator {
  // 预览模式：任意时刻求值并写入场景
  seek(t: number): void;

  // 播放控制
  play(): void;
  pause(): void;
  setRate(rate: number): void;

  // 离线模式：逐帧产出
  renderFrames(opts: {
    fps: number;
    from: number;
    to: number;
    onFrame: (frameIndex: number, canvas: HTMLCanvasElement) => Promise<void>;
  }): Promise<void>;
}
```

### 19.4 L4 输出层

- **预编译**（可选）：把曲线编译成闭包数组，消除运行时查找
- **无头渲染**：启动页面 → 等待资源就绪 → 逐帧 `seek(t)` + 截图
- **FFmpeg**：图片序列 + 音频 → MP4

---

## 20. 时间求值算法

### 20.1 核心循环（预览）

```ts
function seek(t: number) {
  // 1. 定位当前镜头
  const shot = shots.find(s => t >= s.tStart && t < s.tEnd) ?? shots.at(-1)!;

  // 2. 相机切换（含转场插值）
  applyCamera(shot, t);

  // 3. 元素可见性
  applyVisibility(shot, t);

  // 4. 遍历所有启用轨道求值
  for (const curve of activeCurves) {
    const binding = bindingMap.get(curve.trackId);
    if (!binding) continue;
    let v = evaluateCurve(curve, t);
    if (binding.transform) v = binding.transform(v);
    if (binding.clamp) v = clamp(v, binding.clamp[0], binding.clamp[1]);
    setProperty(binding.object, binding.property, v);
  }

  // 5. 转场混合（若 t 落在 transition 区间）
  applyTransitions(t);

  // 6. 音频同步
  audioSync(t);

  // 7. 渲染
  renderer.render(scene, camera);
}
```

### 20.2 主时钟与播放

```ts
// 唯一时间源
let currentTime = 0;
let playing = false;
let lastTs = 0;

function loop(ts: number) {
  if (!playing) return;
  const dt = (ts - lastTs) / 1000;
  lastTs = ts;
  currentTime += dt * rate;
  if (currentTime > endTime) { currentTime = endTime; playing = false; }
  seek(currentTime);
  requestAnimationFrame(loop);
}
```

**关键约束**：`currentTime` 是**唯一真相**。所有动画都必须由 `seek(currentTime)` 求值，禁止任何技能自己开计时器。这是"不漂移"的根本保证。

### 20.3 离线渲染循环

```ts
async function renderOffline() {
  const totalFrames = Math.round((endTime - startTime) * fps);
  for (let i = 0; i < totalFrames; i++) {
    const t = startTime + i / fps;   // 用绝对时间，不用累加，避免浮点漂移
    seek(t);
    await waitForRenderComplete();   // WebGL 渲染完成
    const data = await captureFrame();
    await saveFrame(i, data);
  }
}
```

**要点**：
- 用 `startTime + i/fps` 而不是 `t += 1/fps`（避免浮点累积误差）
- 每帧必须等待渲染完成（`gl.finish()` 或 `requestAnimationFrame` 双跳）
- 帧编号补零（`0001.png`），便于 FFmpeg 排序

---

## 21. 绑定解析器

### 21.1 路径语法

```
model.<assetId>[.<child>...].<property>[.<component>]

示例：
model.robot-arm.claw.rotation.z
model.robot-arm.claw.material.opacity
camera.main.position.x
ui.title.scale
```

### 21.2 支持的属性类型

| 类型 | 路径形式 | 值域 |
|---|---|---|
| 位置 | `*.position.x/y/z` | 米 |
| 旋转 | `*.rotation.x/y/z` | 度（内部转弧度） |
| 四元数 | `*.quaternion.x/y/z/w` | -1~1 |
| 缩放 | `*.scale.x/y/z` | 正数 |
| 材质透明度 | `*.material.opacity` | 0~1 |
| 材质颜色 | `*.material.color.r/g/b` | 0~1 |
| 形变权重 | `*.morphTargetInfluences[<name>]` | 0~1 |
| 骨骼旋转 | `*.skeleton.bones[<name>].rotation.z` | 度 |
| 相机 FOV | `camera.<id>.fov` | 度 |
| 自定义 | `*.userData.<key>` | 任意 |

### 21.3 值域转换与单位

```ts
const TRANSFORMS = {
  "rotation": (deg: number) => deg * Math.PI / 180,
  "fov": (v: number) => v,
  "opacity": (v: number) => clamp(v, 0, 1),
};
```

**统一约定**：Plan 里角度用**度**，内部转弧度。这样 AI 与人更易理解，且避免 π 出现。

---

## 22. 预编译优化

### 22.1 何时开启

- 轨道数 > 200
- 或单帧求值耗时 > 8ms
- 或需要渲染长片（> 10 分钟）

### 22.2 做法

```ts
// 编译前：运行时查找 + 通用求值
for (const c of curves) { evaluateCurve(c, t); }

// 编译后：闭包数组，无查找
const compiled = curves.map(c => compileCurve(c));
for (const f of compiled) { f(t); }
```

**编译内容**：
1. 预计算每段的贝塞尔系数（P0/P1/P2/P3）
2. 预展开 loop 区间
3. 预合并 noise 参数
4. 直接绑定 setter（避免字符串查属性）
5. 排序按时间分桶（快速定位区间）

### 22.3 收益与代价

- 收益：求值速度提升 3–10 倍
- 代价：Plan 变更必须重新编译（约 50–200ms）
- 结论：**预览时用解释模式（便于实时改），离线和长片用编译模式**

---

## 23. 离线渲染确定性方案

> 这是 Web 栈做视频最容易踩坑的地方，必须专门设计。

### 23.1 非确定性来源清单

| 来源 | 表现 | 解决 |
|---|---|---|
| `requestAnimationFrame` 时间 | 帧间隔不均 | 离线渲染**不用 rAF**，用固定 `t = start + i/fps` |
| 随机数 | 粒子/抖动每次不同 | 固定种子（`seedrandom`），或禁用随机 |
| 字体未就绪 | 文字宽度变化、回退字体 | `document.fonts.ready` 后再开始 |
| 纹理未加载 | 首帧白模 | 预加载全部资产 + `await` |
| 着色器首次编译 | 首帧卡顿、花屏 | 预热：先渲染一帧丢弃 |
| `Date.now()` / `performance.now()` | 依赖真实时间 | 全局 mock 固定时间 |
| 设备像素比 | 不同机器分辨率不同 | 固定 `devicePixelRatio = 1`，用 `setSize(w,h,false)` |
| WebGL 精度 | 浮点差异 | 固定 `precision highp`，避免依赖 GPU 特有行为 |
| 动画缓动库的缓动 | 某些库有内部状态 | 只用纯函数求值 |

### 23.2 渲染管线

```
1. 启动 headless Chromium（固定版本）
2. 打开渲染页（带 query: ?fps=30&w=1920&h=1080&seed=42）
3. 等待：字体就绪 + 资产就绪 + 首帧预热完成
4. 逐帧：
   a. evaluate(t)  // 绝对时间
   b. await nextPaint()  // 双 rAF 或 gl.finish()
   c. 截图 → PNG
5. 关闭浏览器
6. FFmpeg：PNG 序列 + 音频 → MP4
```

### 23.3 帧捕获方式对比

| 方式 | 优点 | 缺点 | 采用 |
|---|---|---|---|
| `page.screenshot()` | 简单 | 慢（~100ms/帧） | 小项目 |
| `canvas.toDataURL()` | 快 | 需传大字符串 | 中 |
| `canvas.toBlob()` + CDP 下载 | 较快 | 实现复杂 | ✅ 推荐 |
| `gl.readPixels()` + 直接写文件 | 最快 | 需处理行序翻转 | 长片 |

### 23.4 FFmpeg 封装

```bash
ffmpeg -y \
  -framerate 30 \
  -i frames/%04d.png \
  -i audio.wav \
  -c:v libx264 -crf 18 -pix_fmt yuv420p \
  -c:a aac -b:a 192k \
  -shortest \
  out.mp4
```

**注意**：
- `-pix_fmt yuv420p` 保证兼容性（否则某些播放器打不开）
- `-shortest` 防止音视频长度不一致
- 字幕可用 `subtitles=subs.srt` 滤镜烧录

---

# 第六部分 · 编辑体验

## 24. 可视化编辑器设计

> 目标：**人在面板上调，模型读写同一份数据。** 不是两套系统。

### 24.1 面板布局（参考截图）

```
┌──────────────────────────────────────────────────────────────┐
│ 顶栏：项目名 | 模式 | 播放控制 | 导出 | 校验状态（score 8.2） │
├────────────┬─────────────────────────────────────────────────┤
│ 左：轨道列表│ 右：曲线图（Graph Editor）                      │
│            │  ┌───────────────────────────────────────────┐  │
│ ▸ claw     │  │ claw.angle  ╱╲___                          │  │
│   · angle  │  │ eye.scale   ___╱╲__                        │  │
│   · tip    │  │ jump.offset ____╱╲                         │  │
│ ▸ eye      │  │                                            │  │
│   · scale  │  └───────────────────────────────────────────┘  │
│ ▸ jump     │  横轴：时间（秒）  纵轴：值                        │
│   · offset │  关键帧可拖、手柄可调、可框选                       │
├────────────┴─────────────────────────────────────────────────┤
│ 底部：时间轴 + 分镜条 + 音频波形 + audioCue 标记               │
│ [shot-01 0-3.2s][shot-02 3.2-6.5s][shot-03 ...]              │
└──────────────────────────────────────────────────────────────┘
```

### 24.2 五个核心面板

| 面板 | 功能 | 关键交互 |
|---|---|---|
| **轨道列表** | 树形结构：对象 → 属性轨道；可勾选启用/禁用 | 搜索、分组、批量开关 |
| **曲线图** | 逐属性时间-值曲线；多选叠加显示 | 拖关键帧、调手柄、框选、吸附、简化 |
| **时间轴 / 分镜条** | 镜头块 + 全局时间 + 音频波形 + 锚点 | 拖动镜头边界、缩放时间、跳转 |
| **校验面板** | Gate 报告；Block/Warning 列表 | 点击错误 → 跳转到对应轨道与时间并高亮 |
| **选型面板** | 显示当前 mode 与关键约束 | 只读展示 + 切换请求（需确认） |

### 24.3 双向同步机制

```
面板操作 → 修改内存中的 Plan → 触发 diff → 写回 Plan JSON（防抖 300ms）
                                    ↓
                              重新跑 Gate3（增量校验）
                                    ↓
                              标红更新
Plan JSON 外部修改（模型/人工编辑文件）
        ↓
   文件监听 → 解析 → 校验 → 更新面板（保留选择状态与视图）
```

**关键**：Plan 是唯一真相。面板和文件都是它的视图。禁止"面板有自己的状态"。

### 24.4 体验细节（容易被忽略但决定手感）

- **scrub 必须跟手**：拖动时间滑块时目标 60fps 预览；重计算放 requestIdleCallback
- **曲线缩放/平移**：滚轮缩放、中键平移、双击自适应
- **关键帧吸附**：默认吸附帧网格；拖到 audioCue 附近吸附时间
- **撤销/重做**：基于 Plan 的 patch 历史（不是 UI 状态）
- **错误定位**：点击校验错误 → 时间轴跳到 `tError`，对应轨道闪烁
- **对比视图**：可选显示"上一版曲线"作为 ghost
- **深色主题**：长时间使用不刺眼

### 24.5 技术选型

- 曲线绘制：Canvas 2D（性能好）或 WebGL（超大量关键帧）
- UI 框架：**优先原生/轻量**（如 Preact / Solid / 原生 TS + CSS），避免 React 大包
- 状态管理：单一 store（Plan + 选择状态 + 播放状态），不引入重型库

---

## 25. 脚本 DSL 设计

> **脚本优先**是框架定位。DSL 要能表达 Plan 的全部能力，且写起来像"描述动画"而不是"配置 JSON"。

### 25.1 设计目标

1. 声明式：描述"是什么"，不描述"怎么算"
2. 可组合：技能可嵌套、可复用
3. 类型安全：TS 类型推导
4. 可回写：DSL 编译产物就是 DirectorPlan
5. 确定性：纯函数，无副作用

### 25.2 示例

```ts
import { film, shot, use, curve, cam, audio } from "@planframe/dsl";

export default film({
  fps: 30,
  size: [1920, 1080],
  duration: 12,
  audio: { file: "voice.wav", bpm: 120 },
}, ({ shot, use, curve, audio }) => {

  shot("s1", { from: 0, to: 3.2, cam: "closeup-claw", pace: "normal" }, () => {
    use("clawWave", {
      target: "robot-arm.claw",
      amplitude: 45,
      frequency: 1,
      holdTime: 0.4,
      anticipation: 0.15,
      followThrough: 0.3,
    });

    use("eyeBlink", { target: "robot-arm.eye", times: 1, at: 2.4 });

    audio.cue({ t: 0.6, type: "dialogue", text: "机械爪", bind: "clawWave-1" });
  });

  shot("s2", { from: 3.2, to: 7.0, cam: "wide", pace: "fast" }, () => {
    use("jumpSquash", {
      target: "robot-arm",
      jumpHeight: 1.2,
      squashFactor: 0.85,
      at: 0.4,
    });
  }, {
    transitionIn: { type: "matchCut", duration: 0.3, matched: ["claw.angle"] },
  });

  // 手写曲线（不走技能）
  curve("claw.tipWobble", {
    target: "robot-arm.claw.tip.rotation.z",
    unit: "deg",
    keyframes: [
      { t: 0.0, v: 0 },
      { t: 0.5, v: 4, ease: "easeOut" },
      { t: 1.2, v: -2, ease: "easeInOut" },
      { t: 2.0, v: 0 },
    ],
    noise: { amplitude: 0.5, frequency: 0.8 },
```

### 25.3 编译产物

`film(...)` 返回一个 `DirectorPlan` 对象，可直接：
- 序列化为 JSON 存盘
- 交给 validator 校验
- 交给 evaluator 播放
- 在编辑器里打开（曲线由 DSL 生成的 keyframes 渲染）

### 25.4 DSL 与 Plan 的关系

```
DSL（人写）  ──编译──▶  DirectorPlan（JSON）  ──求值──▶  画面
                            ▲
                            │
面板编辑（人改）──────────────┘
模型输出（AI 写）─────────────┘
```

**三者操作同一个 Plan，互为视图。**

---

## 26. 分镜规划的三种落地方式

| 方式 | 做法 | 优点 | 缺点 | 适用 |
|---|---|---|---|---|
| **A. Plan 内建 Shot 模型**（本框架采用） | `DirectorPlan.shots[]` 承载全部字段 | 数据同源、可校验、可 AI 读写 | 无现成 UI | 主方案 |
| **B. Blender 故事板 + VSE** | 用 Blender Grease Pencil 画分镜，VSE 做 animatic | 直观、可手绘 | 与 Plan 割裂，需同步 | 前期预演 |
| **C. 组件化切镜头（Theatre/Remotion）** | 每个镜头一个组件，带时间范围与相机 | 开发直观 | 数据结构化弱 | 可选输出层 |

**推荐组合**：A 为主（数据源），B 用于早期概念预演（产出后手工转 Plan），C 仅在需要 Remotion 输出时使用。

---

# 第七部分 · 工具链

## 27. 3D 模型资产工具链

### 27.1 主流程

```
概念/需求
  → Blender（建模/雕刻/UV/材质/骨骼/形变）
  → 导出 GLB
  → gltf-transform（优化：减面、压缩、合并）
  → glTF Validator（校验）
  → 放入 assets/models/
  → 在 DirectorPlan.assets 中引用
```

### 27.2 工具清单

| 工具 | 用途 | 备注 |
|---|---|---|
| **Blender** | 建模、雕刻、UV、材质、骨骼绑定、权重、形状键、动画预烘 | 免费开源；GPL（分发修改版需注意） |
| **Mixamo** | 角色一键绑骨 + 现成动作库 | 免费；导出 glTF 后在框架内二次调曲线 |
| **Rokoko** | 动作捕捉（硬件+软件） | 付费；适合真人动作 |
| **MeshLab** | 网格修复、减面、清理、格式转换 | 开源；批量预处理 |
| **OpenSCAD** | 参数化实体建模（机械件、参数几何） | 开源；输出 STL → 转 glTF |
| **ZBrush** | 高模雕刻 | 付费；需拓扑后导出低模 |
| **Nomad Sculpt** | 平板雕刻、快速原型 | 付费；导出后进 Blender 整理 |
| **Wings3D** | 轻量多边形建模 | 免费；小巧 |
| **Tripo3D / Luma / 3DFY** | 文生 3D | 生成模型布线乱、多无骨骼，**必须进 Blender 修复绑骨** |
| **gltf-transform** | glTF 优化（减面、Draco/Meshopt、材质合并、去冗余） | Node CLI + API，可写进流水线 |
| **glTF Validator** | 规范校验 | 提前发现 Three 加载异常 |

### 27.3 资产规范（强制）

| 项 | 规范 |
|---|---|
| 格式 | GLB（二进制 glTF 2.0） |
| 坐标系 | 右手，Y-up |
| 单位 | 米 |
| 面数 | 单模型 < 20 万三角面（移动端 < 5 万） |
| 材质 | PBR（metallic-roughness） |
| 贴图 | ≤ 2048×2048，KTX2 或 WebP |
| 骨骼 | ≤ 128 根（超出影响性能） |
| 命名 | 对象名即 `targetPath` 的一部分，**必须语义化**（`claw`、`eye`，不要 `Object001`） |
| 动画 | 预烘动画可保留，但框架优先用程序化曲线 |

**命名规范的重要性**：`targetPath` 依赖对象名。`Object001` 会让 Plan 无法被 AI 理解，也无法被人维护。

### 27.4 资产流水线脚本（约定）

```
scripts/
├── optimize-models.ts     # 批量 gltf-transform
├── validate-models.ts     # 批量校验
├── inspect-model.ts       # 输出模型结构（骨骼/材质/动画列表），供 AI 写 Plan 时参考
└── convert.ts             # fbx/obj → glb（仅导入期使用）
```

`inspect-model.ts` 特别重要：它把模型结构导出成 JSON，模型才能知道"这个模型有哪些可动部件、骨骼名是什么"，进而写对 `targetPath`。

---

## 28. 音频 / 配音 / 字幕

### 28.1 流程

```
文案
  → TTS（Coqui TTS 本地 / Edge TTS 免费 / ElevenLabs 高质量）
  → wav
  → Audacity（可选：降噪、切分、统一响度）
  → Whisper（转写 + 时间戳）
  → 生成 audioCue（t + text）
  → 写入 DirectorPlan
```

### 28.2 工具

| 工具 | 用途 | 特点 |
|---|---|---|
| **Coqui TTS** | 本地 TTS | 开源、可训练、离线 |
| **Edge TTS** | 免费在线 TTS | 音质好、中文自然、免费 |
| **ElevenLabs** | 高质量 TTS | 付费、情感丰富 |
| **Whisper** | 语音转文字 + 时间戳 | 开源、多语言、可本地 |
| **Audacity** | 音频剪辑、降噪、响度归一 | 开源免费 |
| **FFmpeg** | 混音、变速、淡入淡出、响度标准化 | 命令行 |

### 28.3 音画对齐规则

1. **先音频后动画**：先定台词时间轴，再规划镜头时长（音频是硬约束）
2. **锚点必须落在镜头内**：`audioCue.t ∈ [shot.tStart, shot.tEnd]`
3. **动作峰值对齐关键词**：`bindAction` 指向的技能，其动作峰值应与关键词重音对齐（偏差 < 0.1s）
4. **字幕提前 2 帧出现、延后 2 帧消失**（观感更自然）
5. **响度统一**：交付标准 -16 LUFS（网络视频）

---

## 29. 剪辑与视频输出

### 29.1 两级输出

| 级别 | 工具 | 用途 |
|---|---|---|
| **自动化成片** | 框架内置 FFmpeg 封装 | 日常迭代、批量生成 |
| **人工精修** | DaVinci Resolve（推荐）/ Kdenlive / Shotcut | 交付前调色、混音、字幕微调 |

### 29.2 为什么不用浏览器录屏

| 方式 | 问题 |
|---|---|
| 屏幕录制 | 帧率不稳、压缩损失、无法精确控制时间 |
| MediaRecorder | 编码质量差、时间戳不可控 |
| **FFmpeg 合成图片序列** | ✅ 完全可控、无损、可重跑 |

### 29.3 交付规格建议

| 平台 | 分辨率 | 帧率 | 码率/CRF | 音频 |
|---|---|---|---|---|
| 通用网络 | 1920×1080 | 30 | CRF 18–20 | AAC 192k |
| 短视频竖屏 | 1080×1920 | 30/60 | CRF 20 | AAC 128k |
| 高质量存档 | 3840×2160 | 60 | CRF 16 | AAC 256k |
| 动图/预览 | 960×540 | 24 | CRF 24 | 无音轨 |

---

## 30. 工具链总表与禁用清单

### 30.1 总表

| 阶段 | 工具 | 性质 |
|---|---|---|
| 建模绑骨 | Blender / Mixamo / ZBrush / MeshLab | 生产期 |
| 参数化几何 | OpenSCAD / Three 代码 | 生产期 + 运行时 |
| AI 生模型 | Tripo3D / Luma | 生产期（需修） |
| 资产优化 | gltf-transform / glTF Validator | 生产期 |
| 动画编辑 | Theatre.js / Dollycurve | 运行时 |
| 渲染 | Three.js / Blender / Bevy | 运行时 |
| 抓帧 | Playwright / Puppeteer | 运行时 |
| 配音 | Coqui / Edge TTS / ElevenLabs | 生产期 |
| 转写对齐 | Whisper | 生产期 |
| 音频处理 | Audacity / FFmpeg | 生产期 |
| 视频合成 | FFmpeg | 运行时 |
| 精修 | DaVinci Resolve / Kdenlive | 交付后 |
| 开发 | Vite / Node / Vitest | 生产期 |

### 30.2 禁用清单（明确不做）

| 禁用 | 原因 |
|---|---|
| FBX 作为运行时格式 | 骨骼/动画兼容差，Three 需额外 loader，易出错 |
| 闭源云渲染作为唯一输出 | 不可控、不可离线、成本高、有断供风险 |
| 直接截屏交互页面 | 非确定性、有 UI 元素、帧率不稳 |
| 用多个独立计时器做动画 | 必然漂移 |
| 把 SVG 当唯一矢量输出 | 丢失 3D 深度/光照/材质 |
| 在曲线层写后处理逻辑 | 职责混乱，无法校验 |
| 引入重型 UI 框架做编辑器 | 体积膨胀、加载慢 |
| 用 AI 生成视频替代核心出片 | 与本框架定位冲突 |

---

# 第八部分 · 工程与协作

## 31. 目录结构

```
Planframe-Studio/
├── Master-Prompt.md                  # 本文件（顶层事实源）
├── tech-stack-resolution.json        # 技术选型决议
├── director-plan.schema.json         # 导演蓝图 JSON Schema
├── skill-registry.json               # 技能契约注册表
├── CHANGELOG.md                      # 选型/架构变更日志
├── HEADER.md                         # 模块依赖与接口契约总览
├── package.json
├── tsconfig.json
├── src/
│   ├── core/
│   │   ├── evaluator.ts              # 时间求值执行器
│   │   ├── binder.ts                 # 绑定解析器
│   │   ├── clock.ts                  # 主时钟
│   │   └── plan-loader.ts            # Plan 加载/序列化
│   ├── renderer/
│   │   ├── scene.ts                  # Three 场景封装
│   │   ├── camera.ts                 # 多相机管理
│   │   ├── postprocess.ts            # EffectComposer
│   │   └── assets.ts                 # 资产加载（GLB/字体/贴图）
│   ├── curve/
│   │   ├── curve.ts                  # F-Curve 数据结构与求值
│   │   ├── bezier.ts                 # 贝塞尔求值
│   │   ├── modifiers.ts              # loop/noise/offset
│   │   ├── simplify.ts               # 曲线简化
│   │   └── theatre-adapter.ts        # Theatre.js 双向同步
│   ├── skill/
│   │   ├── registry.ts               # 技能注册与查找
│   │   ├── contract.ts               # 契约匹配算法
│   │   ├── builtin/                  # 内置技能实现
│   │   │   ├── claw-wave.ts
│   │   │   ├── eye-blink.ts
│   │   │   ├── jump-squash.ts
│   │   │   ├── line-grow.ts
│   │   │   ├── surface-unfold.ts
│   │   │   ├── part-assemble.ts
│   │   │   ├── camera-orbit.ts
│   │   │   ├── match-cut.ts
│   │   │   ├── subtitle-in.ts
│   │   │   └── morph-target-switch.ts
│   │   └── custom/                   # 用户扩展技能
│   ├── shot/
│   │   ├── shot-manager.ts           # 分镜管理
│   │   ├── transition.ts             # 转场实现
│   │   └── visibility.ts             # 元素显隐
│   ├── validator/
│   │   ├── gate1-plan.ts
│   │   ├── gate2-skill.ts
│   │   ├── gate3-curve.ts
│   │   ├── gate4-qc.ts
│   │   ├── rules/
│   │   └── index.ts
│   ├── output/
│   │   ├── render-offline.ts         # 无头渲染
│   │   ├── ffmpeg.ts                 # FFmpeg 封装
│   │   └── determinism.ts            # 确定性保障
│   ├── dsl/
│   │   ├── film.ts                   # DSL 入口
│   │   ├── shot.ts
│   │   ├── use.ts
│   │   ├── curve.ts
│   │   └── compile.ts                # DSL → Plan
│   └── types/                        # 全部 TS 类型定义
├── editor/                           # 可视化编辑器（独立构建）
│   ├── panels/
│   │   ├── track-list.ts
│   │   ├── graph-editor.ts
│   │   ├── timeline.ts
│   │   ├── validator-panel.ts
│   │   └── stack-panel.ts
│   ├── store/                        # 单一状态源
│   └── styles/
├── cli/
│   ├── render.ts                     # code3d render
│   ├── validate.ts                   # code3d validate
│   ├── compile.ts                    # code3d compile
│   └── inspect.ts                    # code3d inspect-model
├── assets/
│   ├── models/                       # .glb
│   ├── textures/
│   ├── audio/
│   ├── fonts/
│   └── curves/                       # 可复用曲线资产
├── scripts/
│   ├── optimize-models.ts
│   ├── validate-models.ts
│   └── inspect-model.ts
├── demos/
│   ├── 01-claw-wave/                 # Demo①：机械爪多曲线
│   ├── 02-skeleton-shot/             # Demo②：骨骼 + 分镜切换
│   └── skills/                       # 每个技能的独立示例
├── docs/
│   ├── architecture.md
│   ├── api.md
│   ├── skill-authoring.md            # 如何写新技能
│   └── troubleshooting.md
└── tests/
    ├── unit/
    ├── integration/
    └── fixtures/
```

---

## 32. 多智能体分工

> 每个 Agent 有明确的输入、输出、验收、接口。**禁止跨模块直接改代码**。

### Agent 1｜内核 & 3D 场景

| 项 | 内容 |
|---|---|
| 输入 | 本文件 §9、§19–§23；选型 JSON |
| 职责 | Three 场景封装、相机管理、GLB 加载、骨骼动画封装、矢量几何工具、绑定解析器 |
| 输出 | `src/core/`、`src/renderer/` |
| 验收 | 能加载 Demo GLB 并驱动骨骼；`targetPath` 能解析到属性；单帧求值 < 16ms |
| 接口 | `Binder.resolve(path): Binding`；`SceneManager.load(glb)` |

### Agent 2｜曲线 & 编辑器

| 项 | 内容 |
|---|---|
| 输入 | §14、§24；Theatre.js 文档 |
| 职责 | F-Curve 数据结构与求值、贝塞尔、修改器、曲线简化、Theatre 双向同步、Graph Editor UI、轨道列表 |
| 输出 | `src/curve/`、`editor/panels/graph-editor.ts` |
| 验收 | 能复刻参考截图：多轨道独立曲线、拖拽关键帧、手柄调节；改曲线 → Plan JSON 更新；改 JSON → 面板刷新 |
| 接口 | `evaluateCurve(curve, t): number`；`CurveEditor.sync(plan)` |

### Agent 3｜分镜 & 时间轴

| 项 | 内容 |
|---|---|
| 输入 | §15、§20；Plan.shots 结构 |
| 职责 | Shot 数据模型、时间轴 UI、镜头条、播放控制、scrub、转场、元素显隐、音频锚点可视化 |
| 输出 | `src/shot/`、`editor/panels/timeline.ts` |
| 验收 | 多镜头可增删拖拽；播放/暂停/scrub 跟手；转场类型可切换；audioCue 可拖动并吸附 |
| 接口 | `ShotManager.at(t): Shot`；`Timeline.seek(t)` |

### Agent 4｜脚本 DSL & 资产系统

| 项 | 内容 |
|---|---|
| 输入 | §25、§27；Plan Schema |
| 职责 | DSL 设计与实现（film/shot/use/curve/audio）、DSL→Plan 编译、资产加载与缓存、资产校验、脚本错误提示 |
| 输出 | `src/dsl/`、`src/renderer/assets.ts` |
| 验收 | DSL 能表达 Plan 全部能力；编译产物通过 schema 校验；错误有清晰行号提示 |
| 接口 | `film(config, fn): DirectorPlan`；`AssetLoader.preload(assets)` |

### Agent 5｜校验 & 渲染输出

| 项 | 内容 |
|---|---|
| 输入 | §16–§18、§22–§23 |
| 职责 | 四层门控实现、规则库、打分算法、无头渲染、确定性保障、FFmpeg 封装、CLI |
| 输出 | `src/validator/`、`src/output/`、`cli/` |
| 验收 | 能检出全部 M01–M18 断裂模式；离线渲染两次结果一致；CLI 一条命令出片 |
| 接口 | `validate(plan): Report`；`renderOffline(opts): Promise<void>` |

### Agent 6｜Demo / 文档 / 测试

| 项 | 内容 |
|---|---|
| 输入 | 全部章节 |
| 职责 | 两个 Demo、README、API 文档、技能开发指南、单测与集成测试 |
| 输出 | `demos/`、`docs/`、`tests/` |
| 验收 | Demo①能展示多曲线联动；Demo②能展示骨骼 + 分镜切换 + 音画卡点；测试覆盖率 > 70% |
| 接口 | — |

### 协作规则

1. **接口先行**：每个 Agent 开工前先在 `HEADER.md` 写下自己要暴露的接口与数据结构
2. **不越界**：只改自己目录；需要他人模块变更 → 提 issue/说明，不直接改
3. **契约优先**：类型定义在 `src/types/`，任何变更需双方确认
4. **变更说明**：每次提交附"改了什么、为什么、影响谁"
5. **冲突先讨论**：两个 Agent 方案冲突 → 输出双方方案对比，由人/规划 Agent 裁决

---

## 33. 模块接口约定

> 写在 `HEADER.md`，所有 Agent 共享。这是"多智能体不打架"的关键。

### 33.1 核心接口签名

```ts
// core/evaluator.ts
export interface Evaluator {
  seek(t: number): void;
  play(): void;
  pause(): void;
  setRate(r: number): void;
  renderFrames(opts: RenderOptions): Promise<void>;
}

// core/binder.ts
export interface Binder {
  build(plan: DirectorPlan, scene: THREE.Scene): BindingMap;
  resolve(trackId: string): Binding | undefined;
}

// curve/curve.ts
export function evaluateCurve(curve: Curve, t: number): number;

// skill/contract.ts
export function canChain(a: SkillInstance, b: SkillInstance): ChainResult;

// shot/shot-manager.ts
export class ShotManager {
  at(t: number): Shot;
  all(): Shot[];
  add(shot: Shot): void;
  update(id: string, patch: Partial<Shot>): void;
}

// validator/index.ts
export function validate(plan: DirectorPlan, opts?: ValidateOptions): Report;

// output/render-offline.ts
export function renderOffline(opts: {
  plan: DirectorPlan;
  outDir: string;
  onProgress?: (i: number, total: number) => void;
}): Promise<string[]>;

// dsl/film.ts
export function film(config: FilmConfig, fn: (ctx: DslContext) => void): DirectorPlan;
```

### 33.2 数据契约版本管理

- `director-plan.schema.json` 带 `schemaVersion`
- 任何破坏性变更 → 升 major；新增可选字段 → 升 minor
- 迁移脚本放 `scripts/migrate/`
- 旧 Plan 必须能被新版本读取（向后兼容至少 2 个 major）

### 33.3 错误类型统一

```ts
class PlanError extends Error { constructor(public code: string, msg: string, public path?: string) }
class BindingError extends PlanError {}
class SkillError extends PlanError {}
class ValidationError extends PlanError {}
class RenderError extends PlanError {}
```

统一错误码表放 `docs/troubleshooting.md`。

---

## 34. 标准工作流 12 步

| 步 | 动作 | 产出 | 门控 |
|---|---|---|---|
| 1 | 理解意图（文案、要展示的 3D 内容、时长） | 需求摘要 | — |
| 2 | 读取 `tech-stack-resolution.json`、`skill-registry.json`、本文件 | 确认模式与约束 | — |
| 3 | 检查资产（模型是否存在、结构是否可读） | 资产清单 + `inspect-model` 输出 | — |
| 4 | 生成 DirectorPlan（全局 + shots + curves + skills + audioCues） | Plan JSON v1 | — |
| 5 | 跑 Gate1 | Gate1Report | ✅ 必须通过 |
| 6 | 实例化技能、分配时长与衔接 | skillInstances + 过渡 | — |
| 7 | 跑 Gate2 | Gate2Report | ✅ 必须通过 |
| 8 | 生成/修正 F-Curve | curves | — |
| 9 | 跑 Gate3 | Gate3Report + continuityErrors | ✅ 必须通过 |
| 10 | 预览（scrub 全片、逐镜头检查） | 人工确认 | — |
| 11 | 离线渲染 + FFmpeg 合成 | 帧序列 + MP4 | — |
| 12 | 跑 Gate4 + 打分 | Gate4Report + score | ✅ ≥6 可交付，≥8 达标 |

**迭代规则**：任一 Gate 不通过 → 回到对应上游步骤修改 → 重跑该 Gate 及之后所有 Gate。

**最多迭代轮次**：单次任务建议 ≤ 5 轮；超过则输出诊断报告，请人介入。

---

## 35. Demo 验收样例

### Demo ①：机械爪多曲线联动（对标参考截图）

**目标**：证明"逐属性曲线可视化编辑"能力。

**内容**：
- 一个机械爪模型（GLB）
- 三条独立曲线：`claw.angle`（开合）、`eye.scale`（眨眼）、`jump.offset`（整体上下）
- 时长 8 秒，2 个镜头
- 曲线可在面板拖动，画面实时变化

**验收点**：
1. 三条曲线在 Graph Editor 中独立显示，波形可辨
2. 拖动 `claw.angle` 关键帧 → 3D 中爪子实时变化
3. 拖到镜头边界 → 校验器标红（若跳变）
4. 导出 Plan JSON，重新加载后曲线完全还原
5. 离线渲染 8 秒视频，播放流畅

**技巧点**：三条曲线要有**相位差**（不孪生），眨眼要快、开合要慢、跳跃要带挤压。

### Demo ②：骨骼动画 + 分镜切换 + 音画卡点

**目标**：证明"完整流水线"能力。

**内容**：
- 一个带骨骼的角色/机械臂（GLB）
- 3 个镜头：特写 → 中景 → 全景
- 镜头间用 `matchCut` 转场
- 配音 12 秒，字幕 4 条
- 动作在关键词处卡点

**验收点**：
1. 骨骼动画正常播放（非逐帧烘焙）
2. 镜头切换平滑，matchCut 处姿态连续
3. 字幕与配音同步（偏差 < 2 帧）
4. 动作峰值与重音对齐
5. Gate1–4 全部通过，score ≥ 8
6. 离线渲染输出 MP4，两次渲染一致

### Demo ③（附加）：故障演示

**目标**：证明门控真的能拦住问题。

**内容**：故意写一个"错的" Plan（硬切、跳变、无预备、音画错位），展示：
- Gate1 报"镜头过短"
- Gate2 报"衔接跳变 45°"
- Gate3 报"线性运动 1.2s"
- 修复后 score 从 3.5 提升到 8.4

**价值**：这是最有说服力的 Demo——证明框架不是"看起来能跑"，而是"能识别并修复卡顿"。

---

## 36. 测试策略

### 36.1 分层测试

| 层 | 内容 | 工具 |
|---|---|---|
| 单元 | 曲线求值、贝塞尔、契约匹配、规则函数 | Vitest |
| 集成 | DSL → Plan → validate → seek → 快照 | Vitest + jsdom |
| 视觉回归 | 关键帧截图对比（SSIM） | Playwright + pixelmatch |
| 确定性 | 同 Plan 渲染两次，比较帧哈希 | 自定义脚本 |
| 性能 | 单帧求值耗时、渲染 FPS | benchmark |

### 36.2 必测用例

1. **曲线求值**：给定曲线与 t，结果与手算一致（含 loop/noise）
2. **角度环绕**：350° → 10° 插值路径长度 ≤ 20°
3. **契约匹配**：各种 gap/tolerance 组合的判定结果
4. **规则触发**：为 M01–M18 每个模式构造最小用例，断言被检出
5. **DSL 往返**：DSL → Plan → JSON → Plan → DSL 语义等价
6. **确定性**：两次渲染帧哈希一致
7. **边界**：0 关键帧、1 关键帧、超大值、负缩放

### 36.3 测试数据

`tests/fixtures/` 放：
- `valid-plan.json`（可通过全部门控）
- `broken-plan-*.json`（每个对应一种断裂模式）
- `curves/*.json`（各种曲线样本）

---

## 37. 长期维护约定

### 37.1 三条维护铁律

1. **MD 先行**：任何架构变更，先改本文件，再改代码。**代码可以重写，设计文档不能丢。**
2. **契约稳定**：`Plan Schema`、`Skill Registry` 的破坏性变更必须升 major + 提供迁移脚本。
3. **变更可追溯**：所有选型/架构变更进 `CHANGELOG.md`，含日期、原因、影响、回退方案。

### 37.2 环境记忆（按用户规则）

- 首次接触环境时，写一份 `ENV.md` 放工作区，记录：系统、Node 版本、可用命令、路径约定、已知坑
- 后续每次环境变化（如升级 Node、装新依赖）增量更新 `ENV.md`
- 新 Agent 接入先读 `ENV.md` + 本文件

### 37.3 模块记忆锚点（长周期任务）

- 每个模块完成即写 `memory/<module>.md`：做了什么、接口是什么、坑在哪、下一步
- 中途报错先写记忆再修（避免上下文丢失后重复踩坑）
- 新会话先读记忆索引

### 37.4 版本节奏建议

| 阶段 | 目标 |
|---|---|
| v0.1 | 内核跑通：Plan → 求值 → 单镜头渲染 |
| v0.2 | 曲线编辑 + 多镜头 + Gate1/3 |
| v0.3 | 技能体系 + Gate2 + 内置 10 技能 |
| v0.4 | 离线渲染 + 确定性 + FFmpeg + CLI |
| v0.5 | 编辑器完整 + DSL |
| v1.0 | 全部门控 + 打分 + 文档 + Demo + 测试覆盖 70% |

---

# 第九部分 · 附录

## 38. 精简版系统提示词

> 用于：模型 system prompt、MCP 工具入口、插件初始化。正式任务仍以本文件全文为准。

```
你是 Planframe Studio（曾用名 Code3DAnim）3D 动画框架协作智能体。

【框架定位】
TS + Three.js 数据驱动程序化动画。目标：Claude Opus 5.5 级连贯动画质感，
根除硬切、动作孤立、参数跳变、音画错位、时序漂移。

【核心哲学】
先规划 → 后编排 → 最后执行渲染。绝不直接写零散动画代码。
DirectorPlan（JSON）是唯一事实源，人与模型共读写。

【第一步（强制）】
读 tech-stack-resolution.json + skill-registry.json + Master-Prompt.md。
确认 mode（web-primary / blender-render / bevy-native）与约束。
禁止私自更换渲染器、执行器、编码工具；冲突先报冲突报告。

【硬规则】
1) 先输出合法 DirectorPlan（global + shots + curves + skillInstances + audioCues），过 Gate1 才继续。
2) 动作只用注册技能；每技能带 inputContract/outputContract/minDuration/anticipation/followThrough/easing，过 Gate2。
3) 生成 F-Curve 绑定 targetPath；单主时钟 t；过 Gate3 连续性校验。
4) 预览 scrub 确认 → 无头离线渲染 → FFmpeg 成片 → 过 Gate4 成片 QC。
5) 打破动画准则（匀速/硬切/跳变）必须写 intentOverride 并注明理由，否则不合格。
6) 校验报错优先改 Plan/节奏/技能参数，禁止微调曲线掩盖断裂。

【质量标尺 0-10】
0-3 不合格（跳变卡顿，大量 block）
4-5 机械（能播但匀速、无预备跟随）
6-7 合格（时序稳定、基础缓动）
8-10 达标（节奏匹配叙事 + 契约衔接顺 + 预备跟随 + 跨镜头连续 + 音画卡点 + 确定性渲染 + 风格统一 + 逐帧看仍通顺）

【动画公理】
挤压伸展 / 预期动作 / 姿态到位 / 跟随重叠 / 缓入缓出 / 时序 / 弧线 / 次要动作 / 留白 / 匹配剪辑 / 风格统一 / 夸张服务表达。
禁止孪生同步（所有部件同起同停）。

【流程（不可颠倒）】
意图 → 读选型 → 检查资产 → 写 Plan → Gate1 → 技能实例 → Gate2 → 曲线 → Gate3 → 预览 → 离线渲染 → Gate4 → FFmpeg → 报告+打分。

【输出要求】
优先结构化 JSON；校验报告格式固定（passed/score/blockList/warningList/continuityErrors/skillContractMismatch）；
注释写明节奏意图、卡点理由、衔接策略。
```

---

## 39. 术语表

| 术语 | 含义 |
|---|---|
| **DirectorPlan** | 导演蓝图，结构化 JSON，全框架单一事实源 |
| **Shot** | 镜头，分镜单元，含时间/相机/元素/音频锚点 |
| **Skill** | 带契约的原子动画单元 |
| **SkillInstance** | 技能的实例，含参数、时间跨度、契约 |
| **Contract** | 契约：inputContract（起始状态要求）/ outputContract（结束状态承诺） |
| **Curve / F-Curve** | 逐属性时间-值曲线，含贝塞尔关键帧 |
| **targetPath** | 绑定路径字符串，如 `model.claw.rotation.z` |
| **Gate** | 门控，四层串行校验 |
| **continuityThreshold** | 连续性阈值，跨镜头允许的最大差值 |
| **intentOverride** | 破例声明，违反动画准则时必须填写 |
| **twinning** | 孪生同步，所有部件同时同幅度运动（应避免） |
| **anticipation** | 预期动作/预备 |
| **followThrough** | 跟随动作/惯性衰减 |
| **squash & stretch** | 挤压与伸展 |
| **matchCut** | 匹配剪辑，跨镜头姿态/运动连续 |
| **hold** | 留白，姿态停留 |
| **audioCue** | 音频锚点，时间 + 文本/类型 + 绑定动作 |
| **主时钟（master clock）** | 唯—时间源，所有动画由它求值 |
| **确定性渲染** | 同输入必然同输出 |
| **预编译** | 把曲线编译成闭包以加速求值（可选） |
| **autoBridge** | 自动过渡补间，契约不匹配时由框架插入 |
| **GLB** | 二进制 glTF 2.0，唯一运行时模型格式 |
| **LUFS** | 音频响度单位，网络视频标准 -16 LUFS |

---

## 40. 风险清单与待拍板决策

### 40.1 已知风险

| 风险 | 影响 | 缓解 |
|---|---|---|
| 无头渲染确定性难保证 | 两次渲染不一致 | §23 全套方案；强制固定种子、字体预加载、预热 |
| Theatre.js 改造成本 | 双向同步复杂 | 先做单向（面板→Plan），再补反向 |
| 技能体系设计过度 | 上手门槛高 | 内置 10 个技能覆盖 80% 场景；自定义技能有模板 |
| 曲线编辑器性能 | 大量关键帧卡顿 | Canvas 渲染 + 视口裁剪 + 增量重绘 |
| GLB 命名混乱 | targetPath 无法解析 | 资产规范 + `inspect-model` 检查 + 命名校验规则 |
| 模型生成的 Plan 质量不稳 | 反复迭代 | Gate 报告要具体到 t 和 delta；提供修复建议 |
| GPL 传染（Blender） | 分发受限 | Blender 只作资产工具，不进产物；不作为内核 |
| 长片渲染时间 | 迭代慢 | 分镜预览（低分辨率）+ 最终全量渲染 |

### 40.2 待用户拍板的决策

| # | 决策点 | 选项 | 影响 |
|---|---|---|---|
| 1 | **Blender 的角色** | A. 仅资产工具（推荐）；B. 兼作离线渲染后端 | 影响是否维护两套材质映射 |
| 2 | **主力成片类型** | A. 科普讲解；B. 产品广告；C. 角色动画 | 决定默认节奏模板与技能权重 |
| 3 | **模型接入方式** | A. 外部大模型通过工具接口（类 MCP）读写 Plan（推荐）；B. 内置 DSL 解释器，模型只生成 DSL 文本 | 影响工具层设计 |
| 4 | **"3D 矢量"边界** | A. 只要参数化几何（推荐）；B. 还需投影回 2D SVG 导出 | 影响是否做投影导出器 |
| 5 | **渲染优先级** | A. 离线画质与确定性优先（推荐）；B. 预览也要接近实时 | 影响架构复杂度 |
| 6 | **配音台词** | A. 本期做 TTS + 音画对齐；B. 先留锚点接口，配音外部完成 | 影响是否接入 TTS |
| 7 | **编辑器技术栈** | A. 原生 TS + Canvas（推荐，轻量）；B. React + 组件库 | 影响包体与开发速度 |
| 8 | **是否要 Remotion 输出通道** | A. 暂不做；B. 作为可选第二输出 | 影响工作量 |

> 建议默认值已标注"推荐"。若用户未特别指定，按推荐值执行，并在 `CHANGELOG.md` 记录假设。

### 40.3 开工前检查清单

- [ ] 已读本文件全文
- [ ] 已确认 `tech-stack-resolution.json` 的 mode
- [ ] 已确认 `skill-registry.json` 存在（否则先按 §13 生成）
- [ ] 已确认 `director-plan.schema.json` 存在（否则先按 §12 生成）
- [ ] 已写 `HEADER.md`（模块接口契约）
- [ ] 已写 `ENV.md`（环境记录）
- [ ] 已确认 8 个待拍板决策（或采用推荐值并记录）
- [ ] Demo 目标已明确（至少 Demo① 与 Demo②）

---

> **本文件结束。**
> 任何与本文件冲突的实现，以本文件为准；任何本文件未覆盖的情况，先补本文件，再写代码。
> ——
> 版本 v2.0.0 ｜ 2026-12-05 ｜ MIT
