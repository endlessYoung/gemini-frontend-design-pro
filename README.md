# gemini-frontend-design-pro

**简体中文** | [English](./README.en.md)

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Upstream: Google Gemini](https://img.shields.io/badge/upstream-gemini--frontend--design%20v1.0.0-4285F4.svg)](https://github.com/google-gemini/demolab)
[![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-d97757.svg)](./SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/endlessYoung/gemini-frontend-design-pro.svg?style=social)](https://github.com/endlessYoung/gemini-frontend-design-pro)

这是一个基于 Google 开源前端设计技能 `gemini-frontend-design`（v1.0.0, Apache-2.0）扩展而来的 Agent Skill。项目在保留原版基础视觉红线（字号档位限制、WCAG 对比度底线、剔除冗余装饰）的基础上，补齐了实际前端工程中常见的四个缺口：仓库上下文预读、决策树前置问询、前端设计原语规格门禁，以及滚轮与三维物理动效编排规范。

[快速开始](#快速开始) · [示例展示](#示例展示) · [控制变量对照](#控制变量对照) · [执行流程](#执行流程) · [规范模块](#规范模块) · [目录结构](#目录结构)

![Grill-me 与 FRONTEND-SPEC 执行闭环](./showcase/grill-spec-loop.png)

## 解决什么问题

原版 `gemini-frontend-design` 对单次静态页面的基础观感有明显帮助，但直接用于复杂业务页面或既有代码库时，通常会遇到以下四类问题：

1. **脱离项目上下文**：模型在不了解现有接口字段和样式配置的情况下直接生成页面，监控台容易退化成通用的百分比进度条和占位折线图。本仓库要求 Agent 在提问前先静默读取 `package.json`、CSS/Tailwind 变量以及后端数据结构，客观事实直接从代码中获取，不再反复询问开发者。
2. **复合需求缺少消歧机制**：当需求同时包含多种展示目标（例如既要三维滚轮拆解，又要同屏对比参数曲线）时，单轮生成往往会退化为静态图加文字卡片列表。本仓库引入 Grill-me 决策树，在编码前用 1 到 2 轮带推荐项的单选问题锁定组合规则（`shared`、`switched`、`layered`、`split` 四选一）。
3. **长页面跨区域样式漂移**：首屏观感尚可，但滚到下半屏后卡片圆角、边框粗细或字号档位容易变形。本仓库在编码前增加 `FRONTEND-SPEC` 确认环节，将色彩对比度、排印阶梯、唯一圆角族（`0px`、`6/10px` 同心圆角或胶囊系）与唯一边界语法提前冻结，全页强制复用同一套 CSS 变量。
4. **缺少高密度场景豁免与动效标准**：针对开发者工具、工业遥测等高频值守界面，明确了等宽字体与第 4 档 `12px` 紧凑数据字号的显式豁免条件；针对产品展示页，提供了 `320vh–420vh` 锁屏滚轮阶段映射与三维 Canvas/SVG 动效编写规范。

## 快速开始

### 安装 Skill

将仓库克隆到你使用的 AI 编码工具（如 Claude Code、Cursor、Antigravity、Codex 等）的技能目录即可：

```bash
# 克隆到通用 Agent Skills 目录
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.agents/skills/gemini-frontend-design-pro

# 如果使用 Claude Code，可克隆至对应目录
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.claude/skills/gemini-frontend-design-pro
```

### 在本地查看内置示例

`examples/` 目录下包含 7 个单文件 HTML 交互示例，不依赖任何外部 CDN 或构建工具，用浏览器直接打开文件，或通过本地静态服务预览即可：

```bash
cd gemini-frontend-design-pro
npx serve examples
```

### 在对话中使用

安装完成后，在编写或重构前端页面时直接指明使用该 Skill：

```text
请使用 gemini-frontend-design-pro 重构当前项目的推理监控页。
先扫描仓库里的接口字段和样式配置，再分轮确认布局与设计原语，输出 FRONTEND-SPEC 确认后再写代码。
```

> [!NOTE]
> 本项目是一套面向 AI 编码 Agent 的设计规范与工作流技能（Agent Skill），文件读取、交互问询、代码编写与多视口截图验收均由宿主 Agent 完成。

## 示例展示

### ABYSS-4000 深海载人潜器下潜控制台

该示例按仓库完整流程（事实预读、Grill-me 决策确认、`FRONTEND-SPEC` 锁定、桌面与 `390×844` 移动端渲染复检）生成。页面采用 `380vh` 锁屏滚轮轨道驱动 `0m → 4000m` 下潜过程，联动展示 Ti-6Al-4V 耐压钛球壳的三维偏航与半剖应力环、`120kHz` 主动声呐海底地形扫描，以及右侧温盐深（CTD）和 SOFAR 声速剖面，滚至底部后自然衔接同色盘 `1px` 分隔线工程规格账本。

源码文件：[`examples/abyss4000-submersible.html`](./examples/abyss4000-submersible.html)

![ABYSS-4000 深海载人潜器下潜控制台](./showcase/demo8-abyss4000.gif)

### 其他场景示例

| 光学硬件三维锁屏展示 | 零首屏横幅瑞士建筑光影 | 开发者工具 DAG 与边缘节点地球 |
| --- | --- | --- |
| `420vh` 滚轮控制镜头缩放、旋转、9 组镜片拆解与光圈收缩 | 取消大横幅直入瑞士编辑部头版，`320vh` 滚轮模拟中庭日照阴影 | `6/12px` 同心圆角与顶部微内高光，DAG 拓扑过渡到 3D 旋转地球 |
| ![AETHER 电影镜头](./showcase/demo5-aether.gif) | ![MONOLITH 建筑光影](./showcase/demo2-monolith.gif) | ![RAYLINE 开发者工具](./showcase/demo3-rayline.gif) |
| [`aether-cinema-lens.html`](./examples/aether-cinema-lens.html) | [`monolith-museum.html`](./examples/monolith-museum.html) | [`rayline-devtool.html`](./examples/rayline-devtool.html) |

| 瑞士工业 0px 声学蓝图 | CHRONO-65 机械键盘分层联动 | INFER-BENCH 推理监控台 |
| --- | --- | --- |
| `0px` 直角与暴露式 `1px` 网格，含双卷盘、24 档旋钮与 3D FFT 频谱 | `layered` 共享骨架，左屏五层滚轮拆解联动右屏轴体力程曲线 | 预读仓库指标后直出 256 块 PagedAttention 显存矩阵与 Logprobs |
| ![FIELD-04 工业声学](./showcase/demo4-field04.gif) | ![CHRONO-65 机械键盘](./showcase/demo6-chrono65.gif) | ![INFER-BENCH 推理监控](./showcase/demo7-inferbench.gif) |
| [`field04-industrial.html`](./examples/field04-industrial.html) | [`chrono65-layered.html`](./examples/chrono65-layered.html) | [`inferbench-telemetry.html`](./examples/inferbench-telemetry.html) |

## 控制变量对照

为了检验 Grill-me 问询与 `FRONTEND-SPEC` 门禁的实际效果，下面两组测试严格控制了变量：A 组与 B 组开启完全相同的 `gemini-frontend-design` 基础规则并使用同一套色盘，区别仅在于编码前是否经过仓库事实预读、两轮问询与规格确认。

### 案例一：CHRONO-65（混合诉求收敛）

- 问询与收敛记录：[`showcase/grill-transcript-chrono.png`](./showcase/grill-transcript-chrono.png)
- 结果对比：A 组因未提前确定组合方式，退化为上方静态俯视图加下方三张文字参数卡；B 组锁定 `layered` 组合契约后，在同一套骨架内完成了五层声学内胆滚轮拆解与实时力程曲线的联动。

![CHRONO-65 控制变量对照](./showcase/compare-chrono65.png)

### 案例二：INFER-BENCH（仓库事实预读）

- 问询与收敛记录：[`showcase/grill-transcript-infer.png`](./showcase/grill-transcript-infer.png)
- 结果对比：A 组因未读取后端遥测结构，输出了通用概览横幅、显存总百分比进度条和单轨折线；B 组在预读 `PagedAttention` 与 `Logprobs` 字段并获批 `12px` 等宽字号豁免后，直接映射为 256 块物理显存矩阵与双轨波形。

![INFER-BENCH 控制变量对照](./showcase/compare-inferbench.png)

### v1.1.0 升级对比（独立 `evals` 分支冒烟回归）

相比 `v1.0.0`，`v1.1.0` 将核心 5 份规范文件从 400 行精简至 **348 行**（`-13%`），拆清了独立的编码实现与 Visual QA 阶段，去除了 YAML 模板中的暗灰/橙色硬编码偏置，并补齐了 2 轮自动修复上限与 5 行控制台检查脚本。

在不污染主分支的独立 [`evals`](https://github.com/endlessYoung/gemini-frontend-design-pro/tree/evals) 分支中，通过无头 Chrome 在 `1280×720` 与 `390×844` 双视口实测了模板去偏置（T2 白色陶瓷硬件页）与既有项目重构（T4 浅蓝告警台）：`v1.1.0` 消除了暗色偏置与既有令牌覆写，移动端横向溢出从 `+89px` / `+514px` 降至 **`0px`**（完整报告与对比图见 [`evals/results/smoke-report-v1.1.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/smoke-report-v1.1.0.md)）。

## 执行流程

`SKILL.md` 采用渐进加载结构，入口文件负责主流程编排，详细规则拆放在 `references/` 中按阶段读取（仅改单处文案或局部 Bug 且不涉及新区块/新令牌时，直接遵循 Stage 3 规范跳过前两步）：

1. **Stage 0 · 仓库事实预读**：静默检查项目框架、样式变量、字体配置与真实业务数据结构，区分“客观事实”与“主观取舍”，既有项目令牌默认保留。
2. **Stage 1 · Grill-me 前沿问询**：按依赖关系分 1 到 2 轮提出无阻塞的高影响选项，每项给出基于项目事实的推荐值；遇到模糊的多风格合并诉求时追问一次，锁定具体组合模式。
3. **Stage 2 · `FRONTEND-SPEC` 唯一硬门禁**：将确认结果整理为 50 行以内的五维 YAML 规格书（仅保留 2 个封闭豁免开关），经人工确认后再进入编码。
4. **Stage 3 · 编码实现**：严格复用 `:root` / `@theme` 令牌实现页面，落实单一圆角族、单一边界语法与动效规范，不引入禁止装饰。
5. **Stage 4 · Visual QA 渲染验收**：有浏览器工具时检查桌面（首屏及滚动关键帧）与移动端（`390×844`）渲染，并用 5 行控制台脚本核查横向溢出与报错，发现缺陷按 `Fix → Recheck` 最多自动修复 **2 轮**；无浏览器工具时诚实声明跳过视觉验收。

## 规范模块

| 模块 | 主要内容 | 文件路径 |
| --- | --- | --- |
| 问询与组合协议 | 事实与决策分离原则、前沿问询节奏、`shared / switched / layered / split` 组合规则 | [`references/grill-protocol.md`](./references/grill-protocol.md) |
| 前端规格门禁模板 | 五维设计原语 YAML 模板，作为编码前的确认契约 | [`references/frontend-spec-template.yaml`](./references/frontend-spec-template.yaml) |
| 几何与表面一致性锁 | 三选一圆角族、三选一边界语法、控制台等宽与紧凑字号豁免、参考图令牌提取 | [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) |
| 滚轮与物理动效规范 | `320vh–420vh` 锁屏轨道、阻尼 `rAF` 插值、物理关键帧映射与 `reduced-motion` 兼容 | [`references/motion-choreography.md`](./references/motion-choreography.md) |

## 目录结构

```text
gemini-frontend-design-pro/
├── SKILL.md                              # Skill 主入口与五阶段流程
├── README.md                             # 简体中文说明文档
├── README.en.md                          # English README
├── LICENSE                               # Apache-2.0 协议
├── NOTICE                                # 上游归属声明
├── references/
│   ├── grill-protocol.md                 # 仓库预读与 Grill-me 问询协议
│   ├── frontend-spec-template.yaml       # 五维 FRONTEND-SPEC 模板
│   ├── surface-geometry-lock.md          # 圆角族、边界语法与原型豁免
│   └── motion-choreography.md            # 滚轮分镜与三维物理动效规范
├── examples/                             # 7 个零外部依赖的 HTML 交互示例
└── showcase/                             # 流程图、问询记录、对照图与示例动图
```

## 上游致谢与协议

- 本项目基于 Google Gemini 开源的 [`gemini-frontend-design`](https://github.com/google-gemini/demolab)（v1.0.0, Apache-2.0）扩展编写，修改说明见 [`NOTICE`](./NOTICE)。
- 项目整体采用 [Apache License 2.0](./LICENSE) 开源。
