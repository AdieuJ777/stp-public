# STP 项目背景与接手说明

本文面向第一次接触 STP 的开发者或 Agent，也用于隔一段时间后重新接手。目标是在 10 分钟内建立正确的项目认知：它要解决什么问题、核心设计为什么是这样、代码在哪里、哪些数字可信、哪些边界不能越过。

> 所有数字都可以用文末的命令重新验证；文档与代码不一致时，以代码和测试为准。

---

## 1. 一句话

**STP（Structured Task Protocol）是一个面向结构化 LLM 工作流的双模式编排框架：脚本 API 和图 API 生成同一份 `TaskIR`，由同一个可恢复、可审计的 `TaskRuntime` 执行。**

它关注的不是“让 Agent 更聪明”，而是：

> 让结构化 LLM 工作流更可靠、更可恢复、更可审计。

当前定位是 **research prototype**，不是生产级框架。

---

## 2. 要解决的问题

面向**结构化、长流程、需要审计和恢复**的 LLM 工作流，现有做法有三个痛点：

1. **表达方式分叉**：脚本适合快速迭代，图适合精细控制；两套实现容易语义漂移。
2. **恢复不安全**：整体重跑会重复副作用；只记录“下一个步骤”覆盖不了分支与汇合。
3. **过程不可审计**：两次运行结果不同时，分不清是模型、工具还是框架的问题。

STP 的应对是一套组合：契约先行、双前端共享同一 IR、统一运行时、可恢复检查点、事件溯源。

---

## 3. 核心设计

| 层 | 做法 |
|---|---|
| 契约 | `TaskSpec` 用 JSON Schema 描述输入/输出/步骤/工具；执行前静态校验计划结构 |
| 计划 | `TaskIR` 只有 4 种节点：`step / branch / join / end`，限定为 DAG |
| 双前端 | 脚本在**构建期**登记节点并返回 `Ref`；图 API 显式建节点与边；两者共用 `PlanBuilder` |
| 运行时 | 单一 `TaskRuntime`：调度、重试、退避、超时、步数/模型调用限制、取消、检查点、恢复、事件 |
| 恢复 | 从 entry **重放遍历**，已完成节点只发 `STEP_SKIPPED`；恢复前校验版本/计划/输入/路由/副作用 |
| 审计 | 严格递增 `seq` 的事件流 + `compare_runs` 可观察结果比较 |

### 3.1 八条不可退让的设计决策

1. **构建期与运行期分离**：`@task` 函数在构建期执行，`ctx.step()` 只登记节点、返回 `Ref`，不调用工具或模型。所以**脚本是先构造图，而不是被解析成图**——不需要 AST 转换，也不承诺“任意 Python 转图”。
2. **单一 TaskIR + 单一 TaskRuntime**：不存在第二条执行路径；前端只负责构造计划。
3. **脚本是受限前端**：顺序 + 条件分支 + 自动 join + 单 end；多 end、共享节点、菱形、任意 DAG 是图模式独有能力。**等价性以可观察行为为准，不以 IR 形状为准。**
4. **恢复用重放遍历**：新建 `TaskRun`（终态不可逆），用 `resumed_from_run_id` + `lineage_id` 保留谱系；不依赖 `next_step_id` 跳转。
5. **幂等键跨尝试稳定**：`lineage_id:node_id:step_index`；`call_id` 只用于单次调用诊断。
6. **副作用安全优先**：非幂等工具 + `UNKNOWN` 结果 → 拒绝自动恢复；无法证明可重试时直接失败，而不是继续重试。
7. **检查点默认加密、原子写入**：临时文件 + `fsync` + `os.replace`，AES-GCM 信封，密钥来自 `STP_CHECKPOINT_KEY` / 构造参数 / 本地 `.checkpoint.key`。
8. **等价性 = 五个可观察维度**：最终状态、错误码、指定输出字段、重试次数、工具调用序列；不比较事件顺序和节点名。

### 3.2 身份边界

- 不是“又一个 LangGraph”，也不是通用 durable execution 平台。
- **dual-mode 是身份，durable 是基础设施。**
- 明确不做：多 Agent 群体协作、向量库/长期记忆、Web 编排 UI、模型训练、通用 RAG。
- 新增控制流/能力前，先确认脚本与图两端都能表达，并补差分测试。

---

## 4. 代码地图

