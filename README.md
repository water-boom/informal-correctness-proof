# Informal Correctness Proof Pack

> **English overview.** Two agent skills for finding logic bugs that tests miss. `agentic-code-review` scans breadth-first and produces a falsifiable hypothesis ledger with a cheapest-disproof per entry; `informal-correctness-proof` spends the expensive part — invariants, lemma-by-lemma proof, PoC falsification — on the few candidates worth it, where `[CONFIRMED]` requires a verbatim reproduction command and output. Both are self-contained Markdown with no tools or scripts. Install: `npx skills add water-boom/informal-correctness-proof@<skill> -g -y`, or copy `skills/<name>/` into your agent's skills directory. Technique from Anthropic's [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs); this repo is an independent rewrite, not affiliated with or endorsed by Anthropic. MIT.

一套面向 Coding Agent 的深度审查整合包：先低成本广扫建账，再对少数候选做强制举证的证明与定向证伪。纯推理任务（数学推导、方案设计、规则条款、独立算法）走同一条证明内核，不需要代码库协议。

设计依据来自 Anthropic *Finding logic bugs without general-purpose bug oracles*（<https://www.anthropic.com/research/finding-logic-bugs>）。该文测了四种技术，其中 fuzzing oracle 与 LLM 驱动的符号执行在 blind 设置下一个 bug 都没拿到——原文明确说，它们在 informed 设置下捡回的那些，都是 LLM 在源码 review 时先看到 bug、再塞进预定通路，工具本身没有贡献发现。有效的是另两条：**agentic code review**（无外部判定器，靠模型自己的语义推理）与 **informal correctness proofs**（模型自建判定器再自我攻击）。

本仓库是这两条的实现，**与 Anthropic 无关联、未获其审核或背书**。

## 目录结构

```
skills/agentic-code-review/              广度扫描与假设台账（无举证义务）
skills/informal-correctness-proof/       深度举证与定向证伪（2~5 条不变量）
  references/invariants-template.md      .audit/invariants.md 模板（含被排除候选与预算）
  references/two-session-workflow.md     双会话隔离的操作说明与提示词模板
commands/audit.md                        /audit scan|prove|full 显式入口
snippets/global-verification-hygiene.md  可选：粘到全局指令文件的 3 条底线
```

每个 skill 目录自包含（含它自己的 references），可单独复制、单独加载，不依赖目录外的文件。

## 为什么拆成两个

广度扫描与深度证伪的失效模式互斥：广扫便宜、高召回，但没有举证义务，输出必然含假阳；证明贵，且每次只能覆盖少数不变量，不变量选错则整场审计白做。合并成一个提示词时，模型会走便宜的那条，再把输出套上贵的那条的词汇。

拆分的前提是**物理隔离**：广扫的终点是落盘一份 `.audit/hypotheses.md`，由人用一分钟勾出 1~3 项，然后在**干净会话或子 Agent** 里显式调用证明技能。同一个长会话里先读完十几个文件再切去写证明，确认偏差和注意力衰减照样发生。

升级判据按验证成本与风险的差值，而不是按模块规模：广扫发现疑点**需要跨 ≥2 个条件分支或函数调用链才能追踪清楚**，且一旦成立后果不可逆（数据损坏、越权、因果泄露、静默错算），就值得付证明成本。单入口、无共享状态的纯解析器、数值内核、单方程求解器不受"规模/入口数"判据豁免——那正是深证明最值得花的地方。

## 两侧的关键纪律

**`agentic-code-review`（广度）**

- 交付物是可证伪的假设台账，不是结论：每条含 `file:line`、可证伪断言、最便宜的证伪手段、影响、可达性。写不出证伪手段的条目直接删。
- 允许执行探针（借测试 fixture 造合法入口、跑最小输入、搜调用方、读历史修复模式）；禁止把"跑通测试集"当结论。
- 排序按后果 × 可达性，不按置信度。推荐升级 0~3 条，零发现合法。

**`informal-correctness-proof`（深度）**

- 不变量选取必须留痕：选了什么、为什么值得、排除了哪些候选及理由。找不到 bug 时，读者靠这份记录才能区分"确实健全"与"定理选错"。
- 逐行引用证引理，缺口标 `UNDISCHARGED`（缺什么前置条件写清楚）。
- `[CONFIRMED]` 必须附逐字复现命令与真实输出，否则一律算 `[SUSPECTED]`。
- `UNDECIDED` 必须写明卡住的 `file:line`、缺失的依赖或前置条件、什么能解锁；"轮次耗尽/逻辑复杂"不是结案理由。
- 允许借用测试作为原料（fixture、入口构造、失败用例即反例），禁止把绿灯当证据。
- 允许 sanitizer、debug 构建、断言、重复运行等 harness 级插桩；禁止绕过公开入口注入不可达内部状态——那样得到的结论降级为契约脆弱性说明。
- 开工前定预算（每条不变量 lemma 上限、每条未决 claim 的 PoC 次数上限），收工时报预算用量，读者才能区分"审完了"和"审不动了"。

## 部署

### 1. Skills（零仓库侵入）

把整个 `skills/<name>/` 目录复制到对应工具的 skills 目录：

- Claude Code: `~/.claude/skills/<name>/`
- Antigravity / agy: `~/.gemini/config/skills/<name>/`
- Pi 及其他兼容 Agent Skills 规范的工具：对应全局 `skills/` 目录

或通过 skills 生态安装：

```bash
npx skills add water-boom/informal-correctness-proof@agentic-code-review -g -y
npx skills add water-boom/informal-correctness-proof@informal-correctness-proof -g -y
```

无需修改任何项目的 `AGENTS.md`。

### 2. 显式命令（严肃审计时推荐）

```bash
cp commands/audit.md ~/.claude/commands/audit.md
```

```text
/audit scan src/core/                 # 广扫建账，落盘 .audit/hypotheses.md
/audit prove src/core/state_machine.py invariant: output at step t must never depend on observations after t
/audit full src/core/                # 扫描后停下，换新会话做证明
```

显式带 1~2 条最关心的顶层不变量，可把审查从 blind 推到 informed；该文的数据显示这一点对检出率影响最大。

### 3. 全局底线（可选）

把 `snippets/global-verification-hygiene.md` 追加到本机全局指令文件（如 `~/.claude/CLAUDE.md`），让未显式触发 skill 的普通对话也不把"测试跑通"当作逻辑健全的证据。

## 状态

未附带基准或评测数据，也未做跨模型验证。非代码工件（方案、条款、论证、数学）上的泛化没有经过基准检验，Anthropic 只在源码上测过。代码审计方向的另一实现见 [`Dakraid/logic-bugs-skills`](https://github.com/Dakraid/logic-bugs-skills) 的 `informal-proof-audit`（MPL-2.0，偏工程实现细节）。

## License

MIT — 见 [LICENSE](LICENSE)。
