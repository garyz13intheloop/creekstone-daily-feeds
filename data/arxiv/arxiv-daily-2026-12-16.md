# arXiv AI 论文日报 | 2026-12-16

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (16 篇)
- [cs.LG](#csLG) (5 篇)
- [cs.AI](#csAI) (8 篇)
- [cs.CL](#csCL) (1 篇)

---

## cs.AI

## [1. Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science](https://arxiv.org/abs/2612.24873v1)

**作者**：Chen Jin, Kexin Xu, Hossein A. Rahmani 等 26 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and have limited ability to reliably accumulate capability from their own experience. This challenge is particularly prominent in biomedical science, where feedback is often missing, noisy or delayed, and where apparently plausible analytical decisions may only be shown to be incorrect through later independent or experimental validation. An agent must therefore decide what to keep from its experience before knowing whether it was correct. Here we introduce a new class of self-improving AI agent, which we call DiME (Distilled Memory Evolution) agents. DiME agents come equipped with an external memory coupled with a fixed language model. The external memory continually evolves and is distilled through experience enabling the agents to improve given scientific experience without model retraining or correct-answer labels. On BioMysteryBench's open-ended bioinformatics problems on real data, a DiME agent built on Claude Opus 5.5 reaches 85.6%, above the best leaderboard entry, and one built on DeepSeek V4.1 Flash rises from 67.8% to 76.7%. Gains hold on six further benchmarks, and memory transfers between agents. In Crohn's disease, principles learned on practice tasks change how a DiME agent analyses a published study's unseen data, and blinded experts prefer its interpretations to those made without DiME. Most drug targets it nominates keep their direction of change in an independent cohort of over 3,000 patients. With readable, checkable memory, DiME agents could accumulate methodology in biomedical and other sciences where confirmation comes late.

### 🤖 AI 总结

**一句话总结**：Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigatio...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Memory-Enabled, Achieve, Continual, Improvement, Biomedical, Science, Scientific

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24873v1) | [下载PDF](https://arxiv.org/pdf/2612.24873v1.pdf)

---

## [2. Don't Restart the Loop: Carrying State in Looped Diffusion Language Models](https://arxiv.org/abs/2612.24815v1)

**作者**：Emmanouil Angelis, Tobias Höppe, Vincent Pauline 等 5 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Looped diffusion language models combine masked diffusion, which unmasks a sequence over many denoising steps, with looped transformers, which apply the same block of layers several times. They iterate along two axes, over denoising steps and over loop iterations within each step, and along each, more iterations buy quality at the cost of speed. In their standard form, however, both axes meet the same bottleneck: only the partially unmasked sequence passes from one denoising step to the next, while the final hidden states and predictions at the positions that stay masked, and the state of the loop, are discarded. Carries relieve this bottleneck by passing the discarded state on to the next step: horizontal carries, developed for non-looped models, pass on the final hidden states or predictions, and a vertical carry starts the next step's loop from where the previous one ended. Our main goal is to study the two carries separately and, above all, in combination, which the doubly iterative nature of looped diffusion models makes natural. To obtain models suited to evaluating carries on challenging generative tasks, we first compare looped and non-looped models trained from scratch in the standard language-modeling setting at up to 1.3B parameters. As for autoregressive models, looping improves likelihood and every downstream task, most of all math and reasoning. We find that horizontal carries improve quality when denoising steps are many and that the vertical carry lets the model loop less; together, on unconditional generation and on mathematical reasoning (GSM8K), they give the best quality at a lower cost per denoising step.

### 🤖 AI 总结

**一句话总结**：Looped diffusion language models combine masked diffusion, which unmasks a sequence over many denoising steps, with looped transformers, which apply the same block of layers several times. They iterat...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, Don't, Restart, Loop, Carrying, State, Looped, Language

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24815v1) | [下载PDF](https://arxiv.org/pdf/2612.24815v1.pdf)

---

## [3. Dissecting Selective Control of Factual Attributes in Vision Language Models](https://arxiv.org/abs/2612.24796v1)

**作者**：Shaveen Silva, Ilampoornan Raguparan, Ovindu Atukorala 等 5 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Vision-language models recall factual attributes of visually represented entities, yet how these attributes are organised in their internal representations remains unclear. We study this organisation through disentanglement: whether one attribute can be controlled independently of the entity's other attributes. We introduce VADIS, a diagnostic benchmark that evaluates interpretability methods by whether an intervention changes the target attribute, preserves the others, and preserves the model's identification of the original entity. Across a range of methods, Distributed Alignment (DAS) performs best, with selective control rising through the early layers and peaking at intermediate depth across attributes. An independent measure of attribute enrichment shows that disentanglement peaks once enrichment has saturated, indicating that attributes become separately controllable once written into the representation. Finally, DAS subspaces trained separately on visual and textual entities transfer across modalities above pathway-specific random baselines but below native performance with a mean causal retention of 24%. These results show that factual attributes become selectively controllable at intermediate layers, with the subspaces supporting this control partly shared between image and text modalities.

### 🤖 AI 总结

**一句话总结**：Vision-language models recall factual attributes of visually represented entities, yet how these attributes are organised in their internal representations remains unclear. We study this organisation ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Dissecting, Selective, Control, Factual, Attributes, Vision, Language

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24796v1) | [下载PDF](https://arxiv.org/pdf/2612.24796v1.pdf)

---

## [4. VisualReasoningGym: Adaptive and Verifiable RLVR Datasets for Compositional Reasoning Across Scientific and Natural Images](https://arxiv.org/abs/2612.24740v1)

**作者**：Ashkan Mirzaei, Ximing Lu, Muhammad Khalifa 等 9 位作者  
**分类**：cs.AI, cs.CL, cs.CV, cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

We experimentally identify a limitation of static visual datasets for training multimodal reasoning models with RLVR: each image stays tied to a fixed question that provides learning signal only for some models, and only until they master it. Yet the same images and their annotations can support questions that recover that signal and increase the complexity of the reasoning task. We argue that visual datasets should be represented as a generative process over images, annotations, and reasoning operations, with questions generated during training at the policy's learning frontier, and during evaluation at increasing difficulty until the model fails. We instantiate this vision in VisualReasoningGym, a framework that repurposes existing datasets into adaptive, verifiable RLVR datasets that connect perception to reasoning. It samples atomic visual tasks per image as individual questions and composes their answers using parametric reasoning programs, ranging from algebraic expressions and recurrences to combinatorials. The model must answer each visual question from the image and carry out the reasoning operation on its own answers to get the final answer. Rollout feedback adjusts compositional difficulty dynamically. We evaluate VisualReasoningGym as (1) a source of on-policy RL training data and (2) a benchmark to measure compositional proficiency. During evaluation, even the best of 7 frontier models completes 8 difficulty levels of our benchmark on only 71.4% of images. During training, continuing RLVR from Qwen3-VL-8B raises held-out accuracy by +17.9 points and pass@5 compositional proficiency from 4.68 to 6.07 of 8 levels (within the range of the frontier models evaluated zero-shot). The gains transfer to 11/14 external benchmarks and to another model family, Nemotron-Omni (+7.6 accuracy points).

### 🤖 AI 总结

**一句话总结**：We experimentally identify a limitation of static visual datasets for training multimodal reasoning models with RLVR: each image stays tied to a fixed question that provides learning signal only for s...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：VisualReasoningGym, Adaptive, Verifiable, RLVR, Datasets, Compositional, Reasoning, Across

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24740v1) | [下载PDF](https://arxiv.org/pdf/2612.24740v1.pdf)

---

## [5. Leveraging Lifelong Learning for Automated Vehicles with Biological Intelligence: Paradigm and Validation in Motion Forecasting](https://arxiv.org/abs/2612.24736v1)

**作者**：Zirui Li, Yunlong Lin, Haohan Yang 等 6 位作者  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Deep neural networks (DNNs) have been widely adopted in automated vehicles (AVs) due to the strong capability in modeling complex and multi-modal information. Because traffic environments evolve continuously, DNNs deployed in AVs typically need to be fine-tuned on newly collected data to maintain and improve performance. However, such continual updates often cause the model to progressively overwrite previously learned knowledge, a phenomenon known as catastrophic forgetting. This challenge induces a fundamental trade-off between memory stability, to retain past knowledge, and learning plasticity, to efficiently adapt to new information. To address the stability-plasticity dilemma, this paper proposes a new paradigm for leveraging lifelong learning in AVs with biological intelligence, termed BioMeM. It is inspired by the hippocampal circuit in neuroscience, where pattern separation encourages diverse, non-overlapping memory representations, and pattern completion retrieves task-relevant memories to enable rapid adaptation through complementary learning. BioMeM is validated on motion forecasting using the INTERACTION dataset spanning three countries. Experimental results demonstrate that BioMeM achieves a better trade-off between stability and plasticity, significantly mitigating forgetting in past tasks while improving forecasting performance in newly encountered ones. These findings offer a practical direction for improving post-deployment performance of DNN-based intelligent transportation systems.

### 🤖 AI 总结

**一句话总结**：Deep neural networks (DNNs) have been widely adopted in automated vehicles (AVs) due to the strong capability in modeling complex and multi-modal information. Because traffic environments evolve conti...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Leveraging, Lifelong, Learning, Automated, Vehicles, Biological, Intelligence, Paradigm

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24736v1) | [下载PDF](https://arxiv.org/pdf/2612.24736v1.pdf)

---

## [6. T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents](https://arxiv.org/abs/2612.24730v1)

**作者**：Yuming Zhuang, Chuyu Fang, Yiqi Tong 等 6 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Retrieving a relevant procedural memory does not guarantee that adding it will help a search agent. On the wrong question, a strategy that worked elsewhere can mislead the agent and hurt accuracy. We present T$^2$-Cache (Twin-Trajectory Cache), a selective memory framework that estimates both expected gain and downside risk before inserting a memory. For each query, it scores the top-five retrieved procedures and either inserts at most one safe procedure or skips memory altogether (abstains). Offline, T$^2$-Cache trains a small two-head selector for each frozen search agent using 90,000 matched with-card and without-card rollouts. At deployment, both the acting model and the memory bank stay frozen, with no reinforcement learning and no extra test-time rollouts. Across four multi-hop benchmarks, T$^2$-Cache raises Macro EM over no-memory Search-R1 from 25.1% to 32.0% on 3B and from 32.5% to 38.1% on 7B. Compared with coverage-matched Contextual Risk, it adds +1.26 and +1.99 Macro EM while lowering union harm from 3.0% to 2.4% on 3B and from 2.8% to 2.1% on 7B. These results show that deciding when to use a retrieved procedure is just as important as finding it.

### 🤖 AI 总结

**一句话总结**：Retrieving a relevant procedural memory does not guarantee that adding it will help a search agent. On the wrong question, a strategy that worked elsewhere can mislead the agent and hurt accuracy. We ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, T$^2$-Cache, Selective, Procedural, Memory, Intervention, Search, Retrieving

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24730v1) | [下载PDF](https://arxiv.org/pdf/2612.24730v1.pdf)

---

## [7. NL2KS: Generating Kripke Structures from Natural Language](https://arxiv.org/abs/2612.24695v1)

**作者**：Andrea Capone, Angelo Ciaramella, Francesco Noviello 等 5 位作者  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Model checking can verify a system only against a formal model of it, and besides state explosion a second obstacle comes earlier: writing that model from an informal description is still a manual, error-prone step. We study whether large language models (LLMs) can take over this step, and how to measure it exactly: a model checker cannot tell whether a model is the one a text describes, but bisimulation with a reference model can. We introduce NL2KS, a benchmark of 3{000 explicit descriptions paired with Kripke structures from five domains, with 2 to 28 states and six difficulty levels, correct by construction and automatically checked against the text. LLMs answer in a canonical text that a deterministic parser turns into a Kripke structure, compared with the ground truth by bisimulation up to the renaming of propositions, with no human or LLM judge. On two domains unseen in training and with few-shot prompts, a 9B model fine-tuned with QLoRA reaches 92.4% bisimilar answers, against 57.0% before fine-tuning and 79.6\% for Gemini~3.5 Flash-Lite: it is significantly better than Gemini, not significantly different from a 31B model in most fine-tuning runs, and below the strongest model we evaluate, a 27B. The remaining errors concentrate on structures larger than any training example and on the most indirect descriptions.

### 🤖 AI 总结

**一句话总结**：Model checking can verify a system only against a formal model of it, and besides state explosion a second obstacle comes earlier: writing that model from an informal description is still a manual, er...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：NL2KS, Generating, Kripke, Structures, Natural, Language, Model, checking

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24695v1) | [下载PDF](https://arxiv.org/pdf/2612.24695v1.pdf)

---

## [8. DataAmbigBench: Benchmarking Ambiguity-Aware Reasoning in Data Analytics](https://arxiv.org/abs/2612.24662v1)

**作者**：Ruyu Li, Qiuyuan Huang, Yifan Wang  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Large language models (LLMs) increasingly serve as natural-language interfaces for data analytics, yet real-world queries are often underspecified. Different interpretations can change numerical values, reverse signs, alter rankings, or lead to contradictory business and scientific conclusions. For example, "profit" may mean gross profit or net income, while "Community Board 1" may refer to different boards depending on the borough. We introduce DataAmbigBench, a benchmark for ambiguity-aware reasoning in data analytics. Our main evaluation uses 1,600 ambiguous queries from eight real-world source subsets spanning financial statements and tables, business transactions, encyclopedic documents, public-opinion surveys, federal statutes, and city service records. Each query is paired with a data context (tables, documents, or statutory text), a gold ambiguity dimension, interpretations that resolve the ambiguity, and condition-specific answers, yielding 4,462 interpretation-answer pairs. The eight ambiguity dimensions are metric definition, temporal, unit, name, perspective, legal scope, event status, and geography. DataAmbigBench supports ambiguity detection, condition-given answer generation, and end-to-end ambiguity resolution. We evaluate five models from the GPT, Gemini, and Claude families. When given the resolving condition, the models achieve mean accuracies of 83.4% to 94.6% across the eight subsets. In the open end-to-end setting, models receive no explicit hint that a query may be ambiguous. The rate at which they return answers for multiple interpretations ranges from 18.0% to 62.9% across models. On matched model-query pairs, mean answer-only recall is 74.86% in the hinted setting and 46.30% in the open setting.

### 🤖 AI 总结

**一句话总结**：Large language models (LLMs) increasingly serve as natural-language interfaces for data analytics, yet real-world queries are often underspecified. Different interpretations can change numerical value...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：DataAmbigBench, Benchmarking, Ambiguity-Aware, Reasoning, Data, Analytics, Large, language

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24662v1) | [下载PDF](https://arxiv.org/pdf/2612.24662v1.pdf)

---

## cs.CL

## [9. LadderTox: Selective Context Acquisition for Data-Minimizing Inference in AI-Assisted Moderation](https://arxiv.org/abs/2612.24710v1)

**作者**：Yining Wang, Luwei Xiao, Stephan Linzbach 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-15

### 📄 论文摘要

Moderating comments on video-sharing platforms is challenging because their meaning may depend on the parent video. Providing additional context for every decision increases the amount of user-generated content processed without consistently improving agreement with human judgments. We formulate context-dependent moderation as a selective context acquisition problem over three nested evidence levels: comment text, text with parent-video metadata, and text with metadata and a thumbnail. We introduce LadderTox, a benchmark of 2,600 YouTube comments with 15,900 human judgments and 39,000 responses from five open-weight multimodal models. We develop two routing methods: a Value Router that learns from individual human annotations when additional context can improve agreement, and a Peer Disagreement Gate that uses a second model to guide evidence acquisition without determining the final label. Our results show that (1) parent-video context changes human judgments in both directions and can reverse earlier interpretations; (2) metadata improves agreement with human judgments across all five models, whereas thumbnails help some models and hurt others; and (3) on held-out samples, the Value Router improves agreement over a learned baseline router by 0.78 percentage points while reducing metadata acquisition and the average number of model calls. The Peer Disagreement Gate improves agreement by 3.60 percentage points over a baseline that acquires context when the moderating model reports ambiguity, but requires more contextual information and model calls. These findings establish selective context acquisition as a basis for evidence-aware, data-minimizing, and auditable AI-assisted moderation.

### 🤖 AI 总结

**一句话总结**：Moderating comments on video-sharing platforms is challenging because their meaning may depend on the parent video. Providing additional context for every decision increases the amount of user-generat...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LadderTox, Selective, Context, Acquisition, Data-Minimizing, Inference, AI-Assisted, Moderation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24710v1) | [下载PDF](https://arxiv.org/pdf/2612.24710v1.pdf)

---

## cs.CV

## [10. Characterization and Fast Simulation of Geometric Distortions in Low-Field MRI for Machine Learning Applications](https://arxiv.org/abs/2612.24881v1)

**作者**：Tonmoy Hossain, Alexandra Grace Roberts, Mark Olchanyi 等 22 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Low-field (LF) MRI could expand neuroimaging access through reduced costs and infrastructure requirements, including portable bedside systems. Learning-based analysis can help overcome limited resolution and signal-to-noise ratio, but supervised training often requires aligned high-field references. Geometric distortions compromise this alignment and confound morphometry. Machine learning has the potential to disentangle these effects but requires representative training data (distortion fields) beyond generic deformation augmentation. Here we introduce a fast, data-driven distortion simulator informed by phantom measurements across LF systems and sites. Empirical radial profiles of distortion based on bending energy define a spatially weighted Gaussian prior over B-spline coefficients, enabling on-the-fly GPU generation of dense fields in 0.86 $\pm$ 0.08 ms without repeated factorization. Coupling this model with anatomy-conditioned synthesis generates distorted-undistorted training pairs with known correspondences across contrasts and resolutions. We evaluate the simulator for high- to low-field registration to obtain aligned references for supervised LF learning. Across two independent cohorts, distortion simulation reduces average symmetric surface distance (ASSD) along the external anatomical surface by 9-13% relative to training without it, while our registration model achieves 16-39% lower ASSD and 30-40$\times$ lower bending energy than pretrained SynthMorph. Potential applications include longitudinal registration separating biological change from distortion, segmentation, quantitative morphometry, and cross-scanner generalization.

### 🤖 AI 总结

**一句话总结**：Low-field (LF) MRI could expand neuroimaging access through reduced costs and infrastructure requirements, including portable bedside systems. Learning-based analysis can help overcome limited resolut...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Characterization, Fast, Simulation, Geometric, Distortions, Low-Field, MRI

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24881v1) | [下载PDF](https://arxiv.org/pdf/2612.24881v1.pdf)

---

## [11. RePair: Mining Multi-Directional Regional Preferences from Imperfect Pairs](https://arxiv.org/abs/2612.24868v1)

**作者**：Junchao Yi, Rui Zhao, Fengda Zhang 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Post-training plays a crucial role in advancing generative models, yet acquiring reliable reward signals is costly and sparse.Conventional approaches evaluate an entire image with a global reward, implicitly assuming that artifacts are evenly distributed. However, modern text-to-image models usually produce localized failures rather than global degradation.To supervise local errors, recent preference construction heavily rely on manually designed contrasts, which inherently assume that all regional preferences point toward a target image, imposing a restriction we term the unidirectional preference constraint. Instead, we explore a different source of supervision by leveraging the intrinsic stochasticity of text-to-image models, where local successes and failures are often mixed, formalizing this rich signal as multi-directional regional preferences.Building on this insight, we introduce RePair, which transforms cross-generation variance into reliable regional supervision.First, correlated sampling creates candidate images where global structures remain aligned while local differences are preserved.Second, visual grounding directly mines verified regional preferences without requiring artificial editing. Finally, we optimize each regional relation independently using a signed, region-normalized objective, allowing a single image pair to simultaneously provide multiple preference directions. Extensive experiments on FLUX.2 and Ideogram 4 demonstrate that RePair, trained on only 5K automatically mined pairs, achieves substantial improvements across compositional benchmarks.

### 🤖 AI 总结

**一句话总结**：Post-training plays a crucial role in advancing generative models, yet acquiring reliable reward signals is costly and sparse.Conventional approaches evaluate an entire image with a global reward, imp...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RePair, Mining, Multi-Directional, Regional, Preferences, Imperfect, Pairs, Post-training

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24868v1) | [下载PDF](https://arxiv.org/pdf/2612.24868v1.pdf)

---

## [12. MELT: Unifying Light, Mechanics, and Heat for Realistic Visual Simulation from and over Images](https://arxiv.org/abs/2612.24867v1)

**作者**：Qianfan Shen, Chih-Hao Lin, Shenlong Wang  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

We present a unified framework for reconstructing and simulating thermo-mechanical-radiative phenomena from real-world images and videos, such as ice cream melting under sunlight. Prior works either rely on synthetic assets or fail to capture coupled heat transfer and phase-change dynamics. Our method addresses these challenges through two key innovations: (1) integrating thermo-mechanical-radiative interactions into the Material Point Method (MPM) for joint physical-visual simulation, and (2) reconstructing and inverting thermal and mechanical attributes (e.g., temperature, viscosity) directly from visual observations. This framework enables realistic, controllable, and physically grounded simulations of thermal processes. Experiments across synthetic and real-world data show superior visual fidelity and physical realism over existing approaches.

### 🤖 AI 总结

**一句话总结**：We present a unified framework for reconstructing and simulating thermo-mechanical-radiative phenomena from real-world images and videos, such as ice cream melting under sunlight. Prior works either r...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MELT, Unifying, Light, Mechanics, Heat, Realistic, Visual, Simulation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24867v1) | [下载PDF](https://arxiv.org/pdf/2612.24867v1.pdf)

---

## [13. UDeLA: Uncertainty-Guided Deformation Learning Under Appearance Changes](https://arxiv.org/abs/2612.24865v1)

**作者**：Tonmoy Hossain, Juan Eugenio Iglesias, Miaomiao Zhang  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Learning diffeomorphic deformations from image pairs assumes anatomical correspondence, an assumption violated by tumor growth, infiltration, and resection. Identifying regions of absent correspondence is itself uncertain due to ill-defined pathological boundaries, potentially inducing spurious deformations and compromising surrounding anatomical alignment. Existing methods either jointly estimate appearance and geometric changes without explicit correspondence guidance or rely on deterministic segmentations that disregard boundary uncertainty. We propose UDeLA, an uncertainty-guided framework for learning diffeomorphic deformations under substantial pathological appearance changes. Within a unified probabilistic formulation, we first develop a dual-decoder architecture that jointly estimates pathological appearance uncertainty and uncertainty-conditioned velocity fields. Then we design a correspondence-aware regularizer that suppresses unreliable alignment and constrains local deformations through surrounding tissue motion. To facilitate learning under uncertain pathological boundaries, we develop an anatomy-aware generative model that simulates diverse lesion morphologies, associated mass effects, and boundary diffuseness for contrast-agnostic training. Experiments on BraTSReg demonstrate that UDeLA reduces peritumoral landmark errors by 4-21% relative to VoxelMorph, DIRAC, and MetaMorph without folding, while synthesis-augmented training achieves the highest OOD anatomical Dice on both BraTSReg and BraTS.

### 🤖 AI 总结

**一句话总结**：Learning diffeomorphic deformations from image pairs assumes anatomical correspondence, an assumption violated by tumor growth, infiltration, and resection. Identifying regions of absent correspondenc...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：UDeLA, Uncertainty-Guided, Deformation, Learning, Under, Appearance, Changes, diffeomorphic

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24865v1) | [下载PDF](https://arxiv.org/pdf/2612.24865v1.pdf)

---

## [14. JODY: Joint Dynamic Actor Graph and Scene Reconstruction](https://arxiv.org/abs/2612.24861v1)

**作者**：Filippo Ghilotti, Lili Gao, Julian Ost 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Dynamic scene reconstruction requires the reconstruction and tracking of dynamic objects. The first must aggregate observations of each actor over time while tracking determines which observations are fused, where the actor is placed and when it should be visible. This factorization is fragile: fragmented identities, missing actor states, and biased poses split observations of the same actor across multiple assets, blur dynamic objects, and let image reconstruction optimize an incorrect actor graph. Since reconstruction can be used to correct the tracks that determine the scene factorization, the two problems should be solved jointly. We therefore introduce Joint Dynamic Actor Graph and Scene Reconstruction (JODY), a method that jointly reconstructs dynamic Gaussian scenes and optimizes their actor graphs. JODY treats input $3$D tracks as hypotheses of latent physical actors rather than fixed supervision. It consolidates compatible track fragments into persistent actor roots and uses renders to verify associations, optimize temporally coupled trajectories, and recover missing lifecycle states. Across noisy human tracks, controlled corruptions, and automatically generated pseudo-tracks, JODY improves dynamic PSNR by over 4dB, recovers 42.6% of missing observations, reduces translation and yaw errors by 47.6% and 68.0%, and improves identity consistency by 51.3 IDF1 points. JODY thus enables scalable dynamic reconstruction without assuming reliable actor graphs.

### 🤖 AI 总结

**一句话总结**：Dynamic scene reconstruction requires the reconstruction and tracking of dynamic objects. The first must aggregate observations of each actor over time while tracking determines which observations are...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：JODY, Joint, Dynamic, Actor, Graph, Scene, Reconstruction, requires

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24861v1) | [下载PDF](https://arxiv.org/pdf/2612.24861v1.pdf)

---

## [15. Thinking with Whole Slide Images: Learning to Reason through Interactive Exploration](https://arxiv.org/abs/2612.24837v1)

**作者**：Jiuhan Zhou, Yanyan Huang, Peixiang Huang 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Reasoning over gigapixel whole-slide images (WSIs) requires acquiring diagnostic evidence across spatial locations and magnifications, while using each observation to decide what to inspect next. Existing WSI multimodal systems rely largely on fixed slide representations, predefined inspection workflows, or separate navigation modules, leaving evidence acquisition outside the learned reasoning policy. We introduce WholeSight, a framework that turns gigapixel WSIs into interactive training environments, enabling a single multimodal agent to learn evidence acquisition and reasoning jointly. Its spatially grounded, two-level interface supports question-guided regional search and observation-conditioned local inspection at higher magnification. The same environment supports supervised fine-tuning on tool-use trajectories followed by online reinforcement learning through the agent's own interactions, using task feedback without manually annotated regions. Across 2,956 questions spanning ten evaluation settings, WholeSight achieves 54.13% overall accuracy, outperforming the strongest evaluated WSI system of comparable scale by 11.10 percentage points. Adaptive inspection outperforms advance-planned inspection by 6.06 points, and the learned policy improves over its original backbone across every evaluation, including slides from outside the TCGA training cohort.

### 🤖 AI 总结

**一句话总结**：Reasoning over gigapixel whole-slide images (WSIs) requires acquiring diagnostic evidence across spatial locations and magnifications, while using each observation to decide what to inspect next. Exis...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Thinking, Whole, Slide, Images, Learning, Reason, through, Interactive

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24837v1) | [下载PDF](https://arxiv.org/pdf/2612.24837v1.pdf)

---

## [16. Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video](https://arxiv.org/abs/2612.24835v1)

**作者**：Pingxin Ku, Runze Lv, Siyuan Chen 等 6 位作者  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-15

### 📄 论文摘要

Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal desynchronization. We present Anneal, a unified egocentric video annotator built by parameter-efficient adaptation of a single frozen Cosmos 3 Mixture-of-Transformers (MoT) world model to predict action language, bimanual 3D hand pose, and metric head-camera trajectory at once across monocular and synchronized stereo RGB streams. Processing a video clip at a time in one pass amortizes the 15.2B backbone into 6.7 s per 16-second clip on one GPU via deterministic single-forward action readout, while bidirectional temporal context and pretrained world priors provide implicit infilling against occlusion without any hand detector. The generation tower regresses continuous 3D hand skeletons and metric camera motion with camera-intrinsics conditioning; the understanding tower emits untimed macro activities interleaved with dual-slot per-hand timelines. Across ARCTIC, HOT3D, and EgoStandard, Anneal achieves 1.000 / 0.992 / 1.000 hand frame accuracy, 15.33 / 15.22 / 9.19 mm penalized 3D pose error (MP-p), and native metric camera trajectories (0.941 / 0.987 arc-length ratio; 14.4 and 13.3 mm translation RPE with lightweight KLT bundle adjustment). We introduce AnnealBench (49 egocentric manipulation clips), where Anneal scores 69.33 overall (+7.47 over unadapted Cosmos 3, comparable to GPT-6.3 Astra at 72.39, with top 0.820 transition precision). Scaling training data to 20,000 hours cuts wrist error by 61% (57.9 to 22.5 mm) and finger error by 48% (12.7 to 6.6 mm) log-linearly without saturation.

### 🤖 AI 总结

**一句话总结**：Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Anneal, Hand, Pose, Camera, Trajectory, Action, Language, Single

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24835v1) | [下载PDF](https://arxiv.org/pdf/2612.24835v1.pdf)

---

## [17. Coefficient-Specific Communication Trees for Consensus ADMM in Decentralized Imaging](https://arxiv.org/abs/2612.24824v1)

**作者**：Priyanka Sinha, Eric de Sturler  
**分类**：cs.CV, math.OC  
**发布时间**：2026-12-15

### 📄 论文摘要

In distributed aperture imaging, spatially separated sensors observe a shared scene \(x\in\C^n\) through linear measurements \(y_i=P_iFG_ix+η_i\) combining spatial frequency sampling \(P_i\) and spatial sensitivity gains \(G_i\), and collaborate via neighbor-only consensus ADMM while keeping raw measurements local. Conventional implementations exchange all image coefficients over one shared spanning tree, forcing coefficients measured by sensors near omitted physical links to traverse multi-hop detours. Assigning a separate shortest-path tree to each coefficient eliminates these detours without increasing the per-iteration payload of \(4n(N-1)\) real scalars. When the reconstruction decouples across scalar coefficients and each coefficient is measured by a single sensor, we derive the exact node-wise error trajectory of over-relaxed ADMM on trees under a subtree-curvature penalty rule, proving that shortest-path trees with Peaceman--Rachford relaxation (\(ω=2\)) attain the exact minimum scalar communication budget over all supports, penalties, and relaxations. For overlapping and coupled sensing operators, we construct coefficient-specific trees in polynomial time from local sensing profiles while retaining exact operators in node updates. Across 300 simulated distributed-radar configurations, the proposed trees reduce scalar communication by approximately \(50\%\) on average against tuned scalar-penalty common graphs and outperform common graphs with per-edge, per-coefficient optimized penalties in 85 percent of comparisons.

### 🤖 AI 总结

**一句话总结**：In distributed aperture imaging, spatially separated sensors observe a shared scene \(x\in\C^n\) through linear measurements \(y_i=P_iFG_ix+η_i\) combining spatial frequency sampling \(P_i\) and spati...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Coefficient-Specific, Communication, Trees, Consensus, ADMM, Decentralized, Imaging, distributed

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24824v1) | [下载PDF](https://arxiv.org/pdf/2612.24824v1.pdf)

---

## [18. Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://arxiv.org/abs/2612.24780v1)

**作者**：Fanfan Liu, Youyang Yin, Mingxin Huang 等 11 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

We introduce Unlimited SVG, a 3B Mixture-of-Experts (MoE) model with 0.5B active parameters that projects complex visual worlds into structured SVG representations. To achieve this, our approach delivers two core capabilities: fine-grained visual perception and explicit visual logic. Through fine-grained visual perception, Unlimited SVG accurately localizes visual elements even in crowded scenes, capturing shapes, colors, text, and fine lines across the canvas. Building on this perception, explicit visual logic organizes visual elements into interpretable graphical primitives and compositional layers, making their attributes and spatial relationships explicit. To develop these capabilities, we employ a quality-guided recursive improvement framework that combines rendering-based verification, positive-negative feedback learning, and reinforcement learning. We further introduce Unlimited SVG Bench, covering 500 images across 15 visual categories with 22,796 fine-grained evaluation questions. Unlimited SVG achieves an overall score of 68.6, outperforming Claude Opus 5.5 (46.6) and Qwen4 Max (45.8) and ranking behind only GPT-6.2 Astra (77.7) and Gemini 4 Carbon (76.4). The project page is available at~https://unlimited-svg.github.io.

### 🤖 AI 总结

**一句话总结**：We introduce Unlimited SVG, a 3B Mixture-of-Experts (MoE) model with 0.5B active parameters that projects complex visual worlds into structured SVG representations. To achieve this, our approach deliv...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Unlimited, SVG, Works, Trace, Projection, Visual, Worlds

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24780v1) | [下载PDF](https://arxiv.org/pdf/2612.24780v1.pdf)

---

## [19. Benchmarking vision-language models for surgical action anticipation](https://arxiv.org/abs/2612.24762v1)

**作者**：Feng Chen, Konstantinos Vilouras, Justicia Kyeremeh 等 16 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Vision-language models (VLMs) are increasingly explored for intraoperative assistance, yet whether they can reliably anticipate the next surgical action remains unclear. We introduce STABench, to our knowledge the first benchmark asking VLMs to predict the complete set of concurrent actions in the next surgical segment from preceding video frames and workflow history. It comprises 7,120 examples from laparoscopic cholecystectomy and robot-assisted radical prostatectomy videos, constructed from two public datasets. Across 15 general-purpose and medical VLMs, none clearly outperforms simple rules that use only the workflow history, and many errors involve high-risk clinical actions. Our analysis shows that VLMs rely heavily on workflow history and that poor perception of ongoing actions is a key bottleneck. Task-specific fine-tuning yields the largest performance gains, whereas thinking and in-context learning help little. Reliable action anticipation will require VLMs that perceive surgical video accurately and know how each procedure unfolds.

### 🤖 AI 总结

**一句话总结**：Vision-language models (VLMs) are increasingly explored for intraoperative assistance, yet whether they can reliably anticipate the next surgical action remains unclear. We introduce STABench, to our ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Benchmarking, vision-language, models, surgical, action, anticipation, VLMs, increasingly

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24762v1) | [下载PDF](https://arxiv.org/pdf/2612.24762v1.pdf)

---

## [20. FAVOR: Robust Audio-Visual 4D Face Reconstruction Under Occlusion](https://arxiv.org/abs/2612.24746v1)

**作者**：Angeliki Tsinouka, George Retsinas, Petros Maragos 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

3D face reconstruction from monocular videos remains challenging in real-world scenarios where facial regions are frequently occluded by hands, microphones, or other objects. Vision-only methods degrade under such conditions, while audio-driven approaches capture articulation but lack geometric fidelity. To address these challenges, we propose FAVOR, an audio-visual framework for robust monocular 4D face reconstruction under occlusion. FAVOR integrates cross-modal attention that aggregates nearby acoustic features using visual cues, together with a Soft-DTW loss that reduces sensitivity to small local temporal shifts between predictions and targets. Modality dropout and synthetic occlusion augmentation further improve robustness during training. We also introduce two occlusion-focused benchmarks: FAVOR-bench, which, to the best of our knowledge, is the first benchmark of talking-face videos with real physical occlusions and corresponding per-frame 3D reference meshes, and VOCASET-occl, which augments the VOCASET dataset with realistic synthetic occlusions. Experiments show that FAVOR outperforms state-of-the-art audio-visual and visual-only methods in both quantitative metrics and perceptual preference.

### 🤖 AI 总结

**一句话总结**：3D face reconstruction from monocular videos remains challenging in real-world scenarios where facial regions are frequently occluded by hands, microphones, or other objects. Vision-only methods degra...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：4D, FAVOR, Robust, Audio-Visual, Face, Reconstruction, Under, Occlusion

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24746v1) | [下载PDF](https://arxiv.org/pdf/2612.24746v1.pdf)

---

## [21. Ancient stone inscription character recognition using machine learning](https://arxiv.org/abs/2612.24718v1)

**作者**：Miguel Arana-Catania, Simona Stoyanova, Jonathan R. W. Prag  
**分类**：cs.CV, cs.AI, cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

This work evaluates a wide selection of recent machine learning models for character recognition in ancient stone inscriptions. Our comparison includes 27 different machine learning models, including convolutional neural networks and transformer-based models. The study was carried out on a highly challenging real-world dataset comprising images with a wide range of quality and conditions (lighting, perspective, scale, etc.) and with partial annotations. The inscriptions are from ancient stones on the island of Sicily and include Greek and Latin characters. The machine learning models trained in this project achieve F1 scores of 0.73 and 0.76 for the tasks of character detection and classification, respectively.

### 🤖 AI 总结

**一句话总结**：This work evaluates a wide selection of recent machine learning models for character recognition in ancient stone inscriptions. Our comparison includes 27 different machine learning models, including ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Ancient, stone, inscription, character, recognition, machine, learning, work

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24718v1) | [下载PDF](https://arxiv.org/pdf/2612.24718v1.pdf)

---

## [22. Navigating Experts, Merging Online: LoRA Retrieval and Fusion for Continual Adaptation in Semantic Segmentation](https://arxiv.org/abs/2612.24711v1)

**作者**：Michele Antonazzi, Alejandra C. Hernandez, Waqas Ali 等 7 位作者  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-15

### 📄 论文摘要

Open-Vocabulary Semantic Segmentation (OVSS) is a key perception capability for autonomous mobile robots, yet its accuracy degrades under domain shift, especially indoors, where a robot moves frequently between heterogeneous rooms and scenes. Standard continual test-time adaptation methods require costly online fine-tuning and risk overfitting to the current domain. In contrast, model merging methods adapt once before deployment or select experts independently per frame, neglecting the temporal correlation in the robot's data stream. To bridge the gap between them, we propose NEMO (Navigating Experts, Merging Online), a training-free framework for continual test-time adaptation of OVSS models. From a library of domain-specific LoRA experts, NEMO retrieves the most relevant adapters at each frame via multi-descriptor indexing and introduces a continual merging strategy to fuse adapters over time. On ScanNet and ScanNet++, and with two OVSS architectures, NEMO consistently outperforms state-of-the-art model merging baselines. We further validate it on a scene graph generated with data from a real robot-mounted RGB-D camera, demonstrating its effectiveness for real-world deployments of autonomous robots.

### 🤖 AI 总结

**一句话总结**：Open-Vocabulary Semantic Segmentation (OVSS) is a key perception capability for autonomous mobile robots, yet its accuracy degrades under domain shift, especially indoors, where a robot moves frequent...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Navigating, Experts, Merging, Online, LoRA, Retrieval, Fusion, Continual

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24711v1) | [下载PDF](https://arxiv.org/pdf/2612.24711v1.pdf)

---

## [23. PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields](https://arxiv.org/abs/2612.24706v1)

**作者**：Jianan Zou, Haihong Xiao, Jiayi Kong 等 6 位作者  
**分类**：cs.CV, cs.GR  
**发布时间**：2026-12-15

### 📄 论文摘要

Recovering coherent surfaces from 3D Gaussian representations remains challenging when weak texture, occlusion, and uneven camera coverage leave local geometry ambiguous. We introduce PNFSurf, a projective normal field framework for multi-view surface reconstruction. A visibility- and appearance-guided graph aggregates normal-axis evidence across compatible Gaussians, while Gaussian-aware anchors combine covariance-derived axes with neighborhood geometry. A rendering term aligns alpha-composited field tensors with normal projectors derived from the current rendered depth, incorporating image-space geometric consistency into field inference. With geometry and rendering evidence fixed and positive anchoring weights, the field objective is strongly convex and admits a unique global minimizer. We alternate field inference with Gaussian optimization, using the inferred field to guide orientations and positions while enforcing depth-normal and cross-view consistency. Experiments span object benchmarks (DTU and NeRF-Synthetic), indoor benchmarks (Replica, ScanNet++, and MuSHRoom), and mixed indoor/outdoor benchmarks (Tanks and Temples and Mip-NeRF 360). Integrations with PGSR and AmbiSuR improve surface reconstruction quality over their respective backbones, while rendering evaluations show competitive performance. These results demonstrate the benefits of normal-field guidance across different Gaussian reconstruction pipelines. Our project page is available at https://elezou.github.io/PNFSurf/.

### 🤖 AI 总结

**一句话总结**：Recovering coherent surfaces from 3D Gaussian representations remains challenging when weak texture, occlusion, and uneven camera coverage leave local geometry ambiguous. We introduce PNFSurf, a proje...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：PNFSurf, Gaussian, Surface, Reconstruction, Guided, Projective, Normal, Fields

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24706v1) | [下载PDF](https://arxiv.org/pdf/2612.24706v1.pdf)

---

## [24. IntervalSup-PB: Reliability-Aware Learning from Coarse Temporal Annotations for Online Colonoscopy Inspection Assessment](https://arxiv.org/abs/2612.24677v1)

**作者**：Chi Kit Ng, Xinxin Liu, Zhengcheng Wu 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Colonoscopy withdrawal time is an important quality indicator, yet elapsed time alone does not distinguish effective mucosal inspection from visual degradation and procedural interruptions. Estimating inspection opportunity from clinical videos presents three interconnected challenges: uncertain temporal supervision, heterogeneous visual and temporal evidence, and the accumulation of local prediction errors into procedure-level measurements. We propose IntervalSup-PB, a causal framework that addresses these challenges through reliability-aware interval learning, context-adaptive multi-expert prediction, and prototype-guided bounded decoding. Evaluation on 96 clinical colonoscopy procedures, with auxiliary supervision from 100 InfoColon procedures, showed consistent mean improvements in temporal segmentation, edit, and reason-ranking scores across four temporal architectures. On 24 patient-disjoint test procedures, IntervalSup-PB achieved a segmental F1@50 of 61.13% and a reason mean average precision of 62.3%. The full framework achieved a lower point estimate of inspection-valid-time mean absolute error than IntervalSup-GRU (10.34 versus 13.01 s). Under matched calibration protocols, fused predictions retained lower near-endpoint negative log likelihood in descriptive comparisons. With identical fused inputs, bounded decoding recovered 78 of 134 short events compared with 74 for the reference decoder, while limiting cumulative deviation from the reference trajectory to 1.8 s at every prefix. The incremental decoder benefits remained statistically uncertain. Software replay supported causal assessment at 5 Hz. These findings highlight the importance of annotation-aware learning and explicit cumulative-time constraints for temporal clinical measurement.

### 🤖 AI 总结

**一句话总结**：Colonoscopy withdrawal time is an important quality indicator, yet elapsed time alone does not distinguish effective mucosal inspection from visual degradation and procedural interruptions. Estimating...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：IntervalSup-PB, Reliability-Aware, Learning, Coarse, Temporal, Annotations, Online, Colonoscopy

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24677v1) | [下载PDF](https://arxiv.org/pdf/2612.24677v1.pdf)

---

## [25. Stronger Together, Robust Apart? Rethinking Modality Robustness in Multimodal Object Detection](https://arxiv.org/abs/2612.24651v1)

**作者**：Maoxun Yuan, Qihao Xu, Tianyi Zhao 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

RGB-infrared object detection exploits complementary visual and thermal information, yet multimodal joint training may compromise the robustness of individual modalities. In this paper, we observe that RGB and infrared representations learned jointly exhibit greater performance degradation under noise environments than their unimodal counterparts. Although Sharpness-Aware Minimization (SAM) offers a promising route to improved modality robustness, its global and fixed perturbation allocation overlooks modality-specific optimization sensitivity. Therefore, we propose Modality-Sensitive Sharpness-Aware Minimization (MS-SAM), a plug-in optimization strategy for robust RGB-infrared detection. Specifically, Modality-specific Sensitivity Estimation (MSE) uses symmetric parameter probes to quantify the local directional curvature of each modality branch. Sensitivity-guided Perturbation Allocation (SPA) then selectively perturbs the more sensitive modality and adapts the perturbation radius using historical sensitivity estimates, while retaining joint optimization of the entire detector. Experiments on FLIR, LLVIP, and KAIST datasets show consistent gains across diverse fusion architectures, improving detection accuracy and robustness without modifying network architectures.

### 🤖 AI 总结

**一句话总结**：RGB-infrared object detection exploits complementary visual and thermal information, yet multimodal joint training may compromise the robustness of individual modalities. In this paper, we observe tha...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Stronger, Together, Robust, Apart?, Rethinking, Modality, Robustness, Multimodal

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24651v1) | [下载PDF](https://arxiv.org/pdf/2612.24651v1.pdf)

---

## cs.LG

## [26. Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors](https://arxiv.org/abs/2612.24874v1)

**作者**：Carmen Wang, Xin Gao  
**分类**：cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Joint-Embedding Predictive Architectures (JEPAs) learn latent world models, yet dense predictors and isotropic regularizers absorb arbitrary rotations, leaving physical factors entangled. Recovering one factor per coordinate therefore requires both the right subspace and basis. To fix the basis without adding parameters or raising linear predictive risk, we introduce a closed-form anisotropic predictor (AP-JEPA). Its loss provably splits into a rotation-invariant dense-predictor term that selects the subspace and a cross-talk term that aligns coordinates with factors of distinct timescales. However, nonlinear encoders can still fill this subspace with spurious features, such as squares of slow factors. We characterize when whitening and SIGReg prevent this and propose PairSIGReg to jointly regularize consecutive embeddings, recovering the factor subspace for any distinct timescale spectrum. Across six dynamical and image benchmarks, AP-JEPA with PairSIGReg raises average mean correlation coefficient (MCC) from $.636$ to $.778$ while achieving the highest linear readout ($R^2=.902$). Because cross-talk decouples from the subspace, minimizing it in closed form on frozen I-JEPA and V-JEPA preserves linear readout and lifts single-coordinate $R^2$ from~$.10$ to~$.81$. Finally, adding these terms to the LeWM world model improves both its native MCC and its goal-image planning success.

### 🤖 AI 总结

**一句话总结**：Joint-Embedding Predictive Architectures (JEPAs) learn latent world models, yet dense predictors and isotropic regularizers absorb arbitrary rotations, leaving physical factors entangled. Recovering o...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Resolving, Rotational, Ambiguity, JEPA, World, Models, Anisotropic, Predictors

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24874v1) | [下载PDF](https://arxiv.org/pdf/2612.24874v1.pdf)

---

## [27. The Shape of Sample Complexity in Bayesian Best-Arm Identification](https://arxiv.org/abs/2612.24843v1)

**作者**：Alessio Russo, Aldo Pacchiano  
**分类**：cs.LG, cs.AI, stat.ML  
**发布时间**：2026-12-15

### 📄 论文摘要

In this work we study Bayesian fixed-confidence best-arm identification. A bandit model is drawn from a known prior, and the learner wants to find its best arm with few samples, while keeping the error averaged over the prior below $δ$. We show that the number of samples depends on how much prior mass lies close to where the best arm changes. For example, suppose that the prior density there is of order $Δ^{α-1}$ on both sides, where $Δ$ is the gap between the means of the top two arms (for $α=1$, this includes every density that is continuous and positive there). Then a learner whose error must be at most $δ$ on every instance needs infinitely many samples on average when $α\leq2$. However, a Bayesian learner can guess on the rare instances with a small gap, and its cost goes through three phases: it is of order $δ^{1-2/α}$ for $α<2$, $\log^2(1/δ)$ for $α=2$, and $\log(1/δ)$ for $α>2$. More generally, we prove a lower bound that holds for every prior, and we give a simple elimination algorithm that attains these rates. The algorithm asks for less confidence as time passes, and it guesses once it reaches a budget that it calibrates to the prior.

### 🤖 AI 总结

**一句话总结**：In this work we study Bayesian fixed-confidence best-arm identification. A bandit model is drawn from a known prior, and the learner wants to find its best arm with few samples, while keeping the erro...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Shape, Sample, Complexity, Bayesian, Best-Arm, Identification, work

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24843v1) | [下载PDF](https://arxiv.org/pdf/2612.24843v1.pdf)

---

## [28. Hogwild Hartigan k-means Clustering](https://arxiv.org/abs/2612.24756v1)

**作者**：Adar Pfeffer, David Silva-Sánchezm, Ziling Chen 等 4 位作者  
**分类**：cs.LG, stat.ML  
**发布时间**：2026-12-15

### 📄 论文摘要

Clustering is a fundamental operation in statistics and data science. It has recently been shown that in high-dimensional, high-noise regimes, Lloyd's widely used algorithm cannot improve on its initial partition with high probability. Hartigan's algorithm is a greedy alternative that does not suffer from the same pathology but, unlike Lloyd's algorithm, has to iterate sample-by-sample. To exploit the parallelism of Lloyd-style batch updates, we investigate whether Hartigan's reassignment criterion can be applied to multiple samples at once. Such iterations do not inherit the monotonicity of Lloyd's and Hartigan's algorithms; empirically, applying Hartigan's reassignment criterion to all samples at once is prone to several types of failures.   We propose Hogwild Hartigan, which applies Hartigan's reassignment criterion to mini-batches. In our synthetic experiments, a GPU-parallelized Hogwild Hartigan achieves normalized mutual information comparable to that of a Hartigan's algorithm CPU baseline, with runtime speedups on the order of 100-fold in computationally intensive regimes.

### 🤖 AI 总结

**一句话总结**：Clustering is a fundamental operation in statistics and data science. It has recently been shown that in high-dimensional, high-noise regimes, Lloyd's widely used algorithm cannot improve on its initi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Hogwild, Hartigan, k-means, Clustering, fundamental, operation, statistics, data

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24756v1) | [下载PDF](https://arxiv.org/pdf/2612.24756v1.pdf)

---

## [29. Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL](https://arxiv.org/abs/2612.24687v1)

**作者**：Zijing Zhang, Xufang Luo, Zhiyuan He 等 5 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Reinforcement learning (RL) has become the dominant paradigm for training LLM-based agents on tool-use tasks, yet most existing work trains under a single fixed orchestration such as ReAct throughout the RL process. Orchestrations are not neutral wrappers: they encode distinct inductive biases in problem decomposition and tool use, yielding complementary task type specific strengths. This orchestration monoculture therefore prevents agents from learning jointly from diverse reasoning strategies and limits generalization across tasks. We therefore introduce Multi-Orchestration Reinforcement Learning (MORL), which jointly trains a shared policy over a fixed pool of structurally diverse orchestrations through independent per-orchestration GRPO groups. We further observe that the training value of an orchestration drifts as the policy's capability grows, so early winners may cap the long-run ceiling or even collapse, while complex orchestrations only pay off once the policy can exploit them. We further propose D-MORL, which uses Discounted-UCB (D-UCB) to efficiently select a subset of orchestrations. D-MORL reallocates rollout budget toward currently valuable orchestrations while keeping temporarily degraded or initially disadvantaged orchestrations recoverable through exploration. On seven Search QA benchmarks, MORL outperforms a rollout-matched single-orchestration baseline by 5.3 EM points on average, with notable gains on OOD multi-hop sets (+7.8 on Bamboogle, +5.7 on MuSiQue). It also achieves consistent improvements on ALFWorld and WebShop, demonstrating strong task generalizability and robust orchestration adaptability across model sizes and domains.

### 🤖 AI 总结

**一句话总结**：Reinforcement learning (RL) has become the dominant paradigm for training LLM-based agents on tool-use tasks, yet most existing work trains under a single fixed orchestration such as ReAct throughout ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Agent, Breaking, Orchestration, Monoculture, Training, Generalizable, via

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24687v1) | [下载PDF](https://arxiv.org/pdf/2612.24687v1.pdf)

---

## [30. Which neural network layers have stable representations?](https://arxiv.org/abs/2612.24650v1)

**作者**：Sezan Oral, Juan Jesús Torre Tresols, Heiko H. Schütt  
**分类**：cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Many applications that rely on deep neural network (DNN) representations, such as encoding models or transfer learning, require choosing which intermediate layers to use. For such applications, we would like to get similar results for different instances of a model, i.e. stable results. Here, we aim to find out which DNN layers fulfill this criterion. We analyze five instances each of six ImageNet-trained architectures, comparing representations from each layer with their counterparts in other instances. Later network stages tend to be less self-similar, while certain layer types maintain higher stability throughout the network. We identify three criteria that characterize these most stable layers: (i) they are not bypassed by a skip connection, (ii) they are normalized, and (iii) they are placed after the non-linear activation function. Based on these criteria, we modify ConvNext to yield an additional stable layer type, confirming the validity of our criteria. Furthermore, we predict a large-scale fMRI dataset from each layer's representation, finding that stable layers yield more consistent and improved results for these encoding models. Finally, we tested transfer learning for a fine grained classification task, again observing more stable and better performance for stable layers. To confirm that our observations are not caused by the specific comparison methods, we perform each analysis with two different sets of methods. Based on our results, it seems advisable to focus on stable layers for all analyses that are based on internal representations of DNNs.

### 🤖 AI 总结

**一句话总结**：Many applications that rely on deep neural network (DNN) representations, such as encoding models or transfer learning, require choosing which intermediate layers to use. For such applications, we wou...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Which, neural, network, layers, have, stable, representations?, Many

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24650v1) | [下载PDF](https://arxiv.org/pdf/2612.24650v1.pdf)

---

