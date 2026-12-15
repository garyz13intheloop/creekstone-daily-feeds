# arXiv AI 论文日报 | 2026-12-15

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.LG](#csLG) (12 篇)
- [cs.AI](#csAI) (4 篇)
- [cs.CV](#csCV) (11 篇)
- [cs.CL](#csCL) (3 篇)

---

## cs.AI

## [1. Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents](https://arxiv.org/abs/2612.22220v1)

**作者**：Yan Wang, Guo Chen, Yijun Lu 等 8 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-14

### 📄 论文摘要

An agent may realize that an observation matters only after it has disappeared from context. We introduce Endless-Context-Manager, a DeepSeek Harness (DSH) plugin that delegates memory management to a long-lived subagent. While the main agent works, the Context Manager records findings, tracks which claims the evidence supports, and can flag reasoning errors. It frees space by summarizing selected passages while keeping the originals accessible. We also release Skill Router, which lets the main agent load specialized procedures as the task evolves. Across four long-horizon benchmarks in mathematics, physics, and theoretical computer science, mean relative gains over standard DSH with DeepSeek-V4.1-Flash are 11.6% with the Context Manager, 8.9% with skills, and 11.8% with both.

### 🤖 AI 总结

**一句话总结**：An agent may realize that an observation matters only after it has disappeared from context. We introduce Endless-Context-Manager, a DeepSeek Harness (DSH) plugin that delegates memory management to a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Endless-Harness, Parallel, Context, Management, On-Demand, Skill, Routing, Long-Horizon

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22220v1) | [下载PDF](https://arxiv.org/pdf/2612.22220v1.pdf)

---

## [2. When Can Patient Models Support Virtual Control Arms? A World Model and a Clinical Language Model on 72 Oncology Trials](https://arxiv.org/abs/2612.22219v1)

**作者**：Yunlong Wang, David Ka-Wai Yung, Jay Nanavati 等 8 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-14

### 📄 论文摘要

Early in a trial, few control patients are available, yet the treatment effect still has to be estimated. In this paper, we study when virtual control patients from a patient model give a reliable treatment effect. We judge them by the hazard ratio of the trial rather than by patient-level accuracy. We propose a patient world model that simulates monthly laboratory values, progression and death. We combine it with a hybrid design in which a few real controls correct the risk level of the model. We test both on public oncology trials from Project Data Sphere. The data cover 72 trials (43,793 patients), each hidden from training, and ten randomized trials among them provide the real hazard ratios. We further perform zero-shot testing on R0, a 4B-parameter clinical language model pretrained on IQVIA patient health records that contain no clinical-trial data. As a fully virtual control, the world model gives the most accurate hazard ratios for progression-free survival (median bias 0.098 against 0.327 for gradient boosting). With 10% of the real controls, its 95% intervals are 26% narrower than with these controls alone, the bias is lower, and coverage is 100%. Without fine-tuning, R0 ranks patients by overall survival as well as the models trained on the trials, and its intervals in the hybrid design are 11% narrower. A patient model can thus sharpen the estimate of a treatment effect when only a few randomized controls are available.

### 🤖 AI 总结

**一句话总结**：Early in a trial, few control patients are available, yet the treatment effect still has to be estimated. In this paper, we study when virtual control patients from a patient model give a reliable tre...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：When, Can, Patient, Models, Support, Virtual, Control, Arms?

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22219v1) | [下载PDF](https://arxiv.org/pdf/2612.22219v1.pdf)

---

## [3. STREAM: Sentiment-Enhanced Dynamic Policy Optimization for Multimodal Early Depression Detection in Social Media Streams](https://arxiv.org/abs/2612.22203v1)

**作者**：Yixin Sun, Bichen Wang, Yufei Hou 等 6 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-14

### 📄 论文摘要

Multimodal early depression detection (MEDD) from social media streams aims to identify depressed users as early as possible by chronologically observing their posted videos. Unlike static video-level depression detection, MEDD requires models to handle noisy longitudinal multimodal signals and dynamically decide whether to issue an alert or wait for further evidence. Existing methods usually rely on simple feature concatenation and timestep-wise supervised classification, leading to weak temporal user representations and myopic stopping decisions. In this paper, we propose STREAM, a Sentiment-enhanced Temporal Reinforcement learning framework for EArly Multimodal depression detection. STREAM first constructs a robust user-level representation via Emotion-Guided Cross-Attention, User-level Contrastive Learning, and a Causal and Early Bias Mask, which jointly enhance depression-related affective cues while reducing daily fluctuations. It then formulates MEDD as a sequential decision-making problem and employs Group Relative Policy Optimization to learn an explicit stopping policy that balances accuracy and earliness. Extensive experiments demonstrate that STREAM achieves the best accuracy-earliness trade-off among the compared methods. Attribution and psychiatrist analyses provide exploratory evidence that STREAM attends to meaningful early-stage depression behavioral cues.

### 🤖 AI 总结

**一句话总结**：Multimodal early depression detection (MEDD) from social media streams aims to identify depressed users as early as possible by chronologically observing their posted videos. Unlike static video-level...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：STREAM, Sentiment-Enhanced, Dynamic, Policy, Optimization, Multimodal, Early, Depression

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22203v1) | [下载PDF](https://arxiv.org/pdf/2612.22203v1.pdf)

---

## [4. When to Remember: Working-Set Scheduling for Agentic RL Rollouts](https://arxiv.org/abs/2612.22039v1)

**作者**：Tianqi Xu, Yi Cao, Lu Lv 等 11 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-14

### 📄 论文摘要

Agentic reinforcement learning (RL) requires efficient rollout generation across multi-turn model and tool interactions. Synchronous rollouts advance a fixed batch of trajectories whose mean context length generally grows as execution progresses. Early in a rollout, admitting more trajectories can sustain efficient decode batches while others execute tools. As contexts grow, the marginal benefit of additional decode concurrency falls, while rebuilding evicted state becomes more expensive. Hybrid LLMs further constrain state retention through two capacities: context-dependent KV cache and fixed-size recurrent state per trajectory. We introduce QwenKeep, a two-phase working-set scheduler that decides when to favor state reuse over additional concurrency and how much work to admit while preserving that reuse. It initially favors decode concurrency, then switches to cache-first admission when estimated prefill savings outweigh the decode cost of reduced concurrency. KV-cache and recurrent-state budgets jointly bound the protected working set, with reservations for subsequent context growth. We implement QwenKeep on SGLang and evaluate it on four benchmarks with the hybrid Qwen3.5-397B and full-attention Qwen3-235B models. On Qwen3.5-397B, QwenKeep achieves speedups of 1.76$\times$, 3.71$\times$, 2.02$\times$, and 1.08$\times$ over SGLang Model Gateway on Qwen-DeskWork-Bench, SWE-bench, Terminal-Bench, and $τ^2$-bench, respectively.

### 🤖 AI 总结

**一句话总结**：Agentic reinforcement learning (RL) requires efficient rollout generation across multi-turn model and tool interactions. Synchronous rollouts advance a fixed batch of trajectories whose mean context l...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RL, When, Remember, Working-Set, Scheduling, Agentic, Rollouts, reinforcement

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22039v1) | [下载PDF](https://arxiv.org/pdf/2612.22039v1.pdf)

---

## cs.CL

## [5. Preserving Data Sovereignty in Federated Chatbot Architectures Using Solid](https://arxiv.org/abs/2612.22184v1)

**作者**：Vanessa Frohn, Florian Hölken, André Pomp  
**分类**：cs.CL  
**发布时间**：2026-12-14

### 📄 论文摘要

Conversational agents based on LLMs are increasingly used as interfaces to organizational knowledge. In many deployments, however, such architectures rely on centralized data repositories, creating a tension between technical convenience and data sovereignty, particularly in federated organizational settings, where knowledge is inherently distributed across organizational units and governed by fine-grained access rights.   This paper presents a decentralized chatbot architecture based on Solid that preserves data sovereignty while enabling retrieval-augmented conversational access to federal distributed knowledge while preserving data sovereignty. Each organizational unit maintains control over its data through Solid Pods, while the chatbot operates as an authorized client that dynamically retrieves only those resources for which a user is permitted access. Solid's access control and revocation mechanisms are enforced at query time, ensuring that authorization and revocation access remains aligned with organizational governance structures without requiring permanent data centralization.   We describe the architectural design and discuss the resulting trade-offs between decentralization, performance, and operational complexity. To demonstrate feasibility, we implement a functional prototype with different Solid Pods representing distinct organizational units. The prototype shows that Solid can serve as a practical socio-technical infrastructure for conversational access to federated knowledge.

### 🤖 AI 总结

**一句话总结**：Conversational agents based on LLMs are increasingly used as interfaces to organizational knowledge. In many deployments, however, such architectures rely on centralized data repositories, creating a ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Preserving, Data, Sovereignty, Federated, Chatbot, Architectures, Solid, Conversational

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22184v1) | [下载PDF](https://arxiv.org/pdf/2612.22184v1.pdf)

---

## [6. Language Models Reject Claims Made in Their Own Explanations](https://arxiv.org/abs/2612.22117v1)

**作者**：Sahar Admoni, Assaf Hallak, Ofra Amir 等 4 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-14

### 📄 论文摘要

Large language models are often asked to explain their answers, yet it remains unclear whether they stand behind the claims made in those explanations. We investigate this question in chain-of-thought and post-hoc explanations by extracting commitments, claims asserted as true that stand on their own, and asking the generating model to judge them in isolation. Across five instruction-tuned models and three benchmarks, we find that models reject 10.8% of their commitments, with 46.6% of explanations containing at least one rejected commitment. These rejections persist across validity checks, occur even in explanations of correct answers, and are not simply corrections of factual mistakes: 71% of rejected commitments are true according to independent LLM judges. Investigating this inconsistency, we find that presenting the original question again, even without the answer or explanation, restores endorsement of 63-86% of previously rejected commitments, substantially more than unrelated or lexically similar questions. Our findings reveal a form of explanation inconsistency distinct from factual incorrectness and faithfulness: models can assert claims as reasons for their answers without consistently endorsing those same claims when asked about them independently.

### 🤖 AI 总结

**一句话总结**：Large language models are often asked to explain their answers, yet it remains unclear whether they stand behind the claims made in those explanations. We investigate this question in chain-of-thought...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Language, Models, Reject, Claims, Made, Their, Own, Explanations

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22117v1) | [下载PDF](https://arxiv.org/pdf/2612.22117v1.pdf)

---

## [7. QuantModelBench: Can AI Agents Build Financial Models That Generalize?](https://arxiv.org/abs/2612.22068v1)

**作者**：Jincen Luo, Rui Gao, Hao Liang 等 4 位作者  
**分类**：cs.CL, cs.CE  
**发布时间**：2026-12-14

### 📄 论文摘要

Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial research and produce a pipeline that generalizes beyond development data. We introduce QuantModelBench to test whether agents can develop procedures that generalize to future market periods across two established alpha-modeling tasks: factor timing and multifactor stock selection. For each case, an agent explores alternatives and submits code via a common prediction interface. We then freeze the code and evaluate it over 12 monthly out-of-sample forecasts. We evaluate five agent-model systems over 5,325 trials spanning 213 cases, assessing predictive accuracy, portfolio performance, and research-process quality. All five trail the 12-month return t-statistic rule in factor timing and the rank-based multilayer perceptron in stock selection. Audits in research process further reveal frequent omissions from LLM in reproducibility and execution-constraint checks. These findings show that current LLM agents can produce executable financial programs yet have substantial room to improve in quantitative modeling and research discipline.

### 🤖 AI 总结

**一句话总结**：Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and relia...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, QuantModelBench, Can, Build, Financial, Models, Generalize?, Existing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22068v1) | [下载PDF](https://arxiv.org/pdf/2612.22068v1.pdf)

---

## cs.CV

## [8. Neural Networks Trained with Gradient Descent Provably Learn Brittle Classifiers on Natural Image Datasets](https://arxiv.org/abs/2612.22210v1)

**作者**：Eitan Rabinovich, Yair Weiss  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

Why do modern architectures trained on natural image datasets learn classifiers that are highly susceptible to small perturbations of the input? In this paper we show that the answer may rely on the interaction between the dynamics of randomly initialized gradient descent and the statistics of natural images. We leverage well-known properties of natural images which imply that natural image datasets approximately lie on a low dimensional linear subspace of the input and we prove that for such training sets and for any architecture whose first layer is linear, gradient-based learning starting from random weights will learn a brittle classifier: for any input image, the output of the network can be changed significantly by making a small perturbation which lies outside the subspace. We prove a similar result for convolutional neural networks and visual transformers of any depth when patches of the input lie in a subspace. Experiments with real image data and pretrained classifiers (e.g. CLIP, ViT16) show that our theory also predicts the behavior of commonly used neural network architectures when the data only approximately lies in a subspace.

### 🤖 AI 总结

**一句话总结**：Why do modern architectures trained on natural image datasets learn classifiers that are highly susceptible to small perturbations of the input? In this paper we show that the answer may rely on the i...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Neural, Networks, Trained, Gradient, Descent, Provably, Learn, Brittle

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22210v1) | [下载PDF](https://arxiv.org/pdf/2612.22210v1.pdf)

---

## [9. From Fitting to Sampling: Fast and Controllable Generative Gaussian Representations for Sparse Cardiac MRI](https://arxiv.org/abs/2612.22206v1)

**作者**：Niklas Bubeck, Nil Stolt-Anso, Daniel Rueckert  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

Routine cardiac magnetic resonance (CMR) imaging acquires thick two-dimensional slices separated by large gaps. This leaves the anatomy between imaging planes unobserved, making volumetric reconstruction ill-posed. Continuous representations offer acquisition-aware reconstruction, but conventional implicit and explicit methods require subject-specific optimization and rely on their inductive biases to interpolate missing anatomy. We propose to amortize this inverse problem across a population by learning a conditional flow-matching model that generates continuous anisotropic 3D Gaussian representations directly from sparse CMR slices. With alternating short-axis slices withheld, our method generates a compact continuous representation in $0.27$s, approximately $63\times$ faster than per-subject Gaussian fitting and $144\times$ faster than SIREN, while improving withheld-slice PSNR by $1.28$dB over the strongest baseline. The advantage increases with input sparsity. By varying the training-time balance between parameter-space flow matching and image-space photometric supervision, we investigate the resulting trade-off between distortion, perceptual quality, and predictive variability. Our findings distinguish the role of photometric supervision in improving conditioning from its role in contracting sample variability, motivating a perception-distortion interpretation.

### 🤖 AI 总结

**一句话总结**：Routine cardiac magnetic resonance (CMR) imaging acquires thick two-dimensional slices separated by large gaps. This leaves the anatomy between imaging planes unobserved, making volumetric reconstruct...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Fitting, Sampling, Fast, Controllable, Generative, Gaussian, Representations, Sparse

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22206v1) | [下载PDF](https://arxiv.org/pdf/2612.22206v1.pdf)

---

## [10. Systematic lumbar vertebral trabecula assessment: micro photon-counting CT vs. clinical CT](https://arxiv.org/abs/2612.22205v1)

**作者**：Xinyu Song, Ping Wang, Ruipeng Zhang 等 8 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

Purpose To quantify the gaps between clinical CT and photon-counting CT (PCCT) in lumbar vertebrae CT, and to identify candidate bridge metrics that explain these gaps and could calibrate clinically feasible CT. Materials and methods Ten ex vivo upper lumbar vertebrae from the LumbarSR dataset were imaged with micro PCCT at 52.53, 105.06, and 210.12 $μ$m, with virtual monoenergetic images (VMI) from 10 to 80 keV, and with clinical CT at 500 and 1000 $μ$m. The 52.53 $μ$m micro PCCT images served as the high-resolution reference (HRR). Four slices per vertebra were analyzed in a common ROI using trabecular morphometry, local structural descriptors, image quality metrics, and visual scoring. Results Primary trabecular morphometric metrics differed across modalities (all p < 0.001). Relative to HRR, apparent trabecular thickness (Tb.Th) differences widened from 27.1% at 105.06 $μ$m micro PCCT to 176.3% (500 $μ$m) and 200.0% (1000 $μ$m) clinical CT, while trabecular number (Tb.N) differences widened from 17.1% to 64.2% and 65.6%. The 210.12 $μ$m micro PCCT lay between these ranges. Structural similarity decreased from 0.904 (SSIM) at 105.06 $μ$m micro PCCT to 0.336 to 0.343 for clinical CT. Among VMI reconstructions, 40 keV showed the closest fidelity to HRR (SSIM 0.865). Candidate image quality bridge metrics, including local bone contrast variation, skeleton branch count, SSIM, gradient sharpness, and Tb.N, tracked the resolution dependent trabecular gaps across modalities. Conclusion Spatial resolution strongly determines apparent trabecular size, number, and structural continuity, and clinical CT retains substantial residual gaps despite spatial alignment and common ROI correction. Candidate image quality bridge metrics may enable calibration of clinically feasible CT for quantitative assessment of vertebral bone quality.

### 🤖 AI 总结

**一句话总结**：Purpose To quantify the gaps between clinical CT and photon-counting CT (PCCT) in lumbar vertebrae CT, and to identify candidate bridge metrics that explain these gaps and could calibrate clinically f...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：CT, Systematic, lumbar, vertebral, trabecula, assessment, micro, photon-counting

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22205v1) | [下载PDF](https://arxiv.org/pdf/2612.22205v1.pdf)

---

## [11. LoCUS: Causally Localizing Concepts in the Weights of Vision Encoders](https://arxiv.org/abs/2612.22145v1)

**作者**：Francesco Gentile, Francesco Tonini, Massimiliano Mancini 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

Concept localization aims to identify where a vision encoder implements a target concept, enabling mechanistic understanding and targeted interventions. Existing methods attribute the concept to predefined units, such as neurons or attention heads, but under superposition these units contribute to multiple concepts, so editing them entirely risks interfering with unrelated computations. To overcome this, we propose LoCUS (Locating Concepts Under Superposition), which lets the concept itself guide localization within the weights of a frozen encoder. From unpaired images with and without the concept, LoCUS learns a concept component: a sparse set of low-rank slices of existing weight matrices whose removal suppresses the target concept while preserving unrelated representations. Crucially, the component captures existing computation rather than introducing a new signal to suppress the concept. On toy models, LoCUS recovers ground-truth concept components with median cosine similarity above 0.96, while on a ViT with a LoRA-injected concept, it selects only injected matrices among more than 500 candidates. In CLIP, SigLIP, and DINOv2, removing the localized components improves worst-group accuracy on Waterbirds by up to 34.9 points and more than doubles unsafe-to-safe retrieval on ViSU, outperforming prior localization methods.

### 🤖 AI 总结

**一句话总结**：Concept localization aims to identify where a vision encoder implements a target concept, enabling mechanistic understanding and targeted interventions. Existing methods attribute the concept to prede...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, LoCUS, Causally, Localizing, Concepts, Weights, Vision, Encoders

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22145v1) | [下载PDF](https://arxiv.org/pdf/2612.22145v1.pdf)

---

## [12. GaLaDrive: An Efficient World-Action Model in Semantic Gaussian Latent Space](https://arxiv.org/abs/2612.22137v1)

**作者**：Sibing Yang, Haoang Lu, Zhenye Wang 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

World-action models (WAMs) support predictive planning for autonomous driving by jointly learning future world states and driving actions. Most existing WAMs build on video generation models, which must capture both scene dynamics and visual appearance. These methods typically rely on large pretrained video generation models, resulting in high parameter counts and inference costs. We therefore ask whether a compact 3D semantic scene representation can provide more direct information about world dynamics for planning, without making visual appearance the prediction target. We propose GaLaDrive, an efficient WAM that models world dynamics in semantic Gaussian latent space. GaLaDrive first fuses multi-view camera observations into a unified 3D semantic Gaussian scene. An autoencoder then compresses this scene into a compact latent representation. A Mixture-of-Transformers architecture connects world and action experts through world-to-action attention. With 421M online parameters, GaLaDrive achieves 90.0 and 36.7 EPDMS on NAVSIM v2 Navtest and Navhard, respectively. These results show that compact semantic Gaussian latents can provide useful predictive information for driving, offering a lightweight and efficient alternative to video-based world-action modeling.

### 🤖 AI 总结

**一句话总结**：World-action models (WAMs) support predictive planning for autonomous driving by jointly learning future world states and driving actions. Most existing WAMs build on video generation models, which mu...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, GaLaDrive, Efficient, World-Action, Model, Semantic, Gaussian, Latent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22137v1) | [下载PDF](https://arxiv.org/pdf/2612.22137v1.pdf)

---

## [13. FakeFlickr: A Paired Benchmark for AI-Generated Image Detection with Recursive Generative Inpainting](https://arxiv.org/abs/2612.22133v1)

**作者**：Marek Lechowicz, Jacek Mańdziuk  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-14

### 📄 论文摘要

As generative AI models produce increasingly realistic imagery, detecting synthetic content has become a critical research objective. However, existing benchmarks often introduce semantic biases or miss modern, high-resolution multi-stage manipulation pipelines. We introduce FakeFlickr, a benchmark of 349,613 fully generated or locally edited images paired with 31,783 real photographs from Flickr30k. Every synthetic image shares the captions of its real counterpart, enabling controlled analyses that limit semantic shortcut learning. FakeFlickr also enables systematic investigation of recursive generative inpainting - local inpainting of images that are already AI-generated - with two editors (FLUX.1-Fill and SDXL-Inpainting), each edit evaluated against its exact unedited base. Modern vision-language detectors achieve high accuracy in full-image fake detection, but their performance drops on recursive generative inpainting, where the real-versus-synthetic background cue is absent. Manipulation localization models struggle as well: fine-tuning recovers detection for a known editor, but transfer between editors holds only on real backgrounds. Current detectors appear to rely heavily on global cues and only weakly on local manipulation evidence, making FakeFlickr a useful testbed for more robust forensic tools.

### 🤖 AI 总结

**一句话总结**：As generative AI models produce increasingly realistic imagery, detecting synthetic content has become a critical research objective. However, existing benchmarks often introduce semantic biases or mi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：FakeFlickr, Paired, Benchmark, AI-Generated, Image, Detection, Recursive, Generative

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22133v1) | [下载PDF](https://arxiv.org/pdf/2612.22133v1.pdf)

---

## [14. SEE-Attn: Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation](https://arxiv.org/abs/2612.22110v1)

**作者**：Yunfeng Wu, Liwei Xu, Jun Sun 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

Video diffusion models (VDMs) have achieved remarkable progress in generating high-quality videos, but the quadratic cost of attention over long spatiotemporal sequences limits inference efficiency. Sparse attention methods reduce this cost by skipping less important interactions; yet, their efficient implementations often rely on specialized kernels that require adaptation across hardware backends. To address these challenges, we propose in this paper an attention mechanism termed SEE-Attn. At the core of SEE-Attn lies a dedicated linear and sparse attention mechanism that can be implemented using only regular matrix operations and the standard attention interface. Specifically, we introduce a power-enhanced feature mapping for the linear attention branch, which, according to our theoretical analysis, increases the relative contribution of stronger positive feature interactions to query-key similarity. Moreover, we retain sparse within-window interactions to compute exact attention in important local spatiotemporal regions. Since different attention heads exhibit different spatial and temporal sensitivities based on our observation, we assign them to spatial and temporal groups, each with a tailored window partitioning strategy. To mitigate grid artifacts, we further design a block-wise window shift schedule for the temporal heads that diversifies cross-window interactions while keeping the implementation simple without relying on backend-specific kernel optimization. Experiments demonstrate that SEE-Attn outperforms recent state-of-the-art methods in overall generation quality and achieves the lowest single-block latency on various hardware backends including NVIDIA A100 GPUs and Ascend 910B3 NPUs. Codes will be available.

### 🤖 AI 总结

**一句话总结**：Video diffusion models (VDMs) have achieved remarkable progress in generating high-quality videos, but the quadratic cost of attention over long spatiotemporal sequences limits inference efficiency. S...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SEE-Attn, Simple, Effective, Efficient, Attention, MiniMax-H3, Video, Generation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22110v1) | [下载PDF](https://arxiv.org/pdf/2612.22110v1.pdf)

---

## [15. VGGM-Nexus: Unified Visual Geometry-Grounded Model](https://arxiv.org/abs/2612.22103v1)

**作者**：Chen Zhao, Edgar Sucar, Zihang Lai 等 6 位作者  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-14

### 📄 论文摘要

Visual geometry-grounded transformers provide a powerful foundation for spatial perception by reconstructing 3D scenes in a feed-forward manner. However, most existing approaches target static scenes and cannot be applied to dynamic reconstruction. Recent extensions include dynamic scenes but remain computationally inefficient for point tracking or dense high-resolution reconstruction. To address these gaps, we introduce VGGM-Nexus, an efficient and unified visual geometry-grounded model. VGGM-Nexus builds upon a new query-based paradigm that predicts a patch of 3D points from a root query at a specified target time. To achieve this, we introduce a sparse-to-dense prediction head that enables efficient prediction through two mechanisms: point-to-patch expansion, which progressively upsamples sparse queries into a dense point field; and target attention, which retrieves time-specific evidence from the selected observation. Using only public datasets, VGGM-Nexus achieves leading accuracy and computational efficiency while remaining competitive with task-specific methods, as demonstrated by extensive experiments on 3D point tracking, camera pose estimation, multi-view reconstruction, and depth estimation.

### 🤖 AI 总结

**一句话总结**：Visual geometry-grounded transformers provide a powerful foundation for spatial perception by reconstructing 3D scenes in a feed-forward manner. However, most existing approaches target static scenes ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：VGGM-Nexus, Unified, Visual, Geometry-Grounded, Model, transformers, provide, powerful

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22103v1) | [下载PDF](https://arxiv.org/pdf/2612.22103v1.pdf)

---

## [16. AerialYield-T2M: A Dual-Modality Greenhouse Tomato Dataset with Six-Stage Ripeness Masks and Fruit Counts](https://arxiv.org/abs/2612.22096v1)

**作者**：Afeefa Azam, Iyyakutti Iyappan Ganapathi, Muhammad Owais 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

Ripeness assessment of greenhouse tomatoes is difficult because fruit are occluded, illumination varies, apparent size changes with viewing distance and several maturity stages share one truss. We present AerialYield-T2M, a real-world RGB dataset of 677 frames from a commercial greenhouse: 535 close-range smartphone frames and 142 unmanned aerial vehicle (UAV) frames. The images contain 14,303 manually annotated tomato instances in six ripeness stages (Green, Breakers, Turning, Pink, Light Red and Red), of which 14,190 meet the area criterion used for geometry-dependent products. The release provides polygons, class-specific, semantic and overall-fruit masks, bounding boxes, classification crops, image-level visible-fruit counts and acquisition metadata, so that classification, segmentation, detection and counting can be studied on the same images. A block-grouped training/validation/test split (477/105/95 images), annotation and file-integrity checks and repeated-run reference baselines for all four tasks are included, together with held-out-session and cross-modality tests that show the effect of acquisition shift. The data are openly available on Zenodo under a CC BY 4.0 licence.

### 🤖 AI 总结

**一句话总结**：Ripeness assessment of greenhouse tomatoes is difficult because fruit are occluded, illumination varies, apparent size changes with viewing distance and several maturity stages share one truss. We pre...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：AerialYield-T2M, Dual-Modality, Greenhouse, Tomato, Dataset, Six-Stage, Ripeness, Masks

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22096v1) | [下载PDF](https://arxiv.org/pdf/2612.22096v1.pdf)

---

## [17. ScopeFact-Amodal: Joint Refinement of Visible and Amodal Masks under Occlusion](https://arxiv.org/abs/2612.22060v1)

**作者**：Bolin Ren, Zixuan Chu, Dexin Liu 等 11 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

A model can predict an accurate car silhouette despite labeling the handlebar in front of it as visible car bodywork. The challenge is to infer both where the car continues and where it disappears. We introduce ScopeFact-Amodal, a residual decoder that jointly refines a visible mask and a generative shape estimate using depth, appearance and contact with nearby objects. With identical proposals and shape priors, our teacher improves hidden IoU over a visual decoder by 0.41 to 1.92 percentage points across four full evaluations. After a generator swap without retraining, the gains over the control using the new prior range from 1.09 to 3.00 points on fixed subsets. On 150 occluded photos with text requests, the teacher gains 2.46 points over SDAmodal given the same Qwen3-VL boxes. Our student, ScopeFact-Fast, learns from teacher predictions and features on COCOA. On the 7,517-frame KINS benchmark it reaches 18.92% hidden IoU, exceeding its teacher by 2.54 points (paired 95% CI [2.40,2.67]). For one supplied COCOA box on an RTX 4090, independent runs take 508.93 ms for the teacher and 122.00 ms for the student (medians). The student provides both masks without diffusion at inference.

### 🤖 AI 总结

**一句话总结**：A model can predict an accurate car silhouette despite labeling the handlebar in front of it as visible car bodywork. The challenge is to infer both where the car continues and where it disappears. We...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, ScopeFact-Amodal, Joint, Refinement, Visible, Amodal, Masks, under

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22060v1) | [下载PDF](https://arxiv.org/pdf/2612.22060v1.pdf)

---

## [18. DecepTIV: A Large-Scale Benchmark for Robust Detection of T2V and I2V Synthetic Videos](https://arxiv.org/abs/2612.22041v1)

**作者**：Sotirios Stamnas, Vitomir Štruc, Victor Sanchez  
**分类**：cs.CV  
**发布时间**：2026-12-14

### 📄 论文摘要

The latest advances in generative AI have enabled the creation of synthetic media that are indistinguishable from authentic content. To counteract this, the research community has developed numerous synthetic media detectors, primarily targeting face-centric deepfake manipulations. However, the detection of the most recent type of synthetic videos, Text-To-Video (T2V) and Image-To-Video (I2V), has received considerably less attention, and progress is still limited by the lack of reliable open-source detection datasets. To address this gap, we introduce DecepTIV, a large-scale fake video detection dataset containing thousands of videos generated by the latest T2V and I2V models. To ensure real-world relevance, DecepTIV features realistic-looking scenes in contexts where misinformation could pose societal risks. Additionally, we also propose a modular generation pipeline that supports extending the dataset with future T2V and I2V models. The pipeline generates synthetic videos based on real video content, ensuring content similarity between real and fake examples. We show that such content similarity is essential for training robust detectors, as models may otherwise overfit to scene semantics. We further introduce a rigorous evaluation protocol that includes in-generator, cross-generator, perturbation-based, and cross-dataset testing to simulate realistic detection challenges. Using this protocol, we benchmark the performance of fourteen state-of-the-art fake media detectors and expose critical limitations in their generalization. Finally, to address the shortcomings of existing detectors, we also introduce TuneTIV, a baseline detector trained using Visual Prompt Tuning, which achieves the best performance across nearly all settings.

### 🤖 AI 总结

**一句话总结**：The latest advances in generative AI have enabled the creation of synthetic media that are indistinguishable from authentic content. To counteract this, the research community has developed numerous s...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, T2V, I2V, DecepTIV, Large-Scale, Benchmark, Robust, Detection

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22041v1) | [下载PDF](https://arxiv.org/pdf/2612.22041v1.pdf)

---

## cs.LG

## [19. FedPDS: Dual-Path Personalized Federated Learning Under Dynamic Class-Proportion Shift](https://arxiv.org/abs/2612.22223v1)

**作者**：Junhao Xu, Zhengwei Ni, Zhengguo Sheng 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-14

### 📄 论文摘要

In personalized federated learning with intermittent client participation, dynamic class proportion shift affects current predictions and changes class contributions to shared backbone gradients. We propose FedPDS (Federated Proportion-Guided Dual-Path Supervision) for federated classification with changing class proportions and approximately stable class-conditional distributions. Built on a shared backbone and private classification heads, FedPDS combines shared semantic prototype construction with local class-frequency-guided semantic transfer. Progressive federated prototype geometric debiasing (P-FGD) constructs shared semantic prototypes through fast-slow prototype fusion, progressive correction along the common mean direction, and reliability control. Fisher Hellinger Semantic Transfer (FHST) combines smoothed class frequencies from the current round with these prototypes to construct teacher distributions over non-target classes. It supervises private heads by minimizing a weighted sum of squared differences between the square roots of teacher and student probabilities. The shared backbone receives prototype-based discriminative supervision, with an additional margin regulated by the currently measured class-frequency change and self-normalized feature residuals. The two paths share semantic prototypes, with additional gradients applied separately to the backbone and private heads. Cross entropy jointly trains both components. We evaluate personalized accuracy over predefined round windows under four controlled class-proportion drift scenarios on CIFAR-10, CINIC-10, and UCI Human Activity Recognition (HAR). The results support the effectiveness of FedPDS across the evaluated datasets and controlled drift scenarios.

### 🤖 AI 总结

**一句话总结**：In personalized federated learning with intermittent client participation, dynamic class proportion shift affects current predictions and changes class contributions to shared backbone gradients. We p...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：FedPDS, Dual-Path, Personalized, Federated, Learning, Under, Dynamic, Class-Proportion

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22223v1) | [下载PDF](https://arxiv.org/pdf/2612.22223v1.pdf)

---

## [20. GPU-Accelerated Differentiable Wake Modeling and Reinforcement Learning-Guided Multi-Objective Layout Optimization for Floating Offshore Wind Farms](https://arxiv.org/abs/2612.22140v1)

**作者**：Guodan Dong, Jianhua Qin, Chang Xu 等 4 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-14

### 📄 论文摘要

Planning floating offshore wind farms requires jointly optimizing annual energy production, balance of system (BoS) cost, and damage equivalent load (DEL) under mooring and site constraints. However, existing wake solvers are CPU-bound without differentiable floating coupling, discrete cable routing blocks gradients, and evolutionary algorithms converge slowly in high dimensions. This study develops a GPU-accelerated differentiable floating wake library (\texttt{WakeX}) and a reinforcement learning-guided hybrid multi-objective optimizer (RL-WakeX). \texttt{WakeX} unifies steady analytical and dynamic wake models with quasi-static surge, sway, and pitch equilibrium across 5, 15, and 22~MW turbines. RL-WakeX adaptively coordinates evolutionary search, clearance repair, and projected Adam refinement using exact GPU minimum spanning tree routing, a smooth cable model, and a monotonic Palmgren--Miner DEL model. \texttt{WakeX} matches FLORIS and PyWake at a $95.7\times$ CPU speedup over FLORIS, delivers $35.1\times$ forward and $33.9\times$ gradient GPU speedup at 100 turbines (RTX~5090D), and outperforms IEA Wind Task~37 baselines. Across 16 to 100 IEA~15~MW turbines (0.24 to 1.5~GW) and a nonconvex 36-direction site, RL-WakeX raises 3D hypervolume by $23.4\%$ to $40.9\%$ over NSGA-II (100 turbines in $67.8~\mathrm{s}$) and yields $2.5\times$ to $5.4\times$ denser, $50\%$ to $74\%$ more uniform fronts than Multi-Start Adam. Upscaling from 15 to 22~MW cuts BoS cost by $28.5\%$ and DEL by $4.0\%$ at comparable levelized cost of energy. This framework enables minute-scale deep-water siting, wake-model uncertainty screening, and future layout and control co-design.

### 🤖 AI 总结

**一句话总结**：Planning floating offshore wind farms requires jointly optimizing annual energy production, balance of system (BoS) cost, and damage equivalent load (DEL) under mooring and site constraints. However, ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：GPU-Accelerated, Differentiable, Wake, Modeling, Reinforcement, Learning-Guided, Multi-Objective, Layout

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22140v1) | [下载PDF](https://arxiv.org/pdf/2612.22140v1.pdf)

---

## [21. Enhancement of Physical Models with Rashomon-Set-Controlled Deep Learning for Robust Inference and Extrapolation](https://arxiv.org/abs/2612.22138v1)

**作者**：Kai-Hendrik Cohrs, Gherardo Varando, Christian Reimers 等 4 位作者  
**分类**：cs.LG, cs.CE  
**发布时间**：2026-12-14

### 📄 论文摘要

Physical models offer interpretability and principled extrapolation but are often incomplete. Hybrid models augment a physical component with a flexible data-driven one, yet suffer from equifinality: many distinct decompositions fit the data near-optimally, leading to unstable parameter inference and unreliable extrapolation. We formalize this through the geometry of Rashomon sets over physical parameters and, viewing regularization as a restriction of the auxiliary hypothesis class, prove that the induced Rashomon sets vary upper semi-continuously with the strength of that restriction. This stability justifies seeking the weakest regularization that achieves a prescribed resolution in parameter space, which we realize with a minimal continuation algorithm that requires no tuning against predictive loss. To study equifinality systematically, we introduce a benchmark of 54 semi-parametric problems with scalar physical parameters, spanning additive and multiplicative composition and evaluated across noise levels and sample sizes (486 configurations), with matched extrapolation splits and paired, significance-tested baselines. Across it, hybrid modeling improves physical-parameter recovery and out-of-distribution prediction but not in-distribution accuracy: the operative benefit is robustness and extrapolation, not predictive fit.

### 🤖 AI 总结

**一句话总结**：Physical models offer interpretability and principled extrapolation but are often incomplete. Hybrid models augment a physical component with a flexible data-driven one, yet suffer from equifinality: ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Enhancement, Physical, Models, Rashomon-Set-Controlled, Deep, Learning, Robust

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22138v1) | [下载PDF](https://arxiv.org/pdf/2612.22138v1.pdf)

---

## [22. Probing the DistPFN methods for mitigating label shift](https://arxiv.org/abs/2612.22130v1)

**作者**：Dirk Tasche  
**分类**：cs.LG  
**发布时间**：2026-12-14

### 📄 论文摘要

In the ICML 2026 paper 'Mitigating Label Shift in Tabular In-Context Learning via Test-Time Posterior Adjustment', the methods DistPFN and DistPFN-T were proposed for mitigating the effect of label shift on the predictions of posterior class probabilities by tabular foundation and other models. Both methods combine the estimation of prior class probabilities for the test dataset with an application of the posterior correction formula for label shift to the estimates of the training posterior class probabilities. The ICML 2026 paper claimed that posterior estimates adjusted with DistPFN or DistPFN-T performed almost as well in terms of achieved accuracy on test datasets as an oracle adjustment method based on the true test prior class probabilities. In addition, DistPFN and DistPFN-T were claimed to perform better than adjustments based on estimates of test prior class probabilities with the EM (expectation maximisation) algorithm. In my note, I probe the validity of these claims. Keywords: Distribution shift, dataset shift, label shift, prior probability shift, replication study.

### 🤖 AI 总结

**一句话总结**：In the ICML 2026 paper 'Mitigating Label Shift in Tabular In-Context Learning via Test-Time Posterior Adjustment', the methods DistPFN and DistPFN-T were proposed for mitigating the effect of label sh...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Probing, DistPFN, methods, mitigating, label, shift, ICML, paper

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22130v1) | [下载PDF](https://arxiv.org/pdf/2612.22130v1.pdf)

---

## [23. Forgetting-Resistant Few-Shot Adaptation in Medical Imaging via Localized Plasticity in Kolmogorov-Arnold Networks](https://arxiv.org/abs/2612.22116v1)

**作者**：Shivam Zample, Abhishek Singh Sambyal, Deepti R Bathula  
**分类**：cs.LG  
**发布时间**：2026-12-14

### 📄 论文摘要

Few-shot learning is attractive for medical image classification, where annotations for rare conditions are scarce. Clinical deployment, however, demands stability as well as plasticity: adapting to a new diagnostic task must not silently degrade performance on already-validated ones. We argue that a major source of catastrophic forgetting in gradient-based meta-learning is structural: the globally coupled weights of MLP adaptation layers cause every task update to perturb the entire parameter space. We propose the Kolmogorov-Arnold Meta Learner (KAML), which replaces the linear transformations in the metric learner and task-specific classifier with KAN layers. Because KANs parameterize each connection as locally supported B-splines, coefficient updates have functionally localized influence, giving an architectural bias toward interference-resistant adaptation. On MedMNIST and Messidor-2, KAML improves few-shot accuracy over its MLP counterpart at moderate overhead (5-12% memory, 22-40% adaptation time), and under sequential adaptation it reduces, sometimes reverses, source-task forgetting across narrow-to-moderate domain shifts. It remains competitive with elastic weight consolidation (EWC), which explicitly penalizes changes to parameters deemed important for previous tasks, while incurring lower end-to-end cost. Update heatmaps and spline visualizations on these benchmarks show that KAN coefficient updates are sparse and localized when the required adaptation is small. Under extreme cross-modality shift (fundus to OCT), however, this locality no longer holds: adapting to the target demands large coefficient movements, and KAML forgets the source more than the baselines.

### 🤖 AI 总结

**一句话总结**：Few-shot learning is attractive for medical image classification, where annotations for rare conditions are scarce. Clinical deployment, however, demands stability as well as plasticity: adapting to a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Forgetting-Resistant, Few-Shot, Adaptation, Medical, Imaging, via, Localized, Plasticity

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22116v1) | [下载PDF](https://arxiv.org/pdf/2612.22116v1.pdf)

---

## [24. Tail-Matched Structure-Preserving Neural Operators for Lévy-Fokker-Planck Equations](https://arxiv.org/abs/2612.22098v1)

**作者**：Huy Hoang Le, Kim-Anh Nguyen, Guang Lin  
**分类**：cs.LG, math.NA  
**发布时间**：2026-12-14

### 📄 论文摘要

Learning probability-density operators for Lévy-Fokker-Planck equations presents a fundamental challenge because probability conservation alone cannot ensure accurate tail representation, while conventional nonlocal residual estimators suffer from rapidly increasing relative variance in extreme regions. We develop a tail-matched structure-preserving neural operator framework that jointly addresses these limitations. We establish the asymptotic limitations of truncated and distributionally mismatched representations and construct complementary architectures combining stereographic compactification with analytical tail envelopes in low dimensions and index-matched mixture distributions with localized reversible transformations in higher dimensions. Both architectures preserve positivity, continuous whole-space normalization, and prescribed asymptotic decay. For physics-informed training, we derive a gauge-invariant logarithmic residual and establish spatially uniform relative-variance control for a dual-defensive multiple importance sampling estimator under explicit analytical conditions. Numerical experiments across linear, bistable, asymmetric, and multidimensional stochastic systems demonstrate improved tail fidelity, non-separable distributional accuracy, and generalization across unseen configurations. The learned operators further enable parameter calibration, directional rare-event estimation, and differentiable risk sensitivity analysis without retraining. These findings highlight the complementary roles of asymptotic structure, stable nonlocal estimation, and finite-radius learning in reliable stochastic inference.

### 🤖 AI 总结

**一句话总结**：Learning probability-density operators for Lévy-Fokker-Planck equations presents a fundamental challenge because probability conservation alone cannot ensure accurate tail representation, while conven...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Tail-Matched, Structure-Preserving, Neural, Operators, Lévy-Fokker-Planck, Equations, Learning, probability-density

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22098v1) | [下载PDF](https://arxiv.org/pdf/2612.22098v1.pdf)

---

## [25. Self-Supervised Hierarchical Representation Learning for Neurological Outcome Prediction from Single-Timepoint EEG After Cardiac Arrest](https://arxiv.org/abs/2612.22095v1)

**作者**：Nabil Hezil, Ahmed Bouridane, Ahcene Bounceur 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-14

### 📄 论文摘要

Electroencephalography (EEG) is central to multimodal neuroprognostication after cardiac arrest, yet clinical deep learning deployment is constrained by heterogeneous montages, variable recording durations, missing clinical metadata, and the absence of continuous multi-day recordings. We present a three-level hierarchical self-supervised framework to predict poor neurological outcome from single-timepoint post-ROSC EEG recordings combined with routine clinical variables. At Level 1, a ConvNeXt-1D and Transformer window encoder is pretrained without outcome labels on 8 s EEG windows via dual masked patch reconstruction and patient-level supervised contrastive learning. At Level 2, a sequence Transformer with learnable attention pooling aggregates up to $N \le 64$ chronological windows into a patient-level EEG embedding. At Level 3, bidirectional cross-attention fuses the EEG embedding with five clinical variables and explicit missingness indicators. In patient-stratified 5-fold cross-validation across $n=518$ quality-controlled patients from five hospitals in the I-CARE v2.1 cohort, the full multimodal model achieves a pooled out-of-fold ROC AUC of 0.7569 (95% CI [0.7132, 0.7995]), PR AUC of 0.8202, and Brier score of 0.1997. Paired patient-level bootstrap comparisons show that clinical-only logistic regression achieves a ROC AUC of 0.7419 ([0.6988, 0.7841]) and EEG-only modeling achieves 0.7402 ([0.6961, 0.7829]), with paired differences ($Δ\text{AUC}=+0.0149$, $p=0.58$ vs. clinical-only; $Δ\text{AUC}=+0.0166$, $p=0.36$ vs. EEG-only) spanning zero. Cross-fold analysis reveals substantial inter-fold variance (AUC 0.6629--0.8180) weakly correlated with site outcome mix ($r=0.110$). We highlight key methodological considerations for single-timepoint EEG prognostication, including leakage control, missingness-aware fusion, and paired statistical benchmarking.

### 🤖 AI 总结

**一句话总结**：Electroencephalography (EEG) is central to multimodal neuroprognostication after cardiac arrest, yet clinical deep learning deployment is constrained by heterogeneous montages, variable recording dura...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Self-Supervised, Hierarchical, Representation, Learning, Neurological, Outcome, Prediction, Single-Timepoint

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22095v1) | [下载PDF](https://arxiv.org/pdf/2612.22095v1.pdf)

---

## [26. Evolving Structural Unfairness Diagnosis in Dynamic Recommendation Graphs via Counterfactual Learning](https://arxiv.org/abs/2612.22090v1)

**作者**：Yicong Li, Daheng Zhu, Cheng Chen 等 7 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-14

### 📄 论文摘要

Dynamic recommendation systems rely on evolving user-item interaction graphs and increasingly shape users' exposure and opportunities over time. Although recent studies have investigated fairness-aware dynamic graph learning, most of them focus on mitigating prediction disparity at individual snapshots, leaving the temporal formation mechanism of unfairness insufficiently explored. This limitation is particularly important in dynamic recommendation, where unfairness is not merely a static outcome but can be gradually amplified through evolving interactions, degree accumulation, and neighborhood dependencies. However, diagnosing such evolving unfairness is challenging because it requires distinguishing the effects of temporal structural changes from ordinary prediction variation, identifying the stages at which disparity emerges, and localizing the structural factors that contribute to its formation. To address this problem, we propose CLiF-DyG, a temporal counterfactual learning framework for diagnosing evolving unfairness in dynamic recommendations. CLiF-DyG constructs factual and counterfactual structural trajectories within a temporal horizon and compares their prediction distributions via energy distance, to capture temporal diagnostic signals and learn local responsibility scores. Experiments on three public datasets show that CLiF-DyG provides explainable unfairness diagnosis and supports targeted structural intervention, achieving disparity reduction while preserving competitive hit-based performance. The code is available in https://anonymous.4open.science/r/CLiF-DyG/

### 🤖 AI 总结

**一句话总结**：Dynamic recommendation systems rely on evolving user-item interaction graphs and increasingly shape users' exposure and opportunities over time. Although recent studies have investigated fairness-awar...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Evolving, Structural, Unfairness, Diagnosis, Dynamic, Recommendation, Graphs, via

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22090v1) | [下载PDF](https://arxiv.org/pdf/2612.22090v1.pdf)

---

## [27. Scaling Electronic Structure Prediction via Chemistry-Aware Graph Parallelism](https://arxiv.org/abs/2612.22080v1)

**作者**：Chanhui Lee, Jaedeok Kim, Sungwoong Kim 等 4 位作者  
**分类**：cs.LG, cs.DC, physics.chem-ph  
**发布时间**：2026-12-14

### 📄 论文摘要

Extending electronic-structure models to broad chemical space and large molecules requires efficient computation and graph parallelism. We propose Chemistry-aware graph Parallelism (ChemP), which enables chemically effective computation via per-atom degree bounds and balances the resulting heterogeneous computation across GPUs. We also extend the training data to 1.07 M molecules up to 350 atoms and spanning 83 elements at the $ω$B97M-V/def2-TZVPD level of theory. Based on ChemP and the extended data, we train models to predict the density functional theory (DFT) Fock matrix across parameter sizes from 30.7 M to 14.5 B. On twelve chemical domains, including lanthanides, ChemP reduces the training time of a 14.5 B-parameter model by 60.1%, relative to prior edge-balancing parallelism with uniform degree execution. The Fock prediction error decreases monotonically as the model scales, and every model has a lower Fock-matrix mean absolute error than the previous state-of-the-art model, HELM, on its two released test sets. Finally, as a DFT self-consistent field initial guess, the Fock matrix predicted by the 14.5 B model reduces DFT computation wall time by an average 22.0% on molecules of up to 350 atoms, and by 22.7% on molecules of up to 455 atoms beyond the training scale.

### 🤖 AI 总结

**一句话总结**：Extending electronic-structure models to broad chemical space and large molecules requires efficient computation and graph parallelism. We propose Chemistry-aware graph Parallelism (ChemP), which enab...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Scaling, Electronic, Structure, Prediction, via, Chemistry-Aware, Graph, Parallelism

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22080v1) | [下载PDF](https://arxiv.org/pdf/2612.22080v1.pdf)

---

## [28. Encode to Decode: Scalable Knowledge Graph Foundation Models from Embedding Models](https://arxiv.org/abs/2612.22051v1)

**作者**：Jaejun Lee, Joyce Jiyoung Whang  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-14

### 📄 论文摘要

Hyper-relational knowledge graphs (HKGs) effectively represent complex facts. While inferring new knowledge in HKGs is a critical problem, current methods cast it as a simple link prediction, assuming that nearly all entities and relations within a fact are known, leaving only a single blank to be filled. However, this restricted assumption may not hold in real-world scenarios in which multiple, or even all, constituent components of a fact may be missing simultaneously. To bridge this gap, we introduce a task called fact generation: generating a valid hyper-relational fact from an arbitrarily masked query, i.e., completing a partially observed fact or generating a fact from scratch. We propose MUZE, the first generative representation learning method for HKGs that learns to model the probability distributions of missing components conditioned on the local fact components and global structure of HKGs via a masked discrete diffusion. MUZE models both the intra-fact dependencies by contextual message passing and inter-fact correlations by aggregating stochastically sampled contexts. MUZE seamlessly unifies link prediction and fact generation within a single training framework, achieving state-of-the-art performance on standard HKG link prediction benchmarks and outperforming LLM-based baselines in generating novel and correct facts.

### 🤖 AI 总结

**一句话总结**：Hyper-relational knowledge graphs (HKGs) effectively represent complex facts. While inferring new knowledge in HKGs is a critical problem, current methods cast it as a simple link prediction, assuming...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Encode, Decode, Scalable, Knowledge, Graph, Foundation, Models, Embedding

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22051v1) | [下载PDF](https://arxiv.org/pdf/2612.22051v1.pdf)

---

## [29. MuFASA - A Domain-Independent Framework for Rapid Prototyping of Multimodal Sensor Fusion Systems](https://arxiv.org/abs/2612.22045v1)

**作者**：Michael Hubner, Kilian Wohlleben, Jan Nausner 等 4 位作者  
**分类**：cs.LG, cs.RO  
**发布时间**：2026-12-14

### 📄 论文摘要

Multimodal sensor fusion is essential for situational awareness, yet building a working fusion system still demands deep expertise in both fusion theory and system integration. Established fusion taxonomies describe what a fusion process should accomplish. They do not specify how to build one. This gap leaves practitioners without a direct path from architectural design to a working, executable system.   This paper introduces MuFASA, a domain-independent framework for rapid prototyping of multimodal fusion systems. MuFASA represents fusion systems as Fusion Graphs: directed acyclic graphs bounded by an explicit Input/Output layer, in which type-compatible wiring alone governs composition. A minimal data model and a declarative Python API let practitioners build a working system in a small number of lines of code, then refine it iteratively as domain understanding grows. The same graph runs unchanged from offline prototyping to live operational deployment. The paper demonstrates MuFASA across two real-world showcases, land and maritime border security and railway security, both operating under controlled real-world conditions. MuFASA is released as open-source software, and complements existing estimation-focused frameworks such as Stone Soup.

### 🤖 AI 总结

**一句话总结**：Multimodal sensor fusion is essential for situational awareness, yet building a working fusion system still demands deep expertise in both fusion theory and system integration. Established fusion taxo...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, MuFASA, Domain-Independent, Framework, Rapid, Prototyping, Multimodal, Sensor

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22045v1) | [下载PDF](https://arxiv.org/pdf/2612.22045v1.pdf)

---

## [30. No Labels, Some Problems: Continual Adaptation in Data Streams with Label Proportions](https://arxiv.org/abs/2612.22028v1)

**作者**：Huw Day, Nan Lu, Telmo de Menezes e Silva Filho  
**分类**：cs.LG  
**发布时间**：2026-12-14

### 📄 论文摘要

Learning from Label Proportions (LLP) trains instance-level classifiers using bags of unlabelled instances annotated only with class proportions. Although suitable to privacy-sensitive and annotation-constrained domains, existing LLP methods assume stationary data distributions, whereas real-world data streams evolve under concept drift. In this work, we establish a loss-agnostic theoretical analysis of drift observability, and introduce principled continual adaptation strategies for continual LLP across virtual, real, and total concept drift. We prove that under standard IID demographic bagging, virtual drift observability is O(1), invariant to bag size N, allowing passive continual adaptation via temporal-knowledge distillation and prior-constrained unlabelled replay, whereas pure real concept drift decays at rate O(1/N) regardless of LLP objective. Conversely, grouping instances into compact Voronoi partitions maximises worst-case real-drift sensitivity to $Θ(1)$, but induces an irreducible Naive Bayes prior transport bias, pointwise mixture-operator rank degeneracy and a strictly positive excess classification risk floor, establishing a fundamental Observability-Identifiability Trade-Off. To resolve this tension, we decouple detection from learning by using synthetic Voronoi regrouping strictly as an unsupervised drift sensor to direct a minimal active medoid budget while retaining demographic bags for weak supervision. Across vision and real-world tabular streams, continual regularisation recovers up to 98.5% of supervised performance under virtual drift. Under real and total drift, our experiments confirm the impact of the transport noise floor, characterising when broad global-medoid coverage excels under diffuse unregularised drift versus when discrepancy-guided Voronoi querying better preserves backward retention and low-budget adaptation.

### 🤖 AI 总结

**一句话总结**：Learning from Label Proportions (LLP) trains instance-level classifiers using bags of unlabelled instances annotated only with class proportions. Although suitable to privacy-sensitive and annotation-...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：No, Labels, Some, Problems, Continual, Adaptation, Data, Streams

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.22028v1) | [下载PDF](https://arxiv.org/pdf/2612.22028v1.pdf)

---