```text
stp/
├── models.py        TaskSpec / TaskRun / TaskStatus / EventType / ToolSpec / ExecutionEvent
├── plan.py          PlanNode / TaskIR / PlanBuilder（两个前端共用）
├── script.py        脚本 API：BuildContext、@task、ScriptTask
├── graph.py         图 API：GraphBuilder、GraphTask
├── refs.py          构建期符号引用 Ref 与运行期 resolve()
├── validation.py    validate_plan()：结构、可达性、环、输出键、max_steps
├── executor.py      TaskRuntime：调度、重试、限制、取消、恢复、检查点触发
├── context.py       ExecutionContext：状态、快照、call_tool / call_llm / call_function
├── checkpoint.py    Checkpoint、plan_hash、spec_hash、JsonCheckpointStore
├── events.py        EventBus（seq、脱敏、sink 错误收集）
├── stores.py        InMemory / Jsonl / Sqlite 事件存储
├── diff.py          compare_runs()
├── errors.py        统一错误码
├── redaction.py     事件负载轻量脱敏
├── schema.py        JSON Schema 辅助与 validate_instance
├── llm.py           LLMBackend、MockLLM、OpenAICompatBackend
├── tools.py         Tool 基类、FunctionTool、CalculatorTool、ToolRegistry
├── tokens.py        CancellationToken、PauseToken（暂停尚未接线）
└── demo/accounting.py  记账 Demo
```

关键入口：

- 执行：`TaskRuntime.run()` / `.resume()`（`executor.py`）
- 图推进：`_execute_graph()`（`resolved` / `active` 集合）
- 步骤执行：`_execute_step()`（检查点写入在重试 `try/except` 之外）
- 恢复安全性：`_resume_safety()`
- 静态校验：`validate_plan()`（`validation.py`）

---

## 5. 当前状态

| 项 | 值 |
|---|---|
| 版本 | `0.2.0` |
| Python | `>=3.11` |
| 测试 | **112 passed**（约 7 s） |
| 核心包 | 约 4600 行 |
| 测试代码 | 约 4200 行 |
| 实验数据冻结 commit | `6a4256a`（`env.json` 中 `git_dirty: false`） |

能力覆盖：DAG 顺序/分支/汇合、静态校验、契约校验、重试与退避、超时、步数与模型调用限制、取消、检查点与恢复、事件存储、双模式差分、多 run 事件隔离。

### 5.1 实验与可信数字

| 实验 | 问题 | 结果 |
|---|---|---|
| E1 | 双模式是否行为等价 | 12/12 等价 |
| E2 | 恢复是否安全有效 | 安全恢复 4/4；危险拒绝 5/5；重复执行 0/5；中位 5.30 ms |
| E3 | 检查点开销 | 每步 1.8–2.0 ms；20 步加密 p95 46.58 ms |
| E4 | 静态校验拦截率 | 7/7 执行前拦截；0 误报 |
| E5 | 统一运行时收益 | 共享运行时 2994 LOC（90%），前端 334 LOC（10%）；13/13 能力 |
| E6 | 与 LangGraph 的有限对照 | T1 LOC 82/70/62；T2 LOC 56/40；两侧重复执行 0 |
| E7 | 真实模型冒烟 | Ollama `qwen2.5:1.5b` 3/3 成功；中位 243.23 ms |

> E1–E6 使用确定性 MockLLM；E7 只验证真实模型链路可用，不评价准确率，不并入 E1–E6 的冻结数据。

复现命令见 [`bench/experiments/README.md`](../bench/experiments/README.md)。

---

## 6. 已知限制与债务

### 6.1 实现限制

- 只支持 DAG：无循环、并行、子图、跨进程调度；
- 暂停/人工审批（`PAUSED`、`PauseToken`）只在状态机中预留；
- `plan_hash` / `spec_hash` 是结构哈希，不覆盖函数体、条件函数和验证器实现；
- 恢复不恢复外部系统状态，副作用仍需工具侧按幂等键去重；
- 检查点密钥是本地文件/环境变量，不等同于 KMS；
- 事件脱敏是启发式的。

### 6.2 待修债务（见 [`0.3.0_backlog.md`](0.3.0_backlog.md)）

