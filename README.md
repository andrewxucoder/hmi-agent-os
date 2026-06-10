# hmi-agent-os

> 一个**「内核 + 适配器」的人机交互 Agent OS**:一套 LLM 驱动的编排内核(意图解析 · DAG 规划 · 工具执行 · 安全过滤 · 记忆 · 主动策略 · 可观测性),靠 `EmbodimentAdapter` 在**车载 HMI** 与**桌面具身**两类场景间复用。源自车载 HMI / 导航 Agent / 多轮规划实践的系统抽象。

**核心主线**:把 LLM 从「对话模型」推进为能**感知状态、规划动作、调用工具、记住偏好、主动协助**的「交互操作系统」——**模型负责语义、确定性逻辑(schema / DAG 校验 / safety)兜底**,场景差异由 adapter 边界隔离。

## TL;DR — 是什么 / 不是什么

**是**:**一套可跨场景复用的 agent kernel**——意图 → DAG 计划 → 安全 → 执行 → 记忆的完整执行环,车载与具身共用同一内核,只换适配器。默认路径**零门槛**(无 API key / 无 Node / 无 MuJoCo)即可一键跑通全部。

**不是**:不是车载聊天助手;不接真实 CAN / 座舱硬件 / 量产车机(车载状态与工具均为可验证模拟);不是机器人部署框架(robosuite 路径只为验证 adapter 抽象)。

## 核心能力(按子系统)

按「内核 + 适配器」布局;内核与多数子系统跨场景复用,场景差异只落在 Adapters。

| 子系统 | 能力 |
|---|---|
| **Kernel** 编排内核 | AgentKernel 执行环(感知 → 意图 → 规划 → 安全 → 执行 → 记忆)· IntentParser · **Planner 防御式 DAG**(丢未知工具 / 重映射重复 `step_id` / 剪悬空依赖 / 拒环 / 拓扑排序)· ToolRegistry(OpenAI 风格 function-schema)· ProactivePolicy(疲劳 / 连续失败 + cooldown / quiet / threshold + RouteSelector A/B) |
| **LLM** 后端 | LLMClient 抽象 + Mock / DeepSeek / Anthropic(惰性加载;**默认 mock,零 key**) |
| **Adapters** 场景适配 | `EmbodimentAdapter` Protocol · **车载**(`VehicleState` + 5 工具 + FastAPI/WebSocket + React HUD)· **桌面具身**(`MockSimEnv` 零依赖 + 5 操作工具 + RoboSuite 可选真后端,smoke 20/20)· toy · humanoid(预留桩) |
| **Memory** 记忆 | SessionMemory(环形缓冲)· LongTermMemory(InMemory / JSONFile)· MemoryExtractor · 相关性召回 · provenance · 隐私 redaction · inspect / delete / export |
| **Safety** 安全 | SafetyGuard 执行前过滤 + 级联阻断 · ActionPlan 拒环 · 工具参数范围约束 |
| **Observability** 可观测 | StructuredLogger(JSONL)· MetricsEmitter · bad-case 规则挖掘 · Prometheus + Grafana 模板(可选) |

## 关键设计决策与取舍

- **内核 + 适配器,而非每个场景各做一套 agent** —— 状态感知 / 工具 / 硬件依赖全隔离进 `EmbodimentAdapter`,`AgentKernel` 保持稳定;换来车载与桌面具身**共用同一内核**、记忆跨场景交接,代价是每接一个新场景都要实现 adapter 契约。
- **LLM 只出语义,确定性逻辑兜底** —— 不端到端信任 LLM:Planner 对 DAG 输出做防御式清洗(丢未知工具 / 重映射重复 `step_id` / 剪悬空依赖 / 拒环 / 拓扑排序),IntentParser 任意输出回退 `UNKNOWN`;可执行性与安全不赌模型稳定性,代价是要维护这套校验规则。
- **记忆是内核级、与场景解耦** —— 偏好 / 事件 / provenance 存内核,按相关性召回注入 planner 上下文,故车载产生的偏好能被具身场景读到;默认隐私(通信类不记录、导出 redaction),代价是暂用可解释的 `rank_facts` 而非向量库。
- **默认零依赖,重资产一律 opt-in** —— Mock LLM / MockSimEnv 为默认路径,robosuite / Node / Prometheus 皆可选 extra;换来零 key 一键可跑、CI 不碰 MuJoCo,真后端按需接入。

