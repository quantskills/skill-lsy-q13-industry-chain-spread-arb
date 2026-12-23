<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E5%9B%9B%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=Stephen_&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院四期（2026年11月）** · 编号 `LSY04-Q13` · 作者：**Stephen_**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# 豆油—豆粕产业链套利

[研究报告](研究报告.md) · [提交页项目说明](提交页项目说明.md) · [提交验收清单](提交验收清单.md) · [冻结规则](研究协议.md) · [样本外图表](results/local/样本外与失效案例.png)

[库存参考实验](inventory_reference/库存参考实验.md)使用已保存的 PandaData 库存快照事后回溯，独立于正式冻结回放。

本目录是独立的豆油 Y／豆粕 M 实证。旧聊天中的研究与文件按原状冻结。当前目录包含研究所需的全部行情快照、配置、源码、交易账本和核验结果。

| 文件 | 内容 |
|---|---|
| [frozen_inputs.json](frozen_inputs.json) | 正式本地回放前记下的源码、协议和数据校验值 |
| [data/pandadata_calls.jsonl](data/pandadata_calls.jsonl) | PandaData 1.0.5 的真实接口调用参数、时间、结果与快照路径 |
| [results/local/run.json](results/local/run.json) | 正式本地运行记录、环境、结果和全部输出校验值 |
| [results/local/trades.csv](results/local/trades.csv) · [fills.csv](results/local/fills.csv) · [daily.csv](results/local/daily.csv) | 双腿手数、费用、成交与逐日盈亏 |
| [results/local/decision_changes.csv](results/local/decision_changes.csv) · [case_path.csv](results/local/case_path.csv) | 相对统计基线的开仓变化与关系失效复盘 |
| [local_replay_check.json](local_replay_check.json) | 在干净目录用冻结输入独立重跑的校验 |

## 本地复现

用 PowerShell 进入本目录。共享环境为 `quantworld` Python 3.12。回放读取目录内的快照，无需在线登录或重拉行情。正式回放会校验冻结文件，且保护已有的 `results/local`。复跑时把 `frozen_inputs.json` 及其列出的文件复制到干净目录，保持相对路径。

```powershell
$replay = New-Item -ItemType Directory -Path (Join-Path $env:TEMP ('ym-replay-' + [guid]::NewGuid()))
$manifest = Get-Content -Raw -Encoding utf8 .\frozen_inputs.json | ConvertFrom-Json
foreach ($relative in $manifest.files.PSObject.Properties.Name) {
    $target = Join-Path $replay.FullName $relative
    [void][System.IO.Directory]::CreateDirectory((Split-Path -Parent $target))
    Copy-Item -LiteralPath $relative -Destination $target
}
Copy-Item -LiteralPath .\frozen_inputs.json -Destination $replay.FullName
& 'D:\Anaconda3\envs\quantworld\python.exe' -B -X utf8 -u (Join-Path $replay.FullName 'run_research.py') --mode local
```

留档环境的依赖版本见 [run.json](results/local/run.json)。冻结入口校验解释器路径，原环境为 `D:\Anaconda3\envs\quantworld\python.exe`。包内已有两份完整结果，可直接核验平台证据。

```powershell
& .\quantstudio_acceptance\compare.ps1
```

只有需要重新取数时才运行 `fetch_pandadata.py`。合约目录默认从旧项目的 PandaData 快照只读截取，实际使用的 90 个合约已存入 `data/contract_catalog.parquet`。重取的数据属于新的输入版本。

## 独立平台验收阶段

QuantStudio 已从实际工作台会话回放并通过验收。`--mode quantstudio` 使用同一冻结校验，并将输出留在 `results/quantstudio`。验收记录包含平台提交、会话日志、stdout、输出清单和逐项校验。 [QuantStudio 验收报告](quantstudio_acceptance/验收报告.md)

```powershell
& 'D:\Anaconda3\envs\quantworld\python.exe' -B -X utf8 -u .\run_research.py --mode quantstudio
```

## 风险边界、社区声明与开源协议

- **数据来源**：DCE soybean oil (Y) and soybean meal (M) futures contracts and inventory snapshots sourced via PandaData (`data/`).
- **核心假设**：Crush-chain economic linkages bound long-run Y/M price relationships; contract rolls and trade fills follow the frozen protocol (`研究协议.md`).
- **关键参数**：Spread hedge ratios, entry/exit z-score thresholds, fundamental constraint filters, holding caps, and commission/slippage schedules.
- **适用限制**：Single industrial pair (oil/meal) results may not generalize to other commodity chains; structural supply-demand shifts can break historical spread bands.
- **风险边界**：Commodity spread strategies still face margin calls, divergent limit moves, and delivery-month basis risk; for research and educational use only.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **Stephen_** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
