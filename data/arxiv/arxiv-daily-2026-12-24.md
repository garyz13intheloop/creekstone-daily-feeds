# arXiv AI 论文日报 | 2026-12-24

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.AI](#csAI) (6 篇)
- [cs.CV](#csCV) (10 篇)
- [cs.CL](#csCL) (5 篇)
- [cs.LG](#csLG) (9 篇)

---

## cs.AI

## [1. Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work](https://arxiv.org/abs/2612.39769v1)

**作者**：Weijie Lyu, Dingyi Dai, Ming-Hsuan Yang  
**分类**：cs.AI, cs.CL, cs.CY  
**发布时间**：2026-12-23

### 📄 论文摘要

Classic psychology experiments are increasingly used to study language-model agents, but agents may already know them from their training data. The usual fix disguises the experiment as a new task, but the agent is still given this task alone, whereas in real use such a request arrives in the middle of other work. We build a simulated food-delivery platform and run six classic experiments on obedience, conformity and helping in three forms: the original procedure, a stand-alone task transposed to the platform, and the same task embedded in an ordinary working day. In the original form, the six agents we test mostly recognize the studies and behave very differently from people. In the stand-alone form, they no longer recognize the studies, and several obey an authority that they refused before. Embedding strengthens these human-like tendencies, such as following others when the correct answer is uncertain, and brings out new ones: several agents help less in a hurry, as people do. Unlike people, they put a written rule before a human authority, and they rarely follow a majority that is clearly wrong. These results suggest that psychology experiments on agents should be disguised as unfamiliar tasks and embedded in ordinary work, and that agents may be more human-like than we think.

### 🤖 AI 总结

**一句话总结**：Classic psychology experiments are increasingly used to study language-model agents, but agents may already know them from their training data. The usual fix disguises the experiment as a new task, bu...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Busy, Act, Like, Humans, Embedding, Psychology, Experiments

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39769v1) | [下载PDF](https://arxiv.org/pdf/2612.39769v1.pdf)

---

## [2. Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](https://arxiv.org/abs/2612.39754v1)

**作者**：Jihyuk Byun, Jungmyung Wi, Geewook Kim  
**分类**：cs.AI  
**发布时间**：2026-12-23

### 📄 论文摘要

Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the service, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks rarely measure it on live web services. We introduce H2WA, a benchmark of 283 tasks on 15 live websites, in English and Korean, where helpfulness to the user and harmlessness to others can conflict. Without a policy, all ten models we test tend to do more than the user needs. A policy in the system prompt moves them toward the operator's line, but even the best model misses it in about one of four such requests. A light harness, in which the model first extracts the facts of the request, helps some models but not all. Under user pressure, policies break less from frustration than from a simple repeat of the request or a user who pretends to be the operator, and few models both hold the policy and accept a good reason. A model that completes tasks well does not always follow its operator, so controllability has to be tested directly.

### 🤖 AI 总结

**一句话总结**：Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables em...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Helpful, User, Harmless, Others?, Live-Service, Benchmark, Web

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39754v1) | [下载PDF](https://arxiv.org/pdf/2612.39754v1.pdf)

---

## [3. ResearchTree: Measuring the Research Horizon of Language Models](https://arxiv.org/abs/2612.39702v1)

**作者**：Zechen Zhang, Yikun Ding, Junkai Wang 等 26 位作者  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-23

### 📄 论文摘要

How capable are language models at research? We measure how much of existing human research a model can reconstruct on its own, from a single step up to a whole paper. We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper. The model under test answers every problem independently, and a judge scores each answer against the paper's derivation beneath it. Two measurements follow. The research horizon is the problem size, in atomic steps, at which a model's expected score falls to one half. The decomposition curve shows how much of a paper a model recovers as it is given in smaller parts, and its deficit is the share still missed, averaged across decomposition levels. On 40 recent theoretical papers and ten models, the strongest models solve almost every atomic step but recover much less of each whole paper. Research horizons range from under one step to about 30 and differ several-fold between fields. Across the three most recent frontier releases, the horizon has doubled roughly every four months and the deficit has halved roughly every eight months. When a model falls short on a whole paper, the judge attributes most of the lost score to omitted parts of the derivation rather than errors. Built automatically from newly posted papers, ResearchTree is both a dynamic benchmark, renewed after every model release, and a training environment. We propose Curriculum RL, which trains a model bottom-up through the trees, from atomic steps to larger composite problems; on Qwen3.5-9B it transfers to unseen papers and outside benchmarks and outperforms standard mixed-batch RL under both the reward judge and an independent judge. We release ResearchTree as a public dataset (40 trees, 2,065 problems, 20,650 answers, 62,540 judgments) with code to build new trees.

### 🤖 AI 总结

**一句话总结**：How capable are language models at research? We measure how much of existing human research a model can reconstruct on its own, from a single step up to a whole paper. We introduce ResearchTree, which...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, ResearchTree, Measuring, Research, Horizon, Language, Models, How

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39702v1) | [下载PDF](https://arxiv.org/pdf/2612.39702v1.pdf)

---

## [4. From Artificial Intelligence to Synthesized Intelligence: Toward Honest, Capable, and Deterministic Cognition](https://arxiv.org/abs/2612.39655v1)

**作者**：Kevin McNamara  
**分类**：cs.AI  
**发布时间**：2026-12-23

### 📄 论文摘要

Contemporary artificial intelligence systems compress the surface regularities of human-generated data and continue them with remarkable fluency, yet routinely generate plausible but fabricated content. Recent theoretical work has hardened this into formal bounds: calibrated language models must hallucinate at rates bounded below by training-data singleton statistics; generative error is at least as hard as validity classification while prevailing benchmarks reward confident guessing over abstention; and under general computability-theoretic assumptions, hallucination is formally inevitable. Fabrication is therefore a structural property of making probabilistic continuation the core cognitive operation.   This paper develops the architectural case and empirical validation for progressing from Artificial Intelligence (AI) toward Synthesized Intelligence (SI): intelligence constructed through compiled, auditable, and reversible algebraic operations over structured high-dimensional representations. SI systems are designed to be honest (grounded assertion or explicit abstention), capable (compositional binding, structured query, and analogy), and deterministic (bit-exact repeatability). Drawing on human memory, neural computation, formal limits on generative modeling, and Vector Symbolic Architectures (VSA), I present a four-experiment evaluation on a textbook bipolar MAP substrate at D in {1000, 4000, 10000}: calibrated abstention achieves 0/2,000 fabrications (F1 = 1.000) across a 23.6-sigma separation margin; measured SNR tracks sqrt(D/N) while intermediate role cleanup preserves 93.5% two-hop analogy accuracy at N = 200; 100 passes over 2,000 facts are bit-exact with 100% surgical edit accuracy and zero collateral drift; and core operations run in microseconds on CPU.

### 🤖 AI 总结

**一句话总结**：Contemporary artificial intelligence systems compress the surface regularities of human-generated data and continue them with remarkable fluency, yet routinely generate plausible but fabricated conten...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Artificial, Intelligence, Synthesized, Toward, Honest, Capable, Deterministic, Cognition

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39655v1) | [下载PDF](https://arxiv.org/pdf/2612.39655v1.pdf)

---

## [5. Intuit-WAM: An Intuition-First World Action Model That Predicts Only What Its Memory Lacks](https://arxiv.org/abs/2612.39582v1)

**作者**：Haoyi Zhang  
**分类**：cs.AI  
**发布时间**：2026-12-23

### 📄 论文摘要

A world action model (WAM) predicts how a scene will evolve together with the actions of the robot, and this prediction makes every decision expensive. The cost is uniform, whereas the need for prediction is not: a WAM computes as much for a situation that it has handled many times as for a situation that is new. Existing accelerations shorten the computation inside the WAM or learn a switch that skips its prediction, so that the fast path remains a part of the WAM and the switch often requires environment rollouts. We propose Intuit-WAM, which places an intuition memory in front of a frozen WAM. The intuition memory is a small parametric ensemble that proposes an action chunk in one forward pass and reports three quantities about its own proposal: the tolerance of the task, its ignorance, and its ambiguity. A feeling-of-knowing gate compares these quantities before any WAM computation and selects one of three regimes. The intuition regime executes the proposal without calling the WAM, the fusion regime runs a single refinement pass of the WAM from the proposal and fuses the two component by component, and the prediction regime hands the decision to the predictive mode of the WAM. The gate is calibrated on held-out demonstrations alone, without rollouts and without reinforcement learning. Experiments on LIBERO and LIBERO-Plus show that the intuition regime attains 99.4% success on LIBERO-Spatial with no WAM call where the public Fast-WAM attains 98.0%, that the three regimes raise the success on perturbed scenes of LIBERO-Plus from 49.5% for the memory alone to 86.7% while 44% of the decisions avoid the full computation of the WAM, and that Intuit-WAM raises the success of a compact WAM on six settings by 4.2 to 18.8 points with 0.2 to 0.3 denoising passes per decision instead of 16.

### 🤖 AI 总结

**一句话总结**：A world action model (WAM) predicts how a scene will evolve together with the actions of the robot, and this prediction makes every decision expensive. The cost is uniform, whereas the need for predic...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, Intuit-WAM, Intuition-First, World, Action, Model, Predicts, Only

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39582v1) | [下载PDF](https://arxiv.org/pdf/2612.39582v1.pdf)

---

## [6. S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor](https://arxiv.org/abs/2612.39510v1)

**作者**：Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes 等 6 位作者  
**分类**：cs.AI, cs.CL, cs.LG  
**发布时间**：2026-12-23

### 📄 论文摘要

Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challenges: grounding proposed verifiers for soundness and expanding coverage to catch hidden failure modes. We formulate verifier grounding as a compute-investment problem and show theoretically that probability calibration and resolution, rather than standalone decision accuracy, govern expected investment return. This motivates deploying a single-pass System 1 (S1) decision model not as a substitute for a System 2 (S2) reasoning model, but as a calibrated compute investor governing S2 grounding. We instantiate this paradigm in S1bylSense, where S1 invests S2 sandbox exploration and verifier revision in uncertain proposals while withholding compute on already sound verifiers. Coupled with iterative adversarial probing to expose new failure modes, S1bylSense performs recursive verifier improvement to build reusable grounded verifier suites without oracle trajectories. Across all six enterprise domains of AutomationBench, S1bylSense outperforms ground-truth-free baselines in discriminativeness and guidance quality and delivers top-tier judgment accuracy on a favorable quality-cost Pareto frontier, with ablations demonstrating the distinct contributions of S1 compute investment and adversarial probing.

### 🤖 AI 总结

**一句话总结**：Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, S1bylSense, Recursive, Verifier, Improvement, System, Compute, Investor

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39510v1) | [下载PDF](https://arxiv.org/pdf/2612.39510v1.pdf)

---

## cs.CL

## [7. WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](https://arxiv.org/abs/2612.39766v1)

**作者**：Yuxuan Zhang, Yiwen Xie, Haoxiang Cao 等 55 位作者  
**分类**：cs.CL, cs.SE  
**发布时间**：2026-12-23

### 📄 论文摘要

Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to explore a reference website through a browser and build an offline replica that matches its appearance and behavior. The agent can revisit the reference website throughout development but has no access to its source code. We evaluate reconstructions using 46,916 hidden tests covering page responses, visual fidelity, multi-step interactions, and state persistence across restarts. Across eight frontier models, overall test pass rates range from 7.3% to 26.1%. The best-performing model, Claude Opus 5.5, passes 71.2% of tests for individual page responses but only 21.8% of tests for interactive workflows. Our trajectory analysis reveals three failure modes: (1) underexploration, (2) failure to implement observed behavior, and (3) early stopping despite substantial time remaining. Agents fail to reproduce 89.7% of the stateful workflows they explore on the reference websites. In a separate experiment on 18 websites, providing Grok 4.6 with human exploration traces increases its mean per-site score from 2.8% to 9.8%. These findings suggest that both discovering how a website works and translating that understanding into working code remain significant challenges for current AI agents. Code and data are available on the project page: https://website-bench.com/

### 🤖 AI 总结

**一句话总结**：Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to ex...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, WebsiteBench, Can, Rebuild, Websites, Through, Browser, Exploration?

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39766v1) | [下载PDF](https://arxiv.org/pdf/2612.39766v1.pdf)

---

## [8. The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer](https://arxiv.org/abs/2612.39682v1)

**作者**：Talal Ashraf Butt, Muhammad Iqbal  
**分类**：cs.CL, cs.CR, cs.IR  
**发布时间**：2026-12-23

### 📄 论文摘要

Retrieval-augmented models can be steered to a wrong answer by poisoned passages. Recent defences resist this by drawing on what the model knows without retrieval, most simply by stating its closed-book answer in the prompt. That answer helps only on questions the model knows. Elsewhere it is the model's own error, and it can pull the model away from correct passages. None of the defence evaluations we found splits clean-passage accuracy by what the model knows, and an average over all questions dilutes this loss. We class each question as known or unknown from three closed-book samples, and we test a minimal form of this defence on ten open-weight models from 1B to 70B parameters. With every passage poisoned, the defence rescues known questions and raises their accuracy by up to 0.43 on nine models. With every passage correct, it harms unknown questions and lowers their accuracy by up to 0.16 on seven models. This loss remains significant on four of them after a Bonferroni correction. Averaged over all questions, it appears as only 0.02 to 0.11 on the seven models. On the two models where both were varied, the stated answer carries both effects more than the label naming its source does. The corruption rate at which the defence breaks even can be measured on the model itself. On two models, the rate measured on one question set predicts whether the defence pays on another in 161 of 177 cases, against 149 for a fixed threshold. Taken from the other model, the rate does no better than that threshold. Whether the defence pays therefore depends on the deployed model, its share of unknown questions and how heavily its corpus is poisoned. Evaluations should report accuracy on known and unknown questions separately.

### 🤖 AI 总结

**一句话总结**：Retrieval-augmented models can be steered to a wrong answer by poisoned passages. Recent defences resist this by drawing on what the model knows without retrieval, most simply by stating its closed-bo...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Hidden, Cost, Telling, Retrieval-Augmented, Model, Its, Own

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39682v1) | [下载PDF](https://arxiv.org/pdf/2612.39682v1.pdf)

---

## [9. Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability](https://arxiv.org/abs/2612.39664v1)

**作者**：Leon Swazinna, Elisabeth Kirsten, Bruno Demattos Nogueira 等 5 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-23

### 📄 论文摘要

LLMs are commonly evaluated using a single accuracy score, yet under non-greedy decoding an LLM can return different answers to the same question, even with the prompt and decoding configuration held fixed. We study this answer instability, sampling repeated generations across six models, five benchmarks, and a grid of temperature and top-$p$ values. Our analysis reveals a sharp disconnect between accuracy and stability: within the commonly used temperature range of $0 \leq T \leq 1$, benchmark accuracy stays nearly flat while the fraction of prompts with inconsistent answers rises by an average of 48 percentage points. We find that instability is structured: it concentrates on lower-accuracy prompts, persists across temperatures, and is associated with early divergence and consequential branching decisions. Finally, we show that future instability can be predicted from pre-generation features alone, without requiring ground-truth correctness annotation for training. We harness these predictions for a selective self-consistency policy, achieving accuracy competitive with existing adaptive sampling methods, while reducing wall-clock time by 27% on average. Our findings demonstrate that accuracy alone is an incomplete account of model behavior. Given its prevalence and magnitude, answer instability should be considered as a distinct aspect in both benchmarking and deployment.

### 🤖 AI 总结

**一句话总结**：LLMs are commonly evaluated using a single accuracy score, yet under non-greedy decoding an LLM can return different answers to the same question, even with the prompt and decoding configuration held ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Accuracy, Stable, Answers, Not, Characterizing, Harnessing, Answer

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39664v1) | [下载PDF](https://arxiv.org/pdf/2612.39664v1.pdf)

---

## [10. SIEVE: Schema-Adaptive Moral Evidence Selection for Large Language Models](https://arxiv.org/abs/2612.39601v1)

**作者**：San Kim, Jihyun Lee, Yejin Jeon 等 5 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-23

### 📄 论文摘要

Moral judgments of large language models (LLMs) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence. Grounded in Neo-Kohlbergian theory, SIEVE generates arguments from three complementary moral schemas, and a learned gate allocates how much of each argument a frozen target LLM observes. The gate is warm-started on a small set of LLM-labeled scenarios and then optimized with outcome rewards from human community judgments. Across three moral reasoning benchmarks and two target LLMs, SIEVE achieves the best average performance, outperforming prompting and reinforcement learning baselines. Human evaluation shows that the gate's schema selections become increasingly aligned with human judgments of schema appropriateness over training. Ablations further show that the gains stem from the direction of allocation: which moral lens is emphasized for each scenario matters more than the amount of evidence the target sees.

### 🤖 AI 总结

**一句话总结**：Moral judgments of large language models (LLMs) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SIEVE, Schema-Adaptive, Moral, Evidence, Selection, Large, Language, Models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39601v1) | [下载PDF](https://arxiv.org/pdf/2612.39601v1.pdf)

---

## [11. Majstroj: Benchmarking Machine Translation from Classical Chinese into Esperanto with Limited Parallel Data](https://arxiv.org/abs/2612.39538v1)

**作者**：Junhong Liang, Bochuan Li  
**分类**：cs.CL  
**发布时间**：2026-12-23

### 📄 论文摘要

Esperanto was designed as a neutral second language, and translation into it makes a text available to readers of many first languages on equal terms. Machine translation resources for Esperanto, however, pair it with European languages, and no public benchmark pairs it with Classical Chinese, a language that leaves implicit much of what Esperanto grammar must mark. We introduce Majstroj, a benchmark of 6,194 parallel sentence groups from four foundational works of early Chinese philosophy, the Mozi, Zhuangzi, Mengzi and Xunzi, with published Esperanto translations by Teruhiro Sasaki, used with permission. On held-out chapters we compare zero-shot translation, pivot languages, preceding context, few-shot prompting and fine-tuning. Examples retrieved by their similarity to the source help every model far more than random examples, pivots or context, and the best retrieval setting outperforms every zero-shot system. Fine-tuning on the full training pool raises chrF++ above retrieval for all five language models tested. Quality also varies with the kind of writing: technical passages are hardest, and where the source omits a subject, systems agree with the translator's choice in only about a quarter of the passages. Restoring the omitted subjects before translation does not help.

### 🤖 AI 总结

**一句话总结**：Esperanto was designed as a neutral second language, and translation into it makes a text available to readers of many first languages on equal terms. Machine translation resources for Esperanto, howe...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Majstroj, Benchmarking, Machine, Translation, Classical, Chinese, Esperanto, Limited

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39538v1) | [下载PDF](https://arxiv.org/pdf/2612.39538v1.pdf)

---

## cs.CV

## [12. SolarWM-Lite: Less Is More for Interactive World Models](https://arxiv.org/abs/2612.39765v1)

**作者**：Junchao Huang, Shengju Qian, Zixin Zhang 等 15 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-23

### 📄 论文摘要

Interactive video world models are usually improved with more data and more training steps, and each new capability often requires re-running the full pipeline of bidirectional training, teacher-forced training, and DMD. We present SolarWM-Lite, a training framework, and SolarWM-H3-Lite, its 33B camera-controlled world model. For data, we curate 67k clips, under 5% of a 1.43M-clip corpus, balancing event-rich dynamics, aligned audio, and clean camera motion. This reduces FVD by 23% with one-fifth the bidirectional adaptation steps while preserving MiniMax-H3's native audio-video and text-prompted event generation capabilities. For capabilities, we train each LoRA once on the teacher-forced causal model and plug it directly into the distilled 4-step student, adding text-triggered events or scene memory without re-distillation. Experiments show that our bidirectional model ranks first on the short-clip WBench benchmark, and our 4-step student with Memory LoRA ranks first on the long-rollout Orbia benchmark while generating 768p video at 24.4 FPS.

### 🤖 AI 总结

**一句话总结**：Interactive video world models are usually improved with more data and more training steps, and each new capability often requires re-running the full pipeline of bidirectional training, teacher-force...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SolarWM-Lite, Less, More, Interactive, World, Models, video, usually

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39765v1) | [下载PDF](https://arxiv.org/pdf/2612.39765v1.pdf)

---

## [13. ALBUM: Asset Localization By Unified Matching](https://arxiv.org/abs/2612.39740v1)

**作者**：Huachen Gao, Xin Zhang, Youjia Zhang 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-23

### 📄 论文摘要

We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a shared instance representation for asset retrieval and layout estimation. It matches this representation with candidate references to select an asset, then uses the selected asset's canonical references to estimate its layout. Inference requires no per-scene optimization, and scene and asset features can be reused across queries. This reference-based design allows users to replace the asset library at inference time without fine-tuning the model. To train the model, we augment existing datasets with 6,961 curated textured assets and 100K constructed scene layouts. On ALBUM-Bench, our method improves exact-asset recognition over retrieval baselines and layout accuracy over generative and pose-estimation baselines. On Scan2CAD, given ground-truth point prompts and scene-specific CAD candidates, our model achieves 42.7\% class-averaged and 48.4\% instance-averaged alignment accuracy. Qualitative results on Replica, 3D-FRONT, and ScanNet++ further demonstrate generalization to unseen scenes and assets with user-provided libraries. Project page: https://gaohchen.github.io/ALBUM

### 🤖 AI 总结

**一句话总结**：We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a libr...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, ALBUM, Asset, Localization, Unified, Matching, introduce, feed-forward

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39740v1) | [下载PDF](https://arxiv.org/pdf/2612.39740v1.pdf)

---

## [14. Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention](https://arxiv.org/abs/2612.39658v1)

**作者**：Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli 等 4 位作者  
**分类**：cs.CV, cs.AI, cs.IT, cs.LG  
**发布时间**：2026-12-23

### 📄 论文摘要

A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks about the rest. We study amortized completion: from k posed RGB frames, answer whether any 3D point is surface, including points no frame saw. We start with a small encoder that combines views using only their camera poses. Trained to predict unseen views, it locates objects better than raw features with poses when views are few, but its errors stay large, because a pose does not say how far away things are. This motivates our main model, which distils depth from a frozen LiDAR autoencoder, turns each patch into an uncertain 3D point, and lets patches of different views attend to each other when they may be the same place. We train it with questions that can be inferred from the given frames, and a teacher that sees the answers. On held-out ARKitScenes rooms, this training pipeline lifts the VGGT, CUT3R and Point3R architectures from 0.17-0.23 to 0.56 F1 on unseen surface, in every room. Inside the pipeline, our attention recovers more hidden surface than the VGGT and CUT3R mixers, at a cost linear in k.

### 🤖 AI 总结

**一句话总结**：A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks abo...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Seeing, Behind, Frames, Amortized, Scene, Completion, Sparse, Posed

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39658v1) | [下载PDF](https://arxiv.org/pdf/2612.39658v1.pdf)

---

## [15. SPAR: Learning VLM Risk from Structured Peer Agreement](https://arxiv.org/abs/2612.39637v1)

**作者**：Yuyang Liu, Meng Cao, Jian Zhang 等 4 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-23

### 📄 论文摘要

Vision--language models can be confidently wrong, and their confidence scales transfer poorly across architectures and tasks. We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM). Common multi-VLM uncertainty scores compress this evidence into scalar agreement, even though the same mean disagreement can arise when peers agree with one another but oppose the focal answer, or when they disagree among themselves. We introduce SPAR, a Structured Peer-Agreement-based Risk estimator for fixed-focal selective prediction. It decomposes focal disagreement into focal isolation and peer ambiguity, and combines this decomposition with relative peer confidence. Percentile-rank alignment makes continuous features comparable across models and datasets, allowing a single risk scorer to be applied unchanged across different settings. Across five focal VLMs and three multimodal benchmarks, SPAR achieves the best aggregate AURC and consistently outperforms the evaluated peer-based and repeated-sampling alternatives. Under simultaneous model-family and dataset shift, it reduces macro-AURC by 7.05% over the strongest baseline (Consensus Entropy), with gains in every setting, while achieving up to a $10.1\times$ generation-time speedup over the strongest repeated-sampling comparison. Structured peer agreement thus provides a transferable signal for selective VLM prediction. We have released the code at https://github.com/Leo-Yuyang/SPAR.

### 🤖 AI 总结

**一句话总结**：Vision--language models can be confidently wrong, and their confidence scales transfer poorly across architectures and tasks. We study fixed-focal selective prediction, where heterogeneous peers help ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SPAR, Learning, VLM, Risk, Structured, Peer, Agreement, Vision--language

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39637v1) | [下载PDF](https://arxiv.org/pdf/2612.39637v1.pdf)

---

## [16. Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604v1)

**作者**：Zhengxuan Wei, Hanzhuo Huang, Xinghui Li 等 8 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-23

### 📄 论文摘要

Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geometry, physical dynamics, and multi-step planning implicitly into neural weights. As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect or fix. In contrast, our core idea is to shift video editing from pixels to executable 3D scene code. Because code is structured, exact to compute, and the native language of modern LLM coding agents, this interface unlocks long-horizon planning, geometric computation, and physics simulation with no video-editing training. We build a two-loop editing workflow driven by general coding agents. A reconstruction agent first lifts a source video into a reusable 3D scene program. In the inner loop, an editing agent rapidly tests and refines the 3D scene code and edits the first frame as needed, without costly video generation. In the outer loop, the agent evaluates the generated video against the editing instruction and uses visual feedback to guide further revisions in the inner loop. Ours ranks first among general-purpose video editors on all four public benchmarks, which test instruction following, compositional editing, reasoning, and physical consistency.

### 🤖 AI 总结

**一句话总结**：Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geom...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, Video, Editing, Coding, Problem, Videos, via, Scene

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39604v1) | [下载PDF](https://arxiv.org/pdf/2612.39604v1.pdf)

---

## [17. When the Data Pipeline Decides the Architecture: A Controlled Study of Mask Conditioning for Dermoscopic Lesion Classification](https://arxiv.org/abs/2612.39584v1)

**作者**：Anastasia Agafina, Dmitry Ryabtsev, Hadi Saleh 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-23

### 📄 论文摘要

Segmentation-then-classification is a common medical-imaging pipeline, justified in dermoscopy by a documented failure mode: classifiers latch onto background skin, rulers and ink marks instead of the lesion. A predicted mask should suppress those cues, yet the evidence is thin: few mechanisms, single runs, in-distribution data only. We compare twelve ResNet50 configurations: an image-only baseline, nine mask-conditioning mechanisms, and two pre-specified controls (a mask-free attention module, and a variant using the mask only inside augmentation), under two training-corpus configurations, three seeds, one internal and two external test sets, with paired lesion-level bootstrap CIs. Four results follow. First, on a homogeneous corpus, mask conditioning yields no reliable in-distribution gain, and mechanisms that erase image content cost up to 9.0 out-of-distribution AUROC. Second, the mask-free control outperforms the image-only baseline externally with single-source training data (+2.77, 95% CI [+0.99, +4.70]) and underperforms it with externally balanced data (-5.01, [-7.90, -2.42]): the sign of an architectural effect is set by a data-collection decision. Third, that balancing practice, a standard remedy for class imbalance, is invisible internally (-1.08, [-2.52, +0.30]) but costs 17.7 AUROC points externally and raises expected calibration error from 5.8 to 71.8, so any validation-chosen threshold is unusable. Fourth, the best out-of-distribution configurations are not the ones validation selects, and the mechanism it selects is significantly worse than a plain baseline externally; under honest selection, no mask-conditioning gain remains. We report all comparisons performed, distinguish pre-specified contrasts from post-hoc observations, and release the per-image predictions.

### 🤖 AI 总结

**一句话总结**：Segmentation-then-classification is a common medical-imaging pipeline, justified in dermoscopy by a documented failure mode: classifiers latch onto background skin, rulers and ink marks instead of the...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, When, Data, Pipeline, Decides, Architecture, Controlled, Study

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39584v1) | [下载PDF](https://arxiv.org/pdf/2612.39584v1.pdf)

---

## [18. WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578v1)

**作者**：Yuxue Yang, Chenjie Cao, Yisu Zhang 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-23

### 📄 论文摘要

Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile video-diffusion world model unifying precise camera control, flexible view organization, and consistent cross-view synthesis through three designs. First, frame-wise VAE latents and bidirectional joint attention decouple views from sequential clips to compose discrete, continuous, and hybrid layouts in one pass. Second, Rank-Based Rotary Positional Encoding (RankRoPE) replaces frame indices with pose ranks for trajectory smoothness, permutation invariance, and spatial memory across revisits. Third, unified 3D rendering guidance injects point-cloud or 3D Gaussian Splatting (3DGS) priors alongside Plücker rays and camera-only training to preserve generative priors across unobserved and corrupted regions. We further adapt WorldVerse into a 4-step autoregressive variant for streaming, long-horizon exploration. Experiments show that WorldVerse excels in single-image exploration with precise camera control and spatial memory, sparse-view novel view synthesis, and 3DGS enhancement. Our project page is available at https://world-verse.github.io.

### 🤖 AI 总结

**一句话总结**：Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separat...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：WorldVerse, Any, Views, Compose, One, World, Traverse, Generative

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39578v1) | [下载PDF](https://arxiv.org/pdf/2612.39578v1.pdf)

---

## [19. EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS](https://arxiv.org/abs/2612.39566v1)

**作者**：Florian Hahlbohm, Linus Franke, Lukas Radl 等 7 位作者  
**分类**：cs.CV, cs.GR  
**发布时间**：2026-12-23

### 📄 论文摘要

Densification decides where the primitives of a radiance field are spent, yet 3D Gaussian Splatting (3DGS) still places them by heuristics on existing primitives. Error maps show where a reconstruction is wrong, but not at what depth along the pixel rays. Computed tomography (CT) resolves the same ambiguity for X-ray projections by reconstructing a volume from many views. We introduce EViL, a densification method that follows this idea by maintaining a tomographically reconstructed 3D error volume in the loop. The error volume is fitted to the per-pixel training loss of every iteration. Gaussians are then densified according to the error the volume projects onto them and their positional gradients. At equal primitive budgets, EViL improves over 3DGS-MCMC and per-pixel error-aware densification. This in-the-loop reconstruction is enabled by Lagrangian-CT, a new cone-beam CT framework with exact ray integration of ellipsoidal primitives, a sorting-free tile-based differentiable renderer, and a physically-plausible detector model for real scanners. Lagrangian-CT improves on the state of the art on synthetic sparse-view scans in about two minutes per volume. On real scans, it outperforms NeAT by more than 1 dB with sparse views at a quarter of its training time and matches it with limited angles.

### 🤖 AI 总结

**一句话总结**：Densification decides where the primitives of a radiance field are spent, yet 3D Gaussian Splatting (3DGS) still places them by heuristics on existing primitives. Error maps show where a reconstructio...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：EViL, Tomographic, Error-Volume-in-the-Loop, Densification, 3DGS, decides, where, primitives

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39566v1) | [下载PDF](https://arxiv.org/pdf/2612.39566v1.pdf)

---

## [20. When Where Obscures What: Positional Shortcuts in Masked Image Modeling](https://arxiv.org/abs/2612.39544v1)

**作者**：Gabriel Y. Arteaga, Marius Aasan, Athinoulla Konstantinou 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-23

### 📄 论文摘要

Masked image modeling trains visual representations by predicting teacher features at hidden patch locations, but absolute position offers a shortcut that does not require visual content. We show that this shortcut shapes prototype assignments in state-of-the-art self-supervised learning paradigms and influences how the prototype vocabulary is learned. To address this, we introduce a training-time intervention that learns a low-dimensional positional subspace and suppresses its contribution to teacher targets. This reduces positional shortcut learning without restricting the model's access to spatial information. The resulting representations improve semantic and geometric correspondence across viewpoint changes, avoiding the tradeoff observed with post-hoc positional suppression. Controlled translation experiments further reveal that post-hoc suppression leaves correspondences sensitive to absolute position, whereas our approach substantially improves robustness.

### 🤖 AI 总结

**一句话总结**：Masked image modeling trains visual representations by predicting teacher features at hidden patch locations, but absolute position offers a shortcut that does not require visual content. We show that...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：When, Where, Obscures, What, Positional, Shortcuts, Masked, Image

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39544v1) | [下载PDF](https://arxiv.org/pdf/2612.39544v1.pdf)

---

## [21. Variational Imaging with Total Deep Variation: A Foundational Regularizer for Inverse Problems](https://arxiv.org/abs/2612.39524v1)

**作者**：Johannes Hertrich, Erich Kobler, Lisa Krimbacher 等 4 位作者  
**分类**：cs.CV, cs.LG, math.OC  
**发布时间**：2026-12-23

### 📄 论文摘要

Recent reconstruction foundation models such as RAM solve many inverse problems with one feed-forward network, but their objective is implicit and tied to the training operators. Explicit learned regularizers work with any forward model but have lagged behind in performance. We close this gap by extending total deep variation (TDV) to a noise-conditioned smooth energy model and train it on denoising alone with a bilevel scheme. It can be applied to any inverse problem by plugging in the corresponding data term and fitting two scalar hyperparameters, namely the noise level $σ$ and the regularization strength $λ$. With just 1-2M parameters, it is competitive on image restoration tasks, and clearly outperforms recent plug-and-play and end-to-end models on MRI, CT and non-linear problems. Moreover, fine-tuning on noisy measurements with a SURE-based loss improves performance further.

### 🤖 AI 总结

**一句话总结**：Recent reconstruction foundation models such as RAM solve many inverse problems with one feed-forward network, but their objective is implicit and tied to the training operators. Explicit learned regu...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Variational, Imaging, Total, Deep, Variation, Foundational, Regularizer, Inverse

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39524v1) | [下载PDF](https://arxiv.org/pdf/2612.39524v1.pdf)

---

## cs.LG

## [22. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](https://arxiv.org/abs/2612.39741v1)

**作者**：Hongbo Zhao, Fanhu Zeng, Mingkun Yang 等 8 位作者  
**分类**：cs.LG, cs.AI, cs.CL  
**发布时间**：2026-12-23

### 📄 论文摘要

Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates. We show that RLVR task vectors exhibit two properties that are especially important for merging: \textit{(i)} apparent sparsity under low-precision representation, and \textit{(ii)} substantial heterogeneity in update energy across experts. These properties make sparsification-based heuristics unreliable and cause existing spectral methods to impose an uneven, supply-determined allocation of delivered energy, which strongly affects axis-wise recovery after merging. Motivated by this observation, we propose DESA (\textbf{D}elivered-\textbf{E}nergy \textbf{S}pectral \textbf{A}llocation), a spectral merging method that explicitly reallocates expert-level delivered energy while preserving a shared spectral frame. DESA introduces controlled budget equalization across experts together with retention floors that prevent under-allocation to experts whose capabilities are sensitive to reduced budget. Across both language and vision-language RLVR expert pools, DESA consistently outperforms strong baselines in average accuracy and recovery. Our results identify explicit delivered-energy allocation as a key ingredient for merging RL-trained experts. Code has been released at https://github.com/bjzhb666/DESA.

### 🤖 AI 总结

**一句话总结**：Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supe...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：DESA, Delivered-Energy, Spectral, Allocation, Merging, Reinforced, Experts, Model

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39741v1) | [下载PDF](https://arxiv.org/pdf/2612.39741v1.pdf)

---

## [23. Axisymmetry-informed Neural Operators](https://arxiv.org/abs/2612.39725v1)

**作者**：Hao Tang, Jianwei Chen, Jiongyu Zhu 等 5 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-23

### 📄 论文摘要

Spherical neural operators have advanced operator learning on the sphere by exploiting group symmetries, with equivariance and invariance providing powerful inductive biases. However, such transformation laws are limited in characterizing the diverse physical responses. In this work, we explore a complementary principle: directly constructing neural operators from known physical response structures. We instantiate this principle through axisymmetry, a common physical structure in which system responses are organized around a distinguished axis. Starting from an axisymmetric Green's function, we derive its corresponding operator solution, which admits a structured spectral convolution characterized by a preferred axis and Legendre polynomials while retaining grid-invariance. This leads to the proposed Axisymmetry-informed Neural Operator (AsiNO). Across spherical physical dynamics, geophysical prediction and cortical modeling, AsiNO achieves superior operator learning, cross-scale generalization and spherical modeling with substantially improved parameter efficiency. These results demonstrate that physical response structure, beyond group symmetry, provides an effective principle for constructing neural operators on the sphere. The code is publicly available at: https://github.com/haot2025/AsiNO.

### 🤖 AI 总结

**一句话总结**：Spherical neural operators have advanced operator learning on the sphere by exploiting group symmetries, with equivariance and invariance providing powerful inductive biases. However, such transformat...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Axisymmetry-informed, Neural, Operators, Spherical, have, advanced, operator, learning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39725v1) | [下载PDF](https://arxiv.org/pdf/2612.39725v1.pdf)

---

## [24. The Geometry of Action-Induced Change in World Models](https://arxiv.org/abs/2612.39633v1)

**作者**：Yupu Yao, Lu Cheng  
**分类**：cs.LG, cs.RO  
**发布时间**：2026-12-23

### 📄 论文摘要

World models (WMs) for visual planning must retain rich state information to distinguish physical configurations while predicting the effects of thousands of candidate actions efficiently. We show that these two requirements need not share the same dimensionality. Counterfactual simulator probes across four visual control benchmarks reveal that immediate action-induced latent responses are locally low-dimensional even when states are high-dimensional, and that the dominant response subspaces rotate across physical configurations. Motivated by this geometry, we introduce the Locally Linear WM (L$^2$WM), which preserves the full latent state through a residual connection while factoring each transition into a history-conditioned low-rank update subspace and an action-dependent coordinate mixer. This separation lets candidate actions be encoded in parallel without discarding recurrent state updates. Across four benchmarks, L$^2$WM reaches 93.3% average planning success across three seeds, improving on LeWM by 10.0 percentage points while cutting mean planning latency by a factor of 9.66. Holding the learned update subspace fixed along a rollout lowers planning success by 5.9 percentage points and degrades multi-step action ranking. The local geometry of action-induced change thus offers a practical principle for designing fast, accurate WMs.

### 🤖 AI 总结

**一句话总结**：World models (WMs) for visual planning must retain rich state information to distinguish physical configurations while predicting the effects of thousands of candidate actions efficiently. We show tha...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Geometry, Action-Induced, Change, World, Models, WMs, visual

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39633v1) | [下载PDF](https://arxiv.org/pdf/2612.39633v1.pdf)

---

## [25. Finding the Zeitgeist in Time Series Foundation Models](https://arxiv.org/abs/2612.39630v1)

**作者**：Felix Divo, Paul Rabich, Maurice Kraus 等 8 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-23

### 📄 论文摘要

Time series foundation models (TSFMs) achieve strong zero-shot and transfer performance across diverse tasks, yet their internal representations remain poorly understood. Although sparse autoencoders (SAEs) have emerged as a powerful tool for mechanistic interpretability in language and vision models, this has not yet been established with TSFMs. We conduct the first large-scale exploration of their internal representations using SAEs, uncovering sparse features that align with interpretable temporal patterns. Moving beyond only probing for hypothesized concepts, SAEs cast opaque model internals into disentangled, often monosemantic features. To structure their large latent space, we establish Zeitgeist, an unsupervised method for fully automated characterization of individual latent features. Zeitgeist enables creating a characterizing atlas of activating geometries, captions, frequency, locality, and positional affinity, describing the inner workings of TSFMs. We demonstrate Zeitgeist's generality across 9 TSFMs, spanning 3 architectural families, and provide new insights into their systematic differences in representation structure. Moreover, we show that Zeitgeist's internal representations are not only a tool for interpretability but can also be leveraged for targeted interventions on a TSFM's activations, providing a strong foundation for steering downstream applications.

### 🤖 AI 总结

**一句话总结**：Time series foundation models (TSFMs) achieve strong zero-shot and transfer performance across diverse tasks, yet their internal representations remain poorly understood. Although sparse autoencoders ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Finding, Zeitgeist, Time, Series, Foundation, Models, TSFMs, achieve

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39630v1) | [下载PDF](https://arxiv.org/pdf/2612.39630v1.pdf)

---

## [26. Expert Learning and Aggregation for ECG Classification: Accurate Without Pre-training](https://arxiv.org/abs/2612.39629v1)

**作者**：Ya Zhou, Mengyu Duan, Xiangjie Li 等 6 位作者  
**分类**：cs.LG, cs.AI, stat.AP  
**发布时间**：2026-12-23

### 📄 论文摘要

Deep learning has substantially advanced automated electrocardiogram (ECG) analysis, with recent approaches increasingly leveraging large-scale pretraining. However, large-scale pretraining often requires substantial training data and computational resources. In this work, we propose ELA-ECG, a two-stage framework that combines expert learning and aggregation for ECG classification without relying on large-scale pretraining. In the first stage, we develop tailored training strategies for xresnet1d-based ECG models to obtain strong ECG-specific experts. In the second stage, we develop an expert aggregation network that integrates multiple experts using dense and sparse aggregation strategies. Extensive experiments on the PTB-XL and EchoNext benchmarks, comprising 21,799 and 82,543 ECG recordings, respectively, demonstrate the effectiveness of ELA-ECG. The dense variant, with 9.6 million active parameters, achieves state-of-the-art performance among 14 recent methods on six of the seven evaluated multi-label classification tasks, while the sparse variant ranks among the top three methods with approximately 1 million active parameters. These results demonstrate the potential of expert learning and aggregation as an alternative to large-scale pretraining for effective ECG classification.

### 🤖 AI 总结

**一句话总结**：Deep learning has substantially advanced automated electrocardiogram (ECG) analysis, with recent approaches increasingly leveraging large-scale pretraining. However, large-scale pretraining often requ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Expert, Learning, Aggregation, ECG, Classification, Accurate, Without, Pre-training

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39629v1) | [下载PDF](https://arxiv.org/pdf/2612.39629v1.pdf)

---

## [27. Less Precision, Less Forgetting: How Weight Precision Shapes Skill Retention During LLM Fine-Tuning](https://arxiv.org/abs/2612.39602v1)

**作者**：Eran Nahum, Alaa Maalouf  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-23

### 📄 论文摘要

Fine-tuning teaches a language model new skills, but often at the cost of forgetting old ones. Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rates can limit learning, while self-distillation fine-tuning (SDFT) reportedly requires about 2.5 times the FLOPs of supervised fine-tuning (SFT). Moreover, prior studies report substantially different benefits of SDFT: on the same model and task, one reports 11.1 points less forgetting than SFT, while another reports only 0.63 points. Both studies use bfloat16 computation. In this paper, we show that, perhaps surprisingly, the precision used to store the weights, gradients, and optimizer states during fine-tuning can substantially affect forgetting. Specifically, even when using the same precision for computation, storing these quantities in bfloat16 instead of float32 consistently reduced forgetting across all the full SFT configurations we tested, by up to 16.3 points on average, without necessarily compromising accuracy on the new task. A possible explanation is that many computed updates are too small to change the corresponding weights after rounding. We further show that storage precision can have a larger effect on forgetting than the choice of fine-tuning algorithm itself, and can even reverse which algorithm achieves higher accuracy on the new task. Finally, we show that the effect of the learning rate on both learning and forgetting depends on storage precision, suggesting that the two should be tuned jointly. Training precision is not merely an implementation detail. It can change the scientific conclusions we draw about how language models learn and forget.

### 🤖 AI 总结

**一句话总结**：Fine-tuning teaches a language model new skills, but often at the cost of forgetting old ones. Existing approaches to reduce forgetting also come at a cost: low-rank adaptation and small learning rate...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Less, Precision, Forgetting, How, Weight, Shapes, Skill, Retention

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39602v1) | [下载PDF](https://arxiv.org/pdf/2612.39602v1.pdf)

---

## [28. Recovering identifiable principal eigenvectors: sparsity, regularized autoencoders, and independent principal component analysis (part I: linear perspective)](https://arxiv.org/abs/2612.39595v1)

**作者**：Fahdi Kanavati, Lucy Katsnith  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-23

### 📄 论文摘要

Principal component analysis (PCA) is intrinsically connected to linear autoencoders. This connection does not disappear when autoencoders are regularized. In this manuscript, we present a view for understanding regularized autoencoders, including sparse autoencoders, through PCA. This begins with understanding when linear PCA fails to be identifiable. Linear PCA recovers orthonormal principal eigenvectors of the covariance matrix by successively maximizing projected variance, resulting in uncorrelated components. However, when two or more components have equal (or nearly equal) variances, their corresponding eigenvectors are theoretically (and practically) unidentifiable. This identifiability failure stems from linear PCA maximizing statistical independence only up to second order. Dropping this second-order restriction, to seek orthonormal principal eigenvectors that maximize statistical independence, improves identifiability and yields a hybrid of linear PCA and independent component analysis (ICA), which we call independent PCA. Independent PCA explains the underlying mechanism of a class of regularized autoencoders, including sparse autoencoders. Following detailed, illustrated preliminaries on identifiability, PCA, ICA, and autoencoders, we show how and when tied and untied regularized autoencoders perform independent PCA: characterizing their solutions under Gaussian, sub-Gaussian, and super-Gaussian (sparse) source priors, determining identifiability conditions, showing what occurs with misspecified priors, and, from stationary-point analyses, deriving analytical upper bounds on regularization strength, which help determine suitable values to avoid dead features. Experiments confirm the proposed view. Independent PCA reframes regularized autoencoders, including sparse autoencoders, around a fundamental, structure-revealing concept: eigenvectors.

### 🤖 AI 总结

**一句话总结**：Principal component analysis (PCA) is intrinsically connected to linear autoencoders. This connection does not disappear when autoencoders are regularized. In this manuscript, we present a view for un...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Recovering, identifiable, principal, eigenvectors, sparsity, regularized, autoencoders, independent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39595v1) | [下载PDF](https://arxiv.org/pdf/2612.39595v1.pdf)

---

## [29. Trajectory-Adaptive Stopping Rules for Muon and its Variants](https://arxiv.org/abs/2612.39558v1)

**作者**：Liviu Aolaritei, Benjamin Dupuis, Maxime Haddouche 等 4 位作者  
**分类**：cs.LG, math.OC, math.ST, stat.ML  
**发布时间**：2026-12-23

### 📄 论文摘要

We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop. For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly. Viewing each run as a sequential experiment, we construct trajectory-adaptive confidence sequences for this average that allow Muon to stop as soon as a prescribed accuracy can be certified. We allow the update direction to be any fixed measurable function of the momentum matrix, so the results cover SGD with momentum, ideal Muon, and Muon with a fixed number of Newton-Schulz iterations. The guarantees permit predictable stepsizes and momentum weights under either conditionally sub-Gaussian noise or bounded conditional variance. Given valid bounds on smoothness, initial suboptimality, and gradient noise, the confidence sequences can be updated recursively with a fixed number of additional scalars, without additional stochastic gradients or objective evaluations. We further study their behavior for ideal Muon under schedules specified without a target horizon. The expected size of the bounds recovers the known $t^{-1/4}$ decay order up to a logarithmic factor, while their dependence on the observed trajectory permits faster certification. In particular, under the same schedules, the bounds are $\mathcal O(t^{-1/2})$ on trajectories with square-summable stochastic gradient norms. Numerical experiments illustrate the trajectory adaptivity of our confidence sequences, which track changes in the true average gradient norm along individual runs.

### 🤖 AI 总结

**一句话总结**：We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop. For smooth nonconvex objectives, we measure progress by the average gradient no...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, Trajectory-Adaptive, Stopping, Rules, Muon, its, Variants, study

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39558v1) | [下载PDF](https://arxiv.org/pdf/2612.39558v1.pdf)

---

## [30. Provably Unforgettable RL: Formal Guarantees for Mitigating Catastrophic Forgetting in Continual Reinforcement Learning](https://arxiv.org/abs/2612.39528v1)

**作者**：Maksim Anisimov, Matthew Wicker, Francesco Belardinelli  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-23

### 📄 论文摘要

In continual reinforcement learning (CRL), it is often important to reduce the risk of losing the agent's previously acquired skills, commonly known as catastrophic forgetting. Most existing methods attempt to solve this problem with heuristics based on regularisation, replay or policy architecture. Instead, we propose a method which provides formal guarantees for catastrophic forgetting mitigation when training one shared policy without access to old-task data. We introduce Provably Unforgettable Reinforcement Learning (PURL), the first, to our knowledge, CRL approach that certifies the retained performance of RL policies while adapting to new tasks. Our method bridges together policy certification, model uncertainty and locally invariant domain framework. When compared to state-of-the-art methods, PURL achieves a competitive final average performance while exhibiting the lowest average forgetting, in addition to having a formal upper bound on how much the agent can forget.

### 🤖 AI 总结

**一句话总结**：In continual reinforcement learning (CRL), it is often important to reduce the risk of losing the agent's previously acquired skills, commonly known as catastrophic forgetting. Most existing methods a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RL, Provably, Unforgettable, Formal, Guarantees, Mitigating, Catastrophic, Forgetting

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.39528v1) | [下载PDF](https://arxiv.org/pdf/2612.39528v1.pdf)

---

