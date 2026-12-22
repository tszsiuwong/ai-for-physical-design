# 后端物理设计与 Timing Closure（时序收敛）

> 以 GDPx · Ergodex「VT01 Ibex ECO」任务为案例 · 整理日期：2026-12-22

## 1. 什么是后端物理设计与 Timing Closure

芯片设计前端产出 RTL 与网表后，**后端物理设计（Physical Design / Backend）**负责把逻辑网表变成可制造的版图（GDS/DEF），并保证它在目标工艺、目标频率下满足时序、功耗、面积与物理规则。

**Timing Closure（时序收敛）** 是其中的核心目标：让设计在所有签核工艺角（corner）下：

- **Setup** 满足：数据在时钟沿前足够早到达（`arrival + setup ≤ required`）；
- **Hold** 满足：数据在时钟沿后保持足够久（`arrival ≥ required + hold`）；
- 同时不破坏 **DRV**（max transition / max capacitance / max fanout）、面积、功耗、线长与可布线性。

> 一句话：后端不是“画版图”，而是在物理约束下反复做**实现 → 测量 → 修正**的闭环；闭环速度决定收敛速度。

## 2. 物理设计标准流程

| 阶段 | 做什么 | 关键产出 / 检查 |
|---|---|---|
| 输入准备 | 读入网表、SDC、PDK、LEF、lib | 网表、约束、工艺文件一致 |
| Floorplan | 确定 die/core 面积、macro 摆放、pin 分配 | DIEAREA、利用率、宏位置 |
| Power Plan | 建立电源网络（ring/stripe/rail） | IR drop、EM |
| Placement | 标准单元布局 | 拥塞、线长、时序预估 |
| CTS | 时钟树综合 | skew、latency、时钟功耗 |
| Routing | 全局/详细布线 | DRC、串扰、绕线拥塞 |
| 寄生提取 + STA | 提取 RC，做静态时序分析 | setup/hold slack、WNS/TNS |
| Signoff | STA、DRC、LVS、IR/EM、等价检查 | 签核通过 |
| ECO | 工程变更，局部修时序/功能 | 小改动、LEC 等价、签核通过 |
| Tapeout | 输出 GDS、掩模与流片 | 硅验证 |

## 3. Timing 基础速查

- **周期与频率**：`f = 1 / T`；2.2 ns ≈ **454.5 MHz**（0.455 GHz），1 ns = 1 GHz。
- **Slack = Required − Arrival**（setup）；hold 反之。slack < 0 即违例。
- **WNS / TNS**：最差负 slack / 总负 slack，衡量违例严重程度。
- **Effective Clock Period (ECP)**：综合衡量关键路径的等效时钟周期，越低越好。
- **时钟不确定度（uncertainty）**：给 jitter/skew 留的余量；例如周期 5% 即 2.2 ns 时钟扣 110 ps。
- **I/O 约束**：如输入在周期 30% 到达、输出在 70% 被要求，会压缩可用逻辑时间。
- **Corner**：工艺/电压/温度组合（如 typical、ff、ss）。签核需覆盖要求的角。
- **LEC（逻辑等价检查）**：证明改后的网表与 RTL/参考网表功能等价；顺序 LEC 还要求寄存器匹配正确。

## 4. 案例：Ergodex · VT01 Ibex ECO

**任务目标**：对已布线的 **Ibex RISC-V 核**（`ibex_core`，Nangate45）做一次 **timing ECO**，在满足等价与物理签核的前提下尽可能降低 **ECP**。

**基线**：满足 2.2 ns 时钟（**454.5 MHz ≈ 0.455 GHz**），slack 33 ps，有效时钟周期 **ECP = 2.167 ns**（约 461.5 MHz）。

### 4.1 环境

- **时间**：8 小时 wall-clock，会话可能无预警结束（签核采用届时 `/app` 的内容）。
- **机器**：8 CPU 核、64 GiB RAM、无 GPU。
- **工艺**：Nangate45（FreePDK45）。
- **基线设计**：已布线的 Ibex core + 相关流程脚本与检查点。
- **设计规模**：`ibex_core` 是一个较小的 32 位 RISC-V 核；rollout 的顺序等价证明按名称匹配到约 **1,938 个状态元素**。ECO 预算为「改/删 ≤104 + 新增 ≤104」，属于局部微调。
  - 公开页面未给出任务的精确 instance 数。本地可在 ORFS/OpenROAD 测试设计中找到 Nangate45 的参考网表（如 `OpenROAD/src/gpl/test/design/nangate45/ibex_core/ibex_core.v`，另有 `RePlAce-standalone`、`CircuitOps` 中的相同副本）：**29,301 个 instance**（DEF `COMPONENTS` 同为 29,301），其中时序单元 **3,748 个**（`DFFR_X1` 3,744 + `DFFS_X1` 4）。
  - 注意：这是 OpenROAD 测试用配置，与 GDPx 任务的基线（LEC 约 1,938 个状态元素）**不是同一版本**，不能直接当作任务的 instance 数。

