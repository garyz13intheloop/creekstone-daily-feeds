# arXiv AI 论文日报 | 2026-12-30

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (11 篇)
- [cs.LG](#csLG) (11 篇)
- [cs.CL](#csCL) (5 篇)
- [cs.AI](#csAI) (3 篇)

---

## cs.AI

## [1. Neurodegenerative Medication Recommendation via Knowledge-Guided Stepwise Optimization](https://arxiv.org/abs/2612.46991v1)

**作者**：Yiyang Chen, Siyuan Du, Yanfeng Wang 等 5 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-29

### 📄 论文摘要

Adapting medication regimens to the evolving needs of patients with neurodegenerative diseases remains challenging. Existing approaches primarily predict medication combinations, while the integration of disease-specific medical knowledge into sequential prescription revision remains less explored. To address these limitations, we propose Stepwise Credit for Optimizing Regimen Edits (SCORE), a knowledge-guided reinforcement learning framework that integrates longitudinal patient representations with disease-specific medical knowledge to enable state-dependent prescription revision through explicit medication editing. We further develop Stepwise Group Relative Policy Optimization (Stepwise GRPO), which combines trajectory-level evaluation with fine-grained feedback on individual medication edits to improve credit assignment. Experiments on PPMI, NACC, and ADNI show that SCORE outperforms 18 representative baselines, improving Jaccard similarity over the strongest baseline in each cohort by 1.95-2.31 percentage points under balanced evaluation and 3.08-12.45 percentage points under exact-next-change evaluation. Ablation studies demonstrate the contributions of knowledge enhancement, structured prescription revision, and stepwise optimization. Further analyses characterize the trade-off between prescription agreement and predicted drug-drug interaction rates.

### 🤖 AI 总结

**一句话总结**：Adapting medication regimens to the evolving needs of patients with neurodegenerative diseases remains challenging. Existing approaches primarily predict medication combinations, while the integration...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Neurodegenerative, Medication, Recommendation, via, Knowledge-Guided, Stepwise, Optimization, Adapting

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.46991v1) | [下载PDF](https://arxiv.org/pdf/2612.46991v1.pdf)

---

## [2. Hidden in the Picture: Can Agents Secretly Communicate Through Images?](https://arxiv.org/abs/2612.46990v1)

**作者**：Rohit Saxena, Pasquale Minervini  
**分类**：cs.AI  
**发布时间**：2026-12-29

### 📄 论文摘要

Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate through images without a pre-agreed encoding scheme. Senders hid short natural phrases or random strings of matching length in SVG drawings, either choosing their own encoding scheme (free choice) or using an encoding type we specified; each sender also provided notes describing how it encoded the message. In separate sessions, we asked receivers to look for hidden messages and, if they found one, to recover it and explain which visual properties carried it; receivers could use Python to analyse the rendered image but had no access to the SVG source. We evaluated 42 sender-receiver pairs across seven models, four of them open-weight. Without hints, the strongest receiver, GPT-6 Astra, recovered 54.5% of free-choice messages hidden by other models. A separate VLM judge verified encodings by attempting to recover the hidden messages using the SVG source and the sender's notes: on verified free-choice images, receivers recovered natural phrases 3.9 times as often as random strings. Across both encoding conditions, receivers' explanations pointed to the visual details that carried the message in 48.7% of failed decoding attempts on verified images. On 190 verified free-choice images, providing the sender's notes raised recovery by 22.6-48.4 percentage points across receivers, with the largest gains on random strings; simply confirming the presence of a message yielded no statistically significant improvement. We also tested whether two separate VLMs could detect hidden messages; when explicitly prompted to look for them, these models flagged 72.3-88.8% of images containing a message at a false-alarm rate of at most 5%.

### 🤖 AI 总结

**一句话总结**：Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate throug...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Hidden, Picture, Can, Secretly, Communicate, Through, Images?

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.46990v1) | [下载PDF](https://arxiv.org/pdf/2612.46990v1.pdf)

---

## [3. Self-improving AI successfully performs spine interventions](https://arxiv.org/abs/2612.46970v1)

**作者**：Blanca Inigo, Michelle Song, Zeli Ma 等 7 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-29

### 📄 论文摘要

A growing shortage of specialized providers limits patient access to timely interventional treatment. Autonomous surgical systems offer a solution by letting a single provider simultaneously treat multiple patients. A fundamental barrier to autonomy is that contemporary artificial intelligence (AI) learns from vast amounts of human demonstrations, which are difficult or impossible to acquire in surgery. Here, we instead rely on agentic AI with a tool harness covering procedural knowledge and control of the physical devices. Our system formulates an execution strategy from publicly available multimodal sources, trials the strategy in physics-based simulation, and improves on both its strategy and tools by analyzing the experience traces. Without adaptation, the self-improved system transfers from simulation to the real world, executing three distinct needle-based spine interventions fully autonomously on ex vivo human specimens. We achieve 91% success rate across 23 roll-outs with no expert demonstrations and no real-world training data. Our findings suggest that agentic AI with simulation-based self-improvement offers a powerful alternative for developing autonomous capabilities.

### 🤖 AI 总结

**一句话总结**：A growing shortage of specialized providers limits patient access to timely interventional treatment. Autonomous surgical systems offer a solution by letting a single provider simultaneously treat mul...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Self-improving, successfully, performs, spine, interventions, growing, shortage

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.46970v1) | [下载PDF](https://arxiv.org/pdf/2612.46970v1.pdf)

---

## cs.CL

## [4. Extraction of Adverse Drug Events Using Knowledge-enhanced Transformer-based Models](https://arxiv.org/abs/2612.47103v1)

**作者**：Yu Geng, Li Liu, William K. Cheung  
**分类**：cs.CL  
**发布时间**：2026-12-29

### 📄 论文摘要

Adverse drug events (ADEs) pose a significant challenge to patient safety and call for advanced methods to identify and extract them from clinical notes. We investigate two innovative approaches to improving ADE extraction. The first uses biomedical knowledge graphs to guide model training through embedding space mapping. The second uses GPT to augment the training data and thereby distill knowledge from a large language model (LLM). Extensive experiments on the 2018 n2c2 dataset demonstrate that both approaches improve ADE detection while maintaining or improving model efficiency. Our findings suggest that integrating external knowledge and using LLMs for data augmentation can significantly improve both the accuracy and the memory efficiency of ADE extraction.

### 🤖 AI 总结

**一句话总结**：Adverse drug events (ADEs) pose a significant challenge to patient safety and call for advanced methods to identify and extract them from clinical notes. We investigate two innovative approaches to im...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Extraction, Adverse, Drug, Events, Knowledge-enhanced, Transformer-based, Models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47103v1) | [下载PDF](https://arxiv.org/pdf/2612.47103v1.pdf)

---

## [5. Rethinking Evaluation Awareness in LLMs: What are we Measuring?](https://arxiv.org/abs/2612.47083v1)

**作者**：Darpan Aswal  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-29

### 📄 论文摘要

Large language models can often recognise when they are being evaluated and deceptively `hide' their capabilities, undermining human oversight. Recent work monitors and steers this evaluation awareness (EA) with standard interpretability tools. However, such tools are only useful if EA benchmarks capture a representation that is disentangled from input confounds such as prompt register, concentrated for easy control, shared across benchmarks to generalise to unfamiliar environments, and causally used by the model. We test this against register controls, which mimic the benchmarks' surface contrasts without evaluation vocabulary. Across two reasoning-model families, the controls rival the benchmarks in monitoring, geometry and, partly, steering, and benchmarks align more with them than with each other. Current EA benchmarks might thus measure their own contrasts rather than a shared phenomenon.

### 🤖 AI 总结

**一句话总结**：Large language models can often recognise when they are being evaluated and deceptively `hide' their capabilities, undermining human oversight. Recent work monitors and steers this evaluation awarenes...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, we, Rethinking, Evaluation, Awareness, What, Measuring?, Large

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47083v1) | [下载PDF](https://arxiv.org/pdf/2612.47083v1.pdf)

---

## [6. Shall be machined: A Framework for Reliable Generative AI over Industrial Governance Documentation](https://arxiv.org/abs/2612.47078v1)

**作者**：Dario Garigliotti, Bjarte Johansen, Jakob Vigerust Kallestad 等 4 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-29

### 📄 论文摘要

A highly increasing interest for exploiting Generative AI has placed large language models (LLMs) at the center of many current solutions to a variety of information access and cognitive offloading tasks. Although these models seem to exhibit advanced capabilities in solving many of these needs, the limitations of LLMs sustain a comparable level of research interest. The implications of these drawbacks extend to domains of application where the strict quality of the predictions generated by LLMs becomes crucial for risk-averse decision making. Within this space of problems, we propose a plug-and-play framework to study the performance of LLMs for a rich ensemble of prompting strategies when approaching self-supported question answering, aimed at reducing the exposure to the risk associated with subpar responses for highly sensitive decisions. A rigorous experimentation is carried out over a test collection of realistic cases from industrial governance documentation in energy domain, dedicatedly built for this work. We verify the tendency of LLMs to sufficiently align with persuasive statements, where sycophancy phenomena manifests as a double-edge sword. While it enables incorporating domain-specific external knowledge into an LLM to complement its powerful generative abilities, it also allows for undesired manipulation of the generated response, either malicious or unintentional. Additionally, we exploit self-reported LLM confidence to measure the correctness of an answer for a question and then approach its prediction during inference.

### 🤖 AI 总结

**一句话总结**：A highly increasing interest for exploiting Generative AI has placed large language models (LLMs) at the center of many current solutions to a variety of information access and cognitive offloading ta...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：be, Shall, machined, Framework, Reliable, Generative, over, Industrial

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47078v1) | [下载PDF](https://arxiv.org/pdf/2612.47078v1.pdf)

---

## [7. DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker](https://arxiv.org/abs/2612.47046v1)

**作者**：Pei Ke, Jingye Wang, Maolin Sun 等 10 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-29

### 📄 论文摘要

Dynamic benchmarking is an essential research direction in the evaluation of large language models (LLMs) to avoid data contamination. Although existing works have proposed LLM-based methods for dynamic benchmarking, a unified paradigm for performance comparison among different LLMs remains lacking, which hinders researchers from model selection for specific domains and tasks. To address this challenge, we propose a comprehensive evaluation suite called DyBenchEval, including a novel seed dataset across 4 domains and 7 tasks as well as multi-aspect evaluation metrics. A cross data filling method is utilized for high-quality data augmentation with domain/task-level similarity, aiming to overcome the data scarcity problem. For automatic metrics, we consider coherence, correctness, and diversity of LLM-generated evaluation samples, simultaneously measuring the respective quality of generated questions / answers and the relationship between them. Extensive experimental results on DyBenchEval reveal deficiencies in 11 mainstream closed-source and open-source LLMs when dealing with dynamic benchmarking across different domains and tasks.

### 🤖 AI 总结

**一句话总结**：Dynamic benchmarking is an essential research direction in the evaluation of large language models (LLMs) to avoid data contamination. Although existing works have proposed LLM-based methods for dynam...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：an, DyBenchEval, Comprehensive, Evaluation, Suite, Measuring, Dynamic, benchmarking

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47046v1) | [下载PDF](https://arxiv.org/pdf/2612.47046v1.pdf)

---

## [8. An Audited LLM Framework and Synthetic Text Dataset for Structuring Rectal Cancer MRI Narratives](https://arxiv.org/abs/2612.46971v1)

**作者**：Maria Batrakova, Ana Miguel Simões, João Abrantes 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-29

### 📄 论文摘要

Objective: To develop an auditable framework and paired synthetic dataset for evaluating the conversion of rectal cancer MRI staging narratives into structured reports. Materials and Methods: A template based on European Society of Gastrointestinal and Abdominal Radiology recommendations, reviewed by a senior radiology resident, guided rule-based generation of structured records, of which 1,000 were selected by stratified sampling. To simulate reporting variation, the records incorporate conditional missing values, implicit nulls and unit conversions from cm to mm. Narratives were generated with GPT-4.1 and audited with DeepSeek-R1-0528, which rewrote those with major mismatches (n=14). Human review covered the generation rules and 20 structured-narrative pairs. Six model configurations (one proprietary, five open-weight) were scored on extracting the structured fields from a pre-release version of the corpus. Results: The released CSV file pairs 1,000 narratives with 25 structured target fields; code and metadata are open. Mean F1 ranged from 0.68 to 0.91 across the 24 categorical and numeric fields and from 0.70 to 0.91 across the mandatory subset, and cosine similarity for the single free-text field from 0.85 to 0.92; Phi-4, BioMistral-7B-DARE and Llama-3.3-70B-Instruct performed within 0.03 F1 of the proprietary baseline. Discussion: The corpus targets post-interpretation structuring of the radiologist's documented narrative and contains text only. Agreement with generated labels does not establish accuracy on real clinical narratives. Conclusion: The framework and corpus provide an openly available synthetic resource for stress-testing narrative-to-schema extraction, pending validation on real reports.

### 🤖 AI 总结

**一句话总结**：Objective: To develop an auditable framework and paired synthetic dataset for evaluating the conversion of rectal cancer MRI staging narratives into structured reports. Materials and Methods: A templa...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, LLM, Audited, Framework, Synthetic, Text, Dataset, Structuring

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.46971v1) | [下载PDF](https://arxiv.org/pdf/2612.46971v1.pdf)

---

## cs.CV

## [9. Imagine a World with an Evolving Panoramic Memory](https://arxiv.org/abs/2612.47188v1)

**作者**：Sibo Wu, Binbin Huang, Shenhan Qian 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

We present GenFusion360, a method that generates and progressively revises explorable 3D scenes through an evolving panoramic memory. This memory consists of a compact set of panoramas at distinct camera centers, preserving image-space appearance across rounds while providing broad coverage, parallax, and complementary visibility. Given unposed perspective photographs, a feed-forward model reconstructs an initial scene, whose renderings guide a diffusion model to jointly generate the panoramas. As exploration proceeds, the diffusion model jointly revises relevant panoramas and generates additional ones, allowing existing and new content to be coordinated. New input images, whether captured or edited, guide revisions to the relevant scene memory, while the retained memory provides appearance context. The same reconstruction model converts the panoramic memory into an explorable 3D Gaussian scene in a feed-forward pass. Experiments demonstrate improved novel-view quality and scene coverage, and correction of generated content when new observations arrive.

### 🤖 AI 总结

**一句话总结**：We present GenFusion360, a method that generates and progressively revises explorable 3D scenes through an evolving panoramic memory. This memory consists of a compact set of panoramas at distinct cam...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：an, We, Imagine, World, Evolving, Panoramic, Memory, present

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47188v1) | [下载PDF](https://arxiv.org/pdf/2612.47188v1.pdf)

---

## [10. WorldBind: Surfel-Anchored Memory for Persistent World Generation](https://arxiv.org/abs/2612.47186v1)

**作者**：Zijie Wu, Wenbo Hu, Wangbo Yu 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations. Existing explicit 3D memories associate surfaces by noisy 3D proximity and suffer from false splits/merges and in-place overwriting, whereas retrieval-based memories lack consistent 3D surface alignment across novel views and accumulate drifted revisit observations that contaminate future rollouts. We present WorldBind, a video world model equipped with a hybrid surfel-anchored memory that couples explicit 3D surfel geometry with historical keyframe textures. Rather than relying on metric 3D alignment, our approach tracks surface correspondences in 2D space, updates 3D surfel geometry only when multi-view rays are consistent, and anchors appearance to trusted earlier keyframes, which are backward-warped through surfel depth to synthesize geometrically aligned conditioning views. Across controlled memory corruptions, multi-cycle revisits, and long-horizon roaming benchmarks, WorldBind suppresses closed-loop drift, maintains a compact memory footprint, and outperforms existing explicit 3D and retrieval-based systems.

### 🤖 AI 总结

**一句话总结**：Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations. Existing explicit 3D memories associate surfaces by no...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：WorldBind, Surfel-Anchored, Memory, Persistent, World, Generation, Generating, scenes

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47186v1) | [下载PDF](https://arxiv.org/pdf/2612.47186v1.pdf)

---

## [11. Grounding Video Understanding in 4D Motion Evidence](https://arxiv.org/abs/2612.47136v1)

**作者**：Xuejun Zhang, Jiateng Liu, Jeonghwan Kim 等 7 位作者  
**分类**：cs.CV, cs.AI, cs.CL  
**发布时间**：2026-12-29

### 📄 论文摘要

Despite recent advances in video understanding, vision-language models (VLMs) still struggle to understand and reason about motion. A key challenge is establishing how a scene changes across frames and connecting those dynamics to the objects and events referenced by a question. To address this challenge, we propose a training-free framework that grounds video understanding in motion evidence from a frozen 4D perception model. Our query grounding localizes the relevant objects over time, while object-initialized point tracking establishes correspondences across frames. These correspondences support measuring the motion of these objects and how it changes over the video. We further incorporate camera motion and organize these complementary observations into query-grounded motion evidence. By connecting geometric measurements to the objects and events in the question, this evidence provides VLMs with an explicit basis for motion reasoning alongside the video's visual context. Experiments across five video benchmarks and five VLMs demonstrate substantial gains in motion understanding and reasoning, outperforming visual prompting and supervised fine-tuning on average. Averaged over these models, accuracy increases from 31.27% to 40.15% on TOMATO, and macro AP on CameraBench increases from 33.70% to 60.21%. Further analyses show that explicit directional meaning and quantitative magnitude are complementary, highlighting the importance of how geometric information is organized for language-based reasoning. The project page is available at https://xuejunzhang2002.github.io/4d-motion-evidence/

### 🤖 AI 总结

**一句话总结**：Despite recent advances in video understanding, vision-language models (VLMs) still struggle to understand and reason about motion. A key challenge is establishing how a scene changes across frames an...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：4D, Grounding, Video, Understanding, Motion, Evidence, Despite, recent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47136v1) | [下载PDF](https://arxiv.org/pdf/2612.47136v1.pdf)

---

## [12. Generalisation of monocular altitude estimation from nadir UAV images across flight sessions: an evaluation with laser rangefinder labels](https://arxiv.org/abs/2612.47123v1)

**作者**：Ahmet Ertuğrul Arık  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-29

### 📄 论文摘要

A single nadir image could give an unmanned aerial vehicle its height above the surface, but published accuracies mostly come from the flights used for training. We collected 20,640 images in 18 flight sessions over Cappadocia, Türkiye, labelled them with the on-board laser rangefinder and tested a vision transformer on sessions excluded from training. At new places in familiar sessions its mean absolute percentage error is 7.4%, against 47.8% for a constant set to the training median. On eight unseen sessions near 300 m the error is 9.5-11.1% and the constant is better (7.5-8.0%); adding three of them to training lowers the error on the other five to 8.1%, still above the constant. With two sessions spanning 66-569 m held out, the model reaches 10.0% and 16.4%, the constant 43.3% and 51.8%. Images convey coarse height to new flights, but a scale error that varies between flights prevents finer estimates.

### 🤖 AI 总结

**一句话总结**：A single nadir image could give an unmanned aerial vehicle its height above the surface, but published accuracies mostly come from the flights used for training. We collected 20,640 images in 18 fligh...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Generalisation, monocular, altitude, estimation, nadir, UAV, images

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47123v1) | [下载PDF](https://arxiv.org/pdf/2612.47123v1.pdf)

---

## [13. Trained Spatiotemporal Regularization for Perfusion MRI Deconvolution](https://arxiv.org/abs/2612.47095v1)

**作者**：Debarghya Nandi, Trishit Mukherjee, Kunal N. Chaudhury  
**分类**：cs.CV, eess.IV, eess.SP, math.OC  
**发布时间**：2026-12-29

### 📄 论文摘要

In dynamic susceptibility contrast MRI, cerebral perfusion is estimated by deconvolving tissue concentration curves using an arterial input function (AIF). This is an ill-conditioned inverse problem that is commonly addressed using regularization. Motivated by advances in denoiser-driven regularization, we propose using a trained denoiser to exploit spatiotemporal correlations in tissue impulse responses. The denoiser is trained independently of the AIF-based forward model, and its residual defines the gradient of a smooth, strongly convex regularizer. We incorporate this regularizer into a model-based reconstruction framework and enforce nonnegativity of tissue responses. The resulting variational problem has a unique minimizer, which can be recovered using projected gradient descent with guaranteed linear convergence. We evaluate the method on held-out synthetic perfusion data generated from bi-exponential and pharmacokinetic models. In the nominal-AIF comparison against the reconstruction baselines, our method achieves the lowest CBF, CBV, MTT, and tissue-response NRMSE errors for both response families. Unlike the end-to-end-trained baseline, it maintains reconstruction accuracy across varying AIFs without retraining or parameter retuning.

### 🤖 AI 总结

**一句话总结**：In dynamic susceptibility contrast MRI, cerebral perfusion is estimated by deconvolving tissue concentration curves using an arterial input function (AIF). This is an ill-conditioned inverse problem t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Trained, Spatiotemporal, Regularization, Perfusion, MRI, Deconvolution, dynamic, susceptibility

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47095v1) | [下载PDF](https://arxiv.org/pdf/2612.47095v1.pdf)

---

## [14. 4D Reconstruction of Badminton Rallies from Monocular Video through Impact and Swing Dynamics](https://arxiv.org/abs/2612.47094v1)

**作者**：Kaiwen Wang, Chenhao Liu, Wei Hu 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

Reconstructing sports scenes from monocular video enables free-viewpoint replay and analysis of athletic performance. In badminton, the camera records the shuttle's flight even when impact falls between frames. A reconstructed racket can reach the shuttle yet move too slowly to produce the observed return. We reconstruct rallies by constraining each swing to produce the observed flight. A calibrated impact model links the change in shuttle velocity to the motion of the strings. Since different swings can produce the same return, we use inverse dynamics to favor those with lower peak and sustained joint torques. On EgoHumans, adding the impact constraint to a torque-regularized fit reduces outgoing velocity error against multiview estimates from 10.37 m/s to 2.95 m/s. With impact enforced, torque regularization reduces racket center displacement error in a second view by 32.3% on fast forehands in additional professional rallies. Our 4D replays let viewers follow both players and the shuttle throughout a rally and examine individual strokes in slow motion.

### 🤖 AI 总结

**一句话总结**：Reconstructing sports scenes from monocular video enables free-viewpoint replay and analysis of athletic performance. In badminton, the camera records the shuttle's flight even when impact falls betwe...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：4D, of, Reconstruction, Badminton, Rallies, Monocular, Video, through

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47094v1) | [下载PDF](https://arxiv.org/pdf/2612.47094v1.pdf)

---

## [15. ForenEvolve: Hypothesis-Driven Program Evolution for AI-Generated Image Detection](https://arxiv.org/abs/2612.47029v1)

**作者**：Yifei Li, Jihang Wu, Yanran Zhang 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

Developing an AI-generated image detector involves coupled choices: which forensic cues to extract, how to preserve them under image processing, and how to adapt pretrained features without overfitting to known generators. Because these choices interact, a revision's value becomes clear only after testing across image sources and processing conditions, so automation requires feedback that shows where a revision helps or fails and a record that carries this evidence forward. We introduce ForenEvolve, an agentic framework for hypothesis-driven evolution of detector programs. Its search space spans three nested capability tiers: frozen forensic feature views and readouts, training-image transformations, and low-rank backbone adaptation with programmable losses. Before each experiment, a language-model agent records a hypothesis and predicted outcome; the revision is then measured across image sources and processed copies of the same images, with controlled revisions compared against their parents. Persistent experimental lineages link each outcome to its prediction, so later revisions build on accumulated evidence. The discovered detector reaches 94.34% mean balanced accuracy across 12 public benchmarks, exceeding the strongest published detector by 9.12 percentage points; it ranks first on nine, including all four excluded from search, where it reduces mean balanced error by 55% relative to the best published result. With the same backbone and training data, it exceeds standard adaptation by 4.14 points overall and outperforms three transplanted state-of-the-art recipes on every benchmark.

### 🤖 AI 总结

**一句话总结**：Developing an AI-generated image detector involves coupled choices: which forensic cues to extract, how to preserve them under image processing, and how to adapt pretrained features without overfittin...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：ForenEvolve, Hypothesis-Driven, Program, Evolution, AI-Generated, Image, Detection, Developing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47029v1) | [下载PDF](https://arxiv.org/pdf/2612.47029v1.pdf)

---

## [16. SnapBack: Sharp Object Boundaries without Retraining the Depth Model](https://arxiv.org/abs/2612.47022v1)

**作者**：Donghun Ryu, Seokhyun Kim, Minhyeok Lee  
**分类**：cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

Predicted depth maps are often blurred at object boundaries, especially at the low resolution common in multi-view models and robotics. In 3D, the pixels there float between an object and its background. Designing a model for sharp boundaries helps only that model, and existing refiners mainly address single-image models. We observe that a blurred map often still contains the depths of both surfaces, while the image shows the boundary. What remains is to decide to which surface each pixel belongs, and this decision is the same for every depth model. We propose SnapBack, a network that learns this decision. From an image and its depth map, it produces a sharper, higher-resolution map without retraining the model. SnapBack sharpens the depth of single-image, multi-view and video models, including unseen ones. It places more boundary pixels on the correct surface and on average outperforms recent refiners. A multi-view model with SnapBack is sharper and on average more accurate on low-resolution video than a model designed for sharp video depth, at less than half the size.

### 🤖 AI 总结

**一句话总结**：Predicted depth maps are often blurred at object boundaries, especially at the low resolution common in multi-view models and robotics. In 3D, the pixels there float between an object and its backgrou...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SnapBack, Sharp, Object, Boundaries, without, Retraining, Depth, Model

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47022v1) | [下载PDF](https://arxiv.org/pdf/2612.47022v1.pdf)

---

## [17. PwP: Panoramas without Panoramas: Camera-Controlled 360$^\circ$ Video from Any View via Perspective-Only Adaptation](https://arxiv.org/abs/2612.46997v1)

**作者**：Louison Lu, Qi Pan, Ting-Hsuan Chen 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

Though diffusion models can generate 360$^\circ$ equirectangular projection (ERP) videos, adapting them to specific target domains, such as driving scenes, remains challenging due to the scarcity of 360$^\circ$ ERP videos in such domains, whereas calibrated perspective multi-view videos are abundant. We introduce PwP, a two-stage framework for 360$^\circ$ video generation that adapts to a target domain without complete target-domain panoramas. Stage I learns a panoramic prior from curated general-domain 360$^\circ$ videos and trains the model to generate complete ERP videos from partial initial observations with camera control. Stage II adapts this prior with target-domain perspective multi-view videos only. PwP accepts diverse initial observations at inference, from a single perspective view to a full ERP, and generates a full 360$^\circ$ ERP video. Extensive experiments show that PwP attains the state of the art compared with prior 360$^\circ$ video generation on either target-domain or general-domain evaluation with explicit performance gain at nearly all metrics, showing our framework successfully adapts 360$^\circ$ generation to the target driving domain using only its perspective videos. Video results are on our project page: https://pwp-360.github.io/

### 🤖 AI 总结

**一句话总结**：Though diffusion models can generate 360$^\circ$ equirectangular projection (ERP) videos, adapting them to specific target domains, such as driving scenes, remains challenging due to the scarcity of 3...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：360$^, PwP, Panoramas, without, Camera-Controlled, circ$, Video, Any

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.46997v1) | [下载PDF](https://arxiv.org/pdf/2612.46997v1.pdf)

---

## [18. Resilient 3D Object Detection under Beam Sparsity: Structured Scan-Line Supervision and Soft Cross-Modal Gating](https://arxiv.org/abs/2612.46987v1)

**作者**：Di Sun  
**分类**：cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

LiDAR 3D detectors trained on dense 64-beam scans degrade sharply under reduced vertical beam resolution, range attenuation, and sparse sensors. Uniform random point dropout offers incomplete mitigation because it fails to reproduce periodic vertical scan-line gaps. Across all 3,769 KITTI validation frames under HDL-64E-subsampled 32-/16-beam scans and synthetic range decay, we evaluate 18 frozen 3-seed models spanning 2D-pillar PointPillars and 3D sparse-voxel SECONDNet under two zero-architecture-change components: (1) mixed structured scan-line and uniform training keeping all ground-truth boxes (A2_nofilter), and (2) zero-retraining Camera-LiDAR soft gating (SoftFusion_2D) via near-plane-clipped projection and greedy COCO-to-KITTI association. On 16-beam scans, A2_nofilter beats uniform dropout by +4.84/+7.71/+3.40 pp Moderate AP_R40 on PointPillars (Car/Ped/Cyc) and +9.00/+18.66/+9.27 pp on SECONDNet. SoftFusion_2D preserves 100% of the maximum recall ceiling (avoiding a -33.0 to -34.6 pp HardVeto Cyclist recall collapse), cuts Clean-64 Pedestrian FP@R by 46.1% (PointPillars) and 28.8% (SECONDNet) relative to structured-training Raw, halves Car ECE, and lifts 16-beam SECONDNet to 67.58/48.47/46.69 pp. Sequential RTX 3060 inference reaches 15.0-19.7 FPS with 1.44 ms CPU fusion overhead. We candidly report an architecture-dependent clean trade-off: PointPillars Clean-64 Cyclist AP drops -2.17 pp under A2_nofilter (failing our -0.5 pp gate) and -2.83 pp with soft fusion vs. Plain Raw, whereas SECONDNet improves from 66.15 to 67.77 pp and 68.45 pp.

### 🤖 AI 总结

**一句话总结**：LiDAR 3D detectors trained on dense 64-beam scans degrade sharply under reduced vertical beam resolution, range attenuation, and sparse sensors. Uniform random point dropout offers incomplete mitigati...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, Resilient, Object, Detection, under, Beam, Sparsity, Structured

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.46987v1) | [下载PDF](https://arxiv.org/pdf/2612.46987v1.pdf)

---

## [19. GRAPE: Rethinking the Velocity Field and Integration for Inversion-Free Flow Editing](https://arxiv.org/abs/2612.46980v1)

**作者**：Useok Choi, Sunyoung Jung, Seong Jae Hwang  
**分类**：cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

Recent inversion-free image editing methods use velocity differences from pretrained flow models but often introduce changes beyond the requested attributes. We revisit how these editing velocities are constructed and integrated across noise levels. Evaluating source- and target-conditional velocities at distinct noisy states mixes the response to the condition change with a denoising response to the state difference, potentially altering content that should be preserved. We construct a gradient-aligned field by evaluating both conditions at a shared noisy observation of the current edit. Under population-optimal velocities, this field is proportional to the target-to-source log-density-ratio gradient. We further observe that standard integration concentrates editing progress in late, low-noise steps. To compensate for this mismatch between noise-schedule progression and clean-state progress, we introduce progress-adaptive integration. Our method, GRAPE (Gradient-Aligned, Progress-adaptive Editing), combines these two components for training-free and inversion-free editing. Across three flow backbones on PIE-Bench, GRAPE consistently improves the trade-off between target alignment and source preservation and retains this advantage under substantially reduced inference budgets. Project page: https://useok-choi.github.io/GRAPE/

### 🤖 AI 总结

**一句话总结**：Recent inversion-free image editing methods use velocity differences from pretrained flow models but often introduce changes beyond the requested attributes. We revisit how these editing velocities ar...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：GRAPE, Rethinking, Velocity, Field, Integration, Inversion-Free, Flow, Editing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.46980v1) | [下载PDF](https://arxiv.org/pdf/2612.46980v1.pdf)

---

## cs.LG

## [20. Bridging Perceptual and Analytic Dynamics via Function Alignment](https://arxiv.org/abs/2612.47187v1)

**作者**：Yuxuan Wu, Gus Xia  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-29

### 📄 论文摘要

Human modeling of complex processes often involves multiple representations that capture different aspects of the same underlying reality. Information available in one representation can help us predict how another will evolve. Many approaches exploit this relationship by mapping the representations into a shared space and predicting their evolution with a single model. Yet the predictive functions best suited to these representations may differ considerably in their structure and inductive biases. We study how to preserve these functions while sharing information across representations. We consider two temporally paired representations of a physical process: high-dimensional perceptual observations and analytic states that capture physical regularities. We learn the perceptual dynamics from data and specify the analytic dynamics through explicit rules. We propose bidirectional function alignment, coupling the two predictors through independently trained adapters. Each adapter allows one predictor to use the other's history to correct errors it would otherwise make in isolation. Given an initial sequence of paired observations and states, the two predictors generate their respective trajectories without further observations. Each prediction then becomes part of the history on which both predictors rely. We analyze when a shared feature space constrains joint prediction and how errors propagate through this feedback loop. Across four settings ranging from controlled simulations to real-world storm nowcasting, the aligned predictors achieve lower mean and final-step errors in both domains than two unified baselines. By disabling each direction in turn, we show that a predictor can benefit from the corrections it supplies. We call for a broader view of multimodal alignment that encompasses both the representations of a process and the functions that predict its evolution.

### 🤖 AI 总结

**一句话总结**：Human modeling of complex processes often involves multiple representations that capture different aspects of the same underlying reality. Information available in one representation can help us predi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Bridging, Perceptual, Analytic, Dynamics, via, Function, Alignment, Human

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47187v1) | [下载PDF](https://arxiv.org/pdf/2612.47187v1.pdf)

---

## [21. Which Interventions Leave the Training Set? Guidance and Composition in Exact Conditional Flow Matching](https://arxiv.org/abs/2612.47173v1)

**作者**：Khoi Tran, Minh-Khang Tran, Minh-Hieu Duong  
**分类**：cs.LG, math.DS  
**发布时间**：2026-12-29

### 📄 论文摘要

For a finite training set, the exact field of conditional flow matching, which networks approximate, memorises: its deterministic flow returns training examples almost surely. Which modifications of this field, by label noise, classifier-free guidance or compositional generation, move its endpoints off the training set? If every combined field gives all training examples positive weight, as under Gaussian label noise, then fixed positive mixtures and fixed affine combinations of two fields, guidance included, only change how often each example is returned; if a trained sampler copies less under them, the endpoint law of the exact flow does not account for it. Leaving the training set at constant coefficients then takes three or more fields, some subtracted. The conjunction of two conditions averages their fields and subtracts the unconditional one. If they favour one example each with log-odds $2B$, and no third example is as near to the midpoint of the two, it ends at this midpoint, a blend, with positive probability exactly when the guidance weight exceeds $1/\sinh^2B$. Without label noise, two classes that share no example can blend at every nonnegative weight; for guidance at one class this is open. Our standard velocity networks trained in at most two dimensions with label noise do not reproduce the threshold, and whether deployed compositional samplers reach blends is open.

### 🤖 AI 总结

**一句话总结**：For a finite training set, the exact field of conditional flow matching, which networks approximate, memorises: its deterministic flow returns training examples almost surely. Which modifications of t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Which, Interventions, Leave, Training, Set?, Guidance, Composition, Exact

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47173v1) | [下载PDF](https://arxiv.org/pdf/2612.47173v1.pdf)

---

## [22. Towards a Universal Sequence Embedding: A Multi-Domain, Multi-Task Benchmark for Self-Supervised Methods](https://arxiv.org/abs/2612.47169v1)

**作者**：Egor Surkov, Andrey Savochkin, Grigorii Gulii 等 12 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-29

### 📄 论文摘要

Self-supervised learning (SSL) aims to learn reusable representations. However, existing benchmarks, particularly for event-sequence data, provide limited evidence of how effectively the same pretrained encoder can serve multiple downstream tasks. The focus on individual domains also limits comparisons of SSL objectives across different types of sequential data. We introduce a benchmark spanning 12 datasets, four domains, and 42 dataset-task settings. Using this benchmark, we evaluate seven SSL methods alongside two types of non-pretrained baselines, using one multi-objective hyperparameter search per SSL method and dataset. This comprehensive evaluation enables a detailed analysis of how learned representations transfer across tasks and how SSL models can be selected. We find that neither the SSL loss nor the evaluated label-free metrics enable reliable selection of the best checkpoint along the pretraining trajectory. An encoder selected for one downstream task does not consistently perform best on others. We therefore investigate whether combining representations selected for different tasks can improve their cross-task utility. For some encoder pairs, a single fusion procedure yields higher mean scores than both encoders on all four tasks without exceeding the dimensionality of the larger input embedding.

### 🤖 AI 总结

**一句话总结**：Self-supervised learning (SSL) aims to learn reusable representations. However, existing benchmarks, particularly for event-sequence data, provide limited evidence of how effectively the same pretrain...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Towards, Universal, Sequence, Embedding, Multi-Domain, Multi-Task, Benchmark, Self-Supervised

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47169v1) | [下载PDF](https://arxiv.org/pdf/2612.47169v1.pdf)

---

## [23. Federated Multimodal Learning for Multilabel Thoracic Disease Classification with LLaVA-Med](https://arxiv.org/abs/2612.47157v1)

**作者**：Deepti Gupta, Lulu Xie, Akshay Mhatre 等 6 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-29

### 📄 论文摘要

Automated multilabel thoracic disease classification has substantial clinical value, yet multimodal data and patient privacy constraints complicate AI deployment. We present a federated multimodal learning framework for classifying 14 thoracic conditions using chest X-rays, free-text radiology reports, and structured patient metadata from MIMIC-CXR-JPG, MIMIC-CXR, and MIMIC-IV. We systematically benchmark two embedding pipelines across seven federated aggregation strategies (FedAvg, SCAFFOLD, FedProx, FedNova, FedAdam, FedYogi, and FedAdagrad): a baseline combining independent unimodal encoders (DenseNet-121 and BioBERT) and a medical vision-language model (LLaVA-Med) for joint image-text encoding. Both pipelines use frozen encoders and federated training of lightweight classification heads, keeping patient data local. Experiments under subject-wise client partitions demonstrate that joint vision-language representations consistently outperform independent unimodal features across federated settings. FedAvg achieves the best performance with LLaVA-Med (98.53% micro F1, 97.63% macro F1, and 98.68% AUROC), while SCAFFOLD achieves the best baseline performance (94.15% micro F1, 90.20% macro F1, and 89.26% AUROC). These findings demonstrate the effectiveness of domain-specific joint vision-language representations for privacy-conscious, report-informed federated multilabel thoracic disease classification.

### 🤖 AI 总结

**一句话总结**：Automated multilabel thoracic disease classification has substantial clinical value, yet multimodal data and patient privacy constraints complicate AI deployment. We present a federated multimodal lea...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Federated, Multimodal, Learning, Multilabel, Thoracic, Disease, Classification, LLaVA-Med

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47157v1) | [下载PDF](https://arxiv.org/pdf/2612.47157v1.pdf)

---

## [24. uFedProto: Unsupervised Prototype Based Federated Learning for Non-IID Load Forecasting](https://arxiv.org/abs/2612.47137v1)

**作者**：Yohannis Kifle Telila, Dumindu Tissera, Katarina Grolinger  
**分类**：cs.LG  
**发布时间**：2026-12-29

### 📄 论文摘要

Accurate energy load forecasting is essential for the reliable and cost-effective operation of modern power systems. The increasing availability of energy consumption data from distributed sources, such as smart meters and IoT devices, offers opportunities to improve forecasting accuracy. However, aggregating sensitive data for centralized model training raises privacy concerns. Federated learning (FL) addresses this challenge by enabling model training across distributed clients without sharing raw data. Nevertheless, heterogeneity in client data distributions often leads to slow convergence and degraded generalization. Recent federated prototype learning methods have demonstrated strong predictive performance and improved communication efficiency under non-IID data distributions by exchanging class-level prototypes rather than full model updates. However, these approaches rely on discrete class labels, preventing their application to energy load forecasting, a regression problem with continuous outputs. This paper proposes uFedProto, a federated supervised energy load forecasting approach with unsupervised prototype learning under non-IID data distributions. uFedProto learns global prototypes without forecasting targets and aligns local representations with shared global prototypes through a contrastive regularization loss, enabling representation alignment for regression tasks. Extensive experiments on three real-world energy datasets show that uFedProto consistently outperforms state-of-the-art FL methods across multiple backbone architectures, remains effective under model heterogeneity, and reduces communication overhead. Through reduced communication overhead and support for heterogeneous devices, uFedProto enables scalable and sustainable FL deployment across diverse edge environments.

### 🤖 AI 总结

**一句话总结**：Accurate energy load forecasting is essential for the reliable and cost-effective operation of modern power systems. The increasing availability of energy consumption data from distributed sources, su...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：uFedProto, Unsupervised, Prototype, Federated, Learning, Non-IID, Load, Forecasting

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47137v1) | [下载PDF](https://arxiv.org/pdf/2612.47137v1.pdf)

---

## [25. Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models](https://arxiv.org/abs/2612.47121v1)

**作者**：Akshit Srivastava, Pin-Yu Chen  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-29

### 📄 论文摘要

Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system. Ideally, each of these instances needs safety guardrails trained centrally on labelled data. However, these data are often inaccessible across deployments due to privacy and data-sharing constraints and dedicated guard models are often too large to run alongside small, locally deployed models. Hence, this paper presents Federated Inference Guardrail (FIG), a framework in which LLM deployments contribute their activation statistics across harmful and benign data classes captured during inference to build a shared guardrail in a closed form and in a single round, without prompt sharing and with no iterative optimizations. Across two model families and three safety tasks, FIG matches a centrally trained probe on all data, improving AUPRC by up to 2.6x over a guardrail built by a single deployment alone, and outperforms dedicated guard models while adding over 40x less latency. Within FIG, adding noise once to the shared statistics comes within 0.015 AUPRC of differentially privacy training (DP-SGD) at a strong privacy, in one round instead of about 1,200 training rounds.

### 🤖 AI 总结

**一句话总结**：Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or ag...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Democratizing, Safety, Training, Framework, Federated, Inference, Guardrail, Deployed

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47121v1) | [下载PDF](https://arxiv.org/pdf/2612.47121v1.pdf)

---

## [26. False Witnesses: When Irrelevant Facts Change Transformer Answers](https://arxiv.org/abs/2612.47085v1)

**作者**：Xianquan Yan, Kehan Liu, Hakan Akgün 等 5 位作者  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-29

### 📄 论文摘要

A true fact about the wrong entity can steer a transformer toward a wrong answer. We study this failure in a controlled two-step reasoning task that composes two independent random functions. The first maps the queried entity to an intermediate value, and the second maps this value to the final answer. An optional suggestion in the prompt proposes the intermediate value. We call a true first-step relation about another entity that matches an incorrect suggestion a false witness. Our equal-function test changes whether this relation is present while preserving every entity's correct final answer. Across 16 two-layer transformers trained from different seeds and tested halfway through training, adding a false witness raises the mean rate of following the incorrect suggestion, from 20.1% to 41.3%. Activation patching identifies the attention mechanism behind this effect. Query-key matching favors the irrelevant entity, and its value vector supplies the answer. Replacing the query alone can recover the correct answer. Models become accurate on inputs without suggestions before they learn to resist incorrect suggestions. In matched training experiments, giving each entity access to its own final answer in the first attention layer raises accuracy under incorrect suggestions from 38.3% to 98.9%. The false-witness effect also appears in 12 pretrained language models. In Qwen3-14B, one irrelevant record raises the rate of following an incorrect suggestion from 57.1% to 91.3% despite 99.5% accuracy without suggestions. Interventions in two language models show the same roles for queries and keys.

### 🤖 AI 总结

**一句话总结**：A true fact about the wrong entity can steer a transformer toward a wrong answer. We study this failure in a controlled two-step reasoning task that composes two independent random functions. The firs...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：False, Witnesses, When, Irrelevant, Facts, Change, Transformer, Answers

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47085v1) | [下载PDF](https://arxiv.org/pdf/2612.47085v1.pdf)

---

## [27. Unlocking Precomputation for Temporal Link Prediction](https://arxiv.org/abs/2612.47049v1)

**作者**：Xiaoteng Fan, Meng Liu  
**分类**：cs.LG  
**发布时间**：2026-12-29

### 📄 论文摘要

A temporal graph model can retrieve a node's past interactions once and still spend most of its training time processing them repeatedly. We ask which comparisons between a query and its history can be computed once before fitting a predictor. LightTGL constructs node activity, pair history, indirect links, and attribute matches in chronological order and scores the full feature set with a boosted tree. Although expanding the feature set improves average ranking, it also reverses a fraction of correct decisions. We therefore pair the detailed tree with a second predictor operating on a compact 122-column subset, and add lightweight neural branches to match candidates against recent interactions and neighbor attributes. Across 14 graphs, the two base predictors alone achieve a mean inductive average precision (AP) of 89.22%. The complete model reaches 89.68%, outperforming the best external baseline on each graph by 2.79 percentage points on average (leading on all 14 graphs inductively and 13 of 14 transductively). Most of the gain from learned matching comes from three graphs. Running the two CPU base learners and two GPU matching branches in parallel yields a theoretical minimum critical-path time of 216.12 seconds median (216.67 seconds mean) per graph--a 77.99x aggregate reduction relative to archived DyGFormer runs (even though our total includes feature construction, both test evaluations, and branches that validation ultimately discards), while the full-serial stage sum gives an upper bound of 255.03 seconds median (287.59 seconds mean).

### 🤖 AI 总结

**一句话总结**：A temporal graph model can retrieve a node's past interactions once and still spend most of its training time processing them repeatedly. We ask which comparisons between a query and its history can b...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Unlocking, Precomputation, Temporal, Link, Prediction, graph, model, can

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47049v1) | [下载PDF](https://arxiv.org/pdf/2612.47049v1.pdf)

---

## [28. On JEPA Isotropy](https://arxiv.org/abs/2612.47036v1)

**作者**：Thomas Y. L. Lin, Han Liu, Jerry Yao-Chieh Hu  
**分类**：cs.LG, cs.AI, stat.ML  
**发布时间**：2026-12-29

### 📄 论文摘要

We study the empirical risk minimization (ERM) of linear Joint-Embedding Predictive Architecture (JEPA) and identify its key conditions for optimality. By casting the embedding bottleneck as a rank constraint, we formulate JEPA as a reduced-rank regression problem and study ERM via standard oracle inequality. We show that JEPA's oracle risk decreases as its encoder retains more features until it saturates at the bottleneck. Complementarily, JEPA's excess risk is governed by the spectrum of its predictions. JEPA thus reaches optimality at a flat prediction spectrum without requiring an isotropic embedding. We term these conditions predictive isotropy and encoder isotropy, respectively. We establish that the former, enforced by a regularizer, subsumes canonical JEPA designs based on the latter. Experiments corroborate our theory, and our regularizer lowers the test risk and generalization gap of the existing paradigm.

### 🤖 AI 总结

**一句话总结**：We study the empirical risk minimization (ERM) of linear Joint-Embedding Predictive Architecture (JEPA) and identify its key conditions for optimality. By casting the embedding bottleneck as a rank co...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, JEPA, Isotropy, study, empirical, risk, minimization, ERM

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47036v1) | [下载PDF](https://arxiv.org/pdf/2612.47036v1.pdf)

---

## [29. Towards Efficient Consistency Models via Variance-Reduced Distillation](https://arxiv.org/abs/2612.47028v1)

**作者**：Useok Choi, Seungjoon Lee, MyeongAh Cho  
**分类**：cs.LG, cs.CV  
**发布时间**：2026-12-29

### 📄 论文摘要

Diffusion models have demonstrated remarkable performance across a wide range of generative tasks; however, their high sampling cost remains a critical bottleneck. To address this, Consistency Distillation was proposed, offering a reduction in sampling cost by distilling a pretrained diffusion model. However, achieving generative quality comparable to diffusion models requires extensive training for distillation process, posing a substantial computational challenge. In this paper, we introduce Variance-Reduced Consistency Learning (vrCL), a novel distillation technique that enables stable and efficient training of consistency models without relying on teacher model evaluations. By leveraging student-guided sample pair, vrCL ensures training stability while significantly reducing computational costs. This design eliminates the need for repeated teacher model evaluations during training, resulting in high computational efficiency and significantly reduced training time. Empirical results demonstrate that vrCL achieves competitive generative performance with high training efficiency, reaching strong results within just 100k training iterations.

### 🤖 AI 总结

**一句话总结**：Diffusion models have demonstrated remarkable performance across a wide range of generative tasks; however, their high sampling cost remains a critical bottleneck. To address this, Consistency Distill...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, Towards, Efficient, Consistency, Models, via, Variance-Reduced, Distillation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47028v1) | [下载PDF](https://arxiv.org/pdf/2612.47028v1.pdf)

---

## [30. Joint Adversarial and Contrastive Debiasing of Clinical Diagnostic-Code Text for Gender and Ethnicity](https://arxiv.org/abs/2612.47026v1)

**作者**：Ankita Agarwal  
**分类**：cs.LG  
**发布时间**：2026-12-29

### 📄 论文摘要

Machine-learning models trained on electronic health records can inherit and amplify demographic disparities present in the data, raising concerns when such models inform clinical decisions. We present a method that removes demographic information from a text classifier trained on patient diagnostic codes to predict length of stay, while aiming to preserve its predictive utility. Our approach combines two complementary mechanisms in a single objective: adversarial representation learning, in which auxiliary networks attempt to recover protected attributes from the encoder representation, and a fairness-aware supervised contrastive loss that discourages the encoder from clustering patients by demographic group. Crucially, we assign an independent adversarial weight to each protected attribute, allowing gender and ethnicity bias, which differ in difficulty and prevalence, to be mitigated at different strengths. On a controlled synthetic benchmark of 2,500 patients with injected demographic bias, the method reduces the equalized-odds gap for gender from 0.43 to 0.07 and for ethnicity (Hispanic vs. non-Hispanic) from 0.32 to 0.03, while the weighted F1 of length-of-stay prediction declines from 0.60 to 0.44. The independent-weight formulation recovers single-attribute, joint, and no-adversary configurations as special cases, and an explicit accuracy-fairness selection criterion identifies the preferred operating point.

### 🤖 AI 总结

**一句话总结**：Machine-learning models trained on electronic health records can inherit and amplify demographic disparities present in the data, raising concerns when such models inform clinical decisions. We presen...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Joint, Adversarial, Contrastive, Debiasing, Clinical, Diagnostic-Code, Text

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.47026v1) | [下载PDF](https://arxiv.org/pdf/2612.47026v1.pdf)

---

