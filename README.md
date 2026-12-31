# QingCaiA

[中文](#中文) · [Research tools](#research-tools) · [Mathematics](#mathematics) · [Verification](#verification)

I explore how AI can help with mathematical research and how others can check the results. I set the research direction and verification criteria, and decide what to publish. OpenAI Codex develops proofs, writes code and drafts the research notes.

## Research tools

**What changes if we drop the word “finite” from a theorem?** An injective self-map of a finite set is surjective. On the nonnegative integers, `n ↦ n + 1` is still injective but misses 0.

Three local Python demos explore this example. Each runs on its own without Lean or an AI account. The READMEs are in Chinese.

| Tool | Try it |
| --- | --- |
| [MathAtlas](https://github.com/QingCaiA/math-atlas) | Find the theorem and a counterexample to the claim without the finiteness assumption. |
| [AgentAtlas](https://github.com/QingCaiA/AgentAtlas) | Check the summary against a saved copy of the original source. |
| [MathModules](https://github.com/QingCaiA/MathModules) | Trace a goal back through given rules to see which assumption is missing. |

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

**定理里少了“有限”两个字，会怎样？** 有限集合到自身的单射一定是满射。换成非负整数，映射 `n ↦ n + 1` 仍是单射，却漏掉了 0。

三个工具用同一个例子演示怎样找回这个条件。每个示例都能单独在本地用 Python 运行，无需 Lean 或大模型账号。

| 工具 | 可以试什么 |
| --- | --- |
| [MathAtlas](https://github.com/QingCaiA/math-atlas) | 查回定理、适用条件和去掉条件后的反例。 |
| [AgentAtlas](https://github.com/QingCaiA/AgentAtlas) | 对照当时保存的原文，检查摘要有没有漏掉“有限”。 |
| [MathModules](https://github.com/QingCaiA/MathModules) | 从目标沿给定规则反推，找出还缺的前提。 |

### 数学研究

- **[减法博弈](https://github.com/QingCaiA/subtraction-periods/tree/main/FourMoves)** · 在正常玩法的单堆减法博弈中，对每个整数 *m* ≥ 2，都能选出四种步长，使格兰迪值序列的最小最终周期恰好是胜负序列最小最终周期的 *m* 倍。
- **[彩虹图](https://github.com/QingCaiA/rainbow-quota-atlas)** · 给每种颜色规定边数，完全图要多大，才能对每份合法配额都找到一种避开指定彩虹子图的染色？

### 研究过程与复核

- [研究过程审计](https://github.com/QingCaiA/codex-math-research-audit) 回看一次 Codex 数学实验中的决策、证明复用与纠错。[Zenodo 预印本](https://doi.org/10.5281/zenodo.25150426)
- [AI4Lean Evidence](https://github.com/QingCaiA/ai4lean-evidence) 收录指定 Lean 模块的运行记录，可以逐次查看复编、公理检查和内核重放的结果。
- [证明复用](https://github.com/QingCaiA/ai4lean-proof-reuse) 展示把定义作为中间步骤追踪时，证明重构前后的依赖计数会怎样变化。

Lean 检查证明是否符合形式化命题。命题是否准确表达了原问题，仍需另行核对。这里的预印本尚未经过独立的人类同行评审，我也不主张首创性。欢迎通过各仓库的 Issues 提交勘误和反例。
