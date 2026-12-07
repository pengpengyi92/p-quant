# Research methodology: from financial-statement attribution to cost-aware AI systems

**Timestamp:** 2026-12-07T20:12:41+08:00 (Asia/Shanghai)
**Status:** Research design only. Public-source methodology; no private applicant, employer, interview, or portfolio information.

## Transferable research methodology (PFE / Quant / AI Systems)

财务报表 → 基本面因子 → Bull/Bear Case → Valuation & expectation gap → falsifiable hypothesis → paper portfolio → research review。CFO = cash flow from operations (亦可指 Chief Financial Officer); CapEx = capital expenditure; simplified FCF = CFO - cash CapEx。CFO margin = CFO/revenue; CapEx intensity = cash CapEx/revenue; FCF margin = CFO margin - CapEx intensity。区分会计分解与因果归因。利润、净资产、现金流、可使用预算不能互相替代。

| Quant | AI systems |
|---|---|
| Point-in-time financial statements | Versioned workload + system telemetry |
| Factor formula and attribution | Quality, latency, throughput, resource-cost metrics |
| Universe / benchmark | Workload suite / baseline |
| Training, validation, historical and prospective OOS | Tuning, held-out workload, prospective frozen evaluation |
| Style exposures, transaction costs, capacity | Hardware/model/arrival controls, compute cost, scaling |
| Falsification | No stable improvement after quality and cost controls |

Research hypothesis (PLANNED): an adaptive actor-verifier scheduling policy can reduce cost per correct task and P95 end-to-end latency under a pre-specified non-inferiority accuracy margin, relative to static resource allocation. Not an established alpha or measured system performance.

Baseline: actor-only (diagnostic), always-verify static, random routing, simple threshold heuristic; treatment: resource-aware routing on task difficulty and resource status. First hold model, hardware, tasks, prompt and token budgets constant; later vary hardware, arrival rates and contention separately. Workloads: public, non-confidential financial-document QA with objective labels, then held-out domain/arrival regimes. Log seeds, input/model/code hashes, timestamps, queue time, prefill/decode, peak memory, GPU-hours, correct/incorrect/timeout counts, token use, and the charging rate/version. Use repeated trials and uncertainty intervals. Include failed/retried jobs and idle reservation cost when billed; separately report resource-hours if rates unavailable. Freeze evaluation and baseline before test; do not tune on OOS. A smaller number of completed requests must not masquerade as quality improvement. Cost per correct task = total attributed cost / correctly completed tasks; zero denominator undefined. Metrics: accuracy, verification accuracy, throughput, P50/P95/P99 end-to-end latency, GPU-hours, cost per correct task. Predefine quality margin and workload; reject claim if gains vanish in held-out cases or if accuracy falls below the agreed floor. No actual benchmark or trade run.

```mermaid
flowchart LR
 A[Hypothesis] --> B[Baseline and controls] --> C[Reproducible experiment] --> D[Attribution and OOS] --> E[Review and iteration] --> A
```

FORGE (arXiv:2609.34358) is a 2026 preprint, not independently reproduced here. It proposes adaptive evidence form and reasoning-budget routing around frozen LLMs; authors report improved accuracy at lower token costs. This is conceptually adjacent but not identical to physical CPU/GPU scheduling. A possible extension is joint workload routing and compute placement, subject to literature review and supervisor approval.

Sources: https://arxiv.org/abs/2609.34358 ; https://xixiaouab.github.io/projects/FORGE/ ; https://mbzuai.ac.ae/research/research-computing

