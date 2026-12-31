# 项目地图（ARCH-MAP）

> **这份文件只回答三个问题**：项目分几块、每块交出什么、谁不能调谁。
> 不写"未来规划"，不写"技术选型理由"（那些在 `docs/PRODUCTION.md` 与 ADR 里）。
>
> 失败分诊规则：[`docs/FAILURE-TRIAGE.md`](FAILURE-TRIAGE.md)（新问题修不修的固定规则）
> 人工转交：[`docs/HANDOFF-QUEUE.md`](HANDOFF-QUEUE.md)（unsupported → 待办）
>
> **机器可执行的版本**：[`tests/test_regions.py`](../tests/test_regions.py)。
> 改分区时**两处一起改**；只改这里不改测试 = 没有边界。
>
> 图：[`docs/diagrams/bidlens-flow.png`](diagrams/bidlens-flow.png)

---

## 一、五道工序（一条主链）

| # | 区 | 职责（一句话） | 入口 → 出口 | 现有模块 | 契约主人 |
|---|---|---|---|---|---|
| ① | `read` 读取/感知 | 把文件变成"文字 + 页码 + 版面事实" | 文件字节 → 全文 + 每页起始位置 | `gateclauses` `gateocr`（计划 `gatevision` `gatelayout`） | `gateclauses` |
| ② | `extract` 抽取 | 从文字里找出条款 / 评分项 | 全文+页码 → `Clause[]` / `ScoreItem[]` | `gatescoretable` `gatesection` `gatetable` `gatescorer` `gatediag` `gateextract` `gatevlm`（VLM 评分表兜底）`gateclausevlm`（VLM 条款复核）（计划 `gatediagnose`） | `gatescoretable`（评分项）、`gateclauses`（条款） |
| ③ | `judge` 判断 | 找证据、算分、给候选判定 | 条款+材料 / 评分项+输入 → 每条结论 / 每项分数 | `gatemine` `gatecheck` `gatejudge` `gatescore` `gatescore_tech` `gatescorelink` `gaterules` `gateambiguity` `gateneeds` `gatebrief` `gatenote` `gateask` `agentfind` `agentsem` `gatesearch` `gateverify` `gatehealth` `gatestamp` `gatedark` `gateclarify` | `gatecheck`（verdict）、`gatescore`（分数） |
| ④ | `deliver` 交付 | 把结果变成页面 / Excel / JSON | 结果 → 人能看的产物 | `api` `gateview` `gatexport` `uiassets` | `api`（HTTP 契约）、`gateview`（装配） |
| ⑤ | `eval` 质检 | 用标准答案判断"有没有变差" | 代码 → 通过/失败 + 数字 | `gateeval` `golden` + `scripts/eval_*` `scripts/gates.py` `tests/` | `scripts/eval_gate.py` |

**调度**（`orchestrate`）：`gateflow` `autoheal` `tasks` `gateagent` `gateplanner`。
`gateagent` 是 Agent 开关入口（`BIDLENS_AGENT_MODE=off/shadow/on`），`gateplanner` 是评分表受控规划器，`gateclauseagent` 是条款受控 Agent。
> 条款 Agent 说明：[`docs/CLAUSE-AGENT.md`](CLAUSE-AGENT.md)。
只负责"按顺序调用 ①②③④、管预算、降级、留痕"，**不写业务规则、不生成文案**。

**支撑**（`shared`）：`llm` `models` `log` `auth` `metrics` `telemetry` `gaterun` `gatememory` `gateparams` `textnorm` `gatequeue` `gatenum` `gatename`。
所有区都可以用；它们不反向依赖任何业务区。

**冷冻区**（`frozen`）：`pipeline` `agent` `checkpoint` `controller` `decision` `extract_evidence` `extract_requirements` `extract_scoring` `normalize` `report` `retrieve` `scorecard` `taxonomy` `validate`。
不参与主链；只允许**函数内延迟 import**，模块级 import 即违规（`test_legacy_isolation` 也守着这条）。

