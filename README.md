# Planframe Studio

**面向 AI 协作的、规划驱动的 3D 程序化动画底座。**（曾用名 Code3DAnim，2026-12-05 更名）

TypeScript + Three.js。数据驱动、确定性渲染、契约化技能、四层串行门控。
目标：对齐 Claude Opus 5.5 级别的程序化动画质感——连贯、有叙事节奏、动作逻辑自洽、跨镜头连续、音画卡点精准。

> Manim 是"数学讲解动画"，Remotion 是"网页逐帧视频"，Blender 是"全能 3D 套件"，
> Planframe Studio 是"**面向 AI 协作的、规划驱动的 3D 程序化动画底座**"——差异点在 DirectorPlan 这一层与四层门控。

## 为什么不是"直接写动画代码"

直接写 tween 的模型会分别写 4 段动画各自 `duration: 1`，四段之间没有状态继承、部件孪生同步起停、跳起没有下蹲预备、台词说完了画面才开始动——这就是"卡顿感"。

Planframe Studio 的解法是：**先规划 → 后编排 → 最后执行渲染**。

- **DirectorPlan**（JSON）是单一事实源：全局参数 + 分镜 + 逐属性 F-Curve + 技能实例 + 音频锚点。人、AI、可视化面板读写同一份数据。
- **技能 = 带契约的原子动画单元**：声明 `inputContract` / `outputContract` / `minDuration` / `anticipation` / `followThrough`。两个技能串联时先比对契约——匹配直接接、容差内 autoBridge、超容差阻断。这是治卡顿的核心机制。
- **四层串行门控**：Gate1 导演规划 → Gate2 技能实例 → Gate3 曲线连续性 → Gate4 成片 QC。不通过禁止进入下一阶段；校验报错优先改 Plan/节奏/技能，禁止微调曲线掩盖断裂。
- **18 种断裂模式识别库（M01–M18）**：边界跳变、角度绕远路、孪生同步、匀速直线、预备缺失、音画错位……每种模式有检测方法与修复动作。
- **确定性渲染**：单主时钟、绝对时间步进、固定 PRNG 种子、字体预加载、着色器预热——同输入必同输出，否则无法迭代定位。

## 快速开始

```bash
npm install
npm test                    # 46 个单元测试
npm run typecheck

# 像调用编译器一样调用框架（这也是 AI 智能体的主入口）：
npx tsx cli/main.ts validate demos/01-claw-wave/plan.json     # 门控校验 + 打分
npx tsx cli/main.ts compile  demos/01-claw-wave/film.ts -o plan.json   # DSL → Plan
npx tsx cli/main.ts render   plan.json -o out.mp4             # 无头渲染 + FFmpeg（需 playwright）
npx tsx cli/main.ts inspect  model.glb                        # 模型结构（写 targetPath 前必读）
```

用 DSL 写一部片子（编译产物就是 DirectorPlan）：

```ts
import { film } from "planframe-studio/dsl";

export default film({ fps: 30, size: [1920, 1080], duration: 12 }, ({ shot, use, audio, camera }) => {
  camera({ id: "closeup", position: [1.2, 1.0, 2.0], target: [0, 0.6, 0], fov: 35 });

  shot("s1", { cam: "closeup", note: "机械爪特写" }, () => {
    const cw = use("clawWave", { target: "arm.claw", amplitude: 45, frequency: 1, duration: 2.4 });
    audio.cue({ t: 0.6, type: "dialogue", text: "机械爪", bind: cw.id });
  });
});
```

## 仓库结构

```
├── Master-Prompt.md            # 设计圣经（顶层事实源，先读它）
├── tech-stack-resolution.json  # 技术选型决议（AI 进入框架的第一读取对象）
├── director-plan.schema.json   # DirectorPlan JSON Schema
├── skill-registry.json         # 技能契约注册表
├── src/
│   ├── types/                  # 全部数据契约
│   ├── core/                   # 主时钟 / 绑定解析器 / Plan 加载器 / 时间求值器
│   ├── curve/                  # F-Curve：贝塞尔求值 / 修改器 / RDP 简化
│   ├── skill/                  # 注册表 / 契约匹配 / 10 个内置技能生成器
│   ├── shot/                   # 分镜管理 / 转场混合 / 元素显隐
│   ├── validator/              # Gate1–4 + 打分算法
│   ├── output/                 # 无头渲染编排 / FFmpeg / 确定性保障
│   ├── renderer/               # Three.js 场景封装（可选，核心链路不依赖）
│   └── dsl/                    # film/shot/use/curve/audio
├── cli/                        # planframe（别名 code3d）validate / compile / render / inspect
├── demos/01-claw-wave/         # 机械爪多曲线联动（score 9.9）
├── tests/                      # 单元测试 + fixtures
└── docs/                       # architecture / skill-authoring / troubleshooting
```

## 状态与路线

当前 v0.4：内核、曲线、技能、门控、DSL、CLI 全部可用并有测试覆盖（46 tests）。
路线图（详见 Master-Prompt §37.4）：v0.5 完整可视化编辑器（原生 TS + Canvas），v1.0 全部门控 + 三个 Demo + 测试覆盖 70%。

## 协议

MIT（见 LICENSE）。Blender 仅作资产工具，不进产物，规避 GPL 传染。
