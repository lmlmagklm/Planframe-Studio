# HEADER —— 模块接口契约总览

> 所有模块共享的接口约定（Master-Prompt §33）。多智能体协作时：接口先行、不越界、契约优先。

## 核心接口

```ts
// core/evaluator.ts
	createEvaluator(opts: { plan, bindings, scene: SceneAdapter }): Evaluator
// Evaluator: seek(t) / play() / pause() / setRate(r) / frames({fps, from, to})

// core/binder.ts
buildBindingMap(curves: Curve[], ctx: { roots }): BindingMap
resolvePath(path: string, ctx): Binding

// curve/curve.ts
evaluateCurve(curve: Curve, t: number): number   // 纯函数，确定性

// skill/contract.ts
canChain(a: SkillInstance, b: SkillInstance, angularAttrs?): ChainResult

// shot/shot-manager.ts
class ShotManager { at(t): Shot; all(): Shot[]; add(shot); update(id, patch); neighbors(id) }

// validator/index.ts
validate(plan, opts?): Report   // passed / score / gates / blockList / warningList / continuityErrors / skillContractMismatch

// output/render-offline.ts
renderOffline({ plan, outDir, session, fps?, onProgress? }): Promise<{ frames, hashes }>

// output/ffmpeg.ts
mux({ fps, framesPattern, audioFile?, outFile, crf?, subtitleFile? }): Promise<void>

// dsl/film.ts
film(config, fn): DirectorPlan
```

## 数据契约版本管理

- `director-plan.schema.json` 带 `schemaVersion`，破坏性变更升 major，向后兼容至少 2 个 major。
- 错误类型统一在 `src/types/index.ts`（PlanError / BindingError / SkillError / ValidationError / RenderError）。

## 错误码表

见 docs/troubleshooting.md。