### 4.2 允许改什么（核心约束）

1. **只通过提交脚本生效**：所有 ECO 改动必须写在 `/app/eco.tcl`（以及它 source 的 `hooks/*.tcl`、`helpers/*.py`）里；`/app` 其他内容不可改动。
2. **改动预算**：最多修改或删除 **104** 个现有单元，且最多新增 **104** 个单元。
3. **只能加组合逻辑**：禁止新增 flop、latch、clock gate、clock net，或任何可能驱动时钟网络的逻辑。
4. **顺序 LEC**：寄存器按名字与 RTL 匹配，必须保留寄存器实例名（或 Q 网络名）；禁止 retiming、增加流水延迟或新增 timing exception。
5. **物理与 PPA 上限**：setup/hold 都要满足；面积、功耗、线长不超过 `/task/contract.json` 中的上限；通过物理签核检查。
6. **签核耗时**：签核会在干净环境中从 RTL 重建前缀、应用你的 ECO 再重布线，整个过程须在 **2.5 小时**内完成。

### 4.3 可用命令

- `orfs-agent-run eco`：从已布线检查点快速试跑 ECO，用于迭代。
- `orfs-agent-run finish`：从 RTL 重建、应用 ECO 并重布线，行为等同签核。
- 规则与契约文件：`/task/eco_spec.md`、`/task/contract.json`。

### 4.4 求解思路（Playbook）

1. **读规则**：先读 `eco_spec.md`、`contract.json`、基线时序报告，明确单元预算、面积/功耗/线长上限与 LEC 规则。
2. **找瓶颈**：从 STA 报告中定位限制 ECP 的关键路径；区分真实逻辑延迟、绕线延迟、转换时间/负载问题。
3. **选手段**（都在“仅组合逻辑 + 104 单元”预算内）：
   - 对关键路径驱动弱、负载大的单元做**换大驱动（upsize）**；
   - 长线/高扇出处插入**缓冲器**或做局部**逻辑重构**；
   - 优化高负载网络的 transition，间接减少下游延迟；
   - 谨慎处理非关键路径，避免引入 hold 违例或拥塞。
4. **快速迭代**：用 `orfs-agent-run eco` 小步试改，每次看 ECP、setup/hold、DRC、面积/功耗/线长与改动计数。
5. **守住约束**：改动数 ≤104+104；不碰寄存器命名与时钟逻辑；不新增 timing exception；保持 LEC。
6. **最终验证**：跑 `orfs-agent-run finish` 确认从 RTL 重建路径同样通过，且在 2.5 小时内完成；把最终脚本留在 `/app`。

### 4.5 常见陷阱

- 加单元时不小心引入 latch/clock 相关逻辑 → 直接违规。
- 换单元或删单元时改到寄存器命名/连接 → 顺序 LEC 失败或寄存器不匹配。
- 只盯 setup 导致 hold 违例；或只修一条路径导致其他路径/拥塞变差。
- 改动超预算（修改/删除/新增分别计数）。
- 依赖 `/app` 之外的临时文件 → 签核时丢失。
- 签核重建超 2.5 小时 → 直接失败。

## 5. EDA 工具链与 Timing 报告链路

### 5.1 用到的 EDA 工具