> 这些决策「真能跑」的证据见 Quick Start、上方 HUD 截图与验证结果(231 测试 · robosuite 20/20 · 跨场景记忆 demo)——本节专注 *why*。

## Quick Start

需要 Python ≥ 3.11。核心仅依赖 `pydantic`;`dev` / `server` / `embodied-robosuite` 等为可选 extra。

```bash
pip install -e ".[dev]"

# 一键 alpha demo:toy + 车载 5 任务 + 桌面具身 5 任务 + 跨场景记忆 + bad-case 挖掘
python scripts/run_alpha_demo.py
python scripts/run_alpha_demo.py --with-quality     # 串起 ruff + mypy + pytest + demo

# 单场景 demo(全部离线,无需 API key)
python examples/in_vehicle_5_tasks_demo.py
python examples/embodied_5_tasks_demo.py
python examples/cross_scenario_handoff_demo.py

# 车载 HUD(可选):FastAPI 后端 + React 前端
python scripts/run_in_vehicle_server.py             # /api/* + /ws
cd web/in-vehicle-hud && npm run dev

# 真 robosuite 后端(可选)
pip install -e ".[embodied-robosuite]"
python examples/embodied_robosuite_smoke.py
```


## 车载 HUD(实跑截图)

FastAPI / WebSocket 后端(mock LLM,默认零 key)+ React/Vite HUD 实跑:

**主界面** —— 导航 / 媒体 / 空调 / 消息 / 对话 / telemetry 六面板同屏,右上 `connected` 即 WebSocket 已连:

![车载 HUD 主界面](picture/in-vehicle-hub-1.png)

**proactive 主动建议** —— 发「我有点累」→ `suggest_break`:MESSAGES 出现 FATIGUE HINT + 休息建议,telemetry 显示 `reason=fatigue` 的计划:

![HUD proactive 主动建议](picture/in-vehicle-hub-2.png)

## 系统架构(内核 + 适配器)

```text
user input → IntentParser → Planner + ToolRegistry → SafetyGuard
          → EmbodimentAdapter → tool execution / state update
          → memory write + structured logs + proactive policy
```

- 固定执行流水线(上图)由 **AgentKernel** 编排;场景差异全部落在 **EmbodimentAdapter**(状态感知 + 工具 + 执行接口),故车载 / 具身 / 未来硬件共享同一内核。
- LLM 只在 IntentParser / Planner 处出语义,**SafetyGuard + DAG 校验**在执行前兜底;各子系统职责见上方「核心能力」表。

## 项目结构

```text
src/hmi_agent_os/
  schemas/        # Intent · ContextSnapshot · ActionPlan · Fact · Safety · Proactive(pydantic)
  protocols/      # EmbodimentAdapter · MetricsEmitter · RouteSelector · SafetyGuard(接口 + 默认实现)
  kernel/         # AgentKernel · IntentParser · Planner · ProactivePolicy
  llm/            # LLMClient 抽象 + Mock / DeepSeek / Anthropic(惰性加载)
  memory/         # SessionMemory · LongTermMemory · MemoryExtractor · privacy · relevance
  tools/          # ToolRegistry
  observability/  # StructuredLogger(JSONL)· metrics emitter · bad-case 挖掘
  adapters/
    in_vehicle/   # VehicleState · 5 工具 · adapter · FastAPI/WebSocket server
    embodied/     # SceneState · MockSimEnv(零依赖)· 5 操作工具 · RoboSuiteEnv(可选真后端)
    toy.py        # 最小 demo adapter
    humanoid.py   # 未来硬件 adapter 边界(占位桩)

web/in-vehicle-hud/   # React + Vite + TypeScript 车载 HUD 原型
examples/             # 离线 demo:车载 / 具身 / 跨场景记忆交接
scripts/              # run_alpha_demo · run_in_vehicle_server · run_robosuite_success_rate · extract_bad_cases
tests/                # 231 passed(ruff + mypy clean)
```

## 当前边界

- 处于**研究工程 + alpha 原型**阶段:车载状态与工具为**可验证模拟**,不接真实 CAN / 座舱硬件 / 量产车机服务。
- 桌面具身 / RoboSuite 路径用于验证 adapter 抽象,**不声明真实机器人部署**;RoboSuite 真后端为可选 extra。
- 主动策略当前**以规则为主**,后续可替换为学习型策略。
- 长期记忆强调**可解释 / 可删除 / 可导出 / 默认隐私**,尚未引入向量库或复杂用户画像。
- `HumanoidAdapter` 仅为预留接口 + 设计文档,非可运行硬件后端。

