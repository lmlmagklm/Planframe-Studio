# CHANGELOG

遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 SemVer。

## [0.4.0] - 2026-12-05

首个公开版本（对应 Master Prompt 路线图的 v0.1 → v0.4 合并交付）：

- `src/types`：DirectorPlan / Shot / Curve / SkillInstance / Report 全部类型定义
- `src/core`：主时钟、绑定解析器、Plan 加载器、时间求值执行器（L1–L3）
- `src/curve`：F-Curve 数据结构、三次贝塞尔求值、loop/noise/offset 修改器、RDP 曲线简化
- `src/skill`：技能注册表、契约匹配（canChain，含角度环绕）、10 个内置技能生成器
- `src/shot`：分镜管理、转场混合、元素显隐
- `src/validator`：Gate1–Gate4 串行门控 + 打分算法 + M01–M18 断裂模式检测
- `src/dsl`：`film/shot/use/curve/audio` DSL，编译产物即 DirectorPlan
- `src/output`：无头离线渲染编排、FFmpeg 封装、确定性保障
- `cli`：`code3d validate / compile / render / inspect`
- `tests`：曲线求值、角度环绕、契约匹配、M01–M18 检出、DSL 往返等单元测试
- `demos/01-claw-wave`：机械爪多曲线联动 Plan（对应 Master Prompt Demo①）

### 假设记录（§40.2 决策，均取推荐值）

1. Blender 仅作资产工具，不作运行时内核。
2. 主力成片类型：科普讲解。
3. 模型接入：外部智能体通过工具接口读写 Plan JSON（本 CLI 即该接口的第一实现）。
4. "3D 矢量" = 参数化几何，不做 SVG 投影导出。
5. 离线画质与确定性优先。
6. 配音：本期只保留 audioCue 锚点接口，TTS 外部完成。
7. 编辑器：原生 TS + Canvas（v0.5 路线，本期不含完整编辑器）。
8. Remotion 输出通道：暂不做。

## [0.4.1] - 2026-12-05

调研吸收记录（不构成代码变更，仅沉淀证据与差异定位）：

- 新增 §7.2 A14：onetake（feitangyuan/onetake，PolyForm Noncommercial 1.0，约 4.5k stars）。
- **不采用理由**：许可证与 MIT 底座不兼容；其路线（单 HTML 纯函数）无数据契约层，属 §3.4 诊断的"直接写动画代码"形态的高级版。
- **已吸收三点**（排入后续版本，本期仅记录）：
  1. oracle 概念 —— 与 Gate4 同构，作为成片 QC 的对照设计；
  2. boundary carry vs replace 评分 —— 量化 M01 边界跳变的口径参考；
  3. 实测速度曲线的运动库 —— 技能参数标定方法参考（当前技能为纯参数生成，无数值标定层）。
- 影响范围：仅 `Master-Prompt.md` §7.2 / §7.7 与本文档。

## [0.4.2] - 2026-12-05

更名：Code3DAnim → **Planframe Studio**。

- npm 包名：`code3danim` → `planframe-studio`；DSL 引用 `@code3danim/dsl` → `@planframe/dsl`。
- CLI：`bin` 新增 `planframe`，保留 `code3d` 别名兼容。
- Schema `$id`：`code3danim.dev` → `planframe.dev`。
- 展示名（README / Master-Prompt / docs / fixtures 的 author 字段）全部更新；历史名称保留在 Master-Prompt 顶部"更名记录"中。
- 影响范围：无行为变更，纯重命名；所有测试不受影响。
