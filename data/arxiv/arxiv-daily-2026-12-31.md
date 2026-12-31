# arXiv AI 论文日报 | 2026-12-31

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (12 篇)
- [cs.LG](#csLG) (9 篇)
- [cs.AI](#csAI) (3 篇)
- [cs.CL](#csCL) (6 篇)

---

## cs.AI

## [1. Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks](https://arxiv.org/abs/2612.49141v1)

**作者**：Jhojan Asdrubal Orozco Mompotes, Andres Felipe Muñoz Prado, Daniela Andrea Diaz Medina 等 4 位作者  
**分类**：cs.AI, cs.CV, cs.NI, eess.IV  
**发布时间**：2026-12-30

### 📄 论文摘要

Immersive 3D scene streaming over fifth-generation and beyond (5G/B5G) networks is expected to support demanding applications such as extended reality, holographic communication,and interactive volumetric visualization.Gaussian-based scene representations, including 3D Gaussian Splatting and its dynamic extensions, provide high visual quality and real-time rendering capabilities, but their deployment over mobile networks remains constrained by large data volumes, reconstruction complexity,and stringent delivery requirements.In this context, compression is essential not only to reduce storage and transmission overhead, but also to enable scalable immersive content delivery under bandwidth and concurrency constraints. This paper presents an end-to-end evaluation of compression-aware delivery strategies for Gaussian-based immersive scene streaming over a free5GC-based 5G/B5G user-plane platform. The evaluation considers application-layer HTTP delivery through the Data Network--UPF--gNB/RAN--UE path and compares compact model-level delivery with expanded sequence delivery, where dynamic scenes are reconstructed as multiple PLY files before transmission.This setup makes it possible to analyze how compression level, delivery format, user-plane forwarding, GTP tunneling, bandwidth availability, and concurrent access affect streaming performance.The results show that delivery format is a dominant factor in end-to-end behavior:compact model-level representations and compressed scene formats reduce transmission overhead, download time, and playback interruptions, whereas expanded reconstructed sequences remain less scalable even under high-bandwidth conditions.These findings demonstrate that efficient immersive scene streaming over 5G/B5G networks requires compression-aware delivery mechanisms that jointly account for representation size, content organization, and user-plane transmission behavior.

### 🤖 AI 总结

**一句话总结**：Immersive 3D scene streaming over fifth-generation and beyond (5G/B5G) networks is expected to support demanding applications such as extended reality, holographic communication,and interactive volume...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, Evaluating, Compression, Techniques, Gaussian, Splatting-based, Immersive, Scene

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49141v1) | [下载PDF](https://arxiv.org/pdf/2612.49141v1.pdf)

---

## [2. Generic Identification in Tree-Shaped Structural Causal Models: A Complete Graphical Criterion](https://arxiv.org/abs/2612.49087v1)

**作者**：Benito van der Zander  
**分类**：cs.AI, cs.DS  
**发布时间**：2026-12-30

### 📄 论文摘要

In a linear structural causal model, every directed edge carries a direct causal effect, and confounding is modeled by correlated error terms (bidirected edges). An effect is generically identifiable if, for almost all parameter values, it can be recovered from the covariances of the observed variables. For models whose directed edges form a tree, recent randomized polynomial-time algorithms decide whether an effect generically has one, two, or infinitely many solutions, i.e., values consistent with these covariances. However, they rely on polynomial identity testing and do not explain why an effect has one solution and not two. We give the first complete graphical criterion for the number of solutions of every effect in these models. It yields the first deterministic polynomial-time algorithm, which takes time O(n^2) for n variables and evaluates no polynomial. Instrumental variables determine some effects. For the others, each component of missing bidirected edges yields quadratic equations. A change of variables relative to one solution, which need not be known, turns them into linear equations for the other solutions. We count how many left-hand sides are linearly independent, allowing only constant coefficients: we split every node into copies, one for each way it sees its neighbors, and then subtract the number of bipartite components from the number of nodes. If this count is below the number of unknowns, the effects have infinitely many solutions. If both are equal, they have two, unless the original component is bipartite and splitting only one side gives a smaller count. In all other cases, they have one. For a single cycle of missing edges, the criterion is especially simple and explains six exceptional cases in path graphs found by enumeration. We also compute all solutions: a unique one is a rational function of the covariances, while two require a square root.

### 🤖 AI 总结

**一句话总结**：In a linear structural causal model, every directed edge carries a direct causal effect, and confounding is modeled by correlated error terms (bidirected edges). An effect is generically identifiable ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Generic, Identification, Tree-Shaped, Structural, Causal, Models, Complete, Graphical

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49087v1) | [下载PDF](https://arxiv.org/pdf/2612.49087v1.pdf)

---

## [3. Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On A Budget](https://arxiv.org/abs/2612.49041v1)

**作者**：Viet Vu, Lihua Lei, Zhenyu Zhao 等 5 位作者  
**分类**：cs.AI, cs.LG, stat.ME, stat.ML  
**发布时间**：2026-12-30

### 📄 论文摘要

Routing is important in LLM-as-a-judge research because it combines models with different comparative strengths in a cost-effective manner. In practice, performance of such routers is often measured using interpretable classification metrics such as precision, recall, and F1 score; however, existing methods typically optimize objectives in the form of average proxy quality that need not align with these deployment metrics. In this paper, we develop ReCal-Route, a budget-aware framework that directly optimizes the user-specified classification metric. In particular, we use a quasi-linear representation to formulate routing as a mixed-integer linear program with nuisance parameters. Furthermore, we introduce a post-call recalibration that uses the returned prediction to further improve decisions without additional model calls. For theoretical guarantees, we derive regret bounds in terms of probability and cutoff estimation error. We apply the method to a real-world safety violation detection problem at a tech company and find that ReCal-Route improves upon the competing methods in F1.

### 🤖 AI 总结

**一句话总结**：Routing is important in LLM-as-a-judge research because it combines models with different comparative strengths in a cost-effective manner. In practice, performance of such routers is often measured u...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Recalibrated, Routing, Judges, Optimizing, Classification, Metrics, Budget

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49041v1) | [下载PDF](https://arxiv.org/pdf/2612.49041v1.pdf)

---

## cs.CL

## [4. Cooked Data, Clean Report: Language Models Vouch for Fabricated Research Results](https://arxiv.org/abs/2612.49090v1)

**作者**：Zhen Yang  
**分类**：cs.CL, cs.DL  
**发布时间**：2026-12-30

### 📄 论文摘要

Language models are increasingly used to check scientific papers. When a model reports that it has checked a results table and found nothing wrong, how much is that worth? We test 14 current models on 240 fabricated and 120 genuine results tables. In each fabricated table we planted flaws of a known kind and kept everything else consistent. Models solve 70.8% of the items in which the numbers contradict each other. They solve 5.4% of those in which every number is possible but the table as a whole is too regular for independent experiments, for example because one column equals another plus a constant. The same items are missed by almost all models. A checklist that names each kind of flaw raises this score only to 25.4%, and it changes what models say when they miss one. When models accept a table in which one row or column was derived from others, they state in 78% of cases that no such relation exists, mostly without showing any comparison. They say the same about 83% of the genuine tables that they accept. A clean report from a language model therefore does not show that the data are real. We release the items, all model answers, and code that scores answers and verifies every label.

### 🤖 AI 总结

**一句话总结**：Language models are increasingly used to check scientific papers. When a model reports that it has checked a results table and found nothing wrong, how much is that worth? We test 14 current models on...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Cooked, Data, Clean, Report, Language, Models, Vouch, Fabricated

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49090v1) | [下载PDF](https://arxiv.org/pdf/2612.49090v1.pdf)

---

## [5. Concept Trajectories for Auditing Undesirable Behavior in Long-Form Generation](https://arxiv.org/abs/2612.49062v1)

**作者**：Xuemin Yu, Ankur Garg, A. B. Siddique 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-30

### 📄 论文摘要

Large language models (LLMs) can exhibit undesirable behaviors during long-form generation, yet it remains difficult to audit how behavior-associated signals unfold over the response. Most existing evaluations for undesirable behavior operate at the output level and provide limited evidence about when behavior-associated latent states appear and which internal concepts contribute to the behavior. We introduce CTA, a framework that provides audit evidence for long-form generation through concept trajectories. CTA maps word hidden states to a concept dictionary, scores local concept patterns, and converts each response into a latent behavior curve. High-score regions identify spans where behavior-associated concepts are sustained, and the concepts provide interpretable audit evidence. Across long-form safety and toxic compliance tasks, CTA discovers latent concepts, reveals distinct trajectory patterns, and provides more useful audit evidence than hidden-state probe baselines in six of seven settings.

### 🤖 AI 总结

**一句话总结**：Large language models (LLMs) can exhibit undesirable behaviors during long-form generation, yet it remains difficult to audit how behavior-associated signals unfold over the response. Most existing ev...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Concept, Trajectories, Auditing, Undesirable, Behavior, Long-Form, Generation, Large

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49062v1) | [下载PDF](https://arxiv.org/pdf/2612.49062v1.pdf)

---

## [6. How Many Answers Should We Retry: The Limits of Re-optimization after Conformal Calibration](https://arxiv.org/abs/2612.49050v1)

**作者**：Beining Xu, Qiang Ma, Jiahao Yuan 等 8 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-30

### 📄 论文摘要

Language model services can retry difficult requests with a larger model. Because a retry can spoil a correct answer, the service must decide how far to proceed down a ranked list. Operators often compare spending caps and prices before committing, yet a risk guarantee for each setting can fail after selection. Calibrating a single penalty for all settings protects this comparison but can discourage profitable retries. We introduce Select, a framework that separates conformal calibration from spending. We first calibrate a baseline policy, Surface, on exchangeable batches to control the probability that any recommendation fails to cover its cost or match a fallback that replaces only known errors. Since purchases share outcomes, we can propagate gain bounds to lengths the baseline never chooses. Select maximizes predicted net utility over certified lengths while preserving Surface's joint failure event. We characterize how retaining more calibration records changes the set of valid decisions and derive the exact range of gains on the extra calls. In paired replays of 12,937 prompts across nine datasets, Select raised mean net utility from 1.19 to 2.59 while increasing mean calls from 4.15 to 9.27 at the largest cap and a price of 0.20 correct answers per call. When we checked all caps and prices jointly, both policies offered a failing choice on exactly the same 5\% of batches.

### 🤖 AI 总结

**一句话总结**：Language model services can retry difficult requests with a larger model. Because a retry can spoil a correct answer, the service must decide how far to proceed down a ranked list. Operators often com...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, of, How, Many, Answers, Should, Retry, Limits

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49050v1) | [下载PDF](https://arxiv.org/pdf/2612.49050v1.pdf)

---

## [7. Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions](https://arxiv.org/abs/2612.49042v1)

**作者**：Zihan Chen, Di Zhu, Zixuan Li 等 4 位作者  
**分类**：cs.CL, cs.AI, cs.HC, cs.SE  
**发布时间**：2026-12-30

### 📄 论文摘要

AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent asking or confirming? We study the answers to 21,289 such questions that agents put to more than 3,000 people in two public logs, SWE-chat and Agent Arena. Developers working with coding agents take the agent's first option in 59% of the questions. They answer something else in 31% and leave 10% open. For general users, the three shares are 33%, 46% and 21%. We then give a sample of the same questions to LLM-based user simulators. People often leave the menu: they type their own answer or give none. Developers do so in 17% of the sampled questions and general users in 34%. Three Claude models acting as the user do so in at most 4%, even when told how often people do. This accounts for most of their surplus of first options. Once on the menu, Claude Opus 5.6 takes the first option about as often as people. The assistant bias of simulated users looks like siding with the agent, but it is mostly a user who never walks away. Asked for probabilities instead of an answer, Opus predicts which option a person will take better than fixed answer rates do. When an agent asks several questions at once, people mostly leave or keep the menu for all of them. A user simulator should therefore decide about the menu first, mostly once for all questions asked together, and only then choose options. The probabilities also rank an agent's interruptions by how likely a different answer is. Skipping the lowest-ranked quarter keeps 91% (developers) and 85% (general users) of those with a different answer. Evaluations with simulated users should report two baselines that need no model: the first-option rule and fixed answer rates.

### 🤖 AI 总结

**一句话总结**：AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, us...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：or, Asking, Confirming?, How, People, Simulated, Users, Answer

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49042v1) | [下载PDF](https://arxiv.org/pdf/2612.49042v1.pdf)

---

## [8. Locating is not repairing: A pre-registered test of targeted low-rank edits in small language models answering medical examination questions](https://arxiv.org/abs/2612.49036v1)

**作者**：Anthonio Oladimeji Gabriel, Dimeji Olawuyi, Oloruntoba Ajayi 等 4 位作者  
**分类**：cs.CL, cs.LG  
**发布时间**：2026-12-30

### 📄 论文摘要

Interpretability methods can identify the parts of a language model that a behaviour depends on, and parameter-efficient methods can change a model by training a small number of weights. Together they suggest a "locate, then repair" strategy: find the parts that a task needs, then edit only those. We tested whether this strategy outperforms the same edit placed at random. Using two small open base models, Qwen2.5-1.5B and SmolLM2-1.7B, and four-option questions from the MedQA medical licensing examination dataset, we pre-registered every hypothesis, decision rule and stopping rule before any edit was trained. Layers were located by mean-ablation and confirmed on held-out MedQA and MedMCQA questions. Reversible low-rank edits were then trained on the located weight matrix using 300 labelled questions and compared with identical edits at randomly chosen layers, against a measured noise floor of about two accuracy points. Localization did not find a concentrated set of layers: the three most important layers carried 42% of the ablation effect in Qwen2.5-1.5B and 27% in SmolLM2-1.7B. None of seven targeted edits, across two pre-registered rounds, passed the decision rule. Edits that trained raised accuracy on their own training questions from 0.43 to as much as 0.96 but left held-out accuracy within the noise. The best targeted edit gained 0.022 (95% interval -0.012 to 0.056), and in the second round a randomly placed three-layer edit gained more than the targeted one. All 22 edits were exactly reversible, and the locked test set was never used. In this setting, knowing where a task is computed did not show where to repair it, and small-data edits memorised rather than generalised wherever they were placed. Claims that localization guides model editing should be tested against random placement of the same edit and against a stated noise floor.

### 🤖 AI 总结

**一句话总结**：Interpretability methods can identify the parts of a language model that a behaviour depends on, and parameter-efficient methods can change a model by training a small number of weights. Together they...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Locating, not, repairing, pre-registered, test, targeted, low-rank

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49036v1) | [下载PDF](https://arxiv.org/pdf/2612.49036v1.pdf)

---

## [9. Reprise: Adapting Post-Trained Reasoning Language Models for Looping](https://arxiv.org/abs/2612.48999v1)

**作者**：Miles Williams, Rui Li, Young D. Kwon 等 4 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-30

### 📄 论文摘要

Looping offers a parameter-efficient approach for scaling language models. Through repeatedly applying a range of layers in latent space, the computational depth of the model can be expanded without increasing the model size. However, prior work primarily focuses on either training looped language models from scratch or adapting pre-trained base models. Training from scratch requires enormous computational resources, while adapting base models fails to meet the performance of post-trained models. Instead, we present Reprise, a novel approach to convert existing language models into looped models. To the best of our knowledge, this is the first approach to adapt existing post-trained reasoning language models into looped models that outperform them on challenging reasoning tasks. Reprise comprises (1) Loop Residual Injection, an architectural mechanism to enable looping within existing models, and (2) Initial-policy Distillation, a training method to adapt models via distillation on their own reasoning traces. Across a diverse suite of reasoning benchmarks, our approach improves average accuracy by 10.5 points over Qwen3-0.6B and 5.0 points over Qwen3-1.7B.

### 🤖 AI 总结

**一句话总结**：Looping offers a parameter-efficient approach for scaling language models. Through repeatedly applying a range of layers in latent space, the computational depth of the model can be expanded without i...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Reprise, Adapting, Post-Trained, Reasoning, Language, Models, Looping, offers

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.48999v1) | [下载PDF](https://arxiv.org/pdf/2612.48999v1.pdf)

---

## cs.CV

## [10. Weight-Space 3D Object Localization on Real-World NeRFs](https://arxiv.org/abs/2612.49149v1)

**作者**：Azeez Abdikarim, Simon Matern, Olaf Hellwich  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-30

### 📄 论文摘要

We extend weight-space learning to 3D object localization in real-world scenes. We focus on a triplane-based NeRF (Tri-MipRF) because it trains quickly, reconstructs scenes with high quality, and stores axis-aligned feature planes (mipmaps) that preserve spatial locality. Adapted image-based encoders can use these mipmaps to predict 3D bounding boxes directly from the weights of the implicit neural representation. To study this at scale, we fit 12,491 Tri-MipRF models to real-world Objectron scenes. Our best supervised weight-space reader encodes each feature plane with a separate ImageNet-initialized ResNet-50, concatenates the three embeddings with a class "query", and predicts the box with a single head. Across three seeds it reaches $0.301\pm0.002$ mean 3D IoU on 2,514 test scenes, with 60.2% of predictions above 0.25 IoU and 14.4% above 0.50. We compare this direct readout with two ways of using the fitted field itself. Render-and-detect runs MediaPipe, the image-based 3D detector released with Objectron, on 2 to 32 rendered views. On the 1,288 test scenes in the four supported categories, our reader takes 11.5 ms per scene. At four views, render-and-detect achieves higher mean 3D IoU (0.351 versus 0.301) but takes 450 ms, 39 times as long as reading the planes. At 32 views it takes about 3 s. At every view budget we test, our reader places more boxes above 0.25 IoU than render-and-detect, though fewer above 0.50. Query-and-detect instead samples the field's density on a dense grid and trains a PointNet to localize the object from those points. Our reader beats PointNet on every accuracy metric at a similar speed. The field's MLP weights also support localization, although adding an MLP reader to a shared plane encoder yields little change in mean IoU. These results quantify the tradeoff between fast localization from stored feature planes and tighter boxes from rendered views.

### 🤖 AI 总结

**一句话总结**：We extend weight-space learning to 3D object localization in real-world scenes. We focus on a triplane-based NeRF (Tri-MipRF) because it trains quickly, reconstructs scenes with high quality, and stor...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, We, Weight-Space, Object, Localization, Real-World, NeRFs, extend

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49149v1) | [下载PDF](https://arxiv.org/pdf/2612.49149v1.pdf)

---

## [11. Center Then Whiten: Benchmarking Frozen ViTs on Dense Matching](https://arxiv.org/abs/2612.49134v1)

**作者**：Luca Scharr, Pablo Acuaviva, Paolo Favaro  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

Finding the same point in two views of a scene is a natural test of a vision model. Yet cosine matching with frozen vision transformers can favor unrelated points simply because they occupy the same image location. Consider how DINOv2 and DINOv3 compare on two dense matching benchmarks, NAVI and SPair-71k. DINOv3 scores slightly higher on both if we extract its features before final normalization and lower if we extract them afterward. Subtracting each location's mean feature over unlabeled images removes both reversals. Even then, rescaling one feature axis can change a match. We prove that whitening the centered features preserves angles on the fitted span under any shared invertible linear change of coordinates, provided we refit on the same images. On ScanNet-1500, the two DINOv3 exports differ by $9.8$ percentage points with raw cosine. With \emph{Center Then Whiten}, the largest observed gap across three benchmarks and four calibration samples is $0.14$ points.

### 🤖 AI 总结

**一句话总结**：Finding the same point in two views of a scene is a natural test of a vision model. Yet cosine matching with frozen vision transformers can favor unrelated points simply because they occupy the same i...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Center, Then, Whiten, Benchmarking, Frozen, ViTs, Dense, Matching

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49134v1) | [下载PDF](https://arxiv.org/pdf/2612.49134v1.pdf)

---

## [12. Towards Generalizable and Explainable End-to-End Sensor Self-Calibration for Safer Vehicle Perception](https://arxiv.org/abs/2612.49116v1)

**作者**：Arya Rachman, Jürgen Seiler, André Kaup  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-30

### 📄 论文摘要

Vehicle perception sensors require accurate calibration for multi-modal sensor fusion. In practice, such sensors undergo end-of-line calibration. However, mechanical displacement, vibration, and temperature variations can affect their calibration during vehicle operation. Therefore, we consider continuous self-calibration under natural driving conditions. State-of-the-art methods often rely on deep learning, but the training domain can limit their generalization capability. Modeling the risk of such black-box algorithms in terms of a vehicle's operational design domain remains an open question. We propose CaLiCaNet-T, an end-to-end camera-LiDAR self-calibration network using Siamese Vision Transformers and cross-modal attention to jointly estimate intrinsic and extrinsic corrections. We make explainability a design objective alongside calibration accuracy by explicitly supervising camera-LiDAR patch correspondences. Over 12,469 validation windows (KITTI, Waymo, nuScenes), we obtain mean absolute errors of $0.169^\circ$ and 1.15 cm per axis and a mean LiDAR reprojection error of 20.99 px. For the focal lengths and principal point, the average error is 0.64%. Compared to dataset-specific networks trained on the same number of samples per dataset, the combined network reduces mean rotation error by 7.6% to 35.0% and mean translation error by 12.8% to 31.1%. Coherence refinement reduces yaw error from $0.472^\circ$ to $0.228^\circ$ on six Waymo segments with unseen sensor rigs. On PandaSet, zero-shot calibration achieves sub-degree rotation accuracy ($0.886^\circ$). After ten epochs of fine-tuning, we obtain $0.088^\circ$ and 1.49 cm per axis. For extrinsic-only calibration, we obtain lower reprojection errors than BEVCalib on KITTI and nuScenes. Finally, post-hoc attribution shows which camera-LiDAR regions contribute to individual calibration predictions.

### 🤖 AI 总结

**一句话总结**：Vehicle perception sensors require accurate calibration for multi-modal sensor fusion. In practice, such sensors undergo end-of-line calibration. However, mechanical displacement, vibration, and tempe...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Towards, Generalizable, Explainable, End-to-End, Sensor, Self-Calibration, Safer, Vehicle

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49116v1) | [下载PDF](https://arxiv.org/pdf/2612.49116v1.pdf)

---

## [13. RestoreJev: Learning Agentic Image Restoration with System One Decisions](https://arxiv.org/abs/2612.49100v1)

**作者**：Song Fei, Tian Ye, Sicheng Yang 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

Real-world photographs often exhibit interacting degradations, making restoration quality sensitive to the order of operations. For many restoration agents, planning with language or vision-language models and testing candidate tools introduce substantial inference latency. We introduce RestoreJev, which reformulates agentic image restoration as sequential decision making under Jev's System One paradigm. Given the current image and goal, RestoreJev predicts a probability distribution over 23 tools spanning eight degradation types and the option to stop in one forward pass. A tool's contribution to the final image depends on subsequent operations and the restoration goal. We therefore derive goal-conditioned supervision from offline trajectories evaluated for fidelity, perceptual quality, and a balance of both. At each state, we value each tool by the highest-scoring trajectory that applies it next. The resulting targets favor stopping when further gains are marginal. Across all three MiO100 degradation groups, RestoreJev achieves the lowest LPIPS in balanced mode and the highest scores on all three no-reference metrics in perceptual mode among all compared methods. With models preloaded, balanced RestoreJev delivers end-to-end speedups of about 60x over 4KAgent and 15x over AgenticIR. Project page: https://w2genai-lab.github.io/RestoreJev/

### 🤖 AI 总结

**一句话总结**：Real-world photographs often exhibit interacting degradations, making restoration quality sensitive to the order of operations. For many restoration agents, planning with language or vision-language m...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RestoreJev, Learning, Agentic, Image, Restoration, System, One, Decisions

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49100v1) | [下载PDF](https://arxiv.org/pdf/2612.49100v1.pdf)

---

## [14. A Unified 3D Generation Model for the Agent Era](https://arxiv.org/abs/2612.49085v1)

**作者**：Jianfeng Xiang, Sicheng Xu, Ruicheng Wang 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

In the agent era, 3D creation is increasingly shifting from single-pass synthesis toward closed-loop workflows that flexibly compose generation, inspection, and modification. Existing 3D generative systems, however, typically rely on specialized models trained for individual stages of a predefined workflow. We introduce TRELLIS.3, a unified 3D generative foundation model that decouples model training from workflow design. We formulate diverse 3D operations as conditional geometry generation within a designated spatial domain, guided by semantic references, 3D spatial cues, and clean geometric context. By varying the domain, resolution, and conditions, an agent can use the same model to generate coarse shapes, refine surface details, complete missing regions, edit local geometry, extend scenes, or synthesize individual parts from references. To realize this formulation, we develop a VAE-free, local-global 3D Diffusion Transformer that performs flow matching directly on an explicit surface-displacement field, supporting open and non-manifold topologies while preserving untouched regions without re-encoding drift. Despite being designed to support a wide range of 3D operations, TRELLIS.3 achieves state-of-the-art image-to-3D generation quality. Beyond standalone generation, agents can compose its capabilities at inference time, independently or in collaboration with human creators, to enable diverse workflows, including ultra-high-resolution asset generation, large-scale scene generation, reference-guided part decomposition, multi-turn editing, and generative 3D reconstruction. By unifying diverse geometric operations within a single model, TRELLIS.3 opens new possibilities for flexible, agent-driven 3D content creation.

### 🤖 AI 总结

**一句话总结**：In the agent era, 3D creation is increasingly shifting from single-pass synthesis toward closed-loop workflows that flexibly compose generation, inspection, and modification. Existing 3D generative sy...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, Agent, Unified, Generation, Model, Era, creation, increasingly

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49085v1) | [下载PDF](https://arxiv.org/pdf/2612.49085v1.pdf)

---

## [15. Video-as-Code: Compressing Videos into Executable Scene Programs](https://arxiv.org/abs/2612.49045v1)

**作者**：Yiyan Wang, Ziyue Zeng, Runwu Shi 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

Computer graphics can render an entire video from a compact description of a moving scene. Recent advances in large language models (LLMs) enable coding agents to interpret visual scenes and generate code to recreate them. What if we used code to compress video? We present Video-as-Code (VaC), in which a coding agent first writes a program to reconstruct the scene in 3D and then compresses the program and its data under a given bit budget. We introduce a two-level optimization framework in which the agent revises the program structure and allocates bits, while gradients refine continuous scene parameters. To encode fine visual details efficiently, our differentiable shading module combines compact neural textures with a neural shader shared across the entire video. On UVG and HEVC-B at 0.010-0.015 bits per pixel, VaC achieves the lowest average LPIPS, DISTS, and FID among the evaluated methods, while surpassing GLC-Video, GVC-RT, and YODA by 3.48-4.14 dB in PSNR.

### 🤖 AI 总结

**一句话总结**：Computer graphics can render an entire video from a compact description of a moving scene. Recent advances in large language models (LLMs) enable coding agents to interpret visual scenes and generate ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Video-as-Code, Compressing, Videos, Executable, Scene, Programs, Computer, graphics

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49045v1) | [下载PDF](https://arxiv.org/pdf/2612.49045v1.pdf)

---

## [16. Judge the Image, Not the Words: Label-Free Self-Distillation against Text Bias in VLM Quality Judges](https://arxiv.org/abs/2612.49023v1)

**作者**：Zhuangzi Li, Shilv Cai, Haihong Xiao 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

Vision-language models increasingly judge image quality, yet the image rarely comes alone: prompts, captions and text inside the picture come with it. We show that this text largely decides the score. On five open judges, one line of negative description lowers the score of the same image by 1.3 to 2.0 points on a 1-5 scale, a caption printed into the picture works just as well, and a quality description that a person wrote for another image lowers agreement with human opinion by 0.25 to 0.47 SRCC. Yet the judges see the defects the text denies: they answer yes/no questions about them correctly 89-100% of the time, and then follow the text. Training the judge to ignore the text removes the bias but makes it deaf: it can no longer tell whether a claim is true. We propose consistency self-distillation (CSD), in which the judge's own text-free perception serves both as the score target and as the label for verifying the text, so no human labels are needed; for text rendered into the image, its teacher works in pixel space. On two judges, the method removes clear bias on a benchmark of real human text while preserving verification and still using the prompt when judging alignment, consistently across three training seeds, and it lowers no-text SRCC on five public IQA sets by at most 0.01; a third judge from another family loses most of the bias but verifies less reliably. Used as a reward, it narrows but does not close the text channel.

### 🤖 AI 总结

**一句话总结**：Vision-language models increasingly judge image quality, yet the image rarely comes alone: prompts, captions and text inside the picture come with it. We show that this text largely decides the score....

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Judge, Image, Not, Words, Label-Free, Self-Distillation, against, Text

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49023v1) | [下载PDF](https://arxiv.org/pdf/2612.49023v1.pdf)

---

## [17. StreamSearch:What to Search and When to Answer in Streaming Video](https://arxiv.org/abs/2612.49018v1)

**作者**：Fang Liu, Huankang Guan, Peiwen Sun 等 14 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

From mobile camera assistance to wearable companions, users interacting over live audiovisual streams often ask about in-stream entities while seeking open-world facts absent from the video itself. Because the visual or spoken cue identifying the target may lie in past history, appear at query time, or emerge only in future frames, an assistant must jointly decide what to search and when to answer. Yet existing streaming systems and benchmarks assume answers are contained in the video, while video search benchmarks operate offline on complete videos without online timing constraints. We present StreamSearch, spanning 821 open-ended questions across Backward, Instant, and Future regimes over 495 videos, built via a four-stage QA generation and tool-replay verification pipeline and evaluated in a causal stream-inspection and web-search environment under strict response windows. Across 12 general-purpose and streaming-specialized MLLMs (21 Direct Answer and Zero-shot Agentic runs), enabling tools and their instructions improves models by 15.56 Overall points on average across nine paired comparisons, yet the strongest system reaches only 60.63/100, exposing family-asymmetric gains under tool-enabled prompting and a persistent decoupling between online response timing and grounded multi-step retrieval. Code and data will be released at https://fawnliu.github.io/project/streamsearch.

### 🤖 AI 总结

**一句话总结**：From mobile camera assistance to wearable companions, users interacting over live audiovisual streams often ask about in-stream entities while seeking open-world facts absent from the video itself. Be...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：StreamSearch, What, Search, When, Answer, Streaming, Video, mobile

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49018v1) | [下载PDF](https://arxiv.org/pdf/2612.49018v1.pdf)

---

## [18. The Plankton Imaging Format (PIF): A Common Format, Library and Toolkit for Harmonizing Image Data across Instruments and Deployments](https://arxiv.org/abs/2612.49013v1)

**作者**：Ankita Vaswani, Christina Hübers, Simon-Martin Schröder 等 14 位作者  
**分类**：cs.CV, cs.DB  
**发布时间**：2026-12-30

### 📄 论文摘要

To investigate plankton and particle dynamics in terms of species diversity, ecosystem health, and carbon fluxes, a variety of in situ imaging systems and benchtop instruments have been developed and deployed worldwide, with billions of images generated to date. However, each device generates data with its own format and metadata information, hindering integrative global mapping and monitoring efforts. To overcome this bottleneck, we propose the Plankton Imaging Format, PIF. PIF comprises a metadata schema that meets the demands of marine and freshwater biodiversity- and biogeochemistry analyses, along with a physical file format that allows scalable processing on high performance computing systems. To facilitate the adoption of PIF, we ship it with a thoroughly documented, comprehensive harmonization library, piflib. We invite the community to engage and jointly develop it further towards broad consensus and streamlined integrative analyses, including comprehensive global mapping and monitoring.

### 🤖 AI 总结

**一句话总结**：To investigate plankton and particle dynamics in terms of species diversity, ecosystem health, and carbon fluxes, a variety of in situ imaging systems and benchtop instruments have been developed and ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Plankton, Imaging, Format, PIF, Common, Library, Toolkit, Harmonizing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49013v1) | [下载PDF](https://arxiv.org/pdf/2612.49013v1.pdf)

---

## [19. Typed Streaming Decisions for Proactive Video Interaction](https://arxiv.org/abs/2612.49003v1)

**作者**：Yifei Li, Pengyiang Liu, Dingyu Yao 等 17 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

Proactive requests such as "tell me at every new cup lift" ask a streaming video assistant to decide when to respond. Polling an offline video model re-encodes the video for every request at every check. Speak-or-wait triggers couple event recognition with reporting decisions, so requests with different reporting rules cannot share recognition results and require separate inference. We observe that such requests can be served by closed questions with explicit rules over their evolving answers: "Is a cup being lifted?" supports reporting the first lift, every lift, or a count. We introduce StreamDecision, a family of streaming decision models. Given the video so far and a closed question, StreamDecision returns in one forward pass a probability for each candidate answer, such as lifted or resting; we call this distribution a typed decision. Trained on StreamD-340K, which asks each question at many cutoffs along a stream, the models follow how answers change as events begin, recur, and end. Each frame is encoded once into a shared cache that concurrent questions read without modification. StreamD-Harness compiles each request into questions and rules, and StreamD-Bench evaluates atomic streaming decisions. With a 27B planner, StreamD-Harness scores 56.8 on InteractionBench and leads every evaluated proactive model there and on IPIBench; with the planner, workload, and GPU budget fixed, it outperforms polling the same planner by 5.9 points. With a 2B decision model and an 8B planner, it still exceeds every evaluated proactive model on InteractionBench by 8.5 points. Models, data, and code will be released.

### 🤖 AI 总结

**一句话总结**：Proactive requests such as "tell me at every new cup lift" ask a streaming video assistant to decide when to respond. Polling an offline video model re-encodes the video for every request at every che...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Typed, Streaming, Decisions, Proactive, Video, Interaction, requests, such

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49003v1) | [下载PDF](https://arxiv.org/pdf/2612.49003v1.pdf)

---

## [20. Omni Agents' Last Exam](https://arxiv.org/abs/2612.48994v1)

**作者**：Jiahao Wang, Yize Zhang, Yukai Huang 等 19 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visual workflows remains largely unexplored. Existing benchmarks focus mainly on audio-visual question answering, software tasks without joint audio-visual necessity, or isolated media edits, failing to capture the interdependent decisions and production standards required in practice. To bridge this gap, we introduce Omni Agents' Last Exam (OmniALE), a benchmark of 88 long-horizon professional audio-visual tasks across 8 domains, where both sound and vision are essential to delivering production-ready artifacts. All agents operate in a unified GPU environment with professional media software and 24 local specialist models. Host-side verifiers grade deliverables via integrity checks, project re-rendering, deterministic metrics, and multimodal judging. Across three rounds of 17 frontier model-harness configurations, top-ranked Claude Opus 5.6 averages only 62.34/100; 70.5% of zero scores stem from missing deliverables or failed verification gates, while perception and understanding remain the leading error source.

### 🤖 AI 总结

**一句话总结**：While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visu...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Omni, Agents', Last, Exam, While, multimodal, foundation, models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.48994v1) | [下载PDF](https://arxiv.org/pdf/2612.48994v1.pdf)

---

## [21. Uncertainty-Guided Geo-Evidence Agentic Reranking for Ground-to-Satellite Geo-Localization with Limited Field of View](https://arxiv.org/abs/2612.48975v1)

**作者**：Hongyang Zhang, Hongrui Yin, Maonan Wang 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-30

### 📄 论文摘要

Limited field-of-view (FoV) cross-view geo-localization (CVGL) matches partial ground-view observations with satellite imagery. Existing representation learning methods may lose robustness as FoV decreases. The ground-truth match often remains among the top k candidates, but distinguishing it from visually similar distractors under incomplete evidence remains challenging. We propose Geo-Evidence Agentic Reranking (GEAR), a training-free framework combining visual retrieval with agentic reranking. GEAR integrates visual perception and geo-contextual evidence from VLMs into a unified belief and quantifies epistemic uncertainty from insufficient or conflicting evidence and aleatoric uncertainty from ranking ambiguity. These signals determine routing: Easy-Stable queries are reranked via belief decision, while High-Uncertainty cases are processed by evidence-guided agentic reranking, which verifies challengers and makes self-reflective decisions, refining results only with stronger support. Experiments on University-1652, CVUSA, and CVACT demonstrate that GEAR achieves superior performance and consistent gains under diverse FoV settings, offering a new research perspective for robust limited-FoV CVGL.

### 🤖 AI 总结

**一句话总结**：Limited field-of-view (FoV) cross-view geo-localization (CVGL) matches partial ground-view observations with satellite imagery. Existing representation learning methods may lose robustness as FoV decr...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Uncertainty-Guided, Geo-Evidence, Agentic, Reranking, Ground-to-Satellite, Geo-Localization, Limited, Field

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.48975v1) | [下载PDF](https://arxiv.org/pdf/2612.48975v1.pdf)

---

## cs.LG

## [22. Steering and certified editing with nearest prototypes](https://arxiv.org/abs/2612.49148v1)

**作者**：Akshay Balsubramani  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-30

### 📄 论文摘要

Editing a fact in a language model, or steering its hidden states, can disturb answers that should stay the same. We limit this with a few stored points in the model's representation space, called prototypes. To edit a fact, we store points for its subject and a vector that brings out the new answer. A vector is added only where a text's representation comes close to a stored point, and it is the vector of the nearest one. Each point's radius is half its distance to the closest reference text whose predictions must not change, so no radius is trained or tuned. One run of the unedited model shows which prompts are reached by an edit. All others are certified: up to rounding, their predictions stay the same, so only the reached ones need a new test. After $2{,}000$ CounterFact edits, Llama-3-8B-Instruct prefers the new answer to the old one on $96\%$ of rephrased questions, and its score on questions about related subjects falls by two percentage points. Only two of the published editors we compare match both scores, and they change the model's weights. The edits also work in three mixture-of-experts models. To steer a model that sorts texts into classes, we push its hidden states, so that chosen texts get a new label while the others keep theirs. Here the prototypes are the average hidden states of the classes, and a text's distances to them predict the strongest push that leaves its label unchanged. In two 7B models, with $95\%$ of these labels kept on average, this prediction and the model's confidence together allow more of the harmless pushes than the confidence alone.

### 🤖 AI 总结

**一句话总结**：Editing a fact in a language model, or steering its hidden states, can disturb answers that should stay the same. We limit this with a few stored points in the model's representation space, called pro...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Steering, certified, editing, nearest, prototypes, fact, language, model

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49148v1) | [下载PDF](https://arxiv.org/pdf/2612.49148v1.pdf)

---

## [23. FocusBranch 2: Fast Few-Pixel Robustness Verification on GPUs](https://arxiv.org/abs/2612.49125v1)

**作者**：Renwei Deng, Yang He, Linyi Li  
**分类**：cs.LG, cs.LO, cs.SE  
**发布时间**：2026-12-30

### 📄 论文摘要

Changing a few pixels can be enough to flip an image classifier's prediction. Proving that no such perturbation exists is a combinatorial problem: even for five pixels, an MNIST image has over $10^{12}$ sets of pixels to rule out. FocusBranch tackles this problem by branch-and-bound over nodes, i.e., sets of perturbed images, and verifies more instances than earlier tools. However, its evaluation took hundreds of GPU-hours and still left 12% of the instances unresolved. We present FocusBranch 2, a re-engineered implementation that accelerates every stage of the verification process. (1) For searching nodes, it vectorizes the generator of covering blocks on the GPUs, and uses an Apriori join for building the next level of concrete nodes, which reduces the complexity from quadratic to almost linear. (2) For bounding nodes, it uses two fused kernels that read the coefficients of affine bounds only once, one for $\ell_0$ concretization and one for ReLU back-substitution. It also adopts existing techniques, namely sparse back-substitution, pruning of stable neurons, and interval bounds. (3) For solving the remaining hard nodes, it splits their input boxes, which considerably reduces the reliance on a mixed-integer programming solver. On the same benchmark and GPU type, FocusBranch 2 verifies all instances that FocusBranch does, 8.2x faster in total running time. Among the 389 instances left unresolved by FocusBranch, FocusBranch 2 verifies 218 and refutes 29.

### 🤖 AI 总结

**一句话总结**：Changing a few pixels can be enough to flip an image classifier's prediction. Proving that no such perturbation exists is a combinatorial problem: even for five pixels, an MNIST image has over $10^{12...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：FocusBranch, Fast, Few-Pixel, Robustness, Verification, GPUs, Changing, few

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49125v1) | [下载PDF](https://arxiv.org/pdf/2612.49125v1.pdf)

---

## [24. Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models](https://arxiv.org/abs/2612.49111v1)

**作者**：Tongyao Zhu, Wai Hong Teh, Timothy Baldwin 等 4 位作者  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-30

### 📄 论文摘要

Looped language models scale test-time computation by repeatedly applying a block of transformer layers. Despite weight sharing across loops, we find that a model can recall seemingly forgotten facts by running for fewer or more loops. On TOFU, negative preference optimization (NPO) induces forgetting at whichever loop we supervise in Ouro-2.6B, but not at all four loops. Even when we inject and unlearn facts only at loop 4, some remain accessible at loop 1. We observe uneven forgetting across loops with four different unlearning objectives and in four of the five model families we study. This phenomenon also extends to knowledge acquired during pretraining. Our controlled experiments show that weight sharing facilitates cross-loop transfer. However, on Ouro, forgetting at the final loop builds up over successive applications of the updated block. We propose LoopNPO, which averages NPO losses at selected loops. On Ouro-2.6B, LoopNPO achieves consistent forgetting across all four loops and outperforms last-loop NPO on the TOFU retain set. On Huginn, supervising only loops 1, 2, 4 and 8 induces forgetting across all 64 loops, saving 62% in GPU time compared to NPO at loop 32. We therefore suggest supervising a few early loops and one deeper loop during unlearning, and evaluating forgetting at every loop users can query.

### 🤖 AI 总结

**一句话总结**：Looped language models scale test-time computation by repeatedly applying a block of transformer layers. Despite weight sharing across loops, we find that a model can recall seemingly forgotten facts ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Shared, Weights, Uneven, Forgetting, Unlearning, Looped, Language, Models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49111v1) | [下载PDF](https://arxiv.org/pdf/2612.49111v1.pdf)

---

## [25. Multiscale Label Manifolds for Label Distribution Learning](https://arxiv.org/abs/2612.49103v1)

**作者**：Chuyi Dai, Suping Xu, Minglei Yuan 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-30

### 📄 论文摘要

Label correlations are widely exploited in label distribution learning (LDL), yet the relationship between two labels can shift or even invert between broad sample groups and finer subgroups. Standard label manifolds fitted to raw label distributions cannot separate these patterns because larger between-group variations dominate within-group deviations. We propose Coarse-to-Fine Multiscale Label Distribution Manifolds (CFM-LDM). Using a granular-ball hierarchy, CFM-LDM decomposes observed label distributions into orthogonal scale components, from coarse group means to progressively finer deviations, and estimates a distinct label manifold at each scale. Applying these manifolds directly to nested group-mean or full predictions introduces cross-scale overlap. Because each finer group mean still contains all coarser components, finer-scale manifolds impose redundant penalties on those components even under opposing label relationships. CFM-LDM eliminates this overlap through scale-matched manifold regularization, decomposing the predictions along the same hierarchy so that each manifold regularizes only the prediction component at its own scale. Under nested cross-validation on 16 benchmark datasets, CFM-LDM achieves the best mean rank among 11 methods across all six evaluation metrics. Ablation studies confirm consistent improvements from both scale-specific manifolds and scale matching, most notably on benchmarks with deeper granular hierarchies.

### 🤖 AI 总结

**一句话总结**：Label correlations are widely exploited in label distribution learning (LDL), yet the relationship between two labels can shift or even invert between broad sample groups and finer subgroups. Standard...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Multiscale, Label, Manifolds, Distribution, Learning, correlations, widely, exploited

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49103v1) | [下载PDF](https://arxiv.org/pdf/2612.49103v1.pdf)

---

## [26. Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation](https://arxiv.org/abs/2612.49083v1)

**作者**：Anikait Singh, Chelsea Finn, Aviral Kumar 等 4 位作者  
**分类**：cs.LG, cs.AI, cs.CL, cs.MA  
**发布时间**：2026-12-30

### 📄 论文摘要

Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available. Reinforcement learning (RL) and inference-time search have driven major gains in verifiable domains such as math and coding, but these gains rely on a verification-generation (VG) gap: checking a solution is easier than producing one. In open-ended tasks, however, this gap cannot be assumed, because a verifier must first infer what constitutes success. This raises a central question: can an agent construct or widen such a gap at deployment time from a small amount of environment interaction and use this gap to aid policy adaptation? We formulate this as a reward discovery setting and propose a framework, Meta-Rubrics, which infers a reward function, represented as a natural-language rubric, which can accurately assign credit to guide policy behavior at deployment time. In this framework, a rubric generator infers task-specific evaluation criteria, and an LLM judge applies these criteria to produce scalar scores and criterion-level feedback for candidate trajectories. The generator and judge are jointly optimized with RL over branched rollouts so that induced scores recover oracle reward orderings on held-out trajectories. At deployment time, this inferred reward can rank candidate responses or supply a signal for lightweight policy optimization with RL. We evaluate Meta-Rubrics on user simulation in Human-LM and curating data for a language model for an unseen task with a fixed fine-tuning budget. In both settings, Meta-Rubrics outperforms the highest non-oracle adaptation approaches such as in-context learning, evolutionary search, and rubric-based fine-tuning baselines.

### 🤖 AI 总结

**一句话总结**：Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available. Reinforcement learning (RL...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：at, Meta-Rubrics, Learning, Discover, Rubrics, Deployment, Efficient, Task

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49083v1) | [下载PDF](https://arxiv.org/pdf/2612.49083v1.pdf)

---

## [27. AGAM: Alignment-Gated Momentum For Deep Learning Optimization](https://arxiv.org/abs/2612.49043v1)

**作者**：Omar AlSuwaidi, Mohamed AlHajri, Yusra Abdulrahman  
**分类**：cs.LG, math.OC, stat.ML  
**发布时间**：2026-12-30

### 📄 论文摘要

Momentum-based optimizers underpin modern deep learning training, relying on accumulated past gradients to provide a reliable descent direction. In practice, however, changing local loss geometry and mini-batch noise routinely violate this assumption, causing an optimizer's proposed update direction to become misaligned with the current gradient. We introduce AGAM, a state-preserving, drop-in gating mechanism for momentum-based optimizers, implemented as a two-line modification with minimal computational overhead and no additional hyperparameters. AGAM transiently attenuates the contribution of historical momentum via a tensor-wise, alignment-adaptive gating coefficient. We instantiate AGAM with SGDM, AdamW, and Lion, characterize their exact relationship to quasihyperbolic optimization, and establish a sharp descent certificate for AGAM-SGD. Empirical evaluations across ResNet image classification, MAE ViT pre-training, and LLM fine tuning demonstrate that AGAM-augmented optimizers consistently outperform both their base optimizers and alignment-aware baselines.

### 🤖 AI 总结

**一句话总结**：Momentum-based optimizers underpin modern deep learning training, relying on accumulated past gradients to provide a reliable descent direction. In practice, however, changing local loss geometry and ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：AGAM, Alignment-Gated, Momentum, Deep, Learning, Optimization, Momentum-based, optimizers

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49043v1) | [下载PDF](https://arxiv.org/pdf/2612.49043v1.pdf)

---

## [28. Depth Bounds for 1-Lipschitz Neural Networks](https://arxiv.org/abs/2612.49038v1)

**作者**：Yanliang Huang  
**分类**：cs.LG  
**发布时间**：2026-12-30

### 📄 论文摘要

Neural networks with spectral-norm-constrained weights provide certified radii. Under this constraint, ReLU networks and MaxMin networks are universal approximators of $1$-Lipschitz functions, but their minimum depth for a given error has not been determined. We prove that, if the decision boundary of a binary classifier satisfies a mild assumption and is not a hyperplane, networks with elementwise monotone activation functions that predict the same classes require a depth of $Ω(1/\varepsilon)$, regardless of their width, to provide at every input in a sufficiently large ball a certified radius, given by the magnitude of the output, that differs from the largest one by at most $\varepsilon$. For two parallel hyperplanes, we determine the exact minimum depth for these activation functions, which is attained by ReLU. In contrast, MaxMin, the N-activation, and ReLU in residual blocks or sandwich layers require only a fixed depth or a depth that grows logarithmically in $1/\varepsilon$ for two or three parallel hyperplanes on a given ball. If the decision boundary is curved or has a corner, they also require a depth of $Ω(\log(1/\varepsilon))$. For a sphere, both lower bounds are attained up to constant factors.

### 🤖 AI 总结

**一句话总结**：Neural networks with spectral-norm-constrained weights provide certified radii. Under this constraint, ReLU networks and MaxMin networks are universal approximators of $1$-Lipschitz functions, but the...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Depth, Bounds, 1-Lipschitz, Neural, Networks, weights, provide, certified

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49038v1) | [下载PDF](https://arxiv.org/pdf/2612.49038v1.pdf)

---

## [29. Anisotropic Gaussian Follow-the-Perturbed-Leader for Structured Online Learning](https://arxiv.org/abs/2612.49037v1)

**作者**：Jeffrey Negrea, Alexander Terenin, Gabriele Farina  
**分类**：cs.LG, cs.GT, stat.ML  
**发布时间**：2026-12-30

### 📄 论文摘要

In online learning with a finite set of actions in $\mathbb{R}^d$ and linear rewards, follow-the-perturbed-leader (FTPL) is oracle-efficient, requiring a single linear optimisation per round, but its regret is well understood mainly when the perturbations are independent across coordinates. We present a regret bound for Gaussian FTPL with an arbitrary covariance, in terms of a novel measure of the mutual compatibility of the covariance and the action and reward sets. Using our bound, we show that for maximum matchings of the complete graph on $2m+1$ vertices with rewards determined predominantly by vertex values, anisotropic FTPL achieves the minimax regret rate $Θ(\sqrt{T\log m})$, while IID Gaussian FTPL with any predetermined sequence of variances has worst-case regret $Ω(\sqrt{T m \sqrt{ \log m}})$. For IID Gaussian perturbations, our bound recovers the best known FTPL rates for structured online learning with general action sets and, because it accounts for how well separated the actions are, gives sharper rates in some cases. In particular, for binary action sets in which every action has the same number of ones and any rewards taking values in $[0,1]$ on every action, IID Gaussian FTPL achieves minimax rates up to log factors when the actions are sufficiently separated, including for random action sets of moderate size, and for any such action set after a suitable (though non-constructive) change of representation.

### 🤖 AI 总结

**一句话总结**：In online learning with a finite set of actions in $\mathbb{R}^d$ and linear rewards, follow-the-perturbed-leader (FTPL) is oracle-efficient, requiring a single linear optimisation per round, but its ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Anisotropic, Gaussian, Structured, Online, Learning, finite, set

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49037v1) | [下载PDF](https://arxiv.org/pdf/2612.49037v1.pdf)

---

## [30. Causality-Inspired Learning for Synthetic Lethality Prediction in Human Cancers via Functional Perturbation Responses](https://arxiv.org/abs/2612.49010v1)

**作者**：Xuexin Chen, Ruichu Cai, Jie Zheng 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-30

### 📄 论文摘要

Synthetic lethality (SL) is a promising strategy for targeted cancer therapy, but experimental screening is costly and SL annotations remain incomplete, making it difficult for existing prediction methods to distinguish hidden SL pairs from non-SL ones. We adopt a causal perspective to derive a valid and distribution-free Boole--Fréchet (BF) lower bound on the SL probability of a gene pair from single- and double-gene perturbation responses, thereby helping distinguish some hidden SL pairs from genuine non-SL pairs. However, this conservative bound can be zero or nearly zero even for true SL pairs, limiting its ability to distinguish them from non-SL pairs. We therefore propose CRP4SL (Causality-inspired Refinement and Propagation for Synthetic Lethality). CRP4SL first refines BF-based scores by combining response supervision, a dual-threshold margin loss, and a regularization term. The margin loss encourages positive scores for known SL pairs and penalizes high scores for sampled unlabeled pairs to limit their influence during propagation. Motivated by the fact that genes sharing SL partners tend to belong to the same compensatory pathway, CRP4SL then propagates the refined scores over the two-hop known SL network to further distinguish hidden SL pairs from non-SL pairs that lack such compensatory relationships. Experiments on human cancer datasets show that CRP4SL outperforms 19 baselines in ranking performance. A case study further shows that propagating the refined scores improves the ranks of experimentally supported but unannotated SL candidates. The source code and preprocessed data are available at https://github.com/DMIRLAB-Group/CRP4SL

### 🤖 AI 总结

**一句话总结**：Synthetic lethality (SL) is a promising strategy for targeted cancer therapy, but experimental screening is costly and SL annotations remain incomplete, making it difficult for existing prediction met...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Causality-Inspired, Learning, Synthetic, Lethality, Prediction, Human, Cancers, via

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.49010v1) | [下载PDF](https://arxiv.org/pdf/2612.49010v1.pdf)

---

