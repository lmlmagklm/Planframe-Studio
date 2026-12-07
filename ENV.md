# ENV —— 环境记录（新 Agent 接入先读本文件 + Master-Prompt.md）

- 系统：Linux（开发镜像），Node v20.20.2，npm 11.19.0
- TypeScript 5.6+，Vitest 2.1，tsx 4.19
- FFmpeg 5.1（渲染管线依赖，PATH 中需可执行）
- 无头渲染可选依赖：playwright（`npm i -D playwright && npx playwright install chromium`）
- 路径约定：Plan JSON 放项目根或 demos/；帧序列输出到 `<plan目录>/frames/`
- 已知坑：
  - `/mnt/agents` 挂载不支持符号链接，node_modules 必须在本地文件系统上安装
  - 渲染页必须 `preserveDrawingBuffer: true` 才能 `canvas.toDataURL` 抓帧
  - 字体必须 `document.fonts.ready` 后再开始离线渲染（否则回退字体导致帧间抖动）
