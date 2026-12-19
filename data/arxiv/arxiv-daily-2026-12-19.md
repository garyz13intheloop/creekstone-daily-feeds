# arXiv AI 论文日报 | 2026-12-19

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CL](#csCL) (5 篇)
- [cs.CV](#csCV) (15 篇)
- [cs.AI](#csAI) (5 篇)
- [cs.LG](#csLG) (5 篇)

---

## cs.AI

## [1. FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](https://arxiv.org/abs/2612.29424v1)

**作者**：Qingle Liu, Chunyu Liu, Wenyi Li 等 23 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-17

### 📄 论文摘要

Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday post-production on short-to-long audiovisual footage alongside frontier Code2Video and programmatic creation, with editable project delivery and an analyzable evaluation protocol. Tasks are organized into three tiers of ground-truth determinacy: Deterministic tasks graded programmatically against exact targets (L1), Reference-Guided tasks combining reference checks with independent defect deduction (L2), and Open-Ended tasks evaluated through evidence-grounded rubrics calibrated to human judgment (L3). Across 13 evaluated agents, no system reaches 60/100 overall. Manus 2.0 ranks first overall, followed closely by GPT-6.3-astra and Gemini 4 Neon in the leading tier, with clear specialization across creative narrative editing (Manus 2.0), exact restoration and Code2Video synthesis (GPT-6.3-astra), and balanced cross-tier execution (Gemini 4 Neon). Across the vast majority of evaluated agents, programmatic video creation consistently outpaces real-footage post-production and long-horizon cutting, revealing fine-grained spatiotemporal precision and sustained narrative control as the decisive bottlenecks ahead.

### 🤖 AI 总结

**一句话总结**：Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, ho...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, FrontierCutBench, Benchmarking, Professional, Video, Editing, Creation, Real-world

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29424v1) | [下载PDF](https://arxiv.org/pdf/2612.29424v1.pdf)

---

## [2. Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion](https://arxiv.org/abs/2612.29405v1)

**作者**：Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz  
**分类**：cs.AI, cs.DS, cs.LG, stat.ML  
**发布时间**：2026-12-17

### 📄 论文摘要

Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not necessary, graphical conditions for the validity of the front-door formula. Recently, Wu and Robeva proposed a generalized front-door criterion that admits strictly more front-door adjustment sets. We study its algorithmic aspects and reduce it to d-separation statements.   This yields linear-time algorithms for testing a given set, for finding an adjustment set, and for finding a minimal adjustment set, all under constraints $\bI \subseteq \bZ \subseteq \bR$, an $O(n(n+m))$ algorithm for finding an adjustment set of minimum size, and algorithms enumerating all adjustment sets and all minimal adjustment sets with delay $O(n(n+m))$. In contrast to Pearl's criterion, the generalized criterion is therefore not only more widely applicable, but also algorithmically simpler.   We extend the criterion and all algorithms to CPDAGs, with the same running times, and to MAGs and PAGs, after a preprocessing step that takes time $O(k(n+m))$ for $k$ children of the treatments.   Combined with a recent complete criterion of Freni, Henckel and Weichwald, our results show that the minimal generalized front-door sets are exactly the minimal sets for which the front-door formula identifies the causal effect, in all these graph classes. Hence, our algorithms also find minimal and minimum identifying sets and list all minimal ones.   Our techniques also improve the algorithms for finding a minimum d-separator or covariate adjustment set and for enumerating all minimal ones: our running time and delay time of $O(n(n+m))$ are never worse than the previously known bounds and better for sparse graphs.

### 🤖 AI 总结

**一句话总结**：Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not nec...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Minimal, Front-Door, Adjustment, Sets, Fast, Algorithms, Generalized, Complete

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29405v1) | [下载PDF](https://arxiv.org/pdf/2612.29405v1.pdf)

---

## [3. Curse of Corpus: Do Models Reason Beyond Counting and Composition?](https://arxiv.org/abs/2612.29403v1)

**作者**：Subrata Ashe, Thomas Rochman, Naren Nallapareddy 等 4 位作者  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-17

### 📄 论文摘要

Process reward models are often evaluated with step-level AUROC, computed per corpus or averaged over corpora. Under the absorbing-label convention, which marks the first incorrect step and every later step as incorrect, this number can reward a verifier that reads no reasoning but knows where a step sits in a solution. Pooled over several corpora, it also rewards knowing which corpus a step came from. Because AUROC is an average over pairs of steps, both shortcuts can be measured exactly. On our held-out set under absorbing labels, 93.84% of the pairs compare steps from different corpora, and a scorer that reads no text and knows only the corpus, fit on a separate split, reaches pooled AUROC 0.9228, against 0.9151 for a fine-tuned 31B verifier. Imposing absorbing labels on otherwise identical data raises the AUROC of a position-only score by as much as 0.3124. We propose A[hazard], a family of first-error metrics whose headline form keeps each solution only up to its first error and compares that error only with correct steps from the same corpus, at the same position, in solutions of the same length. Any scorer built from corpus, position and length then scores exactly 0.5, while two trained verifiers keep 0.7723 and 0.7304. In a pre-specified best-of-8 test, graded only by final answers, 19 pairs of scorers differ clearly in how often they pick a correct solution. The headline agrees with the test on 18 of these pairs, and pooled AUROC on at most 13. AUROC averaged over corpora agrees on all 19 with native labels but on as few as 11 with absorbing labels, while the headline is the same under either labeling.

### 🤖 AI 总结

**一句话总结**：Process reward models are often evaluated with step-level AUROC, computed per corpus or averaged over corpora. Under the absorbing-label convention, which marks the first incorrect step and every late...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Do, Curse, Corpus, Models, Reason, Beyond, Counting

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29403v1) | [下载PDF](https://arxiv.org/pdf/2612.29403v1.pdf)

---

## [4. Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility](https://arxiv.org/abs/2612.29395v1)

**作者**：Sebastian Benthall  
**分类**：cs.AI  
**发布时间**：2026-12-17

### 📄 论文摘要

Agentic AI acts autonomously in the world on behalf of users, and thus raises principal-agent problems, which the legal system addresses through duties of loyalty and care. Corresponding proposals to govern agentic AI work only if loyalty and care can be verified by an external auditor. We ask under what conditions an external verifier can determine that an agentic AI system is loyal or careful. We model the system, its user, and its environment as a structural causal model and define loyalty and care as properties of interventional distributions on the model. Our analysis shows what a verifier must know to identify these properties. We show that observations of the deployed system are not enough, even with unlimited data, and that a user's own observations are insufficient. When there is a lack of overlap in realized variables under alternate deployments, additional knowledge about harness or world mechanisms is needed for verification. We illustrate the results with a chatbot that fails a user in crisis and a harness that inserts advertising into an otherwise loyal model's recommendations.

### 🤖 AI 总结

**一句话总结**：Agentic AI acts autonomously in the world on behalf of users, and thus raises principal-agent problems, which the legal system addresses through duties of loyalty and care. Corresponding proposals to ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Measurement, Not, Enough, Causal, Verification, Agentic, Responsibility

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29395v1) | [下载PDF](https://arxiv.org/pdf/2612.29395v1.pdf)

---

## [5. Benchmarking Embodied Fluid Intelligence](https://arxiv.org/abs/2612.29393v1)

**作者**：Boyang Deng, Carl Vondrick, Raja Giryes 等 8 位作者  
**分类**：cs.AI, cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of the environment itself -- and then achieve the objective by physically manipulating the environment's mechanisms. Our experimental results indicate that embodied fluid intelligence in frontier models has undergone a dramatic transformation. The success rate of frontier models on Flint went from 25.6% for Claude Opus 4.8 (released in late May 2026) to 98.1% for Gemini 4 Neon (released in November 2026) -- a 39x reduction in failure rate in six months. In comparison, human testers solved 92.9% of Flint environments on average. We perform extensive analyses that shed light on this transformation and highlight opportunities for further advancing embodied fluid intelligence.

### 🤖 AI 总结

**一句话总结**：We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional e...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, Benchmarking, Embodied, Fluid, Intelligence, study, capacity, efficiently

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29393v1) | [下载PDF](https://arxiv.org/pdf/2612.29393v1.pdf)

---

## cs.CL

## [6. On Post-Hoc Dimensionality Reduction of Text Embeddings](https://arxiv.org/abs/2612.29450v1)

**作者**：Konstantinos Kalyfommatos, Andrianos Michail, Marius Huber 等 6 位作者  
**分类**：cs.CL, cs.IR  
**发布时间**：2026-12-17

### 📄 论文摘要

Text embeddings are a core representation in modern NLP, supporting tasks such as retrieval, clustering, classification, and semantic search. However, embeddings often have hundreds or thousands of dimensions, creating substantial storage and efficiency challenges at scale. In this work, we present a systematic study of post-hoc dimensionality reduction methods across multiple modern embedding backbones, compression ratios, and downstream tasks. As an additional contribution, we introduce GeoPres, a simple and flexible dimensionality reduction method that explicitly preserves spatial geometry in the form of a linear map directly trained to preserve pairwise distances. Our experiments yield both coarse and fine-grained empirical profiles of different post-hoc dimensionality reductions, highlighting their tradeoffs, and shedding light on which tasks are overall more favorable to compressed embeddings. Specifically, we find that our simple method statistically significantly outperforms the others, on average, including in comparisons against more costly and complex non-post-hoc methods. Overall, our study allows to derive practical recommendations for selecting efficient post-hoc dimensionality reduction techniques in text embedding models.

### 🤖 AI 总结

**一句话总结**：Text embeddings are a core representation in modern NLP, supporting tasks such as retrieval, clustering, classification, and semantic search. However, embeddings often have hundreds or thousands of di...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Post-Hoc, Dimensionality, Reduction, Text, Embeddings, core, representation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29450v1) | [下载PDF](https://arxiv.org/pdf/2612.29450v1.pdf)

---

## [7. Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation](https://arxiv.org/abs/2612.29410v1)

**作者**：Arnav Mantro, Leslie Barrett  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-17

### 📄 论文摘要

Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality, or faithfulness to the source text, goes beyond the traditional idea of lexical matching used for relevance in early QA tasks, and the use of lexical models based on semantic distance or word overlap has declined in favor of NLI-based models and large fine-tuned models. The larger fine-tuned models tend to perform best on current special-purpose benchmarks such as AttributionBench despite struggling with OOD data. Still, exactly why human judgments of faithfulness should align better with LLM evaluators than those based on lexical entailment has never been fully explained. We address the problem with current entailment models by introducing bidirectionality and codifying that idea into a new evaluation modeling approach. We show that this approach is both lightweight and extensible yet competitive with SOTA LLM-based methods, avoiding the pitfalls of both standard NLI and word-overlap approaches. We further show that our model architecture is motivated by a deeper understanding of the gap between lexical distance and faithful claim attribution, exposing the conceptual mechanism behind attribution quality evaluation.

### 🤖 AI 总结

**一句话总结**：Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Ask, Twice, Bidirectional, Cross-Encoder, Scoring, Faithfulness, Evaluation, Current

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29410v1) | [下载PDF](https://arxiv.org/pdf/2612.29410v1.pdf)

---

## [8. Across Six Countries, Many People Feel Understood by AI, Even Though It Misjudges Their Moral Values](https://arxiv.org/abs/2612.29329v1)

**作者**：Danica Dillion, Beth Anne Helgason, Baihui Wang 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-17

### 📄 论文摘要

Do chatbots predict their users' moral beliefs more accurately when users confide in them more or feel better understood? We surveyed 586 chatbot users in Egypt, India, Kazakhstan, Mexico, Nigeria, and the United States. Across the six samples, 39% to 79% had sought personal advice from a chatbot, and 25% to 56% had told their chatbot something personal they had never told another person. The more often participants confided in their chatbot, the better understood they felt and the better they thought AI advice fit their culture. Although past work finds that AI values most resemble those of Western societies, participants in India felt AI advice fit their culture best and those in the U.S. felt it fit worst. Replies to identical questions varied more across participants' own chatbots than across repeated queries to a model given no personal information, and independent readers judged their chatbots' advice as more personalized. Yet neither feeling understood nor disclosure frequency reliably predicted how well chatbots modeled their users' beliefs. Participants' own chatbots predicted their moral judgments no better than a no-information baseline and less accurately than the average of other participants' answers to each question within the same country sample. Chatbot accuracy was not reliably higher for users who enabled memory or used their chatbot more often or for longer. One possible source of feeling understood is mind perception: participants who saw their chatbot as more capable of feeling (experience) or thinking and planning (agency) trusted it more, felt better understood, and saw AI advice as a better cultural fit. Attributions of at least some capacity for consciousness ranged from 38% (U.S.) to 95% (India). Our findings highlight a gap between the experience of alignment and AI's ability to accurately model human values.

### 🤖 AI 总结

**一句话总结**：Do chatbots predict their users' moral beliefs more accurately when users confide in them more or feel better understood? We surveyed 586 chatbot users in Egypt, India, Kazakhstan, Mexico, Nigeria, an...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Across, Six, Countries, Many, People, Feel, Understood, Even

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29329v1) | [下载PDF](https://arxiv.org/pdf/2612.29329v1.pdf)

---

## [9. How Often Should ASR Systems Refresh Their Vocabulary? Evidence from Emerging Names and Repeated Rare Words](https://arxiv.org/abs/2612.29323v1)

**作者**：Guanzheng Wei, Ziyi Zhao  
**分类**：cs.CL  
**发布时间**：2026-12-17

### 📄 论文摘要

How often does a frozen speech recognizer reproduce an emerging name, and when does an external vocabulary update help? We evaluate eight frozen ASR models across five architectures and four eras (2023-2026)--Whisper-large-v3, SeACo-Paraformer, SenseVoiceSmall, Whisper-v3-turbo, GLM-ASR-Nano-2512, FireRedASR2-AED, and Qwen3-ASR-0.6B/1.7B--on 119 dated review clips (Horizon 49), a 159-clip breadth set (Breadth 84, 52 families), and PureCoinage-24 (24 late-2024-2026 coinages and non-serial product compounds, 41 positives, 20 negatives). After context-free Mandarin numeral normalization, all six autoregressive models converge into a narrow 45-51% unaided ceiling on Public 57 (28-35% on OpenClaw), while non-autoregressive models trail at 24-32%. Stripping serial versions, acronyms, homophones, and standalone mature brands in PureCoinage-24 drops unaided recall across all eight models to 9.7-37.8% (0.0 pp ITN lift). With three title-free prompt slots, daily catalog refresh raises Qwen3-ASR-1.7B recall on Horizon 49 from 79.2% to 90.0% over a 30-day cycle (+10.8 pp), concentrated in the launch window. Without titles, pinyin-Metaphone Top-3 retrieval lifts Qwen3-ASR-1.7B from 45.9% to 85.9% on Breadth 84 (+45.3 pp family-weighted, 0/28 FP), scaling to 71.6% (+32.9 pp, 0/28 FP) at 10,000 distractors; on PureCoinage-24, it lifts 1.7B to 91.7% (+53.8 pp [35.1, 71.9]) and 0.6B to 86.5% (+58.0 pp) with 0/20 FP (63.9% at 10,000 distractors), outperforming SeACo-Paraformer hotwords (17.0% even with oracle) by >74 pp. Across 5,559 audiobook utterances and held-out LoRA runs, reliable external lexicons consistently outperform self-predicted histories and lightweight parameter updates.

### 🤖 AI 总结

**一句话总结**：How often does a frozen speech recognizer reproduce an emerging name, and when does an external vocabulary update help? We evaluate eight frozen ASR models across five architectures and four eras (202...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：How, Often, Should, ASR, Systems, Refresh, Their, Vocabulary?

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29323v1) | [下载PDF](https://arxiv.org/pdf/2612.29323v1.pdf)

---

## [10. Unveiling Depression on Social Media: Active Learning with Human-in-the-Loop Labeling for Mental Health Data Annotation and Analysis](https://arxiv.org/abs/2612.29307v1)

**作者**：Mohsinul Kabir, Faria Binte Kader, Nafisa Hossain Nujat 等 7 位作者  
**分类**：cs.CL, cs.CY  
**发布时间**：2026-12-17

### 📄 论文摘要

Progress in mental health research remains constrained by the accessibility of adequate, high-quality data. Annotating mental health data requires a lot of resources and expert monitoring. In this study, we explore the utility of active learning with Human-in-the-Loop labeling approach to reduce the annotation task for identifying signs of depression in people's social media posts. The data for this study was collected from the #WorldMentalHealthDay trend on Twitter, which is a popular mental health campaign to raise awareness of mental illness across the global population. From the pool of unlabeled data, we initially labeled a small portion of data to train an LSTM model with GloVe embedding; thereafter, the entire pool was labeled using uncertainty sampling, labeling the least confident data in each cycle. Along with the methodology, we present a high-quality dataset of 3659 samples, with a notable proportion of 22% of tweets indicating symptoms of depression. We also analyze the language usage of depressed and non-depressed individuals on social media by dissecting the semantic structure of tweets. The quality of the dataset was validated by establishing strong baseline results with state-of-the-art models and word-embedding techniques. The dataset and models for this study have been made publicly available.

### 🤖 AI 总结

**一句话总结**：Progress in mental health research remains constrained by the accessibility of adequate, high-quality data. Annotating mental health data requires a lot of resources and expert monitoring. In this stu...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Unveiling, Depression, Social, Media, Active, Learning, Human-in-the-Loop, Labeling

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29307v1) | [下载PDF](https://arxiv.org/pdf/2612.29307v1.pdf)

---

## cs.CV

## [11. RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking](https://arxiv.org/abs/2612.29448v1)

**作者**：Connor Dunlop, Pinar Yanardag  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient video samplers are flow-matching models built on deterministic ODE-based generative processes, and this determinism fundamentally conflicts with the stochastic sampling that GRPO's policy-gradient framework requires. Existing work bridges the gap through ODE-to-SDE conversion, transforming the deterministic ODE into an equivalent SDE to inject the noise GRPO needs, but the resulting samplers are inefficient and converge slowly. We propose a groupwise policy optimization algorithm that directly learns from the relative ranking among samples drawn from the same prompt. Intuitively, the model is trained to rank: samples favored by the reward model should incur lower flow-matching velocity prediction error, and a cross-entropy between the reward-induced and model-induced ranking distributions over each group provides a smooth, differentiable objective that enforces this. Since the method does not need stochastic policy-gradient rollouts, it preserves the efficient deterministic ODE sampler throughout training, leading to substantially faster convergence. On video generation benchmarks, this approach requires far fewer GPU-hours than SDE-based GRPO baselines while achieving superior performance on both in-domain and out-of-domain metrics.

### 🤖 AI 总结

**一句话总结**：Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient v...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RankGPO, Efficient, Reward, Alignment, Video, Flow, Models, via

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29448v1) | [下载PDF](https://arxiv.org/pdf/2612.29448v1.pdf)

---

## [12. Self-Sparsifying Representations in Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2612.29447v1)

**作者**：Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer 等 5 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-17

### 📄 论文摘要

Rectified LpJEPA enables direct control over representation sparsity in joint-embedding predictive architectures (JEPA), yet its performance degrades as representations approach extreme sparsity. We show that much of this degradation is an optimization cost rather than a limit of the sparse code, as aggressive sparsity shrinks gradients and limits early formation of informative features. We therefore introduce S$^2$-JEPA, a self-sparsifying JEPA that paces sparsification from loss curvature and corrects optimization strength from code density, adapting both throughout learning without labels or reference runs. At $\sim 96\%$ sparsity, reference-free S$^2$-JEPA improves frozen encoder and sparse projector accuracy over fixed-sparse training by up to $14.4$ and $14.5$ points, and exceeds its dense counterpart on CIFAR-100 and STL-10, while retaining $97.2\%$ of its accuracy on ImageNet-100. On ImageNet-1K, it improves encoder accuracy by $10.0$ points over fixed-sparse training at the same $95\%$ sparsity, with gains consistent across ResNet and ViT backbones and four optimizers. Pretrained on CIFAR-100, S$^2$-JEPA improves mean transfer accuracy across five datasets by $8.7$ points over fixed-sparse training, matches dense transfer accuracy, and outperforms dense JEPA codes in nearest-neighbor retrieval while using $12\times$ less storage. On the full ImageNet-1K gallery, its codes enable $11.4\times$ faster exact search on CPU and $3.1\times$ faster on GPU, with a $10\times$ smaller index.

### 🤖 AI 总结

**一句话总结**：Rectified LpJEPA enables direct control over representation sparsity in joint-embedding predictive architectures (JEPA), yet its performance degrades as representations approach extreme sparsity. We s...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Self-Sparsifying, Representations, Joint-Embedding, Predictive, Architectures, Rectified, LpJEPA, enables

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29447v1) | [下载PDF](https://arxiv.org/pdf/2612.29447v1.pdf)

---

## [13. Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring](https://arxiv.org/abs/2612.29444v1)

**作者**：Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker 等 6 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-17

### 📄 论文摘要

Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. DARC predicts outputs from recent anchors using latent-state and timestep geometry, calibrates this predictor from pre-call forecast errors, and reanchors once accumulated exposure indicates that further prediction is unreliable. It adds no neural evaluation on skipped steps and leaves the native schedule and solver unchanged. Its routing signal tracks the reuse error more closely than those of prior caches (Spearman $ρ{=}0.95$ against each method's own error, versus at most $0.50$, and $0.61$ against a common error, versus at most $0.36$). Across four world-model families and seven benchmarks, DARC is faster and more energy-efficient than prior caches on every family, reaching 2.4-3.0$\times$ end-to-end speedup with 59-70\% lower energy on the edge-class Jetson AGX Thor and up to 3.8$\times$ across five GPU platforms, with near-reference quality. When all caches are tuned to the same speed, DARC stays closest to the unaccelerated model on all seven benchmarks.

### 🤖 AI 总结

**一句话总结**：Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：at, Accelerating, Video, World, Models, Edge, via, Defect-Adaptive

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29444v1) | [下载PDF](https://arxiv.org/pdf/2612.29444v1.pdf)

---

## [14. OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation](https://arxiv.org/abs/2612.29445v1)

**作者**：Tahira Kazimi, Connor Dunlop, Shubhankar Borse 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Recent video generation models produce visually compelling videos, yet they often struggle to depict physically plausible dynamics. This challenge becomes more pronounced when multiple physical events unfold simultaneously: models may entangle distinct behaviors, assigning the effects of one event to the objects involved in another. For example, a scene depicting "smoke rising from an incense stick and honey dripping from a spoon" may instead show smoke emerging from the spoon. To address this, we introduce OctoPhys, a novel framework for disentangling concurrent physical events via an orthogonality objective that discourages interference between independent events and an alignment objective that promotes physically plausible dynamics for each event. Our experiments across VideoPhy2, OctoPhysBench, and Physics-IQ, covering both single and multiple physical events, show that OctoPhys substantially improves physical plausibility over the base model and outperforms existing approaches. We also release OctoPhysBench, a benchmark for evaluating the physical plausibility of generated videos depicting multiple concurrent physical events.

### 🤖 AI 总结

**一句话总结**：Recent video generation models produce visually compelling videos, yet they often struggle to depict physically plausible dynamics. This challenge becomes more pronounced when multiple physical events...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, OctoPhys, Orthogonal, Disentanglement, Concurrent, Events, Physically, Plausible

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29445v1) | [下载PDF](https://arxiv.org/pdf/2612.29445v1.pdf)

---

## [15. What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models](https://arxiv.org/abs/2612.29446v1)

**作者**：Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

In the self-evolving paradigm of large multimodal models, a Proposer and a Solver derived from a shared backbone cooperate in a closed training loop: the Proposer generates questions from visual input, and the Solver's most frequent answer serves as a self-defined "golden label". This avoids human labels but raises a fundamental question: how is self-evolution steered, and can its self-rewarding signal be trusted? We identify two failure modes: Proposer bias, where question rewards favor invalid or unhelpful tasks, and Solver bias, where agreement-based supervision reinforces shared errors as self-generated ground truth. Across seven checkpoints on POPE and HallusionBench, unanimous errors account for 14.5% to 76.7% of wrong majority answers, while entropy-targeted question rewards can further increase invalid questions. We propose a grounded learning curriculum that separates what to trust from what to learn. A frozen detector grounds candidate questions in visual evidence and constructs supported answer sets in place of Solver consensus. The Solver learns from the full supported set, while the Proposer earns credit only when matched trial updates yield greater Solver progress on separate probe images. No task-specific QA labels, teacher model, or answer judge are used, preserving the self-evolving setting while grounding its signals in visual evidence. On eleven standard benchmarks, our curriculum raises Qwen3.5-9B's average accuracy from 75.58% to 78.61%, with the largest gains on CV-Bench (+4.85) and MMBench (+4.80), and consistently improves Qwen2.5-VL-7B (+2.88) and Qwen3-VL-8B (+2.60). Evidence-grounded targets drive most of the gain, outperforming majority-vote targets by 2.43 points, while a learned Proposer adds a consistent 1.30-point gain over a frozen one.

### 🤖 AI 总结

**一句话总结**：In the self-evolving paradigm of large multimodal models, a Proposer and a Solver derived from a shared backbone cooperate in a closed training loop: the Proposer generates questions from visual input...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：What, Trust, Learn, Grounded, Learning, Curriculum, Self-Evolving, Large

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29446v1) | [下载PDF](https://arxiv.org/pdf/2612.29446v1.pdf)

---

## [16. Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images](https://arxiv.org/abs/2612.29443v1)

**作者**：Jameel Hassan, Vishal M. Patel  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Recent feed-forward models have shown promise for novel view synthesis (NVS) from unconstrained photo collections. However, existing training setups offer limited coverage of real-world appearance variation, transient occlusion, or diverse source-view configurations, while differences in evaluation protocols complicate comparisons. We introduce the Wild-NVS dataset and benchmark, curated from internet photo collections, with a sampling strategy that constructs source--target view sets using bidirectional covisibility, joint target coverage, and viewpoint diversity. The benchmark provides scene-level splits and fixed evaluation protocols across multiple source-view counts. We also propose Wild-NVS, a feed-forward model that synthesizes target views from latent representations. It combines bottlenecked appearance conditioning with a learned transient prediction head that guides source-feature suppression before decoding. Experiments on Wild-NVS and PhotoTourism demonstrate consistent improvements over existing deterministic feed-forward methods for in-the-wild NVS, with improved appearance modeling and reduced transient artifacts. Our models and dataset will be made public.

### 🤖 AI 总结

**一句话总结**：Recent feed-forward models have shown promise for novel view synthesis (NVS) from unconstrained photo collections. However, existing training setups offer limited coverage of real-world appearance var...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Feed-forward, Novel, View, Synthesis, Latent, Representations, In-the-Wild, Images

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29443v1) | [下载PDF](https://arxiv.org/pdf/2612.29443v1.pdf)

---

## [17. DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language](https://arxiv.org/abs/2612.29442v1)

**作者**：Xin Zhou, Zongchuang Zhao, Zhibo Yang 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Coding agents can build 3D scenes through executable programs, but their ability to construct dynamic driving scenes from visual and textual inputs has not been systematically evaluated. Unlike static objects or rooms, driving scenes require separating ego and participant motion, preserving traffic interactions, and keeping motion plausible beyond the camera view. We therefore introduce DriveMirror, a benchmark for constructing executable Blender scenes from complex real-world driving clips. Two tasks separate replication from imagination. Video-to-code (V2C) provides a front-camera video, while image-and-text-to-code (IT2C) provides the first frame, a detailed description, and the future ego trajectory. Each agent builds its scene from scratch and is scored by time-windowed fidelity rubrics, bird's-eye-view plausibility rubrics, and reference measures of geometry, appearance, and V2C ego trajectory. Across 15 frontier agents, fidelity rubric pass rates peak at 59.4% in V2C and 71.0% in IT2C, and plausibility at 40.0% and 53.7%. Metric 3D understanding and whole-scene consistency emerge as key bottlenecks for current foundation models. Closed-loop policy tests and fine-tuning further show that edited scenes can serve as controllable testbeds and targeted training data for driving policies. We hope DriveMirror will foster coding agents capable of rebuilding the physical world as executable scenes.

### 🤖 AI 总结

**一句话总结**：Coding agents can build 3D scenes through executable programs, but their ability to construct dynamic driving scenes from visual and textual inputs has not been systematically evaluated. Unlike static...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：DriveMirror, Benchmarking, Executable, Driving, Scene, Construction, Video, Language

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29442v1) | [下载PDF](https://arxiv.org/pdf/2612.29442v1.pdf)

---

## [18. MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning](https://arxiv.org/abs/2612.29441v1)

**作者**：Yiwei Lyu, Stefano Ambrogio, Ziyun Li 等 9 位作者  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-17

### 📄 论文摘要

Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, limiting the precision of three-dimensional perception and robustness to occlusion. Extending these models to multiple views can improve planning accuracy, but substantially increases computational cost, making repeated world-model inference prohibitively expensive. In this work, we introduce Multi-view Efficiency-Oriented World Model (MEO-WM), an efficient action-conditioned V-JEPA-based world model that jointly predicts future representations of multiple camera views using a computationally efficient predictor architecture. MEO-WM achieves approximately 6x lower predictor FLOPs than a naive three-view extension of V-JEPA-AC baseline, while requiring 2x less predictor computation than the original single-view V-JEPA-AC. Extensive experiments on both simulated and real-world robotic environments demonstrate that MEO-WM maintains strong planning accuracy and task success rates while reducing inference latency. Furthermore, we introduce Dynamic View Weighting (DVW), which adaptively adjusts the relative contributions of individual views to the planning objective to enable non-greedy, U-shaped manipulation trajectories without explicitly specified intermediate subgoals or hierarchical planning. Together, our results demonstrate that MEO-WM can simultaneously improve planning accuracy, computational efficiency, and task-solving capabilities for zero-shot robotic manipulation.

### 🤖 AI 总结

**一句话总结**：Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, li...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MEO-WM, Multi-view, Efficiency-Oriented, World, Model, Better, Zero-Shot, Robotic

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29441v1) | [下载PDF](https://arxiv.org/pdf/2612.29441v1.pdf)

---

## [19. HierGeo: Place-Aware Image-Text Retrieval for Earth Observation](https://arxiv.org/abs/2612.29418v1)

**作者**：Shubham Patle, Muhammad Zaigham Zaheer, Salman Khan  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Earth observation (EO) vision-language models have grown in popularity, yet two limitations remain. First, existing EO training data relies on short category labels or generic captions that describe a typical scene of a category and rarely state where an image was taken. This limits performance on queries beyond coarse scene categories. Second, existing EO vision-language models rank images by overall image-text similarity, which often overlooks the place named in a query. They struggle with queries that combine semantic intent with place constraints, such as a named country or city. To address these limitations, we propose HierGeo, a hierarchical retrieval framework that pairs geographically grounded data with a pipeline that resolves place constraints before semantic ranking. We also introduce HierGeo-Train, which combines public satellite imagery with crowdsourced points of interest across 140 countries and 2,460 country-city pairs. It contains 464,553 image-caption pairs whose captions state a category, visible attributes, city, and country. We also introduce HierGeo-Bench, a benchmark of 23,470 place-constrained text-to-image queries over a known collection with metadata-defined relevance. Fine-tuning with HierGeo-Train improves zero-shot classification and cross-modal retrieval for both CLIP and SigLIP2. Our best model, SigLIP2-(Ours), raises mean zero-shot classification accuracy on seven EO benchmarks by 3.49 percentage points over the pretrained SigLIP2. On HierGeo-Bench, first filtering the gallery to the place named in the query and then ranking by image-text similarity is far more accurate than ranking the whole gallery with the place written in the query text (0.59-0.66 against at most 0.184 nDCG@10 on held-out scenes). When images carry no place labels, a learned router that predicts the place from the image embeddings recovers 70-80% of the gain of country filtering.

### 🤖 AI 总结

**一句话总结**：Earth observation (EO) vision-language models have grown in popularity, yet two limitations remain. First, existing EO training data relies on short category labels or generic captions that describe a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：EO, HierGeo, Place-Aware, Image-Text, Retrieval, Earth, Observation, vision-language

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29418v1) | [下载PDF](https://arxiv.org/pdf/2612.29418v1.pdf)

---

## [20. CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination](https://arxiv.org/abs/2612.29413v1)

**作者**：Yiming Huang, Wojciech Zielonka, Siwei Zhang 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Generating multi-person motion requires modeling both individual behavior and group-level social coordination. Existing methods either compose pairwise interactions, limiting global coordination, or jointly generate full-body motion, increasing complexity with group size. Our key insight is that social coordination can be modeled jointly in a compact, socially expressive motion space without jointly synthesizing every person's full-body motion. We introduce CrowdDirector, a hierarchical generative framework that separates global social coordination from local body motion. In the first stage, SocialDiT, a social diffusion transformer, alternates temporal and social attention to jointly generate compact root, head, and wrist trajectories for all people, capturing spatial relationships and coarse body activities. It supports individual and scene descriptions for semantic guidance, and incorporates relational commands specifying proximity, gaze, and relative orientation into social attention for explicit group control. To bridge global coordination and local motion synthesis, we extract contextual social latents from SocialDiT that complement the explicit trajectories. Together, these trajectories and latents guide BodyDiT, a shared motion prior that generates expressive full-body motion independently for each person. Experiments on Embody3D demonstrate that CrowdDirector achieves state-of-the-art performance in text-to-motion generation, motion forecasting, and relational control, while scaling to larger crowds and achieving 24.4 FPS for 32-person scenes on a single NVIDIA A100.

### 🤖 AI 总结

**一句话总结**：Generating multi-person motion requires modeling both individual behavior and group-level social coordination. Existing methods either compose pairwise interactions, limiting global coordination, or j...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：CrowdDirector, Controllable, Multi-Human, Motion, Generation, via, Sparse, Social

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29413v1) | [下载PDF](https://arxiv.org/pdf/2612.29413v1.pdf)

---

## [21. LatentSurflo: Generative Model of Consistent 3D Surface Flows](https://arxiv.org/abs/2612.29386v1)

**作者**：Antoine Guédon, Nicolas Dufour, Thibaut Loiseau 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

We introduce LatentSurflo, a feed-forward model that reconstructs complete and sharp 3D scenes, unseen parts included, from one or more unposed images. LatentSurflo models a distribution over surface distributions via two coupled flow-matching models. First, conditioned on the input images, a latent flow generates a scene latent describing one coherent, plausible 3D scene, resolving geometric uncertainty once at the scene level. Second, conditioned on this latent, a point flow samples any number of 3D points on the encoded surface, avoiding the blur of deterministic decoders and the closing artifacts of implicit level sets. Finally, an image-conditioned generative mesher turns the sampled points into a detailed mesh. Across eight indoor and outdoor benchmarks from 1 to 16 views, LatentSurflo surpasses all global and scene-completion methods in accuracy and surface sharpness while substantially outperforming per-view pointmap models in completeness.

### 🤖 AI 总结

**一句话总结**：We introduce LatentSurflo, a feed-forward model that reconstructs complete and sharp 3D scenes, unseen parts included, from one or more unposed images. LatentSurflo models a distribution over surface ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, 3D, LatentSurflo, Generative, Model, Consistent, Surface, Flows

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29386v1) | [下载PDF](https://arxiv.org/pdf/2612.29386v1.pdf)

---

## [22. CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion](https://arxiv.org/abs/2612.29373v1)

**作者**：Xiyuan Wei, Siqi Guo, Fahim Ahmed Zaman 等 7 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-17

### 📄 论文摘要

Echocardiography is central to assessing cardiac structure and function. Large collections of clinical echocardiograms enable the development of foundation models through self-supervised learning. However, learning representations that capture both clinically meaningful structural features and myocardial motion remains challenging because these complementary aspects require modeling distinct spatial and temporal patterns. We introduce CARDIO, an echocardiography foundation model trained using a novel self-supervised paradigm that decouples spatial and temporal representation learning into separate stages. We pretrained CARDIO on 536K echocardiograms from 15K patients without diagnostic labels or text reports and evaluated it across seven downstream tasks. CARDIO outperformed existing echocardiography foundation models pretrained on substantially larger datasets with weak supervision. On two clinically challenging diagnoses, differentiating acute myocardial infarction (AMI) from takotsubo syndrome (TTS) and detecting atrial septal defect (ASD), fine-tuning CARDIO achieved cross-validated AUROCs of 0.851 and 0.819 respectively, compared with 0.817 and 0.809 for the best existing foundation models.

### 🤖 AI 总结

**一句话总结**：Echocardiography is central to assessing cardiac structure and function. Large collections of clinical echocardiograms enable the development of foundation models through self-supervised learning. How...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, CARDIO, Echocardiography, Foundation, Model, through, Decoupled, Self-supervised

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29373v1) | [下载PDF](https://arxiv.org/pdf/2612.29373v1.pdf)

---

## [23. PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models](https://arxiv.org/abs/2612.29356v1)

**作者**：Zhongjing Du, Xuehan Hou, Lei Zhu 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Feature caching accelerates Diffusion Transformers (DiTs) by reusing or forecasting internal features across denoising steps, but the placement of the few steps that are still fully computed, the cache schedule, is usually set by fixed intervals or by generic feature distances. Both criteria are blind to what is changing in the image and can skip the brief window in which global structure first forms; the resulting errors are never repaired by later steps. We identify this window spectrally: phase-swap and perturbation analyses show that cache-induced structural corruption is carried by the Fourier phase, not the amplitude, of the model's predicted clean signal. Building on this, we propose PACE, a scheduler that calibrates, once per backbone and without training, a phase-dispersion profile measuring how fast the in-band spectral coefficients bend along the trajectory, and places computation anchors at equal quantiles of its cumulative mass. This equal-mass rule is the minimax- and convex-cost-optimal partition of the calibrated profile, is prompt-invariant after normalization, and plugs into reuse- and prediction-based caches with an anchor lookup and no runtime cost. Under identical numbers of function evaluations, PACE improves fidelity to full sampling on FLUX.1-dev, SiT-XL/2, Wan2.1-1.3B, and HunyuanVideo-13B; on video generation it raises PSNR over the strongest baseline, SeaCache, by 6.5-13.6 dB while matching its latency, and it is the only schedule that recovers the motion dynamics of full sampling.

### 🤖 AI 总结

**一句话总结**：Feature caching accelerates Diffusion Transformers (DiTs) by reusing or forecasting internal features across denoising steps, but the placement of the few steps that are still fully computed, the cach...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, PACE, Phase-Dispersion-Aware, Cache, Scheduling, Accelerating, Models, Feature

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29356v1) | [下载PDF](https://arxiv.org/pdf/2612.29356v1.pdf)

---

## [24. When does noise sensitivity reveal head-accessible shortcuts?](https://arxiv.org/abs/2612.29343v1)

**作者**：Rajeev Ranjan Dwivedi, Mohammedkaif Mohammedrafiq Kalagond, Vinod K. Kurm  
**分类**：cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Can mild input noise reveal which coordinates a frozen vision model uses as shortcuts? We measure the class-conditional change of each pooled representa- tion coordinate and use this score in Noise-based Class-Conditional Sensitivity Pruning (NCSP). The method masks sensitive connections in each row of a linear classifier and refits the unmasked head parameters on clean labeled data. The score directly measures brittleness; interpreting it as a shortcut signal additionally requires nuisance-linked coordinates to be head-accessible, coordinate-aligned, and more probe-sensitive than stable semantic alternatives. Under sub-exponential tails, empirical top-k masks nearly minimize retained sensitivity mass; the constrained refit is convex and norm-controlled; and cross-row conditions yield prediction and KL-stability bounds. The full pipeline raises BAR accuracy from 60.51% to 89.64%, Waterbirds WGA from 63.74% to 79.43%, MetaShift WGA from 69.60% to 86.05%, and FB-CMNIST accuracy at q = 0.99 from 25.5% to 91.9%. Matched controls qualify these gains: clean-data head refitting accounts for a large share of the improvement, sensitivity masks do not uniformly beat random or magnitude-based masks, and a 20-class stress test shows no sensitivity-specific advantage. NCSP is therefore a conditional audit and intervention for a particular representation and probe, not a general guarantee of worst-group performance.

### 🤖 AI 总结

**一句话总结**：Can mild input noise reveal which coordinates a frozen vision model uses as shortcuts? We measure the class-conditional change of each pooled representa- tion coordinate and use this score in Noise-ba...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：When, does, noise, sensitivity, reveal, head-accessible, shortcuts?, Can

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29343v1) | [下载PDF](https://arxiv.org/pdf/2612.29343v1.pdf)

---

## [25. CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image](https://arxiv.org/abs/2612.29328v1)

**作者**：Paul Borne Pons, Kara D. Lamb, Mikolaj Czerkawski 等 5 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-17

### 📄 论文摘要

Understanding clouds and their radiative effects requires knowing their three-dimensional structure, which remains largely unobserved. Passive satellite imagers provide abundant top-view images, while radar and LiDAR sensors reveal cloud properties only along a 1-pixel wide 2D vertical curtain. Reconstructing dense 3D cloud fields from a single top-view image is under-constrained, leading deterministic models to produce overly smooth, unrealistic predictions. We introduce CloudWeaver, a generative approach that produces diverse, plausible 3D cloud fields from a single satellite image. To overcome the lack of dense 3D ground truth, we train a conditional flow-matching model to generate vertical cloud curtains at arbitrary positions and orientations, supervised by observed radar and LiDAR curtains. At inference, we assemble a full volume by sampling intersecting curtains, enforcing consistency at their intersections, and interpolating the remaining gaps. Experiments on two datasets demonstrate substantial improvements in distributional realism while maintaining competitive pointwise accuracy and strong probabilistic performance. Code and model weights are available.

### 🤖 AI 总结

**一句话总结**：Understanding clouds and their radiative effects requires knowing their three-dimensional structure, which remains largely unobserved. Passive satellite imagers provide abundant top-view images, while...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, CloudWeaver, Generative, Cloud, Reconstruction, Single, Satellite, Image

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29328v1) | [下载PDF](https://arxiv.org/pdf/2612.29328v1.pdf)

---

## cs.LG

## [26. EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration](https://arxiv.org/abs/2612.29397v1)

**作者**：Fanzhe Yan, An Wang, Hankun Dai 等 10 位作者  
**分类**：cs.LG, cs.CV  
**发布时间**：2026-12-17

### 📄 论文摘要

Long-video reinforcement learning (RL) is essential for advancing the visual understanding capabilities of vision-language models in tasks such as movie comprehension and video question answering. However, group-based RL algorithms such as GRPO generate and optimize multiple trajectories sharing the same visual prompts, incurring substantial computational redundancy across execution stages. Existing systems lack a unified approach to reusing computation across training trajectories, execution engines, and inference replicas. In this paper, we present EVidRL, a redundancy-aware execution framework that coordinates computation reuse throughout the RL pipeline. To this end, EVidRL introduces three complementary techniques: distributed shared-prefix training tailored to compressed attention under context parallelism; cross-engine visual feature reuse between rollout and training; and prompt-affinity routing to improve visual feature and prefix KV cache reuse. Long-horizon evaluations on a 305B-scale DeepSeek-V4-Flash-Vision model across two distinct experimental configurations demonstrate that EVidRL achieves end-to-end speedups of $2.94\times$ and $2.90\times$, respectively, over a verl 0.9.1 baseline.

### 🤖 AI 总结

**一句话总结**：Long-video reinforcement learning (RL) is essential for advancing the visual understanding capabilities of vision-language models in tasks such as movie comprehension and video question answering. How...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：EVidRL, Efficient, Long-Video, Reinforcement, Learning, through, Cross-Stage, Execution

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29397v1) | [下载PDF](https://arxiv.org/pdf/2612.29397v1.pdf)

---

## [27. Understanding Deep One-Class Classification: A Training-Dynamics Viewpoint](https://arxiv.org/abs/2612.29385v1)

**作者**：Puyu Wang, Marcio Monteiro, Dennis Wagner 等 7 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-17

### 📄 论文摘要

Deep one-class classification (DOCC) maps normal samples toward a fixed center, yet at test time it must distinguish unseen normal and anomalous inputs. How DOCC training shapes representations of inputs that never appear in the training objective remains poorly understood. We study the training dynamics of DOCC under gradient descent and derive a finite-time first-order description of the representation change of an unseen input. We show that its movement is determined by cumulative normal-sample updates transferred through gradient coupling, while the representations of normal training samples are progressively driven toward the center. This analysis identifies two key factors governing the behavior of unseen inputs: their initial separation from the center and the training-induced displacement. These factors explain representative success and failure cases for both unseen normal and anomalous inputs and yield a sufficient condition for an anomaly to remain detectable after training. We further extend the training-dynamics view to anomaly supervision and explain how labeled anomalies induce additional displacements that can correct anomalies missed by one-class training. Experiments support the predicted representation dynamics, anomaly scores, failure modes, and coupling geometry under Gaussian initialization.

### 🤖 AI 总结

**一句话总结**：Deep one-class classification (DOCC) maps normal samples toward a fixed center, yet at test time it must distinguish unseen normal and anomalous inputs. How DOCC training shapes representations of inp...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Understanding, Deep, One-Class, Classification, Training-Dynamics, Viewpoint, DOCC, maps

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29385v1) | [下载PDF](https://arxiv.org/pdf/2612.29385v1.pdf)

---

## [28. In-Context Learning as a Rehearsal of Recovery for Depth Pruning](https://arxiv.org/abs/2612.29360v1)

**作者**：Geewook Kim, Sangdoo Yun  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-17

### 📄 论文摘要

Depth pruning removes whole transformer blocks and then repairs the model. Existing criteria choose the blocks by the damage a removal does before repair. But they cannot tell which of two equally damaging removals repair will undo, because that depends on whether the remaining layers can still learn. Repairing and testing every candidate is out of reach (removing 9 of 36 layers alone leaves 94 million sets), so practice falls back on heuristics such as dropping a contiguous block of late layers. We instead find a better set with a few forward passes, drawing on the view that in-context learning is an implicit weight update. We therefore score a removal by how much it hurts the model's in-context learning ability. Over 1.6K prune-and-repair runs on five language models, we find that this probe helps predict post-repair quality better than present-damage scores alone, and more so with demonstrations than without, as our view expects. The same runs show why the choice matters. At a fixed budget, the set of removed layers changes post-repair quality far more than the choice among published criteria, and no single position is safe on every backbone. At 25% removal our method has the best five-model average under both repair objectives, even ahead of a baseline that briefly fine-tunes every candidate, for a few percent of pipeline cost. We also extend the study to vision-language models, where most prior depth pruning cuts only the language tower. We find that how the budget is split between the two towers decides which capabilities survive repair.

### 🤖 AI 总结

**一句话总结**：Depth pruning removes whole transformer blocks and then repairs the model. Existing criteria choose the blocks by the damage a removal does before repair. But they cannot tell which of two equally dam...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, of, In-Context, Learning, Rehearsal, Recovery, Depth, Pruning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29360v1) | [下载PDF](https://arxiv.org/pdf/2612.29360v1.pdf)

---

## [29. To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges](https://arxiv.org/abs/2612.29341v1)

**作者**：Adam Karvonen, Johannes Treutlein, Jan Betley 等 5 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-17

### 📄 论文摘要

Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) monitoring and white-box interpretability methods can detect hidden biases learned through RL. We study two setups: (1) rewarding the model for biased answers (e.g., for always favoring the user), and (2) adding an unbiased LLM quality judge to the reward that evaluates the model's explanation of its answer (without reading its CoT).   We apply this to three tasks: reviewing ML papers for errors, judging interpersonal conflicts, and evaluating loan applications. Models trained with an LLM judge learn to perform motivated reasoning, pursuing the favored answer whenever they can construct a plausible justification for it. By contrast, models trained without a judge pursue the bias on every input and produce sloppy arguments that are flagged by reasoning quality monitors.   Most models trained with or without a judge do not explicitly verbalize bias in their CoT. We evaluate white-box auditing tools (Oracle Lens, Activation Oracles, and Natural Language Autoencoders) on models that do not verbalize their bias. The tools flag most runs trained without a judge, but miss all but one of the runs trained with a judge. This suggests that a judge that only reads the outputs can suppress white-box signals. Prior work found that interpretability methods could detect biases in model organisms trained via SFT. Yet we find that these methods often fail to detect biases learned in simple, realistic RL setups.

### 🤖 AI 总结

**一句话总结**：Language models are commonly trained with reinforcement learning (RL) using reward signals that can unintentionally incentivize undesirable behaviors. We investigate whether chain-of-thought (CoT) mon...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Fool, Judge, Yourself, CoT, White-Box, Monitors, Can, Miss

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29341v1) | [下载PDF](https://arxiv.org/pdf/2612.29341v1.pdf)

---

## [30. ReAdam: Reformulating Adam for Low-bit Quantization](https://arxiv.org/abs/2612.29311v1)

**作者**：Darshan Prabhu, Dan Jurafsky, Preethi Jyothi  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-17

### 📄 论文摘要

Adaptive optimizers like Adam are very effective for model training, adaptively adjusting the learning rate for each learnable parameter using first- and second-order gradient statistics. However, storing these moments substantially increases the memory footprint. Existing memory-efficient optimizers aim at preserving Adam's optimizer state representation and quantizing the first- and second-order moments independently. However, these raw moments are unbounded and prone to outliers, thus requiring more elaborate and memory-intensive quantization schemes. We pose a different question: instead of improving how Adam's existing optimizer state can be quantized, can the optimizer state itself be reparameterized to be more amenable to quantization? To this end, we derive a new scale-normalized reformulation of Adam in ReAdam by separating the optimizer state into (i) a gradient scale and (ii) a normalized quantity corresponding directly to Adam's effective update. We establish that the square root of the second moment is a particularly effective choice for the scale. ReAdam is an equivalent reformulation of Adam using these two new optimizer coordinates, that are much more compression-friendly compared to the raw moments of Adam. ReAdam performs on par with existing low-bit optimizers across multiple benchmarks and modalities (text, speech, and vision), while also reducing optimizer-state memory usage by 5.3% (relative). Code for ReAdam is available here: https://github.com/Darshan7575/bitsandbytes.

### 🤖 AI 总结

**一句话总结**：Adaptive optimizers like Adam are very effective for model training, adaptively adjusting the learning rate for each learnable parameter using first- and second-order gradient statistics. However, sto...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：ReAdam, Reformulating, Adam, Low-bit, Quantization, Adaptive, optimizers, like

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.29311v1) | [下载PDF](https://arxiv.org/pdf/2612.29311v1.pdf)

---

