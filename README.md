# gemini-frontend-design-pro

**简体中文** | [English](./README.en.md)

[![Version: v1.3.0](https://img.shields.io/badge/version-v1.3.0-1E6B61.svg)](./SKILL.md)
[![Core Budget: 394 lines](https://img.shields.io/badge/core%20skill-394%20lines%20%7C%20zero%20deps-2B6257.svg)](./SKILL.md)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Upstream: Google Gemini](https://img.shields.io/badge/upstream-gemini--frontend--design%20v1.0.0-4285F4.svg)](https://github.com/google-gemini/demolab)
[![Evals Branch](https://img.shields.io/badge/evals-smoke%20%26%20tiktoken-D4A359.svg)](https://github.com/endlessYoung/gemini-frontend-design-pro/tree/evals)
[![GitHub stars](https://img.shields.io/github/stars/endlessYoung/gemini-frontend-design-pro.svg?style=social)](https://github.com/endlessYoung/gemini-frontend-design-pro)

这是一个基于 Google 开源前端设计技能 `gemini-frontend-design`（v1.0.0, Apache-2.0）演进的轻量 Agent Skill。项目核心定位为 **Lightweight Skill + Strong Decision Gates + Verifiable Outputs**——5 份核心规范文件严格控制在 **394 行**（主分支零运行时依赖），在保留原版排印阶梯与 WCAG 对比度底线的基础上，补齐了仓库事实预读、Grill-me 前沿决策树、`FRONTEND-SPEC` 唯一硬门禁、展示型与控制台美术分流、同光影棚拍实物与双向全宽滚轮舞台，以及三视口有界 Visual QA 闭环。

[快速开始](#快速开始) · [示例展示](#示例展示) · [版本演进与升级对照](#版本演进与升级对照) · [控制变量对照](#控制变量对照) · [Token 消耗评测](#token-消耗评测) · [执行流程](#执行流程) · [规范与目录](#规范与目录)

![gemini-frontend-design-pro v1.3.0 五阶段受控工作流](./showcase/grill-spec-loop.png)

## 解决什么问题

原版 `gemini-frontend-design` 对单次静态页面的基础观感有明显帮助，但直接用于真实代码库、硬件产品发布页或高密度工程控制台时，常出现以下六类问题：

1. **脱离仓库上下文**：不先读取既有代码就直接画页面，监控台容易退化成通用百分比进度条和占位折线，或擅自覆写项目原色盘。本仓库在 Stage 0 静默扫描 `package.json`、CSS/Tailwind 令牌与真实业务字段，默认保留既有项目变量。
2. **复合需求缺少消歧**：当页面同时包含多种交互诉求（如三维滚轮拆解 + 实时参数曲线）时，单轮生成往往拼凑成静态图加卡片列表。Stage 1 通过 1–2 轮 Grill-me 前沿问询锁定唯一组合规则（`shared` / `switched` / `layered` / `split`）。
3. **长页面跨区域样式漂移**：首屏观感尚可，滚到下半屏后圆角、边框与字号档位变形。Stage 2 通过 50 行去偏置 `FRONTEND-SPEC` 唯一硬门禁，提前冻结色彩、排印、唯一圆角族与唯一边界语法（仅保留 2 个封闭豁免开关），确认后再写代码。
4. **展示型页面套用控制台框格导致审美平庸**：硬件或品牌页如果继续用 50/50 分栏、1px 均分边框卡片、简陋 Canvas 线框与诗意 AI 文案，成片观感会很廉价。`v1.3.0` 明确**展示型 vs. 控制台分流**：提供 5 套单一色系材质色盘、同光影棚拍实物图与垂直/水平爆炸拆解路由、商品型号主标题层级、悬浮自适应玻璃岛导航、双层倒角相框，以及去 AI 味的真实产品文案约束。
5. **滚轮舞台控件冗余与边缘遮挡**：传统滚动演示常堆满滑块、进度条与十字准星光标，窄高屏下标注容易与顶部读数打架。`v1.3.0` 规范了零冗余控件的双向圆角↔全宽 `clip-path` 过渡与动态安全内边距（`--portal-ix / --portal-iy`）、硬件与 SVG 标注同高锁定，以及所有动态数字必须附带明确标签与单位。
6. **缺少可验证验收与 Token 失控**：Stage 4 要求对 `1440×860`、`1280×680`（常见笔记本窗口高度）与 `390×844` 三视口执行 5 行控制台溢出/报错检查，自动修复上限 **2 轮**（无浏览器工具时诚实声明跳过）；同时通过渐进式按需加载控制提示词开销（局部修改仅加载 `2,187` Tokens，比 Google 原版省 `41.1%`）。

## 快速开始

### 安装 Skill

将仓库克隆到你使用的 AI 编码工具（Claude Code、Cursor、Antigravity、Codex 等）的技能目录即可：

```bash
# 克隆到通用 Agent Skills 目录
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.agents/skills/gemini-frontend-design-pro

# 如果使用 Claude Code，可克隆至对应目录
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.claude/skills/gemini-frontend-design-pro
```

### 在本地预览全部 8 个内置示例

`examples/` 下包含 8 个零构建依赖的 HTML 交互示例及配套本地图片资源（无外部构建步骤），直接用浏览器打开或启动静态服务即可查看：

```bash
cd gemini-frontend-design-pro
npx serve examples
```

### 在对话中调用

```text
请使用 gemini-frontend-design-pro 设计并实现当前项目的页面。
先静默预读仓库样式变量与业务字段，再用 Grill-me 分轮确认布局与设计原语，输出 FRONTEND-SPEC 经我确认后再编码并完成三视口检查。
```

> [!NOTE]
> 本项目是一套面向 AI 编码 Agent 的规范与工作流技能（Agent Skill），不引入任何运行时依赖或自动化框架；代码读取、分轮确认、图像生成、代码编写与多视口验收均由宿主 Agent 完成。

## 示例展示

全部 8 个示例均已通过无头 Chrome 在 **`1440×860`、`1280×680`、`390×844`** 三档视口下实测验证：**`0px` 横向溢出、`0` 元素裁切、`0` Console Error**。

### 1. AERO 01 无风扇桌面空气监测仪（v1.3.0 展示型标杆）

采用青瓷雾（`Celadon Mist`）单一色系与 5 张同光影棚拍图（全幅日光首屏、暗房整机、四层爆炸拆解、陶瓷微距、书桌实景）。首屏由商品型号 `AERO 01` 与品类名称担任主标题，无冗余首屏按钮与贯穿照片的边框线；滚轮下滑进入 `340vh` 双向圆角↔全宽深黑舞台，无进度条与滑块干扰，仅凭滚轮驱动整机到四层拆解、热对流粒子、650nm 激光散射与右上角 `PM2.5 实时浓度` 联动。

源码文件：[`examples/aero01-flagship/index.html`](./examples/aero01-flagship/index.html)

| 日光全幅首屏（青瓷雾单一色系 + 悬浮玻璃岛） | 双向全宽黑色舞台（实物四层拆解 + 实时读数） |
| --- | --- |
| ![AERO 01 首屏](./showcase/demo9-aero01-hero.jpg) | ![AERO 01 内部结构拆解](./showcase/demo9-aero01-chamber.jpg) |

### 2. ABYSS-4000 深海载人潜器下潜控制台（v1.3.0 重构）

按 `v1.3.0` 规范从零重构，弃用旧版 Canvas 线框黑球与双边框卡片，改用 **Obsidian Brass** 色系与 3 张同光影棚拍图（干船坞全幅首屏、暗房整机、四层垂直爆炸拆解）。滚轮下滑进入 `360vh` 双向圆角↔全宽深黑下潜舞台，驱动 `0 m → 4,000 m` 下潜、四层钛合金耐压结构拆解与 `120 kHz` 主动声呐海底回扫，下方衔接双层倒角相框内的可交互 CTD 温盐深 / SOFAR 声速剖面与水平线工程规格表。

源码文件：[`examples/abyss4000-submersible.html`](./examples/abyss4000-submersible.html)

| 干船坞全幅首屏（Obsidian Brass + 悬浮玻璃岛） | 双向全宽深黑下潜舞台（四层垂直拆解 + 实时水压） |
| --- | --- |
| ![ABYSS-4000 首屏](./showcase/demo8-abyss4000-hero.jpg) | ![ABYSS-4000 四层拆解](./showcase/demo8-abyss4000-dive.jpg) |

### 3. 其他 6 个场景示例（均已按 v1.3.0 核验与升级）

| AETHER 50 电影定焦镜头（v1.3.0 重构） | MONOLITH 建筑光影头版（v1.3.0 修复） | INFER-BENCH 推理监控台（v1.3.0 精修） |
| --- | --- | --- |
| 换装钛合金棚拍首屏与水平九片镜组爆炸拆解，去进度条与冗余按钮，滚轮联动 `f/1.2 → f/11` 光路合焦（输出代码反省 `17.8%`） | 补齐本地清水混凝土与京都桧木摄影图，修复 2 处裂图与移动端 `+102px` 横向溢出，保留 `320vh` 轴测日照剖面 | 修复 1440px 左上标题与状态文字碰撞、补齐语义 `<h1>`，零首屏大横幅直出 256 块 PagedAttention 显存矩阵 |
| ![AETHER 50 光学拆解](./showcase/demo5-aether-v130.jpg) | ![MONOLITH 建筑光影](./showcase/demo2-monolith-v130.jpg) | ![INFER-BENCH 推理监控](./showcase/demo7-inferbench-v130.jpg) |
| [`aether-cinema-lens.html`](./examples/aether-cinema-lens.html) | [`monolith-museum.html`](./examples/monolith-museum.html) | [`inferbench-telemetry.html`](./examples/inferbench-telemetry.html) |

| RAYLINE 构建 DAG 与边缘地球 | FIELD-04 工业声学蓝图 | CHRONO-65 机械键盘分层联动 |
| --- | --- | --- |
| `6/12px` 同心圆角与顶部微内高光，DAG 拓扑过渡到 3D 旋转地球，清理冗余滚动进度提示与孤字换行 | `0px` 直角与暴露式 `1px` 网格，双卷盘、24 档步进旋钮与 3D FFT 频谱，替换为真实表头状态 | `layered` 共享骨架，左屏五层滚轮拆解联动右屏轴体力程曲线（保留作 A/B 控制变量基准） |
| ![RAYLINE 开发者工具](./showcase/demo3-rayline.gif) | ![FIELD-04 工业声学](./showcase/demo4-field04.gif) | ![CHRONO-65 机械键盘](./showcase/demo6-chrono65.gif) |
| [`rayline-devtool.html`](./examples/rayline-devtool.html) | [`field04-industrial.html`](./examples/field04-industrial.html) | [`chrono65-layered.html`](./examples/chrono65-layered.html) |

## 版本演进与升级对照

### 1. 同题四代演进实测（`v1.0.0 → v1.3.0`，任务 `T2` 白色陶瓷空气监测仪）

- **`v1.0.0`**：YAML 模板含暗灰/橙色硬编码，导致白色陶瓷需求发生暗色偏置，移动端溢出 `+89px`。
- **`v1.1.0`**：双 Agent 对抗评审后将 5 份核心文件瘦身至 348 行，去除硬编码偏置、拆分 Stage 3/4 并加入 2 轮修复上限，消除偏置与溢出，但仍依赖平庸的 Canvas 线框与 1px 框格。
- **`v1.2.0`**：引入 5 套单一色系低饱和色盘与 Nano Banana 3 棚拍图路由，解决实物感缺失，但版式仍受 50/50 卡片框束缚。
- **`v1.3.0`**：固化展示型 vs. 控制台分流、商品型号主标题层级、双向全宽圆角滚轮舞台（无进度条 + 动态安全内边距）、实物拆解与标注同高锁定、去 AI 味真实文案与三视口验收（核心 5 文件合计 **394 行**，严守 ≤ 400 行预算）。

![T2 四代演进实测](./showcase/compare-t2-evolution-v130.jpg)

完整冒烟测试明细存于独立 [`evals`](https://github.com/endlessYoung/gemini-frontend-design-pro/tree/evals) 分支：[`smoke-report-v1.1.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/smoke-report-v1.1.0.md) · [`smoke-report-v1.3.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/smoke-report-v1.3.0.md)。

### 2. 历史示例按 `v1.3.0` 升级前后对照（Before vs. After）

![历史示例 v1.3.0 升级前后对照](./showcase/compare-examples-v130.jpg)

| 示例 | 升级前主要问题 | `v1.3.0` 升级动作 | 三视口实测（1440 / 1280 / 390） |
| --- | --- | --- | --- |
| `ABYSS-4000` | Canvas 线框黑球、双边框卡片、底部进度条、型号缩为 15px 顶栏字 | 棚拍全幅首屏 + 四层垂直拆解 + 双向全宽舞台 + 可交互 CTD/SOFAR 剖面 | 全 `0` 溢出 / 报错，窄高屏标注净距 `43px` |
| `AETHER 50` | 平面 Canvas 相机图标、多余自动演示按钮、底部进度条 | 钛合金棚拍 + 水平九片镜组拆解 + 实时光路合焦，代码反而减少 `17.8%` | 全 `0` 溢出 / 报错，窄高屏标注净距 `87px` |
| `MONOLITH` | 2 处图片裂开（`2 Console Error`）、移动端 `+102px` 横向溢出 | 打包本地高清建筑摄影图 + 报头响应式折行 + 清理滚动提示词 | 溢出 `+102px → 0px`，报错 `2 → 0` |
| `INFER-BENCH` | 1440px 左上标题与 `ACTIVE SEQ` 状态碰撞、缺少语义 `<h1>` | 补全 `<h1>`、收敛标题并放开折行间距、优化移动端顶栏 | 全 `0` 溢出 / 碰撞 / 报错 |
| `FIELD-04` / `RAYLINE` | 顶栏/底栏含 `SCROLL WHEEL` / `SCROLL PROGRESS` 提示词 | 替换为真实表头状态与构建遥测指标，消除单字换行孤字 | 全 `0` 溢出 / 报错 |

## 控制变量对照

为验证 Grill-me 问询与 `FRONTEND-SPEC` 门禁的独立作用，以下两组对照保持完全相同的 `gemini-frontend-design` 基础规则与同一套色盘，唯一变量为编码前是否执行仓库事实预读、两轮问询与规格确认：

- **CHRONO-65（混合诉求收敛）**：问询记录见 [`grill-transcript-chrono.png`](./showcase/grill-transcript-chrono.png)。A 组未锁定组合方式，退化为静态图加三张参数卡；B 组锁定 `layered` 契约，在统一骨架内完成五层滚轮拆解与实时力程曲线联动。

![CHRONO-65 控制变量对照](./showcase/compare-chrono65.png)

- **INFER-BENCH（仓库事实预读）**：问询记录见 [`grill-transcript-infer.png`](./showcase/grill-transcript-infer.png)。A 组未读取后端字段，退化为通用总览横幅和总百分比进度条；B 组预读 `PagedAttention` 与 `Logprobs` 字段并获批 `12px` 等宽豁免后，直接映射为 256 块物理显存矩阵与双轨波形。

![INFER-BENCH 控制变量对照](./showcase/compare-inferbench.png)

## Token 消耗评测

以下静态提示词与页面输出 Token 均使用 Python `tiktoken`（同时校验 `o200k_base` 与 `cl100k_base`）对 Git 真实提交直接测得，完整分项数据见 [`evals/results/token-benchmark-v1.3.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/token-benchmark-v1.3.0.md)。

### 1. 静态 Skill 提示词加载开销（`tiktoken` 实测）

本仓库采用**渐进式按需加载**（主入口 `SKILL.md` + 4 份按需 `references/`），开销随任务复杂度弹性伸缩：

| Skill 版本与加载模式 | 行数 | `o200k_base` Tokens | `cl100k_base` Tokens | 相对 Google 原版 |
| --- | ---: | ---: | ---: | ---: |
| **Google 原版 `gemini-frontend-design` v1.0.0**（单文件整载） | 245 | `3,710` | `3,693` | 基线 |
| **Pro `v1.3.0` · 局部修改/修 Bug**（仅载 `SKILL.md`） | 164 | **`2,187`** | **`2,172`** | **`-41.1%`**（更省） |
| **Pro `v1.3.0` · 常规控制台/静态页**（`SKILL.md` + 3 份参考） | 339 | `4,821` | `4,798` | `+29.9%`（`+1,111`） |
| **Pro `v1.3.0` · 完整展示 + 滚轮动效**（全载 5 份核心文件） | 394 | `5,767` | `5,739` | `+55.4%`（`+2,057`） |
| *历史参考：Pro `v1.0.0`（全载 5 文件）* | 400 | `5,280` | `5,269` | `+42.3%` |
| *历史参考：Pro `v1.1.0`（架构瘦身版，全载 5 文件）* | 348 | `4,748` | `4,727` | `+28.0%` |

### 2. 输出 Token 变化与返工成本账

- **棚拍实物图比手写 Canvas 几何更省输出 Token**：`AETHER 50` 改用同光影棚拍拆解图配合轻量光路 Canvas 后，单页代码输出从 `12,035` 降至 **`9,890` Tokens（`-17.8%`）**，观感跃升的同时输出更短。
- **全功能多段式展示页输出**：`ABYSS-4000` 从旧版单屏控制台（`11,710` Tokens）扩展为 5 段式全幅展示 + 四层拆解 + 声呐 + 可交互 CTD/SOFAR 剖面（`16,232` Tokens）；`AERO 01` 旗舰页为 `17,314` Tokens。
- **端到端返工账（基于实测值的工程估算）**：完整 5 文件比 Google 原版多 `+2,057` 静态输入 Token，加上 1–2 轮 Grill-me 与 `FRONTEND-SPEC` 确认（约 `800–1,200` Tokens），前期总增量约 **`3,000` Tokens**。在复杂页面上，只要前置门禁避免 1–2 轮因风格跑偏或窄屏溢出引起的整页重写（每轮重传上下文加重写通常消耗 **`15,000–35,000` Tokens**），总 Token 消耗反而显著更低。

## 执行流程

仅改单处文案或局部 Bug 且不涉及新区块/新令牌时，直接遵循 Stage 3 规范跳过前两步（仅加载 `SKILL.md`，`2,187` Tokens）；新建页面、区块或视觉重构严格按五阶段推进：

1. **Stage 0 · 仓库事实预读**：静默扫描框架、样式变量、字体配置与真实业务数据结构，既有项目令牌默认保留。
2. **Stage 1 · Grill-me 前沿问询**：分 1–2 轮提出无阻塞的高影响决策并附推荐项，多模式冲突时追问一次并锁定组合规则。
3. **Stage 2 · `FRONTEND-SPEC` 唯一硬门禁**：输出 50 行以内的五维去偏置 YAML 规格书（仅 2 个封闭豁免开关），获用户明确确认后再编码。
4. **Stage 3 · 美术分流编码实现**：严格 1:1 复用 SPEC 令牌，按展示型或控制台分流落实色系、构图、棚拍实物、双向滚轮舞台与去 AI 味文案。
5. **Stage 4 · 三视口有界 Visual QA**：有浏览器工具时核验 `1440×860`（首屏、滚动关键帧与圆角过渡态）、`1280×680`（窄高笔记本）与 `390×844`（移动端）及 5 行控制台溢出/报错检查，自动 `Fix → Recheck` 最多 **2 轮**；无浏览器工具时诚实声明跳过。

## 规范与目录

### 核心规范模块（合计 394 行）

| 文件 | 行数 | `o200k` Tokens | 职责说明 |
| --- | ---: | ---: | --- |
| [`SKILL.md`](./SKILL.md) | 164 | `2,187` | 主入口、五阶段编排、展示型/控制台分流、文案与自解释读数规范、Stage 4 核查 |
| [`references/grill-protocol.md`](./references/grill-protocol.md) | 52 | `681` | 事实与决策分离、前沿问询节奏、`shared / switched / layered / split` 组合规则 |
| [`references/frontend-spec-template.yaml`](./references/frontend-spec-template.yaml) | 50 | `685` | 去偏置五维 `FRONTEND-SPEC` 确认模板与 2 个封闭豁免开关 |
| [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) | 73 | `1,268` | 5 套单一色系、展示型触感原语、唯一圆角/边界锁、图片文字对比度与暗房无缝合成 |
| [`references/motion-choreography.md`](./references/motion-choreography.md) | 55 | `946` | `320vh–420vh` 滚轮轨道、双向圆角↔全宽舞台与动态内边距、硬件与标注同高锁定 |

### 目录与分支结构

```text
gemini-frontend-design-pro/               # main 分支（零运行时依赖）
├── SKILL.md                              # Skill 主入口与五阶段工作流
├── README.md                             # 简体中文说明文档
├── README.en.md                          # English README
├── LICENSE                               # Apache-2.0 开源协议
├── NOTICE                                # 上游归属与修改说明
├── references/                           # 4 份按需加载规范模块
│   ├── grill-protocol.md
│   ├── frontend-spec-template.yaml
│   ├── surface-geometry-lock.md
│   └── motion-choreography.md
├── examples/                             # 8 个零构建依赖 HTML 示例
│   ├── aero01-flagship/                  # AERO 01 展示型旗舰（含 5 张配套棚拍图）
│   ├── assets/                           # ABYSS-4000 / AETHER 50 / MONOLITH 本地棚拍与建筑图
│   ├── abyss4000-submersible.html
│   ├── aether-cinema-lens.html
│   ├── monolith-museum.html
│   ├── inferbench-telemetry.html
│   ├── rayline-devtool.html
│   ├── field04-industrial.html
│   └── chrono65-layered.html
└── showcase/                             # 五阶段流程图、示例静帧/动图、A/B 与升级前后对照图

evals 分支（独立孤立分支，不污染 main）
├── tasks.json & rubric.md                # 固定冒烟回归任务集与客观评分清单
├── fixtures/                             # 遗留重构测试夹具（T4）
└── results/                              # v1.0.0 → v1.3.0 冒烟回归报告、视觉对照与 tiktoken 评测
```

## 上游致谢与协议

- 本项目基于 Google Gemini 开源的 [`gemini-frontend-design`](https://github.com/google-gemini/demolab)（v1.0.0, Apache-2.0）扩展编写，具体修改说明见 [`NOTICE`](./NOTICE)。
- 项目整体采用 [Apache License 2.0](./LICENSE) 开源。
