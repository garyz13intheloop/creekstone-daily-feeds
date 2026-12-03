# arXiv AI 论文日报 | 2026-12-03

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.AI](#csAI) (5 篇)
- [cs.CV](#csCV) (11 篇)
- [cs.LG](#csLG) (12 篇)
- [cs.CL](#csCL) (2 篇)

---

## cs.AI

## [1. Grounded Policy Learning for Computer Use Agents](https://arxiv.org/abs/2612.04357v1)

**作者**：Hyunseo Yang, Byungwoo Jeon, Jinheon Baek 等 4 位作者  
**分类**：cs.AI, cs.CL, cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen. We attribute this behavior to imitation learning on human demonstrations, in which nearly every action has its intended effect. The agent can therefore predict the next action from the instruction and its previous actions without reading the current screen. To address this, we introduce Grounded Policy Learning (GPL), a simple, yet effective reinforcement learning framework that rewards a CUA for actions that match the current screen rather than for actions that are merely plausible for the given task. Specifically, to prevent the agent from earning this reward without reading the screen, GPL first constructs counterfactual state pairs and then trains the agent using the pairs. Each pair keeps the instruction and previous actions the same and contrasts a screenshot and the screen description that the agent writes before acting with a realistic variant. The variant replaces either one sentence of the description with a sentence that describes the previous or next screen, or one interface element in the screenshot with a similar element from another screenshot. We also introduce a new benchmark called CUASense, whose screen sensitivity index measures how much the actions of a CUA change when only the current screenshot is edited. With only 1K AgentNet demonstrations, GPL improves the OSWorld-Verified success rate from 37.6% to 48.0% on Qwen3.5-9B and from 63.6% to 68.3% on UI-Venus-2-9B, while increasing screen sensitivity index from 54.7 to 63.0 on Qwen3.5-9B.

### 🤖 AI 总结

**一句话总结**：Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently tak...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Grounded, Policy, Learning, Computer, Use, Multi-modal, large

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04357v1) | [下载PDF](https://arxiv.org/pdf/2612.04357v1.pdf)

---

## [2. Inferring cognitive profiles with cognition-conditioned deep inverse planning](https://arxiv.org/abs/2612.04336v1)

**作者**：Sounak Banerjee, Deepak Edakkattil Gopinath, Bonnie Yang 等 7 位作者  
**分类**：cs.AI, cs.HC  
**发布时间**：2026-12-02

### 📄 论文摘要

Bounded rationality proposes that humans think and act as best they can given limited cognitive resources. For example, to solve complex problems, people routinely engage in subtasking, in which they chain together solutions to simpler subtasks. But the boundedly rational solution to a task depends on a person's cognitive profile, the individual factors that determine what they find rewarding or cognitively effortful. This makes it hard to use bounded rationality to analyze human behavior in naturalistic tasks, as it requires computing optimal solutions under many different candidate profiles. Our method, cognition-conditioned deep inverse planning (CCDIP), addresses this by training a single hierarchical policy that takes cognitive parameters as input and yields tractable action likelihoods. By inverting this forward model, we can then recover people's subtasking strategies and cognitive profiles from their behavior. In simulation, CCDIP recovers parameters of agents with known profiles. On a new dataset of participants performing a driving task (N = 39, ~345,000 timesteps), CCDIP shows that attentional factors are needed to explain behavior and reveals stable individual differences in cognitive parameters. CCDIP thus offers a route to theory-driven, interpretable cognitive modeling in naturalistic tasks where traditional approaches do not scale.

### 🤖 AI 总结

**一句话总结**：Bounded rationality proposes that humans think and act as best they can given limited cognitive resources. For example, to solve complex problems, people routinely engage in subtasking, in which they ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Inferring, cognitive, profiles, cognition-conditioned, deep, inverse, planning, Bounded

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04336v1) | [下载PDF](https://arxiv.org/pdf/2612.04336v1.pdf)

---

## [3. What Survives Preregistered Testing in Multi-Agent Handoffs?](https://arxiv.org/abs/2612.04274v1)

**作者**：Xiaobo Chen, Genliang Zhu, Ziyuan Wang 等 4 位作者  
**分类**：cs.AI, cs.CL, cs.MA  
**发布时间**：2026-12-02

### 📄 论文摘要

A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own check, yet the merged plan can break the rule: accepted, but wrong. We tested which handoff designs keep such requirements in seven preregistered layers with over 8,000 workflows and nine models, scored exactly with no LLM judge. We varied whether subagents see the full request or a brief, whether they return summaries or structured records, and whether the merger rereads the request. No interface effect held up across task sets. Rereading at merge helped Qwen3-8B on the original tasks (+5.6 points, Holm p = 0.028) but not on fresh tasks (+2.4, p = 0.44). Visibility and handoff-form effects varied across three task sets (I^2 = 86% and 87%). Two early effects came from the instrument: empty summaries and an orchestrator that answered instead of delegating. A replication on five new models, including two GPT-6.1 tiers, added equivalence tests. Every interface contrast (visibility, rereading, handoff form) stayed within +/-10 points for the GPT-6.1 tiers, gpt-oss-20b and Gemma-4-12B. Only GLM-4.7-Flash differed, and only where its outputs hit the length limit. A single agent reading the whole request was the cheapest design for every model, never dominated on quality and cost. With GPT-6.1 it cost under a fifth of any parallel design. Builders should start from a single context and test handoff designs on many task sets.

### 🤖 AI 总结

**一句话总结**：A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Multi-Agent, What, Survives, Preregistered, Testing, Handoffs?, user, tells

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04274v1) | [下载PDF](https://arxiv.org/pdf/2612.04274v1.pdf)

---

## [4. Object persistence under correlated RGB-D misses: a matched-count study of evidence accumulation](https://arxiv.org/abs/2612.04232v1)

**作者**：Abdul Basit, Ahbab Al Mohammad Siddiquee, Muhammad Shafique  
**分类**：cs.AI  
**发布时间**：2026-12-02

### 📄 论文摘要

A robot revisiting a scene must decide whether a previously observed object remains at its remembered location or was simply missed by perception. Consecutive RGB-D misses can share viewpoint, occlusion, and frontend failure modes, so treating them as independent may overstate evidence for departure. We study how repeated misses should update remembered-object belief. Under a common observation and localization model, we compare IID accumulation, redundancy-aware thinning, adaptive detection probability, and two-state Markov reliability. A matched-count stress test fixes scene evolution, route, and miss count while placing 30% of eligible misses either across dispersed frames or in one contiguous run. Because missed frames are not opportunity-matched, the test measures cluster sensitivity rather than a pure order effect. IID has the lowest dispersed-miss NLL (0.841) but incurs a 3.073 cluster penalty. Thinning reduces this penalty to 1.020, while adaptive and Markov models are less cluster-sensitive but fit dispersed misses worse. With the fixed RGB-D frontend and moderate pose error, adaptive detection probability has the lowest observed NLL (1.636), with no resolved Markov improvement. These results show that correlated misses should not automatically count as fresh independent evidence.

### 🤖 AI 总结

**一句话总结**：A robot revisiting a scene must decide whether a previously observed object remains at its remembered location or was simply missed by perception. Consecutive RGB-D misses can share viewpoint, occlusi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Object, persistence, under, correlated, RGB-D, misses, matched-count, study

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04232v1) | [下载PDF](https://arxiv.org/pdf/2612.04232v1.pdf)

---

## [5. Additive write-time verification corrects early-committed visual errors](https://arxiv.org/abs/2612.04227v1)

**作者**：Chenxi He, Pietro Liò  
**分类**：cs.AI  
**发布时间**：2026-12-02

### 📄 论文摘要

An early mistake during decoding can become a premise for later predictions. Subsequent clauses or turns then stay consistent with that mistake even when the source image or text remains in view, so editing finished text leaves dependent spans corrupted. Here we test how commitment timing shapes error cascades and introduce write-time state verification for diffusion and autoregressive models. Controlled interventions show that early wrong claims cause larger downstream errors than late ones, and initial count errors persist across multi-turn dialogues. As words form during decoding, an online monitor flags checkable claims. External verifiers score candidate values and combine them with the generator's commit-step distribution to update the active state before dependent text forms. Across nine 7B-32B vision-language models, write-time verification raises mean count scores by up to 20.7 percentage points. The same systems prevent multi-turn error propagation and extend to text reasoning and constrained generation.

### 🤖 AI 总结

**一句话总结**：An early mistake during decoding can become a premise for later predictions. Subsequent clauses or turns then stay consistent with that mistake even when the source image or text remains in view, so e...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, Additive, write-time, verification, corrects, early-committed, visual, errors

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04227v1) | [下载PDF](https://arxiv.org/pdf/2612.04227v1.pdf)

---

## cs.CL

## [6. What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA](https://arxiv.org/abs/2612.04322v1)

**作者**：Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh 等 5 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-02

### 📄 论文摘要

LLM judges and model agreement are increasingly used as inexpensive substitutes for answer keys, yet it is often unclear what these signals actually measure. We study this question using 19,269 financial QA items whose reference answers can be verified by executing their calculations, together with constructed wrong answers. Five LLM judges score answer support and question determinacy. We find that what a judge sees can change the construct it measures. When the stated answer is visible, a question intended to measure whether the context determines a unique answer also discriminates correct from wrong answers; for the larger tested judges, its normalized wrong-answer discrimination reaches 94-99% of the support question's. Rewording the instruction reduces this effect little, whereas hiding the answer eliminates pairwise discrimination by construction while preserving substantial variation in determinacy scores. We then examine unanimous model-reference disagreements, which agreement-based checks cannot distinguish by definition. On these items, each of four judges, including the generating model judging itself, separates correct from disagreeing items better when scoring the verified reference answer (AUROC 0.64-0.75; 0.80-0.86 on FinQA) than when scoring the model's answer (0.49-0.62), a paired gap of 0.13-0.17. The judges also side with the model against the reference on largely the same items. These results show that repeatability alone does not establish measurement validity and that the judge's information set should be treated as part of the measurement protocol.

### 🤖 AI 总结

**一句话总结**：LLM judges and model agreement are increasingly used as inexpensive substitutes for answer keys, yet it is often unclear what these signals actually measure. We study this question using 19,269 financ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：It, What, Judge, Sees, Decides, Measures, Checking, Training

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04322v1) | [下载PDF](https://arxiv.org/pdf/2612.04322v1.pdf)

---

## [7. Catalytic P systems with one catalyst are computationally complete](https://arxiv.org/abs/2612.04280v1)

**作者**：Petr Sosík  
**分类**：cs.CL, cs.CC, cs.FL  
**发布时间**：2026-12-02

### 📄 论文摘要

We show that catalytic P systems with one membrane and a single catalyst, working in the maximally parallel mode and taking results from halting computations, generate every recursively enumerable set of vectors of natural numbers. This settles a question that has been open since two catalysts were shown to suffice, and it refutes the conjecture that one catalyst is not enough. The proof simulates no zero test. It combines a decrement that blocks on an empty counter, in the spirit of the known simulation of partially blind register machines, with two new ingredients. An object with a non-cooperative rule $U \to UV$ emits one object in every step, so a population of such objects adds its own size to a counter in every step. Two populations that are created together and destroyed with a controlled delay yield an exact product of two counter values. Completeness then follows from the theorem of Matiyasevich, Robinson, Davis and Putnam. As a consequence, it is undecidable whether a P system with one catalyst has a halting computation, and one catalyst is the optimal number.

### 🤖 AI 总结

**一句话总结**：We show that catalytic P systems with one membrane and a single catalyst, working in the maximally parallel mode and taking results from halting computations, generate every recursively enumerable set...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, Catalytic, systems, one, catalyst, computationally, complete, show

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04280v1) | [下载PDF](https://arxiv.org/pdf/2612.04280v1.pdf)

---

## cs.CV

## [8. LoP3R: Long Sequence Panoramic 3D Reconstruction](https://arxiv.org/abs/2612.04356v1)

**作者**：Mungyeom Kim, Jahyeok Koo, Jongmin Lee 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

Panoramic cameras capture the full $360^\circ$ surroundings in a single shot, allowing large environments to be scanned efficiently as long panoramic sequences. Existing methods reconstruct such sequences by projecting each panorama into perspective views and processing them in short chunks with feed-forward geometry transformers. However, they either ignore the fact that views from the same panorama share an optical center and have fixed relative rotations, or exploit it only before optimization, leaving the poses within each chunk unrefined. We propose LoP3R, which incorporates this panoramic structure into global optimization. Its panoramic pose graph represents each panorama as a single node from which the perspective view poses are derived through fixed rotations, so that the structure holds by construction, while the per-view motion estimates serve as edges that jointly refine camera motion. Experiments on multiple benchmarks show that LoP3R achieves state-of-the-art accuracy with high computational efficiency and consistent gains across reconstruction backbones.

### 🤖 AI 总结

**一句话总结**：Panoramic cameras capture the full $360^\circ$ surroundings in a single shot, allowing large environments to be scanned efficiently as long panoramic sequences. Existing methods reconstruct such seque...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, LoP3R, Long, Sequence, Panoramic, Reconstruction, cameras, capture

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04356v1) | [下载PDF](https://arxiv.org/pdf/2612.04356v1.pdf)

---

## [9. Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354v1)

**作者**：Chaoyue Song, Tianshi Cao, Kangxue Yin 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

Extending video reshooting from general scenes to object interactions requires preserving contact, motion, and object state across viewpoints. However, existing synchronized multi-view datasets offer limited coverage of interaction dynamics under diverse camera trajectories. We present Rover for interaction-preserving video reshooting. Our approach distills interaction and dynamics priors from a pretrained video generator through ObjAlive, a collection of 13.5K filtered videos produced via image-to-video generation. The collection covers contact-rich manipulation, fluid motion, deformation, topology changes, articulation, and appearance changes. We combine it with synchronized multi-view and real single-view videos to fine-tune a video diffusion model conditioned on source videos and target-view warps. Blinded four-way human evaluation favors Rover, which receives 71.6% and 63.6% of interaction-fidelity votes on held-out human-object interaction and robotic manipulation videos, respectively. Among the compared methods, Rover also achieves the best source-output consistency (MEt3R) in both domains and the best hand-pose consistency (PA-MPJPE) on human-object videos. These results indicate generalization to robotic manipulation without robot-specific fine-tuning. A controlled, step-matched ablation demonstrates the benefit of ObjAlive for preserving contact and non-rigid dynamics.

### 🤖 AI 总结

**一句话总结**：Extending video reshooting from general scenes to object interactions requires preserving contact, motion, and object state across viewpoints. However, existing synchronized multi-view datasets offer ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Rover, Interaction-Preserving, Video, Reshooting, Extending, general, scenes, object

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04354v1) | [下载PDF](https://arxiv.org/pdf/2612.04354v1.pdf)

---

## [10. ActiveBench: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait](https://arxiv.org/abs/2612.04350v1)

**作者**：Liming Kuang, Yordanka Velikova, Luca Collorone 等 6 位作者  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-02

### 📄 论文摘要

Active 3D reconstruction has advanced quickly, yet most methods are developed and compared under favorable assumptions about the environment, sensing, and the clock: scenes are static with known bounds, camera poses and depth are provided, and budgets omit in-place rotation or planning time. However, in deployment, how a method spends its time matters as much as how it selects views. We introduce ActiveBench, a simulation benchmark with unknown scene bounds, explicit sensing contracts, dynamic distractors and a shared live clock. The world, sensors, and drone remain active during compute, turn, and flight. To show this setting can be solved without privileged inputs, we introduce RAUM, to our knowledge the first RGB-IMU-only active reconstruction reference system that plans while it flies. Across 648 flights with identical compute and time budgets, RAUM achieves the highest average PSNR and scene coverage, despite baselines receiving ground-truth poses and depth. Its thinking overhead is 7-98$\times$ lower than that of the prior methods.

### 🤖 AI 总结

**一句话总结**：Active 3D reconstruction has advanced quickly, yet most methods are developed and compared under favorable assumptions about the environment, sensing, and the clock: scenes are static with known bound...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：ActiveBench, Benchmarking, Indoor, Active, Reconstruction, World, Does, Not

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04350v1) | [下载PDF](https://arxiv.org/pdf/2612.04350v1.pdf)

---

## [11. Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding](https://arxiv.org/abs/2612.04349v1)

**作者**：Woojeong Jin, Ho-Deok Jang, Inwoong Lee 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

Understanding motion and evolving spatial relationships in 3D remains challenging for multimodal large language models (MLLMs). 3D trajectories provide explicit motion evidence for such 4D understanding, but from whose motion and which perspective should MLLMs see? Our controlled study shows that providing world coordinate trajectories yields only limited gains in 4D question answering (QA). Expressing the same motion from the perspective aligned with the question, however, substantially improves the performance. This finding motivates Quartet4D, a framework that constructs and learns to use question-aligned relative trajectories for 4D QA. Its grounding module identifies the target and required perspective for trajectory construction, while Trajectory-QA MLLM uses the resulting motion evidence to answer questions. Experiments on DSI-Bench and VLM4D demonstrate consistent improvements over geometry-enhanced models. These gains show that expressing motion directly from the question's perspective helps MLLMs learn to digest 3D trajectory evidence more effectively for 4D QA.

### 🤖 AI 总结

**一句话总结**：Understanding motion and evolving spatial relationships in 3D remains challenging for multimodal large language models (MLLMs). 3D trajectories provide explicit motion evidence for such 4D understandi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Seeing, Motion, Right, Perspective, Improving, MLLMs, Question-Aligned, Relative

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04349v1) | [下载PDF](https://arxiv.org/pdf/2612.04349v1.pdf)

---

## [12. TTT-Drive: Test-Time Scene Memory for Feed-Forward Dynamic Urban Reconstruction](https://arxiv.org/abs/2612.04347v1)

**作者**：Duochao Shi, Weijie Wang, Donny Y. Chen 等 8 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

Feed-forward reconstruction of urban driving scenes must aggregate synchronized multi-camera observations over long temporal horizons while preserving moving traffic participants. Existing methods often rely on global cross-view attention, whose quadratic cost becomes prohibitive for long driving clips. We present TTT-Drive, a local-to-global framework tailored to this structure: views synchronized at each timestep first exchange spatial evidence, and the resulting features are then aggregated into a TTT fast-weight memory. This hierarchy bounds explicit attention while enabling long-range temporal aggregation. To model motion, we separate static and dynamic Gaussians, propagate dynamic instances using object-motion cues, and apply dynamic-region and temporal-warp supervision. On long-horizon nuScenes and zero-shot Waymo and Argoverse 2 evaluations, TTT-Drive outperforms the evaluated baselines in full-image and dynamic-region quality while remaining feasible at horizons where several attention-based methods run out of memory. Our project page: https://aim-uofa.github.io/TTT-Drive/

### 🤖 AI 总结

**一句话总结**：Feed-forward reconstruction of urban driving scenes must aggregate synchronized multi-camera observations over long temporal horizons while preserving moving traffic participants. Existing methods oft...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：TTT-Drive, Test-Time, Scene, Memory, Feed-Forward, Dynamic, Urban, Reconstruction

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04347v1) | [下载PDF](https://arxiv.org/pdf/2612.04347v1.pdf)

---

## [13. Native Autoregressive Few-step Video Diffusion Model](https://arxiv.org/abs/2612.04334v1)

**作者**：Haoyu Wu, Weiyang Jin, Sijin Chen 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

We study whether we can train a native autoregressive video generation model without bidirectional pretraining. Video is a causal visual representation for temporal evolution, yet the common practice of training autoregressive video generators starts from a bidirectional pretrained model, requiring an additional ODE-init stage to bridge the gap between bidirectional and AR models, yielding suboptimal performance. Our method introduces (1) multi-step autoregressive video pretraining with an independent KV writer and Decoupled Muon optimizer for faster convergence and better performance; and (2) Causal Score Distillation (CSD) that removes the need for a bidirectional score model in few-step distillation. For image-to-video generation on UCF-101, our NAR consistently outperforms the bidirectional model by 21.5% and bidirectional-teacher-forcing training by 24.2% in FVD. Evaluated on VBench text-to-video generation, our NAR outperforms Wan2.1-1.3B and MAGI-1-4.5B, and is comparable to Causal Forcing. To the best of our knowledge, we present the first complete native autoregressive video pipeline from pretraining to few-step distillation, achieving high-quality, few-step video generators.

### 🤖 AI 总结

**一句话总结**：We study whether we can train a native autoregressive video generation model without bidirectional pretraining. Video is a causal visual representation for temporal evolution, yet the common practice ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, We, Native, Autoregressive, Few-step, Video, Model, study

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04334v1) | [下载PDF](https://arxiv.org/pdf/2612.04334v1.pdf)

---

## [14. AfterMath: Predicting 3D World Motion from Human and Robot Actions](https://arxiv.org/abs/2612.04328v1)

**作者**：Suyu Ye, Yash Jangir, Tianmin Shu 等 4 位作者  
**分类**：cs.CV, cs.AI, cs.RO  
**发布时间**：2026-12-02

### 📄 论文摘要

Anticipating how the world will respond to our actions is a central aspect of physical intelligence. We study this problem through action-conditioned 3D point trajectory prediction: given an initial image, its 3D pointmap, and a sequence of intended human or robot motions, we predict how points in the scene will move. We present AfterMath, which repurposes a pretrained video diffusion backbone to forecast these trajectories in a single forward pass, without iterative denoising. On a single RTX PRO 6000 Blackwell, AfterMath forecasts 21 future frames in one second, with peak GPU memory usage of 8.7 GB. We represent actions through the 3D surface geometry of human hands and robot arms, providing a common geometric input across embodiments. To predict the motion of objects over time, we jointly predict point displacement, velocity, and acceleration, with motion-aware supervision and consistency constraints among these predictions. We evaluate this formulation on human interaction videos and demonstrations from five robot embodiments. On out-of-distribution human evaluations, AfterMath improves dynamics quality (DQS) by 53.3% over state-of-the-art methods. It also reaches comparable dynamics quality with 4.6x fewer training epochs on the human benchmark. Finally, we translate human gestures performed without an object into predicted object trajectories that guide robot execution across five real-world manipulation tasks.

### 🤖 AI 总结

**一句话总结**：Anticipating how the world will respond to our actions is a central aspect of physical intelligence. We study this problem through action-conditioned 3D point trajectory prediction: given an initial i...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, AfterMath, Predicting, World, Motion, Human, Robot, Actions

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04328v1) | [下载PDF](https://arxiv.org/pdf/2612.04328v1.pdf)

---

## [15. SparkStreamer: A unified acceleration framework for streaming audio-visual generation](https://arxiv.org/abs/2612.04263v1)

**作者**：Yuxi Liu, Zhengyang Huang, Haiming Sun 等 14 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

MiniMax-H3, a 33B diffusion model, generates video with stereo sound at a quality smaller models cannot match, but it renders whole clips offline, and its weights do not fit on a consumer card. SparkStreamer is a unified acceleration framework for streaming audio-visual generation: it turns the frozen H3 into a model that generates video and stereo sound chunk by chunk (0.7 s of 24 fps video per 5-latent chunk, 4 denoising steps), from text, a first frame and a camera trajectory, for 20 s video generation. Sparse attention and MXFP8 quantization enter the pipeline as training stages, each placed where streaming makes it learnable, so the released model is the accelerated model. A 20 s rollout generates 22.0x faster than native H3 on four H200 GPUs (33.0 s DiT, 14.6 fps); on four consumer RTX 5090 GPUs without NVLink, a 20 s rollout of the Stage-5 model finishes end to end in 96.62 s (23.3x faster than 50-step native H3 at 2,250 s) with constant per-chunk latency, and a single RTX 5090 runs this full 33B audio-visual model, finishing a 6.6 s request in 126.7 s within 29.1 GiB.

### 🤖 AI 总结

**一句话总结**：MiniMax-H3, a 33B diffusion model, generates video with stereo sound at a quality smaller models cannot match, but it renders whole clips offline, and its weights do not fit on a consumer card. SparkS...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SparkStreamer, unified, acceleration, framework, streaming, audio-visual, generation, MiniMax-H3

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04263v1) | [下载PDF](https://arxiv.org/pdf/2612.04263v1.pdf)

---

## [16. OrthoSLAM: Aerial Localization and Mapping without a Surface Model](https://arxiv.org/abs/2612.04261v1)

**作者**：Oussema Dhaouadi, Dominik Muhle, Nick Alexander Hübner 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

Accurate six-degree-of-freedom localization is essential for unmanned aerial vehicle navigation when satellite positioning is unreliable. Prior work has addressed this problem by matching live images against geographically referenced orthophotos. Co-registered digital surface models (DSMs) provide height-aligned 3D anchor positions that enable perspective-n-point camera localization. Misaligned, coarse, inaccurate, or out-of-date DSM data can corrupt this camera localization. We propose OrthoBA, a sliding-window bundle adjustment estimator that jointly estimates georeferenced camera poses and landmark heights without a DSM. We examine weak tilt constraints on flat ground and show how inertial and relative altitude measurements can constrain both orientation and vertical drift. We then build OrthoSLAM on top of this back end and sensor constraints to enable online localization and sparse mapping, using the orthophoto as the sole reference map. With an approximate initial pose, the system achieves near-meter horizontal accuracy and higher joint pose recall than all baselines without a DSM input across 10 synthetic and 26 real flights. With OrthoSLAM, we extend aerial localization and sparse mapping to areas without a high-resolution surface model.

### 🤖 AI 总结

**一句话总结**：Accurate six-degree-of-freedom localization is essential for unmanned aerial vehicle navigation when satellite positioning is unreliable. Prior work has addressed this problem by matching live images ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：OrthoSLAM, Aerial, Localization, Mapping, without, Surface, Model, Accurate

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04261v1) | [下载PDF](https://arxiv.org/pdf/2612.04261v1.pdf)

---

## [17. Beyond Text Scripts: MMScript for Evidence-Grounded Video-to-Multimodal-Script Generation](https://arxiv.org/abs/2612.04244v1)

**作者**：Yujiao Shen, Yitian Hu, Linfan Dai  
**分类**：cs.CV  
**发布时间**：2026-12-02

### 📄 论文摘要

We introduce Video-to-Multimodal-Script, a multimodal understanding task that converts narrative videos into structured scripts with visual evidence. Each script combines scenes, shots, character actions, and speaker-attributed dialogue with character and scene reference images aligned by identity and time. We build MMScriptBench, a human-verified benchmark of 849 instances from 10 works spanning short dramas, comic dramas, and feature films, totaling 24.28 hours, to evaluate content accuracy, grounding, and media evidence quality. We develop a construction pipeline that uses past-episode context and provides supervision for MMScriptor, a model for direct multimodal-script prediction. MMScriptor improves over its Seed-2.0-Lite backbone by 7.43 Overall points. With shared reference media, MMScript-conditioned reconstructions are preferred over those produced using a recent video-to-script baseline in 72.9% of pairwise comparisons. MMScript-derived supervision also improves subject fidelity and motion smoothness in video generation.

### 🤖 AI 总结

**一句话总结**：We introduce Video-to-Multimodal-Script, a multimodal understanding task that converts narrative videos into structured scripts with visual evidence. Each script combines scenes, shots, character acti...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, Beyond, Text, Scripts, MMScript, Evidence-Grounded, Generation, introduce

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04244v1) | [下载PDF](https://arxiv.org/pdf/2612.04244v1.pdf)

---

## [18. Synchro: Learning a Unified Video World Model with View-Time Autoregression](https://arxiv.org/abs/2612.04228v1)

**作者**：Zun Wang, Yicong Hong, Chongjian Ge 等 9 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-02

### 📄 论文摘要

Single-player, multi-player, and source-video-based world exploration share a common challenge in modeling and managing observation context across views and time. We introduce Synchro, a video world model that unifies these settings through view-time autoregression. Synchro generates one video chunk of any view at a time, conditioned on a shared memory of all given and generated observations. This formulation facilitates joint learning of single- and multi-view generation, using shared context to maintain long-term consistency and cross-view synchronization. To support open-domain learning, we construct SyncOpenVid by re-rendering real-world videos into synchronized multi-view groups. We further introduce sparse view-time attention for efficient memory retrieval and marginal distribution matching distillation, which enables learning a many-view student from a two-view teacher. Together, these allow Synchro to generate up to four views in real time from open-domain images or videos over long rollouts, with only a 1.3B backbone. The same model also supports applications such as sparse-view and panorama-based exploration, joint first- and third-person generation, and out-of-sight dynamics. Synchro matches or outperforms recent models in memory consistency, cross-view synchronization, and camera control. Strong length extrapolation also emerges, as Synchro sustains consistent 60-second single-view rollouts despite training on clips of up to 20 seconds.

### 🤖 AI 总结

**一句话总结**：Single-player, multi-player, and source-video-based world exploration share a common challenge in modeling and managing observation context across views and time. We introduce Synchro, a video world m...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Synchro, Learning, Unified, Video, World, Model, View-Time, Autoregression

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04228v1) | [下载PDF](https://arxiv.org/pdf/2612.04228v1.pdf)

---

## cs.LG

## [19. FLIP: Fast and Accurate Global Lipschitz Estimation for Large Feedforward Networks](https://arxiv.org/abs/2612.04353v1)

**作者**：Hongbo Chen, Zihao Ren  
**分类**：cs.LG, cs.AI, math.OC  
**发布时间**：2026-12-02

### 📄 论文摘要

The Lipschitz constant of neural networks is widely used in robustness, control, generalization bounds, and training stability. As modern neural networks continue to scale, existing methods for Lipschitz estimation are either very time-consuming or overly loose. In this work, we focus on both fast and accurate Lipschitz estimation for large feedforward neural networks. We first reformulate the well-known semidefinite program (SDP) framework into an explicit recursive form, and introduce a key theoretical result, bound backpropagation: the SDP objective has upper and lower bounds that can be propagated backward along the recursive computation graph and depend only on partial variables. Leveraging this property, we decompose the original SDP into a sequence of small subproblems, each minimizing a combination of upper and lower bounds over partial variables. We prove that each subproblem is one-dimensional and convex, enabling fast solution via the secant method. Finally, we present the full FLIP algorithm and its complexity, yielding fast and tight Lipschitz estimation for large feedforward networks. Experiments on both randomly generated and trained networks show that FLIP improves speed and tightness by several orders of magnitude over prior methods, giving the tightest Lipschitz estimates for 100M-parameter networks in seconds. Our code is available at: https://github.com/hongboc616/FLIP.

### 🤖 AI 总结

**一句话总结**：The Lipschitz constant of neural networks is widely used in robustness, control, generalization bounds, and training stability. As modern neural networks continue to scale, existing methods for Lipsch...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：FLIP, Fast, Accurate, Global, Lipschitz, Estimation, Large, Feedforward

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04353v1) | [下载PDF](https://arxiv.org/pdf/2612.04353v1.pdf)

---

## [20. Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts](https://arxiv.org/abs/2612.04348v1)

**作者**：Adolfo Gonzalez, Victor Parada  
**分类**：cs.LG, cs.AI, cs.CE  
**发布时间**：2026-12-02

### 📄 论文摘要

Multi-horizon demand forecasting presents challenges related to temporal accuracy and cumulative demand volume estimation, even when forecasts are already available. This study proposes Double Conditioning Architecture (DCA), a hybrid and modular neural architecture designed to refine existing forecasts through double conditioning, volumetric adjustment, and deviation control relative to an external predictive signal. The evaluation involved nine heterogeneous datasets, three temporal partitions, and a twelve-period forecasting horizon, considering three neural configurations: DNN- LSTM-DCA, TCN-Transformer-DCA, and TSMixer-TimeXer-DCA. The initial predictive signal was obtained using Overall Weighted Average (OWA) selection. Performance was assessed using Global Relative Accuracy (GRA), an indicator of agreement between cumulative forecasted and observed demand volumes, together with WAPE and sMAPE. The results showed consolidated descriptive improvements in GRA and statistically significant aggregate reductions in WAPE and sMAPE, although performance varied across demand characteristics. These findings support the potential of DCA as an extensible architecture for refining multi-horizon forecasts. Its design allows predictive signals generated by different forecasting methods to be incorporated through conditioned neural mechanisms and controlled volumetric corrections.

### 🤖 AI 总结

**一句话总结**：Multi-horizon demand forecasting presents challenges related to temporal accuracy and cumulative demand volume estimation, even when forecasts are already available. This study proposes Double Conditi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Double, Conditioning, Architecture, Hybrid, Neural, Approach, Refining, Multi-Horizon

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04348v1) | [下载PDF](https://arxiv.org/pdf/2612.04348v1.pdf)

---

## [21. Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition](https://arxiv.org/abs/2612.04323v1)

**作者**：Teun van der Weij, Paul M. Schindler, Joschka Braun 等 7 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-02

### 📄 论文摘要

Why do some model traits become more common during RL training, and which training pressures drive these changes? Identifying the training pressures that make misaligned traits more common is crucial to develop principled interventions that address the root cause. We introduce Trait Selection Decomposition (TSD), a formal framework that describes these training pressures quantitatively. Quantitative measurements offer common ground for comparing and testing the qualitative arguments that currently dominate the discussion on how trait rates change. We empirically verify TSD across RL pipelines and models up to $\sim$50B parameters, finding it successfully describes measured changes in trait rates. Based on TSD, we predict that increasing RL diversity at fixed compute strengthens the training pressure toward strategies that transfer well across environments, such as reward-seeking, even though the reinforcement within each environment stays the same. TSD holds the potential to serve as a foundation for a principled understanding of RL dynamics that predicts how trait rates change during RL training. However, much work remains to be done: beyond the RL diversity scaling trend, TSD has not resulted in non-trivial discoveries or insights into how RL shapes trait rates. To make ambitious progress on RL dynamics, we invite researchers from a wide range of backgrounds to contribute, both by developing TSD and by exploring other approaches.

### 🤖 AI 总结

**一句话总结**：Why do some model traits become more common during RL training, and which training pressures drive these changes? Identifying the training pressures that make misaligned traits more common is crucial ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, RL, Toward, Science, Dynamics, Introducing, Trait, Selection

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04323v1) | [下载PDF](https://arxiv.org/pdf/2612.04323v1.pdf)

---

## [22. Generative Curriculum Learning](https://arxiv.org/abs/2612.04319v1)

**作者**：Animesh Jha, Karthik Mohan, Haakon Mongstad 等 9 位作者  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-02

### 📄 论文摘要

Curriculum learning, training on data in a defined order rather than at random, has been frustratingly inconsistent for LLM pretraining despite its intuitive appeal, success in reinforcement learning, and ubiquity in human and animal learning environments. We start by implementing representative curriculum methods to confirm the inconsistency. We find, for example, that a method that helps by 6 percentage points (pp) on one corpus hurts by the same amount on another, and only uniform sampling is robust to the choice of corpus. This leads us to identify a shortcoming of existing curriculum methods: they take the corpus as given and impose an order over it. We argue that this puts the cart before the horse. An arbitrary corpus that was never designed to be progressive may not contain the material a model needs at each stage or the signals required to create a curriculum. We sidestep this problem by turning to synthetic data, which allows us to write the curriculum directly into the data. We define this as generative curriculum learning. In generative curriculum learning, we specify a progression of stages first, and then generate the data for each stage. We demonstrate its efficacy first in math, in which we rewrite math problems using a curriculum of grade level difficulty for grades 1 through 7. Training in grade order beats uniform sampling of the same data by 3-6 pp on GSM8K and MATH-500 pass@8 at both 0.6B and 1.7B parameters. We find that this holds across domains, from mathematics to code. Our results suggest that generating data with an explicitly designed progression is a promising, underexplored axis for curriculum research in LLM pretraining.

### 🤖 AI 总结

**一句话总结**：Curriculum learning, training on data in a defined order rather than at random, has been frustratingly inconsistent for LLM pretraining despite its intuitive appeal, success in reinforcement learning,...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Generative, Curriculum, Learning, training, data, defined, order, rather

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04319v1) | [下载PDF](https://arxiv.org/pdf/2612.04319v1.pdf)

---

## [23. AeroPartBench: Error Dilution and Cancellation in the Evaluation of Neural Aerodynamics](https://arxiv.org/abs/2612.04313v1)

**作者**：Peiyu Zang, Chenheng Xu, Yixin Zhu  
**分类**：cs.LG  
**发布时间**：2026-12-02

### 📄 论文摘要

Neural aerodynamic predictors are ranked by whole-surface error. Surface averaging gives small components little weight (error dilution), and force integration cancels opposing local errors (error cancellation). A low global error can therefore conceal poor local predictions. We evaluate nine predictors on each of DrivAerStar and DrivAerML, scoring vehicle components on the original simulation surface and separating drag errors into net, regional, and cellwise levels. Across these evaluations, wheel-pressure root-mean-square error (RMSE) on the median vehicle is 21% to 79% higher than over its whole surface. On DrivAerML, only 4.3% to 17.3% of the cellwise absolute drag error remains in the net drag error. We then use the diagnosed pressure error as a training target. For adapted Transolver and PointNet on 1400 DrivAerStar test vehicles, wheel guidance lowers wheel-pressure error by 2.58% to 2.86% and wheel-force error by 3.68% to 4.97% relative to a control that raises the pressure weight over the whole surface. Force is used only for evaluation in this comparison. We also test wheel guidance on six released architectures and ask whether the predicted wheel-load difference between two similar designs is more accurate. On DrivAerML, the two adapted models reduce wheel-force error using weights selected on DrivAerStar. Regional scores show where errors concentrate, how they enter forces, and whether targeted training corrects them.

### 🤖 AI 总结

**一句话总结**：Neural aerodynamic predictors are ranked by whole-surface error. Surface averaging gives small components little weight (error dilution), and force integration cancels opposing local errors (error can...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, AeroPartBench, Error, Dilution, Cancellation, Evaluation, Neural, Aerodynamics

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04313v1) | [下载PDF](https://arxiv.org/pdf/2612.04313v1.pdf)

---

## [24. Grab, Drop, Glue: Formalizing Deep Learning's Data Flows](https://arxiv.org/abs/2612.04311v1)

**作者**：Vincent Abbott, Gioele Zardini  
**分类**：cs.LG, math.CT  
**发布时间**：2026-12-02

### 📄 论文摘要

Deep learning models implement a mathematical function. Simple enough -- but these functions behave in a manner not found in other fields of mathematics, complicating a mathematical analysis. Functions are broadcast over additional axes, load parameters, save values for backpropagation, and in some cases have random aspects and are hence better described as Markov processes. Components are modules, and their composition captures all these dynamics at once. Indeed, models exhibit additional atypical data transfer dynamics, reusing values and even employing LIFO tapes as in UNets. This packaged, heterogeneous, modular form of deep learning components is critical for developing a perspective which captures and optimizes processes such as backpropagation. In this work, we introduce the heterogeneous taped category to capture these dynamics formally, bringing us closer to developing a mathematically tractable form of deep learning models.

### 🤖 AI 总结

**一句话总结**：Deep learning models implement a mathematical function. Simple enough -- but these functions behave in a manner not found in other fields of mathematics, complicating a mathematical analysis. Function...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Grab, Drop, Glue, Formalizing, Deep, Learning's, Data, Flows

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04311v1) | [下载PDF](https://arxiv.org/pdf/2612.04311v1.pdf)

---

## [25. Cost-Dependent Decision Thresholds for Blocking Suspicious Transactions with Machine Learning](https://arxiv.org/abs/2612.04292v1)

**作者**：Milton Alejandro Cuervo Ramirez, Oswald David Gutierrez Cortina, Diego Alejandro Rendon Suaza 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-02

### 📄 论文摘要

The cost of approving a fraudulent transaction depends on its amount, whereas blocking and reviewing it entails an administrative expense that is also incurred for legitimate purchases. This asymmetry motivated a comparison between the fixed 0.5 cutoff, Bayes Minimum Risk (BMR), and a cost-weighted decision tree on the IEEE-CIS Fraud Detection dataset. The experiment used 432 features and selected LightGBM from eight configurations by means of two internal temporal training windows. Its Platt calibrator was fitted on early validation data, and the policies were subsequently evaluated, without refitting, on 84,233 later transactions containing 2,960 frauds. BMR achieved the lowest overall cost in all six hypothetical administrative scenarios. With a review cost of 10 USD, it reduced the total cost by 50.16\% relative to the fixed cutoff and captured 77.79\% of the fraudulent amount, while intervening on 7.91\% of legitimate transactions. This economic improvement is explained by the balance between avoided losses and additional reviews, although the probabilistic quality of Platt calibration did not retain on the test set the improvement observed during validation. The findings support an amount-dependent decision rule under the adopted cost matrix, while their scope remains conditioned by the assumption of ideal intervention, the hypothetical administrative costs, and the historical consultation of aggregated labels from the final period.

### 🤖 AI 总结

**一句话总结**：The cost of approving a fraudulent transaction depends on its amount, whereas blocking and reviewing it entails an administrative expense that is also incurred for legitimate purchases. This asymmetry...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Cost-Dependent, Decision, Thresholds, Blocking, Suspicious, Transactions, Machine, Learning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04292v1) | [下载PDF](https://arxiv.org/pdf/2612.04292v1.pdf)

---

## [26. Free energy of single-layer neural networks: General bounds beyond convexity and an exact Gaussian-mixture formula](https://arxiv.org/abs/2612.04281v1)

**作者**：Francesco Camilli, Pierluigi Contucci, Federica Gerace 等 4 位作者  
**分类**：cs.LG, cond-mat.dis-nn, math.PR, stat.ML  
**发布时间**：2026-12-02

### 📄 论文摘要

We derive variational upper bounds on the free entropy of single-layer neural networks trained on Gaussian inputs, as the number of examples and weights grow in fixed proportion. The bounds cover bounded Lipschitz losses, including nonconvex losses, and hold uniformly over all deterministic weight priors supported on a sphere. By dividing weight space into thin shells, we extend the bounds to product priors and remove the radius cutoff under a tail condition. For Gaussian-mixture classification with convex losses and confined log-concave product priors, the new upper bound matches the lower bound from our August 2026 preprint. This gives an exact formula for the limiting free energy and yields training and test errors under the stated assumptions on the variational optimizers.

### 🤖 AI 总结

**一句话总结**：We derive variational upper bounds on the free entropy of single-layer neural networks trained on Gaussian inputs, as the number of examples and weights grow in fixed proportion. The bounds cover boun...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Free, energy, single-layer, neural, networks, General, bounds

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04281v1) | [下载PDF](https://arxiv.org/pdf/2612.04281v1.pdf)

---

## [27. PRiCE: A Two-Expert Hybrid Model for Outage Forecasting over Sensor Networks](https://arxiv.org/abs/2612.04273v1)

**作者**：Shourya Bose, Tomas Kaljevic, Yu Zhang  
**分类**：cs.LG, cs.AI, eess.SP  
**发布时间**：2026-12-02

### 📄 论文摘要

We study weather-induced power outage forecasting as inference over a heterogeneous sensor network, in which spatially distributed outage sensors aggregate customer interruptions and a separate meteorological sensor network supplies weather covariates. The aggregated outage counts are zero-inflated and bursty, and on this task recurrent baselines and autoregressive baselines with weather inputs are often outperformed by a trivial predictor that returns zero on every time step. We propose PRiCE (Persistence and Residual Cluster-Expert), a two-stage architecture that exploits the sensor-network structure of the problem along two complementary directions. An autoregressive backbone for each sensor captures its temporal dynamics, and a gradient-boosted residual regressor pools weather information within behavioral clusters of sensors. The cluster expert is aggregated with the persistence value via a shifted geometric mean, motivated by the heavy-tailed conditional distribution of the outage counts. On Michigan and California outage datasets, PRiCE improves on multiple comparable models on both root-mean-squared error and mean absolute error in every experiment.

### 🤖 AI 总结

**一句话总结**：We study weather-induced power outage forecasting as inference over a heterogeneous sensor network, in which spatially distributed outage sensors aggregate customer interruptions and a separate meteor...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：PRiCE, Two-Expert, Hybrid, Model, Outage, Forecasting, over, Sensor

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04273v1) | [下载PDF](https://arxiv.org/pdf/2612.04273v1.pdf)

---

## [28. Superlog Photon 1.0: Matching Frontier LLM Accuracy in Log Anomaly Detection at 65,000x Lower Latency on CPU](https://arxiv.org/abs/2612.04258v1)

**作者**：Arseniy Shishaev, Nicolò Magnante  
**分类**：cs.LG  
**发布时间**：2026-12-02

### 📄 论文摘要

As AI-assisted development accelerates code churn, log templates and failure modes evolve too quickly for supervised anomaly detectors, which break down on unseen systems. 7B-8B LLM-based detectors transfer better but are too slow and expensive to run on GPUs over high-volume log streams, and existing cross-system methods rely on offline warm-up splits rather than adapting live. Meanwhile, LLM agents can now act as automated alert investigators that return triage feedback online, letting a fast CPU first-stage model catch novel faults from day one while keeping investigator calls low.   We present Superlog Photon 1.0 (Photon), a CPU-first log anomaly detection model built for this two-stage triage loop on unseen systems with no offline warm-up. Photon pairs a compact 33.4M-parameter text encoder for zero-shot scoring with lightweight online adaptation from investigator feedback and simple window-level signals.   Evaluated online from the first log line across 29.7 million log lines from four unseen systems (BGL, Liberty, Spirit, Thunderbird), with each model trained only on the other three, Photon achieves 0.9894 Mean F1 (0.9871 +/- 0.0018 across 3 seeds), 0.9813 Mean Recall, and 0.23% mean window false discovery rate, at 0.068-0.103 ms per 100-line window on a single CPU core (10x-85x faster than LSTM/MoE baselines). Versus escalating every unseen template to an investigator, Photon cuts calls 39.5x (6,011 to 152, filtering 98.3% of benign templates); versus Claude Opus with verdict caching, it matches F1 (0.9894 vs. 0.9893) with 3.65x fewer investigator calls and 65,700x lower steady-state per-window latency. On identical chronological 50/50 splits, Photon reaches 0.9809 Mean F1 (0.63% FDR) at a 1% query budget and 0.9824 at 2%, outperforming reproduced LogMoE (0.4747 at 1%) and LogAction (0.8568 at 2%), and achieves 0.9800 F1 (0.20% FDR) on the LogAction 20-line BGL split.

### 🤖 AI 总结

**一句话总结**：As AI-assisted development accelerates code churn, log templates and failure modes evolve too quickly for supervised anomaly detectors, which break down on unseen systems. 7B-8B LLM-based detectors tr...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Superlog, Photon, Matching, Frontier, Accuracy, Log, Anomaly

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04258v1) | [下载PDF](https://arxiv.org/pdf/2612.04258v1.pdf)

---

## [29. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation](https://arxiv.org/abs/2612.04257v1)

**作者**：Benjamin Holzschuh, Cristiana Diaconu, Yann Dreze 等 368 位作者  
**分类**：cs.LG, physics.comp-ph  
**发布时间**：2026-12-02

### 📄 论文摘要

Explicit finite-element analysis is the main tool for assessing crash safety in vehicle development. Simulations reduce the need for physical crash tests, but they remain expensive. A single full-vehicle run takes hours or days on hundreds to thousands of CPU cores, and tens of thousands of virtual crash tests are needed before a new vehicle reaches production. AI models that approximate the solver output in seconds rather than hours would enable engineers to accelerate this development cycle by orders of magnitude. We introduce \emph{Crashtral}, the first foundation model for frontal full-vehicle crash simulation. It generalizes across vehicles and across their variations in shape, materials, and part thicknesses. As with large language models, this generalization is unlocked by data and scale. We train on the largest crash dataset to date, with 55k simulations (40k for pretraining), and find that generalization emerges as the model grows: with enough capacity, a single Crashtral model outperforms per-vehicle specialists at equal compute. Crashtral is based on the \emph{Armadillo} architecture, a novel multi-scale transformer using geodesic patches, which advances the accuracy--compute Pareto frontier beyond previous state-of-the-art architectures. In industrial settings, AI models are limited by data. Each new vehicle or mesh resolution requires new simulations to train on. On meshes ten times finer than in pretraining, close to industrial fidelity, fine-tuning Crashtral reaches 3\% relative error with $18\times$ fewer simulations than training from scratch. The more vehicle designs Crashtral is pretrained on, the more data-efficient fine-tuning becomes, opening a scalable path toward crash simulation models for industrial use.

### 🤖 AI 总结

**一句话总结**：Explicit finite-element analysis is the main tool for assessing crash safety in vehicle development. Simulations reduce the need for physical crash tests, but they remain expensive. A single full-vehi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Crashtral, Foundation, Model, Full-Vehicle, Crash, Simulation, Explicit, finite-element

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04257v1) | [下载PDF](https://arxiv.org/pdf/2612.04257v1.pdf)

---

## [30. Machine Learning-Based Prediction of MaaS Availabilities for Sustainable, Intermodal Mobility](https://arxiv.org/abs/2612.04245v1)

**作者**：Uwe Zeltmann, Bastian Leferink, Reinhard Herzog 等 8 位作者  
**分类**：cs.LG, cs.HC  
**发布时间**：2026-12-02

### 📄 论文摘要

This paper presents an approach to scalable machine learning (ML)-based data fusion and prediction of shared mobility, and its use in intermodal trip planning, to achieve highly reliable routing for sustainable, intermodal mobility options. The developed ML model is able to predict the availability of shared mobility vehicles in a mobility as a service (MaaS) setting, at fine spatial and temporal resolutions to within one or several meters of walking distance. This detailed prediction enables the use in intermodal trip planning, which combines trips between shared vehicles (bikes, e-scooters) and classical means of public transportation, such as buses, trams and trains. For these combinations, the predicted availability of a shared vehicle at downstream legs of the trip is a crucial component in finding reliable combinations.   The paper presents the findings of the practical implementation of a system using real available data in the city of Karlsruhe, using this data for ML-based predictions, and using these predictions in intermodal trip planning in the mobile KVV.regiomove routing app. It shows how these ML-based predictions can be trained in a scalable way that enables use by a wide range of operators, how these predictions can be used in intermodal trip planners, and how the GBFS data standard was extended to enable communicating such predictions. Finally, we present the results of a large-scale study on how ML-based predictions can support convenience in the use of intermodal mobility, showing a high overall acceptance of the developed intermodal routing across different user groups.

### 🤖 AI 总结

**一句话总结**：This paper presents an approach to scalable machine learning (ML)-based data fusion and prediction of shared mobility, and its use in intermodal trip planning, to achieve highly reliable routing for s...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Machine, Learning-Based, Prediction, MaaS, Availabilities, Sustainable, Intermodal

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.04245v1) | [下载PDF](https://arxiv.org/pdf/2612.04245v1.pdf)

---

