# Super Notebook — Institutional Capital, Heterogeneous AI Infrastructure and Research Execution

**Timestamp:** 2026-12-07T20:21:44+08:00 (Asia/Shanghai)  
**Status:** discussion synthesis and source verification; experiments PLANNED  
**Frameworks:** PCFO / CIB / IOG / Triple Flywheel / Research Economics

![Three research figures: capital allocation, compute infrastructure, reproducible delivery](./figures/research-capital-compute-delivery.svg)

## 1. Institutional capital: Pittsburgh and Miami

Pittsburgh is in western Pennsylvania (US Northeast); Miami is in South Florida. Citadel and Citadel Securities announced their headquarters move to Miami on 2022-06-23 [1]. CMU announced Griffin's USD 3 billion philanthropic commitment on 2026-09-30 [2]: USD 2B for Miami, USD 0.5B for the Kenneth C. Griffin School of Computer Science, and USD 0.5B for flexible Pittsburgh priorities. CMU Miami aims to enroll students in 2028, subject to approvals [3]. The case suggests an ecosystem linking finance, technology, education, entrepreneurship and talent; it does not establish a preferential recruiting pipeline or a financial return to the donor.

PCFO: use USD billion, separate stocks, flows, restricted assets and commitments. CMU's FY2026 report covers the year to 2026-06-30 [4]. A gift announced after year-end is not equivalent to cash on the reporting date. CFO = cash flow from operations; CapEx = capital expenditure. CFO minus cash CapEx is a simplified cash-flow indicator, not a complete measure of nonprofit sustainability. Net assets, liquidity, operating cash flow and actual research allocations are distinct.

CIB: capital providers → mission and infrastructure → talent → research and technology → adoption and impact → reinvestment. IOG: budget authority, approvals, stewardship, technical access, IP and research ethics are part of value creation. Triple Flywheel: Improvement (real scientific work), Political (ethical coordination, communication, trust and governance), Capital (funding and reinvestment). These are analytical models, not CMU or MBZUAI official organization charts.

## 2. Research infrastructure: from allocation to execution

MBZUAI's public research computing page [5] describes on-premises CPU/GPU clusters, NVIDIA Ampere/Hopper/Blackwell accelerators (some under procurement), a collocated AMD GPU cluster, NFS/Lustre storage, approved cloud services, and a computing/storage chargeback system. It states that account eligibility, approvals and availability govern access. Public information does not establish a lab's actual quota, hardware availability, charge rates or account credentials. A board member's affiliation does not imply exclusive hardware procurement.

| Layer | Practical knowledge | What to verify |
|---|---|---|
| NVIDIA GPU | CUDA, HBM, tensor cores, NVLink | model, memory, driver and interconnect |
| AMD GPU | ROCm, HIP, kernel compatibility | supported operators and runtime |
| CPU | NUMA, process/thread parallelism, memory bandwidth | node limits and bottlenecks |
| HPC scheduling | Slurm jobs, partitions, quota, fair-share | project account, queue, wall time, policy |
| Storage | NFS, Lustre, dataset versions, checkpoints | scratch/persistent locations, retention |
| Serving | vLLM, SGLang, batching, KV cache | supported models, precision, backend |
| Monitoring | GPU utilization, memory, tokens/s, job accounting | queue time vs execution time |
| Economics | GPU-hours, compute credits, chargeback | actual billable units, rates, budget owner |

Workflow: identify the PI/project and approved resources; read internal docs; request eligible access; inventory the environment; pin versions; deploy a small baseline; submit jobs; collect telemetry and artifacts; compute costs; share results and ask for authorization before scaling. Slurm examples (generic, not tested on MBZUAI): sinfo; squeue -u "$USER"; sbatch experiment.sh; sacct -j JOB_ID. Do not assume unrestricted quota, specific partition names or rates.

## 3. Research direction: FORGE and a systems-level extension

FORGE (arXiv:2609.34358, preprint dated 2026-09-28; Min Xu co-author) [6] routes evidence form and reasoning depth for frozen LLMs with a cost-aware policy. Authors report improved accuracy at 42–45% lower token cost on two main hosts; these are author-reported results, not independent replication or GPU-cost measurements. Do not treat token counts as measured infrastructure cost. Read the paper, reproduce one baseline where feasible, then test a clearly distinct hypothesis.

Proposed extension: adaptive actor-verifier routing and hardware-aware scheduling under heterogeneous resources. Can a resource-aware policy improve cost per correct task subject to a quality floor and P95 latency ceiling? Compare fixed routing/static verifier budgets with adaptive routing/budgets and a hardware-aware policy. Keep task split, model versions, precision, input, seed, workload and permitted budgets fixed or explicitly vary one factor at a time. Record queue time and service time separately. Use held-out tasks and load profiles, repeated runs, uncertainty intervals and ablations; control for accuracy and report Pareto frontiers. Falsification: no repeatable cost reduction at matched quality and latency, or gains vanish outside the tuning workload.

Cost per correct task = total measured billable compute cost / count of correct tasks. Use identical scoring and report the count; when correct count is zero the metric is undefined. Total cost = sum(resource units × applicable rate) plus separately measured storage/network/API fees when relevant; do not double count. If real rates unavailable, report GPU-hours and sensitivity analysis, label monetary cost UNKNOWN. Accuracy, verification accuracy, throughput, P50/P95/P99, allocated GPU-hours, peak memory and failed jobs should be logged. GPU-hours may be allocated GPU count × billed wall-clock hours (confirm local rules). No experimental result, GPU entitlement, cost savings or research funding is claimed.

## 4. Reproducibility and delivery

Minimal experiment record: run_id, UTC/Asia-Shanghai timestamp, git SHA, dataset/version/split, model revision, runtime and driver, hardware, precision, seed, routing policy, resource quota, request counts, correct count, latency percentiles, tokens, GPU-hours, actual tariff source, raw log location, error count. A small reproducible pilot precedes larger experiments. Artifacts: environment manifest, runnable script, config, evaluation harness, anonymized logs, results table, short research report and review. Evidence stages: PLANNED → EXECUTED → VERIFIED. Verification means independent rerun or audit of evidence, not merely submission.

## 5. Research method transfer

Quantitative research: data permissions → point-in-time dataset → economic hypothesis → benchmark and controls → out-of-sample validation → execution costs → capacity. AI research: project permissions → versioned benchmark → scientific hypothesis → baseline and controls → held-out workload → compute costs → system scalability. The common principle is to maximize scientifically justified value per scarce resource while maintaining quality, reproducibility and responsible access.

## Public sources (checked 2026-12-07)

1. Citadel Securities, relocation announcement, 2022-06-23: https://www.citadelsecurities.com/news-and-insights/citadel-to-relocate-hq-from-chicago-to-miami/
2. CMU president, gift announcement, 2026-09-30: https://www.cmu.edu/leadership/president/campus-comms/09-30-26
3. CMU, Two Cities. One CMU: https://www.cmu.edu/news/stories/archives/2026/september/two-cities-one-cmu
4. CMU FY2026 financial report publication: https://www.cmu.edu/finance/news/fy27/annual-report-26.html
5. MBZUAI research computing: https://mbzuai.ac.ae/research/research-computing
6. FORGE preprint: https://arxiv.org/abs/2609.34358
7. Min Xu MBZUAI faculty profile: https://mbzuai.ac.ae/academics/faculty-directory/min-xu
8. Slurm documentation: https://slurm.schedmd.com/documentation.html

Scope: public institutional information, independently authored frameworks and proposed experiments only. No nonpublic employer, client, laboratory or financial information; no trade, recruitment claim, or actual relationship implied.
