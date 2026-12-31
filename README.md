# QingCaiA

[中文](#中文) · [Research tools](#research-tools) · [Mathematics](#mathematics) · [Verification](#verification)

I explore how AI can help with mathematical research and how others can check the results. I set the research direction and verification criteria, and decide what to publish. OpenAI Codex develops proofs, writes code and drafts the research notes.

## Research tools

- **[MathAtlas](https://github.com/QingCaiA/math-atlas)** organizes mathematical results in a local database. It links each result to its scope, sources and any recorded counterexamples. Users can search the contents of indexed text files and look up Lean declarations.
- **[AgentAtlas](https://github.com/QingCaiA/AgentAtlas)** keeps a local history of research records. It imports data from MathAtlas and stores a snapshot of each revision without modifying the source database. Users can retrieve revision records, the corresponding source text and an event log.
- **[MathModules](https://github.com/QingCaiA/MathModules)** analyzes the assumptions needed for a proof. It works backward from a goal to identify missing or blocked assumptions on each candidate route and check whether several conditions can bind to the same object. Its results are limited to the supplied inputs and encoded symbolic rules. They do not replace a mathematical proof.

## Mathematics

- **[Subtraction games](https://github.com/QingCaiA/subtraction-periods/tree/main/FourMoves)** · For each integer *m* ≥ 2, we can choose four move sizes in a single-heap game under normal play so that the least eventual period of the Grundy sequence is *m* times that of the win/loss sequence.
- **[Rainbow graphs](https://github.com/QingCaiA/rainbow-quota-atlas)** · How large must a complete graph be so that, for every valid assignment of edge counts to colors, some coloring meets those counts and avoids a given rainbow subgraph?

## Verification

- [Research audit](https://github.com/QingCaiA/codex-math-research-audit) follows decisions, proof reuse and corrections in one Codex experiment. [Preprint on Zenodo](https://doi.org/10.5281/zenodo.25150426)
- [AI4Lean Evidence](https://github.com/QingCaiA/ai4lean-evidence) links to run logs for selected Lean modules. See which rebuilds, axiom checks and kernel replays passed.
- [Proof reuse](https://github.com/QingCaiA/ai4lean-proof-reuse) shows how tracing through definitions affects dependency counts before and after a proof is refactored.

Lean checks a proof against its formal statement. Whether that statement captures the original question needs separate review. These preprints have not undergone independent human peer review. I make no claim of priority. Corrections and counterexamples are welcome via Issues.

---

## 中文

我关注 AI 能怎样参与数学研究，以及其他人怎样复核结果。我确定研究方向和核验要求，决定公开哪些内容。OpenAI Codex 探索证明、编写代码并起草研究文稿。

### 科研工具

- **[MathAtlas](https://github.com/QingCaiA/math-atlas)** 是本地数学研究资料库。它将研究结论与适用范围、来源文件和已记录的反例关联起来，支持检索已索引的文本内容和查询 Lean 声明。
- **[AgentAtlas](https://github.com/QingCaiA/AgentAtlas)** 用于追溯研究记录的变化。它从 MathAtlas 单向导入数据，在本地按版本保存快照，不改动原库。用户可以查阅各版本的研究记录、对应原文和事件日志。
- **[MathModules](https://github.com/QingCaiA/MathModules)** 用于分析证明所需的前提。它从目标反推，列出各条候选路线中缺失或受阻的前提，并检查多项条件能否绑定同一对象。分析结果仅适用于给定的输入和已编码的符号规则，不能替代数学证明。

### 数学研究

- **[减法博弈](https://github.com/QingCaiA/subtraction-periods/tree/main/FourMoves)** · 在正常玩法的单堆减法博弈中，对每个整数 *m* ≥ 2，都能选出四种步长，使格兰迪值序列的最小最终周期恰好是胜负序列最小最终周期的 *m* 倍。
- **[彩虹图](https://github.com/QingCaiA/rainbow-quota-atlas)** · 给每种颜色规定边数，完全图要多大，才能对每份合法配额都找到一种避开指定彩虹子图的染色？

### 研究过程与复核

- [研究过程审计](https://github.com/QingCaiA/codex-math-research-audit) 回看一次 Codex 数学实验中的决策、证明复用与纠错。[Zenodo 预印本](https://doi.org/10.5281/zenodo.25150426)
- [AI4Lean Evidence](https://github.com/QingCaiA/ai4lean-evidence) 收录指定 Lean 模块的运行记录，可以逐次查看复编、公理检查和内核重放的结果。
- [证明复用](https://github.com/QingCaiA/ai4lean-proof-reuse) 展示把定义作为中间步骤追踪时，证明重构前后的依赖计数会怎样变化。

Lean 检查证明是否符合形式化命题。命题是否准确表达了原问题，仍需另行核对。这里的预印本尚未经过独立的人类同行评审，我也不主张首创性。欢迎通过各仓库的 Issues 提交勘误和反例。
