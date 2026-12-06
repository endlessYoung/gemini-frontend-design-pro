# gemini-frontend-design-pro

**简体中文** | [English](./README.en.md)

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Upstream: Google Gemini](https://img.shields.io/badge/upstream-gemini--frontend--design%20v1.0.0-4285F4.svg)](https://github.com/google-gemini/demolab)
[![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-d97757.svg)](./SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/endlessYoung/gemini-frontend-design-pro.svg?style=social)](https://github.com/endlessYoung/gemini-frontend-design-pro)

**基于 Google `gemini-frontend-design` 的工程化增强版前端设计 Agent Skill：引入仓库事实预读、Grill-me 决策树问询、`FRONTEND-SPEC` 五维硬门禁与滚轮三维物理动效编排。**

`gemini-frontend-design-pro` 不以单轮提示词直接盲写页面，而是先静默读取项目代码与数据结构，通过 1–2 轮前沿决策树与开发者收敛组合规则与设计原语，在锁定可执行 `FRONTEND-SPEC` 门禁后再进入编码与视觉验收。

[快速开始](#快速开始) · [效果展示](#效果展示) · [控制变量对照](#控制变量对照) · [工作原理](#工作原理) · [设计原语与门禁](#设计原语与门禁) · [目录结构](#目录结构)

![Grill-me + FRONTEND-SPEC 闭环工作流](./showcase/grill-spec-loop.png)

## 为什么需要 gemini-frontend-design-pro？

原版 `gemini-frontend-design`（Apache-2.0, Google Gemini）在字号上限、WCAG 对比度、禁用装饰噪音方面建立了优秀的底线规范，但在真实工程落地中仍存在四类高频痛点：

- **仓库事实预读（Facts vs. Decisions）** — 提问前先自动扫描 `package.json`、CSS/Tailwind 令牌与后端数据模型，客观事实直接读代码，主观取舍才交由开发者拍板，避免脱离业务的泛化占位图表。
- **Grill-me 前沿决策树** — 将开放式或混合风格诉求收敛为 1–2 轮带推荐项的单选决策；当出现多风格竞争时，强制锁定 `shared / switched / layered / split` 四选一组合契约。
- **五维 `FRONTEND-SPEC` 硬门禁** — 编码前必须先冻结色彩对比度、排印阶梯、几何边界、空间归属与动效分镜五维契约，经确认后才允许生成业务组件，消除长页面跨区块视觉漂移。
- **几何表面一致性锁 & 原型豁免** — 严格三选一锁定圆角族（`0px` / `6·10px` 同心圆角 / 胶囊）与边界语法（暴露式 `1px` 网格 / 顶部微内高光 / 浅色调纸），并针对开发者工具与高密度遥测台提供受控等宽与 `12px` 紧凑字号豁免。
- **滚轮驱动三维 / 物理动效编排** — 拒绝泛化淡入淡出，将 `320vh–420vh` 锁屏滚动进度直接映射为镜头缩放、三维偏航旋转、光学/声学分层爆炸、光圈收敛、日照阴影或高并发显存矩阵压力曲线。
- **渐进加载结构** — `SKILL.md` 保持精简入口，详细协议与模板拆分为 `references/` 按阶段按需读取，降低首轮上下文负载。

## 快速开始

### 1. 安装 Skill

将仓库克隆到你的 AI 编码 Agent（Claude Code / Cursor / Antigravity / Codex 等）的全局或项目级 Skill 目录：

```bash
# 全局安装（推荐）
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.agents/skills/gemini-frontend-design-pro

# 或同步安装至 Claude Code 技能目录
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.claude/skills/gemini-frontend-design-pro
```

### 2. 本地运行内置交互示例

`examples/` 下提供 7 个**零外部依赖**的单文件交互页面，直接用浏览器双击打开或通过本地静态服务访问即可体验滚轮拆解、实时曲线与遥测联动：

```bash
cd gemini-frontend-design-pro
npx serve examples
```

### 3. 在 Agent 对话中调用

```text
使用 gemini-frontend-design-pro 为当前仓库的推理监控页进行重构。
先预读后端接口字段与样式配置，按 Grill-me 流程分轮确认，输出 FRONTEND-SPEC 获批后再写代码。
```

> [!NOTE]
> `gemini-frontend-design-pro` 是面向 AI 编码 Agent 的指令与契约体系（Agent Skill）。它依赖宿主 Agent 执行文件预读、交互问询、代码生成与浏览器视觉验收。

## 效果展示

以下 7 个示例均基于本 Skill 的设计原语与滚轮动效编排规范生成，源码位于 [`examples/`](./examples/)：

### 新增完整流程实测：ABYSS-4000 深海载人潜器下潜控制台

经完整 **Stage 0 预读 → Stage 1 Grill-me → Stage 2 `FRONTEND-SPEC` 门禁 → Stage 3 桌面/移动双视口验收** 生成：`380vh` 锁屏滚轮驱动 `0m → 4000m` 下潜，联动 Ti-6Al-4V 耐压球壳半剖应力环、120kHz 主动声呐海底扫描、温盐深（CTD）与 SOFAR 声速剖面，滚到底部自然交接至同色盘 `1px` 工程规格账本（[`abyss4000-submersible.html`](./examples/abyss4000-submersible.html)）。

![ABYSS-4000 深海载人潜器下潜控制台](./showcase/demo8-abyss4000.gif)

| 光学硬件三维锁屏叙事 | 零 Hero 瑞士建筑光影 | 精密 DevTool 拓扑→球体 |
| --- | --- | --- |
| `pinned_scroll_stage` · `420vh` 镜头缩放/旋转/9 组拆解/光圈收敛 | `content_direct` · 瑞士编辑部头版 + `320vh` 中庭日照阴影 | `concentric_6_12` + 顶部微内高光 · DAG 构筑变形 3D 边缘地球 |
| ![AETHER 电影镜头](./showcase/demo5-aether.gif) | ![MONOLITH 建筑光影](./showcase/demo2-monolith.gif) | ![RAYLINE 开发者工具](./showcase/demo3-rayline.gif) |
| [`aether-cinema-lens.html`](./examples/aether-cinema-lens.html) | [`monolith-museum.html`](./examples/monolith-museum.html) | [`rayline-devtool.html`](./examples/rayline-devtool.html) |

| 瑞士工业 0px 声学蓝图 | Grill-me 实测一：CHRONO-65 | Grill-me 实测二：INFER-BENCH |
| --- | --- | --- |
| `zero_0px` + `exposed_1px_grid` · 双卷盘 + 24 档旋钮 + 3D FFT | `layered` 共享骨架 · 五层声学内胆滚轮拆解 + 实时力程曲线 | `content_direct` + 仓库预读 · 256 块 PagedAttention 矩阵 + Logprobs |
| ![FIELD-04 工业声学](./showcase/demo4-field04.gif) | ![CHRONO-65 机械键盘](./showcase/demo6-chrono65.gif) | ![INFER-BENCH 推理监控](./showcase/demo7-inferbench.gif) |
| [`field04-industrial.html`](./examples/field04-industrial.html) | [`chrono65-layered.html`](./examples/chrono65-layered.html) | [`inferbench-telemetry.html`](./examples/inferbench-telemetry.html) |

## 控制变量对照

为验证 Grill-me 与 `FRONTEND-SPEC` 门禁的真实增量收益，以下两组对照**严格控制变量**：A 组与 B 组均开启同一套 `gemini-frontend-design` 基础规范并共享完全一致的色盘基调，唯一变量是“编码前是否经过仓库预读、两轮 Grill-me 问询与 `FRONTEND-SPEC` 门禁”。

### 案例一：混合诉求消解（CHRONO-65 机械键盘）

- **问询过程**：[查看两轮真实问询与收敛记录](./showcase/grill-transcript-chrono.png)
- **对照结果**：A 组因未锁定组合契约，退化为静态俯视图 + 三张纯文字轴体卡；B 组锁定 `layered` 后在同一骨架内实现五层滚轮拆解与实时力程曲线联动。

![CHRONO-65 控制变量 A/B 对照](./showcase/compare-chrono65.png)

### 案例二：仓库事实预读重构监控台（INFER-BENCH）

- **问询过程**：[查看仓库事实预读与两轮问询记录](./showcase/grill-transcript-infer.png)
- **对照结果**：A 组因未预读后端接口，输出通用概览横幅 + 总显存进度条 + 单轨折线；B 组预读 `PagedAttention` 与 `Logprobs` 并获批 `12px` 等宽遥测豁免后，直出 256 块物理显存矩阵与双轨波形。

![INFER-BENCH 控制变量 A/B 对照](./showcase/compare-inferbench.png)

## 工作原理

完整执行链路分为四个强制阶段：

1. **Stage 0 · Repo Fact Pre-Read（静默事实预读）** — 扫描依赖、样式令牌、字体管线与领域数据字段，不拿客观事实反问用户。
2. **Stage 1 · Grill-me Frontier Interview（前沿决策树）** — 分 1–2 轮呈现无阻塞的高影响选项（首选项附 `(Recommended)`），对模糊回答追问一次并锁定组合契约。
3. **Stage 2 · `FRONTEND-SPEC` Hard Stop Gate（五维规格门禁）** — 编译输出色彩、排印、几何边界、空间归属与动效分镜契约，获人工确认后解锁编码。
4. **Stage 3 · Code & Visual Audit（实现与渲染验收）** — 按锁定原语实现页面与交互动效，并通过桌面端（首屏 + 滚动关键帧）与移动端（`390×844`）截图检查文字裁切与对比度。

## 设计原语与门禁

| 维度 | 核心规则 | 对应参考文档 |
| --- | --- | --- |
| **多风格组合契约** | `shared` / `switched` / `layered` / `split` 四选一，禁止无规则混拼 | [`references/grill-protocol.md`](./references/grill-protocol.md) |
| **五维 SPEC 门禁** | YAML 契约涵盖 `repo_facts`、`architecture`、`color`、`typography`、`geometry`、`motion` | [`references/frontend-spec-template.yaml`](./references/frontend-spec-template.yaml) |
| **几何表面一致性锁** | 圆角族三选一（`0px` / `6·10px` / `16·999px`）+ 边界语法三选一 + 原型豁免 | [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) |
| **滚轮与物理动效** | `320vh–420vh` 锁屏舞台、阻尼 `rAF` 插值、物理分段关键帧与 `reduced-motion` 回退 | [`references/motion-choreography.md`](./references/motion-choreography.md) |

## 目录结构

```text
gemini-frontend-design-pro/
├── SKILL.md                              # Agent Skill 渐进加载主入口
├── README.md                             # 简体中文说明文档
├── README.en.md                          # English README
├── LICENSE                               # Apache-2.0 开源协议
├── NOTICE                                # 上游 Google Gemini 归属声明
├── references/
│   ├── grill-protocol.md                 # 仓库预读与 Grill-me 决策树协议
│   ├── frontend-spec-template.yaml       # 五维 FRONTEND-SPEC 硬门禁模板
│   ├── surface-geometry-lock.md          # 圆角族、边界语法与风格原型豁免
│   └── motion-choreography.md            # 锁屏滚轮分镜与三维物理动效规范
├── examples/                             # 7 个零依赖可运行 HTML 交互示例
└── showcase/                             # 流程架构图、问询记录、A/B 对照与交互动图
```

## 致谢与协议

- 本项目基于 Google Gemini 开源的 [`gemini-frontend-design`](https://github.com/google-gemini/demolab)（v1.0.0, Apache-2.0）进行架构扩展与工程化增强，详见 [`NOTICE`](./NOTICE)。
- 遵循 [Apache License 2.0](./LICENSE) 开源发布。
