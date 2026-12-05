# arXiv AI 论文日报 | 2026-12-05

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (18 篇)
- [cs.CL](#csCL) (6 篇)
- [cs.LG](#csLG) (4 篇)
- [cs.AI](#csAI) (2 篇)

---

## cs.AI

## [1. FireAnt: Efficient on-device agentic phone control](https://arxiv.org/abs/2612.06285v1)

**作者**：Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps 等 16 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-03

### 📄 论文摘要

Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those apps only expose GUI as interfacing option. As a result, the strongest available agents for that interface are large vision-language models (LVMs). Attempts at increasing system efficiency start from LVMs as starting point, rather than as a property of the system as a whole. We argue efficiency is instead an end-to-end property of the environment and the agent together, and should be designed for jointly from the outset. We instantiate this view with an API-first framework for agentic phone control, called FireAnt: target applications are mocked as lightweight FastAPI servers rather than full GUI stacks, giving a cheap, scalable substrate for data generation and training; the agent plans and acts exclusively over these structured APIs, never over pixels; and a Portable Action Layer reconciles the interface differences between this mocked training-time environment and the real, on-device target environment, so the same policy deploys to either without retraining. Our harness is also flexible and enables different common agentic functionalities (like context management or safety). Training with the mock environments and the Portable Action Layer, the resulting policy Pareto-dominates the GUI-grounded and frontier general-purpose baselines in success rate versus efficiency on both MobileWorld and MobileGym++, and we show it enables efficient control of real phone applications under the memory and latency constraints of on-device deployment.

### 🤖 AI 总结

**一句话总结**：Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first ap...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：FireAnt, Efficient, on-device, agentic, phone, control, Most, work

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06285v1) | [下载PDF](https://arxiv.org/pdf/2612.06285v1.pdf)

---

## [2. GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval](https://arxiv.org/abs/2612.06225v1)

**作者**：Mehrnaz Asadi, Parsa Razmara, Saba A. Farahani 等 7 位作者  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-03

### 📄 论文摘要

Identifying heard language from neural activity requires models that align distributed, time-varying brain signals with linguistic representations. We introduce GLANCE (Global-Local Alignment of Neural and Contextual Embeddings), a framework for sentence retrieval from stereo-electroencephalography (sEEG) recorded during naturalistic movie viewing. GLANCE combines recurrent temporal encoding and spatial attention with complementary global and local matching pathways. The global pathway aligns a neural sentence representation with candidate sentence embeddings, while the local pathway compares time-resolved neural features with contextual candidate-word embeddings, without requiring word-onset supervision or a fixed word-to-time alignment. Training combines a multi-positive contrastive objective that accounts for repeated transcripts, lightweight adaptation of frozen text features, and paired full and partially masked neural views. We evaluate GLANCE on 13 recordings from four Brain Treebank participants using temporally blocked splits. Under 100-way within-movie retrieval, GLANCE achieves subject-averaged Recall@10 of 15.13% with standard candidates and 14.20% with duration-matched candidates. Mean Recall@10 exceeds the 10% random-ranking reference in all 13 recordings under both protocols. These findings support global-local embedding alignment for retrieving heard sentences from intracranial activity during naturalistic movie viewing.

### 🤖 AI 总结

**一句话总结**：Identifying heard language from neural activity requires models that align distributed, time-varying brain signals with linguistic representations. We introduce GLANCE (Global-Local Alignment of Neura...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, GLANCE, Global-Local, Alignment, Neural, Contextual, Embeddings, Brain-Language

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06225v1) | [下载PDF](https://arxiv.org/pdf/2612.06225v1.pdf)

---

## cs.CL

## [3. Linear? Representation? Hypothesis?](https://arxiv.org/abs/2612.06321v1)

**作者**：Benjamin Heinzerling, Kentaro Inui  
**分类**：cs.CL  
**发布时间**：2026-12-03

### 📄 论文摘要

Uses of the linear representation hypothesis (LRH) combine different, often implicit assumptions about what "linear" and "representation" mean, yielding hypotheses with distinct empirical claims. Building on prior work, we develop a framework that organizes these claims into seven categories and defines assessment criteria for each. Applying these criteria clarifies when studies invoking the LRH provide evidence for the same claim and when they address different questions. The evidence broadly supports linear decodability, with more variable findings for geometry, transfer, and behavioral control. We illustrate these distinctions through experiments on number representations, finding accurate decoding alongside limited transfer across prompts and unsuccessful interventions based on probe predictions. Our framework can help contextualize existing findings and guide experiments that test explicit representational claims. Since many of these distinctions are independent of linearity, we expect the framework to be useful beyond the LRH.

### 🤖 AI 总结

**一句话总结**：Uses of the linear representation hypothesis (LRH) combine different, often implicit assumptions about what "linear" and "representation" mean, yielding hypotheses with distinct empirical claims. Buil...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Linear?, Representation?, Hypothesis?, Uses, linear, representation, hypothesis

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06321v1) | [下载PDF](https://arxiv.org/pdf/2612.06321v1.pdf)

---

## [4. Learning to Learn Experiential Knowledge](https://arxiv.org/abs/2612.06319v1)

**作者**：Tong Chen, Teng Xiao, Mohan Cao 等 8 位作者  
**分类**：cs.CL, cs.LG  
**发布时间**：2026-12-03

### 📄 论文摘要

Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowledge in free-form text that improves performance on later tasks. Although memory harnesses and workflows are effective, they are insufficient alone: models often fail to abstract rules or procedures that are salient for reuse, and instead record task-specific details that do not generalize to future tasks. We therefore propose to learn the memory update policy from outcomes on later tasks, using a minimal harness that leaves the model free to decide what to retain. Our method, NoteTaker, trains a notebook model that rewrites a persistent notebook after each task, in two stages: SFT on teacher-generated notebook updates, followed by RL on short task streams, where each update receives credit only from the rewards of subsequent tasks it can influence. On 40-task streams from AppWorld, ALFWorld, and MiniGrid, with Qwen3.5-9B solving the tasks, our trained 9B notebook model raises average held-out success from 33.6 to 53.8, outperforming prior memory harnesses paired with the untrained model, as well as several much larger notebook models. These gains also transfer to held-out tools and environments, to trajectories from other task models, to streams longer than those seen in training, and to other benchmarks in most cases. Our analysis shows that our causal accumulated reward learns more efficiently than the trajectory-outcome and next-task rewards used in prior work, since knowledge often pays off several tasks later.

### 🤖 AI 总结

**一句话总结**：Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowl...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Learning, Learn, Experiential, Knowledge, Language, models, remain, limited

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06319v1) | [下载PDF](https://arxiv.org/pdf/2612.06319v1.pdf)

---

## [5. PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers](https://arxiv.org/abs/2612.06258v1)

**作者**：Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-03

### 📄 论文摘要

Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in what they test and instantiate a shared suite of 78 constraint types from the instructions for comparison on a common scale. Reasoning directives and in-context examples are rare, while unsolvable instructions are nearly absent. To address these gaps, we introduce PLAIDEval, a benchmark of 1,450 items in five splits: Base, Reason, ICL, Agentic, and Unsolvable. A synthetic pipeline generates each instruction together with its verifiers and a hardening filter selects the final items. On the 1,300 items outside Unsolvable, the best frontier model scores .37 and the best local model scores .25 STRICT (items passing all verifiers), compared with .70-.95 on existing benchmarks, and models fail most on the gap splits. We release the benchmark and verifiers under the Apache 2.0 license at https://github.com/IBM/PLAIDEval.

### 🤖 AI 总结

**一句话总结**：Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：PLAIDEval, Prompt-Level, Axis-controlled, Instruction, Dataset, Following, Uniform, Evaluation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06258v1) | [下载PDF](https://arxiv.org/pdf/2612.06258v1.pdf)

---

## [6. Rethinking Text Simplification Evaluation as Preference Learning](https://arxiv.org/abs/2612.06254v1)

**作者**：Michele Papucci, Felice Dell'Orletta, Giulia Venturi  
**分类**：cs.CL  
**发布时间**：2026-12-03

### 📄 论文摘要

Learned evaluation metrics have recently become a promising direction for Text Simplification, yet they formulate evaluation as the prediction of absolute targets, such as human quality ratings, reading levels, or edit quality. We instead formulate simplification evaluation as a preference learning problem and introduce the SIMPLE Score (SImplicity Metric via Preference LEarning), a reference-free learned metric that jointly predicts an interpretable quality score and its uncertainty. Experiments across multiple evaluation benchmarks show that SIMPLE consistently outperforms previous metrics, achieving the strongest agreement with human judgments, better capturing human perceptions of simplicity, and generalizing to outof-domain scenarios.

### 🤖 AI 总结

**一句话总结**：Learned evaluation metrics have recently become a promising direction for Text Simplification, yet they formulate evaluation as the prediction of absolute targets, such as human quality ratings, readi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, Rethinking, Text, Simplification, Evaluation, Preference, Learning, Learned

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06254v1) | [下载PDF](https://arxiv.org/pdf/2612.06254v1.pdf)

---

## [7. Path Grammars: Separating Surface Order from Structure in Incremental Syntax](https://arxiv.org/abs/2612.06231v1)

**作者**：Aarne Talman, Stergios Chatzikyriakidis  
**分类**：cs.CL  
**发布时间**：2026-12-03

### 📄 论文摘要

Human sentence processing is incremental, but phrase-structure grammars are usually given a semantics in which the order of rule applications plays no role. In this paper we introduce Path Grammars, a family of rewriting systems in which derivations follow a stack-controlled path traversing a phrase-structure tree from left to right. At each branching node, one child expands immediately while its right sister waits on a control stack, emitting words in surface order and maintaining a connected partial tree throughout. We prove that basic Path Grammars derive exactly the unlabelled derivation trees of context-free grammars. Extending the item structure with slashed categories (carrying filler terms) and LINK structures inspired by Dynamic Syntax enriches the assigned syntactic structures while preserving context-freeness and cubic-time recognition. Letting a slashed category carry a stack of pending fillers makes the formalism mildly context-sensitive: its languages are linear indexed languages, recognisable in polynomial time, and it generates cross-serial dependencies, as in Swiss German, with every argument placed in its canonical position. The crossing arises from the interaction between the filler stack and the control stack. The correspondence theorems, the incrementality results, the linear indexed upper bound and the cross-serial example are mechanised in the Rocq proof assistant.

### 🤖 AI 总结

**一句话总结**：Human sentence processing is incremental, but phrase-structure grammars are usually given a semantics in which the order of rule applications plays no role. In this paper we introduce Path Grammars, a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Path, Grammars, Separating, Surface, Order, Structure, Incremental, Syntax

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06231v1) | [下载PDF](https://arxiv.org/pdf/2612.06231v1.pdf)

---

## [8. On the use and limitations of large language models in historical scholarship](https://arxiv.org/abs/2612.06215v1)

**作者**：Holle Meding, Aurel Daugs  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-03

### 📄 论文摘要

The integration of LLMs into historical research raises methodological and epistemological challenges. This analysis addresses five key issues: (1) hallucinations, (2) chrono-insensitivity, (3) informational presentism and Anglocentrism, (4) human alignment and content moderation, and (5) opacity. Against this backdrop, we demonstrate the potential of LLMs for Named Entity Recognition (NER) through a case study of GDR memory discourse and advocate a critical, use-specific engagement with LLMs.

### 🤖 AI 总结

**一句话总结**：The integration of LLMs into historical research raises methodological and epistemological challenges. This analysis addresses five key issues: (1) hallucinations, (2) chrono-insensitivity, (3) inform...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, use, limitations, large, language, models, historical, scholarship

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06215v1) | [下载PDF](https://arxiv.org/pdf/2612.06215v1.pdf)

---

## cs.CV

## [9. Agentic Geometric Perception](https://arxiv.org/abs/2612.06322v1)

**作者**：Seokju Cho, Chan Hee Song, Abhishek Badki 等 16 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-03

### 📄 论文摘要

AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and reasoning strategies. Existing methods, whether feed-forward, optimization-based, or their combination, follow inference procedures designed in advance, limiting their ability to handle unexpected inputs and to correct errors. We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself. We instantiate this formulation with an off-the-shelf coding agent that, given images or video, a natural language task description, and existing methods as tools, writes and executes a program tailored to each sample without task-specific training. Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x. Beyond improving accuracy, the programs constructed by the agent reveal useful combinations of information and geometric reasoning, suggesting directions for future geometric perception methods.

### 🤖 AI 总结

**一句话总结**：AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, of, Agentic, Geometric, Perception, enable, new, paradigm

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06322v1) | [下载PDF](https://arxiv.org/pdf/2612.06322v1.pdf)

---

## [10. LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](https://arxiv.org/abs/2612.06318v1)

**作者**：Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang 等 6 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-03

### 📄 论文摘要

Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this problem, we propose LiteCa, a training-free and plug-and-play memory-efficient feature caching framework. We observe that the Adaptive Layer Normalization (AdaLN) modulation parameters exhibit a low-rank structure, enabling LiteCa to build a more compact cache representation with an adjustable rank for different memory budgets. We further introduce Test-Time Correction to improve generation quality without changing the original forecasting method. Experiments on recent DiT models show that LiteCa reduces feature-cache memory by 90-99% compared with module-level caching, while improving both inference speed and generation quality and achieving state-of-the-art performance. Project page: https://samynhn.github.io/LiteCa/

### 🤖 AI 总结

**一句话总结**：Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably acro...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, LiteCa, Memory-Efficient, Feature, Caching, Acceleration, accelerates, Transformers

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06318v1) | [下载PDF](https://arxiv.org/pdf/2612.06318v1.pdf)

---

## [11. LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers](https://arxiv.org/abs/2612.06316v1)

**作者**：Haodi Weng, Bohan Li, Tong Zhao 等 9 位作者  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-03

### 📄 论文摘要

End-to-end autonomous driving increasingly relies on Transformer architectures, yet their growing parameter count and inference cost remain major obstacles to real-time deployment. We investigate whether looped Transformers, which reuse a small set of blocks across computation steps, can reduce model size and inference cost without sacrificing driving performance. Taking a strong Transformer-based driving architecture as our testbed, we systematically introduce looping into its perception, trajectory generation, and trajectory scoring modules. We find that looping is effective for perception and trajectory generation, reducing model size and computation while retaining competitive driving performance. Surprisingly, the same strategy does not help the trajectory scorer and slightly lowers driving performance. This asymmetry may reflect the nature of the underlying computation: perception and trajectory generation iteratively refine representations, whereas scoring involves several different judgments that a single shared block may not serve equally well. We further find that directly adapting a pretrained vision backbone to a looped architecture yields worse driving performance than distilling it first. We therefore adopt a two-stage training strategy: first distilling pretrained DINOv2 features into the looped encoder, then adapting it to driving with lightweight LoRA parameters while keeping the distilled backbone frozen. Together, these findings lead to LoopDrive, a compact end-to-end driving architecture with selectively looped Transformers that achieves a better model-size-compute-performance trade-off. Beyond model compression, our study reveals that the benefit of looping depends on each module's computational role, providing a practical principle for designing compact autonomous driving models.

### 🤖 AI 总结

**一句话总结**：End-to-end autonomous driving increasingly relies on Transformer architectures, yet their growing parameter count and inference cost remain major obstacles to real-time deployment. We investigate whet...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LoopDrive, Compact, End-to-End, Autonomous, Driving, Selectively, Looped, Transformers

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06316v1) | [下载PDF](https://arxiv.org/pdf/2612.06316v1.pdf)

---

## [12. ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation](https://arxiv.org/abs/2612.06315v1)

**作者**：Ziqi Ye, Zepeng Xin, Zhen Zou 等 18 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-03

### 📄 论文摘要

Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at $4096\times4096$ poses substantial spatial-conditioning and attention-memory bottlenecks. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layouts, injecting regional category prompts and structural conditions into a pretrained multimodal flow-matching Transformer. Its Memory-Efficient Regional Hybrid Attention (MERHA) decouples unmasked global visual context from spatially restricted regional text access, fusing both branches exactly via online log-sum-exp partition statistics without materializing dense joint masks. We also construct ControlEarth-4K, a dataset of 161,012 $4096\times4096$ EO images paired with dense semantic maps. Against 26 competing methods, ControlEarth achieves the best results on 10 of 12 generation metrics. With fixed real training sets, adding four times as many synthetic images improves all six evaluated downstream tasks under both in-domain and few-shot settings, and improves segmentation across four domain transfer directions. These results establish controllable 4K synthesis as an effective data augmentation resource for Earth observation. Our project homepage is available at https://conquer997.github.io/ControlEarth/.

### 🤖 AI 总结

**一句话总结**：Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synt...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：ControlEarth, Controllable, Ultra-High-Resolution, Image, Generation, Earth, Observation, Training

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06315v1) | [下载PDF](https://arxiv.org/pdf/2612.06315v1.pdf)

---

## [13. Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)

**作者**：Jerry Xiong, Ying Shen, Ismini Lourentzou  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-03

### 📄 论文摘要

Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we introduce WDDQ, a computationally efficient training recipe for a world model for Minecraft. In particular, we develop an autoencoder with a highly compressed latent space, a high-fidelity causal diffusion decoder, and a world model architecture combining an efficient masked predictor with a diffusion model that generates latent frames conditional on predictor outputs. Using this recipe, we train a world model that outperforms existing open-source models while training from scratch using less than 50 GPU hours. Unlike prior work, we accomplish this without distilling pretrained visual encoders, overfitting on specific scenes, or leveraging privileged information about 3D positions or geometry

### 🤖 AI 总结

**一句话总结**：Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, Training, Expressive, Video, World, Models, Scratch, Under

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06312v1) | [下载PDF](https://arxiv.org/pdf/2612.06312v1.pdf)

---

## [14. MINDI: The Missing Instance Dimension in Visual Foundation Models](https://arxiv.org/abs/2612.06304v1)

**作者**：Florent Chiaroni, Ola Ahmad  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-03

### 📄 论文摘要

Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders.   We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities. By jointly optimizing instance discrimination and semantic knowledge distillation, MINDI learns complementary representations within a single backbone.   Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining competitive semantic quality. MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision. Crucially, the resulting frozen features support effective instance segmentation through a non-parametric procedure, without a learned downstream decoder or gradient-based adaptation. This direct usability underscores the value of learning instance-discriminative structure within the backbone itself. Code will be made publicly available.

### 🤖 AI 总结

**一句话总结**：Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MINDI, Missing, Instance, Dimension, Visual, Foundation, Models, Modern

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06304v1) | [下载PDF](https://arxiv.org/pdf/2612.06304v1.pdf)

---

## [15. Self-Reinforcing Creativity in Diffusion Generative Models](https://arxiv.org/abs/2612.06302v1)

**作者**：Maya Vishnevsky, Shelly Golan, Guy Ohayon 等 5 位作者  
**分类**：cs.CV, cs.AI, cs.GR, cs.LG  
**发布时间**：2026-12-03

### 📄 论文摘要

Creativity is commonly understood as the production of content that is both novel and meaningful. While existing diffusion models can synthesize images that appear to generalize beyond the training data, their creative capacity remains limited. In this paper, we present a method for fine-tuning a diffusion model to generate highly creative image samples that extend beyond its initial output distribution. This is achieved by rewarding the model for generating images that are perceptually distant from its original outputs, using a distance function derived from the model itself. At the same time, we keep its distribution close to the pre-trained one through a KL penalty. Despite using no external supervision or reward functions, our model preserves the pre-trained model's image quality while producing highly novel samples. We further show that existing reinforcement-learning methods for diffusion-model post-training can fine-tune such models directly, as they optimize KL-regularized reward objectives of the same form. These off-the-shelf methods can therefore use the model's own novelty signal to amplify its creative capacity, making the process self-reinforcing. We demonstrate our method across settings ranging from a simple two-dimensional distribution and unconditional MNIST generation to a large-scale text-to-image model. Across these domains, the fine-tuned models produce outputs that depart from the typical generations of their pretrained counterparts while preserving coherent structure. The resulting models generate such outputs through standard sampling, eliminating the need for per-sample optimization or specialized inference-time steering.

### 🤖 AI 总结

**一句话总结**：Creativity is commonly understood as the production of content that is both novel and meaningful. While existing diffusion models can synthesize images that appear to generalize beyond the training da...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, as, Self-Reinforcing, Creativity, Generative, Models, commonly, understood

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06302v1) | [下载PDF](https://arxiv.org/pdf/2612.06302v1.pdf)

---

## [16. RulerEdit: Quantitative Image Editing via 3D Rulers](https://arxiv.org/abs/2612.06292v1)

**作者**：Jinglin Chen, Shiyi Zhang, Zetong Zhao 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-03

### 📄 论文摘要

Current image editing models follow the semantics of instructions but cannot change an object by a user-specified 3D length. We attribute this to a lack of spatial intelligence: 2D editing models learn only on the image plane and cannot measure or follow lengths in 3D. We propose RulerEdit for quantitative image editing. RulerEdit first converts the editing request into a target ruler in 3D space and then renders it into depth-aware visual cues, namely a shifted scene that describes the motion and a swept surface that describes the final shape, which guide the editing model. Since a single image carries no absolute scale, the ruler length is defined relative to a reference ruler in the same image, and a user or an agent constructs the ruler by picking five points on visible surfaces, which are lifted to 3D with monocular depth. Trained only on procedurally generated Blender data, RulerEdit directly edits real photographs. We also introduce RulerBench to evaluate quantitative editing. Compared with other editing models, RulerEdit edits sizes more accurately and achieves clearly lower errors on multiple metrics.

### 🤖 AI 总结

**一句话总结**：Current image editing models follow the semantics of instructions but cannot change an object by a user-specified 3D length. We attribute this to a lack of spatial intelligence: 2D editing models lear...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, RulerEdit, Quantitative, Image, Editing, via, Rulers, Current

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06292v1) | [下载PDF](https://arxiv.org/pdf/2612.06292v1.pdf)

---

## [17. IPE: Inverse Physics Engine for Video](https://arxiv.org/abs/2612.06280v1)

**作者**：Nuo Chen, Bangya Liu, Jian Zhang 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-03

### 📄 论文摘要

We present IPE (Inverse Physics Engine), a feed-forward network that recovers pixel-aligned dense maps of motion-governing physical properties directly from real videos without fitting a simulator to each scene. While static visual cues merely bound an attribute within a plausible interval, pinpointing its exact value requires analyzing how that attribute shapes object dynamics across frames. Accordingly, IPE formulates estimation via Bayesian fusion in a shared latent space, computing the per-cell product of an appearance prior and a kinematic likelihood to yield a dense posterior. To ensure the kinematic likelihood extracts physical properties exclusively from motion, we introduce counterfactual mid-training, which adapts a pretrained video generator on counterfactual groups of simulated clips sharing an identical initial frame while varying a single attribute. Because both the appearance prior and the kinematic likelihood predict their own variance, the resulting posterior naturally weights each cue by its precision and handles scenes both with and without physical interaction. IPE outperforms the strongest closed-source baseline GPT-6 Astra across most real-world video benchmarks.

### 🤖 AI 总结

**一句话总结**：We present IPE (Inverse Physics Engine), a feed-forward network that recovers pixel-aligned dense maps of motion-governing physical properties directly from real videos without fitting a simulator to ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, IPE, Inverse, Physics, Engine, Video, present, feed-forward

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06280v1) | [下载PDF](https://arxiv.org/pdf/2612.06280v1.pdf)

---

## [18. HeSIV: Heterogeneous System Identification from Videos](https://arxiv.org/abs/2612.06279v1)

**作者**：Zhewen Zheng, Yuner Zhang, Chujun Tang 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-03

### 📄 论文摘要

Visual system identification fits a physical model to motion observed in video, but real scenes contain spatially varying materials, while learned constitutive models are fitted with one set of weights or one code per scene or object. HeSIV instead fits one code per particle under one frozen pretrained constitutive model, through a differentiable Material Point Method, from a start screened among 32 pretrained codes, without assigning a material family to any region. We introduce HeSIV-Bench, a synthetic multiview benchmark of seven scenes with spatially varying materials, each in two variants, for 14 trajectories. One frozen model and one fitting recipe fit all 14, across five material families, to an observed Chamfer distance of 0.073-0.280 x 10^3 mm^2, below an adapted OmniPhysGS on all 14. Without any family label, the fitted fields are below MOSIV, which is given each object's family, in observed and future error on seven of the fourteen trajectories, and the per-particle fit has a lower future error than both one-code fields, the screened start and a shared fit, on 13 of 14. On PAC-NeRF, without its family annotation, HeSIV has the lowest mean Chamfer distance.

### 🤖 AI 总结

**一句话总结**：Visual system identification fits a physical model to motion observed in video, but real scenes contain spatially varying materials, while learned constitutive models are fitted with one set of weight...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：HeSIV, Heterogeneous, System, Identification, Videos, Visual, fits, physical

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06279v1) | [下载PDF](https://arxiv.org/pdf/2612.06279v1.pdf)

---

## [19. Clay4D: A Video Dataset of Whole-Body and Hand Interactions with Deforming Clay](https://arxiv.org/abs/2612.06274v1)

**作者**：Zhewen Zheng, Simon Minami, Jyun-Ting Song 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-03

### 📄 论文摘要

Reconstructing pottery making requires tracking the potter's whole-body and hand movements alongside the changing shape of the clay. This is challenging because the hands occlude the very regions of clay being deformed, while the clay's continuous deformation makes it difficult to attach markers that remain fixed relative to the material without interfering with the shaping process. Developing and evaluating reconstruction methods therefore requires data that jointly capture body motion, detailed hand movements, and evolving clay geometry, which no existing dataset provides. To address this gap, we introduce Clay4D, a multi-view ego-exo dataset of wheel-thrown pottery, together with a markerless annotation pipeline that reconstructs the body, both hands, and clay in a shared metric frame. Clay4D contains 8 complete shaping sessions (165 sequences, 2.2 hours), recorded by 17 synchronized, calibrated exo cameras and Aria glasses, with SMPL-X body and hand annotations and time-varying clay surfaces. Our pipeline first fits SMPL-X across views and refines hand geometry through multi-view triangulation. We then leverage the reconstructed hands to guide clay reconstruction through multi-view volumetric fusion, which recovers clay occupancy across views while excluding hand-occupied regions. Finally, we aggregate occupancy across time and exploit the rotational symmetry of wheel-thrown clay to fit parametric surfaces of revolution, yielding complete and temporally consistent clay geometry. We benchmark existing monocular hand, object, and hand-object reconstruction methods on Clay4D, highlighting their limitations in reconstructing hand motion and clay deformation during shaping.

### 🤖 AI 总结

**一句话总结**：Reconstructing pottery making requires tracking the potter's whole-body and hand movements alongside the changing shape of the clay. This is challenging because the hands occlude the very regions of c...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Clay4D, Video, Dataset, Whole-Body, Hand, Interactions, Deforming

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06274v1) | [下载PDF](https://arxiv.org/pdf/2612.06274v1.pdf)

---

## [20. Freedom to Group: Gaussian Object Representations for Volumetric Instance Segmentation](https://arxiv.org/abs/2612.06273v1)

**作者**：Paul Büschl, Julia Wolleb, Ezequiel de la Rosa 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-03

### 📄 论文摘要

Recovering irregular nuclei as complete, separate objects is essential for quantitative 3D microscopy, where fragmentation distorts object counts and measured shapes. We introduce Freedom to Group, a novel volumetric instance representation framework in which learned local Gaussian elements and their object memberships directly define continuous instance fields. Given a 3D intensity volume, a network jointly refines Gaussian geometry and membership in object slots under volumetric instance-mask supervision. Elements with different positions, extents, and orientations can thus represent one irregular object. Across four nuclear test cohorts, Freedom to Group leads the evaluated methods in mean instance F1 (86.34\%) and panoptic quality (68.25\%), exceeding the strongest baseline by 2.29 and 2.34 percentage points, respectively. On held-out bone-marrow scans, it improves instance F1 from 74.67\% to 78.81\% while reducing the fraction of nuclei involved in split errors from 11.71\% to 1.79\% relative to fine-tuned CellposeDINO. Experiments with separately trained models on CT, electron microscopy, and MRI demonstrate applicability beyond nuclear microscopy. The predicted Gaussian parameters and memberships can be stored to render instance fields on different voxel grids without re-encoding the image. Freedom to Group offers a new perspective on volumetric instance segmentation: learning complex objects as groups of adaptable local shape elements with a shared identity and continuous, grid-independent instance fields.

### 🤖 AI 总结

**一句话总结**：Recovering irregular nuclei as complete, separate objects is essential for quantitative 3D microscopy, where fragmentation distorts object counts and measured shapes. We introduce Freedom to Group, a ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Freedom, Group, Gaussian, Object, Representations, Volumetric, Instance, Segmentation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06273v1) | [下载PDF](https://arxiv.org/pdf/2612.06273v1.pdf)

---

## [21. Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes](https://arxiv.org/abs/2612.06255v1)

**作者**：Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-03

### 📄 论文摘要

Despite its ability to generate photorealistic scene reconstructions, 3D Gaussian Splatting (3DGS) SLAM still faces challenges in reliable camera tracking in scenes with limited texture or poor geometric structure. Recent approaches address degeneracies through Hessian analysis and additional constraints. However, the Hessian reflects how strongly measurements constrain the solution, not necessarily how reliable those constraints are, and may become overconfident when residuals share common errors. We propose CR-GS SLAM, a joint tracker that estimates the camera pose through a Gauss-Newton optimization over robust G-ICP residuals, a map-to-frame photometric term, and a constant-velocity motion prior. Instead of trusting each term's Hessian, we correct its information using a cluster-robust sandwich estimator over image tiles, reducing confidence along directions affected by correlated residuals. Errors shared by the whole frame, which may escape tile statistics, are addressed through innovation tests between the registration estimates and the motion prior. As a result, each source of information contributes constraints according to its estimated directional reliability. Experiments on TUM RGB-D and OpenLORIS datasets show lower ATE RMSE in structureless and self-similar environments compared with several state-of-the-art methods. On OpenLORIS corridors, our method achieves the lowest error among the evaluated methods, with up to 69% reduction compared with GS-ICP SLAM, and 21% compared with Spectral GS-SLAM. The corrected information also reduces the average normalized estimation error squared (ANEES) by approximately a factor of 2.3, while running at 27 FPS on a laptop GPU.

### 🤖 AI 总结

**一句话总结**：Despite its ability to generate photorealistic scene reconstructions, 3D Gaussian Splatting (3DGS) SLAM still faces challenges in reliable camera tracking in scenes with limited texture or poor geomet...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Cluster-Robust, Information, Fusion, RGB-D, Gaussian, Splatting, SLAM, Degenerate

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06255v1) | [下载PDF](https://arxiv.org/pdf/2612.06255v1.pdf)

---

## [22. GlimpseBC: Learning Saccadic Visual Policies from Global View Demonstrations](https://arxiv.org/abs/2612.06251v1)

**作者**：Ijay Narang, Jia Deng  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-03

### 📄 论文摘要

Visual policies often process entire camera frames at every step, despite only small regions being relevant to control. In this paper, we study behavioral cloning subject to a hard pixel constraint. We introduce GlimpseBC, a simple learning algorithm in which a model jointly learns where to look and what to do from offline global view trajectories. Our model uses a differentiable crop to learn where to look from full-frame trajectories during training and a hard crop during inference, ensuring that it cannot access full-frame observations. On RoboMimic and Push-T, our models are competitive with full-frame policies (with comparable architecture) while reducing the computational cost in both training and inference. We additionally use the LIBERO-Spatial benchmark to study where narrow glimpses struggle. Code is available at https://github.com/ijay-narang/GlimpseBC.

### 🤖 AI 总结

**一句话总结**：Visual policies often process entire camera frames at every step, despite only small regions being relevant to control. In this paper, we study behavioral cloning subject to a hard pixel constraint. W...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：GlimpseBC, Learning, Saccadic, Visual, Policies, Global, View, Demonstrations

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06251v1) | [下载PDF](https://arxiv.org/pdf/2612.06251v1.pdf)

---

## [23. Dr. SAM3: Towards Generalizable Text-Prompted 3D Medical Segmentation](https://arxiv.org/abs/2612.06248v1)

**作者**：Sangwoo Youn, Xiaoke Huang, Joonhyuk Seo 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-03

### 📄 论文摘要

Text-prompted medical segmentation offers a simple interface: name a target and obtain its mask. However, even strong benchmark accuracy does not guarantee transfer: existing models, including medical adaptations of SAM3, degrade on external datasets or when computed tomography (CT) scans are preprocessed differently. We introduce Dr. SAM3, which adapts SAM3 to medical volumes by changing only its training and inference, not its architecture: training is rebalanced toward under-represented modalities and rare targets, and the model segments each slice independently or adds mask propagation between slices. On MedSegFM, the public five-modality benchmark used for training, the slice-wise model leads the evaluated models using public medical training data, with 77.8 mean semantic Dice and 40.5 mean instance F1. Without further fine-tuning, it attains the highest Dice among all evaluated text-prompted models on external CT and magnetic resonance datasets, and it segments organs in positron emission tomography, where training provides labels only for lesions, far more accurately than every baseline. Its accuracy changes by only 2.1 Dice points across three CT intensity conversions, whereas baselines adapted on the same data lose up to 37.0.

### 🤖 AI 总结

**一句话总结**：Text-prompted medical segmentation offers a simple interface: name a target and obtain its mask. However, even strong benchmark accuracy does not guarantee transfer: existing models, including medical...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Dr, 3D, SAM3, Towards, Generalizable, Text-Prompted, Medical, Segmentation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06248v1) | [下载PDF](https://arxiv.org/pdf/2612.06248v1.pdf)

---

## [24. QAPT: Question-Aware Path Tracing for Vision-Language Models](https://arxiv.org/abs/2612.06237v1)

**作者**：Jiahui Fan, Matthias Nießner  
**分类**：cs.CV, cs.GR  
**发布时间**：2026-12-03

### 📄 论文摘要

Vision-language models (VLMs) are widely applied and evaluated on rendered images inside embodied-AI or agentic loops, where they serve as a reward or critic model. Recently, physically based path tracing (PT) is increasingly adopted in such pipelines for higher-fidelity rendering, but at considerable sampling cost, especially for difficult light transports. We observe that a visually satisfying full rendering is not always necessary for a VLM to answer the question, and not all pixels and samples contribute equally to the answer accuracy. We propose QAPT, a question-aware PT pipeline that allocates samples with emphasis on the regions and path components that are most relevant to the question. We first introduce a relevance module that predicts the significance of each pixel and path component to the question, and a budget module that predicts the sampling budget. We allocate the samples according to the question relevance. After that, our renderings allow for a fine-tuned sample-aware VLM that ignores regions without useful samples to answer the question more efficiently and accurately. In evaluations on our controlled synthetic VQA dataset, QAPT achieves higher VLM accuracy than rendering and VLM acceleration baselines, using only 0.8 samples per pixel per frame on average. QAPT enables PT with VLM in the loop at an interactive frame rate ($\sim$10 frames per second) on an NVIDIA RTX 4090 GPU, with $\sim$+20/54 p.p. success rates and $\sim$1.6-2.8$\times$ end-to-end speedup, compared to other rendering baselines in two agentic scenarios.

### 🤖 AI 总结

**一句话总结**：Vision-language models (VLMs) are widely applied and evaluated on rendered images inside embodied-AI or agentic loops, where they serve as a reward or critic model. Recently, physically based path tra...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：QAPT, Question-Aware, Path, Tracing, Vision-Language, Models, VLMs, widely

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06237v1) | [下载PDF](https://arxiv.org/pdf/2612.06237v1.pdf)

---

## [25. Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207v1)

**作者**：Jian Zhang, Bangya Liu, Nuo Chen 等 9 位作者  
**分类**：cs.CV, cs.GR, cs.LG, cs.RO  
**发布时间**：2026-12-03

### 📄 论文摘要

Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing a frozen video model, we find that it can already transfer content from a reference view to a target view; what it lacks is precise camera control. We further analyze camera control fidelity across existing conditioning paradigms and introduce an architecture that accurately routes conditioning signals to their target frames. This design lets a single model handle both sparse-view and continuous-trajectory NVS, closing a longstanding divide between the two. Combining this architecture with carefully designed training and data recipes, our model, ViewNeXt, achieves the best perceptual quality across a wide range of benchmarks and more accurate camera control than geometry-conditioned methods. Remarkably, the entire training curriculum takes only 650 GPU hours, further substantiating our principle.

### 🤖 AI 总结

**一句话总结**：Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the back...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, Diffusion-Based, View, Synthesis, Revisited, Pretrained, video, models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06207v1) | [下载PDF](https://arxiv.org/pdf/2612.06207v1.pdf)

---

## [26. RealRecon: Learning 3D Reconstruction on Real-World Data](https://arxiv.org/abs/2612.06201v1)

**作者**：Nicolas von Lützow, Katharina Schmid, Matthias Nießner  
**分类**：cs.CV  
**发布时间**：2026-12-03

### 📄 论文摘要

3D generative models reconstruct complete and detailed geometry from a handful of images, yet they learn almost exclusively from synthetic data, since real-world captures are incomplete and cannot trivially serve as targets for denoising-based training. We present RealRecon, which facilitates training a scene-level generative 3D reconstruction model on real-world data. A teacher trained on synthetic scenes with simulated scans completes real-world scans. A student is then trained on the completed scenes for 3D reconstruction from posed images, exposing it to real-world images and geometry. RealRecon outperforms state-of-the-art baselines for scene reconstruction on real-world datasets, and its teacher those for scan completion. For appearance, a single texture model generates physically based materials together with an RGB texture that bakes the lighting of the capture. Unlike materials, this texture can be supervised from real images, so that appearance is trained on real-world data too, and it matches the captures more closely than relit materials.

### 🤖 AI 总结

**一句话总结**：3D generative models reconstruct complete and detailed geometry from a handful of images, yet they learn almost exclusively from synthetic data, since real-world captures are incomplete and cannot tri...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, RealRecon, Learning, Reconstruction, Real-World, Data, generative, models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06201v1) | [下载PDF](https://arxiv.org/pdf/2612.06201v1.pdf)

---

## cs.LG

## [27. What Extra Euler Steps Reveal About Residual Networks: Feature Dynamics in Weight-Tied and Untied Stages](https://arxiv.org/abs/2612.06303v1)

**作者**：Jaume Ivars Grimalt  
**分类**：cs.LG  
**发布时间**：2026-12-03

### 📄 论文摘要

Residual blocks compute x + f(x), the form of one explicit Euler step, but whether trained residual networks behave as integrators of an ordinary differential equation (ODE) is still debated. We probe trained networks at inference without retraining: each block is applied R times with step 1/R, which keeps the integration horizon and only refines the resolution. On ConvNeXt, Swin and ResNet, 128-fold refinement costs less than one ImageNet top-1 point, whereas changing the horizon drops accuracy to about 1% and interpolating the weights of consecutive blocks costs 8 to 23 points. A trained stage is therefore a sequence of one ODE per block, not a single ODE with weights that vary smoothly in depth. The refined path also shows how a stage transports its features. In ConvNeXt-T, the nine blocks of stage 3 write nearly orthogonal directions that no later block undoes, so the path turns sharply at every block boundary. When the nine blocks share one set of weights, the same stage becomes a single smooth flow: with 34% fewer parameters it loses 1.40 top-1 points (two runs per model under one recipe), and the frozen later layers of the same network already classify its state at 72.2% after three of the nine blocks, against 32.5% for the standard model. We focus on vision; the probe needs no retraining, and transformer language models, looped ones in particular, are the natural next test. Code: https://github.com/jaume2000/dynamics_skip_nn

### 🤖 AI 总结

**一句话总结**：Residual blocks compute x + f(x), the form of one explicit Euler step, but whether trained residual networks behave as integrators of an ordinary differential equation (ODE) is still debated. We probe...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：What, Extra, Euler, Steps, Reveal, About, Residual, Networks

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06303v1) | [下载PDF](https://arxiv.org/pdf/2612.06303v1.pdf)

---

## [28. Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development](https://arxiv.org/abs/2612.06239v1)

**作者**：Philipp Stark, Alexandros Sopasakis, Ola Hall 等 4 位作者  
**分类**：cs.LG, econ.GN  
**发布时间**：2026-12-03

### 📄 论文摘要

Regional opportunities for industrial development arise when local conditions favor particular economic activities. These conditions depend in part on a region's existing industry profile and on the economic relationships among its activities. Heterogeneous data sources on mobility, production, and firm ownership provide complementary evidence about this underlying industrial structure. We therefore develop a multi-view representation-learning framework for industries that integrates these different sources into a shared latent representation. By using graph diffusion, the framework captures both direct and indirect connections between industries. Applied to Swedish industries over three decades and three classification versions, the learned representation places industries from different classification periods within a common latent space. To evaluate this operationalization of opportunity, we construct an opportunity-density measure by combining latent similarity with local industry size. Higher opportunity density is consistently associated with industry entry and startup formation and with lower industry exit. Across classification periods, a one-standard-deviation increase in opportunity density is associated with 5.3-6.2 percentage-point higher industry-entry probabilities (117-136% of baseline rates), 8.9-13.7 percentage-point lower industry-exit probabilities (145-208%), and 1.1-1.7 percentage-point higher startup-formation probabilities (131-187%). Opportunity density remains associated with these outcomes in 41 of 42 models after accounting for information contained in the individual data sources. Our machine-learning framework shows how heterogeneous data can be integrated into a common latent structure and used to operationalize regional opportunity spaces, providing a new approach to studying industrial path development.

### 🤖 AI 总结

**一句话总结**：Regional opportunities for industrial development arise when local conditions favor particular economic activities. These conditions depend in part on a region's existing industry profile and on the e...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Multi-View, Representation, Learning, Regional, Opportunity, Spaces, Industrial, Path

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06239v1) | [下载PDF](https://arxiv.org/pdf/2612.06239v1.pdf)

---

## [29. Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223v1)

**作者**：Andy Zeyi Liu, Haoran Sun, Yagiz Devre 等 9 位作者  
**分类**：cs.LG, cs.AI, cs.CV, stat.ML  
**发布时间**：2026-12-03

### 📄 论文摘要

The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics. However, until now, there has been no systematic study of how JEPA pretraining scales. In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately 170,000 hours of video data. We establish an empirical scaling law for training to convergence, a protocol that reflects the current practice of training for more than one pass over data mixtures due to the limited amount of available data. We show that the test loss correlates strongly with downstream performance on tasks across image recognition, video understanding, and robotic manipulation as a function of scale, indicating that the reduction in test loss predicted by our scaling law translates into improved capabilities. We further study the limit of fresh data by fitting a scaling law over one nominal pass, composed mostly of fresh data, and make contact with scaling laws found in the prior literature. Both scaling laws show that LeVJEPA is data efficient, more so on fresh data, and that its compute-optimal allocation assigns a larger share of additional compute to model size than to data. On fresh data, the compute-optimal data size grows nearly as the square root of the model size, suggesting that training on fresh data at larger scales may be possible with aggressive scaling of model parameters, which becomes more useful as fresh data become harder to obtain.

### 🤖 AI 总结

**一句话总结**：The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest d...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Scaling, Laws, End-to-End, LeVJEPA, Pretraining, Compute, Data-Efficient, Representation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06223v1) | [下载PDF](https://arxiv.org/pdf/2612.06223v1.pdf)

---

## [30. What a Full Patch Can Tell Us About a Sparse Transcoder: Native readout responses from local slopes to donor replacement](https://arxiv.org/abs/2612.06206v1)

**作者**：Rafał Wrona  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-03

### 📄 论文摘要

In Gemma-3-270M we replaced one MLP input of a recipient prompt with that of its donor and measured the change in a pronoun logit margin. A public sparse transcoder predicted that change with relative RMS error 0.101. For small edits toward the same donor, its fixed-mask derivative had a readout correlation of 0.449 with the native derivative. We varied the edit size in 29 signal-qualified model-layer-readout cells from five FP32 checkpoints, keeping layer, prompts and downstream computation fixed. At 5% of the donor displacement the native first-order (Taylor) prediction had lower error in every cell. At the donor endpoint the transcoder beat Taylor in 25, but Taylor is a weak comparator there (median error 0.942, close to that of predicting no change). Four evaluations of the native Jacobian along the edit path (IG4) had lower error than the transcoder in all 23 cells where we measured them, and a ridge map fitted on FIT records did in 13 of 29. We also compared the transcoder with native MLP neurons, keeping as many per endpoint as it has active gated features on average. The result depends on how the neurons are centered. With a general-text center the transcoder won in all four cells selected as endpoint successes, two by small margins. With a center from unlabelled task prompts, native neurons won in two of five cells and three differences were unresolved.

### 🤖 AI 总结

**一句话总结**：In Gemma-3-270M we replaced one MLP input of a recipient prompt with that of its donor and measured the change in a pronoun logit margin. A public sparse transcoder predicted that change with relative...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Us, What, Full, Patch, Can, Tell, About, Sparse

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.06206v1) | [下载PDF](https://arxiv.org/pdf/2612.06206v1.pdf)

---

