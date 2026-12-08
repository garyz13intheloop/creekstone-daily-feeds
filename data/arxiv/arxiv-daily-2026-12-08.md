# arXiv AI 论文日报 | 2026-12-08

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (11 篇)
- [cs.AI](#csAI) (6 篇)
- [cs.LG](#csLG) (11 篇)
- [cs.CL](#csCL) (2 篇)

---

## cs.AI

## [1. Action Decision Models for Computer Use](https://arxiv.org/abs/2612.11711v1)

**作者**：Zixian Ma, Piotr Teterwak, David An 等 14 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-07

### 📄 论文摘要

Choosing a plausible action does not guarantee progress toward a computer-use task. We introduce Action Decision Models (ADMs), which learn action preferences reusable for both test-time scaling and actor improvement. A teacher uses privileged lookahead to compare short continuations of competing actions; a student learns these preferences from the current observation and interaction history alone. Across three web benchmarks, ADM-based decisions improve mean task success by over $5\%$ with local browsers and $7.2%\%$ under stealth browsers, including about $10%\%$ on WebVoyager. Qwen3.5-9B SFT with ADM reaches $60.1%\%$ success on OSWorld-Verified. A compact 4M-parameter head matches the 4B decoder's web success with about $40%\%$ fewer system FLOPs. Reusing the preferences for actor learning improves success by $5.7%\%$ through offline preference training and by up to $8\%$ over outcome-only baselines in online RL on Online-Mind2Web.

### 🤖 AI 总结

**一句话总结**：Choosing a plausible action does not guarantee progress toward a computer-use task. We introduce Action Decision Models (ADMs), which learn action preferences reusable for both test-time scaling and a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Action, Decision, Models, Computer, Use, Choosing, plausible, does

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11711v1) | [下载PDF](https://arxiv.org/pdf/2612.11711v1.pdf)

---

## [2. Data-Aware Inductive Miner (Extended Version)](https://arxiv.org/abs/2612.11704v1)

**作者**：Margarida Ferreira, Inês Lynce, Ruben Martins 等 4 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-07

### 📄 论文摘要

Modeling and analyzing data-dependent dynamic systems is a fundamental problem in AI, with applications spanning planning, verification, business process management, and process mining. A central task in this setting is process discovery, which aims at automatically synthesizing symbolic process models from execution traces. Algorithms used in practice reconstruct control flow accurately but either ignore the data or fit data conditions to a control-flow structure fixed beforehand, so the data never influences which structure is discovered. We extend the Inductive Miner to discover Data Petri Nets (DPNs) from event logs that record data. We introduce data-aware process trees, which add two kinds of guards to process trees: execution guards, describing how each activity computes the values it writes from the values it reads, and control-flow guards, stating when each branch of a choice or loop is taken. The Data-Aware Inductive Miner (DAIM) requires every branch of a choice or loop cut to have a synthesized guard over the recorded data that clears an accuracy threshold, so the data can reject a decomposition that the activity ordering supports. A portfolio of SMT-based syntax-guided synthesis and decision-tree learning synthesizes the guards from examples, and DAIM records each guard's accuracy on the log. On three real-world logs, the best DAIM configuration per log matches or exceeds the fitness of expert-built DPNs, and its guards reduce decision ambiguity by 20% on average. On a log of road traffic fines, DAIM rejects a choice that would let cases bypass the penalty decision, so its guard on adding a penalty applies to every case, whereas fitting guards after discovery keeps the choice and lets cases bypass the guard.

### 🤖 AI 总结

**一句话总结**：Modeling and analyzing data-dependent dynamic systems is a fundamental problem in AI, with applications spanning planning, verification, business process management, and process mining. A central task...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Data-Aware, Inductive, Miner, Extended, Version, Modeling, analyzing, data-dependent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11704v1) | [下载PDF](https://arxiv.org/pdf/2612.11704v1.pdf)

---

## [3. The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture](https://arxiv.org/abs/2612.11677v1)

**作者**：Surbhi Goel, Meena Jagadeesan, Michael Kearns 等 5 位作者  
**分类**：cs.AI, cs.LG, econ.TH  
**发布时间**：2026-12-07

### 📄 论文摘要

In a competitive market for AI models, should it be possible to substantially outperform the best single model at a given price simply by combining cheaper models already on the market? Motivated by the no-arbitrage principle underlying the efficient market hypothesis from finance and economics, we formulate the AI Efficient Market Hypothesis (AIEMH): at any snapshot in time, simple ensembling methods that respect a given per-query inference budget should yield little improvement over the single-model cost--performance frontier at that budget. We investigate what assuming the AIEMH implies about the underlying models on or near the frontier, and show across three common families of ensembles---voting, routing, and verified selection---that a no-arbitrage condition forces concrete forms of model monoculture.   Specifically, a lack of arbitrage opportunities using voting ensembles implies that the mistakes of jointly affordable models must be concentrated on a small fraction of queries and forces them to share a large hard core of mutually difficult queries. A lack of arbitrage opportunities under routing ensembles precludes the existence of specialist models with substantial advantages on common, recognizable query categories. A lack of arbitrage opportunities using selection with a reliable verifier or judge forces high rates of systemic failure in which all models err on nearly the same queries.   Together, these results offer a market-based explanation for correlated model failures that applies even for models that do not share the same training data or architecture. We study quarterly snapshots of commercial language models on the MMLU benchmark, which validates our theoretical findings. We observe small arbitrage gaps, as well as the structural properties our theory predicts from these small gaps: strongly concentrated errors, large shared hard cores, and limited specialization.

### 🤖 AI 总结

**一句话总结**：In a competitive market for AI models, should it be possible to substantially outperform the best single model at a given price simply by combining cheaper models already on the market? Motivated by t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Efficient, Market, Hypothesis, Ensemble, Arbitrage, Model, Monoculture, competitive

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11677v1) | [下载PDF](https://arxiv.org/pdf/2612.11677v1.pdf)

---

## [4. SWELL: Distilling LLM Judgment of Corporate Disclosure into Persistent Equity Characteristics](https://arxiv.org/abs/2612.11667v1)

**作者**：Olivier Gandouet, Paul Kelendji, Armelle Jezequel 等 6 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-07

### 📄 论文摘要

Quantitative equity research increasingly requires company characteristics defined by complex semantic conditions, for example material adoption of generative AI tied to business strategy. Because these conditions resist encoding as structured ratios or keyword rules, they rarely become maintained, point-in-time variables. We present SWELL, a pilot application that translates natural-language intents into persistent equity characteristics at a low marginal cost, which makes a hypothesis about disclosure about as cheap to test as a ratio. SWELL distills an LLM's judgment on a small passage sample into a lightweight classifier over frozen embeddings, which then propagates that judgment across the disclosure corpus and subsequent filings without further LLM inference. An equity research team has used SWELL on S&P500 annual filings since December 2025, as a screening instrument and as a source of findings; each characteristic is validated against conventional factor exposures, temporal persistence, and external market sensitivities before promotion. Against an exhaustive LLM reading of every passage on sixteen intents, the distilled classifier is the closest of the methods with no recurring cost on fifteen; across the production library it exceeds embedding retrieval on 91% of intents (61 of 67) under company-grouped cross-validation. The characteristics are persistent, and about half of their variance lies outside standard style and sector factors. We describe the system, the governance controls the pilot surfaced, and the work that remains before broader deployment.

### 🤖 AI 总结

**一句话总结**：Quantitative equity research increasingly requires company characteristics defined by complex semantic conditions, for example material adoption of generative AI tied to business strategy. Because the...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, of, SWELL, Distilling, Judgment, Corporate, Disclosure, Persistent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11667v1) | [下载PDF](https://arxiv.org/pdf/2612.11667v1.pdf)

---

## [5. The Trace of a Lucky Answer: Measuring Confidence on Chain-Following Tasks](https://arxiv.org/abs/2612.11641v1)

**作者**：Litao Hu, Yutong Tang  
**分类**：cs.AI, cs.CL  
**发布时间**：2026-12-07

### 📄 论文摘要

A confidence gate uses a model's first answer to decide whether to spend more computation. We ask what confidence can know about answers that stay the same when the fact deciding them changes. In prompts that list chains of records, editing the value at the end of the queried chain reverses the correct binary answer. If the model's answer stays the same, one of the two answers is right only by luck, and confidence can tell it from its wrong twin only through how far the edit moved the score. Beyond one hop, in eleven of the twelve open models we test from 7B to 763B parameters, most correct answers are lucky in this sense, yet confidence still ranks them above their wrong twins (AUROC 0.59-0.72). A second edit, to the end of a chain the question did not ask about, shows that most of this signal is pooled, not specific to the question: the deciding value moves confidence as one candidate among the values on the page. From 6 to 36 chain ends, the pooled part falls to at most 0.35 of its six-end size while the part specific to the question shrinks far less, whether the prompt length or the chain length is held fixed; this rules out one attention-like competition giving the queried end the same margin on every prompt and pool size, but not one whose margin varies. On Wikipedia date comparisons, the same paragraphs and edits give confidence a weaker signal in ten of eleven models when each person is reached through a film than when the question names them. Under explicit error and escalation costs, recalibration fixes how often a gate escalates, but where most correct answers are lucky even the best confidence threshold recovers a median of 3% (at most 23%) of the gain of a router that knew which answers chain-of-thought would fix.

### 🤖 AI 总结

**一句话总结**：A confidence gate uses a model's first answer to decide whether to spend more computation. We ask what confidence can know about answers that stay the same when the fact deciding them changes. In prom...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Trace, Lucky, Answer, Measuring, Confidence, Chain-Following, Tasks

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11641v1) | [下载PDF](https://arxiv.org/pdf/2612.11641v1.pdf)

---

## [6. When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift](https://arxiv.org/abs/2612.11614v1)

**作者**：Jinmyeong An, Solee Im, Seonjeong Hwang  
**分类**：cs.AI, cs.CL  
**发布时间**：2026-12-07

### 📄 论文摘要

Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading. We introduce WebArena-Drift, a controlled diagnostic benchmark that changes UI elements and workflow transitions while preserving task feasibility. Accordingly, we investigate three questions: (1) whether interface and workflow drift renders pre-drift memories stale; (2) how drift affects the utility of these memories for GUI agents; and (3) whether targeted memory repair can mitigate any resulting loss in utility. To address the third question, we further propose MemoryRepair, which selectively updates memories implicated in failed executions by re-exploring their source tasks, with updates applied to subsequent tasks. Our experiments show that roughly one quarter of pre-drift memory entries are judged stale after drift, alongside a decline in the performance gains from using memory. Furthermore, MemoryRepair reduces the proportion of stale entries and yields greater post-drift task-success gains than the unrepaired memories. These findings motivate memory validation and maintenance alongside memory accumulation in changing web environments.

### 🤖 AI 总结

**一句话总结**：Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading. We introduce WebArena-Drift, a controlled diag...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：When, Knowledge, Goes, Stale, Evaluating, Repairing, Externalized, GUI

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11614v1) | [下载PDF](https://arxiv.org/pdf/2612.11614v1.pdf)

---

## cs.CL

## [7. MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding](https://arxiv.org/abs/2612.11687v1)

**作者**：Amir Aghdam, Shawn Bonk, Mahdi Alizadeh  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-07

### 📄 论文摘要

Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interacting billing rules that change every year. We present MedNav, which grounds large language model (LLM) reasoning in an executable knowledge graph compiled from coding guidelines. The LLM acts as an agent that can only navigate the graph through tools, quoting the note for each fact it records; a deterministic executor selects the codes, enforces every encoded rule, and asks the surgeon a targeted question wherever a deciding fact remains unresolved. A clinical workspace shows coders the navigation path as a reviewable reasoning trace and lets surgeons answer questions with one tap; the graph works with any compatible LLM without fine-tuning. On 1,965 real operative notes from Jefferson Health neurosurgery, with four open-weight models served on-premise, MedNav improves micro-F1 over retrieval augmentation by 3.9 to 25.0 points, reaching 74.6, with no NCCI, add-on, or unit-limit violations, and once an oracle answers its questions from the billed codes, its output includes every billed code for up to 71% of notes. MedNav is open source and planned for deployment at Jefferson Health.

### 🤖 AI 总结

**一句话总结**：Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interac...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MedNav, Navigating, Guideline, Graphs, Evidence-Grounded, Surgical, Procedure, Coding

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11687v1) | [下载PDF](https://arxiv.org/pdf/2612.11687v1.pdf)

---

## [8. Many Benign Errors are Better than A Few Severe Ones: Evaluating Hallucination Severity](https://arxiv.org/abs/2612.11636v1)

**作者**：Sanjana Ramprasad, Pranav Mani, Chenhao Tan 等 5 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-07

### 📄 论文摘要

Prior work on evaluating factuality in summarization has largely treated hallucinations as binary property, where content is either supported by the reference or it is not. However, modern LLMs increasingly generate summaries that go beyond the literal source, including inferences and implicatures that are only partially grounded in it. The factual severity of such content can vary widely---from benign reasonable inferences to consequential distortions, and a binary label cannot distinguish between the two. We therefore propose a framework for quantifying hallucination severity along two interpretable dimensions: implausibility (how unreasonable a span is given the source or general knowledge) and impact (its potential to mislead or cause harm if assumed true). Applying this framework to obtain annotations on model generations across domains, we find that many hallucinations are both plausible and benign, indicating that not all hallucinations are harmful. We further show that severity-aware evaluation can lead to different model rankings by favoring models that generate benign hallucinations over those producing more detrimental errors, a distinction that conventional evaluation settings fail to capture. Finally, we evaluate LLMs as judges both in detecting hallucinations and rating their severity. While LLM span detection is weak in absolute terms, their severity ratings moderately align with human judgments, suggesting they could assist with fine-grained span annotations. Using our severity framework, we further diagnose failure modes in hallucination detection: LLMs detect egregious errors more reliably than plausible errors, even when the latter are high-impact. Together, these findings argue for a shift toward severity-aware factuality evaluation. We release our dataset publicly (https://huggingface.co/datasets/srampras/hallucination-severity-annotations)

### 🤖 AI 总结

**一句话总结**：Prior work on evaluating factuality in summarization has largely treated hallucinations as binary property, where content is either supported by the reference or it is not. However, modern LLMs increa...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Many, Benign, Errors, Better, than, Few, Severe, Ones

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11636v1) | [下载PDF](https://arxiv.org/pdf/2612.11636v1.pdf)

---

## cs.CV

## [9. EVATalk: Accurate and Diverse Speech-driven 3D Facial Animation Synthesis with Empirical Variational Autoencoders](https://arxiv.org/abs/2612.11716v1)

**作者**：Ananta R. Bhattarai, Helge Rhodin, Vladislav Golyanik 等 4 位作者  
**分类**：cs.CV, cs.AI, cs.LG  
**发布时间**：2026-12-07

### 📄 论文摘要

Speech-driven 3D facial animation is a one-to-many problem. Speech largely determines the lip motion, whereas upper-face expressions and head pose vary freely. Deterministic methods cannot model this one-to-many mapping. Generative methods can, but they trade lip accuracy against sample diversity, and latency against animation quality. We propose EVATalk, which builds on the Empirical Variational Autoencoder (EVA) and samples continuous motion latents autoregressively from a learned, audio-conditioned prior. We find that a subset of our latents is largely specific to head, upper-face, or lip motion. Sampling these groups at their own temperatures, which we call latent-informed sampling, increases diversity without compromising lip accuracy. Experiments show that EVATalk reduces lip vertex error by 20% over DiffPoseTalk at similar diversity, and by 4% over ARTalk while generating 1.8$\times$ the expression diversity and 2.7$\times$ the head-pose diversity. Our streaming variant, EVATalk-RT, reduces latency 12$\times$ relative to ARTalk at the cost of 5% higher lip vertex error.

### 🤖 AI 总结

**一句话总结**：Speech-driven 3D facial animation is a one-to-many problem. Speech largely determines the lip motion, whereas upper-face expressions and head pose vary freely. Deterministic methods cannot model this ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, EVATalk, Accurate, Diverse, Speech-driven, Facial, Animation, Synthesis

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11716v1) | [下载PDF](https://arxiv.org/pdf/2612.11716v1.pdf)

---

## [10. Code Any Shape: Feedforward 3D Program Generation from a Single Image](https://arxiv.org/abs/2612.11712v1)

**作者**：Zehan Zheng, Wei Cao, Chenlong Wang 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-07

### 📄 论文摘要

Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable compositions of parametric operations and can be generated autoregressively by leveraging the priors of large language models. However, existing image-to-program methods are either restricted to mechanical CAD models or rely on iterative render-and-compare agents that incur high inference costs. To bridge this gap, we present Code-Any-Shape, a vision-language model that generates image-aligned 3D programs in a single forward pass. Specifically, we introduce GeoFunc, a unified general-purpose geometry language, and construct CAS-600K, a large-scale corpus of 617K image-3D-code triplets spanning 19.8K categories across five domains, alongside the CAS-Bench evaluation benchmark. Trained on this data via supervised fine-tuning and reinforcement learning with hierarchical execution-grounded rewards, Code-Any-Shape demonstrates strong visual-geometric alignment. Extensive experiments show that it surpasses frontier proprietary models in geometric accuracy, matches agent-based methods at roughly 200x lower cost, and achieves state-of-the-art performance on CAS-Bench and three external benchmarks.

### 🤖 AI 总结

**一句话总结**：Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable com...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, Code, Any, Shape, Feedforward, Program, Generation, Single

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11712v1) | [下载PDF](https://arxiv.org/pdf/2612.11712v1.pdf)

---

## [11. How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies](https://arxiv.org/abs/2612.11710v1)

**作者**：Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj 等 8 位作者  
**分类**：cs.CV, cs.AI, cs.LG, cs.RO  
**发布时间**：2026-12-07

### 📄 论文摘要

Test-time scaling is increasingly used to improve visual generation, yet it remains unclear how best to select and combine scaling strategies given their tradeoffs in accuracy, latency, throughput, compute cost, and visual quality. We study this question by systematically evaluating test-time strategies including sampler-depth scaling, breadth-oriented parallel sampling, step-by-step construction, iterative refinement, and hybrid breadth-depth policies for compositional text-to-image generation. Our results show that the preferred strategy depends on prompt complexity and cost assumptions: parallel sampling remains competitive for simpler prompts and high-throughput settings, while iterative refinement becomes increasingly useful as prompts require more object, spatial, numeric, and relational bindings. Surprisingly, step-by-step generation does not consistently inherit the benefits of step-by-step reasoning in language models, since early visual decisions about field of view, layout, scale, and resolution can constrain later edits. Across fixed budgets, our proposed hybrid policies often provide the strongest accuracy-cost tradeoff through combinations of exploration, construction, and refinement. With only an 8-step Qwen-Image-2.1-Turbo and Inkling 2 Mini, our best hybrid policy beats GPT-Image-2.6 (flare) in prompt adherence on GenEval2 and T2I-CoReBench, and matches Nano Banana 2 and Pro on the latter, at lower cost per prompt. Finally, we show that refinement-based scaling is bottlenecked by verifier and editor reliability, and that adaptive routing can recover much of the benefit of fixed hybrid policies at lower average cost in a proof-of-concept study on Qwen-Image. Together, our findings provide practical guidance for scaling test-time compute in visual generative models.

### 🤖 AI 总结

**一句话总结**：Test-time scaling is increasingly used to improve visual generation, yet it remains unclear how best to select and combine scaling strategies given their tradeoffs in accuracy, latency, throughput, co...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, at, How, Should, Scale, Visual, Generation, Test

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11710v1) | [下载PDF](https://arxiv.org/pdf/2612.11710v1.pdf)

---

## [12. WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild](https://arxiv.org/abs/2612.11709v1)

**作者**：Shihao Wang, Zhiyuan Qi, Xinyu Wei 等 8 位作者  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-07

### 📄 论文摘要

Driven by large-scale, multi-domain 3D data, recent monocular 3D detectors generalize across novel categories, scenes, and cameras. However, most only support simple, direct prompts (e.g., category names, points, boxes) to identify targets. Natural requests, by contrast, often specify targets implicitly: they describe objects by appearance and spatial relations, indicate them through intent, or compose multiple constraints that current detectors struggle to handle. To fill this gap, we present WorldGround3D, an any-prompt monocular 3D grounding system in-the-wild: given an image and a free-form language query, we identify all intended objects and predict their metric 3D boxes. To this end, we develop WorldGround3D-Engine to convert 3D detection annotations into referring and reasoning queries with verified target sets, constructing WorldGround3D-1M (over 1M training queries) and WorldGround3D-Bench, a 17K-query human-reviewed benchmark spanning appearance, spatial referring, intent, and compositional reasoning. Finally, we train WorldGround3D, a VLM-based model that interprets visual and language prompts and decodes the complete target set in parallel. WorldGround3D achieves leading results on WorldGround3D-Bench, outperforming the strongest baseline by 11.0 ODS. Notably, it also generalizes to conventional 3D detection: WorldGround3D remains on par with the state-of-the-art WildDet3D on Omni3D, while surpassing it on WildDet3D-Bench and in zero-shot transfer to unseen Argoverse 2 and ScanNet.

### 🤖 AI 总结

**一句话总结**：Driven by large-scale, multi-domain 3D data, recent monocular 3D detectors generalize across novel categories, scenes, and cameras. However, most only support simple, direct prompts (e.g., category na...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, WorldGround3D, Any-Prompt, Monocular, Grounding, Wild, Driven, large-scale

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11709v1) | [下载PDF](https://arxiv.org/pdf/2612.11709v1.pdf)

---

## [13. Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706v1)

**作者**：Zixiang Zhao, Yanfei Gong, Hyojun Go 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-07

### 📄 论文摘要

Generating visually appealing videos with plausible physical dynamics requires aligning distinct objectives under a limited inference budget. For conventional Best-of-N selection, one must fully generate every candidate, while reward guidance on decoded videos incurs repeated reconstruction and differentiation costs. We propose PALA (Physics-first, Aesthetics-Later Alignment), a framework that reallocates inference compute across denoising stages to efficiently align physical plausibility and visual quality. Motivated by the observation that, during denoising, structure and motion emerge before detailed appearance, PALA separates physics-based selection from aesthetic refinement. Many independent trajectories are explored but ranked and pruned early with the help of a learned surrogate function for a physics reward, derived from a latent world model. Pruning avoids completing implausible candidates, thus enabling a larger initial candidate pool under the same inference budget. PALA then applies late denoising steps with aesthetic gradients only to the best candidate trajectory, limiting interference with structure and motion. Both stages adapt reward stitching to score noisy video latents directly and avoid intermediate video decoding, while keeping the generator parameters fixed. Experiments with Wan2.2 and Cosmos3-Nano demonstrate that PALA improves both physical plausibility and aesthetic quality, while at the same time reducing inference cost. Systematic analyses further support PALA's staged alignment strategy across denoising stages.

### 🤖 AI 总结

**一句话总结**：Generating visually appealing videos with plausible physical dynamics requires aligning distinct objectives under a limited inference budget. For conventional Best-of-N selection, one must fully gener...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Physics, First, Aesthetics, Later, Efficient, Inference-Time, Reward, Alignment

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11706v1) | [下载PDF](https://arxiv.org/pdf/2612.11706v1.pdf)

---

## [14. WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702v1)

**作者**：Chaofan Luo, Zihao Yang, Wangbo Yu 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-07

### 📄 论文摘要

Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world models. Scaling this paradigm requires models to handle diverse proxy types and varying levels of detail while maintaining consistent appearance across long trajectories and repeated visits. However, existing datasets are limited in scale and cover a narrow range of proxy fidelities and modalities, with short trajectories that lack sufficient loop closures for learning long-term consistency. To address these limitations, we introduce WorldRender, a comprehensive dataset for proxy-conditioned world modeling. It pairs RGB videos with colored and white-box proxies at three levels of detail, covering diverse local revisits and long traversals in both first- and third-person views. Each sequence also includes aligned ground-truth depth, normals, optical flow, and material buffers. To improve long-horizon consistency, we also develop a geometry-guided memory mechanism that retrieves complementary historical views as references for subsequent generation. Trained on WorldRender, the resulting model produces high-quality videos and surpasses state-of-the-art closed-source models in revisit consistency. Finally, we introduce a benchmark to evaluate appearance memory across scenes and revisit intervals, enabling systematic comparisons of how well models retain generated content under proxy control.

### 🤖 AI 总结

**一句话总结**：Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world mode...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：WorldRender, Multi-Modal, Multi-Fidelity, Dataset, Proxy-Conditioned, World, Modeling, Recent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11702v1) | [下载PDF](https://arxiv.org/pdf/2612.11702v1.pdf)

---

## [15. Parallel Instance Decoding for Language-Guided Localization in Aerial Images](https://arxiv.org/abs/2612.11701v1)

**作者**：Shubham Patle, Muhammad Zaigham Zaheer, Mustansar Fiaz 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-07

### 📄 论文摘要

Earth observation (EO) localization is challenging due to large scene sizes, complex backgrounds, large variations in object scale and varying numbers of target objects. Existing remote-sensing vision-language models (RSVLMs) typically perform localization tasks, such as grounding, detection, and pointing by autoregressively generating bounding-box coordinates. As the object count increases, this step-by-step decoding becomes slow because boxes are produced one at a time and each prediction relies on earlier ones. To address this limitation, we introduce Parallel Instance Decoding (PID), a unified generative localization framework that separates instance identification from spatial localization. Given a textual reference (a class name or phrase), PID first generates a variable-length set of point addresses, with one address representing each matching object instance. It then predicts the bounding boxes for all identified instances in a single parallel decoding pass. To enable independent box prediction, we use an instance-isolated attention mask that allows each box to attend to the full image and its corresponding address while preventing attention to other boxes. Under the same training data and experimental setup, PID improves F1@0.50 over the direct-box baseline by 8.3 points on DIOR and 7.3 points on the DOTAv2 dataset, with a smaller DOTAv2 gain on test images that overlap little with the training imagery. It also reduces complete-response latency by 22.4% and 43.6%, respectively. Moreover, PID performs favorably well against general-purpose VLMs and specialized RSVLMs on grounding and pointing tasks.

### 🤖 AI 总结

**一句话总结**：Earth observation (EO) localization is challenging due to large scene sizes, complex backgrounds, large variations in object scale and varying numbers of target objects. Existing remote-sensing vision...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Parallel, Instance, Decoding, Language-Guided, Localization, Aerial, Images, Earth

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11701v1) | [下载PDF](https://arxiv.org/pdf/2612.11701v1.pdf)

---

## [16. WorldBind: Explicit Correspondence Makes 4D Composition Easy](https://arxiv.org/abs/2612.11686v1)

**作者**：Jiahan Zhang, Shaoteng Liu, Tianyu Wang 等 11 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-07

### 📄 论文摘要

4D composition places subjects from image and video references in a shared scene and controls their motion and the camera. Existing methods address these tasks with separate models. We observe that a pretrained video model renders reference appearance well but often struggles to match each region of a guidance video to the correct reference. Building on this observation, we introduce WorldBind, a single model for 4D composition that makes this correspondence explicit. Paired RGB and XYZ inputs make this correspondence explicit: RGB provides appearance, while shared world coordinates encoded as colors link guidance videos to reference images. We train the model on monocular videos alone with cross-time reprojection, which renders each guidance frame from content observed at other frames. This removes the copying shortcut and needs no authored controls or paired editing data. At inference, an LLM agent helps users author the 4D scene in Blender. One model performs six tasks, surpasses specialized methods on camera retargeting and motion editing, and outperforms standard fine-tuning with fewer training iterations. Our project website is https://worldbind.github.io/.

### 🤖 AI 总结

**一句话总结**：4D composition places subjects from image and video references in a shared scene and controls their motion and the camera. Existing methods address these tasks with separate models. We observe that a ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：4D, WorldBind, Explicit, Correspondence, Makes, Composition, Easy, places

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11686v1) | [下载PDF](https://arxiv.org/pdf/2612.11686v1.pdf)

---

## [17. QuestSeg: Learning to Ask and Answer for Reasoning Segmentation Through Self-Evolution](https://arxiv.org/abs/2612.11670v1)

**作者**：Yueyang Li, Lingyu Lyu, Deyi Ji 等 9 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-07

### 📄 论文摘要

Reasoning segmentation requires models to infer targets from implicit user intent and generate pixel-level masks, but the scarcity of high-quality annotations limits model improvement and domain transfer. To address this challenge, we propose QuestSeg, a self-evolving framework that jointly improves task generation and target localization using only unlabeled images. The Questioner learns to generate direct descriptions and moderately challenging reasoning questions for the same target, guided by a mask-consensus reward that balances localization reliability and task difficulty. The Solver learns to segment the queried targets using representative description-side masks as pseudo-supervision. Through alternating optimization, the Questioner and Solver co-evolve, progressively improving task generation and segmentation performance. Furthermore, we observe that the task generation strategy learned through general self-evolution may still deviate from the task distribution of the target domain. We therefore introduce QuestSeg-TTE, a task-aware test-time evolution method that constructs an information bank from target-domain image-question pairs. Conditioning the Questioner on this bank enables domain-relevant task generation and better-aligned pseudo-supervision, thereby facilitating more effective Solver evolution without access to ground-truth masks. Extensive experiments across diverse benchmarks demonstrate that QuestSeg achieves highly competitive performance, including 73.0% gIoU on the ReasonSeg test set without using ReasonSeg training data. QuestSeg-TTE further improves performance in specialized domains.

### 🤖 AI 总结

**一句话总结**：Reasoning segmentation requires models to infer targets from implicit user intent and generate pixel-level masks, but the scarcity of high-quality annotations limits model improvement and domain trans...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：QuestSeg, Learning, Ask, Answer, Reasoning, Segmentation, Through, Self-Evolution

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11670v1) | [下载PDF](https://arxiv.org/pdf/2612.11670v1.pdf)

---

## [18. RaSTAR: Joint Multi-Person Tracking and Interaction-Aware Activity Recognition in Motion with mmWave Radar](https://arxiv.org/abs/2612.11655v1)

**作者**：Zichao Shen, Shuai Yang, Atar Babgei 等 6 位作者  
**分类**：cs.CV, cs.HC, eess.SP  
**发布时间**：2026-12-07

### 📄 论文摘要

Multi-person activity recognition requires separating simultaneous activities, maintaining individual trajectories, and identifying participants' roles during interactions. We propose an end-to-end millimetre-wave (mmWave) radar system, RaSTAR (mmWave Radar Sensing, Tracking and Activity Recognition), for continuous person-level activity recognition of multiple moving people. From preprocessed scene-level range-azimuth and range-Doppler maps, we use persistent person queries to form a unified representation for jointly estimating each person's presence, position, radial velocity, within-sequence track ID, and activity at every frame, without explicit detection-to-track association. Causal temporal modelling tracks each person's changing activity, while frame-level person-specific annotations enable separate estimations for interacting participants, i.e., initiating and receiving roles. We collect the RaSTAR-Dataset, comprising 9 participants across 11 scenarios and 12 activity classes, with aligned frame-level, person-specific state, track ID, and activity annotations. Under trial-held-out testing, mean Position MAE is 0.082 m and Matched Activity Macro F1 is 90.81% with predictions matched to reference positions within 1.0 m. Mean HOTA and IDF1 are 91.15% and 99.38%, respectively. Participant-held-out cross-validation yields a mean Position MAE of 0.108 m and Matched Activity Macro F1 of 68.48% at the same distance threshold.

### 🤖 AI 总结

**一句话总结**：Multi-person activity recognition requires separating simultaneous activities, maintaining individual trajectories, and identifying participants' roles during interactions. We propose an end-to-end mi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RaSTAR, Joint, Multi-Person, Tracking, Interaction-Aware, Activity, Recognition, Motion

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11655v1) | [下载PDF](https://arxiv.org/pdf/2612.11655v1.pdf)

---

## [19. Towards Standardizing H&E Biomarkers with AI: A Pan-Cancer Validation of Prognostic Value in TCGA with HETA](https://arxiv.org/abs/2612.11642v1)

**作者**：Alexander Möllers, Marvin Sextro, Cornelius Böhm 等 20 位作者  
**分类**：cs.CV, cs.AI, cs.LG, q-bio.QM  
**发布时间**：2026-12-07

### 📄 论文摘要

H&E-stained slides are the basis of histopathological diagnostics and carry valuable prognostic information, yet the predominantly manual assessment of histomorphological biomarkers limits their value due to limited standardization and scalability. Pathology foundation models now enable accurate, quantitative, reproducible, and scalable AI-based tissue profiling of whole slides. However, the prognostic value of biomarkers derived from such systems has not been validated systematically across cancer types. Here, we derived six established biomarkers from the features of HETA, an AI application for comprehensive H&E tissue profiling, and evaluated them in 3,946 patients across ten cancer types from The Cancer Genome Atlas (TCGA). The biomarkers reflect immune organization and infiltration (mature tertiary lymphoid structures and stromal tumor-infiltrating lymphocytes), proliferation (mitosis), nuclear atypia (nuclear pleomorphism), hypoxia (necrosis), and vascularization (endothelial cells). The HETA-derived biomarkers reproduced established prognostic associations beyond the clinical baseline of age, sex, and stage, and were aligned with matched transcriptomic and genomic data in an orthogonal validation. Moreover, combining biomarkers improved risk stratification over individual biomarkers in many cancer types and identified potential high-risk patient subgroups. While this study focused on established prognostic biomarkers and their combinations, validated AI-based systems such as HETA profile the tumor microenvironment comprehensively on H&E, which makes them a versatile platform for the discovery of new and complex biomarkers in translational research and clinical trials, and facilitates their standardized application in clinical diagnostics.

### 🤖 AI 总结

**一句话总结**：H&E-stained slides are the basis of histopathological diagnostics and carry valuable prognostic information, yet the predominantly manual assessment of histomorphological biomarkers limits their value...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：H&E, of, Towards, Standardizing, Biomarkers, Pan-Cancer, Validation, Prognostic

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11642v1) | [下载PDF](https://arxiv.org/pdf/2612.11642v1.pdf)

---

## cs.LG

## [20. Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own](https://arxiv.org/abs/2612.11691v1)

**作者**：Liang Yue, Lekai Chen, Alvaro Velasquez 等 5 位作者  
**分类**：cs.LG, cs.AI, cs.CL  
**发布时间**：2026-12-07

### 📄 论文摘要

When one model learns from another, what crosses between them? Correct answers cannot say, because an imported answer looks like one the student already knew. A teacher's mistakes can: each is a tracer with a known owner. We follow teachers' natural mistakes through three routes of post-training (distilling the teacher's reasoning, fine-tuning on the student's own samples that reach the teacher's answers, and reinforcement learning rewarded by those answers) and test each mistake on new versions of its training problem, against a randomized twin whose label is correct. One quantity organizes the results: the probability $p$ with which the student already gives a label. We prove that imitation pulls a label with weight $1-p$, hardest where the student never gives it, while every learner that selects among the student's own samples pulls with a weight that vanishes at $p=0$. Distillation therefore imports mistakes the student never made. Selection cannot import. It entrenches the mistakes a student shares with its teacher, by blocking the correction the rest of the data would deliver, while accuracy holds or rises. Auditing the labels a student partly agrees with removes 79% of the extra wrong labels it keeps on training problems, against 21% for auditing where it disagrees, and cuts +5.0 points more on new problems under RL. Across GSM8K, MATH and code, distillation imports without a sample, while selection acts only on what the student samples.

### 🤖 AI 总结

**一句话总结**：When one model learns from another, what crosses between them? Correct answers cannot say, because an imported answer looks like one the student already knew. A teacher's mistakes can: each is a trace...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Imitation, Imports, Teacher's, Mistakes, Selection, Entrenches, Student's, Own

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11691v1) | [下载PDF](https://arxiv.org/pdf/2612.11691v1.pdf)

---

## [21. BadGNN: Multi-Class, Adaptive, and Learnable Graph Backdoor Attack](https://arxiv.org/abs/2612.11681v1)

**作者**：Md Nabi Newaz Khan, Yu Bi  
**分类**：cs.LG, cs.CR  
**发布时间**：2026-12-07

### 📄 论文摘要

Graph neural networks (GNNs) are widely deployed in high-stakes applications yet remain vulnerable to backdoor attacks that induce misclassification when a trigger is present. Early graph backdoor methods rely on both node attribute and topology modification yet overlook the structural context surrounding the target node, thereby limiting the adaptability and stealthiness of the generated triggers. Our empirical analysis shows that these limitations lead to substantial degradation in attack performance under multi-target and defense-aware scenarios. In this paper, we propose BadGNN, a unified backdoor attack framework for both node and graph classification that operates exclusively through learnable node-feature perturbations, leaving topology intact. The core of BadGNN is a novel multi-class conditional (MCC) trigger generator that combines class-conditional auxiliary graph augmentation with a graph encoder-decoder model, enabling the generation of target-aware and neighboring-context adaptive backdoor triggers across variable-sized graph structures. To further improve attack stealthiness and robustness, we design a gradient-based adaptive mask generator that selects the most attack-effective features while preserving local neighborhood similarity. Comprehensive experiments spanning eleven benchmark datasets, three victim GNN models and multiple defense pipelines demonstrate that BadGNN delivers state-of-the-art performance across diverse settings.

### 🤖 AI 总结

**一句话总结**：Graph neural networks (GNNs) are widely deployed in high-stakes applications yet remain vulnerable to backdoor attacks that induce misclassification when a trigger is present. Early graph backdoor met...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：BadGNN, Multi-Class, Adaptive, Learnable, Graph, Backdoor, Attack, neural

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11681v1) | [下载PDF](https://arxiv.org/pdf/2612.11681v1.pdf)

---

## [22. Learning One Decision Tree Across Survival Prediction Horizons](https://arxiv.org/abs/2612.11676v1)

**作者**：Pedro Chumpitaz-Flores, Oscar Miranda  
**分类**：cs.LG  
**发布时间**：2026-12-07

### 📄 论文摘要

Survival predictions are often reported at several future times, raising a practical question: can separate decision trees fitted at each prediction horizon be replaced by one small tree that uses the same subgroup definitions across horizons without substantially reducing predictive accuracy? We compare horizon-specific trees with a common-partition tree at matched per-tree size. The common tree minimizes a censoring-adjusted Brier loss and assigns each leaf a nonincreasing survival profile. Across ten right-censored datasets, held-out prediction differences are small on most datasets. The difference in minimum training loss between horizon-specific and common-partition trees varies across datasets, while imposing monotonicity adds negligible loss. Simulations further show that the predictive effect of requiring a common partition is not determined solely by whether the underlying partition changes over time. A mortgage termination application illustrates the resulting representation: one tree with a survival profile for each subgroup.

### 🤖 AI 总结

**一句话总结**：Survival predictions are often reported at several future times, raising a practical question: can separate decision trees fitted at each prediction horizon be replaced by one small tree that uses the...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Learning, One, Decision, Tree, Across, Survival, Prediction, Horizons

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11676v1) | [下载PDF](https://arxiv.org/pdf/2612.11676v1.pdf)

---

## [23. HIVE: Graph-Valued Probabilistic Latent Memory for Cooperative Multi-Agent Language Models](https://arxiv.org/abs/2612.11675v1)

**作者**：Omer Haq  
**分类**：cs.LG, cs.AI, cs.CL, stat.ML  
**发布时间**：2026-12-07

### 📄 论文摘要

Beyond scaling individual model capacity, we investigate scaling intelligence through learned organization, coordination, and collective adaptation. Multi-agent language model systems typically communicate by decoding internal representations into language and re-encoding the resulting messages. We hypothesize that a learned latent communication medium can improve this information-computation trade-off by integrating distributed evidence in a persistent representation and directly modulating agent computation. We introduce HIVE (Hierarchical Intelligence via Emergence), an architecture for collectively adaptive language models in which a persistent probabilistic latent graph assimilates distributed experience and generates distinct SALM-style adaptations of individual observation and policy networks. The graph decouples the number of latent nodes from the number of agents and permits heterogeneous backbones, directed communication and shared uncertainty. We derive the unrestricted joint law and its independent first-order, fixed-connectivity and deterministic specializations, and develop Bayesian filtering, sequential importance sampling, variational learning and joint policy optimization. Shared graph uncertainty can induce action dependence even under conditionally independent policies. HIVE provides a framework for studying distributed memory, latent communication and collective adaptation. This is an architectural and mathematical preprint; empirical evaluation is ongoing.

### 🤖 AI 总结

**一句话总结**：Beyond scaling individual model capacity, we investigate scaling intelligence through learned organization, coordination, and collective adaptation. Multi-agent language model systems typically commun...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Multi-Agent, HIVE, Graph-Valued, Probabilistic, Latent, Memory, Cooperative, Language

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11675v1) | [下载PDF](https://arxiv.org/pdf/2612.11675v1.pdf)

---

## [24. MYCELIUM: Communication-Aware Rollout for GPS-Denied Drone Search Under the Canopy](https://arxiv.org/abs/2612.11671v1)

**作者**：Liam Kenji Bray, Paxton Tran  
**分类**：cs.LG  
**发布时间**：2026-12-07

### 📄 论文摘要

Drones that fly under dense canopy to see a lost person lose satellite navigation, and foliage absorbs their radio, so searching and communicating become one decision. MYCELIUM (Mobile-relaYed Coordination of Explorers for Lost-person search In Under-canopy Missions) makes it for a team of GPS-denied searchers among the trunks and relays above the canopy, minimising the time until the person is reliably located and responders know. Until the first detection, the team learns only from misses, so a team plan's expected cost has a closed form. This makes rollout over roles, which weighs each role switch against the current roles, cheap enough to run in flight. On 12 held-out forests built from public data, with the person possibly moving, MYCELIUM is expected to find and report the person in 127 of every thousand three-hour searches, against 77 for the best lawnmower sweep; it wins on every forest and reaches the sweep's three-hour total in about half an hour. It beats teams that stay connected or meet on a schedule and is statistically level with the strongest four-searcher teams. After a weak glimpse with no link, searching on is as good as any alternative tested; transmitting at once loses finds.

### 🤖 AI 总结

**一句话总结**：Drones that fly under dense canopy to see a lost person lose satellite navigation, and foliage absorbs their radio, so searching and communicating become one decision. MYCELIUM (Mobile-relaYed Coordin...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MYCELIUM, Communication-Aware, Rollout, GPS-Denied, Drone, Search, Under, Canopy

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11671v1) | [下载PDF](https://arxiv.org/pdf/2612.11671v1.pdf)

---

## [25. PIC-VAE: A Physics-Informed Causal Variational Autoencoder for Real-Time Anomaly Detection](https://arxiv.org/abs/2612.11664v1)

**作者**：Jayanth Shreekumar, Sabine Brunswicker  
**分类**：cs.LG  
**发布时间**：2026-12-07

### 📄 论文摘要

Sparse, noisy, and unlabeled data make anomaly detection in complex physics systems a challenge. Furthermore, black-box time-series models struggle to distinguish true anomalies from expected discontinuities arising from changes in system dynamics as they do not explicitly capture the causal relationships among system variables that govern the underlying nonlinear physical mechanisms. To address this gap, we introduce PIC-VAE, a physics-informed causal generative model for real-time anomaly detection that combines a variational autoencoder with a state-space structural causal model (SCM) that encodes the functional relationship of the system's physics. Physical priors constrain latent-state dependencies, while learned nonlinear mechanisms capture unknown causal interactions and temporal evolution. A structure-aware gated propagation mechanism enables context-only reconstruction for anomaly scoring and missing-measurement recovery. \model also supports counterfactual ``what-if'' analyses for human-in-the-loop diagnosis. We evaluate PIC-VAE on real-world heavy-lift drone telemetry and the DAMADICS industrial actuator benchmark. On the drone data, we obtain lower nominal prediction errors than a fine-tuned Moirai transformer baseline. Ablations show that gated state propagation helps sustain anomaly detection under persistent corruption. On DAMADICS, we adapt the graph and retrain \model to detect annotated real-world actuator faults. These results demonstrate that the PIC-VAE framework's potential to integrate physical causal knowledge with deep generative learning for robust anomaly detection across complex cyber-physical systems.

### 🤖 AI 总结

**一句话总结**：Sparse, noisy, and unlabeled data make anomaly detection in complex physics systems a challenge. Furthermore, black-box time-series models struggle to distinguish true anomalies from expected disconti...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：PIC-VAE, Physics-Informed, Causal, Variational, Autoencoder, Real-Time, Anomaly, Detection

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11664v1) | [下载PDF](https://arxiv.org/pdf/2612.11664v1.pdf)

---

## [26. Towards a new topological stopping criterion for Neural Networks using Ricci Flow: The Gap Rule](https://arxiv.org/abs/2612.11657v1)

**作者**：Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-07

### 📄 论文摘要

Knowing when to stop the training of a neural network is an important problem in deep learning. Most early stopping methods use only loss-related metrics for the optimal stopping of a neural network. We introduce the Gap Rule, a topologically-grounded early stopping criterion for neural network training utilizing the stabilization of the Ricci Correlation. The Ricci Correlation is a scalar variable that measures the Pearson Correlation between metric tensors and Ricci curvature tensors of feature manifolds. We analyze how the Ricci Correlation stabilizes and how this stabilization process is a marker of Ricci flow through training time in the feature manifolds of a neural network. We benchmark the Gap Rule with loss-related stopping criteria such as Early Stopping and Correlation-Driven Stopping Criterion (CDSC) for the MNIST, Fashion-MNIST, and CIFAR-10 datasets. The Gap Rule achieves competitive performance with these classical methods while at the same time improves the interpretability of neural network training by enabling the visualization of the topological evolution of the feature manifolds through a single scalar variable and revealing the different phases of training. As the Gap Rule method does not need labels as input, but only a sample of test data points, it can potentially be applied on both supervised and unsupervised learning tasks, where data labels are absent, as it is a purely topological stopping criterion.

### 🤖 AI 总结

**一句话总结**：Knowing when to stop the training of a neural network is an important problem in deep learning. Most early stopping methods use only loss-related metrics for the optimal stopping of a neural network. ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Towards, new, topological, stopping, criterion, Neural, Networks, Ricci

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11657v1) | [下载PDF](https://arxiv.org/pdf/2612.11657v1.pdf)

---

## [27. Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders](https://arxiv.org/abs/2612.11630v1)

**作者**：Kazi Mahathir Rahman, Kazi Yeasir Arafat  
**分类**：cs.LG, quant-ph  
**发布时间**：2026-12-07

### 📄 论文摘要

A surface code of distance d promises to correct every set of up to t = floor((d-1)/2) faults, which is why its logical error rate falls like p^(t+1). Neural decoders are judged by average error rates, which cannot show whether they keep this promise. We check it exactly: counting a fault as one mechanism of the circuit's detector error model, we enumerate every set of one and two faults. Under circuit-level noise, the graph neural network (GNN) decoders of Lange et al. fail on 27 of 1.4 million fault pairs at d=5 and on 8 of 18.1 million at d=7, and NVIDIA's pre-decoders fail on hundreds of pairs at d=5. In direct stratified simulation, this makes the d=7 GNN worse than matching below p ~ 2.4x10^-4, about four times below the noise of today's hardware, so the requirement is forward-looking. Attacks miss such failures: on the d=5 GNN, the best of seven searches finds 81% of the failing pairs. Certified training is adversarial training whose inner maximisation is exact enumeration and whose stopping rule is the certificate. It removed every pair failure of the GNN in 5 of 5 seeds at d=5 (the full guarantee) and 3 of 3 at d=7 (pairs only; triples are not certified), and of NVIDIA's pre-decoders in 3 of 4 runs (at up to 5.5% more held-out failures). Plain fine-tuning left 30 or more failing pairs in every completed seed. At d=7 the deployable fix is a lookup guard that provably handles every set of up to three faults: with it, the released GNN has 0.50 times matching's logical error rate at p = 2x10^-4 (95% interval 0.45 to 0.55), and pair-certified training lowers this slightly (0.46 to 0.47), significantly for some seeds only. Certified training is the fix when the network must stand alone.

### 🤖 AI 总结

**一句话总结**：A surface code of distance d promises to correct every set of up to t = floor((d-1)/2) faults, which is why its logical error rate falls like p^(t+1). Neural decoders are judged by average error rates...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Certified, Training, Removes, Low-Weight, Failures, Neural, Quantum

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11630v1) | [下载PDF](https://arxiv.org/pdf/2612.11630v1.pdf)

---

## [28. Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining](https://arxiv.org/abs/2612.11626v1)

**作者**：Mohammad Jaminur Islam, Saminur Islam  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-07

### 📄 论文摘要

Offline reinforcement learning trains an agent from a fixed record of past experience. When part of that record must later be deleted, the target is the agent that retraining on the remaining data alone would produce. Retraining is expensive, so recent unlearning methods adjust the existing agent instead. Most offline agents learn a value estimate, which predicts future reward, and a policy, which selects actions. These methods lower the value of the trajectories being deleted, the forget set, and treat this decrease, which we call value suppression, as evidence that deletion is working. We ask whether value suppression is reliable evidence of deletion. We compare it with retraining on the retained data in two settings, a fixed-feature linear value model whose retained-data refit is exact, and standard deep offline reinforcement learning benchmarks. Reaching the deletion target does not require value suppression. Retraining raises the forget-set value in 127 of 352 deletion requests under the exact linear refit and in 3 of 6 deep settings. Value suppression is also not sufficient to show that behavior has changed, because we reproduce the same suppression while leaving the policy unchanged. In a larger deletion that removes 44% of the training trajectories, an existing unlearning method suppresses value about 25% more than retraining does, yet closes only 8-19% of the gap between its actions and those of the retrained agent. Training only on the retained data, with no forget-set updates, closes about 38% of that gap. Value suppression can therefore guide an unlearning method, but it does not show that the deletion target has been reached. Unlearning claims should instead be checked by comparing value estimates, actions and rollout behavior directly with agents retrained on the retained data.

### 🤖 AI 总结

**一句话总结**：Offline reinforcement learning trains an agent from a fixed record of past experience. When part of that record must later be deleted, the target is the agent that retraining on the remaining data alo...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Value, Suppression, Not, Evidence, Deletion, Auditing, Offline

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11626v1) | [下载PDF](https://arxiv.org/pdf/2612.11626v1.pdf)

---

## [29. Disentangling the causal roles of cell state and abundance in spatial omics](https://arxiv.org/abs/2612.11625v1)

**作者**：Amir Asiaee, Siyuan Ma, Hirak Sarkar  
**分类**：cs.LG, q-bio.QM, stat.ME  
**发布时间**：2026-12-07

### 📄 论文摘要

Spatial omics links neighboring cells to molecular responses, but prevailing analyses conflate neighborhood composition with cellular activity. We introduce SpatialCausal, an open-source framework for spatial transcriptomics, protein imaging, and RNA-protein co-assays that distinguishes changes in neighboring-cell state at fixed composition from replacement of one cell type by another. It combines spatially buffered cross-fitting, block-aware uncertainty, overlap diagnostics, contamination controls, and held-out spatial CRISPR validation. Across 2,000 simulations on real tissue geometries, spatial-block standard errors reduced clustering-induced false positives from 70.8% to 10.4%, and scoring 15-75 um outer-ring neighbors reduced bleed-induced calls from 100% to 7.6%. In human renal, breast, and colorectal tumors, neighboring T-cell activity tracked epithelial antigen-presentation and checkpoint markers more consistently than T-cell abundance, including IDO-1 in 21 of 23 evaluable colorectal patients. SpatialCausal provides a reproducible workflow for separating interpretable neighborhood associations from spatial artifacts while making support, bleed, and single-slide identifiability limits explicit.

### 🤖 AI 总结

**一句话总结**：Spatial omics links neighboring cells to molecular responses, but prevailing analyses conflate neighborhood composition with cellular activity. We introduce SpatialCausal, an open-source framework for...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Disentangling, causal, roles, cell, state, abundance, spatial

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11625v1) | [下载PDF](https://arxiv.org/pdf/2612.11625v1.pdf)

---

## [30. Interpretable Multimodal Data Fusion via Optimal Transport Alignment and Feature Graph Embedding](https://arxiv.org/abs/2612.11624v1)

**作者**：Tiantian Yang  
**分类**：cs.LG, stat.ME, stat.ML  
**发布时间**：2026-12-07

### 📄 论文摘要

Integrating heterogeneous modalities can improve prediction by combining complementary information, but unequal feature dimensions and complex dependencies complicate the construction of informative and interpretable representations. We propose the Optimal Transport Feature Graph Network (OT-FGNet), an interpretable multimodal data fusion framework for prediction from heterogeneous modalities measured on matched subjects. The framework uses normalized feature-level optimal transport to align non-reference modalities to a common reference, constructs a joint directed weighted feature graph using XGBoost, and learns a graph-embedded feature representation, followed by a residual deep feedforward network for prediction. We establish convex combination and range preservation properties of the alignment and, under uniform feature masses, sample-wise mean preservation and contraction under convex functions, including variance contraction across features. A transport-based attribution procedure maps aligned-feature importance back to the original variables while conserving total importance within each modality. Experiments on three multi-omics cancer classification datasets demonstrate the overall predictive advantages of OT-FGNet over representative existing methods. Ablation studies support the contributions of the framework components, with the complete model achieving the highest mean accuracy among the evaluated ablation variants across all three datasets. Sensitivity analyses further support the use of absolute cosine cost and moderate entropy regularization. OT-FGNet connects mathematically characterized feature alignment, supervised graph learning, deep neural prediction, and interpretation in the original feature spaces.

### 🤖 AI 总结

**一句话总结**：Integrating heterogeneous modalities can improve prediction by combining complementary information, but unequal feature dimensions and complex dependencies complicate the construction of informative a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Interpretable, Multimodal, Data, Fusion, via, Optimal, Transport, Alignment

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.11624v1) | [下载PDF](https://arxiv.org/pdf/2612.11624v1.pdf)

---

