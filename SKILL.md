---
name: skill-lsy-q13-industry-chain-spread-arb
description: Compare fundamentally constrained soybean-oil/soybean-meal (Y/M) industry-chain spread trading against pure statistical pairs baselines using frozen protocols and OOS failure-case audits. Use when evaluating fundamental constraints in commodity spread arbitrage.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-lsy-q13-industry-chain-spread-arb
  repository_url: https://github.com/quantskills/skill-lsy-q13-industry-chain-spread-arb
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / Stephen_
  catalog:
    category: "03"
    subcategory: 03.futures-commodity
  workflow:
    primary_stage: backtesting
    workflow_stages:
    - data-ingestion
    - feature-engineering
    - backtesting
    - evaluation
  tags:
  - futures
  - soybean-oil
  - soybean-meal
  - spread-arbitrage
  - industry-chain
  requires: []
  summary_zh: 以豆油 Y 与豆粕 M 产业链价差为样本，对比基本面约束与纯统计配对套利的样本外表现及失效案例。
  summary_en: Compares fundamentally constrained soybean oil/meal (Y/M) chain spread arbitrage against pure statistical pairs with OOS failure audits.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# 产业链价差的基本面约束是否比纯统计配对更可靠 (`skill-lsy-q13-industry-chain-spread-arb`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LSY-04` · 任务编号：`LSY04-Q13` · 成员作者：**Stephen_**

## 定位与适用场景

- **中文简介**：以豆油 Y 与豆粕 M 产业链价差为样本，对比基本面约束与纯统计配对套利的样本外表现及失效案例。
- **English Summary**: Compares fundamentally constrained soybean oil/meal (Y/M) chain spread arbitrage against pure statistical pairs with OOS failure audits.
- **触发与适用场景**：Compare fundamentally constrained soybean-oil/soybean-meal (Y/M) industry-chain spread trading against pure statistical pairs baselines using frozen protocols and OOS failure-case audits. Use when evaluating fundamental constraints in commodity spread arbitrage.

## 仓库入口与结构

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)
- [`研究报告.md`](研究报告.md)
- [`研究协议.md`](研究协议.md)

主要目录：`data/`、`inventory_reference/`、`quantstudio_acceptance/`、`results/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `SKILL.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `SKILL.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `SKILL.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `SKILL.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `SKILL.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：DCE soybean oil (Y) and soybean meal (M) futures contracts and inventory snapshots sourced via PandaData (`data/`).
- **核心假设（Assumptions）**：Crush-chain economic linkages bound long-run Y/M price relationships; contract rolls and trade fills follow the frozen protocol (`研究协议.md`).
- **关键参数（Parameters）**：Spread hedge ratios, entry/exit z-score thresholds, fundamental constraint filters, holding caps, and commission/slippage schedules.
- **适用限制（Limitations）**：Single industrial pair (oil/meal) results may not generalize to other commodity chains; structural supply-demand shifts can break historical spread bands.
- **风险边界（Risk Boundary）**：Commodity spread strategies still face margin calls, divergent limit moves, and delivery-month basis risk; for research and educational use only.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **Stephen_** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)
