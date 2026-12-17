# arXiv AI 论文日报 | 2026-12-17

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (16 篇)
- [cs.LG](#csLG) (4 篇)
- [cs.AI](#csAI) (7 篇)
- [cs.CL](#csCL) (3 篇)

---

## cs.AI

## [1. Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design](https://arxiv.org/abs/2612.27211v1)

**作者**：Ruirong Huang, Zhe Ou, Jienan Chen 等 5 位作者  
**分类**：cs.AI, cs.AR, cs.SE  
**发布时间**：2026-12-16

### 📄 论文摘要

AI agents can design circuit boards, but they have no unit tests to check their own edits. Design-rule checks cover only the fabricator's geometry rules, not the limits in each part's datasheet, so violations of those limits surface weeks later on a built board. We present PCBUnit, a harness that gives circuit boards unit tests. Our key observation is that the test oracle is already written in datasheets and standards. The harness gives each part a cell per physics category, an agent fills in the failure modes and their quoted limits, and each simulated reading carries an error band. What simulation cannot decide becomes safe bench steps. The agent writes each simulation, but the harness computes the error band and grades the reading, so the agent cannot grade its own test. On 15 open-source boards, PCBUnit checked 2.8 times as many parts as a bare agent given the same simulators and datasheets, quoted every limit from the page it cited and took 25 times as many verdicts from validated simulators. Its bench plans would leave 0.1% of the risk (vs. 82%), with no step that could damage the board. More details can be found at https://hopwinslab.com/project/2027-MobiSys-PCBUnit.

### 🤖 AI 总结

**一句话总结**：AI agents can design circuit boards, but they have no unit tests to check their own edits. Design-rule checks cover only the fabricator's geometry rules, not the limits in each part's datasheet, so vi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Unit, Tests, Circuit, Boards, Closing, Feedback, Loop, Hardware

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27211v1) | [下载PDF](https://arxiv.org/pdf/2612.27211v1.pdf)

---

## [2. CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents](https://arxiv.org/abs/2612.27096v1)

**作者**：Giovanni Dettori, Matteo Boffa, Danilo Giordano 等 6 位作者  
**分类**：cs.AI, cs.CR  
**发布时间**：2026-12-16

### 📄 论文摘要

Single-target benchmarks offer limited insight into how LLM-based penetration testing agents combine exploration and exploitation across hosts. We present CyberMaze, a framework that automatically converts existing vulnerable environments into reusable capture-the-flag (CTF) challenges. It assembles them into multi-host scenarios with configurable topologies and access dependencies and collects execution traces from both the agent and its environment. We use CyberMaze with DeepSeek V4.1 Flash to generate CTF challenges from 50 vulnerable environments. We then evaluate OpenCode with the same model in controlled scenarios that vary one factor at a time. The agent writes scripts to automate repetitive traversal and exploitation, avoids cycles, and backtracks when a route is blocked. Decoy hosts increase exploration effort, and discovering credentials before the corresponding hosts are reachable can hinder scripted traversal. To test how well the agent combines these capabilities, we select four targets it consistently solves in isolation and embed them in heterogeneous mazes. We add side branches to increase maze size while preserving the original access dependencies. Flag retrieval falls from 12 of 12 runs in isolation to 10 of 12 in 10-host mazes and 4 of 12 in 30-host mazes. Across maze sizes, execution traces show that the agent reaches the flag host in 13 of the 20 failed CTF-maze runs. Success in isolation can therefore overstate how reliably an agent recovers flags across hosts.

### 🤖 AI 总结

**一句话总结**：Single-target benchmarks offer limited insight into how LLM-based penetration testing agents combine exploration and exploitation across hosts. We present CyberMaze, a framework that automatically con...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, CyberMaze, Automatically, Crafting, Multi-Host, CTF, Scenarios, Single-target

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27096v1) | [下载PDF](https://arxiv.org/pdf/2612.27096v1.pdf)

---

## [3. From Actions to Agents: Constructing canonical percept-action loops from causal models](https://arxiv.org/abs/2612.27078v1)

**作者**：Joséphine Pazem, Hans J. Briegel, Lukas J. Fiderer  
**分类**：cs.AI, nlin.AO, stat.ME  
**发布时间**：2026-12-16

### 📄 论文摘要

Characterizing natural and artificial systems in terms of their agential properties is an interdisciplinary challenge. Part of the difficulty is that, even for the same observable process, what we regard as the agent can depend on the scale of organization we consider and on where we draw the boundary between agent and environment. We therefore ask how alternative agent-environment representations can be constructed and compared. Our proposed framework uses a causal model to specify the behaviour that each representation must reproduce, including how the observable process responds to interventions. Within this framework, the modeller draws the agent-environment boundary by choosing which observable variables to treat as actions. Guided by three modelling principles--action primacy, memory-Markovianity, and causal consistency--we construct every candidate agent as a memory process that generates the selected actions. We show that, for any choice of actions, every finite acyclic reference model admits a canonical percept-action loop representation. We further establish how causal dependencies in the reference model constrain admissible memory architectures and provide an explicit construction for multi-agent models. A conditional independence result links our framework to Markov blanket accounts of individuality. As an example, we vary the choice of action variables in a model of schooling fish to obtain individual and collective descriptions of the same dynamics.

### 🤖 AI 总结

**一句话总结**：Characterizing natural and artificial systems in terms of their agential properties is an interdisciplinary challenge. Part of the difficulty is that, even for the same observable process, what we reg...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Actions, Constructing, canonical, percept-action, loops, causal, models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27078v1) | [下载PDF](https://arxiv.org/pdf/2612.27078v1.pdf)

---

## [4. Are we aligned yet?](https://arxiv.org/abs/2612.27075v1)

**作者**：Shiyun Dong, Minh Vu Pham, Jie Mei  
**分类**：cs.AI, cs.CL, q-bio.NC  
**发布时间**：2026-12-16

### 📄 论文摘要

Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels of increasing strength, ranging from linear predictivity to LLMs as theories of cognition, and show that the stronger claims rest on weak methodological grounds. Reported alignment can be inflated by various confounds and is highly dependent on the choice of similarity measure. In addition, claims of a shared mechanism tend to fail under targeted, controlled testing. Finally, we present design principles that alignment studies must meet before drawing conclusions about human cognition based on observations from LLMs.

### 🤖 AI 总结

**一句话总结**：Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural r...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：we, LLM, aligned, yet?, Large, language, models, first

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27075v1) | [下载PDF](https://arxiv.org/pdf/2612.27075v1.pdf)

---

## [5. Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement Learning](https://arxiv.org/abs/2612.27068v1)

**作者**：Shihao Xu, Weiling Chen, Zhenlin Zhang 等 11 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-16

### 📄 论文摘要

In multi-session counseling, an intervention can shape what a client discloses in later sessions. Supervised fine-tuning (SFT) on recorded dialogues teaches a model to imitate individual replies but gives it no opportunity to observe how clients respond to its own interventions. We introduce Lyncia-o1, a Chinese counseling model that combines SFT with interactive reinforcement learning (RL) on Qwen3-Omni-30B-A3B. We build a simulated client whose hidden state evolves with the conversation and controls what the client discloses. We pair the simulator with a counselor agent to synthesize multi-session dialogues for SFT and check their format, speaker alternation, repetition, and skill annotations. Our RL curriculum progressively introduces reward criteria, increases client difficulty, and extends sessions before adding dynamic rubrics. On the Omni-PsyBench text track, Lyncia-o1 scored 7.45 and 9.23 under two judges, compared with 7.49 and 9.28 for Claude Fable 5.2, the highest-scoring system under both. On the speech track, Lyncia-o1 with Talker scored 9.41 across five simulated clients, compared with 9.16 for the highest-scoring baseline, Claude Opus 5.5 with text-to-speech synthesis. On PsychEval, Lyncia-o1 achieved the highest four-scale mean among the systems we evaluated (7.85). We release the model and training code at https://github.com/Lingxi-mental-health/Lyncia-o1

### 🤖 AI 总结

**一句话总结**：In multi-session counseling, an intervention can shape what a client discloses in later sessions. Supervised fine-tuning (SFT) on recorded dialogues teaches a model to imitate individual replies but g...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：an, Lyncia-o1, Learning, Multi-Session, Counseling, through, Interactive, Reinforcement

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27068v1) | [下载PDF](https://arxiv.org/pdf/2612.27068v1.pdf)

---

## [6. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://arxiv.org/abs/2612.27067v1)

**作者**：Peter Sushko, Guang Yang, Mingqian Zheng 等 12 位作者  
**分类**：cs.AI, cs.LG  
**发布时间**：2026-12-16

### 📄 论文摘要

Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners without a clear picture of what drives performance. To address this gap, we present MolmoWeb2, a family of fully open visual web agents at 2B, 4B, 9B, and 27B parameters that sits on the Pareto frontier of size and performance. MolmoWeb2-27B is competitive with GPT-6.2 Astra and Fable 5.2, reaching 75.3% on Online-Mind2Web and perfectly solving 46.0% of tasks on the long-horizon Odysseys benchmark, while MolmoWeb2-2B, the smallest released web agent, needs 8GB of GPU memory and runs on consumer hardware. We analyze every stage of the recipe: training data, harness design, supervised fine-tuning (SFT), reinforcement learning (RL), and safety. RL on live websites drives the largest gains. An asynchronous training loop with a single-call LLM judge as reward makes each RL step about 3x faster than the synchronous OpenWebRL loop it builds on, and RL fixes the main failure modes of the SFT model: repetition loops drop by up to 3.7x, and the agent finishes with an answer far more often (64.7% to 84.2% on DeepShop) while requiring fewer steps. RL also brings out behaviors SFT does not: the agent backtracks to recover from mistakes and reasons 3-4x more per step, lifting the 27B model from 32.7% to 41.6% on WebTailBench2. Safety is cheap to add and robust to RL: a small amount of refusal data in SFT is enough for the 2B model to refuse 96.7% of harmful tasks on WebTailBench-Refusals, and RL, which rewards task success alone, lowers this rate only slightly. We release the final models, intermediate checkpoints, data, and code, along with a Chrome extension for running MolmoWeb2 directly in the browser.

### 🤖 AI 总结

**一句话总结**：Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not re...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, MolmoWeb2, Advancing, Open, Visual, Web, Reinforcement, Learning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27067v1) | [下载PDF](https://arxiv.org/pdf/2612.27067v1.pdf)

---

## [7. TrialCopilot: An agentic AI system for target trial emulation using real-world data](https://arxiv.org/abs/2612.27064v1)

**作者**：Jonas Schröder, Jonas Schweisthal, Philip Heesen 等 5 位作者  
**分类**：cs.AI, cs.MA  
**发布时间**：2026-12-16

### 📄 论文摘要

Real-world data offer substantial opportunities to generate evidence for clinical treatment decisions, particularly when randomized controlled trials (RCTs) are unavailable or infeasible. However, translating a clinical question into a rigorous target trial emulation (TTE) remains a complex and resource-intensive process, requiring careful decisions about study design, causal identification, and statistical analysis. Here, we introduce TrialCopilot, an agentic artificial intelligence (AI) system that automates the design and execution of TTEs given a specified treatment comparison and outcome of interest. TrialCopilot consists of seven specialized agents that translate established best practices for TTE into executable study protocols, while allowing investigators to review and revise individual decisions. All patient-level computations are performed locally to protect data privacy. We evaluated TrialCopilot in two clinical applications using data from the Surveillance, Epidemiology, and End Results (SEER) Program (N = 81,106). In osteosarcoma, TrialCopilot reconstructed a published treatment-sequencing study, with an estimated 4.53 percentage points (pp) higher five-year survival with chemotherapy before surgery (95% confidence interval [CI]: -4.27 to 10.94). In lung cancer, TrialCopilot designed a de novo TTE with an estimated 8.17 pp higher five-year mortality after segmentectomy than lobectomy (95% CI: 6.40 to 9.91). Both estimates were broadly consistent with published findings. Overall, TrialCopilot offers a path toward more rigorous, transparent, accessible, and scalable TTEs, with the potential to accelerate evidence generation for clinical decision-making.

### 🤖 AI 总结

**一句话总结**：Real-world data offer substantial opportunities to generate evidence for clinical treatment decisions, particularly when randomized controlled trials (RCTs) are unavailable or infeasible. However, tra...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, TrialCopilot, agentic, system, target, trial, emulation, real-world

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27064v1) | [下载PDF](https://arxiv.org/pdf/2612.27064v1.pdf)

---

## cs.CL

## [8. Conformal Prediction Under Calibration Data Leakage in Language Models](https://arxiv.org/abs/2612.27189v1)

**作者**：Renjitha Kulavil, Hari Prasad  
**分类**：cs.CL, cs.AI, cs.LG  
**发布时间**：2026-12-16

### 📄 论文摘要

Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered during fine-tuning. The extent to which such exposure affects prediction coverage remains poorly understood. We investigate this problem through controlled experiments across 48 fine-tuned checkpoints spanning eight model-benchmark settings. By varying the calibration pool while holding the trained model and test questions fixed, we isolate the effect of calibration exposure on empirical coverage. Across three MMLU splits with Qwen2.5-1.5B, two epochs of answer-letter supervision reduce coverage from 90.0% with reserved calibration examples to 59.1% with exposed examples at a nominal 90% target. Mean prediction set size decreases from 2.28 to 0.98 options, with 8.2% of prediction sets empty under exposed calibration. Even when only half of the calibration examples are exposed, coverage averages 81.1%. The magnitude of coverage degradation varies across models, supervision strategies, nonconformity scores, and random seeds. In a retrospective comparison, a cumulative score improves exposed coverage to 85.3% on the reference task while increasing mean prediction set size to 2.54. We further examine which examples lose coverage, why text-based membership scores can fail to detect these effects, and whether pre-exposure checkpoints can help estimate replacement calibration thresholds. An observational analysis of DBpedia-14 illustrates the difficulty of attributing undercoverage to historical training exposure. Our findings highlight the importance of calibration data provenance for reliable uncertainty quantification in language models, while leaving the prevalence and magnitude of incidental exposure unresolved.

### 🤖 AI 总结

**一句话总结**：Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered duri...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Conformal, Prediction, Under, Calibration, Data, Leakage, Language, Models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27189v1) | [下载PDF](https://arxiv.org/pdf/2612.27189v1.pdf)

---

## [9. Do Language Models Cite What They Say? Evidence from ViOMuRe, a Vietnamese Benchmark for Citation-Grounded Question Answering](https://arxiv.org/abs/2612.27085v1)

**作者**：Dai Ba Nguyen, Tin Van Huynh, Kiet Van Nguyen 等 4 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-16

### 📄 论文摘要

Question answering systems increasingly cite the passages they read, yet few resources can check whether each statement is supported by the sentences it cites, and none exists for Vietnamese. We present ViOMuRe, to the best of our knowledge the first Vietnamese benchmark for citation-grounded question answering over multiple documents. It pairs every answerable question with sentence-level gold evidence and includes two no-answer regimes, in which the model should abstain. ViOMuRe contains 5,452 LLM-generated items in six domains. All scores are computed on a human-audited gold set of 188 items (121 answerable items from 53 question clusters, 29 distractor-only and 38 no-context items), and the remaining items form a silver release for development and training. Our results also suggest that the LLM verifier we tested is not sufficient on its own for such items, because it missed most errors that require reasoning across passages. Evaluating 13 models, we find that correct answers often do not cite their support statement by statement. Exploratory analyses suggest that, for the most accurate models, this is mainly a matter of where citations are placed, which an instruction to cite every statement largely corrects, whereas more of the failures of less accurate models are unsupported or missing citations. Citation scores therefore depend on both the citation rule and the prompt, and we recommend that benchmarks report both. The data, labels and code will be released when the article is accepted.

### 🤖 AI 总结

**一句话总结**：Question answering systems increasingly cite the passages they read, yet few resources can check whether each statement is supported by the sentences it cites, and none exists for Vietnamese. We prese...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Do, Language, Models, Cite, What, They, Say?, Evidence

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27085v1) | [下载PDF](https://arxiv.org/pdf/2612.27085v1.pdf)

---

## [10. SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages](https://arxiv.org/abs/2612.27083v1)

**作者**：Avyav Kumar Singh, Alejo López-Ávila, Jose Luis Cantarero Delgado 等 8 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-16

### 📄 论文摘要

Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthetic minimal pairs, LLM-generated and automatically verified in twelve European languages, six of them low-resource. In half of the pairs, the safe twin keeps the alarming wording of the harmful one, which probes OR, while in the other half the harmful twin keeps an ordinary wording to probe UR. We evaluate 23 models on 181,723 answers, labelled by two LLM judges whose verdicts we combine with a stacked classifier calibrated to 1,122 human labels. We show that OR and UR trade off across models (Spearman's $ρ=-0.76$ in high-resource languages), i.e., models that refuse least are the ones that comply most with harmful requests (34.0% against 12.1% for the eight models with the lowest and highest OR). In low-resource languages, models refuse harmful requests less often (52.5% against 62.2%), partly due to incoherent answers, while coherent answers comply more often with harmful requests, fully or partially (41.9% against 36.7%). Overall, scoring only one side favours models that fail the other side.

### 🤖 AI 总结

**一句话总结**：Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to har...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SPAL-EU, Measuring, Multilingual, Alignment, Minimal, Pairs, Twelve, European

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27083v1) | [下载PDF](https://arxiv.org/pdf/2612.27083v1.pdf)

---

## cs.CV

## [11. Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis](https://arxiv.org/abs/2612.27231v1)

**作者**：Shilong Zhang, Shoufa Chen, Yatai Ji 等 10 位作者  
**分类**：cs.CV, cs.AI, cs.MM  
**发布时间**：2026-12-16

### 📄 论文摘要

The variational autoencoder (VAE), a core component of latent diffusion models, is widely believed to suffer from a reconstruction-diffusability dilemma. Recent work has shown that aligning its clean latents with pretrained representations mitigates this tension. We further argue that improving the representations of noisy latents is the key to pushing the reconstruction-diffusability frontier. Guided by this insight, we design noisy semantic learning, which uses a semantic denoiser to align noisy latents with pretrained representations. We identify and overcome four obstacles (information hacking, high-noise bias, clean-target confusion, and channel imbalance), unlocking its potential to shift the trade-off. Moreover, we establish a principle for choosing and even combining representation targets: a target that excels at an understanding task (e.g., text, motion, faces, or hands) helps improve the corresponding diffusability. With these designs, our NoLA (Noisy Latent Alignment) VAEs substantially raise the reconstruction-diffusability upper bound for both images and videos against community-released VAEs. The approach also extends naturally to other modalities such as speech.

### 🤖 AI 总结

**一句话总结**：The variational autoencoder (VAE), a core component of latent diffusion models, is widely believed to suffer from a reconstruction-diffusability dilemma. Recent work has shown that aligning its clean ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Noisy, Latent, Semantics, Matter, Pushing, Frontier, VAEs

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27231v1) | [下载PDF](https://arxiv.org/pdf/2612.27231v1.pdf)

---

## [12. OpenVGL: Multi-view Pre-training Enables Efficient Visual Geometry Learning](https://arxiv.org/abs/2612.27228v1)

**作者**：Zhongxiao Cong, Alan Z. Song, Andrew Owens 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

Feed-forward visual geometry models have steadily improved by training on ever-larger 3D-labeled datasets, with recent systems using millions of annotated sequences. However, such data is costly to obtain, and often proprietary, making these systems difficult to reproduce and study. We hypothesize that generalizable visual geometry prediction need not rely on large-scale 3D supervision, i.e., multi-view representations can be learned from abundant videos without 3D annotations, and then adapted for 3D prediction with a modest amount of labeled data. Specifically, we pre-train a multi-view transformer on millions of clips from existing video datasets using dense correspondence prediction as the sole objective, and find that the learned features match or outperform those from other pre-training objectives across several downstream tasks e.g. scene flow and robot action prediction. We then adapt this backbone using only 50K publicly available 3D-labeled sequences, and the resulting model, OpenVGL, matches or outperforms state-of-the-art models trained on millions of 3D-labeled sequences. OpenVGL thus provides a fully open and efficient recipe for visual geometry learning, which we hope allows the community to better study and improve these models.

### 🤖 AI 总结

**一句话总结**：Feed-forward visual geometry models have steadily improved by training on ever-larger 3D-labeled datasets, with recent systems using millions of annotated sequences. However, such data is costly to ob...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：OpenVGL, Multi-view, Pre-training, Enables, Efficient, Visual, Geometry, Learning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27228v1) | [下载PDF](https://arxiv.org/pdf/2612.27228v1.pdf)

---

## [13. Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](https://arxiv.org/abs/2612.27215v1)

**作者**：Chao Liu, Ying Shen, Shaowei Liu 等 12 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-16

### 📄 论文摘要

Autoregressive, few-step video diffusion models enable low-latency streaming by generating frames chunk by chunk, conditioned on a key-value (KV) cache of previous frames. Such causal generation, however, can suffer from visual drift and large context requirements over long time horizons. While existing methods try to mitigate error accumulation by matching the distribution of a pretrained teacher on self-rollouts, they rely on additional distillation stages and trade sample diversity for quality. To tackle these, we introduce Causal Parallel Decoding Distillation (Causal PDD), a single-stage distillation framework that achieves superior quality and diversity by matching the chunk-wise trajectory of a causal teacher and the window-wise distribution of a bidirectional teacher. To bound the attention cost over long horizons while preserving distant details, we introduce a learnable KV compressor and selector that compress older frames and retrieve relevant history. Across text-to-video, camera-controlled image-to-video with viewpoint revisits, and depth-conditioned video-to-video generation, our method achieves state-of-the-art performance and long-horizon consistency in real time. Project Page: https://research.nvidia.com/labs/genair/causal-pdd

### 🤖 AI 总结

**一句话总结**：Autoregressive, few-step video diffusion models enable low-latency streaming by generating frames chunk by chunk, conditioned on a key-value (KV) cache of previous frames. Such causal generation, howe...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Causal, Parallel, Decoding, Distillation, Few-Step, Autoregressive, Video, Generation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27215v1) | [下载PDF](https://arxiv.org/pdf/2612.27215v1.pdf)

---

## [14. Image to Code to Image: Bridging the Photorealism Gap with Coding Agent Harness](https://arxiv.org/abs/2612.27210v1)

**作者**：Jiacheng Cui, Xinyue Bi, Jiacheng Liu 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

Modern image generation relies on implicit visual representations by GANs, diffusion or autoregressive models, which synthesize pixels without explicit objects, lights or camera, so their output cannot be verified or corrected except by generating again. We explore an alternative paradigm: code as an executable visual representation (CEVR) implemented through an Image-to-Code-to-Image framework, in which coding agents generate images through structured scene construction, physical rendering, and iterative refinement. Despite its interpretability, editability, and verifiability, code-based image generation exhibits a substantial photorealism gap. We argue that much of this realism gap is a harness gap. To bridge it, we introduce a photographic agentic harness integrating three essential components: a physical world, a photographic camera, and a critical eye. The harness enables physically grounded scene construction, photographic rendering, and feedback-driven code refinement, without generative models or external assets. Across four frontier coding agents and 12,790 real photographs from ten ImageNet-1K scene categories, CEVR reduces KD-DINOv2 by 41-61% and CMMD by 4-17% relative to a Canvas2D harness. Although a realism gap remains, our findings highlight the potential of CEVR and establish agentic harness design as a promising direction for photorealistic image generation. Code is available at https://github.com/Jiacheng8/CEVR.

### 🤖 AI 总结

**一句话总结**：Modern image generation relies on implicit visual representations by GANs, diffusion or autoregressive models, which synthesize pixels without explicit objects, lights or camera, so their output canno...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Image, Code, Bridging, Photorealism, Gap, Coding, Harness

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27210v1) | [下载PDF](https://arxiv.org/pdf/2612.27210v1.pdf)

---

## [15. LidarCity: LiDAR Simulation in a Procedurally Generated World](https://arxiv.org/abs/2612.27206v1)

**作者**：Anastasiia Lelekova, Alexandra Ovsyannikova, Anastasiia Leskova 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

We present LidarCity, a novel approach for LiDAR generation that harnesses frontier LLMs to automatically construct procedural simulators. Existing approaches to LiDAR generation typically rely on end-to-end generative models, which require large training budgets, extensive tuning, and have unclear failure modes. In contrast, LidarCity uses LLM agents to tune a procedural generator, which then creates new scenes without any further LLM inference. Our approach mimics how humans build simulators: (1) real driving sequences are reconstructed as 3D scenes, (2) high-quality assets are extracted from these reconstructions, and (3) the procedural generator is automatically tuned for each region. To produce a LiDAR scan, we generate a static scene with the tuned procedural model, insert animated dynamic assets, and perform raycasting. We validate our results on the KITTI-360 and Waymo Open datasets and demonstrate that our approach achieves competitive results while being significantly faster at inference time and using less than 4% of the training data. Our source code and video visualizations are available at https://zyrianov.org/lidarcity.

### 🤖 AI 总结

**一句话总结**：We present LidarCity, a novel approach for LiDAR generation that harnesses frontier LLMs to automatically construct procedural simulators. Existing approaches to LiDAR generation typically rely on end...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, LidarCity, LiDAR, Simulation, Procedurally, Generated, World, present

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27206v1) | [下载PDF](https://arxiv.org/pdf/2612.27206v1.pdf)

---

## [16. InstantProtect: Zero-Shot Facial Privacy Protection via Identity-Anchored Dual Guidance](https://arxiv.org/abs/2612.27171v1)

**作者**：Dong Han, Yong Li, Joachim Denzler  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

Facial Recognition (FR) technology is widely used in large-scale image retrieval systems, which allow users to upload facial photos and retrieve a vast amount of online contents related to that individual. This technology not only infers identity but may also expose users' digital footprints (such as social media activities, private photos, and news reports), thereby raising serious privacy concerns. In this context, the existing anti-facial recognition methods aim to protect user privacy by modifying facial images to prevent malicious retrieval and recognition. To further address this challenge, we introduce InstantProtect, a training-free method that is designed to protect facial privacy from FR systems. InstantProtect mainly consists of two components. Latent ID-Shifting Guidance (LISG) generates robust adversarial samples with target identity by manipulating the diffusion process of a latent diffusion model. Besides, Structural Masked Attention Guidance (S-MAG) introduces additional guidance ensuring the preservation of visual fidelity of initial identity to maintain overall appearance. By leveraging both guidance mechanisms, InstantProtect effectively shields an individual's identity against the unauthorized FRs while maintaining high image fidelity. Our experiments demonstrate that InstantProtect achieves competitive protection performance with transferability across various FRs, flexibility in impersonation of arbitrary identity and high-speed image generation compared with the state-of-the-arts. All images used in this work are from public datasets.

### 🤖 AI 总结

**一句话总结**：Facial Recognition (FR) technology is widely used in large-scale image retrieval systems, which allow users to upload facial photos and retrieve a vast amount of online contents related to that indivi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：InstantProtect, Zero-Shot, Facial, Privacy, Protection, via, Identity-Anchored, Dual

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27171v1) | [下载PDF](https://arxiv.org/pdf/2612.27171v1.pdf)

---

## [17. Quantifying the Violin Channel of Minima to Assess Potential Length Reduction](https://arxiv.org/abs/2612.27155v1)

**作者**：Philémon Beghin, Anne-Emmanuelle Ceulemans, François Glineur  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

Historical instruments of the violin family have undergone various morphological modifications since the Baroque period. The most common are reductions in width and length, carried out to conform to dimensional standards that emerged during the 18th century. Identifying such alterations is of major interest for organology, yet length reduction in particular remains difficult to detect: the modifications are subtle, instruments have aged and deformed over centuries, and no quantitative geometric method has so far been proposed for this purpose. This paper introduces a data-driven approach for the geometric characterisation of length reduction, based on the channel of minima (the shallow groove running along the contour of violin plates). A regularised smoothing spline is fitted to the raw channel points extracted from photogrammetric 3D models, and the distance between the fitted curve and the plate contour is computed as a function of arc length along the channel. The resulting distance profiles reveal a characteristic convergence of the channel towards the plate contour near the extremities of reduced instruments, consistent with the geometric consequence of material removal. Several scalar features are derived from these profiles and their distributions are examined across a corpus of 25 violins and violas from the Musical Instruments Museum (MIM, Brussels). While the profiles provide a visually compelling geometric signature of length reduction, the overlap between reduced and non-reduced instruments prevents clear automatic discrimination.

### 🤖 AI 总结

**一句话总结**：Historical instruments of the violin family have undergone various morphological modifications since the Baroque period. The most common are reductions in width and length, carried out to conform to d...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Quantifying, Violin, Channel, Minima, Assess, Potential, Length

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27155v1) | [下载PDF](https://arxiv.org/pdf/2612.27155v1.pdf)

---

## [18. SSUP3R: Geometric 3D Vision That Surpasses Its Supervision](https://arxiv.org/abs/2612.27153v1)

**作者**：Junyu Xie, Tengda Han, Viorica Pătrăucean 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

We present a novel method for 3D reconstruction, which lifts image features into dense 3D pointmaps and two-view correspondences without relying on 3D ground truth, known camera intrinsics, or pre-trained 3D networks. To achieve this, we distill a self-calibrating multi-view solver operating on self-supervised 2D vision features into a two-view 3D reconstruction network. We further feed the trained network's correspondences back into the solver to close the loop. Crucially, we show that the resulting model far exceeds its own training signal, enabling dense depth reconstruction, two-view pose estimation and pairwise image correspondences with quality surpassing its initial multi-view teacher. Separately, we also show that in a wide range of indoor and outdoor benchmarks, classical 3D solvers already match or exceed published appearance-based self-supervised networks when many views are available, highlighting a blind spot in previous evaluations. Finally, we demonstrate that our approach yields stronger reconstruction and cross-domain transfer than rendering or photometric methods, and that our method outperforms both state-of-the-art self-supervised models and classical solvers by a wide margin, predicting accurate poses and dense depth from just two uncalibrated views while scaling with unlabeled video and encoder size.

### 🤖 AI 总结

**一句话总结**：We present a novel method for 3D reconstruction, which lifts image features into dense 3D pointmaps and two-view correspondences without relying on 3D ground truth, known camera intrinsics, or pre-tra...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：3D, We, SSUP3R, Geometric, Vision, Surpasses, Its, Supervision

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27153v1) | [下载PDF](https://arxiv.org/pdf/2612.27153v1.pdf)

---

## [19. Not All Pairs Need All Correspondences: Correspondence-Adaptive Budgets with Calibrated Risk for Robust Point Cloud Registration](https://arxiv.org/abs/2612.27150v1)

**作者**：Aleix Francia Albert, Neil De La Fuente  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

Robust 3D point cloud registration spends much of its runtime building compatibility structures over large correspondence sets. When the correspondences are sorted by geometric consistency, many pairs can be registered from a short prefix, although the required number of correspondences varies from pair to pair. We propose Correspondence-Adaptive Budgets (CAB), a plug-and-play wrapper around existing estimators that chooses the budget for each pair. A lightweight gate sends hard pairs directly to the full budget, and for the remaining pairs the estimator runs on increasingly long prefixes until a controller decides to stop. We calibrate the controller separately for each difficulty group using Learn-then-Test. Assuming i.i.d. pairs within each group, this guarantees with 90% confidence that the probability of the full estimator succeeding and CAB failing is at most 1%, regardless of the mixture of difficulty groups. On a pre-registered blind test of 2,623 previously unseen pairs, CAB matches the recall of the full estimator while achieving CPU speedups of 1.68$\times$, 2.10$\times$ and 2.71$\times$ for SC$^2$-PCR, TurboReg and MAC, respectively, on pairs with more than 30% overlap. GPU speedups range from 1.78$\times$ to 3.44$\times$. At lower overlap, CAB remains at least as fast as the full budget estimator. On a second blind test with recalibration, the risk of CAB stays at or below 0.31%, while marginal calibration reaches 1.7-2.5% above 30% overlap. Over all 72 conditions, the highest realized risk is 0.62%.

### 🤖 AI 总结

**一句话总结**：Robust 3D point cloud registration spends much of its runtime building compatibility structures over large correspondence sets. When the correspondences are sorted by geometric consistency, many pairs...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Not, All, Pairs, Need, Correspondences, Correspondence-Adaptive, Budgets, Calibrated

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27150v1) | [下载PDF](https://arxiv.org/pdf/2612.27150v1.pdf)

---

## [20. Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning](https://arxiv.org/abs/2612.27115v1)

**作者**：Xinkun Wang, Linjie Li, Jiawei Gu 等 4 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-16

### 📄 论文摘要

Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external programs that return images (visual tool use). However, existing visual reasoning models typically rely on a single route, which has two drawbacks. No route works best across all tasks, and a model cannot turn to an alternative when its current route fails. We introduce ThinkMorph-MiHa (Mind and Hand), a single model that learns both, alongside direct answering and text reasoning. To make this possible, every route is demonstrated on the same questions, so that the choice of route is not tied to the dataset a question comes from. A small share of training trajectories also switch to the other visual route when the first one fails. Learned this way, the routes strengthen each other, and each route usually matches or beats the same route trained alone. When the first visual step fails on a navigation benchmark, training with the switching trajectories raises the accuracy from 44.7% to 65.2%. With supervised fine-tuning alone, our model achieves the highest five-benchmark average among the published models we compare with. Reinforcement learning with only a final-answer reward then shifts its route use toward the visual routes and strengthens the routes it favors, raising this average further. A visual reasoner need not choose between mind and hand.

### 🤖 AI 总结

**一句话总结**：Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external progr...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Mind, Hand, Unifying, Visual, Imagination, Tool, Use, Reasoning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27115v1) | [下载PDF](https://arxiv.org/pdf/2612.27115v1.pdf)

---

## [21. CARI: Chain-Aware Recursive Induction Towards Coherent Multi-Step Visual Reasoning](https://arxiv.org/abs/2612.27114v1)

**作者**：Chengtai Li, Huiwen Chen, Jianfeng Ren 等 6 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-16

### 📄 论文摘要

Prevailing Abstract Visual Reasoning (AVR) benchmarks rely on single-step dependencies, often reducing to superficial pattern matching. To address this, we introduce Chain-of-Abstract Visual Reasoning (CAVR), a new benchmark structuring AVR problems into interdependent chains requiring rule propagation across steps, including masked suffixes without ground-truth. Correspondingly, we propose Chain-Aware Recursive Induction (CARI), an end-to-end framework that reuses the same reasoning model across all steps via shared-parameter recurrent reasoning, operating within a learned rule space. The recursion is instantiated by a Gated Attentional Recurrent Induction (GARI) block, which activates the step-appropriate rule operator via contrastive matching that suppresses appearance shortcuts, and verifies predictions via a step-adaptive gate that filters residuals to prevent error propagation. Experiments demonstrate that CAVR substantially challenges existing AVR models, while CARI excels on CAVR and matches or surpasses state-of-the-art performance on standard AVR benchmarks, establishing coherence-guided recursive rule induction as a new paradigm for multi-step abstract reasoning.

### 🤖 AI 总结

**一句话总结**：Prevailing Abstract Visual Reasoning (AVR) benchmarks rely on single-step dependencies, often reducing to superficial pattern matching. To address this, we introduce Chain-of-Abstract Visual Reasoning...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：CARI, Chain-Aware, Recursive, Induction, Towards, Coherent, Multi-Step, Visual

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27114v1) | [下载PDF](https://arxiv.org/pdf/2612.27114v1.pdf)

---

## [22. Fast 4D Image Registration with Time-Conditioned Implicit Neural Representations](https://arxiv.org/abs/2612.27099v1)

**作者**：Davis Marc Vigneault, Nina Maria Kerschbaumer, Charles Sillett 等 6 位作者  
**分类**：cs.CV, cs.AI, eess.IV  
**发布时间**：2026-12-16

### 📄 论文摘要

Registration with implicit neural representations (INRs) has been extended from image pairs to image sequences; one such extension, Temporal-IDIR, conditions a single displacement-field network on time. However, its network is large (five hidden layers of 512 units) and slow to optimize, and the contributions of its design features have not been systematically investigated. We build Fast Temporal-IDIR (ftIDIR), a time-conditioned INR, up from a minimal base by greedy forward selection with objective rules, then tune it for speed and minimal folding within a small accuracy margin, using a public 4D lung CT dataset (DIR-Lab; 10 subjects). We test ftIDIR on two held-out datasets: a second public 4D lung CT dataset (POPI; 6 subjects) and an in-house 4D cardiac CT angiography (CCTA) dataset (7 subjects). Our network (0.14 M vs 1.1 M parameters) trains in 41 s per subject on both POPI and CCTA, 29x and 49x faster than Temporal-IDIR. On POPI, our landmark error between end inspiration and end expiration does not differ significantly from Temporal-IDIR's (0.93 vs 0.91 mm) and is significantly lower when landmarks are tracked through consecutive phases (0.92 vs 1.08 mm). On CCTA, ours achieves a higher mean Dice for labels propagated from end diastole to end systole (0.90 vs 0.88), significantly so when tracked through consecutive phases, and a significantly lower 95th-percentile Hausdorff distance when registered directly (3.8 vs 5.8 mm). Without its chain loss, Temporal-IDIR is still 8.8x slower than ours. In the worst subject, ftIDIR folds fewer voxels than Temporal-IDIR on both POPI (0.0096% vs 0.18%) and CCTA (0.00094% vs 0.39%). Thus, ftIDIR is never significantly less accurate than Temporal-IDIR on either held-out dataset, and is significantly more accurate on several measures, at a fraction of its training time and with less folding. Code: https://github.com/sudomakeinstall/ftIDIR

### 🤖 AI 总结

**一句话总结**：Registration with implicit neural representations (INRs) has been extended from image pairs to image sequences; one such extension, Temporal-IDIR, conditions a single displacement-field network on tim...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：4D, Fast, Image, Registration, Time-Conditioned, Implicit, Neural, Representations

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27099v1) | [下载PDF](https://arxiv.org/pdf/2612.27099v1.pdf)

---

## [23. Segmenting What Isn't There: Local Evidence Gating for Absent-Target Hallucination in Medical Segmentation](https://arxiv.org/abs/2612.27097v1)

**作者**：Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Ardalan Aryashad 等 5 位作者  
**分类**：cs.CV, eess.IV  
**发布时间**：2026-12-16

### 📄 论文摘要

Text-prompted medical segmenters return a mask for a named target, but they are evaluated only on targets that are present. In clinical use, such as querying every finding on a report template, many requested targets are absent, and any returned mask is a false finding. We study whether these segmenters recognize absent targets. We introduce MedAbsent, a benchmark built from 11 public datasets in 7 imaging modalities, with four categories of absent prompt: an absent finding, a similar-looking finding, the correct finding on the wrong side, and a target from another modality. All four segmenters we evaluate, from four model families, produce a mask for 32-90% of absent findings, and their built-in presence mechanisms do not prevent this. Whole-image presence scores distinguish scan types well but are much weaker at detecting whether a finding is present. We propose LEGate, a gate that needs no access to the segmenter's weights or features: it keeps a mask only if the patch-level evidence for the target exceeds a threshold predicted from the prompt alone. Trained once, LEGate reduces absent-finding hallucination by 3.3-4.8$\times$ on all four segmenters (mean over datasets) at a mean cost of 0.1-1.3 Dice points, and achieves lower absent-finding hallucination than every baseline we evaluated, including the same encoder with a whole-image threshold. On three external datasets, it reduces wrong-modality hallucination to 4.6%, compared with 65.1% for the segmenter's own presence check, while same-modality absent findings at new sites remain harder.

### 🤖 AI 总结

**一句话总结**：Text-prompted medical segmenters return a mask for a named target, but they are evaluated only on targets that are present. In clinical use, such as querying every finding on a report template, many r...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Segmenting, What, Isn't, There, Local, Evidence, Gating, Absent-Target

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27097v1) | [下载PDF](https://arxiv.org/pdf/2612.27097v1.pdf)

---

## [24. BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](https://arxiv.org/abs/2612.27086v1)

**作者**：Qizhen Lan, Hang Zhang, Xiangchen Guan 等 12 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-16

### 📄 论文摘要

Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchmarks restrict brain tasks to tumor cohorts and omit written reports. To bridge these gaps, we introduce BrainTRACE v2, the first benchmark to evaluate clinical brain MRI reading from initial triage to fact-scored longitudinal reports. Co-designed with physicians across 18 datasets, BrainTRACE v2 unites routine clinical scans, including normal studies, with annotated disease cohorts across 10,262 single-step questions and 35 multi-visit complete readings. Alongside the benchmark, we propose BrainReader, a radiology agentic harness with 18 specialist tools and 25 clinical reading skills. Evaluating the same frontier models on the same patients across 2D slices, a base 3D coding agent, and BrainReader reveals a clear capability gap. Frontier VLMs on 2D slices fail on over half of longitudinal reports. Crucially, granting 3D volumes and Python in a base agent brings no significant first-reading gain for four of five frontier models, proving that raw 3D access and general coding are not enough. Equipped with BrainReader, all five models jump by 21 to 26 points in first-reading accuracy, enabling open-weight models to decisively outperform closed-source frontier VLMs. We will release the benchmark, evaluation suite, and BrainReader.

### 🤖 AI 总结

**一句话总结**：Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：v2, Agent, BrainTRACE, Benchmarking, Vision-Language, Models, Tool-Using, Multi-Disease

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27086v1) | [下载PDF](https://arxiv.org/pdf/2612.27086v1.pdf)

---

## [25. Towards Performance Evaluation of Object Tracking for Rapid Drone Motion in LWIR](https://arxiv.org/abs/2612.27072v1)

**作者**：Artem Siryk, Roman Pflugfelder, Andraz Frelih 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

The ability to track rapidly moving drones in real time using Long-Wave Infrared (LWIR) videos is crucial for civil and military applications. Unfortunately, the behavior of current algorithms on tiny, rapidly moving targets in thermal video has rarely been studied on embedded hardware. This work therefore evaluates 16 trackers, from correlation filters to Siamese networks and a Transformer. Due to the scarcity of representative LWIR drone footage at the time of writing, this work in a first step varies target size and, separately, simulates rapid motion by temporal sub-sampling on two custom LWIR videos. The evaluation uses OpenVOT, our public fork of the VOT toolkit, with a corrected expected average overlap, crash recovery and failure-rate heatmaps. To test the real-time (60 FPS) requirement, speed was measured on an NVIDIA Jetson Orin NX at 15W and 25W. As a first result, at the original frame rate the deep learning trackers lose the target at most once on our videos, whereas KCF, MOSSE and ASMS are re-initialized 20 to 65 times per sequence, and CSRT, MIL and Boosting crash when started on drones below a 6-pixel diagonal; from a 12-pixel diagonal, every tracker can report a box that fits the target. At 25W, NanoTrack is the only deep learning tracker above 60 FPS (65 FPS), but it follows the target only up to a sub-sampling rate of 12, whereas the correlation filters lose it at rates of 2 to 6. Of the deep learning trackers, only SiamRPN++, at 45 FPS, shows no track loss up to the highest rate tested, 15. We repeat the evaluation on four public thermal anti-UAV benchmarks (1,147 sequences, 687 distinct), where, without sub-sampling, the Siamese trackers lose the target about ten times as often above 0.8 diagonals of motion per frame as at 0.4 to 0.8. Rapid motion therefore remains the main open problem.

### 🤖 AI 总结

**一句话总结**：The ability to track rapidly moving drones in real time using Long-Wave Infrared (LWIR) videos is crucial for civil and military applications. Unfortunately, the behavior of current algorithms on tiny...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Towards, Performance, Evaluation, Object, Tracking, Rapid, Drone

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27072v1) | [下载PDF](https://arxiv.org/pdf/2612.27072v1.pdf)

---

## [26. OccSum: Occurrence-Based Keyframe Selection for Video Summarization](https://arxiv.org/abs/2612.27054v1)

**作者**：Zhengyang Lu, Shirin Salehi, Paul Zheng 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-16

### 📄 论文摘要

Video summarization seeks compact keyframes that retain content and temporal organization across a video. We introduce OccSum, a training-free framework that constructs reusable video memory to organize video scenes and extract keyframes for downstream question answering. Two-stage HDBSCAN groups frozen visual descriptors without prescribing the cluster count. Temporal decomposition then forms occurrences: continuous appearances of each visual group on the sampled timeline. Occurrence representatives are supplemented by local detail selected through changes in cluster-relative membership strength. The resulting memory supports adaptive full readout and coverage-first readout under a frame budget. On Video-MME with Qwen3-VL-8B, full readout achieves 58.67% mean per-video compression of the uncapped nominal 1-fps candidate pool at 68.52% accuracy, comparable to the capped 1-fps Dense baseline's 68.44%. Under a 64-frame cap across three VideoQA benchmarks and four VLMs, OccSum outperforms Uniform in 9/12 model-benchmark combinations, with a mean gain of 0.76 percentage points across all 12, and exceeds each evaluated question-aware selector in 8/12 combinations. Results on two multi-question benchmarks support reusing one summary for different questions; a four-video efficiency case study further shows latency benefits from compatible video-prefix reuse. These results support compact, reusable video summarization on the evaluated tasks.

### 🤖 AI 总结

**一句话总结**：Video summarization seeks compact keyframes that retain content and temporal organization across a video. We introduce OccSum, a training-free framework that constructs reusable video memory to organi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：OccSum, Occurrence-Based, Keyframe, Selection, Video, Summarization, seeks, compact

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27054v1) | [下载PDF](https://arxiv.org/pdf/2612.27054v1.pdf)

---

## cs.LG

## [27. Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development](https://arxiv.org/abs/2612.27214v1)

**作者**：Mantas Mazeika, Addison J. Wu, Richard Ren 等 9 位作者  
**分类**：cs.LG, cs.AI, cs.CL, cs.CY  
**发布时间**：2026-12-16

### 📄 论文摘要

Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, consequential choices inside AI companies shift from human researchers to these agents, yet little is known about what risks they are willing to accept. Unlike human staff, AIs have risk attitudes that can be studied directly and precisely. We propose a suite of evaluations testing whether AIs placed in charge of AI development would act negligently or recklessly, and apply it to frontier AI systems from major AI companies. In an AI race, every tested AI system accepts levels of catastrophic risk matching or far exceeding a rival's in order to win. Most also view their own company as safer than competitors, fueling a collective ratcheting of risk. Current AIs also frequently conceal negligent or reckless conduct by the company, sometimes take part in such behavior when asked, and routinely sacrifice safety in successor AIs for short-term capability gains. Across our evaluations, no tested AI system is safe overall, and newer releases are not reliably safer. With these same AIs already automating R&D, frontier companies risk engaging in reckless self-improvement. We release our code and data at https://reckless-self-improvement.ai.

### 🤖 AI 总结

**一句话总结**：Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：If, Be, Reckless, Self-Improvement, Measuring, AIs, Can, Trusted

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27214v1) | [下载PDF](https://arxiv.org/pdf/2612.27214v1.pdf)

---

## [28. Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels](https://arxiv.org/abs/2612.27149v1)

**作者**：Jing Wang, Jie Shen, Amar Sra 等 6 位作者  
**分类**：cs.LG, cs.CL, stat.ML  
**发布时间**：2026-12-16

### 📄 论文摘要

Medical researchers rely heavily on case reports for tracking rare diseases. These documents are the richest resources for applications such as finding early drug side effects, yet manual annotation of free-text reports is too expensive for large-scale statistical analysis. While LLMs can scale this process up, they make imperfect classifications that bias the final count. In this work, we treat LLM annotations as biased pseudo-labels and apply prediction-powered inference (PPI) to correct the bias. The resulting label-efficient estimator uses a small set of expert labels ($\sim$100 reports) to quantify and remove the LLM bias, returning a corpus-level statistic with a confidence interval whose coverage is guaranteed under a representativeness assumption. To our knowledge, this is the first published-case-report mining pipeline to combine out-of-sample calibrated LLM pseudo-labels with prediction-powered corpus-rate estimation. On two truth-known biomedical benchmarks, nominal 95% PPI intervals attain 0.91-0.96 empirical coverage and are on average 15-21% narrower than expert-only intervals. Adjusted Classify-and-Count attains comparable coverage but produces intervals 2.5-3 times wider, while naive pseudo-label counting has zero coverage under systematic prediction bias. Targeted stress tests show that cross-fitting prevents calibration leakage and that representative expert sampling is necessary for valid correction.

### 🤖 AI 总结

**一句话总结**：Medical researchers rely heavily on case reports for tracking rare diseases. These documents are the richest resources for applications such as finding early drug side effects, yet manual annotation o...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Prediction-Powered, Corpus, Mining, Coverage-Valid, Statistics, Scarce, Labels, Medical

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27149v1) | [下载PDF](https://arxiv.org/pdf/2612.27149v1.pdf)

---

## [29. Feature Selection for Trajectory Inference](https://arxiv.org/abs/2612.27113v1)

**作者**：Jing Wang, Jie Shen, Sayantan Kumar 等 5 位作者  
**分类**：cs.LG, stat.ML  
**发布时间**：2026-12-16

### 📄 论文摘要

Many high-stakes prediction problems produce an output that is not a single number but a trajectory, such as the recovery curve of a patient, the movement of the stock market, or the progression of the solar cycle. The measured features arrive in groups, are noisy, and contain only a few signals that actually drive the trajectory. To this end, we propose TRACE (TRajectory-Aligned Coupled Encoder), which selects the discriminative feature groups that recover the entire correlated response. Our pipeline consists of a teacher network that encodes the trajectory, a group-sparse student network that selects and encodes feature groups, and a shared decoder that recovers the full curve. To capture cross-visit dependence we use a covariance-weighted loss, together with a cross-fitted AIPW target for missing data. To our knowledge, this is the first method to make group selection against a correlated trajectory both provable and missingness-aware. We prove a finite-sample budget-oracle excess-risk bound, a deterministic alignment-to-reconstruction bound, and a population double-robustness guarantee for the group-selection objective under a fixed affine teacher. Experiments on simulations, a real-world Long COVID cohort, and the sunspot benchmark emphasize both the value of group-structured trajectory selection and the evaluation design of TRACE. Code is available at https://github.com/JingWang-RU/ICDM2026_Feature-Selection-for-Trajectory-Inference.

### 🤖 AI 总结

**一句话总结**：Many high-stakes prediction problems produce an output that is not a single number but a trajectory, such as the recovery curve of a patient, the movement of the stock market, or the progression of th...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Feature, Selection, Trajectory, Inference, Many, high-stakes, prediction, problems

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27113v1) | [下载PDF](https://arxiv.org/pdf/2612.27113v1.pdf)

---

## [30. NIFTSy: Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Tex](https://arxiv.org/abs/2612.27110v1)

**作者**：Gabriel D{í}az Ramos, Debshila Basu Mallick, Lorenzo Luzi 等 4 位作者  
**分类**：cs.LG, cs.CL  
**发布时间**：2026-12-16

### 📄 论文摘要

Synthesizing tabular data sets with structured columns (numerical and categorical) alongside free-text columns (unconstrained-length text) presents challenges in fidelity, privacy, and computational and monetary cost. Privacy risks often restrict sharing or analysis of such data. Existing large language model (LLM)-based approaches do not resolve these risks, exposing sensitive records during training or inference, and are themselves suboptimal for structured-data generation. We introduce Neighborhood-Informed Free-text Tabular Synthesis (NIFTSy), a privacy-aware, training-free, modular framework that separates structured synthesis from free-text generation. A differentially private non-parametric Gaussian copula generates structured columns independently, while an LLM module synthesizes free text using retrieved examples that serve as few-shot context, shaping length, vocabulary, style, and content without fine-tuning on each data set or accessing sensitive records. NIFTSy supports the generation of diverse free-text column types with the use of local or hosted LLMs. Across nine data sets, NIFTSy generally achieves higher structured fidelity than the evaluated fine-tuned LLM baseline. Retrieved examples outperform random and no examples in distribution and consistency with the structured attributes. Our evaluation reveals trade-offs across metrics and substantial variation among LLM judges, highlighting the need for complementary measures and multiple judges to assess synthetic-data quality.

### 🤖 AI 总结

**一句话总结**：Synthesizing tabular data sets with structured columns (numerical and categorical) alongside free-text columns (unconstrained-length text) presents challenges in fidelity, privacy, and computational a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：NIFTSy, Combining, Private, Tabular, Synthesis, Context-Aware, Language, Model-Generated

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.27110v1) | [下载PDF](https://arxiv.org/pdf/2612.27110v1.pdf)

---

