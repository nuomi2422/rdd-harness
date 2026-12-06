# AI 验证游戏：工具、时间线与判断方法

> 本页是 rdd-harness 的公开验证入口，给进入仓库的 AI 和开发者。它只讲方法、工具入口和边界，不声称某次运行通过，也不复制私有原证。稳定指纹 `rdd-harness.verify.v1`。
>
> AI 和开发者走同一套判据；AI 不因为能调工具就降低证据要求。

## 0. 三条硬规则

1. **完成只认世界后态。** 源码 → 测试 → 构建 → 安装 → 实际调用 → 世界后态；前五级都只是必要条件。工具返回成功、日志有记录、单测全绿，都不等于游戏目标完成。
2. **时间线是事实序列，不是因果结论。** 相邻、同时、时间接近、画面同框，都不自动构成归因。
3. **证据不足就写证据不足。** 日志没有事件 ≠ 事件没有发生；查询不到 ≠ 不存在；一次通过 ≠ 长期稳定。

## 1. 验证取证五步

默认顺序如下；不要求每次调齐所有来源，缺什么就写缺什么，不能默认“没有”。

| 步 | 做什么 | 用什么 | 输出 / 注意 |
|---|---|---|---|
| 1 选运行 | 先列出可用 run，记下 `run / world_id / server_session / companion` 和带时区的时间范围 | `learner_case action=list`；需要历史请求时再查 context | 不跨 run 拼证据；旧 run 不能冒充现在 |
| 2 取同窗 | 绑定同一身份和 `from/to`，只选本次需要的来源 | `learner_case action=case`（`timeline / media / state / tools / context / taskchain`） | 同一条底层日志经过两个视图，仍只是一份证据 |
| 3 看边界 | 先读 `coverage / narrative / verification / gaps` | 同一个 case 返回 | `canAssess` 只表示“有证据可看”，不是结论通过；任务链整文件状态不能代替窗口状态 |
| 4 对预期 | 取 `expected / forbidden / acceptance` | `arch_verification`（架构 MCP） | 架构卡是预期，不是观察证据；设计不能证明实机结果 |
| 5 看画面再回填 | 视频先确认规格，再看连续 20～30 秒；最后回填验证卡或施工单 | `video_probe` → `video_analyze`；记录工具 | 媒体路径 ≠ 看过；两分钟现象要覆盖完整窗口或标明采样空缺 |

