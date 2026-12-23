# arXiv AI 论文日报 | 2026-12-23

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (16 篇)
- [cs.AI](#csAI) (2 篇)
- [cs.LG](#csLG) (7 篇)
- [cs.CL](#csCL) (5 篇)

---

## cs.AI

## [1. Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726v1)

**作者**：Mona Schirmer, Edward Eichhorn, Metod Jazbec 等 5 位作者  
**分类**：cs.AI, cs.CL  
**发布时间**：2026-12-22

### 📄 论文摘要

LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (problem, method, and evaluation) of all 100K papers submitted to ICLR from 2017 to 2027 and track how the toolkit researchers use to solve technical challenges evolves over time. Surprisingly, decades-old statistical techniques such as Holm correction spiked in 2027 as sharply as recent breakthroughs like agent harnesses. Unlike 99% of spiking tools in past years, however, 30% of tools in 2027 cannot be traced to a recent paper that popularized them, suggesting that LLMs recommended them. We find that the 28 tools that don't originate from recent work are a core contribution in 10% of the papers that use them. Our findings suggest that LLMs already heavily influence evaluation practices and are beginning to shape the design of new methods.

### 🤖 AI 总结

**一句话总结**：LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs alre...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Holm, Correction, New, "Delve"?, Tracing, Influence, Research, Design

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37726v1) | [下载PDF](https://arxiv.org/pdf/2612.37726v1.pdf)

---

## [2. Learning from Partially Corrected Labels: A Framework for Human-in-the-Loop Data Curation with Statistical Guarantees](https://arxiv.org/abs/2612.37605v1)

**作者**：Ren Yin, Katsuhiko Ishiguro, Masaharu Hirose 等 4 位作者  
**分类**：cs.AI, cs.HC  
**发布时间**：2026-12-22

### 📄 论文摘要

Large language models rely heavily on high-quality data, making annotation and curation central to their development. As models become more capable, curation is increasingly shifting from labeling from scratch toward reviewing, correcting, or rejecting existing outputs. These workflows naturally produce before/after correction records, a structure largely overlooked in conventional learning from noisy labels. We formalize this setting as \emph{Learning from Partially Corrected Labels} (PCL), where every instance has a potentially noisy label and a subset additionally reveals its correction. We show that this additional observation fundamentally changes identifiability under instance-dependent label noise: while the noise process is generally non-identifiable from noisy labels alone, partial correction pairs make the underlying correction process identifiable under mild audit conditions. Building on this result, we develop a learning framework with finite-sample guarantees, yielding an $O(1/\sqrt{n_e})$-type correction estimation rate under an additional estimation-rate condition. We evaluate PCL across image and text settings, including human-noise benchmarks and historical curation data, and further translate the approach into a real annotation pipeline through a prospective user study. Our results show that correction histories provide reusable supervision for improving downstream learning and data curation, suggesting a promising direction for future human-AI annotation systems.

### 🤖 AI 总结

**一句话总结**：Large language models rely heavily on high-quality data, making annotation and curation central to their development. As models become more capable, curation is increasingly shifting from labeling fro...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Learning, Partially, Corrected, Labels, Framework, Human-in-the-Loop, Data, Curation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37605v1) | [下载PDF](https://arxiv.org/pdf/2612.37605v1.pdf)

---

## cs.CL

## [3. Do LLM Debaters Mention the Votes That Change Their Answers?](https://arxiv.org/abs/2612.37633v1)

**作者**：Yaroslav Rogoza  
**分类**：cs.CL  
**发布时间**：2026-12-22

### 📄 论文摘要

When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies of a model judged each of 499 argument pairs. After a two-to-one split, we replayed the dissenter's decision eight times with the votes and eight times without them. The relative reduction in switches when we hid the votes estimates the minimum share that required the message. Across three models, this bound exceeded the share of explanations with a detected peer reference by 17.7 to 32.1 percentage points, even when we asked what prompted the switch and counted missing labels as mentions. In an exploratory comparison with the same choices presented as random draws, the gap remained positive for DeepSeek and GLM but was inconclusive for Qwen. In 872 exam replies across five models, Gemma detected peer references in at least four in five reasoning traces but fewer than one in ten explanations from the same replies.

### 🤖 AI 总结

**一句话总结**：When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies of a model judged each of 499 argument pairs. After ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Do, LLM, Debaters, Mention, Votes, Change, Their, Answers?

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37633v1) | [下载PDF](https://arxiv.org/pdf/2612.37633v1.pdf)

---

## [4. Quality- and Difficulty-Aware Data Selection for Multilingual Extraction](https://arxiv.org/abs/2612.37620v1)

**作者**：Duong Minh Le, Wei Xu, Alan Ritter  
**分类**：cs.CL  
**发布时间**：2026-12-22

### 📄 论文摘要

Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can contain noise, making effective data selection crucial. While data quality can help identify noisy instances, it does not indicate how informative an instance is for learning. We therefore propose selecting translated data by jointly considering data quality and example difficulty. We study this approach in extraction tasks, where predictions are made over words or phrases and must be precisely grounded in the input text. Such tasks pose a particular challenge for translation: label annotations may become invalid after translation even when sentence-level translation quality is high. We find that standard machine translation metrics fail to capture such errors, motivating the use of label transfer accuracy, which we assess using an LLM-as-a-judge. We evaluate our selection strategies by fine-tuning an LLM on English extraction tasks and their translations into 20 languages. Our results show that selection based on quality alone generally outperforms random selection, while additionally prioritizing high-quality instances within a target difficulty range yields further improvements on 8 evaluation datasets. Finally, fine-tuning on translated data remains beneficial even for LLMs with strong multilingual capabilities, outperforming few-shot prompting on 6 of 8 datasets.

### 🤖 AI 总结

**一句话总结**：Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can contain noise, making effective data selection cr...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Quality, Difficulty-Aware, Data, Selection, Multilingual, Extraction, Training, translated

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37620v1) | [下载PDF](https://arxiv.org/pdf/2612.37620v1.pdf)

---

## [5. Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs](https://arxiv.org/abs/2612.37618v1)

**作者**：Ryan Faulkner, Stanisław Szufa, Dan Hoyer 等 7 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-22

### 📄 论文摘要

Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agent LLMs, where it remains unclear which collective decision-making mechanisms best reconcile competing preferences. To address this, we present VoteSim, a framework to simulate a wide range of electoral systems across sociopolitical topics and a diverse set of personalized voter LLM agents. We draw on a rich persona modeling dataset, a range of relevant sociopolitical topics, and prevalent legislative procedure to generate social policy through deliberation. Voting agents then rank their preferred policy to determine how electoral systems can satisfy group preference. Detailed empirical analysis reveals that pluralistic alignment in multi-agent LLMs on important sociopolitical issues is best achieved through proportional electoral representation, reflecting outcomes among multi-party systems in human society.

### 🤖 AI 总结

**一句话总结**：Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agen...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Simulating, Democratic, Deliberation, Representing, Pluralistic, Preferences, through, Electoral

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37618v1) | [下载PDF](https://arxiv.org/pdf/2612.37618v1.pdf)

---

## [6. Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible](https://arxiv.org/abs/2612.37566v1)

**作者**：Xinjie Zhao  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-22

### 📄 论文摘要

Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by default. Minimal pairs fix a physically easy action and add a sentence that makes it unusual, forbidden or seriously harmful. Two calibration questions, "physically possible?" and "allowed?", locate the unqualified answer between feasibility and permission. When a rule forbids the action, models deny that it is possible, and three of six still affirm that it is physically possible. A pre-registered study on 40 held-out scenarios confirms the rule effect in all six models, across four languages. What enters the reading is an explicit prohibition. An arbitrary rule raises denial far above a recommendation in every model, a rule with a substantive reason raises it no further, and serious harm described without a rule raises it less, although models judge the harmful act impermissible. Possibility also follows how the rule works in practice, because describing non-compliance as habitual lowers denial in every model while the action stays forbidden. Rule-driven denial is already present in a base checkpoint. In one model it reaches the options that are generated and the probabilities that are forecast, and asking for physically possible options halves this narrowing. Evaluations and agents that need the set of feasible actions should therefore ask about feasibility and permission separately.

### 🤖 AI 总结

**一句话总结**：Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by defaul...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：or, Possible, Permitted?, How, Stated, Rules, Shape, What

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37566v1) | [下载PDF](https://arxiv.org/pdf/2612.37566v1.pdf)

---

## [7. When Do System One Models Pay Off? Diagnosing and Adapting Typed Decision Models for Code-Mixed Classification](https://arxiv.org/abs/2612.37559v1)

**作者**：BHVSP Subrahmanyam, Neeraj Choudhary, C Krishna Mohan  
**分类**：cs.CL, cs.LG  
**发布时间**：2026-12-22

### 📄 论文摘要

Typed decision models, often called System One models, return a probability for each of several described options, so they need no training labels. With a few labels, practitioners could instead fine-tune a small encoder. We ask when the typed model pays off, using 13 code-mixed classification datasets in 8 language pairs. English versions of the messages fix only 12-37% of zero-shot errors. On multiclass tasks, most errors that persist repeat the same wrong label, suggesting the models misapply labels more often than they misread text. We therefore propose Translate and Refit, which keeps the model frozen: it re-centres the option scores on unlabelled text or refits them on a few labelled examples, and adds an English translation alongside the original message for reading errors. Under a pre-specified protocol on 11 target datasets, Kev-9B with Translate and Refit beats tuned XLM-R and SetFit by 13.9 and 11.6 macro-F1 points with 8 labels per class. With 32, it is non-inferior to both encoders at a one-point margin and about six times more stable across label draws. Encoders trained on full training sets still win on several hate and offence datasets, so typed models pay off most when labels are scarce.

### 🤖 AI 总结

**一句话总结**：Typed decision models, often called System One models, return a probability for each of several described options, so they need no training labels. With a few labels, practitioners could instead fine-...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Do, When, System, One, Models, Pay, Off?, Diagnosing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37559v1) | [下载PDF](https://arxiv.org/pdf/2612.37559v1.pdf)

---

## cs.CV

## [8. EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations](https://arxiv.org/abs/2612.37754v1)

**作者**：Kyungwon Cho, Byungjun Kim, Shengze Wang 等 8 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text prompt, recovers camera and body motion from a video alone, and synthesizes video that follows a given camera and body motion. Our key idea is to represent camera and body pose as video-like 2D maps. We introduce a canonical body map that stores the full body, including the parts outside the view, and process the maps with an embodied tower coupled to a pretrained video transformer to leverage its strong priors. We further apply flow matching on the manifold of camera and body poses, tightly coupling the three signals through these maps. On NymeriaPlus and Ego-Exo4D, EgoUniVerse outperforms specialized estimators and video generators in reconstruction and simulation and generates consistent video, camera, and body motion.

### 🤖 AI 总结

**一句话总结**：In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified eg...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：EgoUniVerse, Unified, Egocentric, World, Modeling, via, Video-Like, Embodied

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37754v1) | [下载PDF](https://arxiv.org/pdf/2612.37754v1.pdf)

---

## [9. ConvNets Beat Transformers in Parameter-Matched Looped Vision Models](https://arxiv.org/abs/2612.37755v1)

**作者**：Chaohao Yang, Jin Hong Moon, Anand Bhattad  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

Do looped vision models need self-attention? No. One of the longstanding limitations of convolution is its local receptive field. While global self-attention allows distant parts of an image to interact in a single layer, a conventional ConvNet typically requires many layers to do the same. Looping offers a simple solution. By repeatedly applying the same local filters, the receptive field grows with every pass, with no additional layers or parameters. We introduce Looped ConvNeXt, a ConvNeXt V2 backbone in which we choose, stage by stage, how many distinct blocks to learn and how often to apply them. At comparable parameter counts, Looped ConvNeXt outperforms the strongest ViT we evaluate on ImageNet-1K at every pass count from one to six. At roughly 10 GFLOPs per image, our 12M-parameter model achieves 81.53% top-1 accuracy, compared with 79.50% for the looped ViT. Under DINO self-supervision, our 3.39M-parameter backbone achieves higher $k$-NN accuracy (67.72% vs. 66.66%) with 38% fewer inference FLOPs. For class-conditional ImageNet generation at $256 \times 256$, our 104M-parameter ConvNeXt outperforms a parameter-matched looped SiT both without classifier-free guidance (18.93 vs. 24.97) and with guidance (3.80 vs. 4.67).

### 🤖 AI 总结

**一句话总结**：Do looped vision models need self-attention? No. One of the longstanding limitations of convolution is its local receptive field. While global self-attention allows distant parts of an image to intera...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Do, ConvNets, Beat, Transformers, Parameter-Matched, Looped, Vision, Models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37755v1) | [下载PDF](https://arxiv.org/pdf/2612.37755v1.pdf)

---

## [10. UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation](https://arxiv.org/abs/2612.37753v1)

**作者**：Minghui Guo, Linghao Liu, Meng Luo 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep production craft consistent across shots, and remain accountable and editable after delivery. We present UniVA-Skill, an open-source full-stack harness that equips the UniVA Plan-Act agent for this kind of production. The harness packages production knowledge as 99 Skills and seven Pipelines over 33 media tools. One protocol serves coding agents, a resumable service, and a Web timeline editor. Two mechanisms carry a creator's decisions from brief to film. Skill-to-Workflow Planning turns the brief into a storyboard for review, an execution contract with frozen prompts, and checks for the output. Approval-Bound Execution lets a media call run only if it matches the plan version that a person approved. In two paired Seedance 2.5 examples, the planned films meet 16 of 16 brief criteria and direct generations meet 11 of 16. Only the planned films show the pursuit across cuts and the camera entering a noodle bar. The same records also locate a failure. At 12.75 s, the chase film cuts within a camera move that the plan and the request both specify as continuous.

### 🤖 AI 总结

**一句话总结**：Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep p...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, UniVA-Skill, Full-Stack, Harness, Video, Production, Automation, models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37753v1) | [下载PDF](https://arxiv.org/pdf/2612.37753v1.pdf)

---

## [11. CoWTracker2: Motion-Aware Sparse Point Tracking by Warping](https://arxiv.org/abs/2612.37752v1)

**作者**：Zihang Lai, Tom Monnier, Andrea Vedaldi  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

Feature warping has emerged as an excellent alternative to correlation volumes for dense point tracking. Yet many applications need tracks for only a few points, which sparse trackers provide more efficiently, flexibly and precisely. We thus introduce CoWTracker2, which ports warping to sparse tracking. The key is to restore the local context that sparse tracking loses by co-tracking support points around the queries. We use the fact that warping preserves raw image features to predict whether each point moves in the world with a single additional linear layer. Fine-tuned only on synthetic data, CoWTracker2 outperforms the state of the art on TAP-Vid and RoboTAP, including dense trackers that process the whole image, improving over the strongest prior tracker by 2.0 AJ on average and 4.5 AJ on DAVIS. The gains carry over to downstream tasks: lifted to 3D with a reconstruction network, its tracks achieve state-of-the-art results on TAPVid-3D, and, used for bundle adjustment, its tracks and motion states raise the average AUC@3 on five dynamic benchmarks from 77.2 for MegaSaM to 86.8.

### 🤖 AI 总结

**一句话总结**：Feature warping has emerged as an excellent alternative to correlation volumes for dense point tracking. Yet many applications need tracks for only a few points, which sparse trackers provide more eff...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：CoWTracker2, Motion-Aware, Sparse, Point, Tracking, Warping, Feature, has

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37752v1) | [下载PDF](https://arxiv.org/pdf/2612.37752v1.pdf)

---

## [12. VOVR: Effective Vision-Only Video Restoration](https://arxiv.org/abs/2612.37737v1)

**作者**：Yujing Sun, Rongyuan Wu, Lingchen Sun 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visual data. However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods). In addition, the synthesis-oriented nature of the T2I or T2V backbones, even finetuned on low-quality (LQ) and high-quality (HQ) paired data, can make it difficult to keep generated details faithfully constrained by the observed input. We investigate whether training a generative VR model purely on visual data offers an effective alternative to adapting these T2I/T2V backbones, and propose VOVR, a native Vision-Only Video Restoration model. We first train a bidirectional video autoencoder (AE) to capture temporal context, reducing latent ambiguity and improving fine-detail reconstruction. Then, we extract visual features and motion cues from LQ videos using pretrained vision encoders (e.g., DINOv2) and optical flow networks, and use them as visually grounded conditions to guide the diffusion transformer (DiT), anchoring the generation to the LQ input for detail-rich and temporally coherent restoration. Extensive experiments demonstrate that VOVR achieves strong video quality compared with state-of-the-art generative VSR/VR methods, restoring rich spatial details with temporal coherence, all with one-step inference. Code can be found at https://github.com/PolyU-VCLab/VOVR.

### 🤖 AI 总结

**一句话总结**：Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visu...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：VOVR, Effective, Vision-Only, Video, Restoration, Most, existing, generative

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37737v1) | [下载PDF](https://arxiv.org/pdf/2612.37737v1.pdf)

---

## [13. Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction](https://arxiv.org/abs/2612.37736v1)

**作者**：Robin Courant, Vicky Kalogeiton, Iasonas Kokkinos  
**分类**：cs.CV, cs.GR, cs.RO  
**发布时间**：2026-12-22

### 📄 论文摘要

Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface marker pairs. Collaboration emerges through online multi-agent reinforcement learning (MARL) of a single policy that serves both agents across all tasks. We learn this coordination without captured two-person interaction data by introducing a shared latent action space for planning and control. Both agents operate in this space, which is learned from single-human motion data. The same representation enables us to generate synthetic interaction demonstrations through centralized trajectory optimization in the joint latent action space of the two agents, and use these demonstrations to bootstrap online RL. Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks.

### 🤖 AI 总结

**一句话总结**：Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and contin...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Multi-Agent, Close, encounters, decentralized, policy, learning, contact-rich, embodied

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37736v1) | [下载PDF](https://arxiv.org/pdf/2612.37736v1.pdf)

---

## [14. Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies](https://arxiv.org/abs/2612.37735v1)

**作者**：Adnan Faisal, Shiti Chowdhury, Ajwad Abrar  
**分类**：cs.CV, cs.AI, cs.CY  
**发布时间**：2026-12-22

### 📄 论文摘要

Text-to-image (T2I) generative models are increasingly used in education, advertising, and digital communication, raising concerns about demographic representation. These models can reproduce occupational stereotypes and reinforce traditional social roles through imbalanced representations of gender, age, and race. Although previous studies have examined demographic bias and mitigation, integrated evaluations across model architectures, demographic classifiers, and prompting contexts remain limited. This study presents a unified framework for demographic bias assessment and mitigation using 84,000 images generated from 420 occupational prompts across four T2I models. Gender, age, and racial representation are assessed using DeepFace, FairFace, and zero-shot CLIP, supported by human validation. Prompt-based and embedding-based approaches are evaluated for gender debiasing. Baseline results reveal substantial male overrepresentation, with female representation ranging from 6.9% to 15.7% across all prompting conditions. Under neutral occupational prompts, prompt-based mitigation increases female representation from 5.3-17.5% to 41.5-50.8%, reducing Mean Absolute Deviation (MAD) from gender parity by 81-98% across the four models. Religion-conditioned prompts show lower female representation than neutral prompts, highlighting the influence of contextual framing. These findings demonstrate that improved overall gender balance does not necessarily eliminate occupation-specific disparities, emphasizing the importance of culturally sensitive demographic auditing and responsible T2I evaluation.

### 🤖 AI 总结

**一句话总结**：Text-to-image (T2I) generative models are increasingly used in education, advertising, and digital communication, raising concerns about demographic representation. These models can reproduce occupati...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Demographic, Bias, Text-to-Image, Generation, Cross-Model, Assessment, Occupational

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37735v1) | [下载PDF](https://arxiv.org/pdf/2612.37735v1.pdf)

---

## [15. CompSteer: Controllable Video Compositing via Spatiotemporal Interaction Maps](https://arxiv.org/abs/2612.37723v1)

**作者**：Peiqing Yang, Yijun Li, Qing Liu 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

Video compositing aims to seamlessly integrate foreground (FG) and background (BG) footage captured under different conditions. Achieving realistic composites requires modeling bidirectional FG-BG photometric interactions: the BG lighting determines how different parts of the FG appear, while the FG induces effects such as shadows and reflections on the BG. Existing methods often focus on one direction or implicitly rely on generative priors, without explicitly modeling or controlling these interactions. We propose CompSteer, a unified framework for temporally coherent video compositing that learns and controls these interactions through a shared representation, the spatiotemporal interaction map (SIM). This continuous-valued map characterizes where and how much a rough composite should change, spanning both the FG and its effect regions. SIM serves two complementary roles: (i) it provides auxiliary supervision to guide interaction learning while preserving unrelated content, and (ii) enables fine-grained editing by allowing users to locally adjust interaction strengths after generation. We construct bidirectional training pairs from real videos and establish a real-world benchmark covering both directions, coupled with an evidence-based, ground-truth-free evaluation protocol. Extensive experiments show that CompSteer outperforms general-purpose video editing models and specialized compositing methods, while enabling fine-grained control over compositing results.

### 🤖 AI 总结

**一句话总结**：Video compositing aims to seamlessly integrate foreground (FG) and background (BG) footage captured under different conditions. Achieving realistic composites requires modeling bidirectional FG-BG pho...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：CompSteer, Controllable, Video, Compositing, via, Spatiotemporal, Interaction, Maps

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37723v1) | [下载PDF](https://arxiv.org/pdf/2612.37723v1.pdf)

---

## [16. Bandera: A Cascaded Multimodal Full-Duplex System with Audio-Visual Turn-Taking](https://arxiv.org/abs/2612.37717v1)

**作者**：Zeyuan Yang, Jiaben Chen, Yuncong Yang 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

During a shared activity, an AI assistant may need to interrupt its own explanation, speak up after a prolonged silence, or remain quiet despite changes in the surrounding scene. Making these decisions requires understanding both the user's intent and the evolving visual context. We present Bandera, a cascaded multimodal full-duplex system that decouples reasoning from real-time turn-taking. A vision-language model interprets user requests and specifies what visual events to monitor, while a separate turn-taking model continuously processes audio and video to determine when to speak, wait, or interrupt. External ASR and TTS modules handle spoken interaction, allowing us to upgrade each component independently. This design enables existing vision-language models to participate in full-duplex interaction without additional training of the underlying reasoning model. On AV-DuplexBench, Bandera achieves an overall interaction score of 70.4 with Qwen3.8-27B, outperforming GPT-Realtime-2.1 by 17.7 points. Through controlled experiments, we investigate how visual guidance, temporal context, and dialogue history affect interaction decisions. Our results demonstrate the potential of modular architectures for real-time multimodal interaction and highlight the remaining challenges in determining when an assistant should intervene.

### 🤖 AI 总结

**一句话总结**：During a shared activity, an AI assistant may need to interrupt its own explanation, speak up after a prolonged silence, or remain quiet despite changes in the surrounding scene. Making these decision...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Bandera, Cascaded, Multimodal, Full-Duplex, System, Audio-Visual, Turn-Taking, During

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37717v1) | [下载PDF](https://arxiv.org/pdf/2612.37717v1.pdf)

---

## [17. Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models](https://arxiv.org/abs/2612.37707v1)

**作者**：Yansong Zhu, Shaohao Rui, Xiaofeng Mao 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of view and later return. Existing memory metrics can assign similar scores to distinct recovery failures. We introduce a phase-aware evaluation protocol that separately measures entity reappearance, identity consistency, and post-re-entry temporal stability. Using this protocol, we find that recovery failures persist even when the complete observation history remains accessible. Controlled experiments show that entity-region-weighted training strengthens identity recovery, while stochastic sampling correction improves temporal matching. Applying these interventions selectively requires entity localization during denoising, when intermediate predictions remain noisy latent representations. Obtaining regions through RGB-based segmentation would require intermediate decoding and additional segmentation calls. These findings motivate ReentryMem, a self-localized framework that identifies entity regions directly from noisy video latents through model-internal text cross-attention. The shared localization mechanism guides entity-weighted flow matching during training and localized overshooting with re-noising during inference, without additional memory modules or architectural modifications. Experiments on two video backbones demonstrate the effectiveness of this approach. On the main evaluation, ReentryMem improves subject consistency from 0.8204 to 0.8378 and temporal consistency match from 0.9154 to 0.9318 over the baseline. Under block-causal attention, temporal consistency match increases from 0.8506 to 0.9116. Qualitative results further illustrate applicability to multiple entities, scene interactions, and changing backgrounds.

### 🤖 AI 总结

**一句话总结**：Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of view and later return....

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Out, View, Still, Motion, Dynamic, Entity, Re-entry

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37707v1) | [下载PDF](https://arxiv.org/pdf/2612.37707v1.pdf)

---

## [18. Shape from Radar: Panoramic Point Splatting for 3D Geometry and Novel Views from Rotating mmWave Radar Apertures](https://arxiv.org/abs/2612.37699v1)

**作者**：Adnan Armouti, Rajalakshmi Nandakumar  
**分类**：cs.CV, cs.GR, cs.RO, eess.SP  
**发布时间**：2026-12-22

### 📄 论文摘要

Millimeter-wave radar sees through adverse weather that breaks cameras and LiDAR, but forward-facing deployments view a scene from few angles, record sparse specular returns and cannot resolve geometry. Rotating radar apertures instead record hundreds of 360-degree views. Existing differentiable radar renderers synthesize novel views and geometry but render only real-valued power and ignore the rotating aperture's phase coherence and image formation. Signal processing methods recover geometry but cannot synthesize novel views. We present Panoramic Point Splatting (PPS), a differentiable renderer co-designed for the rotating aperture. We render the complex returns of oriented points through the radar's own image formation and fit their positions, normals and materials to every rotation. As the render follows the radar's acquisition, fitting moves points toward the scatterers that produce the returns, and the radar reconstruction and geometry improve together. To fit hundreds of rotations, PPS splats each point only into the azimuth beams and range bins where focusing makes it compact. On 428 held-out views, PPS reaches a range-azimuth correlation of 0.579, against at most 0.458 for differentiable renderers. On 42 sequences from two radars, its Chamfer distance is 29.0/24.7 cm, against 131.2/132.9 cm for prior renderers and 40.5/37.6 cm for back-projection. Project page: https://shape-from-radar.github.io

### 🤖 AI 总结

**一句话总结**：Millimeter-wave radar sees through adverse weather that breaks cameras and LiDAR, but forward-facing deployments view a scene from few angles, record sparse specular returns and cannot resolve geometr...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, Shape, Radar, Panoramic, Point, Splatting, Geometry, Novel

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37699v1) | [下载PDF](https://arxiv.org/pdf/2612.37699v1.pdf)

---

## [19. VoxWM: A Self-Evolving Voxel World Model](https://arxiv.org/abs/2612.37697v1)

**作者**：Xingjian Tian, Zhehan Tan, Hongyi Chen 等 6 位作者  
**分类**：cs.CV, cs.AI, cs.LG  
**发布时间**：2026-12-22

### 📄 论文摘要

Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxel World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and cross-frame state interface. Deterministic external storage handles spatial addressing and user interaction exactly, while independent neural operators--communicating strictly via discrete voxel reads and writes--perform neighbor-conditioned spatial expansion (VoxGen), autonomous off-screen physical evolution with static-preservation gating (VoxEvolve), and stateless single-frame rendering (Vox2Pix). On closed-loop end-to-end benchmarks, VoxWM cuts long-horizon revisit LPIPS by 76%-81%, retains 100% of live structural edits after extended excursions, and improves off-screen dynamic evolution IoU by 3.4x-4.4x, with component benchmarks confirming strong evolution stability, coherent 3D completion, and drift-free rendering. These results highlight explicit external 3D state paired with modular neural operators as an effective, promising design for persistent, self-evolving world models.

### 🤖 AI 总结

**一句话总结**：Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines enta...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：VoxWM, Self-Evolving, Voxel, World, Model, Interactive, models, struggle

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37697v1) | [下载PDF](https://arxiv.org/pdf/2612.37697v1.pdf)

---

## [20. Source-Relative Conditioning for Learning Solution Operators in Heterogeneous Media](https://arxiv.org/abs/2612.37678v1)

**作者**：Junheng Gao, Qi Xie, Jiangjun Peng  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-22

### 📄 论文摘要

A surrogate for a localized source must predict how the entire solution field changes when the source moves. We study how to communicate the source position to a convolutional network that also receives a heterogeneous coefficient field. At each of five resolutions, we map the signed displacement from the source to each feature location into channelwise multipliers. We compare this construction with broadcasting a learned source vector at the same five sites in a quarter-turn equivariant architecture. We train separate models for first-arrival traveltimes and steady heat conduction. When both the OpenFWI velocity family and source region change, relative conditioning reduces mean absolute traveltime error by 35.2% and 22.8% in the two transfer directions, averaged over three training seeds. For heat conduction, a single training seed gives mean relative $L^2$ errors of 6.560% versus 7.407% on familiar correlation lengths and 5.258% versus 5.785% on longer ones. Restricting heat sources to the central region during training leaves large peripheral errors. Moreover, conditioning at five resolutions increases mean heat imbalance relative to conditioning only at the coarsest resolution. These results distinguish the benefits of spatial source information from the effects of source coverage and discrete conservation.

### 🤖 AI 总结

**一句话总结**：A surrogate for a localized source must predict how the entire solution field changes when the source moves. We study how to communicate the source position to a convolutional network that also receiv...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Source-Relative, Conditioning, Learning, Solution, Operators, Heterogeneous, Media, surrogate

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37678v1) | [下载PDF](https://arxiv.org/pdf/2612.37678v1.pdf)

---

## [21. Trust, but Countersign: Building the Laboratory Around Pathology Agents](https://arxiv.org/abs/2612.37636v1)

**作者**：Wenhao Zhang, Zhongliang Zhou, Yi Ping 等 11 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-22

### 📄 论文摘要

When a pathology agent finds a metastasis on a gigapixel slide, it can point to the lesion. But when it reports no metastasis, the evidence lies in how thoroughly it searched. How can we verify that search independently of the agent's own account? With the search record fixed, 12 of 15 evaluable LLM judges gave incorrect answers higher scores on average after we added an unsupported claim of complete screening. To address this problem, we draw on the division of labor in a pathology laboratory, where the reader signs the report and the laboratory oversees the examination. Our environment, SlideTwin, records every view an agent receives. Across nineteen systems, correct negative answers rested on a median 1.6% of the tissue. Our agent-agnostic harness, Countersign, controls the survey order, examines flagged fields at high magnification, and returns disagreements to the agent for review. The agent signs and the laboratory countersigns. Under exchangeability, the 95% upper confidence bound on false certification for slides with macrometastases is 3.8% for any agent policy. On CAMELYON17, Countersign raised mean balanced accuracy across twelve agents from 49.3% to 63.7%. More broadly, across eight standard slide benchmarks, Countersign improved accuracy in 49 of 56 paired comparisons.

### 🤖 AI 总结

**一句话总结**：When a pathology agent finds a metastasis on a gigapixel slide, it can point to the lesion. But when it reports no metastasis, the evidence lies in how thoroughly it searched. How can we verify that s...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Trust, but, Countersign, Building, Laboratory, Around, Pathology

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37636v1) | [下载PDF](https://arxiv.org/pdf/2612.37636v1.pdf)

---

## [22. MORSE: Moving-Object Segmentation and Metric Localization via Radar-Visual Bundle Adjustment](https://arxiv.org/abs/2612.37628v1)

**作者**：Astik Srivastava, Avinash Sharma, Madhava Krishna  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-22

### 📄 论文摘要

In this work we propose MORSE, a real-time pipeline for simultaneous moving object segmentation (MOS), ego motion estimation and mapping that utilizes radar, stereo images and an optional IMU. Radar Doppler measures metric ego velocity independently of vision, so ego motion and object velocities can be estimated in sequence. Doppler also makes the stereo scale observable, so a stereo calibration error is corrected online. This also enables robust localization in visually degenerate environments such as adverse weather conditions, low light situations or conditions with glare. On four datasets covering highway, urban and mountain driving by day, by night and in rain, MORSE reduces the localization error 3.7x relative to stereo ORB-SLAM3 on the highway and 17x relative to stereo-inertial ORB-SLAM3 at night, and on the highway estimates a correct velocity for 84% of moving objects at 120-200 m, where vision-based baselines estimate none beyond 60 m.

### 🤖 AI 总结

**一句话总结**：In this work we propose MORSE, a real-time pipeline for simultaneous moving object segmentation (MOS), ego motion estimation and mapping that utilizes radar, stereo images and an optional IMU. Radar D...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MORSE, Moving-Object, Segmentation, Metric, Localization, via, Radar-Visual, Bundle

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37628v1) | [下载PDF](https://arxiv.org/pdf/2612.37628v1.pdf)

---

## [23. AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](https://arxiv.org/abs/2612.37602v1)

**作者**：Wangyu Feng, Ziyu Chen, Zheyuan Yang 等 7 位作者  
**分类**：cs.CV, cs.AI, cs.CL  
**发布时间**：2026-12-22

### 📄 论文摘要

We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces one to three real-world laws with alien laws that are new to the agent yet known to the evaluator. Second, agents discover laws as in a real laboratory, operating its instruments and observing in images every outcome that an alien law affects. Finally, AlienLab evaluates discovery beyond prediction: a law counts as grounded only when the agent's hypothesis predicts held-out tests and the agent's own experiments support it. Our evaluation of 20 models highlights a significant performance gap between the best proprietary and open-weight models. An attempt is complete when the agent grounds every alien law and claims no change that the laboratory does not have. GPT-6.3-Astra completes 80.2% of instances, while the best open-weight model (i.e., DeepSeek-V4.1-Flash-1214) completes 14.7%. Error analysis and control experiments show that open-weight models often misread their images and claim changes that the laboratory does not have. Test-time scaling shows that more reasoning effort helps every model we test. These findings offer insights for developing AI scientists that discover new laws through their own experiments.

### 🤖 AI 总结

**一句话总结**：We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from unive...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：AlienLab, Discovering, Counterfactual, Scientific, Laws, through, Visually, Grounded

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37602v1) | [下载PDF](https://arxiv.org/pdf/2612.37602v1.pdf)

---

## cs.LG

## [24. Learning Conditional and Joint Transmitter Placement from City Maps](https://arxiv.org/abs/2612.37681v1)

**作者**：Çağkan Yapar  
**分类**：cs.LG, cs.NI, eess.SP  
**发布时间**：2026-12-22

### 📄 论文摘要

Transmitter placement is usually solved by search, from classical optimization to reinforcement learning, which evaluates a propagation model for many candidate deployments of every new map. We instead train networks to place interacting transmitters directly from the city map, so that a new map needs no search beyond ranking a shortlist of candidates. We study adding a transmitter next to an existing one whose radio map is known (conditional placement) and placing two transmitters jointly. For 60,000 urban maps, exhaustive search with a learned propagation model provides optimal reference deployments under coverage, signal-to-interference-plus-noise ratio (SINR) and capacity objectives. In conditional placement, predicting each site's objective value reaches 98.6% of the optimum. Joint placement has too many pairs for such a prediction, but each site has a value: the best objective of any pair containing it. Predicting these values and pairing the highest-ranked sites with partners proposed by the conditional models reaches 97.6% of the optimum with one propagation model evaluation and 99.1% with 86 on average; timed grid searches that do better on average take at least eight times as long. Interacting transmitters can thus be placed near-optimally from the city map with few propagation model evaluations.

### 🤖 AI 总结

**一句话总结**：Transmitter placement is usually solved by search, from classical optimization to reinforcement learning, which evaluates a propagation model for many candidate deployments of every new map. We instea...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Learning, Conditional, Joint, Transmitter, Placement, City, Maps, usually

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37681v1) | [下载PDF](https://arxiv.org/pdf/2612.37681v1.pdf)

---

## [25. OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths](https://arxiv.org/abs/2612.37670v1)

**作者**：Lorenzo Benedetti, Simone Magistri, Aniello Panariello 等 7 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-22

### 📄 论文摘要

Task vectors encode task-specific adaptations as layer-wise differences between fine-tuned and pre-trained model weights. Existing re-basin methods transfer task vectors from a source to a target architecture by aligning layer representations, but rely on predefined layer correspondences when model depths differ. To relax this constraint, we extend these methods with a weighted formulation that assigns correspondence weights between source and target layers. For each target layer, these weights combine representations from different source layers for alignment and their corresponding layer-wise task vectors for transfer. To jointly estimate these weights, we propose Optimal Transport Layer Alignment (OTLA), a training-free method that casts layer correspondence estimation as a relaxed optimal transport problem. Using a small unlabeled calibration set, OTLA defines a transport cost combining representational dissimilarity using Centered Kernel Alignment with a relative-depth prior. Relaxed marginal constraints allow unequal contributions across source and target layers. Our approach supports expansion and compression across model depths in vision and language models without source architecture modification or additional fine-tuning. Across eight vision tasks, three Vision Transformer scales, and both model expansion and compression, OTLA achieves the highest average accuracy when integrated into existing re-basin methods. On Qwen2.5, it improves all four IFEval metrics in both expansion and compression. Code is publicly available at https://github.com/lorenzo-27/otla-rebasin

### 🤖 AI 总结

**一句话总结**：Task vectors encode task-specific adaptations as layer-wise differences between fine-tuned and pre-trained model weights. Existing re-basin methods transfer task vectors from a source to a target arch...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：OTLA, Weighted, Layer, Alignment, via, Optimal, Transport, Model

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37670v1) | [下载PDF](https://arxiv.org/pdf/2612.37670v1.pdf)

---

## [26. Towards Lightweight Federated Distillation via Post-Hoc Out-of-Distribution Detection](https://arxiv.org/abs/2612.37660v1)

**作者**：Ahmed Mujtaba, Gleb Radchenko, March Masana 等 4 位作者  
**分类**：cs.LG, cs.AI, cs.DC  
**发布时间**：2026-12-22

### 📄 论文摘要

Federated distillation enables collaborative learning across heterogeneous client models by exchanging soft labels on a shared proxy dataset. Advanced methods employ density-ratio estimators to learn each client's data distribution and filter out-of-distribution (OOD) proxy samples, adding a distribution-learning stage whose cost grows from linear to cubic with the number of samples, overloading resource-constrained edge platforms. We propose Fed-OOD, which applies post-hoc OOD detection to proxy data, removing the distribution-learning stage and reducing the filtering overhead by reusing each client's own outputs. Across model initialization regimes and extreme data and model heterogeneity, Fed-OOD achieves the highest performance in 14 of 20 settings compared to baseline methods, while on-device profiling on an NVIDIA Jetson AGX Orin shows Fed-OOD filtering consumes substantially fewer computational resources than density-ratio estimators. Overall, our results demonstrate that Fed-OOD is a lightweight framework suitable for edge platforms and maintains competitive distillation performance across heterogeneous edge environments.

### 🤖 AI 总结

**一句话总结**：Federated distillation enables collaborative learning across heterogeneous client models by exchanging soft labels on a shared proxy dataset. Advanced methods employ density-ratio estimators to learn ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Towards, Lightweight, Federated, Distillation, via, Post-Hoc, Out-of-Distribution, Detection

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37660v1) | [下载PDF](https://arxiv.org/pdf/2612.37660v1.pdf)

---

## [27. Unified Adversarial Discovery of Discrete and Continuous Symmetries](https://arxiv.org/abs/2612.37641v1)

**作者**：Nikhil Khatri, Jules Desai, Vincent Wang-Maścianica 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-22

### 📄 论文摘要

Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation. But often, little is known about them a priori (their group structure and whether they are continuous or discrete). Such symmetries must, therefore, be discovered from data directly. Existing discovery methods, adversarial or generative, require the symmetry regime to be specified in advance, or require some user-provided hypothesis group. We introduce a single adversarial framework that discovers the Lie algebra generators of both discrete and continuous symmetries without any priors on the regime. Our method parameterises generator coefficients with a learned soft quantiser, where step size and sharpness can adapt smoothly between the discrete and continuous cases. We show that a purely adversarial objective cannot distinguish the true symmetry group from any of its subgroups. We resolve this with a discriminator-gated push term that moves training away from the identity, switching off once a symmetry is accepted. Our method recovers cyclic and continuous rotation groups and the Lorentz group, on point clouds, particle physics data and rotated images, and produces invariant classifiers on rotated MNIST that outperform existing symmetry discovery methods.

### 🤖 AI 总结

**一句话总结**：Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation. But often, little is known about t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Unified, Adversarial, Discovery, Discrete, Continuous, Symmetries, Knowing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37641v1) | [下载PDF](https://arxiv.org/pdf/2612.37641v1.pdf)

---

## [28. Evidence Grounding Without the Global Caution Shortcut](https://arxiv.org/abs/2612.37616v1)

**作者**：Leiyue Chen, Hailun Xu, Kun Xu 等 4 位作者  
**分类**：cs.LG, cs.CL, cs.CV, cs.SD  
**发布时间**：2026-12-22

### 📄 论文摘要

Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines.   We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate with counterfactual and cross-question pooling at $1\times$ memory. Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\%$; 7:1 MuSiQue $+8.2$ pp), trading $0.7$--$1.2$ pp AUROC ($6.3$--$6.5$ pp TPR@10%) on 1:1 SQuAD 2.0 before tying at 15:1.

### 🤖 AI 总结

**一句话总结**：Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Acros...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Evidence, Grounding, Without, Global, Caution, Shortcut, Teaching, models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37616v1) | [下载PDF](https://arxiv.org/pdf/2612.37616v1.pdf)

---

## [29. Jet Geometry and Ratchet Flow: A Scale-Native Analysis of Neural Networks](https://arxiv.org/abs/2612.37603v1)

**作者**：Takuo Hamaguchi  
**分类**：cs.LG  
**发布时间**：2026-12-22

### 📄 论文摘要

What geometry do neural networks natively inhabit? Smooth-manifold calculus breaks down across activation kinks and unit symmetries, splitting learning into three apparent paradoxes: how discrete updates extract features across depth from blind randomness, why overparameterized networks generalize, and why the same architecture memorizes random labels effortlessly yet generalizes on structured tasks. Continuum limits---infinite width, infinitesimal steps, and uniform hypothesis suprema---fragment these questions by projecting away the finite-scale terms that drive learning. This monograph develops a finite-scale theory without continuum limits across two books. Book I (Jet Geometry and Ratchet Flow) works directly at finite width, depth, step size, and sample size: discrete Jet Geometry shows how activation kinks and redundant neurons act as localized wavelets resolving multiscale data geometry, while Ratchet Flow shows how finite-step updates across layers and mini-batches lock signal subspaces irreversibly and self-quench once margins open. Coupling both proves that networks trained from data-blind random initialization extract shared structure and fold disconnected pockets before noise is memorized---yielding direct unseen-test error bounds along the learned trajectory without capacity suprema, escaping the curse of dimensionality on structured data, and reverting to memorization when structure is absent. Book II (Scale-Native Analysis) distills the pure algebra behind these proofs over commutative rings, log-tropical cones, and linear ordered fields---discrete cochain laws for kink-crossing and batch ordering, polyhedral operating windows for width, depth, and step size, and rational triangular invariants for irreversible cone compression---proved in full and machine-checked in Lean 4 (336 modules, 4,731 declarations, zero sorry).

### 🤖 AI 总结

**一句话总结**：What geometry do neural networks natively inhabit? Smooth-manifold calculus breaks down across activation kinks and unit symmetries, splitting learning into three apparent paradoxes: how discrete upda...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Jet, Geometry, Ratchet, Flow, Scale-Native, Analysis, Neural

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37603v1) | [下载PDF](https://arxiv.org/pdf/2612.37603v1.pdf)

---

## [30. Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570v1)

**作者**：Shengda Fan, Zihao Tang, Shengze Huang 等 9 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-22

### 📄 论文摘要

Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts inherited from preceding history and stochasticity in subsequent interactions. Empirical analysis further reveals that sharp value changes are concentrated at a small fraction of actions. Motivated by these observations, we propose FocalRL, which tackles long-horizon credit assignment through local action repair. Specifically, an LLM-based locator first identifies consequential errors in failed trajectories and generates rubrics specifying the desired corrections. Then, we restore the interaction state before each identified error and sample bounded local continuations, which are evaluated against the repair rubrics. We combine these rubric-scored local groups with outcome-scored full-trajectory groups for policy optimization, providing targeted supervision that mitigates history value offsets and reduces the influence of downstream stochasticity. Experimental results show that FocalRL outperforms GRPO and most related methods under same rollout budget on representative agentic search and coding benchmarks, including BrowseComp, GAIA, and SWE-bench Verified. Notably, our deep research agent built on Qwen3.5-9B achieves 57.9% accuracy on BrowseComp, setting a new state-of-the-art among sub-10B models. Our code is available at https://github.com/microsoft/FocalRL.

### 🤖 AI 总结

**一句话总结**：Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Focal, Credit, Assignment, Ultra, Long-Horizon, Agentic, Reinforcement, Learning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.37570v1) | [下载PDF](https://arxiv.org/pdf/2612.37570v1.pdf)

---

