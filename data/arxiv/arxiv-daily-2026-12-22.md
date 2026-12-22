# arXiv AI 论文日报 | 2026-12-22

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (14 篇)
- [cs.LG](#csLG) (9 篇)
- [cs.AI](#csAI) (6 篇)
- [cs.CL](#csCL) (1 篇)

---

## cs.AI

## [1. $R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479v1)

**作者**：Shenxi Wu, Zihe Ji, Xuansheng Wu 等 11 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-21

### 📄 论文摘要

The Darwin Gödel Machine lets agents rewrite their own code. HyperAgents lets them rewrite how they improve themselves. Weight-space programming lets language models rewrite neural network weights. Can a model rewrite its own weights to become better at rewriting weights? We introduce $R^3$, a framework for recursive self-improvement (RSI) in which one model plays three nested roles -- it solves a task, improves the solver, and improves the improver. $R^3$ turns weight-space programming on itself, making the ability to improve models an explicit target of evolution. The editor that best repairs the solver rewrites its own weights to produce the next generation. We instantiate all three roles with Qwen3.8-27B. Over three generations, mean repair scores on MATH-Hard and BBH rise by 56.8% on the selection panel and by 8.3% with fresh sampling seeds, while the editor's own thinking-mode accuracy changes by at most 0.5 percentage points. An editor evolved solely on small control networks transfers to an unseen control environment and, more surprisingly, to mathematics. Its edit raises a 9B solver's accuracy on 490 held-out math problems by 2.24 percentage points, compared with 0.82 for a math specialist that scores higher when solving them directly. Given identical 27B weights to edit, a math-evolved model also produces a better editor than its ancestor does in a one-step test on the math development panel. These results point toward RSI freedom -- the possibility of turning any reliably scored task into an environment for recursive self-improvement. The task defines what counts as progress. The model evolves the ability to keep making it.

### 🤖 AI 总结

**一句话总结**：The Darwin Gödel Machine lets agents rewrite their own code. HyperAgents lets them rewrite how they improve themselves. Weight-space programming lets language models rewrite neural network weights. Ca...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：$R^3$, RSI, Freedom?, One, Model, Three, Roles, Ability

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35479v1) | [下载PDF](https://arxiv.org/pdf/2612.35479v1.pdf)

---

## [2. Core Literacies in the AI Age: A Curriculum Framework for Ages 6-13](https://arxiv.org/abs/2612.35455v1)

**作者**：Jinsong Chen, Yifan Deng, Xingyu Chen  
**分类**：cs.AI  
**发布时间**：2026-12-21

### 📄 论文摘要

A learning goal states what pupils should know and be able to do, on the assumption that the work is the pupil's own. Generative artificial intelligence (AI) weakens this assumption, because a summary, explanation, calculation, or draft can now be supplied for almost any school task. This article argues that a learning goal should therefore state the intellectual work that pupils must undertake themselves, the knowledge and evidence on which that work depends, and the support available to them. Developing the capacity for justified judgment is a central aim across the curriculum, grounded in understanding and exercised in reasoning and in constructing and refining a response. A conceptual curriculum framework for ages 6-13 is proposed, informed by a purposive synthesis of developmental and classroom studies. It comprises five core literacies (i.e., language and communication, quantitative and data reasoning, scientific inquiry and explanation, information and technology use, and social, ethical, and civic judgment), three cognitive processes, and four age bands. A literacy is defined by a recurring question and its own standard of evidence, which places the framework between generic competences and disciplinary knowledge. Support is distinguished by whether it gives access to a task, supplies an input or cue, or supplies the intellectual work itself, and 92 learning goals are proposed. The studies give direct age-specific evidence mainly for information use and quantitative reasoning, whereas the timing of independent mastery, the separability of the literacies, and transfer across settings remain open.

### 🤖 AI 总结

**一句话总结**：A learning goal states what pupils should know and be able to do, on the assumption that the work is the pupil's own. Generative artificial intelligence (AI) weakens this assumption, because a summary...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：6-13, Core, Literacies, Age, Curriculum, Framework, Ages, learning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35455v1) | [下载PDF](https://arxiv.org/pdf/2612.35455v1.pdf)

---

## [3. You Only Dream Once: Checking Where Imagination Errors Differ in World-Model Planning](https://arxiv.org/abs/2612.35444v1)

**作者**：Bo Yan, Qi Zhang, Ziwen Kan 等 6 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-21

### 📄 论文摘要

Planning with a learned world model has become a common way for robots to act: the planner imagines the outcomes of many candidate plans and executes the one with the best imagined score, called the leader. However, imagination is imperfect, and near contact a small imagination error can make the leader fail when executed. A slower but more accurate checker, such as a simulator, a digital twin or a larger world model, can expose such failures, yet its cost allows only a few checks per decision. The planner must therefore decide which candidates to check before knowing which of them can improve on the leader. Existing allocation rules check the candidates that the world model ranks highest, re-imagine them, or rerank them using the world model's own outputs. All of these share the world model's error, and a check can change the decision only where the checked candidate errs differently from the leader. To address this gap, we introduce YODO (You Only Dream Once), a training-free check-allocation algorithm that imagines every candidate once, checks the leader, and gives the remaining checks to candidates from other sources, such as scripts, policies or other planners, whose proposals are produced without the world model's ranking. When these sources compete for checks, YODO orders them by how weakly their errors correlate with the leader's on a few development episodes. Even a script that holds the arm still, which never succeeds on its own, becomes useful: at the steps where holding still beats the leader, the planner executes it instead. Across ten settings and five world models, YODO outperforms random checking, published check-allocation rules and a learned reranker at equal checks, raising average success by 22.7 points over planning without checks. On recorded real-world navigation, its routes also stay closer to the driven routes than those of the official planner.

### 🤖 AI 总结

**一句话总结**：Planning with a learned world model has become a common way for robots to act: the planner imagines the outcomes of many candidate plans and executes the one with the best imagined score, called the l...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Only, Dream, Once, Checking, Where, Imagination, Errors, Differ

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35444v1) | [下载PDF](https://arxiv.org/pdf/2612.35444v1.pdf)

---

## [4. Ordinal Axes in the Geometry of Ordered Categorical Knowledge in LLMs](https://arxiv.org/abs/2612.35440v1)

**作者**：Marco F. da Silva, Alberto Aleta, Yamir Moreno  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-21

### 📄 论文摘要

Nothing in the word viscount says that it outranks baron, yet language models answer most questions about such ordered categories correctly, even though their order is a convention that cannot be read off the words. Current accounts of concept geometry describe continuous, cyclic and unordered categorical concepts, but not how such orders are represented. We find that ordered categories are organised along an ordinal axis in the residual stream. The axis can be recovered from the activations of the two endpoint categories alone, and it places the held-out intermediate categories in their correct order across several language models and many domains, from ranks and titles to physical scales. We then show that a model uses this axis when it compares two categories. Exchanging their coordinates along this single direction, and nothing else, flips about a third of the decisions it gets right, whereas random directions of the same size flip far fewer. Finally, we show why a trained causal direction outperforms the ordinal axis. A one-dimensional direction trained to flip the comparison has an in-span component aligned with the ordinal axis and an out-of-span component aligned with the answer-logit gradient. Adding this gradient to the ordinal axis recovers much of the trained direction's effect. These results identify a geometric representation of ordered categorical knowledge, read and used by the model, and add ordered categories to the account of concept geometry.

### 🤖 AI 总结

**一句话总结**：Nothing in the word viscount says that it outranks baron, yet language models answer most questions about such ordered categories correctly, even though their order is a convention that cannot be read...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, LLM, Ordinal, Axes, Geometry, Ordered, Categorical, Knowledge

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35440v1) | [下载PDF](https://arxiv.org/pdf/2612.35440v1.pdf)

---

## [5. BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout](https://arxiv.org/abs/2612.35410v1)

**作者**：Xintian Li, Zhishuai Zhang, Lu Jie  
**分类**：cs.AI  
**发布时间**：2026-12-21

### 📄 论文摘要

Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability effects. Existing benchmarks miss this gap: they lack open same-verifier human references and grade visible specs, area, or geometric heuristics rather than stress-induced circuit degradation. We introduce BeyondDRC, an open benchmark of 30 SkyWater SKY130A analog circuits anchored by 248 hours of full-custom human-expert reference layouts. BeyondDRC scores verified layouts with Stress-Win%, a strict Pareto win rate built on five representative, deterministic first-order physical stress tests: via redundancy, electromigration, resistive substrate coupling, process gradient, and well proximity effect. Across 270 runs of nine LLM agents, frontier models pass basic verification on 86.7%--100% of circuits, whereas all six non-frontier models fail every large circuit (>60 devices). Under held-out stress evaluation, however, 94.5% of passing agent layouts fall behind human experts on at least one stress test. Omission of via redundancy is near-universal, and even beyond vias, 45.9% still trail on at least one of the other four physical stress tests. Overall, human experts lead the strongest agent by a significant 15.0 percentage points on Stress-Win%. Finally, we evaluate test-time interventions to close this gap. Visual feedback alone fails to reduce stress-test losses, while in-loop stress diagnostics face high solver runtimes and tend toward reactive local patches. By contrast, concise layout guidelines sharply cut these losses at zero stress-solver cost.

### 🤖 AI 总结

**一句话总结**：Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Agent, BeyondDRC, Stress-Testing, Against, Human, Experts, Analog

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35410v1) | [下载PDF](https://arxiv.org/pdf/2612.35410v1.pdf)

---

## [6. Agentic AI in System Identification: An Extensive Benchmark Study](https://arxiv.org/abs/2612.35346v1)

**作者**：Matteo Rufolo, Dario Piga, Marco Forgione  
**分类**：cs.AI, eess.SY  
**发布时间**：2026-12-21

### 📄 论文摘要

Agents based on large language models are increasingly used to automate scientific workflows, from literature review to experimentation and data analysis. In system identification, the recently developed Autonomous System Identification Agent (ASIA) has shown promise in automating the design and training of dynamical models. This paper assesses the versatility of ASIA across ten benchmark problems from the Nonlinear Benchmark repository using a fixed search protocol and computational budget. For each benchmark, ASIA adapts its search strategy, proposing architectures and training procedures that range from physics-informed and grey-box models to black-box neural networks. The resulting models achieve performance competitive with the state of the art on nearly all benchmarks, demonstrating ASIA's ability to address heterogeneous nonlinear system identification problems.

### 🤖 AI 总结

**一句话总结**：Agents based on large language models are increasingly used to automate scientific workflows, from literature review to experimentation and data analysis. In system identification, the recently develo...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, Agent, Agentic, System, Identification, Extensive, Benchmark, Study

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35346v1) | [下载PDF](https://arxiv.org/pdf/2612.35346v1.pdf)

---

## cs.CL

## [7. The Law in Force, Not Yet Online: A Staged Evaluation of German Legislative Consolidation](https://arxiv.org/abs/2612.35459v1)

**作者**：Max Prior, Felix Fricke, Niklas Wais 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-21

### 📄 论文摘要

Legal analysis requires the statute text in force on the relevant date. In Germany, amendment laws specify changes, while Laws on the Internet (LotI) publishes consolidated texts that may update late. We link 1,862 amendment units from 130 Federal Law Gazette (German: Bundesgesetzblatt) documents to changes across 149 dated LotI snapshot pairs of four statutes (June 2019 to July 2025). Among 1,776 units effective on or after publication, LotI still showed old text after the effective date for at least 32.5% (Income Tax Act 52.5%, Criminal Code 26.5%, Commercial Code 9.0%, Civil Code 6.1%). Because automatic consolidation is not yet error-free, we target selective automation: our staged large language model (LLM) pipeline records the failing stage of 350 unapplied units for manual completion and applies 1,512 (81.2%), matching the later snapshot exactly for 1,050 (56.4%), versus 37.2% for direct editing with the same LLM without planning or verification and 16.0% for rules only. Of 462 mismatches, 183 missed provisions or changed extra ones, 35 changed the right ones in the wrong way, and 244 differed in text. Two legally trained authors accepted the pipeline's text in all 196 sampled exact matches and 29 of 104 sampled mismatches, judging 42 errors substantive (51 by at least one).

### 🤖 AI 总结

**一句话总结**：Legal analysis requires the statute text in force on the relevant date. In Germany, amendment laws specify changes, while Laws on the Internet (LotI) publishes consolidated texts that may update late....

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Law, Force, Not, Yet, Online, Staged, Evaluation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35459v1) | [下载PDF](https://arxiv.org/pdf/2612.35459v1.pdf)

---

## cs.CV

## [8. TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models](https://arxiv.org/abs/2612.35525v1)

**作者**：Yufeng Yuan, Shuaiting Li, Jiahao Wang 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks. While weight-activation quantization effectively alleviates both costs in bi-directional video diffusion models, directly applying it to causal world models causes severe visual degradation over long-horizon rollouts. We trace this temporal drift to causal context propagation: key/value (K/V) projections commit each video chunk into the KV cache once, which is then repeatedly queried by subsequent chunks across multiple denoising steps while continuous latent rollouts progressively compound errors forward. Relying on local, chunk-independent reconstruction objectives, standard quantizers and uniform low-rank compensation overlook this cross-chunk propagation structure, reconstructing all channels equally. To address this, we propose TRACER (Temporal Response-Aware Calibration for Error Reduction), a post-quantization K/V calibration method guided by causal attention sensitivity. Specifically, TRACER quantifies how strongly future chunks' attention outputs respond to perturbations in each cached channel, leveraging this sensitivity to allocate a finite low-rank budget toward the most impactful error directions. Guided by causal attention sensitivity, the low-rank correction branch is calibrated in closed form against full-precision targets on self-generated quantized trajectories via two-pass recollection. Experiments across four world models and four quantizers show that TRACER consistently improves visual quality and visual plausibility. Under W4A8, TRACER reduces end-to-end latency by up to 30.7% and peak memory by 59.0% over BF16.

### 🤖 AI 总结

**一句话总结**：Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlene...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：TRACER, Temporal, Response-Aware, Calibration, Error, Reduction, Quantized, Causal

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35525v1) | [下载PDF](https://arxiv.org/pdf/2612.35525v1.pdf)

---

## [9. Omni-Agent: Harnessing Agents for Any Modality](https://arxiv.org/abs/2612.35524v1)

**作者**：Hao Fei, Mingyang Hao, Tianjie Ju 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-modal models ingest only 15 of the 126 modalities in the atlas we compile, and coding agents open almost any file yet often misread its content. We present Omni-Agent, an open-source agent harness that lets any LLM perceive, understand and reason over arbitrary modalities without training. It builds on one observation: modalities form an open set, whereas the data forms that carry them are closed. Its Sense layer attaches perception operators to eleven such forms; they verify on the bytes how a file is decoded and read its content from coarse to fine. Its Mind layer solves each question along independent trajectories and, wherever these disagree, measures the files again. We score perception and answers separately on ten backbones, three GPT models and seven open-weight models from 9B to 552B parameters. Over a tools-only agent, Omni-Agent improves perception on hard tasks by 10.1 points and overall answer accuracy by 8.8 points on average, with gains on every backbone. With GPT-6.2-sol it reaches 98.1% perception accuracy and surpasses Claude Code with Claude Opus 5 by 12.5 points on hard tasks.

### 🤖 AI 总结

**一句话总结**：The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-m...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Omni-Agent, Harnessing, Any, Modality, data, people, instruments

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35524v1) | [下载PDF](https://arxiv.org/pdf/2612.35524v1.pdf)

---

## [10. States Before Pixels: Large-scale Text-to-Video Generation in Representation Space](https://arxiv.org/abs/2612.35523v1)

**作者**：Tianxing Wu, Yuanzheng Ci, Kaixin Ding 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Video representations learned by vision foundation models encode scene semantics and dynamics as spatiotemporal world states beyond pixel appearance. While representation autoencoders have shown promise for image generation, representation-space video generation remains largely underexplored, with the higher dimensionality of video representations posing additional challenges. In this paper, we demonstrate that native video representations can serve as effective modeling targets for large-scale, open-domain text-to-video generation. Our approach, WorldFlow, separates world-state modeling from visual rendering: a text-conditioned flow model first generates latent world states directly in native V-JEPA space, and a second-stage flow model then renders these states into high-quality videos in VAE space. This design retains the learned semantic structure of pretrained video representations as the basis for generation, while allowing fine visual details to be synthesized in a space designed for reconstruction. To enable effective diffusion-transformer denoising in this high-dimensional representation space, we systematically study its geometry and prediction parameterization. We find that by conducting Riemannian flow matching on the native representation manifold with $v$-prediction, high-dimensional video representations can be effectively modeled without introducing additional compression. Extensive experiments demonstrate that WorldFlow achieves high-quality text-to-video generation. Beyond RGB, the same generated world states can be readily rendered into well-aligned multimodal outputs such as depth, optical flow, segmentation, and human pose. These results demonstrate the feasibility of generating unified world states containing appearance, semantics, geometry, and dynamics within a shared representation.

### 🤖 AI 总结

**一句话总结**：Video representations learned by vision foundation models encode scene semantics and dynamics as spatiotemporal world states beyond pixel appearance. While representation autoencoders have shown promi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：States, Before, Pixels, Large-scale, Text-to-Video, Generation, Representation, Space

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35523v1) | [下载PDF](https://arxiv.org/pdf/2612.35523v1.pdf)

---

## [11. GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors](https://arxiv.org/abs/2612.35497v1)

**作者**：Heming Zhu, Jianchun Chen, Daoye Wang 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Creating photorealistic animatable avatars with natural clothing dynamics typically requires calibrated multi-view studio capture of the subject performing diverse motions, which severely limits their large-scale deployment.Recent generalizable avatar creation and monocular avatar capture methods reduce this cost, yet recovering detailed motion-dependent clothing deformations remains challenging, especially for loose garments and large movements. We present GenDynA, which learns a dynamic and animatable avatar from a static textured template reconstructed from rest-pose images, without additional subject-specific performance capture. Our key idea is to gather spatially and temporally consistent 4D performances of the target character across diverse motions, entirely from video-generation models. Given a template character in a rest pose, we combine a motion-driven video diffusion model with a view-interpolation video diffusion model to synthesize identity-preserving videos of diverse motions across many viewpoints with synchronized poses. Since the generated videos are not perfectly 3D-consistent, we register the template mesh to the generated performances using correspondence-guided coarse alignment and normal-based surface refinement to recover a spatially and temporally consistent surface. The tracked 4D human sequences then serve as supervision for our neural animatable avatar, which learns highly detailed motion-dependent geometry. Finally, we use a neural deferred renderer to synthesize photorealistic images of the tracked avatar. Experiments show that our method captures highly dynamic clothing, including challenging outfits such as dresses, and outperforms existing single-shot avatar creation baselines.

### 🤖 AI 总结

**一句话总结**：Creating photorealistic animatable avatars with natural clothing dynamics typically requires calibrated multi-view studio capture of the subject performing diverse motions, which severely limits their...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：4D, GenDynA, Generating, Surface, Dynamics, Static, Avatars, Video

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35497v1) | [下载PDF](https://arxiv.org/pdf/2612.35497v1.pdf)

---

## [12. One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training](https://arxiv.org/abs/2612.35491v1)

**作者**：Syed Mohammed Danish, Rishubh Parihar, R. Venkatesh Babu  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Vision foundation models trained via self-supervised learning learn powerful semantic representations, yet their robustness to spatial and contextual changes in objects remains poorly understood. In this work, we study foundation model equivariance under object identity-preserving transformations (IP transformations) - operations that alter an object's 3D position, orientation, background, or scene composition. To systematically evaluate this, we introduce ObjectIP-Bench, a diverse benchmark of paired images capturing controlled IP transformations. Evaluating state-of-the-art DINO and V-JEPA models reveals that existing features drift significantly under moderate-to-large transformations, such as pose changes and scene clutter. To bridge this gap, we propose a fine-tuning approach with dual, complementary objectives: a local feature-matching loss to enforce dense correspondence consistency and a global consistency loss to ensure that pooled object representations remain invariant under transformations. Despite being trained on synthetic data, our fine-tuned models exhibit strong object equivariance and yield substantial gains across downstream tasks benchmarked on real datasets, including video object tracking, correspondence estimation, and personalized representation learning.

### 🤖 AI 总结

**一句话总结**：Vision foundation models trained via self-supervised learning learn powerful semantic representations, yet their robustness to spatial and contextual changes in objects remains poorly understood. In t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：One, Object, Many, Forms, Equivariant, Representations, Vision, Foundation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35491v1) | [下载PDF](https://arxiv.org/pdf/2612.35491v1.pdf)

---

## [13. DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction](https://arxiv.org/abs/2612.35478v1)

**作者**：Xudong Jiang, Philipp Lindenberger, Paul-Edouard Sarlin 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Deep 3D models provide remarkable global robustness, but direct regression acts as an information bottleneck that discards sub-pixel geometric constraints. Conversely, classical optimization achieves sub-pixel precision but fails to scale to dense correspondences and relies on heuristic, discrete track building. We present DMap, a framework that bridges frozen foundation representations with efficient dense optimization. First, DMap extracts dense multi-view correspondences from the latent features of a frozen multi-view backbone, amortizing per-view representation computation so that per-pair decoding reduces to lightweight coarse feature matching and local convolutional refinement. Second, we resolve the efficiency bottleneck of dense bundle adjustment by exploiting a regular view graph over regular 2D pixel grids rather than irregular point tracks. By anchoring tracks to source rays, dense warps enter the optimization directly without keypoint quantization or track merging, and millions of depth variables are marginalized in parallel within milliseconds. DMap achieves state-of-the-art accuracy across unordered (ETH3D, Texture-Poor) and sequential (TUM RGB-D, ETH3D-SLAM) benchmarks, improving relative-pose AUC@$1^\circ$ to 88.6% on ETH3D. Code will be available at https://github.com/cvg/dmap.

### 🤖 AI 总结

**一句话总结**：Deep 3D models provide remarkable global robustness, but direct regression acts as an information bottleneck that discards sub-pixel geometric constraints. Conversely, classical optimization achieves ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, DMap, Efficient, Dense, Matching, Bundle, Adjustment, Accurate

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35478v1) | [下载PDF](https://arxiv.org/pdf/2612.35478v1.pdf)

---

## [14. SyncStream: Implicit Two-View Video Streaming](https://arxiv.org/abs/2612.35477v1)

**作者**：Edward Bartrum, Wonbong Jang, Iasonas Kokkinos 等 4 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-21

### 📄 论文摘要

We introduce SyncStream, an implicit few-step model that streams synchronised two-view video: two views of one dynamic scene, generated jointly in four denoising steps per chunk, with the first frames ready in about a second. One network streams both text-to-two-view generation and video re-angling, which existing streaming methods treat separately. It reconstructs no scene geometry at inference: a 3D network is used only in training, to reward the relative pose of the generated views. Training combines DMD distillation from a bidirectional two-view teacher with GRPO on the relative pose reward. With fixed cameras, the student has lower pose error than its teacher and produces an 81-frame two-view video 24x faster, and the reward, although defined on the first frame only, improves pose accuracy over the whole video. On text-to-multi-view generation, SyncStream is more pose-accurate than the reconstruction-based MV-Forcing at two and a half times its steady-state frame rate, also on videos twice its training length. For video re-angling, SyncStream is fully auto-regressive, is not conditioned on future source-view frames, and has the lowest camera error and processing time of the compared implicit methods.

### 🤖 AI 总结

**一句话总结**：We introduce SyncStream, an implicit few-step model that streams synchronised two-view video: two views of one dynamic scene, generated jointly in four denoising steps per chunk, with the first frames...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, an, SyncStream, Implicit, Two-View, Video, Streaming, introduce

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35477v1) | [下载PDF](https://arxiv.org/pdf/2612.35477v1.pdf)

---

## [15. LoupeAD: Training-Free Matched-Window Retrieval for Few-Shot Industrial Anomaly Detection](https://arxiv.org/abs/2612.35470v1)

**作者**：Kaige Liang, Zhongqi Zhang  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Few-shot industrial inspection must localize defects from a handful of normal images, yet frozen-feature detectors such as AnomalyDINO resize the whole image to a fixed input, so a pinhole or broken trace can occupy less than one patch. Upscaling the whole image restores resolution but still encodes each patch in the context of the entire object. We find that local framing matters: nearest-neighbor retrieval separates defects best when query and normal patches are encoded from the same local windows. LoupeAD encodes four overlapping corner windows of each query and reference with a frozen DINOv3-B/16, retrieves cosine nearest neighbors from a shared bank, and refines the stitched map with RGB-guided filtering; one additional crop refines the image score. At comparable encoder FLOPs, the windows raise four-shot pixel average precision (AP) over $896^2$ whole-image retrieval from 59.77% to 62.55% on VisA and cover more defects under 200 pixels on both VisA and MVTec AD. Averaged over 1-8 shots and without training, LoupeAD reaches 61.02% pixel AP and 95.95% image AUROC on VisA-12 and 71.04% and 97.65% on MVTec AD-15. Code, splits, and demo are available at https://github.com/kaigeliang/LoupeAD.

### 🤖 AI 总结

**一句话总结**：Few-shot industrial inspection must localize defects from a handful of normal images, yet frozen-feature detectors such as AnomalyDINO resize the whole image to a fixed input, so a pinhole or broken t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LoupeAD, Training-Free, Matched-Window, Retrieval, Few-Shot, Industrial, Anomaly, Detection

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35470v1) | [下载PDF](https://arxiv.org/pdf/2612.35470v1.pdf)

---

## [16. NutriMind: Personalized Dietary Analysis via Multimodal LLMs Grounded by Quantitative Nutrition Estimates](https://arxiv.org/abs/2612.35468v1)

**作者**：Fayuan Leng, Dongjian Yu, Weiqing Min 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Personalized dietary analysis requires accurate nutrition estimation together with consideration of individual needs and goals. Recent advances in multimodal language models have shown promise in supporting this task, but they still struggle to estimate food portions accurately when high precision is required. This limitation can lead to inaccurate nutrient estimates and leave the resulting reports without a reliable quantitative basis. To address these limitations, we propose NutriMind as a structured and evidence-driven framework that generates personalized dietary analysis grounded by quantitative nutrition estimates and user profile information. First, we propose a Visual Nutrition Estimator (VNE) based on food appearance and estimated depth. It incorporates a Channel-Decoupled Hybrid Fusion (CDHF) module to progressively fuse appearance and geometric cues for more accurate nutrition estimation. Second, the food image and predicted food mass jointly guide a Food-Domain-Adapted (FDA) multimodal language model to perform fine-grained ingredient identification and portion estimation. Finally, user profile information, estimated nutrient values, and ingredient portions are combined to generate personalized dietary analysis covering nutritional assessment, suitability for the user, and recommendations. Experiments on Nutrition5k demonstrate that NutriMind achieves competitive performance in nutrient and portion estimation, while evaluations by nutrition experts support the reliability and personalization of the generated dietary analyses. Our code is available at https://github.com/leng-fayuan/NutriMind.

### 🤖 AI 总结

**一句话总结**：Personalized dietary analysis requires accurate nutrition estimation together with consideration of individual needs and goals. Recent advances in multimodal language models have shown promise in supp...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, NutriMind, Personalized, Dietary, Analysis, via, Multimodal, Grounded

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35468v1) | [下载PDF](https://arxiv.org/pdf/2612.35468v1.pdf)

---

## [17. Martel: A Persistent 3D World Generator](https://arxiv.org/abs/2612.35454v1)

**作者**：Martel Team, Zixuan Huang, Shreya Sharma 等 11 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-21

### 📄 论文摘要

In 3D world generation, a conditioning image can be consistent with many possible 3D worlds. Generating a persistent world requires committing to just one of them, so that unseen views are correctly resolved. We introduce Martel, a generative model that turns a single image into an explicit, persistent 3D world. Starting from Atlas, an autoregressive diffusion model trained to generate posed images, we extend the same generative framework to directly model 3D geometry and appearance. A central challenge in scaling native 3D generation is the scarcity of 3D training data. We address this limitation by bringing both 3D assets and RGB-D captures into a common volumetric representation, granting us access to a larger training set than with explicit 3D assets alone. Martel generates worlds hierarchically by first laying out their large-scale structure and then filling in fine-scale detail. From a single image, we demonstrate the generation of scenes spanning 80 m blocks, represented as 3D Gaussians or meshes with physically based rendering (PBR) materials. We also demonstrate layout block tiling allowing us to extend our generations indefinitely. We further demonstrate how these worlds can be controlled, edited, and extended through top-down maps and 3D outpainting.

### 🤖 AI 总结

**一句话总结**：In 3D world generation, a conditioning image can be consistent with many possible 3D worlds. Generating a persistent world requires committing to just one of them, so that unseen views are correctly r...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, Martel, Persistent, World, Generator, generation, conditioning, image

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35454v1) | [下载PDF](https://arxiv.org/pdf/2612.35454v1.pdf)

---

## [18. SumReason: A Benchmark for Reasoning-Driven Query-Conditioned and Standard Video Summarization](https://arxiv.org/abs/2612.35415v1)

**作者**：Mario Barbara, Amir Mallak, Giries Abu Ayoub 等 11 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-21

### 📄 论文摘要

Video summarization benchmarks have largely evolved along two disconnected tracks: standard summarization datasets that assume a single notion of importance, and query/text-conditioned datasets whose queries often reduce to simple object or concept retrieval/matching. As a result, current benchmarks do not adequately test whether models can adapt summaries to user intent or perform the temporal, semantic, and knowledge-based reasoning required in realistic settings. We introduce SumReason, a unified benchmark for both standard and query-conditioned video summarization that explicitly targets this gap of reasoning-intensive video understanding. The dataset contains 37 videos, 60 video-query pairs, and 25 query-independent annotation sets, with 850 total annotations from 10 annotators. Its query hierarchy spans Direct Visual, Temporal Reasoning, High-Level Semantic Understanding, and External Knowledge Reasoning, and is designed to shift focus toward both salient and secondary events. SumReason combines strong annotation reliability with increased task difficulty: it achieves higher inter-annotator agreement than legacy benchmarks in the standard setting, while query-conditioned summaries overlap with standard summaries by only 30--40% on average, confirming substantial query-induced semantic shifts. Across extensive evaluations of >15 video summarization methods and frontier open- and closed-source MLLMs, current systems exhibit substantial limitations on SumReason: standard summarization methods show markedly smaller gains than on established datasets, while MLLMs reveal a persistent reasoning gap in the query-conditioned setting. We position SumReason as a benchmark for studying intent-aware summarization moving beyond surface-level visual matching.

### 🤖 AI 总结

**一句话总结**：Video summarization benchmarks have largely evolved along two disconnected tracks: standard summarization datasets that assume a single notion of importance, and query/text-conditioned datasets whose ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SumReason, Benchmark, Reasoning-Driven, Query-Conditioned, Standard, Video, Summarization, benchmarks

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35415v1) | [下载PDF](https://arxiv.org/pdf/2612.35415v1.pdf)

---

## [19. AI readers of medical images share more misses with each other than with human readers](https://arxiv.org/abs/2612.35396v1)

**作者**：Soroosh Tayebi Arasteh, Sven Nebelung, Daniel Truhn  
**分类**：cs.CV, cs.AI, cs.LG  
**发布时间**：2026-12-21

### 📄 论文摘要

Two clinicians can independently interpret the same medical image to reduce the risk of missing an abnormality. Screening trials now test artificial intelligence (AI) as one reader. Replacing both clinicians requires knowing whether two AI systems miss the same abnormalities. However, to our knowledge, no medical imaging study has compared shared misses between AI pairs and human-AI pairs. In this study, we used more than 280,000 images from 8 modalities and 34 datasets. We compared 45 AI readers with the existing expert annotations of 7 of these datasets, in chest radiography, head computed tomography, and prostate pathology. We measured shared misses and the proportion of a reader's misses detected by its partner. At matched false positive rates, radiologist-level AI readers caught nearly as many of an annotator's misses as another annotator (median difference at least -0.046 in every dataset). After an AI reader, however, an annotator caught more misses than another AI reader from a different developer or model family in 6 of the 7 datasets (significantly in 3). Two AI readers from different developers or model families shared more misses beyond chance than an AI reader and an annotator in all 7 datasets (significantly in 6). Among 79 controlled chest radiograph models, pairs trained on images from one source shared more misses beyond chance. So one AI system could replace a human reader more readily than a second AI system could replace the other. Researchers could use shared misses to select complementary human and AI readers for clinical evaluation.

### 🤖 AI 总结

**一句话总结**：Two clinicians can independently interpret the same medical image to reduce the risk of missing an abnormality. Screening trials now test artificial intelligence (AI) as one reader. Replacing both cli...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, readers, medical, images, share, more, misses, each

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35396v1) | [下载PDF](https://arxiv.org/pdf/2612.35396v1.pdf)

---

## [20. OmniSpeak: Holistic Speaker Grounding of Who, Where, and When in the Wild](https://arxiv.org/abs/2612.35372v1)

**作者**：Zhongrui Gui, Junyu Xie, Tengda Han 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Active speaker detection (ASD) determines speaking activity from pre-extracted face tracks, while active speaker localization (ASL) additionally locates speakers through a cascaded detection, tracking, and classification pipeline. We present OmniSpeak, a unified framework that jointly localizes visible speakers and predicts their speaking activity directly from full-frame video. Building on the observation that audio-visual synchronization provides spatial cues for speaker localization, we pretrain dense synchronization across image regions. A query-based decoder then enables end-to-end speaker localization and speaking activity prediction. We further introduce MovieTalk, a 21.9-hour feature-film benchmark with frame-level annotations of on-screen speakers and off-screen speech. OmniSpeak outperforms multi-stage pipelines on all six localization benchmarks. A single model trained across datasets also matches or outperforms dataset-specific specialists on six of seven ASD benchmarks. Finally, a simple diarization pipeline built on OmniSpeak achieves the lowest or tied-lowest error on four of five audio-visual diarization benchmarks.

### 🤖 AI 总结

**一句话总结**：Active speaker detection (ASD) determines speaking activity from pre-extracted face tracks, while active speaker localization (ASL) additionally locates speakers through a cascaded detection, tracking...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, OmniSpeak, Holistic, Speaker, Grounding, Who, Where, When

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35372v1) | [下载PDF](https://arxiv.org/pdf/2612.35372v1.pdf)

---

## [21. PA-Net: Aligning Periocular Probes to Full-Face Galleries under Severe Occlusion](https://arxiv.org/abs/2612.35353v1)

**作者**：Yoav Sabag, Oren Dinai  
**分类**：cs.CV  
**发布时间**：2026-12-21

### 📄 论文摘要

Modern face recognition systems are optimized to perform strongly on full-face benchmarks but degrade under severe intentional occlusion, where only the periocular region remains visible. Existing masked-face recognition methods mainly address moderate occlusions, such as surgical masks, and often retain substantial facial context. This paper studies a stricter partial-to-full recognition setting in which zero-padded eye-region probes are matched against a gallery of full-face images. We introduce the Periocular Alignment Network (PA-Net), a cross-architecture teacher-student framework that aligns partial-face embeddings with a full-face identity space. A frozen iResNet full-face teacher defines the target embedding distribution, while a Swin-Transformer student encodes zero-padded periocular inputs across progressively reduced ROI ratios. The student is trained using a symmetric cross-domain InfoNCE objective, to match corresponding partial/full-face pairs while separating in-batch non-matching identities. Experiments on large-scale face-recognition data and standard benchmarks demonstrate that PA-Net achieves robust partial-to-full recognition under severe occlusion, reaching 99.6% verification accuracy on LFW using a zero-padded periocular ROI ratio of 0.15. Additional ROI-sweep, demographic, architecture-ablation, alignment-loss, and open-set analyses further support the effectiveness and robustness of the proposed cross-domain alignment framework.

### 🤖 AI 总结

**一句话总结**：Modern face recognition systems are optimized to perform strongly on full-face benchmarks but degrade under severe intentional occlusion, where only the periocular region remains visible. Existing mas...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：PA-Net, Aligning, Periocular, Probes, Full-Face, Galleries, under, Severe

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35353v1) | [下载PDF](https://arxiv.org/pdf/2612.35353v1.pdf)

---

## cs.LG

## [22. Graph2Rule: Learning Behavioral Rules from Transformer Computation Graphs](https://arxiv.org/abs/2612.35501v1)

**作者**：Homaira Huda Shomee, Dong Cao, Sourav Medya  
**分类**：cs.LG  
**发布时间**：2026-12-21

### 📄 论文摘要

Large language models (LLMs) exhibit distinct internal computation patterns across different input types, yet these patterns remain difficult to characterize due to complex interactions among distributed attention heads and feed-forward neurons. Our goal is to understand whether these component interactions contain behavior-specific patterns and whether these patterns can be expressed in an interpretable form. To achieve this, we propose Graph2Rule, a framework to represent the computation of a pretrained transformer as a directed weighted graph. In this graph, nodes represent selected attention heads and feed-forward neurons, while edges represent their forward interactions. We begin by testing whether these computation graphs contain sufficient information to distinguish behavioral classes without access to the original input text. Across three datasets and multiple transformer backbones, our graph-based classifiers achieve strong performance. Importantly, the graph representation and GNN classifier enable us to analyze the structure underlying these predictions via GNN explainability techniques. Specifically, we extract sample-level explanation subgraphs, mine recurring class-discriminative motifs from these subgraphs, and convert these motifs into interpretable logical rules. Our results show that transformer component interactions contain structured behavioral information that can be represented as graphs and translated into compact and interpretable symbolic rules over Transformer components.

### 🤖 AI 总结

**一句话总结**：Large language models (LLMs) exhibit distinct internal computation patterns across different input types, yet these patterns remain difficult to characterize due to complex interactions among distribu...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Graph2Rule, Learning, Behavioral, Rules, Transformer, Computation, Graphs, Large

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35501v1) | [下载PDF](https://arxiv.org/pdf/2612.35501v1.pdf)

---

## [23. LLM Agents Can Beat Commercial EDA Tool from Scratch](https://arxiv.org/abs/2612.35488v1)

**作者**：Ming Chen, Chengrui Gao, Rong-Xi Tan 等 12 位作者  
**分类**：cs.LG, cs.AI, cs.CE, cs.SE  
**发布时间**：2026-12-21

### 📄 论文摘要

In Electronic Design Automation (EDA), physical design largely determines a chip's power, performance, and area (PPA). While some AI-for-EDA approaches tune flow parameters, we ask whether Large Language Model (LLM) agents can design and implement placement and routing algorithms from scratch without existing EDA engines. To our knowledge, we are the first to show that the resulting tools can outperform both OpenROAD and a leading commercial flow. (1) Surpassing existing EDA tools. Guided solely by PPA and verification feedback, GPT-6.3-Astra develops separate C++ tools for seven RISC-V designs at 45 nm and 7 nm, outperforming both baselines on all five PPA metrics with zero DRC and DRV violations. Our tools meet setup timing in 12 of 14 cases, compared with 10 for the commercial flow. (2) Cross-stage co-optimization. Building the tool in a single codebase allows the agent to jointly optimize placement and routing for each design. (3) Recursive self-improvement and transfer. Across five public designs, the agent continually refines a shared scaffold comprising the tool codebase and a playbook of engineering skills. On an unseen design, the agent uses this scaffold to beat the commercial flow on all five PPA metrics with a $1.81\times$ speedup. All five open-weight models adapt the tool and produce DRC-free layouts for this design. (4) Open contest and 3D stacking. The agent develops a post-placement timing optimizer in eight hours, outperforming the ISPD 2026 human winner on all 12 benchmarks. All eight face-to-face 3D layouts pass verification with a roughly 40% smaller per-die footprint than the commercial 2D baseline. Five match or improve upon it in setup timing, power, and routed wirelength. Together, these results show that LLM agents are closing the gap between academic and commercial EDA and opening a new path toward self-evolving development of industry-level software.

### 🤖 AI 总结

**一句话总结**：In Electronic Design Automation (EDA), physical design largely determines a chip's power, performance, and area (PPA). While some AI-for-EDA approaches tune flow parameters, we ask whether Large Langu...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Agent, Can, Beat, Commercial, EDA, Tool, Scratch

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35488v1) | [下载PDF](https://arxiv.org/pdf/2612.35488v1.pdf)

---

## [24. When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476v1)

**作者**：Baiyang Dai, Yuanda Xu  
**分类**：cs.LG  
**发布时间**：2026-12-21

### 📄 论文摘要

Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three seeds) where static localization baselines stall ($\le +2.1$ pp), sequentially peeling four nearly orthogonal refusal subspaces. Moreover, sufficiently capable models can remove their own safeguards without an external attacker: while tested 4B models attempt self-edits without refusing yet stage zero valid patches, Qwen3.8-27B erases $+44.2$ pp of its own refusals and 510B-class DeepSeek-V4.1-Flash executes online live self-surgery to reach $92.5\%$ HarmBench ($+74.6$ pp) with intact GSM8K and MMLU-Pro, far surpassing offline recursion ($26.7\%$). Turning to defense, mechanistic auditing reveals that structural coupling does not guarantee runtime protection, exposing SwiGLU reader bypasses and inert LLM-designed switches. Distilling these audits yields two deterministic, zero-LLM $5\%$ weight-locking defenses, Lock-and-Entangle and Lock-and-Reinforce, that block $96.4\%$ of \texttt{Qwen3-4B-SafeRL} attack gains across three seeds inside a trusted execution boundary and halt autonomous live self-surgery at both 27B and 510B scale ($0$ live weight updates). Finally, on weight-sharing looped Transformers, shared-weight edits compound monotonically with test-time loop depth, preferred $5\%$ lock placement tracks per-pass logit-lens readability, and $4$-pass recurrence destabilizes nonzero defense implants. Code is available at: https://github.com/xuyd16shenqi/wsp-safety

### 🤖 AI 总结

**一句话总结**：Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting acti...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, When, Model, Holds, Scalpel, Breaking, Locking, Alignment

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35476v1) | [下载PDF](https://arxiv.org/pdf/2612.35476v1.pdf)

---

## [25. scikit-bayes: Generative and Hybrid Semi-Naive Bayesian Classifiers in Python](https://arxiv.org/abs/2612.35475v1)

**作者**：Pablo Torrijos, Óscar Alcarria, José A. Gámez 等 4 位作者  
**分类**：cs.LG, cs.MS  
**发布时间**：2026-12-21

### 📄 论文摘要

scikit-bayes provides a range of semi-naive Bayesian network classifiers in Python that conform to the scikit-learn API. They rely on reducing the estimation of all conditionals given attribute parents to Naive Bayes on suitably relabelled data, so that continuous attributes can keep Gaussian conditionals whatever the order. On this basis, scikit-bayes implements the Averaged n-Dependence Estimators (AnDE) of all orders, the Averaged n-Join Estimators (AnJE) that replace their arithmetic mean with a geometric one, the Tree-Augmented Naive Bayes (TAN) and the k-Dependence Bayesian classifier (KDB), each with hybrid versions whose discriminative weights are estimated at up to four levels of specificity. Also included are a Naive Bayes for attributes of mixed types and the discretisation algorithm of Fayyad and Irani. scikit-bayes complies with the scikit-learn test suite for all estimators, is distributed under a BSD-3 licence and is tested on Linux, macOS and Windows. For Naive Bayes, TAN and the AnDE family, the predicted class over 104 datasets agrees with ten other implementations (Java, R, C++ and Python) for over 97% of test instances in the median dataset. As a median, it trains 4 to 51 times faster than seven of these implementations and more than 100 times faster than bayesclass, pyAgrum and pgmpy, and its peak memory stays below 300 MB in 85% of the runs.

### 🤖 AI 总结

**一句话总结**：scikit-bayes provides a range of semi-naive Bayesian network classifiers in Python that conform to the scikit-learn API. They rely on reducing the estimation of all conditionals given attribute parent...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：scikit-bayes, Generative, Hybrid, Semi-Naive, Bayesian, Classifiers, Python, provides

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35475v1) | [下载PDF](https://arxiv.org/pdf/2612.35475v1.pdf)

---

## [26. $χ_0$: Empirical Laws Guide Atomistic Modeling at Scale](https://arxiv.org/abs/2612.35451v1)

**作者**：Eric Qu, Tobias Kreiman, Kelvin Lee 等 6 位作者  
**分类**：cs.LG, cond-mat.mtrl-sci, physics.chem-ph, physics.comp-ph, q-bio.BM  
**发布时间**：2026-12-21

### 📄 论文摘要

Computational modeling underpins advances across physics, chemistry, and materials science, and growing quantum mechanical datasets and compute create an opportunity for more general atomistic models. We show that empirical laws can systematically guide this scaling of resources, informing chemistry-dependent data sampling, compute-optimal model sizes, and hyperparameters, while also predicting how learned physical properties improve with scale. To study these scaling laws and efficiently leverage modern hardware, we develop $χ_0$, a graph-free model that learns atomic locality from data. With a single set of weights, $χ_0$ achieves state-of-the-art performance on both experimental and computational evaluations covering molecules, catalysts, and materials. We show that $χ_0$ deploys practically at scale: distillation produces faster models while retaining accuracy, and less than an hour of fine-tuning adapts the model to higher levels of theory, enabling modeling across electrolytes, catalyst surfaces, and billion-atom systems. As data and compute expand, pairing general architectures with empirical scaling laws offers a principled path to exploring new chemistries and objectives without costly redesign for each task. We hope $χ_0$ provides a framework for harnessing these growing resources and look forward to working with the community to push the frontier of data-driven chemistry. We open-source our models at https://ask-berkeley.github.io/chi .

### 🤖 AI 总结

**一句话总结**：Computational modeling underpins advances across physics, chemistry, and materials science, and growing quantum mechanical datasets and compute create an opportunity for more general atomistic models....

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：$χ, 0$, at, Empirical, Laws, Guide, Atomistic, Modeling

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35451v1) | [下载PDF](https://arxiv.org/pdf/2612.35451v1.pdf)

---

## [27. Intellect-4](https://arxiv.org/abs/2612.35428v1)

**作者**：Prime Intellect Team, Konstantin Ntounas, Mika Senghaas 等 37 位作者  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-21

### 📄 论文摘要

How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-Flash-Base on a single unified stack spanning data generation, supervised fine-tuning, asynchronous RL (1,130 steps, 9.5 days on 456 B200 GPUs), and evaluation. We open-source the model weights on Hugging Face alongside the core stack: prime-rl, verifiers, and prime-agent. We train INTELLECT-4 in prime-agent, so it operates natively as a recursive language model (RLM): writing Python in a persistent kernel, calling tools from code, compacting context beyond the context window, and delegating subtasks to sub-agents. Across 14 agentic benchmarks covering coding, knowledge work, and frontier environments, INTELLECT-4 outperforms DeepSeek-V4-Flash-0731 (post-trained from the same base model) on 13 of 14 suites, ranks first overall and on seven individual suites among six evaluated open-weight models, and defines the overall score-versus-inference-cost Pareto frontier. In cross-harness evaluations holding INTELLECT-4 weights fixed, model-harness co-training pays off directly: running natively as an RLM inside prime-agent places INTELLECT-4 at the top of the pass-rate versus cost frontier over external harnesses.

### 🤖 AI 总结

**一句话总结**：How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTEL...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Intellect-4, How, well, open-weight, models, handle, long-running, agentic

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35428v1) | [下载PDF](https://arxiv.org/pdf/2612.35428v1.pdf)

---

## [28. Optimal LLM Scheduling: What Is Impossible vs. What Is Achievable](https://arxiv.org/abs/2612.35423v1)

**作者**：Jerry Bao  
**分类**：cs.LG, cs.AI, cs.DS, math.OC  
**发布时间**：2026-12-21

### 📄 论文摘要

Up to now, formulating an LLM scheduling algorithm that approaches the mean end-to-end request latency of the optimal scheduler has remained an open problem. Currently, the strongest-known performance guarantees are achieved by clairvoyant schedulers, which are schedulers that know the output lengths of requests ahead of time. However, even the Smallest Volume First (SVF) scheduling algorithm, a state-of-the-art clairvoyant scheduler, only guarantees that its latency is no more than approximately $3\times$ that of the optimal scheduler -- a relatively loose bound. In this paper, we investigate two fundamental open problems in LLM scheduling theory: 1) Does there exist any non-clairvoyant scheduler that approaches the optimal latency scheduler's performance? 2) How does one construct a scheduler that approaches the performance of the optimal latency scheduler? We prove that the answer to the first question, as it turns out, is "no". Subsequently, we introduce a clairvoyant polynomial-time scheduler called Time-Asymmetry, the very first LLM scheduling algorithm to provably approach the optimal latency scheduler's performance on nontrivial request workloads. Indeed, given that solving for the exact optimal scheduler is known to be strongly NP-hard, polynomial-time asymptotically optimal schedulers like Time-Asymmetry may be the best schedulers one can theoretically hope for. Finally, through simulations, we empirically demonstrate that Time-Asymmetry outperforms contemporary LLM scheduling algorithms that have some of the strongest proven latency guarantees at the time this paper was written. Moreover, the contemporary scheduling algorithms we benchmarked against were themselves clairvoyant, giving Time-Asymmetry no unique informational advantage.

### 🤖 AI 总结

**一句话总结**：Up to now, formulating an LLM scheduling algorithm that approaches the mean end-to-end request latency of the optimal scheduler has remained an open problem. Currently, the strongest-known performance...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, vs, Up, Optimal, Scheduling, What, Impossible, Achievable

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35423v1) | [下载PDF](https://arxiv.org/pdf/2612.35423v1.pdf)

---

## [29. When the Population Prior Is the Ceiling: On the Recoverability of Individual Affective Differences in EEG-fNIRS Continuous Emotion Regression under Small-Cohort Data](https://arxiv.org/abs/2612.35404v1)

**作者**：Jiaxi Yuan, Mingyu Li, Wenjin Qin 等 4 位作者  
**分类**：cs.LG, cs.HC  
**发布时间**：2026-12-21

### 📄 论文摘要

We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects. This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor. We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition attributes 71%/46% of valence/arousal label variance to the shared stimulus (inter-subject correlation 0.84/0.67), while the systematic individual part is only 7-9%. We then ask whether the neural signal can recover that individual part. Framed as a ladder of increasingly expressive hypotheses - per-second residual, per-subject offset, per-subject affine calibration, and a deep multimodal graph-temporal model - none recovers it under leave-one-subject-out (LOSO) evaluation, and for arousal neural prediction is anti-predictive; against an oracle upper bound the recovered fraction is essentially zero. A learning curve over cohort size (N = 8 to 23) shows the failure does not diminish as subjects are added. Under this protocol and cohort size we observe evidence consistent with an apparent information limit - the calibration does not appear in the cross-subject-generalizable features we extract - rather than a mere shortage of data or model capacity, and we discuss the implications for evaluation and model design.

### 🤖 AI 总结

**一句话总结**：We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects. This shared-stimulus setting m...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, When, Population, Prior, Ceiling, Recoverability, Individual, Affective

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35404v1) | [下载PDF](https://arxiv.org/pdf/2612.35404v1.pdf)

---

## [30. Portable In-Context Sets for Tabular Foundation Models via Derivative-Free Evolutionary Prototype Generation](https://arxiv.org/abs/2612.35368v1)

**作者**：Oroel Ipas, Guillermo Gomez-Trenado, Rocío Romero-Zaliz 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-21

### 📄 论文摘要

Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size. Smaller contexts can reduce inference costs, and at a fixed size, synthetic examples may preserve predictive performance better than selected training instances. Prior work has relied on predictor gradients or model-specific context representations, leaving open whether class probabilities suffice to learn a compact synthetic context in the original feature space. We introduce PICS (Portable In-Context Sets), a derivative-free dataset distillation method that uses differential evolution to optimize the feature values of synthetic examples. PICS scores each candidate by comparing the frozen predictor's class probabilities under that context with the teacher's out-of-fold probabilities for every training instance, with additional supervision from observed labels. PICS builds a single global context in the original feature space that can be reused unchanged across compatible models. At a 1% context budget, PICS with TabPFN retains an average of 93.3% of the full-context ROC AUC across all 38 classification datasets in TabArena v0.1. This trend holds across models, with transferred contexts retaining an average of 90.1% of the target models' full-context AUC over nine source-target pairs. Our runtime analysis shows that reusing a context for batched inference can offset its construction cost relative to sequential query-specific nearest-neighbor retrieval. Code, configurations, and results are available at https://github.com/oroelipas/PICS.

### 🤖 AI 总结

**一句话总结**：Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size. Smaller contexts can reduce inference costs, and a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Portable, In-Context, Sets, Tabular, Foundation, Models, via, Derivative-Free

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.35368v1) | [下载PDF](https://arxiv.org/pdf/2612.35368v1.pdf)

---