公开判据与盲点见 [工程/进游戏验证](https://github.com/nuomi2422/rdd-docs-public/tree/main/工程/进游戏验证)：001 核心工具、002 规范与盲点、004 一次运行取证清单。

## 2. 工具地图

| 要回答的问题 | 工具 / 入口 | 怎么用 | 边界 |
|---|---|---|---|
| 这次运行到底做了什么 | `rdd_timeline`（MCP）：`list_runs` / `summary_window` / `query_timeline` / `get_event` / `get_path` / `get_raw` | 先 summary 看构成与首尾，再按 kind/grep 缩小，需要前后文用 `get_event`，最后回原行 | 只读运行快照；同一底层日志的另一个视图不是第二份独立证据 |
| 一次运行的事实、覆盖与缺口 | `rdd_learner_evidence.learner_case`：`list` / `case` / `compare` | 先 list 选 run，再 case 绑定身份与窗口，先读 coverage/narrative/gaps | 只读；叙述是记录行的事实序列，不是因果或裁决 |
| 当时按什么设计预期 | `arch_verification` / `arch_focus` | 取 expected / forbidden / acceptance | 图谱是索引，不是世界真值、部署证明或派工授权 |
| 实机画面 | `numencam`：`cam_state` / `cam_photo` / `cam_rec` / `cam_timeline` | 先 `cam_state` 只读核目标/active/matches，静帧优先，录像按条 | 相机干预（夜视/gamma）要标注；媒体路径不等于看过 |
| 视频里的运动与节奏 | `video_probe` → `video_analyze` | 先确认规格，再分析连续 20～30 秒；需要时按 start/end 切片 | 一帧不能定性；采样空缺要写明 |
| 本轮材料够不够判 | `bench.js health <runDir>`；`exp-judge <runDir>` | 先 health，再按冻结判据裁决 | 材料缺就记未知；裁判不认口头结论 |
| 判据是否先冻结 | `exp-card`：`new` / `validate` / `freeze <card.json> --apply` / `conclude` | 先写 claim、阈值和正负对照，冻结后再跑 | 冻结后改卡 → 拒绝出结论 |
| 命令接线是否正常 | `harness-gate.js selftest` / `registry`；`exp-card selftest`；`exp-judge --selftest` | 不碰游戏先自检 | 自检通过只证明裁判与接线，不证明游戏能力 |
| AI 实际收到什么 | 本地监测台（8776，运行监测台服务时） | 看规划/执行/复盘三路上下文、工具原文 | 只读历史投影，不是现在，也不是游戏后态 |

这些 MCP 与脚本入口属于本地运行时；公开仓登记目录和用法，不包含游戏世界、存档、模型凭据或全部实现。工具是否已装、已加载、可用，以本机为准。

## 3. 时间线怎么组装

- **一次 run 一个目录。** `timeline.jsonl` 每行一条事件，字段是 `ts / tsIso / kind / summary / ref`（`summary` 是结构化摘要）；`path.jsonl` 是工具结果与日志合并出的移动点 `ts,x,y,z`；`index.json` 是计数与首尾时间。
- **折进同一窗口的流**：`ai`（决策与自述）、`decision_request` / `decision_response`（模型实际请求与响应）、`tool_call` / `tool_result`、`game_event`、`task_chain`、`learner`。相机台账不折进 `timeline.jsonl`，见第 4 节。
- **两条装配路径**：`bench.js timeline <runDir>` 按本地 run 材料拼时序；`rdd_timeline` 按运行快照查窗口、事件和原行；`learner_case` 按身份和窗口选来源。**同一条底层日志经过两个视图，仍然只是一份证据。**
- **身份五元组**：`run / world_id / server_session / companion / captureSession`。跨身份不能拼，旧 run 不能冒充现在。
- **缺口要写**：缺流、断帧、时钟偏移都算缺口。相邻证据超过 10 分钟会标 `WALL_CLOCK_GAP_LIKELY_SLEEP`（疑似休眠，不是连续覆盖，也不是相机失效证明）。
- **查询顺序**：`summary_window` 看构成和首尾 → `query_timeline` 按 kind/grep 缩小 → `get_event` 看前后文 → `get_raw` 回原行。优先展开异常前后，不吞全天日志；`get_path` 只还原移动，不还原意图。

公开样例见门面仓 [data-samples](https://github.com/nuomi2422/restart-developmental-doer/tree/master/data-samples)：一次 38 分钟、1296 条事件的完整时间线，可用 `query.mjs` 自核计数。

## 4. 相机怎么并进证据（合体）

- `numencam` 是外部的手：`cam_state` 只读自检，`cam_photo` 拍静帧，`cam_rec` 录像，`cam_timeline` 记台账。
- 台账每行带 `kind / phase / text / media / note` 和身份 `run / worldId / serverSession / companion / captureSession`；静帧 `kind=photo`，`media` 是图片路径。
- **相机行不复制进 `timeline.jsonl`。** `learner_case action=case` 来源选 `timeline + media` 时，按同一身份和窗口把两边联起来；`cam_timeline` 是相机侧的原始台账。
- **先自检再拍**：`cam_state` 核 `target / active / matches`；有效就直接拍，不额外改机位、清空重绑或镜头传送；失效才按 `rdd-observer-camera` 的异常恢复走。
- **媒体路径 ≠ 看过**：`video_probe` 看规格 → `video_analyze` 看连续 20～30 秒；两分钟的现象要覆盖完整窗口，或标明采样空缺。一帧不能定性。
- **相机也会骗人**：夜视、gamma 会写进 `cam_interventions.log`，必须标注为人工干预；1×1 矿道里附身视角贴脸是已知现象；目标死亡/重生按“恰好一个同名”重绑；目标未出现时可能有 pending 租约。相机时间接近不等于因果。

## 5. 前因后果怎么推

- **先分事实和解释**：观察事实（带原证）、工具回执、模型自述、竞争解释各放一栏。`narrative` 是记录行的事实序列，不是裁决。
- **追一条链**：输入 → 决策/实际上下文 → 工具调用 → 身体动作 → 世界后态 → 任务恢复。哪一环缺证据，就停在哪一环。
- **列竞争解释**：找能区分它们的最小检查；不要反复查不能区分解释的指标，也不强凑唯一根因。
- **反例优先**：已知答案的正例 + 能暴露误判的反例；修完复验原反例和相邻正常行为；不同版本/环境不能直接比胜负。
- **这些都不算证明**：单次成功、单测数量、工具返回 success、日志里有调用。合法生产/寻路等待不是低效；RUNNING 不代表有效进展。
- **自述只是线索**：模型自述不等于实际请求；查询当前背包不能复原昨天；不要索取或伪造隐藏推理。
- **自检**：给工具错时间、错同伴、缺日志、重复记录或过期状态，它还会不会肯定地下结论？会，就先修工具或降级结论。

## 6. 方法论清单

- **验证类型**：离线确定性 / 受控功能调试 / 自主长程验收 / 历史回放。受控通过不能替代自主验收；长程只给目标，不给提示（如“安身立命”“通关mc”）。
- **判据先于证据**：`exp-card new → validate → freeze <card.json> --apply → 跑 → conclude`；`exp-judge` 只从原始数据复算，拒绝假绿；冻结后改卡直接拒绝。
- **正负对照与同场景复验**；样本不足记 `INCONCLUSIVE`，不制造显著性。
- **环境复用**：冻结存档 → 复制 → 改 → 看效果 → 删副本；不要每次从零安家。
- **受控重开**：仅已授权、目标同伴/世界/会话明确时用 `rdd-controlled-restart`；普通继续或资源释放后重启不自动等于受控重开。
- **记录**：回填验证卡或施工单，写原证、未覆盖、复验条件；空卡不算证据。已知盲点：工具坏 vs 真没有；两套相机入口是一个系统；日志没事件不等于没发生；低样本只当方向。

## 7. 自主管理：工具、加工具、命令

### 7.1 先发现，不重复造

`registry.json` 是工程工具目录（条数与版本以文件为准）；`tool-layers.json` 是按需发现视图（core 列是历史显示组，不授予核心身份）。目录登记不等于已加载、可见或有效。核心标记只在知识库的核心工具正文里，由主人维护。

### 7.2 AI 自己加工具（非核心）

1. 先查重：`registry.json`、公开 001 第 6 节登记栏、`skills/`；已有入口能解决就补案例或复用，不重复造。
2. 在公开 001 第 6 节登记：稳定 id、用途与缺口、判据、适用范围；状态从 `待验` 开始。
3. 在真实注册处挂载（脚本 / 技能 / MCP）；填表不等于安装、加载或授权。
4. 用已知答案的正例和能暴露误判的反例实际调用，记录输入、版本、命令、预期、实际；对照独立原件，不拿工具自己的输出证明自己。
5. 状态：`待验` → `样例已验` → `有用（限场景）`；无效或失效要留原因和替代入口，不抹历史。核心标记只由主人加，AI 不自行升级。

### 7.3 自检与取证命令

| 目的 | 命令 |
|---|---|
| 门禁接线 | `node bin/harness-gate.js selftest` |
| 工具目录 | `node bin/harness-gate.js registry` |
| 进游戏前部署核对 | `node bin/harness-gate.js preflight` |
| 退游戏后记录质量 | `node bin/harness-gate.js postflight --record <file>` |
| 实验卡判据 | `node bin/exp-card.js selftest` / `new` / `validate` / `freeze` / `conclude` |
| 假绿与裁决自检 | `node bin/exp-judge.js --selftest`；`node bin/exp-judge.js <runDir>` |
| 时间线 | `node bin/bench.js timeline <runDir>` |
| 材料健康 | `node bin/bench.js health <runDir>` |
| 连续轮回 | `node bin/exp-cycle.js run --prefix <名> --rounds <N> --minutes <N>` |
| 第二视角观测器 | `node bin/mf-observer.js smoke` / `eval <file.js>` |
| MCP（宿主提供） | `rdd_timeline`、`rdd_learner_evidence`、`numencam`、`video_probe`、`video_analyze`、`arch_verification` |

命令是否可用以本机实际注册为准；运行前先读脚本用法。公开仓只登记入口，不承诺每台机器都已安装、加载或有效。

## 8. 边界

- 本页是公开方法说明，不是某次实验的结论；公开层是脱敏投影，不承诺可复算。
- 目录登记、工具可见、实际调用、有效性要分开核。
- 不把设计、单测、构建或上传说成已部署或游戏有效。
- 原始日志、私有原证、岗位卡不在公开范围；需要时只能在有权限的本地运行时查。

> 维护：本页是公开方法入口；判据与工具的单一真源仍在维护主库与 `registry.json`。更新时只改一处，其他页面链接过来，不再复制第二份正文。