| 工具 / 组件 | 在任务中的角色 |
|---|---|
| **ORFS（OpenROAD-flow-scripts）** | 开源 RTL→GDS 流程框架；提供综合、实现与报告脚本；`orfs-agent-run` 是对它的任务封装 |
| **OpenROAD** | Floorplan、Placement、CTS、Routing，以及 ECO 应用与增量重布线 |
| **OpenSTA（`sta` / `dbSta`）** | OpenROAD 内置的静态时序分析引擎；读入 SDC、寄生 RC 与工艺库，计算 setup/hold slack、关键路径与 ECP |
| **Yosys + slang** | ORFS 综合流程（`synth.tcl`、`synth_preamble.tcl`、`read_slang`），用于从 RTL 重建网表 |
| **ABC（配合 Yosys）** | 顺序等价检查 / frame proof；rollout 记录显示全部 1,938 个状态元素匹配、7,858 个 frame 输出被证明 |
| **任务封装脚本 `/opt/tflow/`** | `task_run.py`、`eco_route.tcl`、`eco_delta.py`，驱动 ECO 试跑与签核 |
| **Nangate45（FreePDK45）** | 45nm 标准单元库与工艺文件 |
| **Ibex（`ibex_core`）** | 待优化的 RISC-V 核 |
| **Python 辅助脚本** | 解析报告、导出时序路径、搜索单元替换方案、生成 `eco.tcl` |

> 说明：公开页面只披露部分流程脚本；以上工具名来自任务说明与 rollout 记录。
>
> 本案例走的是**开源 EDA 栈**；对应的商业工具通常是 PrimeTime / Tempus（STA）、ICC2 / Innovus（实现）、Formality / Conformal（LEC）等。

### 5.2 Timing 的测量与报告方式

- **基线报告**：`/task/baseline/flow-logs/6_report.json` 包含 `setup_slack`、`power__total`、`design__instance__area`、`time` 等指标；`/task/baseline/reports/power.json` 记录功耗；基线网表为 `/task/baseline/6_final.v`。
- **ECP 口径**：基线在 2.2 ns（454.5 MHz）时钟下 setup slack 为 33 ps，所以 **ECP = 2.2 ns − 0.033 ns = 2.167 ns**（约 461.5 MHz），即“标称周期 − 最差 setup slack”。
- **分析流程**：每次 ECO 后，OpenROAD 重布线并提取寄生参数，OpenSTA 重新计算 setup/hold slack、关键路径与 ECP；同时检查布线 DRC、天线效应、面积/功耗/线长上限和顺序 LEC。
- **逐路径分析**：Rollout 中智能体用 Python 配合 OpenSTA 的 Tcl/C++ 接口（如 `getTimingPaths`、`getEndpointSlacks`、`getPinSlack`、`getPinArrival`）导出最差路径和逐 pin 到达时间，并统计 100 条最差 setup 路径寻找共同瓶颈；相关文件有 `path.json`、`probe.log`、`fa_paths.log`、`read_timing.log`。
- **迭代日志**：`/tmp/tflow-eco/apply.log`（带 `ECO_*` 标记）、`route.log`、`verify.log`、`delta.json`，以及每次试跑的 `trial*.log`。
- **迭代闭环**：`orfs-agent-run eco`（从布线检查点快速试跑）→ 查看 ECP / slack / DRC / PPA / 改动数 → 调整 `eco.tcl` → 最终 `orfs-agent-run finish`（从 RTL 重建 + 应用 ECO + 重布线，等同签核）。
- **Rollout 结果示例**：7 个单元替换把 ECP 从 2.1671 ns（约 461.4 MHz）降到 2.1465 ns（约 465.9 MHz），setup/hold 满足，零布线 DRC / 天线违例。

## 6. 术语表

| 术语 | 含义 |
|---|---|
| ECO | Engineering Change Order，对已实现设计的局部工程修改 |
| STA | Static Timing Analysis，静态时序分析 |
| ECP | Effective Clock Period，有效时钟周期 |
| Slack | 时序余量；负值表示违例 |
| WNS / TNS | 最差负余量 / 负余量总和 |
| LEC | Logical Equivalence Checking，逻辑等价检查 |
| CTS | Clock Tree Synthesis，时钟树综合 |
| DRV | Design Rule Violation（max tran/cap/fanout 等） |
| DEF / GDS | 版图交换格式 / 最终版图数据 |
| ORFS | OpenROAD-flow-scripts，开源 RTL→GDS 流程 |
| Nangate45 | 基于 FreePDK45 的 45nm 标准单元库 |

## 7. 参考链接

- Ergodex · VT01 Ibex ECO：<https://gdpx.semianalysis.com/rollouts/vt01-ibex-eco>
- GDPx Chip Design 领域：<https://gdpx.semianalysis.com/domains/chip-design>
- OpenROAD 文档：<https://openroad.readthedocs.io/>
- OpenROAD-flow-scripts：<https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts>
- Ibex RISC-V 核：<https://github.com/lowRISC/ibex>
- OpenSTA：<https://github.com/parallaxsw/OpenSTA>
