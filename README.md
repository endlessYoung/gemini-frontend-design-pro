# gemini-frontend-design-pro — Isolated Smoke Regression (`evals` branch)

本分支与 `main` 完全隔离，不进入用户的 `git clone` 默认工作树，仅用于对 `gemini-frontend-design-pro` 的版本升级做低成本、可核对的**确定性冒烟回归（Smoke Regression）**。

## 定位与方法论边界

- **这是冒烟回归（`n=1`），不是统计学 Benchmark**：用于快速发现版本退化与直观展示升级前后的客观缺陷变化，不宣称统计显著性。
- **对照组划分（分离变量）**：
  - `B`：Google 原版 `gemini-frontend-design`（v1.0.0）
  - `C0`：`gemini-frontend-design-pro` **v1.0.0**（commit `72a0483`）
  - `C1`：`gemini-frontend-design-pro` **v1.1.0**（单轮无交互，与 `B` / `C0` 同等输入，检验纯规范与模板去偏置收益）
  - `C2`：`gemini-frontend-design-pro` **v1.1.0 + 固定书面澄清脚本**（单独标注：检验模糊需求下的 Grill-me 交互消歧与 SPEC 门禁收益，不与单轮组混为一谈）

## 目录结构

```text
evals/ (orphan branch)
├── README.md                 # 评测口径与变量边界说明
├── tasks.json                # 4 个固定高区分度测试任务及 C2 固定澄清脚本
├── rubric.md                 # 6 项确定性客观缺陷计数标准
├── fixtures/
│   └── t4-legacy-base.html   # 任务 4（既有代码库局部重构）的初始夹具
└── results/                  # 实际跑完后存放生成产物与对比报告
```
