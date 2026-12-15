# gemini-frontend-design-pro

**简体中文** | [English](./README.en.md)

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Upstream: Google Gemini](https://img.shields.io/badge/upstream-gemini--frontend--design%20v1.0.0-4285F4.svg)](https://github.com/google-gemini/demolab)
[![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-d97757.svg)](./SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/endlessYoung/gemini-frontend-design-pro.svg?style=social)](https://github.com/endlessYoung/gemini-frontend-design-pro)

这是一个基于 Google 开源前端设计技能 `gemini-frontend-design`（v1.0.0, Apache-2.0）扩展而来的 Agent Skill。项目在保留原版基础视觉红线（字号档位限制、WCAG 对比度底线、剔除冗余装饰）的基础上，补齐了实际前端工程中常见的四个缺口：仓库上下文预读、决策树前置问询、前端设计原语规格门禁，以及滚轮与三维物理动效编排规范。

[快速开始](#快速开始) · [示例展示](#示例展示) · [控制变量与升级对照](#控制变量与升级对照) · [Token 消耗评测](#token-消耗评测) · [执行流程](#执行流程) · [规范模块](#规范模块) · [目录结构](#目录结构)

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

`examples/` 目录下包含 8 个零外部构建依赖的 HTML 交互示例（含一套带配套棚拍图的 `aero01-flagship/` 产品展示页），用浏览器直接打开文件，或通过本地静态服务预览即可：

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

### AERO 01 无风扇桌面空气监测仪（v1.3.0 展示型标杆）

该示例按 `v1.3.0` 展示型美术规范构建，用于演示硬件产品页如何摆脱通用的边框卡片布局：首屏以商品型号 `AERO 01` 与品类名称为主视觉重心，配 5 张同光影棚拍图（全幅光影首屏、暗房整机、四层爆炸拆解、陶瓷微距、书桌实景）与青瓷雾（`Celadon Mist`）单一色系；滚轮下滑时，黑色拆解舞台以圆角矩形平滑铺展为 `100vw × 100dvh` 全宽画面（向上或向下滑出时对称收拢回圆角卡片），无进度条与滑块干扰，仅凭滚轮驱动整机到四层拆解、自然热对流粒子、650nm 激光散射与右上角 `PM2.5 实时浓度` 联动。

源码文件：[`examples/aero01-flagship/index.html`](./examples/aero01-flagship/index.html)

| 日光全幅首屏（青瓷雾单一色系 + 悬浮玻璃导航） | 滚轮全宽黑色舞台（实物四层拆解 + 实时读数） |
| --- | --- |
| ![AERO 01 首屏](./showcase/demo9-aero01-hero.jpg) | ![AERO 01 内部结构拆解](./showcase/demo9-aero01-chamber.jpg) |

### ABYSS-4000 深海载人潜器下潜控制台（v1.3.0 重构）

按 `v1.3.0` 规范从零重构：抛弃了旧版的 Canvas 线框黑球、双边框卡片与底部进度条，改用 **Obsidian Brass** 单一暗色金属色系与 3 张同光影深海潜器棚拍图（全幅干船坞首屏、暗房整机、四层垂直爆炸拆解）。首屏突出型号 `ABYSS-4000` 与品类主标题；下滑进入 `360vh` 双向圆角↔全宽深黑下潜舞台，仅凭滚轮驱动 `0 m → 4,000 m` 下潜、四层钛合金耐压结构拆解与 `120 kHz` 主动声呐海底回扫，并衔接双层倒角相框内的可交互 CTD 温盐深 / SOFAR 声速剖面与水平线工程规格表。

源码文件：[`examples/abyss4000-submersible.html`](./examples/abyss4000-submersible.html)

| 干船坞全幅首屏（Obsidian Brass + 悬浮玻璃岛） | 双向全宽深黑下潜舞台（四层垂直拆解 + 实时深度/水压） |
| --- | --- |
| ![ABYSS-4000 首屏](./showcase/demo8-abyss4000-hero.jpg) | ![ABYSS-4000 四层拆解](./showcase/demo8-abyss4000-dive.jpg) |

### 其他场景示例

| AETHER 50 电影定焦镜头（v1.3.0 重构） | MONOLITH 建筑光影头版（v1.3.0 修复） | RAYLINE 构建 DAG 与边缘地球 |
| --- | --- | --- |
| 换装钛合金棚拍首屏与水平九片镜组爆炸拆解，去进度条与冗余按钮，滚轮联动 `f/1.2 → f/11` 光路合焦 | 补齐本地清水混凝土与京都桧木摄影图，消除 2 处裂图与移动端 `+102px` 横向溢出，保留 `320vh` 轴测日照剖面 | `6/12px` 同心圆角与顶部微内高光，DAG 拓扑过渡到 3D 旋转地球，清理冗余进度提示 |
| ![AETHER 50 光学拆解](./showcase/demo5-aether-v130.jpg) | ![MONOLITH 建筑光影](./showcase/demo2-monolith-v130.jpg) | ![RAYLINE 开发者工具](./showcase/demo3-rayline.gif) |
| [`aether-cinema-lens.html`](./examples/aether-cinema-lens.html) | [`monolith-museum.html`](./examples/monolith-museum.html) | [`rayline-devtool.html`](./examples/rayline-devtool.html) |

| FIELD-04 工业声学蓝图 | CHRONO-65 机械键盘分层联动 | INFER-BENCH 推理监控台（v1.3.0 精修） |
| --- | --- | --- |
| `0px` 直角与暴露式 `1px` 网格，含双卷盘、24 档旋钮与 3D FFT 频谱，移除顶栏滚动提示词 | `layered` 共享骨架，左屏五层滚轮拆解联动右屏轴体力程曲线（A/B 对照基准原件） | 修复左上标题与状态文字碰撞，补齐语义 `<h1>`，直出 256 块 PagedAttention 显存矩阵与 Logprobs |
| ![FIELD-04 工业声学](./showcase/demo4-field04.gif) | ![CHRONO-65 机械键盘](./showcase/demo6-chrono65.gif) | ![INFER-BENCH 推理监控](./showcase/demo7-inferbench.gif) |
| [`field04-industrial.html`](./examples/field04-industrial.html) | [`chrono65-layered.html`](./examples/chrono65-layered.html) | [`inferbench-telemetry.html`](./examples/inferbench-telemetry.html) |

## 控制变量与升级对照

为了检验 Grill-me 问询与 `FRONTEND-SPEC` 门禁的实际效果，下面两组测试严格控制了变量：A 组与 B 组开启完全相同的 `gemini-frontend-design` 基础规则并使用同一套色盘，区别仅在于编码前是否经过仓库事实预读、两轮问询与规格确认。

### 案例一：CHRONO-65（混合诉求收敛）

- 问询与收敛记录：[`showcase/grill-transcript-chrono.png`](./showcase/grill-transcript-chrono.png)
- 结果对比：A 组因未提前确定组合方式，退化为上方静态俯视图加下方三张文字参数卡；B 组锁定 `layered` 组合契约后，在同一套骨架内完成了五层声学内胆滚轮拆解与实时力程曲线的联动。

![CHRONO-65 控制变量对照](./showcase/compare-chrono65.png)

### 案例二：INFER-BENCH（仓库事实预读）

- 问询与收敛记录：[`showcase/grill-transcript-infer.png`](./showcase/grill-transcript-infer.png)
- 结果对比：A 组因未读取后端遥测结构，输出了通用概览横幅、显存总百分比进度条和单轨折线；B 组在预读 `PagedAttention` 与 `Logprobs` 字段并获批 `12px` 等宽字号豁免后，直接映射为 256 块物理显存矩阵与双轨波形。

![INFER-BENCH 控制变量对照](./showcase/compare-inferbench.png)

### 版本演进与回归对比（`v1.0.0 → v1.3.0`，独立 `evals` 分支）

- **`v1.1.0`（架构收敛与去偏置）**：通过双 Agent 对抗评审，去掉 YAML 模板中的暗灰/橙色硬编码偏置，拆分独立的编码与 Visual QA 阶段，加入 2 轮自动修复上限与 5 行控制台检查脚本，消除浅色需求跑偏与移动端横向溢出。
- **`v1.2.0`（单一色系与棚拍图路由）**：在 [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) 补入 5 套同一色相家族的低饱和色盘，并明确实体硬件/空间展示优先生成同光影棚拍图，避免用简陋 Canvas 线框代替真实工业产品。
- **`v1.3.0`（展示型规范与细节打磨）**：在保持 5 份核心规范总计 **394 行**（严格 ≤ 400 行、主分支零运行时依赖）的前提下，固化了以下实践约束：
  - **展示型与控制台分流**：品牌/硬件页禁用均分边框卡片与贴边导航，改用大留白、非对称构图、自适应深浅玻璃岛导航与双层倒角相框。
  - **商品首屏主次与可读性**：产品页以型号和品类为首屏主标题，不堆砌多余按钮或贯穿照片的横线；压在材质背景上的文字使用浅底磨砂胶囊保证对比度。
  - **全宽双向滚轮过渡与无遮挡约束**：黑色交互舞台采用圆角矩形 ↔ 全宽双向 `clip-path` 过渡并同步动态内缩顶部边距，去除进度条、按钮栏与十字准星光标；硬件图与 SVG 标注锁定同一视口高度比例，动态跳动的数值必须附带明确标签与单位。
  - **真实产品文案与三视口复检**：禁用诗意化 AI 套话并检查中文单字孤字换行，验收覆盖 `1440×860`、`1280×680`（常见笔记本窗口高度）与 `390×844` 三档视口。

完整冒烟测试与 `v1.0.0 → v1.1.0 → v1.3.0` 同题演进对照图存放在独立 [`evals`](https://github.com/endlessYoung/gemini-frontend-design-pro/tree/evals) 分支（见 [`evals/results/smoke-report-v1.3.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/smoke-report-v1.3.0.md)）。

### 历史示例按 `v1.3.0` 升级前后对照

对仓库原有 7 个历史示例执行 `1440×860`、`1280×680` 与 `390×844` 三视口实测排查后，对 `ABYSS-4000`、`AETHER 50` 进行了完整展示型重构，修复了 `MONOLITH` 的 2 处裂图与移动端 `+102px` 溢出，并精修了 `INFER-BENCH` 标题碰撞以及 `FIELD-04` / `RAYLINE` 的冗余滚动提示。升级后全套 8 个示例在三档视口均达到 **`0px` 横向溢出、`0` 裁切、`0` Console Error**：

![历史示例 v1.3.0 升级前后对照](./showcase/compare-examples-v130.jpg)

| 示例 | 升级前主要问题 | `v1.3.0` 升级动作 | 三视口实测（1440 / 1280 / 390） |
| --- | --- | --- | --- |
| `ABYSS-4000` | Canvas 线框黑球、双边框卡片、底部进度条、型号缩为 15px 顶栏字 | 棚拍全幅首屏 + 四层垂直拆解 + 双向全宽舞台 + 可交互 CTD/SOFAR 剖面 | 全 `0` 溢出 / 报错，窄高屏标注净距 `43px` |
| `AETHER 50` | 平面 Canvas 相机图标、多余自动演示按钮、底部进度条 | 钛合金棚拍 + 水平九片镜组拆解 + 实时光路合焦，代码反而减少 `17.8%` | 全 `0` 溢出 / 报错，窄高屏标注净距 `87px` |
| `MONOLITH` | 2 处外部图片裂开（`2 Console Error`）、移动端 `+102px` 横向溢出 | 打包本地高清建筑摄影图 + 报头响应式折行 + 清理滚动提示词 | 溢出 `+102px → 0px`，报错 `2 → 0` |
| `INFER-BENCH` | 1440px 下左上标题与 `ACTIVE SEQ` 状态碰撞、缺少语义 `<h1>` | 补全 `<h1>`、收敛标题并放开折行间距、优化移动端顶栏 | 全 `0` 溢出 / 碰撞 / 报错 |
| `FIELD-04` / `RAYLINE` | 顶栏/底栏含 `SCROLL WHEEL` / `SCROLL PROGRESS` 提示词 | 替换为真实表头状态与构建遥测指标，消除孤字换行 | 全 `0` 溢出 / 报错 |

## Token 消耗评测

以下静态提示词与代码输出 Token 均使用 Python `tiktoken`（同时校验 `o200k_base` 与 `cl100k_base`）对 Git 真实提交直接测得，完整脚本与原始数据见 [`evals/results/token-benchmark-v1.3.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/token-benchmark-v1.3.0.md)。

### 1. 静态 Skill 提示词加载开销（`tiktoken o200k_base` 实测）

由于本仓库采用**渐进式按需加载**（主入口 `SKILL.md` + 4 份按需 `references/`），不同任务的提示词开销差异显著：

| Skill 版本与加载模式 | 文件行数 | `o200k_base` Tokens | `cl100k_base` Tokens | 相对 Google 原版变化 |
| --- | ---: | ---: | ---: | ---: |
| **Google 原版 `gemini-frontend-design` v1.0.0**（单文件整载） | 245 行 | `3,710` | `3,693` | 基线 |
| **Pro `v1.3.0` · 局部修改模式**（仅载 `SKILL.md`） | 164 行 | **`2,187`** | **`2,172`** | **`-41.1%`**（更省） |
| **Pro `v1.3.0` · 常规控制台/页面**（`SKILL.md` + 3 份基础参考） | 339 行 | `4,821` | `4,798` | `+29.9%`（`+1,111`） |
| **Pro `v1.3.0` · 完整展示 + 滚轮动效**（全载 5 份核心文件） | 394 行 | `5,767` | `5,739` | `+55.4%`（`+2,057`） |
| *参考：Pro `v1.0.0` 全载 5 文件* | 400 行 | `5,280` | `5,269` | `+42.3%` |
| *参考：Pro `v1.1.0` 全载 5 文件（架构瘦身版）* | 348 行 | `4,748` | `4,727` | `+28.0%` |

### 2. 真实页面输出 Token 与返工成本分析

- **用棚拍图替代手写 Canvas 几何反而省输出 Token**：以 `AETHER 50` 为例，旧版手写 400 行 Canvas 相机/镜头绘制代码共消耗 **`12,035` 输出 Tokens**；`v1.3.0` 改用同光影棚拍拆解图配合轻量光路 Canvas 后，单页总输出降至 **`9,890` Tokens（`-17.8%`）**，观感大幅跃升同时输出更省。
- **全功能旗舰展示页的输出增量**：`ABYSS-4000` 从旧版单屏控制台（`11,710` Tokens）扩展为 5 段式全幅展示 + 四层拆解 + 声呐 + 可交互 CTD/SOFAR 剖面（`16,232` Tokens，`+38.6%`）；`AERO 01` 旗舰页为 `17,314` Tokens。
- **单次会话总 Token 账（基于实测值的工程估算）**：`v1.3.0` 完整 5 文件比 Google 原版多出约 **`+2,057`** 静态输入 Token，加上 1–2 轮 Grill-me 与 `FRONTEND-SPEC` 确认（约 `800–1,200` Tokens），前期总增量约 **`3,000` Tokens**。但在复杂页面上，若缺少规格门禁导致首版配色跑偏或移动端溢出而触发 1–2 轮整页返工（每轮重传上下文并重写代码通常消耗 **`15,000–35,000` Tokens**），前置 3,000 Token 的门禁投入即可明显降低交付总成本。

## 执行流程

`SKILL.md` 采用渐进加载结构，入口文件负责主流程编排，详细规则拆放在 `references/` 中按阶段读取（仅改单处文案或局部 Bug 且不涉及新区块/新令牌时，直接遵循 Stage 3 规范跳过前两步）：

1. **Stage 0 · 仓库事实预读**：静默检查项目框架、样式变量、字体配置与真实业务数据结构，区分“客观事实”与“主观取舍”，既有项目令牌默认保留。
2. **Stage 1 · Grill-me 前沿问询**：按依赖关系分 1 到 2 轮提出无阻塞的高影响选项，每项给出基于项目事实的推荐值；遇到模糊的多风格合并诉求时追问一次，锁定具体组合模式。
3. **Stage 2 · `FRONTEND-SPEC` 唯一硬门禁**：将确认结果整理为 50 行以内的五维 YAML 规格书（仅保留 2 个封闭豁免开关），经人工确认后再进入编码。
4. **Stage 3 · 编码实现**：严格复用 `:root` / `@theme` 令牌实现页面，落实单一圆角族、单一边界语法与动效规范，不引入禁止装饰。
5. **Stage 4 · Visual QA 渲染验收**：有浏览器工具时检查桌面（`1440×860` 首屏、滚动关键帧与圆角过渡态）、笔记本窄高屏（`1280×680`）与移动端（`390×844`）渲染，用 5 行控制台脚本核查横向溢出与报错，发现缺陷按 `Fix → Recheck` 最多自动修复 **2 轮**；无浏览器工具时诚实声明跳过视觉验收。

## 规范模块

| 模块 | 主要内容 | 文件路径 |
| --- | --- | --- |
| 问询与组合协议 | 事实与决策分离原则、前沿问询节奏、`shared / switched / layered / split` 组合规则 | [`references/grill-protocol.md`](./references/grill-protocol.md) |
| 前端规格门禁模板 | 五维设计原语 YAML 模板，作为编码前的确认契约 | [`references/frontend-spec-template.yaml`](./references/frontend-spec-template.yaml) |
| 几何与表面一致性锁 | 5 套单一色系、展示型触感原语、三选一圆角族与边界语法、图片文字对比度与暗房无缝合成 | [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) |
| 滚轮与物理动效规范 | `320vh–420vh` 锁屏轨道、双向全宽圆角过渡、硬件与标注同高锁定、零冗余控件与 `reduced-motion` | [`references/motion-choreography.md`](./references/motion-choreography.md) |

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
├── examples/                             # 8 个零外部构建依赖的 HTML 交互示例（含 aero01-flagship/）
└── showcase/                             # 流程图、问询记录、对照图与示例动图
```

## 上游致谢与协议

- 本项目基于 Google Gemini 开源的 [`gemini-frontend-design`](https://github.com/google-gemini/demolab)（v1.0.0, Apache-2.0）扩展编写，修改说明见 [`NOTICE`](./NOTICE)。
- 项目整体采用 [Apache License 2.0](./LICENSE) 开源。
