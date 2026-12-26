# arXiv AI 论文日报 | 2026-12-26

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (13 篇)
- [cs.CL](#csCL) (6 篇)
- [cs.AI](#csAI) (8 篇)
- [cs.LG](#csLG) (3 篇)

---

## cs.AI

## [1. Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435v1)

**作者**：Guanlin Mo, Kangke Cheng, Hu Ding  
**分类**：cs.AI  
**发布时间**：2026-12-24

### 📄 论文摘要

Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of such a line: its judgment degrades over a long session, and its work ends with the session. Here we present Ramulus, a multi-agent system for sustained research. Ramulus keeps each line of research in a tree of claims that an ordinary program maintains, so the research continues from one agent to the next and from one campaign to the next. Ramulus determined the worst-case stretch factor of planar Delaunay triangulations, a problem that had been open for nearly four decades. The best known bounds were 1.5932 from below and 1.5949 from above. Ramulus proved in two different ways that the value is exactly 1.5934986... The first proof took two campaigns: one found a candidate for the exact value, together with constructions that approach it from below, and the next started from its claims and proved the value. The second proof works directly on the triangulations, without the chains of disks through which the best bounds had been proved since 2011. We have checked both proofs, and their numerical steps are verified with interval arithmetic. Ramulus also starts lines of research. From one paragraph that describes a topic, it poses research questions and assesses the impact, novelty and feasibility of each question after a first attempt to answer it. A campaign on one of these questions produced a complete study that certifies, query by query, what a dense retrieval index cannot retrieve. Together, these results span every stage of a line of research, from the first idea to closure.

### 🤖 AI 总结

**一句话总结**：Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Multi-Agent, Ramulus, System, Sustained, Research, First, Idea, Closure

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41435v1) | [下载PDF](https://arxiv.org/pdf/2612.41435v1.pdf)

---

## [2. MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution](https://arxiv.org/abs/2612.41428v1)

**作者**：Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-24

### 📄 论文摘要

Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations. However, practical optimization often involves competing objectives, such as maximizing task accuracy while minimizing inference cost. We propose Multi-Objective GEPA (MO-GEPA), which extends GEPA's Pareto-based optimization with Pareto-aware candidate selection and a diversity-aware archive to discover and retain distinct accuracy--cost trade-offs. Unlike cost-aware methods such as MO-CAPO, which rely on template-based crossover and rephrasing, MO-GEPA generates mutations through reflection on execution feedback. Evaluations across three tasks and two open-weight models show that all three MO-GEPA variants achieve better noisy R2 (nR2) and optimistic and pessimistic hypervolume than MO-CAPO and NSGA-II-PO in five of six model--dataset settings. The diversity-aware archive retains 36% fewer prompts than the full candidate-pool front while preserving 99.2% of its training-set hypervolume on average. Its selected prompts also remain non-dominated on test data in 12 of 18 runs, compared with 7 for the Pareto-based variant. Furthermore, selecting the highest-accuracy prompt from each front achieves accuracy within 0.03 of single-objective GEPA at 2.3-9.2x lower inference cost. These results highlight the potential of reflective prompt evolution for multi-objective optimization and demonstrate the value of diversity preservation in producing compact, practical accuracy--cost trade-offs.

### 🤖 AI 总结

**一句话总结**：Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MO-GEPA, Pareto-Aware, Multi-Objective, Search, Reflective, Text, Evolution, Large

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41428v1) | [下载PDF](https://arxiv.org/pdf/2612.41428v1.pdf)

---

## [3. Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](https://arxiv.org/abs/2612.41406v1)

**作者**：Mehmet Iscan  
**分类**：cs.AI, cs.CL  
**发布时间**：2026-12-24

### 📄 论文摘要

Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the tests is one record placed in a clean context for a last attempt, kept only if it passes. Last attempts share an account, whose budget covers the cost and worst-case harm of each until a person or hidden tests assess it. The rule was evaluated offline on outputs of Qwen3.5-4B and Qwen2.5-1.5B for 274 faulty MBPP+ and 108 HumanEvalFix functions. To test the gain on MBPP+, the larger LLM was given constructed records with the repair. Over another retry, the last attempt gained a net 0.461 solved functions per failed one (95% CI 0.346 to 0.576). Records only describing the fault gave the smaller LLM no such significant gain. To test the harm, it was given incorrect patches that tests mostly rejected. Any loss against stopping was below 0.05, but against another retry it was 0.082. In 400 streams replayed from 16 HumanEvalFix functions with incorrect patches that pass tests, a budget of 5 held the maximum net loss of the larger LLM to 4.0 functions, against 30.8 without one. Three properties are proved for any record, if assessments are correct, cost and harm are bounded, and no issue affects another. A solution that passed the tests is never replaced. While the budget lasts, even an oracle selector of the same retry or last attempt gains at most the cost of one per failed issue over making both, apart from test errors. In every run, the net loss of last attempts stays within the budget. Memory can add solutions within a preset loss limit, without learning which records to trust.

### 🤖 AI 总结

**一句话总结**：Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Memory, Last, Place, Stored, Records, Coding, Bounded

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41406v1) | [下载PDF](https://arxiv.org/pdf/2612.41406v1.pdf)

---

## [4. Waterproof River: An AI Tutor for Waterproof](https://arxiv.org/abs/2612.41392v1)

**作者**：Dick Arends, Pim Otte, Mikołaj Pujanek 等 4 位作者  
**分类**：cs.AI, cs.HC  
**发布时间**：2026-12-24

### 📄 论文摘要

We introduce Waterproof River: An LLM-based tutor that augments the educational software Waterproof. In Waterproof, students can write proofs in controlled natural language. Waterproof River gives additional support with writing proofs in this form. We give an overview of its features, such as helping with syntax, asking for a hint, translating a free-form natural language proof to Waterproof syntax, and asking questions on the lecture notes. We present its implementation and discuss how such a tool could evolve based on in-class experience.

### 🤖 AI 总结

**一句话总结**：We introduce Waterproof River: An LLM-based tutor that augments the educational software Waterproof. In Waterproof, students can write proofs in controlled natural language. Waterproof River gives add...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, We, Waterproof, River, Tutor, introduce, LLM-based, augments

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41392v1) | [下载PDF](https://arxiv.org/pdf/2612.41392v1.pdf)

---

## [5. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368v1)

**作者**：Yingxin Li, Mingqiao Liu, Kaiyu Jiang 等 11 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-24

### 📄 论文摘要

Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a plug-and-play Fixed Main Loop and optimizes five selectively activated modules - Prompt, Plan, Tool, Memory, and Compact - per task via a bounded Generate $\to$ Analyze $\to$ Evolve loop. Second, Scale aggregates 1,000+ open-source Model Context Protocol (MCP) services into the verifiable RSI-Task Galaxy (10,000+ tasks) and grows a combinatorially diverse RSI-Harness Galaxy. Third, Internalize performs train-time harness distillation, converting diverse, high-efficiency passing traces - including hard cases unreachable by static retries - into one general agent via supervised fine-tuning. At test time on DeepSeek-V4.1-Flash-1017, plug-and-play evolution atop ReAct lifts AutomationBench (+6.33 pp), MCPMark Verified (+5.51 pp), and SkillsBench (+4.79 pp), and reproduces gains on Codex (avg. +4.48 pp), concentrated on non-Easy tasks. At collection scale, bounded evolution lifts training-pool coverage from 52.4% at $h_0$ to 79.5% (+27.1 pp across $h_1$--$h_5$, vs. 47.8% for static harness pass@4; 65.4% on 0/4 hard cases), cutting median turns 1.67$\times$ (40 $\to$ 24) and SFT length (155.9k $\to$ 126.6k). Internalized into Qwen3.6-27B, task-by-harness scaling beats Static Pass@4 across all three benchmarks - MCPMark 79.53 (vs. 73.23), AutomationBench 52.33 (vs. 47.17), and SkillsBench 62.92 (vs. 49.26; avg. 64.93 vs. 56.55) - under native harnesses.

### 🤖 AI 总结

**一句话总结**：Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and contex...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, RSI-Galaxy, Evolve, Scale, Internalize, Harness, General, Reliable

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41368v1) | [下载PDF](https://arxiv.org/pdf/2612.41368v1.pdf)

---

## [6. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale](https://arxiv.org/abs/2612.41334v1)

**作者**：Xinyuan Xie, Zheng Yu, Ruijie Zhang 等 13 位作者  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-24

### 📄 论文摘要

Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework for diagnosing and mitigating numerical discrepancies across inference, supervised fine-tuning, and reinforcement learning. Given a single natural-language request, an agent can autonomously adapt both environments, run experiments, identify the cause, implement and verify a fix, and draft an upstream pull request. We also establish an open community where developers extend shared cases with new measurements, tests, and fixes that agents can reuse in later investigations. By December 2026, the NumericBridge community had documented 1,109 cases, 677 issues, and 279 validated repairs. Contributors had also submitted 45 pull and merge requests to 21 upstream projects, with three already merged.

### 🤖 AI 总结

**一句话总结**：Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepa...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：NumericBridge, Mitigating, Numerical, Discrepancies, Existing, GPU, NPU, Stacks

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41334v1) | [下载PDF](https://arxiv.org/pdf/2612.41334v1.pdf)

---

## [7. A Progressively Compensated Linear Indexer for Sparse Attention](https://arxiv.org/abs/2612.41318v1)

**作者**：Gramsci Li, Heng Xu, Lele Yang 等 6 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-24

### 📄 论文摘要

A few index heads can identify which keys deserve full scoring even when those heads cannot reliably select the final attention set. We exploit this difference in the Progressively Compensated Linear Indexer (PCLI). A linear scan uses activation rates from completed query blocks. The variant PCLI$^\dagger$ restores nonlinear responses on successively smaller pools, prioritizing heads whose residuals varied most across keys in the preceding block. On 24 held-out LongBench v2 contexts with GLM-5.3, PCLI$^\dagger$ lowers mean relative attention output error from 0.162% to 0.035% at the same estimated scoring budget as direct reranking. Freezing the first head order gives 0.036% error. These results suggest that a small subset of heads can guide pruning even when final selection still requires all heads.

### 🤖 AI 总结

**一句话总结**：A few index heads can identify which keys deserve full scoring even when those heads cannot reliably select the final attention set. We exploit this difference in the Progressively Compensated Linear ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Progressively, Compensated, Linear, Indexer, Sparse, Attention, few, index

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41318v1) | [下载PDF](https://arxiv.org/pdf/2612.41318v1.pdf)

---

## [8. When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State](https://arxiv.org/abs/2612.41317v1)

**作者**：Muralidhar Kurni, Ramesh Krishnamaneni  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-24

### 📄 论文摘要

An AI agent may plan offline without current authority to invoke tools. We study sound authorization under stale policy state using timebounded, authority-enforced predicate commitments (policy leases), not cached verdicts. Budgeted lease selection maximizes weighted certifiable ALLOW and DENY decisions under a flexibility floor; this objective is distinct from action continuation. For independent policy modules with tree-shaped task interactions, adaptive channel-factored inference (ACFI) computes exact messages while retaining feasible signature correlations. We establish exactness, structural complexity and certificate language boundaries. In nine synthetic configurations (108 timed runs), four exact solvers agree on root exact budget tables within each configuration. In one dense binary case semantic ACFI takes 50.25 ms versus 477.39 ms for explicit direct interface quotient (9.50-fold), but a matched factored kernel takes 30.84 ms. In a separate scripted-tool-proposal simulation (720 proposals across three episodes), budgeted leases certify 92 ALLOW and 183 DENY decisions with zero false authorizations under enforced commitments. Stale-cache authorization returns 136 false allows under paired attempted updates; blanket fail-closed admits none. The deny weighted episode yields no certified allows, exposing the difference between certification and continuation. Leases block 13 of 78 attempted policy updates. These results characterize a conditional authorization gate, not endto-end agent safety: no LLM, production agent, real tool execution or physical device is evaluated

### 🤖 AI 总结

**一句话总结**：An AI agent may plan offline without current authority to invoke tools. We study sound authorization under stale policy state using timebounded, authority-enforced predicate commitments (policy leases...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, When, Can, Disconnected, Act?, Budgeted, Policy, Leases

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41317v1) | [下载PDF](https://arxiv.org/pdf/2612.41317v1.pdf)

---

## cs.CL

## [9. RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450v1)

**作者**：Yuxuan Zhang, Haoxiang Cao, Weicheng Gu 等 62 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-24

### 📄 论文摘要

Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. But can today's agents improve their own harnesses? Do these gains generalize to unseen tasks? Which harness changes help? To answer these questions, we introduce RSIBench, a benchmark that tests whether agents can improve their own harnesses. At each round, an agent uses task trajectories to revise its open-source Pi harness, while the model weights remain fixed. If a harness revision improves performance on training tasks, it replaces the current harness. The agent then uses the revised harness to solve tasks and propose the next revision. Unlike most prior work, we evaluate the final harness on held-out tasks. We evaluate seven models on 100 tasks across Terminal, Environment Learning, Software Engineering, and Science. We define RSI lift as the final harness's held-out score minus the initial harness's held-out score. Claude Opus 5 achieves an RSI lift of +8.33 percentage points (pp) across all held-out tasks. However, for GPT-5.5, the overall gain is small (+0.55 pp) and uneven: it improves on Science training tasks but loses 8.33 pp on held-out tasks, and cross-domain transfer varies across source-target pairs, underscoring the importance of evaluating RSI on held-out tasks. Overall, RSIBench provides an empirical testbed for a concrete step toward RSI: whether a model can revise its own harness under an inherited loop and generalize those gains to unseen tasks. Code and data are available on the project page: https://rsigym.org/

### 🤖 AI 总结

**一句话总结**：Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use conte...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, RSIBench, Can, Improve, Their, Own, Harnesses?, Recursive

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41450v1) | [下载PDF](https://arxiv.org/pdf/2612.41450v1.pdf)

---

## [10. Auditing LLM-as-a-Judge Biases in Decision Models](https://arxiv.org/abs/2612.41429v1)

**作者**：Wanqiong Deng, Zixiang Xu, Yue Zhao  
**分类**：cs.CL  
**发布时间**：2026-12-24

### 📄 论文摘要

Recent decision models, or System One models, are LLMs trained to judge, which return each option's probability directly. Systems act when a probability crosses a threshold, so a cue that moves it changes the outcome. Generative LLM judges favor an answer for its position, a majority, an authority, or self-authorship; decision models are trained from such LLMs, their backbones. Do they carry these biases, and how does training change them? We audit 20 decision models for seven biases, comparing 19 open-weight models with their backbones. For six, we read an option's probability before and after one detail changes; for backbone preference, models judge blind pairs from their backbone and an unrelated model. Tests, requests, and judgments are available as DECIBEL. Overall, decision models favor the first open-ended answer, follow authority statements, and prefer their backbone's answers; on financial questions, an authority backing the wrong option lowers accuracy from 79% to 53%. Training shrinks every cue's effect, with open-ended answer order and authority keeping the largest share; the more a backbone prefers its own answers, the more its models do. Models from one backbone vary widely, so each needs its own audit, especially for answer order and authority, before its probabilities drive decisions.

### 🤖 AI 总结

**一句话总结**：Recent decision models, or System One models, are LLMs trained to judge, which return each option's probability directly. Systems act when a probability crosses a threshold, so a cue that moves it cha...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：or, Auditing, LLM-as-a-Judge, Biases, Decision, Models, Recent, System

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41429v1) | [下载PDF](https://arxiv.org/pdf/2612.41429v1.pdf)

---

## [11. At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases](https://arxiv.org/abs/2612.41423v1)

**作者**：Mika Littor, Aakanksha Naik, Eric Horvitz 等 4 位作者  
**分类**：cs.CL, cs.AI, cs.DL  
**发布时间**：2026-12-24

### 📄 论文摘要

Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate severe outcomes, and generate insights. We build EdgeCase-EHR, a knowledge base of case reports reformulated into realistic single-hospitalization electronic health record notes linked to outcomes and authors' insights. Because retrospective reports mix visits and hindsight, we develop Case2EHR, a pipeline with verified corrections to limit temporal leakage and misattribution. We introduce insight generation, a single-case discovery task testing whether LLMs, given only one hospital record and no cues, identify what is unusual and state implications, hypotheses, and research questions. We evaluate 15 LLMs on admission-time outcome prediction and insight generation using post-cutoff reports. GPT-6.3 Astra reaches only 16.7-20.4% precision on sepsis and acute organ failure, and models miss most authors' insights, especially on mechanisms and research questions. Fine-tuning open LLMs improves prediction and beats zero-shot prompting on acute organ failure. We hope our work will help turn reported anomalies into a continually updated library for training and evaluating AI at the edge of medical understanding.

### 🤖 AI 总结

**一句话总结**：Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about aty...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：At, of, Edge, Medical, Understanding, Benchmark, Prediction, Insight

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41423v1) | [下载PDF](https://arxiv.org/pdf/2612.41423v1.pdf)

---

## [12. DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](https://arxiv.org/abs/2612.41344v1)

**作者**：Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams 等 8 位作者  
**分类**：cs.CL, cs.AI, cs.HC  
**发布时间**：2026-12-24

### 📄 论文摘要

Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually accurate while still being too abstract, emotionally insensitive, difficult to understand, or unrealistic for home-based care. We introduce DemenCare, a caregiver-centric evaluation framework with pilot human evaluation for assessing LLM-generated educational support for informal dementia caregivers. DemenCare defines ten metrics across five categories: safety, actionability, empathy, clarity, and grounding. We conduct two human rating studies comparing peer-written and LLM-generated answers to informal caregiver questions. The results show that AI-generated responses generally receive higher ratings than sampled peer-written responses on most dimensions. Additionally, we find that grounding alone does not guarantee stronger empathy, redirection, or crisis-sensitive support. In particular, retrieval-augmented generation (RAG) answers score higher than baseline LLM answers on reading level and are otherwise rated similarly, with no gain in empathy or redirection. DemenCare provides a literature-informed candidate metric set, an operational scoring rubric, and pilot evidence about its use for developing and auditing AI systems for informal dementia caregiver support, without implying readiness for autonomous clinical deployment. The present evaluation covers 45 answers spanning 25 unique caregiver questions and should be read as hypothesis-generating rather than as a comprehensive benchmark.

### 🤖 AI 总结

**一句话总结**：Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：DemenCare, Caregiver-Centric, Metrics, Pilot, Evaluation, Informal, Dementia, Caregiver

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41344v1) | [下载PDF](https://arxiv.org/pdf/2612.41344v1.pdf)

---

## [13. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332v1)

**作者**：Yuchi Wang, Xinyu Fang, Rongyao Fang 等 10 位作者  
**分类**：cs.CL, cs.AI, cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use while providing explicit constraints for reliable evaluation. However, existing CAD benchmarks largely focus on simple parts and isolated operations, leaving complete professional workflows underexplored. We therefore introduce CADFlow, a benchmark of 130 professional CAD assignments spanning five domains, from mechanical design and architecture to circuit and PCB design. Each assignment pairs a detailed engineering brief with heterogeneous materials, such as drawings, specifications, and existing native CAD projects, requiring agents to coordinate interdependent operations in native CAD environments to deliver a coherent design. To evaluate these open-ended deliverables, we combine programmatic checks of explicit constraints with independent agent inspection, scoring functional correctness, engineering quality, and visual quality separately. Experiments across twelve frontier (M)LLMs show that even the strongest agent reaches only 71.93 out of 100, and most score below 50. While current models can often construct plausible basic geometry, they struggle to maintain coherence across long-horizon workflows and satisfy professional assembly and manufacturing requirements.

### 🤖 AI 总结

**一句话总结**：Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, CADFlow, Evaluating, Multimodal, Productivity, Tasks, via, Professional

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41332v1) | [下载PDF](https://arxiv.org/pdf/2612.41332v1.pdf)

---

## [14. eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals](https://arxiv.org/abs/2612.41323v1)

**作者**：Pietro Ferrazzi, Martina Calderaro, Pedro Gabriel Campana 等 16 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-24

### 📄 论文摘要

While clinical notes serve as a backbone for several research fields, access to large-scale real-world clinical text remains limited by privacy, governance, and data-quality challenges. We present eCREAM-medCorpus-v1.1, a large-scale dataset of de-identified emergency department clinical notes collected from five Italia hospitals, composed by 9.3 million free-text clinical notes and 293.6 million words. The resource is released1 under a Creative Common Attribution licence (CC-BY 4.0), and it is intended to support clinical natural language processing, information extraction, language model adaptation and evaluation, and research on cross-institutional generalisation. We describe the data-generation, the de-identification procedures and validation, and the release format.

### 🤖 AI 总结

**一句话总结**：While clinical notes serve as a backbone for several research fields, access to large-scale real-world clinical text remains limited by privacy, governance, and data-quality challenges. We present eCR...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, eCREAM-medCorpus-v1.1, freely, accessible, dataset, million, clinical, notes

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41323v1) | [下载PDF](https://arxiv.org/pdf/2612.41323v1.pdf)

---

## cs.CV

## [15. WorldShop: Training-Free Scene Editing for Interactive World Models](https://arxiv.org/abs/2612.41455v1)

**作者**：Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-24

### 📄 论文摘要

Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that disrupt interactive generation. We introduce WorldShop, a training-free framework for in-rollout world editing, enabling persistent modifications to previously generated content during ongoing exploration. Our key insight is to treat the model's context memory as the editing interface. WorldShop projects overlapping memory observations into a unified panorama, applies the requested edit, and synchronizes the changes across the stored latent history. The updated memory then guides subsequent generations through the model's existing autoregressive retrieval mechanism, allowing edits to persist across camera motion and revisits. Without requiring additional training or architectural modifications, WorldShop supports object replacement, insertion, removal, and restyling guided by text or reference images. Experiments demonstrate substantial improvements over existing baselines, achieving 97.0% local and 99.0% global edit success, compared with 80.0% and 38.0% for the strongest baseline, respectively.

### 🤖 AI 总结

**一句话总结**：Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to con...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：WorldShop, Training-Free, Scene, Editing, Interactive, World, Models, Autoregressive

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41455v1) | [下载PDF](https://arxiv.org/pdf/2612.41455v1.pdf)

---

## [16. StreamFork: Ultra-Fast Parallel Streaming Video Reasoning](https://arxiv.org/abs/2612.41453v1)

**作者**：You Qin, Bobo Li, Roger Zimmermann 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Streaming video assistants decide at every update whether to stay silent, record or reply, but replies are rare, so their cost is dominated by waiting. Common proactive designs call the answer generator for each waiting decision, and separate monitors for concurrent requests re-encode the same frames. We present StreamFork, a dual-system framework for parallel streaming video reasoning. A lightweight monitor scores each decision without decoding and calls a frozen responder only when needed. Each update is encoded once into a bounded cache shared by all requests, and AV-Fork Attention gives each request a private branch that matches a separate pass in exact arithmetic. A cumulative-sum rule and episode tuning time the first alert. With a visual 4B monitor, StreamFork improved all four proactive benchmarks with 41.4% to 99.4% fewer calls to OneStreamer-4B and raised OmniMMI-PA first-alert accuracy from 50.5% to 64.0%. It cut service time per update by 3.53$\times$ on ProactiveVideoQA, and shared encoding made monitoring 8.36$\times$ faster with 16 concurrent requests.

### 🤖 AI 总结

**一句话总结**：Streaming video assistants decide at every update whether to stay silent, record or reply, but replies are rare, so their cost is dominated by waiting. Common proactive designs call the answer generat...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：StreamFork, Ultra-Fast, Parallel, Streaming, Video, Reasoning, assistants, decide

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41453v1) | [下载PDF](https://arxiv.org/pdf/2612.41453v1.pdf)

---

## [17. RGBX-SR: RGB-Guided Intrinsic Super-Resolution](https://arxiv.org/abs/2612.41449v1)

**作者**：George Z. Wei, Michael Fischer, Krishna Kumar Singh 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Intrinsic properties such as depth, surface normals, albedo, and irradiance support a range of vision and graphics tasks, yet existing prediction models often produce low-resolution outputs. We address the problem of upsampling and restoring low-resolution intrinsic maps using high-resolution RGB images as guidance. A key challenge is that boundaries in RGB images do not necessarily correspond to those in intrinsic maps, as different intrinsic properties exhibit distinct geometric, material, and illumination discontinuities. This makes it difficult to selectively transfer high-frequency details from RGB images. To address this challenge, we propose RGBX-SR, a unified intrinsic super-resolution framework trained across multiple modalities to leverage shared scene information while accounting for their distinct relationships with RGB guidance. We further introduce multi-task boundary supervision to distinguish intrinsic-specific discontinuities and support structural reconstruction. Building on a pretrained flow-based image prior, we adopt two-stage training to first adapt the model to intrinsic reconstruction through conditional flow matching, then specialize it for deterministic, single-step refinement from low-resolution predictions, eliminating iterative sampling at inference. Experiments on high-resolution benchmarks demonstrate the effectiveness of our approach in recovering fine structures and refining intrinsic predictions. The project page is available at https://gzhihongwei.github.io/rgbx-sr/.

### 🤖 AI 总结

**一句话总结**：Intrinsic properties such as depth, surface normals, albedo, and irradiance support a range of vision and graphics tasks, yet existing prediction models often produce low-resolution outputs. We addres...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, RGBX-SR, RGB-Guided, Intrinsic, Super-Resolution, properties, such, depth

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41449v1) | [下载PDF](https://arxiv.org/pdf/2612.41449v1.pdf)

---

## [18. Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?](https://arxiv.org/abs/2612.41441v1)

**作者**：Wei Cao, Hao Zhang, Jiapeng Tang 等 8 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Camera redirection aims to replay a monocular source video along a target trajectory. Recent video models generate plausible redirected videos, but evaluations miss clear failures. A generated video may ignore the trajectory, distort the moving subject, or misplace it in the target view. Reliable evaluation needs references along the trajectory, yet existing sources are limited. Synthetic data has a domain gap, multi-camera capture covers only recorded views, and most internet videos come from a single camera. As a result, evaluations on real videos rely on realism or semantic metrics, which do not measure camera following or subject preservation. To tackle this, we introduce RetakeBench, an object-centric benchmark for evaluating camera redirection of real dynamic videos under extreme viewpoint changes. Its training-free pipeline builds pseudo-4D ground truth by reconstructing each source video as a 4D scene and completing the moving subject, so the same dynamics can be retaken along multiple trajectories. Based on this ground truth, we measure camera accuracy and propose object fidelity. On 83 cases and seven models, CLIP, FID/FVD, and VBench often reward videos that miss the trajectory or break the subject, whereas our metrics agree with human judgment.

### 🤖 AI 总结

**一句话总结**：Camera redirection aims to replay a monocular source video along a target trajectory. Recent video models generate plausible redirected videos, but evaluations miss clear failures. A generated video m...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Can, Video, Models, Retake, Dynamic, Scenes, Extreme, Viewpoints?

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41441v1) | [下载PDF](https://arxiv.org/pdf/2612.41441v1.pdf)

---

## [19. VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?](https://arxiv.org/abs/2612.41416v1)

**作者**：Tafheem Ul Islam Malik, Iram Naseer, Tajamul Ashraf 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Video generation and editing models now take text, reference images, and source videos as input, yet benchmarks still judge each output in isolation. Many instructions instead define a relation: a no-op should change nothing, a repeated edit should add nothing, an undo should restore the start, and edits to different objects should commute. We introduce VideoGEAR, which tests six algebraic laws (Identity, Idempotence, Inverse, Commutativity, Non-commutativity, and Last-write-wins) across six task families, from text-to-video generation to temporal action editing. Its 1,080 human-curated items fill every task-law cell equally, and 360 pair two calls that differ only in operation order. A two-stage judge answers neutral per-video questions, and code applies the law; we validate it on controls with known verdicts and against blinded human ratings, where it outperforms a direct-question baseline (Cohen's $κ=0.65$ vs. 0.29). Across 10 open models and 27 model-task pairs, no model follows these instructions reliably: human raters pass 10.8% of a weighted sample, and no law beyond Identity exceeds 6.4%. Visual quality is high (0.713) while operation accuracy is low (0.252), and about 94% of rated two-step paths fail first at the start or first step, before the law is tested. Editors often show the target state from the first frame without making the change. By the judge, the closed Gemini Omni 1.2 Flash does better but still fails most items, passing 44% of a 72-item subset (95% CI: 33-56%). Code and data are released at https://gaash-lab.github.io/VideoGEAR

### 🤖 AI 总结

**一句话总结**：Video generation and editing models now take text, reference images, and source videos as input, yet benchmarks still judge each output in isolation. Many instructions instead define a relation: a no-...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Do, VideoGEAR, Video, Generation, Editing, Models, Obey, Algebra

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41416v1) | [下载PDF](https://arxiv.org/pdf/2612.41416v1.pdf)

---

## [20. GeoPlan: Geometric Foundation Model as a Planner](https://arxiv.org/abs/2612.41410v1)

**作者**：Zanming Huang, Zixun Huang, Cho-Ying Wu 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

We propose GeoPlan, a simple approach that directly adapts the geometric foundation model (GFM) VGGT-$Ω$ into an effective end-to-end planner. By reusing the GFM's cross-frame processing and camera-pose prediction capabilities, GeoPlan generates future trajectories without an additional planning head. Specifically, we introduce learnable prompts as placeholders for future image frames, enabling the GFM to predict the corresponding camera poses, which form a planned trajectory after scale recovery and coordinate transformation. Architectural compatibility with the original GFM further enables privileged self-distillation from its reconstructions of future frames, improving planning and enabling pre-training on unposed in-the-wild driving videos. Experiments on both open-loop and closed-loop benchmarks demonstrate competitive planning performance, strong label efficiency, and favorable scaling with video pre-training data across trajectory-label budgets.

### 🤖 AI 总结

**一句话总结**：We propose GeoPlan, a simple approach that directly adapts the geometric foundation model (GFM) VGGT-$Ω$ into an effective end-to-end planner. By reusing the GFM's cross-frame processing and camera-po...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, We, GeoPlan, Geometric, Foundation, Model, Planner, propose

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41410v1) | [下载PDF](https://arxiv.org/pdf/2612.41410v1.pdf)

---

## [21. DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos](https://arxiv.org/abs/2612.41409v1)

**作者**：Shengrong Gu, Peiyan Guan, Yequan Bie 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Video character replacement swaps people in a source video for reference identities while preserving motion, lighting, bystanders, and lip sync. Existing methods typically operate on short clips of 5-10 s and struggle to scale due to costly bidirectional attention, scarce paired long-video training data, and exposure bias in autoregressive generation. To address these challenges, we present DaCapo, an end-to-end, mask-free, and pose-free framework built around sparse anchoring and streaming synthesis, achieving minute-scale replacement from short-clip training. Within a single DiT adapted by one unified IC-LoRA, reference-guided anchoring establishes target identity anchors on keyframes, while source-guided temporal synthesis propagates the edit across successive video chunks conditioned on the anchor, the unmasked source stream, and its own history. Task-specific 3D RoPE layouts support this decoupled design, allowing target identity editing and background preservation to be coordinated without masks or pose skeletons. To bridge short-clip training and long-horizon inference, we combine reverse-paired real supervision, history corruption, and periodic anchor refresh to improve supervision quality and alleviate exposure bias. Finally, we pair four-step DMD with stage-aligned history conditioning and wavefront scheduling to emit one chunk per concurrent forward round after pipeline fill, reaching real-time 768p generation.

### 🤖 AI 总结

**一句话总结**：Video character replacement swaps people in a source video for reference identities while preserving motion, lighting, bystanders, and lip sync. Existing methods typically operate on short clips of 5-...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：DaCapo, Unified, Real-Time, Character, Replacement, Minute-Scale, Videos, Video

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41409v1) | [下载PDF](https://arxiv.org/pdf/2612.41409v1.pdf)

---

## [22. Discriminative Flow Matching: A Teacher-Guided Feature Regularize](https://arxiv.org/abs/2612.41405v1)

**作者**：Om Govind Jha, Manoj Bamniya, Ayon Borthakur  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. We introduce Discriminative Flow Matching (DFM), pairing a strongly augmented student representation with a weakly augmented exponential-moving-average (EMA) teacher representation. A conditional vector field is trained along linear interpolations between the two representations, while a sample-dependent scalar gate scales the predicted residual and an endpoint constraint couples the refined representation to the teacher target. The EMA teacher is used only during training, and on standard CIFAR-100 classification the auxiliary modules can be discarded at inference with minimal accuracy change (our compression, retrieval, and CIFAR-100 pruning evaluations retain the one-step refined feature). Across evaluations on CIFAR-100, CUB-200, FGVC-Aircraft, and Stanford Cars and in ViT-Base scaling, DFM improves over the baseline on most benchmarks, lowers expected calibration error (ECE) on pretrained fine-grained benchmarks, and degrades more gently than Mixup-CutMix, label smoothing, and the baseline under zero-shot structured MLP-channel pruning on CUB-200, FGVC-Aircraft, and CIFAR-100. Furthermore, after recovery fine-tuning under quantization and structured pruning without re-indexing existing database embeddings, DFM achieves $55.67\pm0.70\%$ mean un-reindexed top-1 retrieval accuracy ($67.00\pm0.79\%$ with 4-bit weights and 8-bit activations) across a 50/50 mixed database, preserving higher mean-centered cosine alignment (0.82) and lower cross-model bias ($34.54\pm0.80\%$) than standard regularizers. Finally, training DFM and Mixup-CutMix separately and averaging their predicted probabilities avoids the interference seen under joint training, outperforming both standalone models and joint training on all three tested benchmarks.

### 🤖 AI 总结

**一句话总结**：We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. We introduce Discriminative Flow Matching (DFM),...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, Discriminative, Flow, Matching, Teacher-Guided, Feature, Regularize, investigate

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41405v1) | [下载PDF](https://arxiv.org/pdf/2612.41405v1.pdf)

---

## [23. Every Sign Counts: Human-in-the-Loop Mining for Sign Spotting in News Videos](https://arxiv.org/abs/2612.41394v1)

**作者**：Sumit Chaturvedi, Suvrat Chaturvedi, Julie Dorsey  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Progress in sign language translation has been driven by large corpora of subtitled continuous signing, most prominently for British Sign Language (BSL), where sign-spotting has further turned subtitles into sign-level annotations. Such co-articulated annotations, needed to train large-vocabulary sign recognition and shown to improve translation, do not exist for Indian Sign Language (ISL). We build the first, mining a subtitled news channel over several rounds. In each round, a backbone, initially pretrained on BSL, proposes candidate exemplars of every sign in a sign bank from subtitle cues, by similarity to its dictionary clip. An annotator verifies them, accepted ones join the sign's reference set, and the backbone is finetuned on them for the next round. This works as (i) the BSL backbone bootstraps the loop without any ISL training, and (ii) in-domain exemplars improve proposals. We collect ISL-5K, 33.5K verified exemplars over 5.5K signs, and release two benchmarks. ISL-Spot provides the first dense sign-level annotations of ISL, for sign-spotting, isolated recognition of co-articulated signs, continuous recognition, and gloss-to-English translation. ISL-Live is a set of isolated signs recorded in the wild. On ISL-Spot, adding the collected exemplars as references improves sign-spotting by +9.4 pp. We provide baselines and release data to stimulate future research. Project page: https://vrroom.github.io/everysigncounts/

### 🤖 AI 总结

**一句话总结**：Progress in sign language translation has been driven by large corpora of subtitled continuous signing, most prominently for British Sign Language (BSL), where sign-spotting has further turned subtitl...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Every, Sign, Counts, Human-in-the-Loop, Mining, Spotting, News, Videos

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41394v1) | [下载PDF](https://arxiv.org/pdf/2612.41394v1.pdf)

---

## [24. Disease Foundation](https://arxiv.org/abs/2612.41372v1)

**作者**：Pedro R. A. S. Bassi, Szymon Płotka, Wenxuan Li 等 14 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Vision-language models (VLMs) for medical imaging are predominantly trained to match images with radiology reports using contrastive learning. However, this objective encourages coarse image-text alignment, while diseases may occupy only a few voxels in a 3D CT scan and a few words in a report. As a result, VLMs often miss diseases. We argue that medical foundation models should instead learn fine-grained disease detection and localization, two core tasks of clinical imaging. We introduce Disease Foundation, a foundation model trained with a new pretraining method that learns disease detection and segmentation directly from radiology reports, without requiring scarce disease segmentation masks. Our new loss functions turn disease descriptions in reports into constraints on disease presence, location, and extent, providing scalable supervision for learning voxel-level alignment between 3D image features and disease language embeddings. Trained on up to 186k 3D CT scans and reports, Disease Foundation surpassed alternative foundation models in disease detection (direct inference) and downstream disease segmentation, classification, and report generation. Disease Foundation surpassed the best alternative foundation model, RADAR (trained on a dataset an order of magnitude bigger than ours), by +6% average AUC in detecting 113 diseases. These results establish Disease Foundation as a state-of-the-art foundation model for abdominal CT and support report-supervised disease segmentation as an effective alternative to standard contrastive pretraining. Open code and model weights: https://github.com/MrGiovanni/DiseaseFoundation

### 🤖 AI 总结

**一句话总结**：Vision-language models (VLMs) for medical imaging are predominantly trained to match images with radiology reports using contrastive learning. However, this objective encourages coarse image-text alig...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Disease, Foundation, Vision-language, models, VLMs, medical, imaging, predominantly

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41372v1) | [下载PDF](https://arxiv.org/pdf/2612.41372v1.pdf)

---

## [25. Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation](https://arxiv.org/abs/2612.41358v1)

**作者**：Gilhan Park, Tae-Young Kim, SuBeen Lee 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

3D scene segmentation aims to assign consistent instance labels to each element of a 3D representation, enabling applications like scene editing. Recent approaches built on 3D Gaussian Splatting (3DGS) achieve this by augmenting each Gaussian with a learnable feature vector. Since obtaining consistent instance annotations across multiple views is costly, these approaches commonly rely on 2D pseudo-labels from zero-shot tracking models to supervise Gaussian features and lift 2D instance identities into 3D representations. However, these pseudo-labels are not guaranteed to be consistent across views: the same object can be assigned different instance IDs, particularly at occlusions and viewpoint transitions. Under conflicting supervision, Gaussian features struggle to converge to a single instance representation. Moreover, $α$-blending poses a challenge at the pixel level: when different Gaussian features are blended along a ray, the weighted aggregation produces less discriminative pixel representations. To address these issues, we propose Group-Splat, which quantizes each Gaussian feature vector to its nearest prototype in a learnable codebook, with an orthogonality constraint to preserve discriminative power, forcing every Gaussian to commit to a single group rather than converging to intermediate representations. Moreover, beyond the Gaussian level, we also address pixel feature degradation by encouraging Gaussians along a ray to share the same group, reducing feature mixing during rendering. Finally, a noise-robust objective stabilizes training against imperfect pseudo-labels. Our experiments demonstrate that Group-Splat achieves state-of-the-art performance through its robustness to noisy pseudo-label supervision.

### 🤖 AI 总结

**一句话总结**：3D scene segmentation aims to assign consistent instance labels to each element of a 3D representation, enabling applications like scene editing. Recent approaches built on 3D Gaussian Splatting (3DGS...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, Group-Splat, Ray-Consistently, Quantized, Gaussian, Features, Scene, Segmentation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41358v1) | [下载PDF](https://arxiv.org/pdf/2612.41358v1.pdf)

---

## [26. Allo3DLM: Video-Free Motion Captioning in the Context of Environment](https://arxiv.org/abs/2612.41351v1)

**作者**：Dominik Hollidt, Christian Holz  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Understanding user motion in its environmental context is essential for wearable assistants that guide users through tasks or detect mistakes. Recognizing what a user is doing requires understanding their motion in relation to the environment to distinguish, for example, raising an arm from opening a cabinet. We introduce the task of environment-aware motion captioning using motion data situated in a pre-scanned, static 3D environment, without egocentric video at inference time. Our method Allo3DLM takes motion and a static environmental point cloud as input and answers questions about the user's movements and interactions. A motion-environment encoder models the spatial and semantic coupling between user motion and the surrounding environment. Our claim-accounted pair selection in judge-based direct preference optimization improves caption correctness and reduces hallucinations. It prefers sampled captions that contain claims that are supported by other sampled captions. Despite operating without egocentric video, Allo3DLM performs comparably or better, outperforming video-based baselines on language metrics by up to 5.9% on BERT-F1, 5.3% on CIDEr, and achieving the highest LLM judge scores. A human evaluation further demonstrates a 4.8% improvement in human annotator ratings over competing baselines.

### 🤖 AI 总结

**一句话总结**：Understanding user motion in its environmental context is essential for wearable assistants that guide users through tasks or detect mistakes. Recognizing what a user is doing requires understanding t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Allo3DLM, Video-Free, Motion, Captioning, Context, Environment, Understanding

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41351v1) | [下载PDF](https://arxiv.org/pdf/2612.41351v1.pdf)

---

## [27. PHYSCAST: Accurate and Efficient Neural Simulation for Rigid Bodies](https://arxiv.org/abs/2612.41311v1)

**作者**：Dhrubo Saha, Chuanxia Zheng  
**分类**：cs.CV  
**发布时间**：2026-12-24

### 📄 论文摘要

Neural simulators have emerged as a promising direction for physical AI, but existing approaches typically predict the motion of dense surface points autoregressively. In this paper, we introduce PHYSCAST: a simple, flexible, and general framework for accurate and efficient neural simulation of rigid bodies. To enforce rigidity, PHYSCAST directly predicts the SE(3) motion of each object, so that all of its surface points move together as a coherent whole. We also predict all future frames simultaneously, without relying on error-prone motion histories. Extensive experiments on four MOVi datasets and two articulated-body datasets demonstrate substantial improvements in terms of both accuracy and efficiency. Notably, PHYSCAST is the first neural rigid body simulator that works effectively on articulated bodies, being 100 times more accurate and 300 times faster. Finally, unlike previous methods, PHYSCAST continues to improve as the training dataset grows, making it a promising step toward foundation models for rigid-body neural simulation.

### 🤖 AI 总结

**一句话总结**：Neural simulators have emerged as a promising direction for physical AI, but existing approaches typically predict the motion of dense surface points autoregressively. In this paper, we introduce PHYS...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：PHYSCAST, Accurate, Efficient, Neural, Simulation, Rigid, Bodies, simulators

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41311v1) | [下载PDF](https://arxiv.org/pdf/2612.41311v1.pdf)

---

## cs.LG

## [28. Learning to Trade Efficiently with Financial World Models](https://arxiv.org/abs/2612.41421v1)

**作者**：Humzah Merchant, Bradford Levy, Randall Balestriero  
**分类**：cs.LG  
**发布时间**：2026-12-24

### 📄 论文摘要

Given a fixed compute budget, can learning to predict the world outperform directly learning to act in it? We investigate this question in financial markets, where decision-making decomposes into predicting market outcomes and optimizing a portfolio given that knowledge. Despite known downstream objectives and readily available supervision, the signal-to-noise ratio is exceptionally low. We derive an optimal compute allocation between task-agnostic predictive learning and task-specific policy learning under a local gradient-estimation criterion, showing that the separation can be computationally advantageous even without improving the signal-to-noise ratio of the task-specific objective. We introduce LeJEPA-WM, a financial world model that autoregressively predicts pretrained, frozen market representations, and subsequently train a lightweight policy head to maximize portfolio Sharpe ratio net of transaction costs. Across ten years of backtesting with a robust transaction cost model, our approach achieves higher out-of-sample Sharpe ratios than both direct supervision and a return-prediction baseline at a fraction of their training compute at their largest evaluated compute budgets.

### 🤖 AI 总结

**一句话总结**：Given a fixed compute budget, can learning to predict the world outperform directly learning to act in it? We investigate this question in financial markets, where decision-making decomposes into pred...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Learning, Trade, Efficiently, Financial, World, Models, Given, fixed

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41421v1) | [下载PDF](https://arxiv.org/pdf/2612.41421v1.pdf)

---

## [29. Improved Analysis of Stein Variational Gradient Descent](https://arxiv.org/abs/2612.41400v1)

**作者**：Zijian Liu, Soumyadip Ghosh, Yingdong Lu 等 4 位作者  
**分类**：cs.LG, math.OC, stat.ML  
**发布时间**：2026-12-24

### 📄 论文摘要

Stein Variational Gradient Descent (SVGD) is a particle-based variational inference method that transports a collection of particles toward a target distribution through deterministic interacting updates. Existing convergence analyses of SVGD can broadly be divided into two regimes: Mean-Field SVGD, which studies the population (infinite-particle) limit of the algorithm, and Finite-Particle SVGD, which directly analyzes the practical algorithm with finitely many interacting particles. Despite substantial recent progress, existing theories in both regimes typically rely on restrictive assumptions that significantly limit their applicability. For instance, available convergence guarantees for Mean-Field SVGD may fail to cover even commonly used target distributions such as Gaussian mixtures, while existing finite-particle analyses can impose conditions that exclude even Gaussian target distributions. In this work, we develop an improved convergence analysis of SVGD that addresses these limitations in both the mean-field and finite-particle settings. Our results establish convergence under weaker assumptions than those required in prior work, thereby covering a broader class of practically relevant target distributions. Moreover, our analysis yields improved convergence guarantees over existing results. Together, these results provide a more general and sharper theoretical understanding of SVGD and help narrow the gap between its theoretical guarantees and its practical applicability.

### 🤖 AI 总结

**一句话总结**：Stein Variational Gradient Descent (SVGD) is a particle-based variational inference method that transports a collection of particles toward a target distribution through deterministic interacting upda...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Improved, Analysis, Stein, Variational, Gradient, Descent, SVGD

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41400v1) | [下载PDF](https://arxiv.org/pdf/2612.41400v1.pdf)

---

## [30. cinnamon: A Python Library for Declaring, Checking, and Reusing Configuration Spaces in Machine Learning](https://arxiv.org/abs/2612.41309v1)

**作者**：Federico Ruggeri  
**分类**：cs.LG  
**发布时间**：2026-12-24

### 📄 论文摘要

A machine learning study compares many configurations of an experiment, and may build on the models and data loaders of other projects. In Python configuration libraries, however, a configuration typically describes a single run. An invalid combination of parameter values may thus be detected only after other runs have completed, and a study that reuses the configuration of another project has to select or declare its alternative values again. We present cinnamon, an open-source Python library that declares the configuration space of a study, namely the set of configurations it compares, independently of the Python classes implementing its experiments, which we call components. A typed configuration declares each parameter with its default value, range, description, and alternative values, as well as the conditions between parameters. A registration binds each configuration to its component through a key, and other configurations, including those of other projects, depend on it by naming this key. Before constructing any component, cinnamon follows these dependencies, derives every combination of alternative values, and rejects each combination that violates a range or a condition, reporting the reason. cinnamon is available under the MIT license at https://github.com/nlp-unibo/cinnamon.

### 🤖 AI 总结

**一句话总结**：A machine learning study compares many configurations of an experiment, and may build on the models and data loaders of other projects. In Python configuration libraries, however, a configuration typi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：cinnamon, Python, Library, Declaring, Checking, Reusing, Configuration, Spaces

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.41309v1) | [下载PDF](https://arxiv.org/pdf/2612.41309v1.pdf)

---

