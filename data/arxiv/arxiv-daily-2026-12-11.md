# arXiv AI 论文日报 | 2026-12-11

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.LG](#csLG) (9 篇)
- [cs.AI](#csAI) (5 篇)
- [cs.CV](#csCV) (13 篇)
- [cs.CL](#csCL) (3 篇)

---

## cs.AI

## [1. EpiParamAgent: Automating Systematic Reviews of Epidemiological Parameters](https://arxiv.org/abs/2612.16120v1)

**作者**：Haoyang Yan, Zengyang Shao, Yuan Bai 等 13 位作者  
**分类**：cs.AI, cs.IR  
**发布时间**：2026-12-10

### 📄 论文摘要

Timely estimates of epidemiological parameters, such as serial interval and reproduction number, are critical for informing public health decisions, particularly during disease outbreaks. However, systematic reviews used to synthesize these parameters remain labor-intensive and time-consuming. Here, we developed EpiParamAgent, a large language model (LLM)-based agent that automates the systematic review workflow from a user-specified Boolean query to final parameter estimation, without human intervention. Evaluated on 22 published systematic reviews of COVID-19 and mpox, collectively comprising 12,758 records, EpiParamAgent completed each review workflow within hours, while producing parameter estimates that closely matched those reported in the source reviews. For COVID-19, the mean absolute errors were 0.19 days for serial interval, 0.47 for reproduction number, and 0.54 percentage points for fatality rate; the corresponding errors for mpox were 1.20 days, 0.02, and 1.54 percentage points, respectively. EpiParamAgent identified most studies included in the source reviews while substantially reducing screening workload, and parameter estimates improved further when it was supplied with the source-review study sets. Together, these findings indicate that LLM-based agents could enable timely, continuously updated evidence synthesis while allowing experts to focus on domain-specific judgment, interpretation, and validation.

### 🤖 AI 总结

**一句话总结**：Timely estimates of epidemiological parameters, such as serial interval and reproduction number, are critical for informing public health decisions, particularly during disease outbreaks. However, sys...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, EpiParamAgent, Automating, Systematic, Reviews, Epidemiological, Parameters, Timely

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16120v1) | [下载PDF](https://arxiv.org/pdf/2612.16120v1.pdf)

---

## [2. CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation](https://arxiv.org/abs/2612.16098v1)

**作者**：Ke Chen, Kai Wang, Boning Xu 等 9 位作者  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Online platforms widely use incentives to influence user decisions, making uplift modeling key to identifying individuals whose behavior is most likely to change under an intervention. Existing studies mainly focus on consumer-facing promotions such as coupons, discounts, and cashback. In contrast, we study a less-explored advertiser-side incentive setting, where an advertising platform encourages advertisers to adopt budget-increase recommendations through pop-up reminders and conditional rebates on advertising expenditure. The resulting decision requires identifying advertisers whose adoption is genuinely increased by the incentive, rather than those who would adopt naturally, despite sparse outcomes and absent counterfactual feedback. We propose CUPA, an LLM-augmented uplift learning framework. CUPA introduces a direct post-incentive response-uplift decomposition, which jointly predicts the adoption probability under incentive and the conditional average treatment effect through separate response and uplift heads. This parameterization makes uplift an explicit learning target rather than a noisy difference between independently estimated potential outcomes. To supervise the otherwise unobserved uplift, we use an LLM to reason about each advertiser under incentivized and non-incentivized scenarios and construct paired counterfactual response profiles. We further refine the LLM-induced pairwise preferences using factual residuals from a cross-fitted doubly robust score, producing dense yet behaviorally grounded supervision for the uplift head. We evaluate CUPA on 1,074,601 industrial advertiser-incentive records and further validate it on IHDP, a semi-synthetic benchmark with ground-truth treatment effects. CUPA consistently outperforms baselines on industrial uplift prioritization and achieves the best treatment-effect estimation and ranking among compared methods on IHDP.

### 🤖 AI 总结

**一句话总结**：Online platforms widely use incentives to influence user decisions, making uplift modeling key to identifying individuals whose behavior is most likely to change under an intervention. Existing studie...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, CUPA, Direct, Uplift, Learning, Counterfactual, Profiles, Advertiser

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16098v1) | [下载PDF](https://arxiv.org/pdf/2612.16098v1.pdf)

---

## [3. ExperienceReaderBench: Diagnosing Whether Language Models Can Apply Supplied Experience](https://arxiv.org/abs/2612.16090v1)

**作者**：Heng Lu, Gang Liu, Hengtao Wu 等 10 位作者  
**分类**：cs.AI, cs.CL  
**发布时间**：2026-12-10

### 📄 论文摘要

Language agents are expected to adapt to local procedures by reusing recorded experience instead of being retrained. When such an agent errs, end-to-end scores cannot tell whether it lacked the right experience or failed to use it. We study the second case: given relevant experience, does a model take the action it implies? Experience often records cases rather than rules, so the model must infer the rule and judge whether it applies. ExperienceReaderBench (ERB) contains 384 pairs of situations from 128 fictional teams that differ in one detail, such as who sent a request, and need different actions under a local rule; without memory, no run solves more than 4.2% of pairs. Giving the same rules as cases, explicit rules, principles or summaries to fourteen models, we find that following a rule does not imply inferring it: GPT-5.2 solves 78.9% of pairs given the rule but 34.6% given the cases (32.3% at its highest reasoning effort), and models that follow rules equally well differ by up to 38 points with facts and principles. With the relevant cases selected the best models solve over 90%, but none exceeds 82.6% with team-wide principles or 65.6% with a team summary, and labeling a rule as verified policy rather than experience changes accuracy by up to 20 points.

### 🤖 AI 总结

**一句话总结**：Language agents are expected to adapt to local procedures by reusing recorded experience instead of being retrained. When such an agent errs, end-to-end scores cannot tell whether it lacked the right ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：ExperienceReaderBench, Diagnosing, Whether, Language, Models, Can, Apply, Supplied

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16090v1) | [下载PDF](https://arxiv.org/pdf/2612.16090v1.pdf)

---

## [4. What Is a Domain Theory Worth? Data Efficiency of Rule-Compiled Networks Trained by Abductive Local Credit](https://arxiv.org/abs/2612.16069v1)

**作者**：Diego Armando Resendez Prado  
**分类**：cs.AI, cs.LG, cs.NE  
**发布时间**：2026-12-10

### 📄 论文摘要

Many problems come with expert rules but few labelled examples. We ask what such rules are worth to a neural network, measured in data, parameters and computation. Rules written as AND/OR/m-of-n theories are compiled into a network whose units carry a learned certainty and a possibly non-monotone verdict. The network is trained by abductive local credit: the repair logic of symbolic theory revision assigns targets to its rule units, example by example, and each unit learns toward its target with a local delta rule. No gradient is propagated during training; the feedback weights are initialised once with a single backward pass over at most 64 examples. In ten preregistered studies and a preregistered re-analysis, on promoters, splice junctions, tic-tac-toe, the MONK problems and three UCI domain theories held out from the method's development, we separate what supplying the theory is worth from what the training adds. The rule-compiled network crossed the 80, 85 and 90% accuracy thresholds first in significantly more splits in all 18 comparisons with models trained only on data, with 1.3 to 10 times fewer labelled examples (median 5), but at 10 to 20 examples the theory itself contributes substantially: on three of five domains the theory alone beat every trained model. On the same compiled network, local credit was 7.3 points more accurate than tuned backpropagation on splice with 20 examples and 12.7 points with corrupted antecedents; tuned backpropagation was more accurate on two low-data MONK conditions. The advantage narrows as training sets grow. Stopping once the training predictions stabilise cuts computation up to tenfold. All comparisons resample fixed benchmarks; with a test corrected for the overlap between splits, none of seven selected accuracy contrasts was significant, so they describe these benchmarks rather than new samples.

### 🤖 AI 总结

**一句话总结**：Many problems come with expert rules but few labelled examples. We ask what such rules are worth to a neural network, measured in data, parameters and computation. Rules written as AND/OR/m-of-n theor...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, What, Domain, Theory, Worth?, Data, Efficiency, Rule-Compiled

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16069v1) | [下载PDF](https://arxiv.org/pdf/2612.16069v1.pdf)

---

## [5. Finding Your Mastery Frontier: Prerequisite Graphs for Shorter Cold-Start Placement on Generated Course Ontologies](https://arxiv.org/abs/2612.15994v1)

**作者**：Cheng Arn David Goh  
**分类**：cs.AI, cs.CY  
**发布时间**：2026-12-10

### 📄 论文摘要

Adaptive learning systems need to place learners at useful starting points without making them repeat material they already know or advancing them beyond unmet prerequisites. We study cold-start placement on generated prerequisite graphs, where the goal is to identify the set of skills currently available for study, the learner's mastery frontier, and estimate it without prior response history. Our uncertainty-minimization question selection (UMQS) method selects each question according to its expected effect on uncertainty over this entire set, allowing one answer to clarify several possible next skills. In paired simulations on three course graphs containing 25, 72, and 34 skills, UMQS reduced average questions by 35.3%, 24.1%, and 29.1% relative to selecting among skills independently, with changes below 0.1 percentage point in prerequisite-valid release precision and frontier recall. The accompanying course-generation protocol uses a bounded evidence-driven navigator that maintains revisable structural hypotheses over source documents, chooses low-cost inspections, and supports map-reduce ontology generation for corpora beyond a single model context. Verification combines programmatic structural checks with human review. The results support UMQS as a promising operating point for efficient initial placement, though our diagnostic findings are synthetic and corpus-dependent. The prototype, source, and walkthrough are available at https://quizvid.vercel.app, https://github.com/davidcagoh/adaptive-learner, and https://youtu.be/F2JhBMiRQqU.

### 🤖 AI 总结

**一句话总结**：Adaptive learning systems need to place learners at useful starting points without making them repeat material they already know or advancing them beyond unmet prerequisites. We study cold-start place...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Finding, Mastery, Frontier, Prerequisite, Graphs, Shorter, Cold-Start, Placement

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.15994v1) | [下载PDF](https://arxiv.org/pdf/2612.15994v1.pdf)

---

## cs.CL

## [6. Language Denoising Objectives Extend the Value of Limited Data](https://arxiv.org/abs/2612.16107v1)

**作者**：Justin Lovelace, Christian Belardi, Srivatsa Kundurthy 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-10

### 📄 论文摘要

Causal language modeling (CLM) became the dominant pretraining objective when high-quality training data was abundant relative to compute. Now that compute outpaces the supply of unique data, modern training recipes routinely repeat data, and under repetition CLM is prone to overfitting. In this work, we propose to supplement CLM with denoising objectives, such as span masking, which resample corruptions on every pass to resist overfitting. Through a scaling study across model sizes, unique data budgets, and repetition counts, we show that supplementing CLM with denoising objectives reduces overfitting by nearly half at a negligible cost in single-epoch training. Models can therefore train for more epochs on the same data and reach lower loss than with CLM alone. These gains carry over to downstream math reasoning when a small domain corpus is repeated during pretraining or midtraining. Supplementing CLM with denoising is a drop-in change that extends the value of limited data.

### 🤖 AI 总结

**一句话总结**：Causal language modeling (CLM) became the dominant pretraining objective when high-quality training data was abundant relative to compute. Now that compute outpaces the supply of unique data, modern t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Language, Denoising, Objectives, Extend, Value, Limited, Data

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16107v1) | [下载PDF](https://arxiv.org/pdf/2612.16107v1.pdf)

---

## [7. STextGrad: Stable TextGrad for Open-Ended Generation via Textual Gradient Magnitudes and Batch Gradient Accumulation](https://arxiv.org/abs/2612.16044v1)

**作者**：Bo Yang, Christopher Malon, Bing Bai 等 6 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

TextGrad casts prompt optimization as a textual analogue of stochastic gradient descent, and reports strong results under mini-batch optimization on tasks such as question answering and code generation. However, when TextGrad is applied to open-ended text generation with small batch sizes, we observe unstable optimization dynamics, particularly witnessed by the prompt length. A larger batch size may mitigate this instability, but may fail to accumulate the gradient feedback across the many examples for optimal reward. To address these issues, we propose Stable TextGrad (STextGrad), which leverages gradient magnitudes and batch gradient accumulation to prioritize the most significant textual feedback during optimization. On medical text simplification (Med-EASi) and clinical text summarization (MIMIC-CXR and MIMIC-III) with batch size 100, STextGrad outperforms vanilla TextGrad and competitive prompt optimization baselines on various metrics including SARI, F1CheXbert, and F1RadGraph, respectively.

### 🤖 AI 总结

**一句话总结**：TextGrad casts prompt optimization as a textual analogue of stochastic gradient descent, and reports strong results under mini-batch optimization on tasks such as question answering and code generatio...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：STextGrad, Stable, TextGrad, Open-Ended, Generation, via, Textual, Gradient

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16044v1) | [下载PDF](https://arxiv.org/pdf/2612.16044v1.pdf)

---

## [8. DR-Detect: Distributionally Robust Optimization for Machine-Generated Text Detection](https://arxiv.org/abs/2612.16010v1)

**作者**：Zhe Luo, Di Wu, Xuezheng Liu 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-10

### 📄 论文摘要

The growing use of large language models to create social media content highlights the need for machine-generated text detectors that remain effective across varying distributions. However, existing training-based detectors often struggle to generalize beyond their training distribution, with substantial performance drops under distribution shift. To address this limitation, we propose DR-Detect, a detection method based on Constrained Distributionally Robust Optimization (CDRO). CDRO models the worst-case risks for human-written and machine-generated text within separate KL uncertainty sets to formulate a constrained robust risk minimization objective. We optimize this objective by combining KL-constrained inner maximization with primal--dual updates to improve generalization and robustness under distribution shift. To evaluate generalization under such shifts, we construct M3GT-Bench, which spans four languages, six domains, and eight model families, with generation, polishing, and rewriting tasks evaluated across five text-length settings and four types of attack. Experiments on M3GT-Bench demonstrate improved generalization across diverse distribution shifts, with DR-Detect achieving an absolute improvement of 14.3% in average TPR@5% over the strongest baseline.

### 🤖 AI 总结

**一句话总结**：The growing use of large language models to create social media content highlights the need for machine-generated text detectors that remain effective across varying distributions. However, existing t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：DR-Detect, Distributionally, Robust, Optimization, Machine-Generated, Text, Detection, growing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16010v1) | [下载PDF](https://arxiv.org/pdf/2612.16010v1.pdf)

---

## cs.CV

## [9. Towards Trustworthy Change Captioning: A Semantic-Guided Framework for Hallucination Suppression in Remote Sensing Images](https://arxiv.org/abs/2612.16118v1)

**作者**：Zhongxiang Xie, Shuangxi Miao, Pinzhou Guan 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Remote sensing image change captioning (RSICC) aims to describe bi-temporal changes with natural language, but its reliability is often compromised by object hallucination and insufficient direction-aware modeling. Existing methods may generate visually plausible but non-existent entities due to ambiguous overhead imagery, while symmetric change operators provide limited cues for distinguishing appeared from disappeared objects. To address these issues, we propose TrustCC, a reliability-oriented framework that enhances semantic grounding and asymmetric change perception for trustworthy change captioning. Specifically, TrustCC mines scene-level semantic priors from bi-temporal images via a vision-language foundation model (VLM) and grounds them into visual features to alleviate semantic ambiguity. It further introduces a semantic-guided asymmetric change perception operator that decomposes temporal differences into "addition" and "removal" streams for more explicit transition modeling. A visual-semantic fusion decoder then adaptively integrates cross-modal contexts for caption generation. Crucially, we adapt Caption Hallucination Assessment with Image Relevance (CHAIR) to the RSICC evaluation protocol for reference-based object hallucination assessment, complementing conventional captioning metrics. Extensive experiments on LEVIR-CC and WHU-CDC demonstrate that TrustCC achieves competitive scores of 79.79 and 88.91 on the unified captioning metric $S_m^*$, while reducing instance-level $\mathrm{CHAIR}_i$ to 8.72% and 10.87%, respectively. Code and weights will be available at https://github.com/zxXie-Air/TrustCC after a possible publication.

### 🤖 AI 总结

**一句话总结**：Remote sensing image change captioning (RSICC) aims to describe bi-temporal changes with natural language, but its reliability is often compromised by object hallucination and insufficient direction-a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Towards, Trustworthy, Change, Captioning, Semantic-Guided, Framework, Hallucination, Suppression

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16118v1) | [下载PDF](https://arxiv.org/pdf/2612.16118v1.pdf)

---

## [10. BRAVER: Animating RGB References into Reusable RGBA Videos](https://arxiv.org/abs/2612.16112v1)

**作者**：Mingwei Li, Shuning Chang, Yi Yang  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

Creating reusable RGBA animations from RGB references requires preserving the intended foreground and its transparency while separating it from the surrounding background. We introduce BRAVER, to our knowledge the first unified framework for text-conditioned RGBA generation, RGB-image-guided animation, and foreground extraction from RGB videos without input mattes. We propose region-aware alpha supervision that combines opaque-core gradient regularization with Fine-grained Alpha Detail Enhancement (FADE) to suppress opacity artifacts while preserving fine boundaries and graded translucency. A pretrained video prior is adapted to this RGBA representation through shared adaptation and task modulation. Background-diverse reference training pairs composited RGB inputs with their original RGBA targets, encouraging foreground preservation across varying backgrounds without a separate output-matting stage. We curate AlphaElements, with approximately 240K videos for reconstruction training and a 60K-pair video-text subset for conditional generation. Our VAE improves reconstruction PSNR over Wan-Alpha, and BRAVER leads the evaluated baselines on most text- and image-conditioned metrics. A direct alpha evaluation on 300 text prompts finds edge defects in 2.3% of its outputs, versus 20.3% for RGB generation followed by matting, and on 500 video cases it reduces alpha MAD by 66.9% and background leakage by 65.5% over the best baseline.

### 🤖 AI 总结

**一句话总结**：Creating reusable RGBA animations from RGB references requires preserving the intended foreground and its transparency while separating it from the surrounding background. We introduce BRAVER, to our ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：BRAVER, Animating, RGB, References, Reusable, RGBA, Videos, Creating

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16112v1) | [下载PDF](https://arxiv.org/pdf/2612.16112v1.pdf)

---

## [11. Unknown Sources, Known Ancestors: Benchmarking Hierarchical Open-Set Synthetic Image Source Attribution](https://arxiv.org/abs/2612.16110v1)

**作者**：Meiling Li, Pietro Bongini, Kai Zeng 等 7 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

Passive synthetic image source attribution (SIA) seeks to identify the generating source from observable forensic evidence. However, source identity is hierarchical: an unseen generator instance may still belong to a known family and generation paradigm. Existing benchmarks primarily adopt fixed-granularity labels, limiting the evaluation of what remains attributable under source novelty. To address this gap, we introduce HieraSIA-Bench, comprising 1.828 million synthetic images from 183 generator instances across 54 families and 3 generation paradigms. Our hierarchical evaluation protocol distinguishes known instances (Known), unseen instances within known families (U-L3), and unseen families within known paradigms (U-L2). We systematically evaluate classifier-based and reference-based approaches under sample-only source access, assessing valid-ancestor identification, unknown-source rejection, full-path correctness, and cross-level prediction consistency. Experiments reveal that strong known-source identification does not guarantee reliable ancestor recovery: a classifier achieving 97.14\% family-level accuracy on Known queries attains only 39.98\% on U-L3. At a 95\% known-validation acceptance target, its full-path correctness reaches only 7.81\% on U-L3 and 11.22\% on U-L2. Moreover, independently inferred reference-based predictions can be hierarchically inconsistent even when derived from shared evidence. These findings demonstrate that hierarchical attribution reliability cannot be adequately characterized by isolated identification and rejection metrics. The HieraSIA-Bench dataset is available \href{https://huggingface.co/datasets/Meilinger00/HieraSIA-Bench}{here}.

### 🤖 AI 总结

**一句话总结**：Passive synthetic image source attribution (SIA) seeks to identify the generating source from observable forensic evidence. However, source identity is hierarchical: an unseen generator instance may s...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Unknown, Sources, Known, Ancestors, Benchmarking, Hierarchical, Open-Set, Synthetic

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16110v1) | [下载PDF](https://arxiv.org/pdf/2612.16110v1.pdf)

---

## [12. RECON: A Recover-and-Convert Network for RGBT Tiny Object Detection](https://arxiv.org/abs/2612.16106v1)

**作者**：Peiran Peng, Zhenghao Hu, Shiqi Huang 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Round-the-clock wide-area surveillance often requires detecting targets only a few pixels wide under varying illumination, motivating paired visible--thermal (RGBT) sensing. On a size-stratified benchmark, pooled AP can conceal whether an improvement delivers consistent gains across size bins or merely redistributes accuracy among them. In RGBT detectors, recovering detail attenuated by downsampling and deciding how much each stream should be trusted are often coupled in a single cross-modal module, whose placement is typically inherited from architectural convention. For such tiny targets, the two roles are better addressed at different locations: recoverable evidence is concentrated in shallow, high-resolution stages, whereas modality contributions can be modeled when the streams are combined. We therefore propose RECON, a REcover-and-COnvert Network that assigns these roles to two dedicated steps. Cross-Modal Spatial-Frequency Enhancement recovers attenuated detail after every backbone stage, selecting spatial kernels per channel and spectral transforms per frequency bin under joint bimodal guidance. Modality-Aware Residual Fusion then converts the recovered evidence at each merge by jointly recalibrating channels and learning spatially varying modality contributions. Both components are introduced through zero-initialized residual paths, preserving the baseline function at initialization. RECON reaches $48.2$ AP$^{s}$ on RGBT-Tiny and achieves $57.4$ AP$_{50}$ on RGBTDronePerson. It achieves strong performance across four RGBT benchmarks, covering both tiny-object and general-scale detection scenarios.

### 🤖 AI 总结

**一句话总结**：Round-the-clock wide-area surveillance often requires detecting targets only a few pixels wide under varying illumination, motivating paired visible--thermal (RGBT) sensing. On a size-stratified bench...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RECON, Recover-and-Convert, Network, RGBT, Tiny, Object, Detection, Round-the-clock

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16106v1) | [下载PDF](https://arxiv.org/pdf/2612.16106v1.pdf)

---

## [13. MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment](https://arxiv.org/abs/2612.16092v1)

**作者**：Songxiao Yang, Pengyu Dai, Haolin Wang 等 8 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Plain radiography is widely used for musculoskeletal (MSK) assessment, including inflammatory joint-damage scoring, skeletal-maturity estimation, fracture characterization, and bone tumor evaluation. Unlike coarse abnormality recognition, these tasks require structured assessments that may combine localized findings, quantitative or ordinal estimates, multi-image comparison, and uncertainty-aware refusal. However, existing MSK imaging benchmarks mainly evaluate isolated prediction tasks, while current medical-agent benchmarks do not directly test whether agents can orchestrate imperfect image-analysis tools to produce standardized and auditable radiographic assessments. We introduce MSK-CRAFT, to our knowledge the first agent benchmark for structured MSK radiograph assessment using upper-extremity radiographs as a controlled MSK setting. MSK-CRAFT contains 18,351 question-answer pairs spanning five top-level tasks, 23 subtasks, and 27 raw question types, across five granularity levels (G0-G4), covering rheumatoid arthritis assessment using Sharp/van der Heijde (SvdH) scoring, bone-age assessment, fracture and bone tumor evaluation, and out-of-scope handling, with support for longitudinal and bilateral comparison. It provides 48 typed MCP-compatible tools with reliability information and a trace-grounded protocol for evaluating final accuracy, routing, tool use, calibration, refusal, and efficiency. Experiments on 574 expert-selected questions demonstrate the benefits of combining specialist perception with agent-mediated tool use, improving answer accuracy from 0.36 to 0.54 with the same Qwen3-VL backbone. Across ten tool-using agents, accuracy ranges from 0.47 to 0.58, with expected calibration error (ECE) values between 0.20 and 0.38. Further analysis identifies persistent limitations in evidence integration and case-level synthesis, even when agents have access to specialist tools.

### 🤖 AI 总结

**一句话总结**：Plain radiography is widely used for musculoskeletal (MSK) assessment, including inflammatory joint-damage scoring, skeletal-maturity estimation, fracture characterization, and bone tumor evaluation. ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, MSK-CRAFT, Benchmarking, Tool-Using, Structured, Musculoskeletal, Radiograph, Assessment

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16092v1) | [下载PDF](https://arxiv.org/pdf/2612.16092v1.pdf)

---

## [14. ShotFix: Agentic Tree Search for Multi-Shot Video Generation](https://arxiv.org/abs/2612.16083v1)

**作者**：Hyomin Kim, Seohwan Yun, Ye Rin Kim 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Video generation agents decompose a script into shots and generate each shot with off-the-shelf image and video models, yet a single pass often fails to follow the script: requested objects are omitted, actions are left incomplete, and characters drift from their reference images. The same failure in the clip generated for a shot may stem from different inputs, such as the prompt, the reference images, or the keyframe, and the clip alone does not reveal which input is responsible. Existing approaches to correcting these failures either resample without revising the inputs, or revise the inputs but carry a single candidate from one round to the next. Since it is unknown in advance which correction will resolve a failure, several corrections have to be tried and their results kept. We present ShotFix, a training-free multi-agent framework that corrects each shot by a tree search over corrections. The search is carried out by four VLM-based agents, which evaluate clips, propose corrections, select which corrections to run, and connect the finalized shots. In specific, an Evaluator reports the failures of each clip. A Proposer expands a failed clip into several corrections, each revising a different input that may be at fault. Instead of running every correction, a Selector reasons over the global record of the tree to decide which ones to run. Finally, a Connector carries newly introduced objects, places, and lasting state changes to the following shots. Experiments on 30 multi-shot scripts show that ShotFix outperforms existing video generation agents in script following, cross-shot consistency, and motion quality.

### 🤖 AI 总结

**一句话总结**：Video generation agents decompose a script into shots and generate each shot with off-the-shelf image and video models, yet a single pass often fails to follow the script: requested objects are omitte...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, ShotFix, Agentic, Tree, Search, Multi-Shot, Video, Generation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16083v1) | [下载PDF](https://arxiv.org/pdf/2612.16083v1.pdf)

---

## [15. Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards](https://arxiv.org/abs/2612.16076v1)

**作者**：Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin 等 4 位作者  
**分类**：cs.CV, cs.AI, cs.CL, cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but training it typically relies on temporal annotations that are expensive, noisy, and hard to scale. We propose Video-CER (Video understanding with Counterfactual Evidence Rewards), a reinforcement learning framework that learns grounding from question-answer labels alone. During Group Relative Policy Optimization (GRPO) training, the policy cites temporal segments alongside its answer, and a frozen evidence scorer evaluates them with two counterfactual rewards. The sufficiency reward favors segments that alone support the answer, and the necessity reward favors segments whose removal weakens support for the answer. Across grounded VideoQA, temporal grounding, and general VideoQA benchmarks, Video-CER improves localization without any temporal supervision: over the base model, grounded answer accuracy improves by 7.6 points on NExT-GQA and 7.2 points on ReXTime.

### 🤖 AI 总结

**一句话总结**：Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but tr...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Video-CER, Annotation-Free, Grounded, Video, Understanding, via, Counterfactual, Evidence

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16076v1) | [下载PDF](https://arxiv.org/pdf/2612.16076v1.pdf)

---

## [16. Point or Abstain: A Benchmark and Training-Free Method for Part Grounding with LVLMs](https://arxiv.org/abs/2612.16058v1)

**作者**：Yelin Heo, Jin Hyun Kim, Sungeun Hong 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Part grounding requires locating specific object parts while recognizing when they cannot be visually grounded. Even when an object is visible, its queried part may be absent, occluded, or outside the image. However, existing part-pointing benchmarks primarily evaluate localizable parts, with limited assessment of part-level ungroundability. We introduce Open-Presence Part Grounding, requiring models to localize visually groundable parts and abstain otherwise. To support this task, we construct PartCan from PACO-LVIS, with human-verified part-ungroundability cases and matched test triplets spanning Part Groundability (PG), Object Ungroundability (OU), and Part Ungroundability (PU), sharing a common object-part query and a point-annotated support image. We further propose PAGER, a training-free method that builds on attention-correspondence-based point localization and combines an LVLM's Yes/No logit margin with candidate-level visual evidence for groundability-aware abstention. Evaluation on PartCan-Matched reveals substantial rejection gaps between object-absence and part-ungroundability, reaching 53.25 percentage points for SAMTok. Compared with POP + Margin Gate, PAGER improves positive pointing accuracy by 10.25 percentage points and the combined pointing-and-rejection score by 5.88 percentage points on PartCan-Matched using Qwen2.5-VL-7B.

### 🤖 AI 总结

**一句话总结**：Part grounding requires locating specific object parts while recognizing when they cannot be visually grounded. Even when an object is visible, its queried part may be absent, occluded, or outside the...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：or, Point, Abstain, Benchmark, Training-Free, Method, Part, Grounding

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16058v1) | [下载PDF](https://arxiv.org/pdf/2612.16058v1.pdf)

---

## [17. ReSwap: Do Image Editing Judges Match Changes to the Request?](https://arxiv.org/abs/2612.16052v1)

**作者**：Sihyun Kim, Sanghyun Jo, Kyungsu Kim  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Vision-language judges rank and train image editors. Since a good edit makes the requested changes and no others, a judge must match each change in the output to the request. ReSwap tests this by holding the output fixed and swapping the request, which turns the same change from requested to unrequested. Preservation scores built on one open base model meet four to twelve of ReSwap's twelve conditions. The one that meets all twelve agrees with experts less often than a count of changed pixels. The failure lies in the question and the labels, not the model. Asked about one change at a time, six open models pass the tests that their own ratings fail. An 8B judge trained on a larger model's ratings inherits their response to requested changes, whereas the same model trained on labels that count changed pixels outside the located request meets all twelve conditions. So does a judge that adds per-change verdicts to this count. Two public checkpoints trained with a reward that ignores unrequested changes alter nearly twice as much outside the request as before training. A second change inside the requested object remains open. We release the benchmark and all scores.

### 🤖 AI 总结

**一句话总结**：Vision-language judges rank and train image editors. Since a good edit makes the requested changes and no others, a judge must match each change in the output to the request. ReSwap tests this by hold...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Do, ReSwap, Image, Editing, Judges, Match, Changes, Request?

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16052v1) | [下载PDF](https://arxiv.org/pdf/2612.16052v1.pdf)

---

## [18. The Answer Lies Within: Inferring Hidden Physics from a World Model's Own Jacobian](https://arxiv.org/abs/2612.16033v1)

**作者**：Chenxu Zhang, Yirui Yuan, Chenyang Zheng 等 7 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

Latent world models plan by predicting action outcomes, but in a new environment, physical properties such as mass and friction cannot be read from images, and predictions degrade. Existing adaptation methods can raise planning success without reliably using evidence from the current environment. We ask what a world model lacks. Analyzing trained models, we find that it lacks conditions, not laws: adjusting only the environment condition of a frozen predictor is comparable to retraining it and recovers the error reduction obtained with the true physical parameters, and the model's own local response to the condition indicates how to correct it. JaCA uses the model's Jacobian with respect to an environment latent to turn each prediction residual into a linear constraint, aggregates the constraints into a closed-form Gaussian estimate, and conditions the full nonlinear predictor on it. Training through this inference shapes the model's sensitivities for identification, without a separate context encoder or physical labels. The resulting adaptation is order-invariant and improves as evidence accumulates. Across Reacher, Two-Puck, PushT, and PointMaze, JaCA reaches mean planning success of 58.2% and 60.5% with two and four interactions, exceeding the strongest baseline by 7.9 and 9.6 points, respectively. With four interactions on Reacher, it recovers 96.6% of the prediction gain available with known physics.

### 🤖 AI 总结

**一句话总结**：Latent world models plan by predicting action outcomes, but in a new environment, physical properties such as mass and friction cannot be read from images, and predictions degrade. Existing adaptation...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Answer, Lies, Within, Inferring, Hidden, Physics, World, Model's

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16033v1) | [下载PDF](https://arxiv.org/pdf/2612.16033v1.pdf)

---

## [19. CultureSim: Diverse Cultural Visual Generation via Perspective Simulation](https://arxiv.org/abs/2612.16032v1)

**作者**：Tianci Wu, Xiaolin Chen, Jinxin Guo 等 8 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Cultural visual generation aims to generate images and videos that faithfully depict social activities in a target culture. Existing methods mainly focus on cultural faithfulness and tend to generate only the most typical form of an activity. However, the same activity often takes different forms across regions and social groups. To generate such diverse forms, we propose CultureSim, a multi-agent cultural simulation framework for diverse and faithful cultural visual generation. To support the simulation, we construct the Diverse Cultural Persona Dataset with 1,211 personas from 16 countries, where each persona is tied to a specific region and one category of cultural activities. Agents conditioned on these personas first describe the activity independently and then review the descriptions of one another, which yields a global description pool. CultureSim then identifies distinct scenes representing different forms of the activity and selects scene-specific descriptions through an optimization strategy. Finally, the selected descriptions are organized into scene graphs that capture element relationships and spatial arrangements, which are transformed into prompts for image and video generation. Extensive experiments demonstrate that CultureSim outperforms existing methods in both cultural faithfulness and generation diversity.

### 🤖 AI 总结

**一句话总结**：Cultural visual generation aims to generate images and videos that faithfully depict social activities in a target culture. Existing methods mainly focus on cultural faithfulness and tend to generate ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：CultureSim, Diverse, Cultural, Visual, Generation, via, Perspective, Simulation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16032v1) | [下载PDF](https://arxiv.org/pdf/2612.16032v1.pdf)

---

## [20. Looking Outside the Box: Leveraging Context for Generative Super-Resolution](https://arxiv.org/abs/2612.15991v1)

**作者**：Asvin Kumar Venkataramanan, Abhiram Gnanasambandam, Abhinau K. Venkataramanan 等 5 位作者  
**分类**：cs.CV, eess.IV  
**发布时间**：2026-12-10

### 📄 论文摘要

Modern smartphone cameras achieve wide zoom ranges by combining optical and digital zoom. In digital zoom, the region of interest (ROI) is cropped from the sensor-captured frame and processed through an image signal processing (ISP) pipeline to upsample it to the desired resolution. State-of-the-art super-resolution (SR) algorithms take the low-quality (LQ) output of this pipeline as input. However, the lack of access to the discarded pixels outside the ROI causes these algorithms to miss rich surrounding context that could guide reconstruction. To address this limitation, we propose a novel image SR pipeline --- Looking Outside the Box (LOB-SR) --- that co-designs the capture-time ISP and the post-processing algorithm to leverage the surrounding context. At capture time, our system preserves surrounding context. To jointly process the cropped LQ image and its surrounding context, we introduce LOB-Gen, a generative super-resolution method built on a custom multi-stream Diffusion Transformer (DiT) backbone and smart fractional positional IDs (SmartRoPE). LOB-Gen effectively utilizes the surrounding semantic and structural signals from the context. Through extensive synthetic experiments, we demonstrate the effectiveness of LOB-SR, showing marked improvements in no-reference metrics (MUSIQ, MANIQA, and CLIPIQA) alongside significant qualitative enhancements on real smartphone captures.

### 🤖 AI 总结

**一句话总结**：Modern smartphone cameras achieve wide zoom ranges by combining optical and digital zoom. In digital zoom, the region of interest (ROI) is cropped from the sensor-captured frame and processed through ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Looking, Outside, Box, Leveraging, Context, Generative, Super-Resolution, Modern

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.15991v1) | [下载PDF](https://arxiv.org/pdf/2612.15991v1.pdf)

---

## [21. STAVL-MR: Statement Verification Pretraining for Brain MRI Vision-Language Models](https://arxiv.org/abs/2612.15988v1)

**作者**：Hannah Yun, Hyunwoong Kim, Taejin Jeong 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Brain magnetic resonance imaging (MRI) reports describe multiple findings in lengthy narratives, where subtle changes in wording can lead to substantially different clinical interpretations. However, existing image-report models exhibit limited sensitivity to these semantic differences. In this paper, we present STAVL-MR (STAtement Verification Pretraining for Brain MRI Vision-Language Models), a two-stage framework that learns clinically meaningful distinctions through statement verification. The first stage jointly trains a report latent block and statement verifier on text alone to verify report statements, single-attribute counterfactuals, and cross-report statements against a report. The second stage employs a multi-sequence MRI encoder to predict report representations under latent alignment and supervision from the verifier, thereby preserving these clinical distinctions in visual features. We further introduce MR-RATE-cFact, a counterfactual zero-shot benchmark for evaluating sensitivity to changes in five clinical attributes: existence, laterality, location, signal, and size. Across multiple datasets, STAVL-MR outperforms baselines in zero-shot and downstream tasks, while analyses show improved sensitivity to subtle changes in clinical meaning. Code is available at https://github.com/deepnoid-ai/STAVL-MR.

### 🤖 AI 总结

**一句话总结**：Brain magnetic resonance imaging (MRI) reports describe multiple findings in lengthy narratives, where subtle changes in wording can lead to substantially different clinical interpretations. However, ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：STAVL-MR, Statement, Verification, Pretraining, Brain, MRI, Vision-Language, Models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.15988v1) | [下载PDF](https://arxiv.org/pdf/2612.15988v1.pdf)

---

## cs.LG

## [22. Generative Clustering of Irregularly Sampled Time Series with Latent ODEs](https://arxiv.org/abs/2612.16129v1)

**作者**：Chao Han, Stefanos Ioannou, Felix Breach 等 5 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Clustering irregularly sampled time series is challenging due to sparse, noisy, and variable-length observations. We propose Latent Ordinary Differential Equation with Gaussian Mixture (L-ODE-GM), a generative framework that integrates continuous-time latent dynamics with a Gaussian-mixture prior for joint trajectory clustering and reconstruction. We evaluate L-ODE-GM on synthetic toy trajectories, MuJoCo locomotion dynamics, and real-world speech sequences across clustering, interpolation, and extrapolation tasks. Experimental results demonstrate improved clustering and reconstruction performance over recurrent and post-hoc clustering baselines, particularly under irregular temporal sampling. We also investigate different encoder--decoder architectures and robustness to varying sampling irregularity, observation noise, and limited observation contexts. We further demonstrate the effectiveness of cross-fold clustering stability for unsupervised cluster-number selection, providing a practical means of identifying reproducible cluster structures without ground-truth labels.

### 🤖 AI 总结

**一句话总结**：Clustering irregularly sampled time series is challenging due to sparse, noisy, and variable-length observations. We propose Latent Ordinary Differential Equation with Gaussian Mixture (L-ODE-GM), a g...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Generative, Clustering, Irregularly, Sampled, Time, Series, Latent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16129v1) | [下载PDF](https://arxiv.org/pdf/2612.16129v1.pdf)

---

## [23. Nearly Optimal Regret for Decentralized Online Riemannian Optimization](https://arxiv.org/abs/2612.16122v1)

**作者**：Ruixu Hu, Hao Qiu, Wenying Xu  
**分类**：cs.LG, math.OC  
**发布时间**：2026-12-10

### 📄 论文摘要

Decentralized online Riemannian optimization on Hadamard manifolds arises in decentralized learning problems with intrinsically non-Euclidean decision spaces. Existing first-order methods typically yield curvature-dependent regret bounds of order $\mathcal{O}(N^{5/4}ρ^{-1/2}\sqrt{ζT})$ for geodesically convex losses, where $N$ is the number of agents, $ρ$ denotes the spectral gap of the communication matrix, $T$ is the time horizon, and $ζ$ is a curvature-dependent factor. To overcome this limitation, we propose Decentralized Manifold Implicit Online Gradient Descent (DMI-OGD), a fully decentralized algorithm that combines an implicit proximal update with weighted Fréchet mean consensus. For geodesically convex losses, DMI-OGD achieves a curvature-free regret bound of $\mathcal{O}(N^{5/4}ρ^{-1/2}\sqrt{T})$. For strongly geodesically convex losses, it achieves a regret bound of $\mathcal{O}(N^{3/2}ρ^{-1}\log T)$. To improve the network dependence, we introduce Accelerated Decentralized Manifold Follow-the-Regularized-Leader (ADM-FTRL). ADM-FTRL achieves regret bounds of $\mathcal{O}(Nρ^{-1/4}\sqrt{T\log N})$ for geodesically convex losses and $\mathcal{O}(Nρ^{-1/2}\log N\log T)$ for strongly geodesically convex losses, matching known Euclidean lower bounds up to logarithmic factors. Together, these results show that neither curvature dependence nor an additional polynomial dependence on the network parameters is intrinsic to decentralized online Riemannian optimization on Hadamard manifolds.

### 🤖 AI 总结

**一句话总结**：Decentralized online Riemannian optimization on Hadamard manifolds arises in decentralized learning problems with intrinsically non-Euclidean decision spaces. Existing first-order methods typically yi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Nearly, Optimal, Regret, Decentralized, Online, Riemannian, Optimization, Hadamard

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16122v1) | [下载PDF](https://arxiv.org/pdf/2612.16122v1.pdf)

---

## [24. Understanding Neural Network Reparameterization in Geophysical Inversion from an Optimization Perspective](https://arxiv.org/abs/2612.16121v1)

**作者**：Anran Xu, Lindsey J. Heagy, Kamran Karimi 等 4 位作者  
**分类**：cs.LG, physics.geo-ph  
**发布时间**：2026-12-10

### 📄 论文摘要

Neural network reparameterization methods, also called test-time learning (TTL) methods or implicit neural representation methods, have recently emerged as a promising approach for geophysical inversion. These methods provide implicit regularization effects, that can complement explicit regularization. Previous studies have focused on effective neural network architectures, but how these methods learn during an inversion has received little attention. Drawing on studies of implicit regularization in supervised learning, we show that the benefits of TTL come not only from the inductive bias of the network but also from the implicit bias of the optimizer. We find that the learning rate can be tuned to control smoothness of boundaries and compactness of target in inverted geophysical models. We compare sharpness values (curvature of the loss landscape at a limit) and show the catapult effect (loss increases at beginning of learning, before decreasing and converging). We find that a larger learning rate tends to cause the optimization to land in a flatter minimum and that flatter minima are associated with sharper boundaries of the recovered target. We argue that the effect of a large learning rate is associated with two-phase learning, which is a process that allows the optimization to escape a sharp region, which is observed and explained in supervised learning methods. We also find that positional encoding introduces an inductive bias that affects the convergence rate and the features recovered. We test our hypotheses using synthetic examples in three-dimensional muon tomography surveys, two-dimensional direct current resistivity surveys, and two-dimensional seismic tomography surveys.

### 🤖 AI 总结

**一句话总结**：Neural network reparameterization methods, also called test-time learning (TTL) methods or implicit neural representation methods, have recently emerged as a promising approach for geophysical inversi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：an, Understanding, Neural, Network, Reparameterization, Geophysical, Inversion, Optimization

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16121v1) | [下载PDF](https://arxiv.org/pdf/2612.16121v1.pdf)

---

## [25. ReTRY: Reusable Tree Representations Yielding Explanations across Interaction Orders and Indices](https://arxiv.org/abs/2612.16101v1)

**作者**：Ungsik Kim, Wooseung Kang, Sangmin Choi 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Explaining tree ensembles often requires multiple interaction attributions across indices and orders. Each choice yields a different view and reveals structure that feature-wise scores alone cannot. To obtain such explanations, existing methods such as TreeSHAP-IQ and Quadrature-TreeSHAP must be rerun for each index and order. This approach results in redundant recomputation. To address this gap, we formalize the Compile-Query problem. In this problem, order- and index-independent computations are compiled into a reusable state. We propose ReTRY, which builds a compiled state of minimal dimension that is sufficient for queries over all cardinal interaction indices. Empirically, even including compilation, ReTRY matches the runtime of baselines on the first query and answers each later query in less than 1 microsecond.

### 🤖 AI 总结

**一句话总结**：Explaining tree ensembles often requires multiple interaction attributions across indices and orders. Each choice yields a different view and reveals structure that feature-wise scores alone cannot. T...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：ReTRY, Reusable, Tree, Representations, Yielding, Explanations, across, Interaction

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16101v1) | [下载PDF](https://arxiv.org/pdf/2612.16101v1.pdf)

---

## [26. CreSTAL: An In Silico Reinforcement Learning Environment for Targeted Materials Editing](https://arxiv.org/abs/2612.16035v1)

**作者**：Jordan Madison, Amandeep Gupta, Piyush Jha 等 4 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

We present CreSTAL, an in silico reinforcement learning environment for training language models to edit crystalline materials toward desired properties, together with an open dataset of 2.61 million computed edit evaluations. The environment connects structured proposals to composition checks, learned-force relaxation, and property prediction, recording the outcomes used to construct scalar rewards. We study supervised fine-tuning followed by single-edit RL for four open language models, evaluating successive editing on 1,000 held-out materials with a $1.4 \pm 0.05$ eV band-gap target. Qwen3-4B improves from 111 to 148 target hits, while other models show smaller gains or declines. Two Qwen reward variants reach 156 and 157 hits, compared with 143 for CDVAE latent-space optimization. The released resource contains raw and curated candidate views, starting structures, historical demonstrations, and training-ready conversations. Together, CreSTAL and its dataset provide infrastructure for studying property-directed materials-editing policies and their rewards.

### 🤖 AI 总结

**一句话总结**：We present CreSTAL, an in silico reinforcement learning environment for training language models to edit crystalline materials toward desired properties, together with an open dataset of 2.61 million ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, CreSTAL, Silico, Reinforcement, Learning, Environment, Targeted, Materials

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16035v1) | [下载PDF](https://arxiv.org/pdf/2612.16035v1.pdf)

---

## [27. Stand Alone, Improve Together: Distributed Error-Aware Collaborative Inference for Edge Large Language Models](https://arxiv.org/abs/2612.16026v1)

**作者**：Feiye Ye, Ningning Ding  
**分类**：cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Large language models are increasingly expected to run on edge and personal devices, where low-bit quantization enables local inference under constrained resource budgets. However, aggressive quantization degrades accuracy, and recovering this loss often places extra compensation computation back on the same constrained device. Collaborative inference with external devices offers a promising auxiliary path, but existing methods typically split the critical forward path or keep quantization-error recovery on the constrained device. To address such blocking and overhead limitations, we propose Distributed Error-Aware Collaborative Inference (DEAC), a collaborative inference framework that derives asynchronous auxiliary compensation from quantization errors to recover accuracy. The main device runs the quantized model without waiting, while auxiliary devices compute correction signals for later-layer injection. Concretely, DEAC builds first-order MLP corrections from quantization errors, selects layers with large error impact under auxiliary resource budgets, and learns cross-layer mappings that adapt asynchronous corrections to later injection points. Experiments on low-bit quantized language models show that DEAC reduces perplexity by 33.9% on WikiText-2 and 34.6% on C4, and improves average zero-shot accuracy by 6.49% over raw quantized models.

### 🤖 AI 总结

**一句话总结**：Large language models are increasingly expected to run on edge and personal devices, where low-bit quantization enables local inference under constrained resource budgets. However, aggressive quantiza...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Stand, Alone, Improve, Together, Distributed, Error-Aware, Collaborative, Inference

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16026v1) | [下载PDF](https://arxiv.org/pdf/2612.16026v1.pdf)

---

## [28. DReS: Balancing Dominant and Residual Spectral Supervision for Time-Series Forecasting](https://arxiv.org/abs/2612.16007v1)

**作者**：Meng Zhaotong, Wang Enshuang, Peng Furong 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Accurate time-series forecasting is critical in decision-making domains that rely on high-quality predictions for long-term planning. For real sequences, the frequency spectrum often reveals a common structural imbalance: a few high-energy frequencies often capture major trends and periodic structures, while the remaining frequencies may contain weaker local variations and fine-grained predictive cues. Existing deep forecasting models, however, are still predominantly trained with point-wise losses such as Mean Squared Error (MSE), which offer no mechanism to distinguish frequencies and suffer from a dominant-gradient bias: high-energy components can dominate optimization and leave the residual component insufficiently optimized. To address this, we propose DReS, a frequency-aware loss function that balances dominant and residual spectral supervision. It constructs a dominant-frequency mask based on the target spectral magnitudes and uses it to losslessly decompose both the prediction and the target into dominant and residual components. The dominant component is supervised with L1 loss to bound its gradient scale, while the residual component uses MSE loss to retain sensitivity to fine details. A lightweight spectral-consistency regularizer is further introduced to stabilize global frequency alignment. Across 120 configurations, DReS lowers MSE in 103 configurations and MAE in 109, with average reductions of 4.94% and 4.48%, while enhancing low-energy residual optimization.

### 🤖 AI 总结

**一句话总结**：Accurate time-series forecasting is critical in decision-making domains that rely on high-quality predictions for long-term planning. For real sequences, the frequency spectrum often reveals a common ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：DReS, Balancing, Dominant, Residual, Spectral, Supervision, Time-Series, Forecasting

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16007v1) | [下载PDF](https://arxiv.org/pdf/2612.16007v1.pdf)

---

## [29. Resolving Variational Antiparallel Equilibrium and Curvature Bottlenecks in Deep Biharmonic PDEs](https://arxiv.org/abs/2612.16006v1)

**作者**：Kunjian Wang  
**分类**：cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Training Deep Ritz neural solvers on fourth-order biharmonic partial differential equations (PDEs) stalls or diverges under severe operator ill-conditioning ($κ^2$ growth) and stiff boundary penalties ($β\in [10^4, 10^6]$). Across 729 double-precision (float64) pure-JAX runs over nine 2D and 3D linear and nonlinear biharmonic formulations under an 11.2 GiB memory-constrained scaling budget, we establish four mechanistic and algorithmic results. First, spectral diagnostics prove that Euler-Lagrange force balance forces interior and boundary gradients into an antiparallel equilibrium ($\cos \to -1$), destroying multi-task gradient surgeries (ConFIG, PCGrad) while natural-gradient preconditioning lifts secondary curvature ($λ_{10}$) by 3,136x over Adam. Second, we derive exact $O(β^{-1})$ penalty floors, transient below-floor crossover, premature VarPro collapse, and $O(d^2)$ Hard-BC corner drift. Third, combining SPRING and Woodbury/Nystrom natural gradients with overlapping subspace cycling, 256-point chunked jacrev (11.7x VRAM reduction, $O(p_{\mathrm{sub}} N_{\mathrm{tot}} r + r^3)$ scaling), and a deterministic probe tail-guard eliminates late-stage drift and lets skip-free Plain-MLP match RitzNet at 3.1x lower 3D memory. Fourth, Functional Variational ALM (F-ALM) replays frozen stage checkpoints via shifted boundary targets that leave the Gauss-Newton matrix invariant, geometrically breaking $O(β^{-1})$ floors alongside its static-linear single-shot SVD specialization (Frozen-ALM). On a cubic nonlinear biharmonic PDE ($Δ^2 u + 40 u^3 = f$) where Frozen-ALM cannot apply, and under zero-teacher cold starts, Neural F-ALM outperforms baselines by 12.4x-28.9x ($p < 0.008$).

### 🤖 AI 总结

**一句话总结**：Training Deep Ritz neural solvers on fourth-order biharmonic partial differential equations (PDEs) stalls or diverges under severe operator ill-conditioning ($κ^2$ growth) and stiff boundary penalties...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Resolving, Variational, Antiparallel, Equilibrium, Curvature, Bottlenecks, Deep, Biharmonic

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16006v1) | [下载PDF](https://arxiv.org/pdf/2612.16006v1.pdf)

---

## [30. Physiological Parameter Recovery from Few-Qubit Quantum Encodings of Biosignals](https://arxiv.org/abs/2612.16002v1)

**作者**：Deepak Bolleddu, Yan Li, Prabal Datta Barua 等 5 位作者  
**分类**：cs.LG, quant-ph  
**发布时间**：2026-12-10

### 📄 论文摘要

Quantum machine learning models for biosignals encode signal descriptors into a few qubits, but it is unclear how accurately physiological parameters can be recovered after this step. We compared five quantum encoders across voice, electrocardiography (ECG), photoplethysmography (PPG) and electroencephalography (EEG). Synthetic signals with 33 known generating parameters enabled recovery assessment. Separate analyses evaluated prediction changes on four clinical datasets. At 12 qubits, half-range product encoding kept 85\% of raw-descriptor recovery for voice and at least 95\% for ECG, PPG and EEG. Classical principal component analysis (PCA) matched to the product-state dimension bound lost at most 6\%. Angle encoding after PCA kept 33--80\%. Halving the rotation range raised mean recovery in all four signals. Moving qubits towards the vocal-tract register increased F1 and F3 recovery by 8\% and 19\% but reduced speed-quotient and return-phase recovery by 18\% and 28\% relative to equal allocation. These directions recurred on a separately generated 1,500-item test set. In angle-PCA with fixed inputs, adding controlled-Z (CZ) gates lowered mean recovery by 5--43\% relative to no CZ under the standard readout. Adjusting the observables restored no-CZ scores. Half-range product encoding changed clinical breathiness and PPG age $R^2$ by $-0.049$ (95\% paired interval $[-0.080,-0.018]$) and $-0.064$ ($[-0.127,-0.007]$), approximately 11\% below raw scores. Angle-PCA lowered these scores by 79\% and 85\%. Encoder studies should report rotation range, qubit allocation and measured observables.

### 🤖 AI 总结

**一句话总结**：Quantum machine learning models for biosignals encode signal descriptors into a few qubits, but it is unclear how accurately physiological parameters can be recovered after this step. We compared five...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Physiological, Parameter, Recovery, Few-Qubit, Quantum, Encodings, Biosignals

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.16002v1) | [下载PDF](https://arxiv.org/pdf/2612.16002v1.pdf)

---

