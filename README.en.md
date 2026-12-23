[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **Stephen_** · Program: Cohort 4 (LSY-04) (`LSY04-Q13`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Industry-Chain Spread Arbitrage (Y/M) Skill

An empirical commodity spread study on DCE soybean oil (Y) versus soybean meal (M) testing whether industry-chain fundamental constraints improve reliability over pure statistical pairs trading. Ships with frozen research protocols (`研究协议.md`), data/backtest/verification scripts (`backtest.py`, `run_research.py`, `verify.py`), local Parquet snapshots (`data/`), and post-hoc inventory reference experiments.

## Key Highlights

- Reproducible Python research and verification pipeline (`run_research.py`, `backtest.py`, `analysis_tables.py`, `verify.py`).
- Contrasts fundamental industry-chain spread rules against pure statistical mean-reversion baselines with OOS failure-case visuals (`results/`).
- Separates frozen official replay from supplementary post-hoc inventory snapshot checks (`inventory_reference/`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `data/`
- `inventory_reference/`
- `quantstudio_acceptance/`
- `results/`
- `.gitignore`
- `acquisition.log`
- `analysis_tables.py`
- `backtest.py`
- `charts.py`
- `fetch_pandadata.py`
- `frozen_inputs.json`
- `LICENSE`
- `local_replay_check.json`
- `local_run.log`
- `market.py`
- `protocol.json`
- `README.en.md`
- `README.md`
- `run_research.py`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: DCE soybean oil (Y) and soybean meal (M) futures contracts and inventory snapshots sourced via PandaData (`data/`).
- **Assumptions**: Crush-chain economic linkages bound long-run Y/M price relationships; contract rolls and trade fills follow the frozen protocol (`研究协议.md`).
- **Parameters**: Spread hedge ratios, entry/exit z-score thresholds, fundamental constraint filters, holding caps, and commission/slippage schedules.
- **Limitations**: Single industrial pair (oil/meal) results may not generalize to other commodity chains; structural supply-demand shifts can break historical spread bands.
- **Risk Boundary**: Commodity spread strategies still face margin calls, divergent limit moves, and delivery-month basis risk; for research and educational use only.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **Stephen_** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
