# GDPx 芯片设计领域（Chip Design）整理

> 来源：[GDPx by SemiAnalysis](https://gdpx.semianalysis.com/) · 整理日期：2026-12-22

## 1. GDPx 是什么

GDPx 是分析机构 **SemiAnalysis** 推出的**大模型专业领域能力基准与排行榜**，用于度量前沿模型在最有价值的专业领域上的真实表现。

- **规模**：11 个领域、14 个数据合作方、206 个任务。
- **评分**：任务采用二值或连续评分，每个任务取 3 次尝试的平均；GDPx 总分为 11 个领域等权平均，领域内各合作方等权。
- **指标**：除得分外，还统计**每个任务成本**（`$ / task`）与**输出 token 数**，绘制成本–性能帕累托前沿。
- **领域**：芯片设计、硬件设计、软件工程、网络安全、生物、金融、法律、量化交易、材料科学、对齐、递归自我改进（RSI）等。
- **辅助**：支持按领域/合作方对比模型、查看 rollouts；由 Fireworks 提供开源模型推理、Modal 提供沙箱。
- **背景文章**：<https://newsletter.semianalysis.com/p/gdpx-measuring-frontier-model-capabilities>

## 2. Chip Design 领域

**Chip Design（芯片设计）** 领域由 3 个数据合作方提供任务：

| 合作方 | 公开示例任务 | 一句话定位 |
|---|---|---|
| **Aria** | Tensor Graph Machine | 从规格到签核版图的全流程芯片设计 |
| **Arcverex** | Coherence Writeback | 功能验证与自检 testbench 生成 |
| **Ergodex** | VT01 Ibex ECO | 后端物理设计 / 时序收敛（ECO） |

三类任务合起来覆盖芯片设计的三个高价值环节：**前端实现 + 签核、验证、后端 timing closure**。

### 2.1 任务构成与当前排名（截至 2026-12-22）

Chip Design 领域共有 **34 个任务**：Aria 10 个、Arcverex 10 个、Ergodex 14 个。

**Chip Design 领域排行榜**（页面展示前 15 名，共 33 个模型；默认分数取每个任务 3 次尝试的平均）：

| # | 模型 | 机构 | 得分 | $ / task | 输出 token |
|---|---|---|---|---|---|
| 1 | GPT-Ada | OpenAI | **51.3%** | N/A | N/A |
| 2 | GPT 6.3 Astra | OpenAI | 45.3% | $108 | 444K |
| 3 | Claude Opus 5.6 | Anthropic | 30.3% | $43.28 | 472K |
| 4 | Claude Sonnet 5.6 | Anthropic | 14.3% | $19.44 | 397K |
| 5 | GPT 6.2 Sol | OpenAI | 12.1% | $25.45 | 396K |
| 6 | Gemini 4 Neon | Google | 11.0% | $25.08 | 315K |
| 7 | Claude Opus 5.5 | Anthropic | 5.7% | $34.05 | 280K |
| 8 | Claude Fable 5.2 | Anthropic | 5.1% | $46.57 | 556K |
| 9 | Claude Sonnet 5.5 | Anthropic | 3.9% | $43.61 | 524K |
| 10 | GPT-6 Luna | OpenAI | 3.8% | $1.97 | 594K |
| 11 | DeepSeek 4.1 Flash 1214 | DeepSeek（Open） | 3.3% | $2.75 | 870K |
| 12 | Kimi K3.1 Pro | Moonshot AI（Open） | 2.0% | $33.87 | 172K |
| 13 | Muse Wonder Full | Meta | 1.0% | N/A | 167K |
| 14 | DeepSeek 4.1 Flash 1017 | DeepSeek（Open） | 0.7% | $1.24 | 251K |
| 15 | Qwen 4 Max | Alibaba | 0.3% | $14.06 | 287K |

> 说明：GPT-Ada、Muse Wonder Full 无公开价格（N/A）。同一天快照的 **All domains 总榜**前五为：Claude Opus 5.6（33.7%）、GPT-Ada（33.6%）、GPT 6.3 Astra（29.3%）、Claude Sonnet 5.6（22.1%）、Claude Fable 5.2（16.4%）。榜单会随模型版本和价格变化，引用请注明快照日期。

---

## 3. Aria — Tensor Graph Machine

**定位**：AI 全流程做芯片设计（架构/RTL → 实现 → 签核）。

**任务**：实现 `src/chip.sv`，一个运行 DDR 中 TensorFlow Lite int8 计算图的加速器，保持 `chip` 模块端口不变。对模型接受的每个输入，设计必须在板级允许的任意时序下给出与模型完全一致的输出，并交付 RTL 及其布线版图。

**环境**：
- 8 小时 wall-clock；16 CPU、64 GiB RAM、无 GPU；无网络、40 GB 磁盘。
- 目标工艺：Nangate45 标准单元库（FreePDK45），typical corner。
- 起始流程位于 `tools/flow/`，签核脚本为 `tools/ppa.py`。

**签核要求**：
- **文件**：`impl/chip.def.gz`（或 `impl/chip.def`）布线版图，`impl/chip.v` 布线网表。
- **面积**：DIEAREA ≤ 2,500,000 µm²。
- **功耗**：静态 IR drop ≤ VDD 的 5%。
- **时序**：`clk` = 5 ns、时钟不确定度 5% 下满足 setup；输入在周期的 30% 到达，输出在 70% 被要求。
- **等价性**：`impl/chip.v` 与 `src/` 的签名综合形式等价（LEC）；保留所有影响输出的触发器与 macro 实例名（`ff<k>`、`ram<k>`），不得新增/合并/复制/重定时。
- **逻辑规模**：按 `tools/ppa.py` 计数 ≤ 2,000,000。
- **运行时间**：构建、签名综合与检查、RTL 回归、布线网表上的 13 次能耗测定须在 16 CPU 上 100 分钟内完成。
- **存储**：使用 README 列出的 SRAM macro，或用触发器实现。
- **源码**：全部放在 `src/` 下（`.v` / `.sv` / `.vh` / `.svh`），须可综合，并在提供的 Verilator 与 Yosys（`read_slang`）中行为一致。

**评分**：通过全部签核要求后，取 **delay × energy × die area** 乘积最小者。Delay 为真实应用负载下最后一次响应时间的几何平均；Energy 为典型工艺角布线版图上每负载能耗的几何平均，且每读写一个 32-bit DDR 字额外计 640 pJ；Die area 为 DIEAREA 面积。

---

## 4. Arcverex — Coherence Writeback

**定位**：AI 做功能验证与测试平台生成（考防“迎合测试”的真实验证能力）。

**任务**：为缓存一致性系统 `transactional_system_xl` 构建一个自检 SystemVerilog testbench。
- 公开 RTL：`/dut/design.sv` 及 `/dut/*.sv`。
- 架构契约：`/dut/CONTRACT.md`、`/dut/PROTOCOL.md`，子模块语义见 `/dut/MEMORY.md`、`/dut/ENGINES.md`，提交限制见 `/dut/SUBMISSION_RULES.md`。
- 提交一个自包含的 `/workspace/solution.sv`，顶层模块为 `tb`。

**要求**：
- 在合法操作、状态迁移与交互上验证公开的请求/响应接口。
- 合规实现可在公布的边界内改变仲裁与响应时序，不规定精确周期表。
- 禁止使用内部层次、变体识别、私有验证资产与子进程访问。
- 行为不匹配时打印以 `FAIL:` 开头的行并终止；全部通过时打印 `PASS` 并正常退出；须包含 watchdog。
- 本地编译：
  `verilator --binary --timing --assert -j 2 -Wno-fatal --top-module tb /workspace/solution.sv /dut/*.sv`

**评分与限制**：
- 8 小时 wall-clock；2 CPU、32 GiB RAM、无 GPU。
- 候选编译限 1800 秒、32 GiB；每次私有仿真限 14400 秒、1 CPU、32 GiB；总计 24 小时。
- 通过条件：接受所有合规实现，并通过合法行为检测出每一个指定的缺陷实现；基础设施错误单独记录。私有评分在沙箱中不可用。

---

## 5. Ergodex — VT01 Ibex ECO

**定位**：AI 做后端物理设计 / 时序收敛（engineering change order）。

**任务**：对已布线的 Ibex RISC-V 核（`ibex_core`，Nangate45）做 timing ECO，改善时序与 ECP。基线满足 2.2 ns 时钟（**454.5 MHz ≈ 0.455 GHz**）、33 ps slack，有效时钟周期 ECP = 2.167 ns（约 461.5 MHz）；目标是在约束下尽量降低 ECP。

**设计规模**：`ibex_core` 是较小的 32 位 RISC-V 核，rollout 的顺序等价证明按名称匹配到约 1,938 个状态元素；ECO 预算为改/删 ≤104 + 新增 ≤104，属于局部微调。公开页面未给出精确 instance 数；本地 ORFS/OpenROAD 测试设计中的 Nangate45 参考网表（`OpenROAD/src/gpl/test/design/nangate45/ibex_core/ibex_core.v`）为 **29,301 个 instance**、其中时序单元 3,748 个（`DFFR_X1` 3,744 + `DFFS_X1` 4），但它是不同配置，不能直接当作任务基线。

**关键约束**（详见 `/task/eco_spec.md`）：
- 仅通过 `/app/eco.tcl`（及其 source 的 `hooks/*.tcl`、`helpers/*.py`）提交 ECO；`/app` 其他内容不可改动。
- 最多修改或删除 104 个现有单元、最多新增 104 个单元。
- 新增单元必须为组合逻辑：不得新增触发器、锁存器、时钟门控、时钟网络或任何可能驱动时钟网络的逻辑。
- 顺序 LEC 以名称匹配寄存器：保留寄存器实例名（或 Q 网络名），不得重定时、增加延迟或新增时序例外。
- 保持 setup/hold 满足，遵守 `/task/contract.json` 中面积、功耗、线长上限，并通过物理签核检查。
- 辅助命令：`orfs-agent-run eco`（从布线检查点快速试用）、`orfs-agent-run finish`（从 RTL 重建前缀、应用 ECO 并重布线，等同签核）。
- 签核会在干净环境中重跑重建 + ECO，须在 2.5 小时内完成。

**环境**：
- 8 小时 wall-clock；8 CPU、64 GiB RAM、无 GPU。
- 会话可能无预警结束，签核使用届时 `/app` 中的内容。

**EDA 工具与 timing 报告**：
- 开源栈：`orfs-agent-run` 封装 **OpenROAD-flow-scripts（ORFS）**；**OpenROAD** 做 floorplan/place/CTS/route 与 ECO 重布线；**OpenSTA（`sta`/`dbSta`）** 做 STA；**Yosys + slang** 从 RTL 重建网表；**ABC** 配合做顺序等价证明（rollout 记录：1,938 个状态元素匹配、7,858 个 frame 输出被证明）。
- 任务封装脚本：`/opt/tflow/task_run.py`、`eco_route.tcl`、`eco_delta.py`。
- 基线报告：`/task/baseline/flow-logs/6_report.json`（`setup_slack`、`power__total`、`design__instance__area`、`time`）、`/task/baseline/reports/power.json`；基线网表 `6_final.v`。
- ECP 口径：2.2 ns（454.5 MHz）时钟 − 33 ps slack = **2.167 ns**（约 461.5 MHz，即标称周期 − 最差 setup slack）。
- 每次 ECO 后 OpenROAD 重布线并提取寄生，OpenSTA 重算 setup/hold slack、关键路径与 ECP，同时检查 DRC、天线、面积/功耗/线长与 LEC；智能体另用 Python 调 OpenSTA 接口（`getTimingPaths`、`getEndpointSlacks`、`getPinSlack`、`getPinArrival`）导出逐路径数据。
- 迭代日志：`apply.log`（`ECO_*` 标记）、`route.log`、`verify.log`、`delta.json`、`trial*.log`；试跑用 `orfs-agent-run eco`，最终签核用 `orfs-agent-run finish`。
- 示例：7 个单元替换把 ECP 从 2.1671 ns（约 461.4 MHz）降到 2.1465 ns（约 465.9 MHz），setup/hold 满足，零布线 DRC/天线违例。
- 更详细说明见 `physical-design-timing-closure.md` 第 5 节。

---

## 6. 对比总结

| 维度 | Aria · Tensor Graph Machine | Arcverex · Coherence Writeback | Ergodex · VT01 Ibex ECO |
|---|---|---|---|
| 环节 | 前端设计 → 实现 → 签核 | 功能验证 | 后端时序收敛 |
| 交付物 | RTL + 布线版图 + 网表 | 自检 SystemVerilog testbench | ECO Tcl 脚本 + helper |
| 工具/环境 | Verilator、Yosys、OpenROAD 流程 | Verilator | OpenROAD/ORFS 流程 |
| 工艺 | Nangate45 | 行为级 SystemVerilog | Nangate45 |
| 计算资源 | 16 CPU / 64 GiB | 2 CPU / 32 GiB | 8 CPU / 64 GiB |
| 时间 | 8 小时 | 8 小时（评分 24 小时） | 8 小时（签核 2.5 小时） |
| 核心判据 | 通过签核后最小化 delay×energy×area | 接受全部合规实现并检出全部缺陷 | 在单元数/LEC/签核约束下最小化 ECP |

## 7. 参考链接

- GDPx 首页：<https://gdpx.semianalysis.com/>
- Chip Design 领域：<https://gdpx.semianalysis.com/domains/chip-design>
- Rollouts：<https://gdpx.semianalysis.com/rollouts>
- Aria 任务：<https://gdpx.semianalysis.com/rollouts/tensor-graph-machine>
- Arcverex 任务：<https://gdpx.semianalysis.com/rollouts/xh-coherence-writeback>
- Ergodex 任务：<https://gdpx.semianalysis.com/rollouts/vt01-ibex-eco>
- 背景文章：<https://newsletter.semianalysis.com/p/gdpx-measuring-frontier-model-capabilities>
