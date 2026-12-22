# AI for Physical Design

芯片后端物理设计、时序收敛（Timing Closure）与 AI for Chip 相关资料整理。

> 内容基于公开资料与 GDPx · Ergodex「VT01 Ibex ECO」任务整理；数据与工具链细节以来源页面为准。

## 文档

| 文档 | 内容 |
|---|---|
| [physical-design-timing-closure.md](physical-design-timing-closure.md) / [HTML](physical-design-timing-closure.html) | 后端物理设计流程、Timing 基础、VT01 Ibex ECO 案例、EDA 工具链与 timing 报告链路 |
| [gdpx-chip-design.md](gdpx-chip-design.md) / [HTML](gdpx-chip-design.html) | GDPx 芯片设计（Chip Design）领域：Aria / Arcverex / Ergodex 三个合作方的任务与评分 |

## 快速了解

- **物理设计 / Timing Closure**：把网表变成可制造版图，并在物理约束下让 setup/hold、DRV、面积、功耗、线长都满足要求。
- **案例设计**：已布线的 Ibex RISC-V 核（Nangate45，约 1,938 个状态元素），基线 2.2 ns 时钟（454.5 MHz ≈ 0.455 GHz）、33 ps slack，ECP = 2.167 ns（约 461.5 MHz）；在 104 改 + 104 增单元预算内尽量降低 ECP。本地 ORFS/OpenROAD 测试用 Nangate45 参考网表为 29,301 个 instance（含 3,748 个时序单元），是不同配置，仅作参考。
- **工具链**：OpenROAD-flow-scripts（ORFS）、OpenROAD、OpenSTA、Yosys + slang、ABC；任务封装脚本 `/opt/tflow/` 与 `orfs-agent-run`。
- **Timing 报告**：ORFS `6_report.json` 给出 `setup_slack` 等指标；ECP = 标称周期 − 最差 setup slack；每次 ECO 后重布线 + 寄生提取 + STA，并检查 DRC/天线/PPA 与顺序 LEC。
- **Chip Design 当前排名（2026-12-22 快照）**：领域共 34 个任务（Aria 10 / Arcverex 10 / Ergodex 14）；榜首 GPT-Ada 51.3%，GPT 6.3 Astra 45.3%，Claude Opus 5.6 30.3%。

## 来源

- GDPx：<https://gdpx.semianalysis.com/>
- Ergodex · VT01 Ibex ECO：<https://gdpx.semianalysis.com/rollouts/vt01-ibex-eco>
- OpenROAD-flow-scripts：<https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts>
- OpenROAD 文档：<https://openroad.readthedocs.io/>
- Ibex：<https://github.com/lowRISC/ibex>