---

## 二、依赖规则（"后调前"）

```
① read   ← ② extract ← ③ judge ← ④ deliver
                  ↑          ↑
                  └── orchestrate ──┘        （调度可调 ①②③，不许调 ④/⑤）
⑤ eval   → 可以 import 任何区（评测工具只能被脚本调用，不许被 ①②③④ import）
frozen   → 只能 import frozen / shared / infra_db，不许 import 活线
shared   → 只能 import shared
```

四条硬边界（`test_regions.py` 逐条断言）：

1. `read` 不许 import `extract / judge / deliver / orchestrate / eval`
2. `①–④` 不许 import `eval`（评测不能进产品运行时）
3. `orchestrate` 不许 import `deliver`（调度层不认识页面/Excel）
4. 活线不许**模块级** import `frozen`；任何模块不许模块级 import 上游底座包
   （`backend` `frontend` `multi_agents` `deep_agents` `gpt_researcher` `evals` `terraform`）

只统计**模块顶层** import：函数内 import 是刻意的延迟加载（`api.py` 用它把旧线关在历史路由里），不算违规。

---

## 三、跨区只走"出口"

| 出口 | 形状 | 谁定义 | 谁消费 |
|---|---|---|---|
| 文字 + 页码 | `(text, offsets)` | `gateclauses` | ②③ |
| 条款 | `{id, no, marker, page, text, quality?}` | `gateclauses` | ③ |
| 评分项 | `{name, score, page, quote?}` + `meta`（合计/ok/原因） | `gatescoretable` | ③④ |
| 核对结论 | `{verdict, checks[], evidence[], missing[], suspects[]}` | `gatecheck` | ③④ |
| 分数 | `{rows[{strict, mid, loose, basis}], summary}` | `gatescore` | ④ |
| 运行账本 | `RunState{steps, warnings, budget, model, trace_id}` | `gateflow` | ④⑤ |
| 合规体检 | `{ok, counts{pass,fail,warn,manual}, items[{id,name,status,detail,evidence,advice}]}` | `gatehealth` | ④ |

**纪律**：别的区只 import 上面这些"出口函数/结构"，不许直接调用对方的内部实现。

---

## 四、新增模块怎么放（三步）

1. **先登记**：在 `tests/test_regions.py` 的 `REGIONS` 里加名字（新文件不登记 → 测试红）。
2. **再写代码**：只允许按上面的方向 import；跨区走"出口"。
3. **同步本文档**：把新模块写进上面对应区的表格。

当前已预留但未落地的名字：`gatevision` / `gatelayout`（①）、`gatediagnose`（②）。

---

## 五、怎么检查

```bash
python tests/test_regions.py      # 9 条断言：登记 / 方向 / 隔离
python scripts/arch_graph.py --check   # 无环 / 活线不依赖死线 / 无死模块
python scripts/gates.py           # 全部门禁（CI 同款）
```

`test_regions.py` 的 9 条断言：
1. 区域登记无重复
2. 所有模块已登记区域
3. 登记表没有未知名字
4. 依赖方向符合分区（后调前）
5. ①–④ 不依赖 ⑤ 评测层
6. 调度层不依赖交付层
7. 活线不急切依赖冷冻区
8. 不急切 import 上游底座包
9. 计划模块已预留区域

---

## 六、边界之外（不属于这张图）

- 部署/运维/已知缺口：见 `docs/PRODUCTION.md`
- Agent 能力约束（A1–A4、预算、校验）：见 `docs/AGENT-STANDARD.md`
- 记忆层纪律：见 `docs/MEMORY-DESIGN.md`
- 为什么最初这么设计（历史）：见 `DESIGN.md`（**不是现状**）

---

*最后同步：2026-12-28。分区表与 `tests/test_regions.py` 的 `REGIONS` 必须一致。*