| 项 | 状态 |
|---|---|
| 幂等键跨重试不稳定 | ✅ 已修 |
| 同步 callable 阻塞事件循环 | ✅ 已修 |
| checkpoint 明文落盘 | ✅ 已修 |
| 多 run 事件互相覆盖 | ✅ 已修 |
| `max_steps` 静态/运行时口径不一致 | ❌ 静态只数 step，运行时把 branch 也算 |
| `retryable_errors` 未接线 | ❌ 声明了但未生效 |
| `required_permissions` / `allow_concurrent` / `PauseToken` | ❌ 声明未生效 |
| `plan_hash` 不覆盖函数体 | ❌ 需要 `code_revision` |
| checkpoint 无保留策略 | ❌ 长期运行会无限增长 |
| LLM 400 全量回退 | ❌ 会掩盖真实请求错误 |

**原则：这些修完之前，不要加 Loop / Parallel / Subgraph。** 控制流越多，检查点和恢复语义越难验证。

---

## 7. 开发约定

1. **新增控制流或能力必须双端可用**，或明确标记为单模式 experimental；并补差分测试。
2. **双模式不一致时优先修语义**，不要在文档里解释差异。
3. **公共 API 不说谎**：声明了的字段要么生效，要么移除/标记 experimental。
4. **实验数据只在干净工作区生成**（见 §8）。
5. 改动后至少运行 `uv run pytest`；影响执行路径时补对应用例。

---

## 8. 常见坑

1. **`git_dirty` 假阳性**：`env_metadata()` 用 `git status --porcelain` 判断脏工作区，而 `bench/*/results/` 本身受版本控制。连续重跑实验时，第一个实验就会把工作区弄脏，后续 `env.json` 会记录错误的 commit 状态。要么每个实验前恢复干净，要么在判断时用 pathspec 排除 `bench/*/results/`。
2. **Windows chmod 无效**：检查点 0600 / 0700 权限收紧在 Windows 上可能失败，代码已容忍；不要据此认为安全策略失效。
3. **`.venv` 绑定绝对路径**：换机器或改目录名后必须重新 `uv sync`。
4. **包名与目录同名**：仓库根是 `stp/`，包也是 `stp/`；`stp/executor.py` 才是执行器。
5. **同步函数超时不能杀线程**：超时后同步函数可能仍在后台完成，这是已知边界。
6. **MockLLM 不是真实模型**：测试和主实验的确定性来自 MockLLM，不代表真实模型行为分布。

---

## 9. 验证与快速上手

```bash
uv sync --extra dev
uv run pytest                       # 112 passed

# 主实验（确定性）
uv run python bench/experiments/e1_equivalence.py
uv run python bench/experiments/e2_recovery.py
uv run python bench/experiments/e3_overhead.py
uv run python bench/experiments/e4_validation.py
uv run python bench/experiments/e5_runtime_benefit.py
uv run python bench/experiments/collect_results.py

# 外部对照（可选依赖）
uv sync --extra e6
uv run python bench/e6_langgraph/run_compare.py
uv run python bench/e6_langgraph/measure.py

# 真实模型冒烟（需要本机 Ollama）
ollama pull qwen2.5:1.5b
uv run python bench/experiments/e7_ollama_smoke.py
```

跑 Demo：

```bash
ollama serve                       # 另开终端
uv run stp-demo                    # 默认 qwen3:8b，可用 STP_LLM_MODEL 覆盖
```

---

## 10. 文档索引

| 文档 | 用途 |
|---|---|
| [`README.md`](../README.md) | 快速开始、API 示例、范围与限制 |
| [`dual_mode_matrix.md`](dual_mode_matrix.md) | 双模式能力矩阵、五层 parity、缺口清单 |
| [`p1_traceability.md`](p1_traceability.md) | FR/AT/NFR → 实现/测试映射 |
| [`p1_acceptance_report.md`](p1_acceptance_report.md) | 验收报告与实验证据 |
| [`p1_evidence_recheck.md`](p1_evidence_recheck.md) | 需求证据链复核与设计偏差 |
| [`0.3.0_backlog.md`](0.3.0_backlog.md) | 可信执行债务、验收标准、优先级 |
| [`../bench/experiments/README.md`](../bench/experiments/README.md) | 各实验的用法与口径 |
| [`../bench/e6_langgraph/README.md`](../bench/e6_langgraph/README.md) | E6 对照的公平性边界 |

---

## 11. 一句话交接

**如果只记住三件事：**（1）脚本和图共享同一 IR 与运行时，这是项目身份；（2）等价性只在受支持的计划形状和定义的可观察维度内成立；（3）先修可信执行债务，再扩控制流。
