# AGENTS.md — zero-g-skills 项目记忆与迭代指南

本文件记录 `zero-g-skills` 仓库的设计初衷、核心决策树、裁剪红线、跨平台映射与后续迭代约定，供任何 AI Coding Agent（Antigravity、Gemini、Claude Code、Codex、DeepSeek Harness 等）在接手本仓库时直接继承上下文，无需重复对齐。

---

## 1. 项目定位与设计原则

- **仓库名称**：`zero-g-skills`（意象：反重力 / 零重力工作流技能集）
- **核心目标**：将 Google Antigravity 官方精选斜杠命令复刻为**跨平台通用、工程开发与知识工作双栖**的 `SKILL.md` 技能集。
- **双栖定位**：所有技能同时覆盖两类场景：
  - **工程开发**：代码重构、并发调试、单元测试、构建与基准评测。
  - **知识工作**：深度调研、方案设计、文档多视角批判、逻辑/数学推演。
- **防误触发原则**：除 `grill-me` 允许明确的自然语言盘问请求外，其余编排类技能均以显式命令（如 `/plan`、`/boost`、`/teamwork`）或高确定性意图触发，日常简单问答严禁误激活。

---

## 2. 裁剪红线与技能清单（≥90% 还原度原则）

在评估 Antigravity 7 个精选斜杠命令时，确立了**「在通用 Agent 环境中达不到原版 90% 实际效果的命令直接砍掉，不做伪模拟」**的硬红线：

| 原版命令 | 本仓库状态 | 还原度评估 | 决策说明 |
| :--- | :--- | :--- | :--- |
| `/grill-me` | **保留并增强** | ~95% | 完整保留单回合单问题、首推 `[推荐]` 选项与决策树收敛；增量支持 `/plan /grill-me` 串联。 |
| `/plan` | **保留并增强** | ~95% | 完整实现只读探索 → 可审批《实施计划》→ 获批执行；**吸收了 `/goal` 的「交付物-实证核验表」**。 |
| `/boost` | **保留** | ~92% | 完整保留 `DeepCoder / DeepInvestigator` 轨道路由、隔离上下文初解、独立对抗改进轮次与主 Agent 抽查。 |
| `/teamwork` | **保留（单会话版）** | ~85–90% | 完整保留两阶段访谈、`development / demo / benchmark` 完整性模式、独占文件所有权与四重门禁；受限于通用平台单会话上下文，聚焦 1–3 个里程碑的中大型任务（不支持跨天无人值守换班）。 |
| `/goal` | **已砍掉** | ~65% | 缺乏底层物理 Stop Hook，无法真正拦截模型提前停机；将其最有价值的「实证核验清单」吸收进 `/plan`。 |
| `/swarm` | **已砍掉** | ~65% | 大多数宿主的子 Agent 无法点对点直连或 `@mention` 互相唤醒，全靠主 Agent 传话会失去实时消息板体验。 |
| `/run-workflow` | **已砍掉** | ~55% | 沙箱 Python 无法在运行时原生 `await agent()` 调起子 Agent，强行模拟会退化成伪代码。 |

> **迭代提醒**：除非目标宿主运行时已原生提供物理 Stop Hook、子 Agent 间直连消息总线或脚本级子 Agent 调度原语，否则不要重新加回 `/goal`、`/swarm` 或 `/run-workflow`。

---

## 3. 五项核心防坑约束（已内嵌至各技能）

后续修改任何 `SKILL.md` 时，必须保留以下 5 条机制，不可退化：

1. **迭代上限与熔断机制**：
   - `/boost` 对抗改进默认最多 **2–3 轮**；`/teamwork` 单里程碑最多返工 **2 轮**。
   - 超限仍未通过验证时**强制熔断**，如实交付当前最佳状态与精确阻塞点，禁止无限空耗或带病放行。
2. **`/plan /grill-me` 组合接力协议**：
   - 同时触发时由 `grill-me` 独占需求盘问，收敛后**跳过独立 SPEC**，直接交由 `plan` 生成可审批《实施计划》，获批后再执行。
3. **双栖只读探索红线**：
   - 审批前严禁任何副作用操作。代码场景仅允许读文件、检索与无副作用检查命令；知识工作场景仅允许检索网页、读附件与查证一手来源，严禁提前创建或修改外部文档、表格、邮件或最终交付物。
4. **`teamwork` 按轨道动态缩编**：
   - 分布式编码/复杂系统走全编组（`Explorer` + `Worker` + `Critic` + `Challenger` + `Auditor` + `Success Auditor`）；
   - 文档批判/深度研究精简为「事实核查 + 多视角对抗批判 + 终审综合」；
   - 轻量单点任务禁止拆里程碑，走单 Worker + 单审校（或提示改用 `/boost`）。
5. **无参数触发兜底**：
   - 仅输入 `/plan`、`/grill-me`、`/boost`、`/teamwork` 而未附带任务时，先扫描当前对话历史与已上传文件，用 1 句话概括现状并确认目标，不空转、不瞎猜开工。

---

## 4. 跨平台工具与路径映射表

仓库内的 `SKILL.md` 已做**跨平台通用化**处理。在不同宿主环境部署或运行时，按以下映射解析抽象概念：

| 通用抽象表述 | Google Antigravity / Gemini | Claude Code / Codex / OpenCode | DeepSeek Harness (DSH) / 自研工作台 |
| :--- | :--- | :--- | :--- |
| **子 Agent 派发** (`spawn_subagent`) | `invoke_subagent` | `Task` / `Agent` 工具或 subagent 机制 | 会话内子 Agent 调度器 / 独立上下文 Worker |
| **规划与状态工件目录** (`.agent/planner/`) | `artifacts/planner/` | `.claude/plans/` 或工作区临时规划目录 | 工作区内部 `.dsh/planner/` 或状态目录 |
| **只读探索命令** | `view_file` / `grep` / 只读 bash | `Read` / `Grep` / `Glob` / 只读 shell | 文件读取工具与沙箱只读命令 |
| **交互式单题确认** | `ask_question` 或结构化文本选项 | `AskUserQuestion` 或终端选项 | 结构化 Markdown 选项交互 |

---

## 5. 仓库结构与迭代规范

```text
zero-g-skills/
├── AGENTS.md                  # 本文件：项目记忆、设计约束与平台映射
├── README.md                  # 仓库概览与安装使用说明
└── skills/
    ├── grill-me/SKILL.md      # /grill-me 深度盘问与决策树对齐
    ├── plan/SKILL.md          # /plan 结构化规划与实证收尾
    ├── boost/SKILL.md         # /boost 多 Agent 深度推理与对抗修复
    └── teamwork/SKILL.md      # /teamwork 两阶段对抗门禁 Agent 团队
```

### 迭代自检清单
- `SKILL.md` 必须包含合法 YAML Frontmatter（`name` 与 `description` 必填，`name` 与目录名保持一致）。
- 正文控制在 500 行以内，保留 `When to Use`、`Core Principles`、`Steps`、`Gotchas` 四段式结构。
- 若新增技能，需同步更新本文件第 2 节清单；若引入宿主专属工具名，请放在第 4 节映射表而非硬编码进 `SKILL.md`。
