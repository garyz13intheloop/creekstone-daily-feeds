# arXiv AI 论文日报 | 2026-12-09

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (9 篇)
- [cs.CL](#csCL) (7 篇)
- [cs.AI](#csAI) (5 篇)
- [cs.LG](#csLG) (9 篇)

---

## cs.AI

## [1. OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](https://arxiv.org/abs/2612.13675v1)

**作者**：Yaoyin Zhang, Chongjun Tu, Zhibo Wang 等 7 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-08

### 📄 论文摘要

As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the next textual observation, so their targets carry redundant feedback and cover only one transition of a long-horizon task. We propose OSCP (Ordered State-Change Prediction), an auxiliary prediction method for RL of foundation model agents. In each policy update iteration, OSCP reuses the rollouts collected by the current policy, extracts task-relevant state changes from successful trajectories, and orders them in time to form auxiliary prediction targets. At multiple interaction steps, the interaction history and a prediction instruction form an auxiliary query, and the ordered state changes from that step until successful task termination serve as its target. The shared policy model learns to predict these targets with an autoregressive cross-entropy loss that is optimized jointly with the RL objective, so action learning also receives supervision from multi-step state evolution. With Qwen2.5-7B-Instruct, OSCP reaches average task success rates of 84.6% on ALFWorld and 73.9% on WebShop, outperforming GRPO by 9.5 and 5.8 percentage points and PaW by 6.5 and 3.4 percentage points, respectively. On ScienceWorld, it needs 40.6% fewer collected rollouts than GRPO to reach a 40% training success rate. OSCP requires no additional environment interaction or separate world model, and it adds no inference-time cost.

### 🤖 AI 总结

**一句话总结**：As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Agent, OSCP, Ordered, State-Change, Prediction, Reinforcement, Learning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13675v1) | [下载PDF](https://arxiv.org/pdf/2612.13675v1.pdf)

---

## [2. Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](https://arxiv.org/abs/2612.13645v1)

**作者**：Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli 等 7 位作者  
**分类**：cs.AI, cs.LG, cs.RO  
**发布时间**：2026-12-08

### 📄 论文摘要

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangling polysemantic features to precisely amplify target concepts without additional training data. Using OpenVLA-Libero10 on long-horizon tasks, we first benchmark prompt based and prior weight space steering baselines. Our proposed SAE based steering reduces execution time by 0.5-1.42 seconds and improves task success at certain steering strengths on LIBERO-10 for the concept "fast". Our work establishes the effectiveness of SAE-based weight-space steering framework for VLA models and surfaces fundamental asymmetries in concept controllability, offering key insights for safe, interpretable robot deployment. Code: https://github.com/sweta-98/RSAI_VLA_interp

### 🤖 AI 总结

**一句话总结**：Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequenc...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：at, Controlling, Robot, Behavior, Inference, Time, Weights-based, SAE

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13645v1) | [下载PDF](https://arxiv.org/pdf/2612.13645v1.pdf)

---

## [3. Reference-Free Skill-Based Self-Evolution for Professional Work](https://arxiv.org/abs/2612.13587v1)

**作者**：Ziru Chen, Ramya Sree Boppana, Linfeng Song 等 8 位作者  
**分类**：cs.AI, cs.CL, cs.LG  
**发布时间**：2026-12-08

### 📄 论文摘要

Skill-based self-evolution offers a promising way for agents to learn from their experience, but existing methods largely rely on external verifiers to identify successful and failed trajectories. This assumption breaks down for many real-world professional tasks, where success is qualitative, implicit, and difficult to verify. In this paper, we study whether skill evolution can succeed in this non-verifiable setting. We adapt SkillOpt into SkillOpt-GDP, a fully reference-free pipeline that uses LLMs to critique trajectories, generate skills, and validate proposed updates without ground-truth verifiers or rubrics. On GDPval, SkillOpt-GDP improves weighted rubric scores by up to 5.0 absolute points, with learned skills transferring to unseen JobBench tasks for gains of up to 4.3 points. To understand when skill evolution succeeds, we introduce GDPJudgeBench, a diagnostic benchmark for trajectory critique and validation. Our analysis shows that critique quality determines the usefulness of candidate skill updates, and validation determines whether the updates are retained correctly. In short, our results establish the feasibility of reference-free skill evolution while identifying LLM self-verification as a key bottleneck for scalable agent self-evolution.

### 🤖 AI 总结

**一句话总结**：Skill-based self-evolution offers a promising way for agents to learn from their experience, but existing methods largely rely on external verifiers to identify successful and failed trajectories. Thi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Reference-Free, Skill-Based, Self-Evolution, Professional, Work, offers, promising, way

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13587v1) | [下载PDF](https://arxiv.org/pdf/2612.13587v1.pdf)

---

## [4. NeuralSkeleton: Generative Skeleton Prediction for Heuristic Rectilinear Steiner Minimum Arborescence Construction](https://arxiv.org/abs/2612.13547v1)

**作者**：Zhiping Jin, Biao Liu, Qi Xu 等 5 位作者  
**分类**：cs.AI, cs.AR  
**发布时间**：2026-12-08

### 📄 论文摘要

The construction of Rectilinear Steiner Minimum Arborescence (RSMA) is critical in modern chip design flow. Exact RSMA methods suffer from prohibitive runtime, while heuristic RSMA methods are prone to falling into local optima. This paper proposes NeuralSkeleton, a learning-based RSMA construction method. Specifically, the RSMA skeleton is represented as a connection heatmap, and a generative model is trained to predict the heatmap given pin nets as inputs. Routing anchors are then extracted from the predicted heatmap using a routing skeleton decoding algorithm, and finally, the RSMA is constructed through a heuristic refinement process. Extensive experiments demonstrate that NeuralSkeleton significantly outperforms the well-known heuristic algorithm in terms of total wirelength, achieving an average gap of only 0.35% from the optimal solutions. Additionally, NeuralSkeleton exhibits strong generalization to both large-scale pin nets and real-world benchmarks.

### 🤖 AI 总结

**一句话总结**：The construction of Rectilinear Steiner Minimum Arborescence (RSMA) is critical in modern chip design flow. Exact RSMA methods suffer from prohibitive runtime, while heuristic RSMA methods are prone t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：NeuralSkeleton, Generative, Skeleton, Prediction, Heuristic, Rectilinear, Steiner, Minimum

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13547v1) | [下载PDF](https://arxiv.org/pdf/2612.13547v1.pdf)

---

## [5. Open-ended and auditable chemical discovery with AI agents](https://arxiv.org/abs/2612.13505v1)

**作者**：Nicholas T. Runcie, Andrew S. Hackett, Jeremy Robertson 等 6 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-08

### 📄 论文摘要

Chemistry is investigated using analytical techniques, which measure signals that reveal the structure and properties of molecules. Interpreting these measurements takes significant effort, and their automated analysis has been a long-standing goal. Here we introduce SpecDeck, an agentic framework for the open-ended and auditable analysis of experimental data. In SpecDeck, agents interpret measurements and record their findings in linked reports where each claim can be traced to the signals that support it. We evaluated SpecDeck using 593 unpublished raw experimental measurements from a range of analytical techniques. We first show that agents can elucidate structures from nuclear magnetic resonance (NMR) data with high accuracy. We then carry out prospective investigations guided by their findings. In one, an agent found a molecule interconverting between two tautomers and analysed 34 spectra to characterise its dynamics. In another, an agent resolved a mixture of five compounds, recognised it was reacting between measurements, and proposed a reaction network of 50 compounds, 9 of which we confirmed. Finally, an agent revised the structure of a sparsely oxygenated taxane reported in a 2017 thesis, and in doing so found that an enzyme had installed the C-7 hydroxyl group present in Taxol. To the best of our knowledge, the C-7 hydroxylation of a sparsely oxygenated taxane core has not previously been reported. With SpecDeck, analysis that once required significant time and expertise can now be carried out by agents, enabling chemists to learn more from their experiments and opening new opportunities for discovery across chemistry.

### 🤖 AI 总结

**一句话总结**：Chemistry is investigated using analytical techniques, which measure signals that reveal the structure and properties of molecules. Interpreting these measurements takes significant effort, and their ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Open-ended, auditable, chemical, discovery, Chemistry, investigated, analytical

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13505v1) | [下载PDF](https://arxiv.org/pdf/2612.13505v1.pdf)

---

## cs.CL

## [6. AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684v1)

**作者**：Jiaqi Li, Yutong Bian, Yanglin Zhang 等 10 位作者  
**分类**：cs.CL, cs.AI, cs.SD  
**发布时间**：2026-12-08

### 📄 论文摘要

We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved speech and typed or pasted text, including code, exact identifiers, and mid-call corrections. EmiliaDuplex provides 55.8k generated hours of multilingual two-channel dialogue. To our knowledge, it is the first public corpus for interaction models with asynchronous delegation. Our AmphionLive-1.0 suite (1.7B, 4B, and 9B) adapts public text LLMs via lightweight single-node LoRA training into a Thinker-Talker frontend that makes turn-taking and barge-in decisions every 80 ms, letting speaking, tool calling, and listening run concurrently in real time. Across Full-Duplex-Bench v1.0, v1.5, and v3, $τ$-Voice, VoiceBench, and OpenAudioBench, AmphionLive-1.0-9B delivers low latency with natural turn-taking and leads evaluated open full-duplex models on tool use. We open-source the dataset, models, and the AmphionLive agent harness, which integrates directly into DeepSeek Harness, Pi, Claude Code, and Codex CLI. The release is at https://github.com/AmphionTeam/AmphionLive and the live demo page is at https://amphionlive.github.io

### 🤖 AI 总结

**一句话总结**：We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, Agent, We, AmphionLive, Open-Source, Full-Duplex, Voice, Interaction

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13684v1) | [下载PDF](https://arxiv.org/pdf/2612.13684v1.pdf)

---

## [7. The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated](https://arxiv.org/abs/2612.13623v1)

**作者**：David Hartmann, Anna Ricarda Luther, LK Seiling 等 6 位作者  
**分类**：cs.CL, cs.CY  
**发布时间**：2026-12-08

### 📄 论文摘要

Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech. Each score depends on a tool, its version, and its configuration, yet published studies mostly present scores as a property of the text. As Perspective shuts down at the end of 2026 and researchers move to other instruments, we ask under which conditions published results can still be validated. We argue that a score must be identifiable (named at the version, checkpoint, or query date) and reproducible (obtainable again, or archived with its text) before its validity can be assessed. We test these conditions in three studies. First, a census of 8,215 papers with 21,729 instrument uses shows that only 11.3% of uses are identifiable and 6.8% also report the configuration needed to reproduce them; excluding in-house models, only 24% are identifiable. Second, rescoring 52 datasets with archived scores shows that proprietary instruments drift without having a version (Perspective's German scores fell by 0.32 since 2024) and that instruments hardly separate the constructs they claim to measure. Third, a survey of 177 authors shows that most recorded instrument versions but did not report them, only 37% can still reproduce their own measurements, 53% assume scores from the same instrument are comparable over time, and 23% knew of Perspective's shutdown. These findings inform ToxTrace, a reporting schema that links every score to its instrument, version or query date, configuration, and construct, and converts to existing evaluation metadata formats. We release 386 million scores on 17 million texts from 520 datasets in this schema. We discuss the results in light of AI evaluation validity, claims of measurement universality, and corporate power over evaluation infrastructure.

### 🤖 AI 总结

**一句话总结**：Researchers increasingly use automated toxicity scores from Perspective API, moderation endpoints, guard models, open classifiers, and LLM judges to evaluate language models and measure harmful speech...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Be, Mismeasure, Toxicity, Most, Published, Scores, Cannot

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13623v1) | [下载PDF](https://arxiv.org/pdf/2612.13623v1.pdf)

---

## [8. Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2](https://arxiv.org/abs/2612.13614v1)

**作者**：Umair Mehmood Imam  
**分类**：cs.CL, cs.CR  
**发布时间**：2026-12-08

### 📄 论文摘要

We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party benchmark, in its 13 European languages, Heimdal leaves 7.9% of personal-data characters visible, against 12.9% for GLiNER2 and 16.0% for OpenAI privacy-filter, and it is the lowest of all six models we tested in every one of the 13 languages. On every benchmark we used, it leaks less than GLiNER2 and at most half as much as OpenAI privacy-filter, including on Gretel multilingual and on nor-check, a new Norwegian benchmark. It is not best everywhere: bardsai v3 wins on Gretel English, its own training distribution, and all benchmarks are synthetic. We describe a fair evaluation protocol, report paired confidence intervals, and show where Heimdal still loses.

### 🤖 AI 总结

**一句话总结**：We present Bineric Heimdal, a model that masks personal data (PII) in text before it reaches any LLM, and puts the real values back in the answer, in 25 European languages. On REDACT, a third-party be...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Heimdal, PII, Masking, Model, Outperforms, OpenAI's, Privacy, Filter

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13614v1) | [下载PDF](https://arxiv.org/pdf/2612.13614v1.pdf)

---

## [9. Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings](https://arxiv.org/abs/2612.13575v1)

**作者**：David Tarjan  
**分类**：cs.CL, cs.LG  
**发布时间**：2026-12-08

### 📄 论文摘要

The number of parameters an LLM can hold is limited by the memory capacity of the accelerators it runs on. Structures that allow parameters to be off-loaded from accelerator memory are thus valuable and have been extensively studied. Among these, the work on adding embeddings to modern LLM architectures has reached production models. Here we introduce N-gram PLE, a per-layer embedding that indexes its tables by local n-grams and reads them through per-layer, context-dependent gates. We show that it is more scalable than prior solutions, raising the 11-task downstream average by 5.4 points over a dense 1B-parameter base model vs. only 0.7 points for an equally sized Engram module. On a 1B MoE model with 4B of tables, N-gram PLE raises the average by 3.5 points vs. 1.3 for Engram with the same table size. Controlled ablations show that three choices matter: reading the tables at many layers, gating them channel by channel with the hidden state, and keying them by n-grams. A prototype serving implementation suggests the tables can live on SSD: the table lookups overlap with the first layers of the forward pass and use only a small fraction of SSD bandwidth.

### 🤖 AI 总结

**一句话总结**：The number of parameters an LLM can hold is limited by the memory capacity of the accelerators it runs on. Structures that allow parameters to be off-loaded from accelerator memory are thus valuable a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Many, Sites, Rich, Gates, Scaling, Per-Layer, N-gram

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13575v1) | [下载PDF](https://arxiv.org/pdf/2612.13575v1.pdf)

---

## [10. WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization](https://arxiv.org/abs/2612.13565v1)

**作者**：Ravi Kiran Chikkala, Jemsungba Walling, Lennart Keller 等 4 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-08

### 📄 论文摘要

We present our submission to the COILD-INDIC-MT 2026 shared task, which focuses on direct translation across six pairs of Indian languages, facilitating machine translation for under-resourced Indian languages. Specifically, we participate in the unconstrained track, which permits fine-tuning of pretrained models. Within this setting, we evaluate open-source decoder-only large language models (LLMs) using zero-shot and few-shot prompting, as well as LoRA-based fine-tuning approaches. Our submitted systems are based on Sarvam-30B and Gemma-3-12B, fine-tuned jointly across 12 translation directions using native scripts. Our team, WüNLP, secured first place in the unconstrained track, achieving the best performance across all 12 translation directions. The code for our experiments is publicly available at https://github.com/formallinguist/Icon_2026.

### 🤖 AI 总结

**一句话总结**：We present our submission to the COILD-INDIC-MT 2026 shared task, which focuses on direct translation across six pairs of Indian languages, facilitating machine translation for under-resourced Indian ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：at, LLM, WüNLP, COILD-INDIC-MT, LoRA-Tuned, Direct, Indic-Indic, Translation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13565v1) | [下载PDF](https://arxiv.org/pdf/2612.13565v1.pdf)

---

## [11. The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse](https://arxiv.org/abs/2612.13531v1)

**作者**：Zhicheng Zheng, Cheng Zhang, Shengping Yu 等 4 位作者  
**分类**：cs.CL, cs.AI, cs.LG  
**发布时间**：2026-12-08

### 📄 论文摘要

Block diffusion language models enable KV caching and variable-length generation by replacing full-sequence bidirectional attention with fixed-size blocks that are bidirectional internally but autoregressive across them. We show that this cross-block autoregression brings the reversal curse back when a fact spans two blocks, which we call the block boundary curse. After fine-tuning three block diffusion models, reverse accuracy on the same facts drops from 68-82% within a block to at most 0.8% across blocks. Under block-causal training, no loss predicts an earlier block from later text. Reordering fixes add this loss, but models complete partly masked targets from visible fragments. By contrast, mask-based fixes let earlier blocks attend forward, but in two-stream training with clean and noisy copies, later clean blocks already read the entity and echo it back. We propose FoldBlock, a fine-tuning method that mixes unchanged documents with single-stream reverse views. Each reverse view has no clean copy and folds a subsampled, shuffled set of later sentences before a heavily masked target block. Inference adds no parameters and keeps the native block-causal mask, decoder, and prefix KV cache. On six benchmarks, FoldBlock raises overall reverse recall from 0.8-5.3% to 55.7-63.1%, beating all native-mask baselines while keeping forward recall.

### 🤖 AI 总结

**一句话总结**：Block diffusion language models enable KV caching and variable-length generation by replacing full-sequence bidirectional attention with fixed-size blocks that are bidirectional internally but autoreg...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, Block, Boundary, Curse, How, Language, Models, Bring

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13531v1) | [下载PDF](https://arxiv.org/pdf/2612.13531v1.pdf)

---

## [12. LoopWriter: Closed-Loop Requirement Learning for Generative Writing via Keypoint Mining and Ontology Evolution](https://arxiv.org/abs/2612.13521v1)

**作者**：Jihao Zhao, Shuaishuai Zu, Chunlai Zhou 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-08

### 📄 论文摘要

Generative writing requires models to infer objectives and constraints that are only partially expressed in a prompt and that vary across contexts while recurring across related tasks. Direct generation leaves these requirements implicit, while existing guidance commonly remains fixed in model parameters or confined to individual prompts. We formulate writing as requirement learning at two coupled levels and introduce LoopWriter, a closed loop framework that represents prompt specific objectives as instance keypoints and recurring requirements as meta keypoints organized in a task ontology. For each prompt, LoopWriter mines and retrieves instance keypoints, reconciles them with prior knowledge, and updates a reusable memory according to verification evidence. Validated regularities are incorporated into the ontology, which in turn supports prompt reinterpretation and missing keypoint construction when current guidance is incomplete. We further train LoopWriter-4B through reinforcement learning with reliability weighted keypoint rewards, enabling the model to reliably realize the selected requirements during generation. Experiments on WritingBench and HelloBench show that LoopWriter-4B achieves the highest overall scores among the evaluated systems. Further analyses show consistent model rankings across evaluators and performance comparable to human curated guidance across responders. These findings support the value of explicit, reusable task representations for generative writing.

### 🤖 AI 总结

**一句话总结**：Generative writing requires models to infer objectives and constraints that are only partially expressed in a prompt and that vary across contexts while recurring across related tasks. Direct generati...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LoopWriter, Closed-Loop, Requirement, Learning, Generative, Writing, via, Keypoint

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13521v1) | [下载PDF](https://arxiv.org/pdf/2612.13521v1.pdf)

---

## cs.CV

## [13. WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://arxiv.org/abs/2612.13700v1)

**作者**：Mengting Chen, Zuan Gao, Taihang Hu 等 14 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-08

### 📄 论文摘要

Beyond low latency and high-fidelity garment rendering, a streaming virtual try-on framework also requires modeling user-garment interaction (e.g., jacket opening, hood lifting) to better reflect how people try on clothes in practice. In this work, we present WearAct, a streaming, high-quality, and interactive try-on framework. First, we develop an efficient pipeline that constructs training triplets consisting of a source video, a garment image, and a target video with interaction-rich content. Second, we design a multi-task training paradigm that benefits video virtual try-on with other related tasks (image try-on, general video editing, etc.). Third, to optimize interaction responses, we propose event-guided streaming reinforcement learning that explores forked rollouts near interaction events, and calculates rewards not only based on the current chunk but also considers future trajectories. We also introduce WearAct-Bench, a benchmark that measures garment fidelity, long-term consistency, and interaction correctness. Experimental results show that WearAct achieves state-of-the-art performance on both public and our proposed benchmarks. Project Page: https://taobaotmall-algorithmproducts.github.io/wearact/

### 🤖 AI 总结

**一句话总结**：Beyond low latency and high-fidelity garment rendering, a streaming virtual try-on framework also requires modeling user-garment interaction (e.g., jacket opening, hood lifting) to better reflect how ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：WearAct, Streaming, High-Quality, Interactive, Video, Virtual, Try-On, Beyond

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13700v1) | [下载PDF](https://arxiv.org/pdf/2612.13700v1.pdf)

---

## [14. Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](https://arxiv.org/abs/2612.13678v1)

**作者**：Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra 等 4 位作者  
**分类**：cs.CV, cs.AI, cs.GR  
**发布时间**：2026-12-08

### 📄 论文摘要

Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We argue that a control representation should (i) encode multiple factors (such as identity, location, motion, timing, stacking order, and camera movement) in a unified control space that can be used to supervise a video generator, and (ii) be easy for users and LLM agents to author and revise predictably. We introduce Program2Video, which controls video with compact visual programs written in our domain-specific language (DSL), from which a compiler computes the motion. The compiled program is rasterized into a control video that can be previewed and edited before a video model is invoked. Heterogeneous controls compile into one shared vocabulary and can be combined, and users edit the programs directly, either as text or through an interactive control UI. For training, we extract keyframes from augmented professional motion-graphics templates, whose deterministic execution gives the exact geometry and timing of every entity, and fine-tune a pretrained video diffusion transformer with low-rank adapters. Trained solely on motion graphics, the model follows these programs more closely than existing controls, including on realistic videos and editing. On realistic and motion-graphics benchmarks with exact spatiotemporal references, Program2Video achieves better geometric and temporal accuracy than multiple baselines and commonly used input representations, which a user study and a VLM judge additionally confirm. On Physics-IQ Verified, it lifts the base model Wan 2.2 by +12 pts. Code and benchmarks will be released upon acceptance. Project webpage at https://program2video.github.io/

### 🤖 AI 总结

**一句话总结**：Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, Program2Video, Visual, Programs, Unified, Vocabulary, Controllable, Video

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13678v1) | [下载PDF](https://arxiv.org/pdf/2612.13678v1.pdf)

---

## [15. FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](https://arxiv.org/abs/2612.13637v1)

**作者**：Donggang Li, Yifan Zhou, Peiyuan Zhang 等 7 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-08

### 📄 论文摘要

Recent advances in text-image-to-video (TI2V) generation have transformed unrealistic outputs into visually convincing videos. Existing benchmarks primarily assess visual quality, temporal consistency, and physical plausibility. However, industrial task fidelity, structural integrity, and operational compliance remain under-evaluated by current benchmarks. To bridge this gap, we introduce FORGE-Bench, a benchmark for evaluating the industrial functional fidelity of video generation models. FORGE-Bench spans five industrial domains and evaluates six complementary dimensions: industrial logic and fact alignment, geometric integrity, physical plausibility, temporal consistency, reference and motion fidelity, and application usefulness. It comprises 500 carefully constructed text-image pairs and evaluates ten video generation models on the same tasks. Our evaluation uses evidence-grounded, axis-specific score caps for detected failures and scales the six-axis mean once by required-event coverage, accounting for missing essential events while preserving diagnostic scores. We further introduce weakness targets to support targeted analysis of model failure modes. Reaggregating complete cached judgments, the best-performing model achieves an event-gated overall score of 34.23 out of 100, averaged across its 500 tasks. Models struggle particularly with industrial logic and physical constraints, with mean event-gated axis scores of only 12.61 and 19.70 for industrial logic and fact alignment and physical plausibility, respectively.

### 🤖 AI 总结

**一句话总结**：Recent advances in text-image-to-video (TI2V) generation have transformed unrealistic outputs into visually convincing videos. Existing benchmarks primarily assess visual quality, temporal consistency...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：FORGE-Bench, Factory-Oriented, Reasoning, Generation, Evaluation, Industrial, Video, Recent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13637v1) | [下载PDF](https://arxiv.org/pdf/2612.13637v1.pdf)

---

## [16. SimNet++: From Real Captures to Physically Interactive Worlds](https://arxiv.org/abs/2612.13621v1)

**作者**：Quan Meng, Snehal Jauhri, Angela Dai  
**分类**：cs.CV, cs.GR, cs.LG, cs.RO  
**发布时间**：2026-12-08

### 📄 论文摘要

Real scenes capture how people use space through small objects, movable parts, and cluttered arrangements shaped by their interactions. Reconstructing these scenes requires recovering the detailed geometry as well as physical structure reflecting these complex arrangements in these real observations. We introduce SimNet++, a dataset reconstructed from all 1006 ScanNet++ scenes as physically interactive twins, with instance, part, articulation, material, and physical property annotations. From a multi-view image capture of a scene, we reconstruct it as an editable, part-based scene program. The scene programs are constructed by multimodal LLM agents orchestrated to create reusable part-based object programs specifying objects, parts, joints, and physical properties. To achieve accurate alignment to the real observations, we introduce a part-aware geometric alignment to fit rigid alignment, joint states, and local nonrigid corrections. To produce physically interactive reconstructions, we use observation-grounded physical refinement, combining visual, geometric, and physical checks to guide reconstruction at both object and scene levels, addressing penetration, instability, and articulation motion.

### 🤖 AI 总结

**一句话总结**：Real scenes capture how people use space through small objects, movable parts, and cluttered arrangements shaped by their interactions. Reconstructing these scenes requires recovering the detailed geo...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SimNet++, Real, Captures, Physically, Interactive, Worlds, scenes, capture

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13621v1) | [下载PDF](https://arxiv.org/pdf/2612.13621v1.pdf)

---

## [17. High-resolution terrain mapping from global elevation products using geospatial foundation model embeddings](https://arxiv.org/abs/2612.13604v1)

**作者**：Jimin Hwang, Hunsoo Song  
**分类**：cs.CV  
**发布时间**：2026-12-08

### 📄 论文摘要

Widely available global elevation products such as Copernicus DEM GLO-30 provide broad coverage, but often retain digital surface model (DSM)-like biases over vegetation and built structures, limiting their use as bare-earth digital terrain models (DTMs). This study tests whether geospatial foundation model embeddings can serve as transferable auxiliary context for refining such products, and whether their utility depends on fusion design. Using released AlphaEarth embeddings as the evaluated foundation model representation, we formulate GLO-30-to-terrain refinement as residual learning across 113 areas of interest in the conterminous United States, with a 10 m bare-earth DTM from the U.S. Geological Survey 3D Elevation Program (3DEP) as reference. We compare AlphaEarth with conventional Sentinel-1/2 composites under an AOI-level random split and a Leave-One-Ecoregion-Out (LOEO) geographic transfer protocol, using three matched fusion designs: naive early concatenation, dual-branch bottleneck concatenation, and DualBranch-FiLM, a DEM-centric feature-wise linear modulation architecture that conditions the elevation pathway with auxiliary features. Under DualBranch-FiLM, AlphaEarth reduces random-split RMSE from 2.35 m with Sentinel-1/2 to 1.95 m and lowers LOEO macro-averaged RMSE from 3.14 m to 2.61 m. The same configuration also yields the lowest terrain-derivative errors, indicating that elevation improvements are accompanied by better topographic fidelity. Stratified analyses show that improvements are concentrated in dense-canopy, impervious, and steep-slope regimes, where DSM-like biases are expected to be strongest. These results suggest that AlphaEarth embeddings can support scalable DSM-to-DTM refinement when integrated through a DEM-centric modulation architecture; whether similar benefits extend to other foundation model embeddings remains to be tested.

### 🤖 AI 总结

**一句话总结**：Widely available global elevation products such as Copernicus DEM GLO-30 provide broad coverage, but often retain digital surface model (DSM)-like biases over vegetation and built structures, limiting...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：High-resolution, terrain, mapping, global, elevation, products, geospatial, foundation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13604v1) | [下载PDF](https://arxiv.org/pdf/2612.13604v1.pdf)

---

## [18. MOCA: Multi-Object Clustering and Assembly with Rectified Point Flow](https://arxiv.org/abs/2612.13582v1)

**作者**：Nicolas Dickenmann, Tao Sun, Martin JJ. Bucher 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-08

### 📄 论文摘要

Fragments from multiple broken objects are often found mixed together with unknown object membership and count. Yet, existing learning-based shape assembly methods assume that fragments belong to a single object. We introduce MOCA, a model that jointly clusters and assembles fragments from an unknown number of objects into the final shapes. MOCA couples rectified point flow with object-membership prediction, learning a shared fracture-surface geometry prior for both clustering and assembly within a single model. To train and evaluate our approach, we also introduce MOCA-Benchmark, a set of metric-scale collections of up to ten objects built from four fracture datasets. On six-object collections, MOCA reaches 88.2% part accuracy and 0.92 adjusted Rand index (ARI), approaching existing single-object assembly methods given ground-truth groups and anchors, while two-stage pipelines built on existing methods reach at most 50.4%.

### 🤖 AI 总结

**一句话总结**：Fragments from multiple broken objects are often found mixed together with unknown object membership and count. Yet, existing learning-based shape assembly methods assume that fragments belong to a si...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MOCA, Multi-Object, Clustering, Assembly, Rectified, Point, Flow, Fragments

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13582v1) | [下载PDF](https://arxiv.org/pdf/2612.13582v1.pdf)

---

## [19. Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation](https://arxiv.org/abs/2612.13564v1)

**作者**：Dionysis Christopoulos, Bill Psomas, Sotirios Spanos 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-08

### 📄 论文摘要

Earth observation archives hold decades of imagery, yet finding where and when a described change occurred remains an open problem. We formulate open-vocabulary change localization: given a change query in natural language, find where it happened in an archive of image sequences, when, and both. We contribute two datasets annotated from scratch: FCEarth, 1,529 satellite sequences from around the world, and FCPrague, 1,178 new aerial sequences that cover Prague over twenty years. We also introduce ChangeScan, a training-free method that works with any vision-language model (VLM): it scores every span of a sequence to find where, and every step to find when. We compare it with 18 baselines from six families, repurposed for the new task. ChangeScan is the best method overall on both datasets, answers a query in under a second, and improves as VLMs improve. However, finding a change in space and time is still an open challenge.

### 🤖 AI 总结

**一句话总结**：Earth observation archives hold decades of imagery, yet finding where and when a described change occurred remains an open problem. We formulate open-vocabulary change localization: given a change que...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Finding, Changes, Earth, Open-Vocabulary, Change, Localization, Observation, archives

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13564v1) | [下载PDF](https://arxiv.org/pdf/2612.13564v1.pdf)

---

## [20. Hidden evaluation choices in high-resolution anomaly localization](https://arxiv.org/abs/2612.13523v1)

**作者**：Tinon Turja Majumder, Mohammad Forhad Hossain, Mohammad Nurul Huda  
**分类**：cs.CV  
**发布时间**：2026-12-08

### 📄 论文摘要

Fabric inspection cameras record frames thousands of pixels wide, while anomaly detectors take inputs of a few hundred pixels, so every system decides how to cut frames and what to fit the detector's memory bank on. We show that these choices change measured defect localization by amounts comparable to the choice of detector, and give cheap checks that expose them. The main case is RAW-FABRID, a whole-roll dataset that releases original frames, masks and crop positions. Its released crops leave 7.39% of the marked defect pixels outside every crop; restoring that coverage raised pixel average precision (AP) by 0.022 to 0.032 for three detectors, on each of seven held-out rolls. Cutting frames into 256-pixel tiles lowered the AP of a Wide-ResNet-50 PatchCore-style detector by 0.024 (95% interval 0.016 to 0.035), on every roll and across five bank refits; the loss concentrated where tile edges crossed defects and fell to 0.010 with 512-pixel tiles. On 21 OLP fabric categories, tiling lowered AP by 0.011 on average, on 17 of 21 fabrics (interval including zero). Fitting each pipeline's bank on its own layout removed a DINOv2 detector's apparent tiling gain of about 0.2 AP, and the remaining difference changed sign with how the bank was built. Tiling saved time only for DINOv2; for Wide-ResNet-50 it took as long or 10% longer. On AITEX and TSFabrics the effect was small or unstable. We provide a label-only coverage audit, rules for when to tile, and a reporting checklist for crop, tiling and memory-bank choices.

### 🤖 AI 总结

**一句话总结**：Fabric inspection cameras record frames thousands of pixels wide, while anomaly detectors take inputs of a few hundred pixels, so every system decides how to cut frames and what to fit the detector's ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Hidden, evaluation, choices, high-resolution, anomaly, localization, Fabric, inspection

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13523v1) | [下载PDF](https://arxiv.org/pdf/2612.13523v1.pdf)

---

## [21. What Memory Do World Models Need?](https://arxiv.org/abs/2612.13504v1)

**作者**：Mingxuan Cui, Shihua Zhang, Haiquan Lu 等 4 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-08

### 📄 论文摘要

Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retaining the growing history is increasingly costly. To reduce this cost, learned memory compression condenses long-range context into compact states but can lose fine detail and spatial consistency. Training-free history selection retains detailed observations, yet may discard information needed on a later revisit. These strategies offer complementary strengths: long-term summarization and detailed observation, respectively. However, combining them uniformly increases computational cost and can create competition for attention between overlapping representations of the same history. We therefore propose AptMem, an Adaptive Memory scheme that tailors each attention head's history using long-range summaries, visual detail, or both. In AptMem, the Summary Codec learns a compact key-value (KV) summary of long-range context, while the Exemplar Selector retains representative original KV entries for visual detail. At each attention computation, each head reads its assigned memory form -- exemplars, summaries, or both -- allowing different heads to draw on these complementary forms of history selectively. To select the memory structure for each attention head, we propose Response-based Head Allocation alongside Summary Codec training. For each head, we measure how exemplar-only, summary-only, and joint memory change its attention response relative to full history. These response errors and each memory form's KV storage guide candidate assignments, evaluated using whole-model response error and video quality with the backbone frozen. On WBench, AptMem achieves higher aggregate quality than the evaluated memory-reduction baselines and comparable quality to full-history KV. Separate profiling shows lower latency and peak GPU memory than full-history KV.

### 🤖 AI 总结

**一句话总结**：Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retaining the growing history is increasingly costly. To...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Do, What, Memory, World, Models, Need?, Interactive, video

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13504v1) | [下载PDF](https://arxiv.org/pdf/2612.13504v1.pdf)

---

## cs.LG

## [22. Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](https://arxiv.org/abs/2612.13673v1)

**作者**：Laurentiu-Georgian Vasilescu, Ritvik Gupta, Pavlos Andreadis  
**分类**：cs.LG, cs.AI, cs.CL  
**发布时间**：2026-12-08

### 📄 论文摘要

AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition for studying whether it supports a person's agency or exploits them. Large language model (LLM) judges can score the behavior, but agreement with human raters, their standard validation, shows that the judge scores as a rater would, not that what it scores corresponds to the actual outcome. We ask what recorded outcomes alone can establish about such a judge, using one simple test: given a theory-grounded rubric, do an LLM judge's reply-level and trajectory-level scores predict the final decision, at each stage of the interaction? In negotiation, under a strong reasoning judge, our rubric's scores cut held-out prediction error by 39.3% in the final quartile of the interaction. A generic natural-language-generation quality rubric, scored by the same judge, cuts it by 4.3%, and adds nothing beyond explicitly stated agreements and refusals, where ours still does. The behaviors our rubric scores predict success early in the interaction and failure late, an effect that whole-conversation scoring averages away. Human raters applying the same rubric agree with a lower-cost judge as closely as they agree with each other, and their scores predict the decisions comparably. With only the rubric swapped, the instrument transfers to persuasion for charitable donation, where the outcome is a human's decision to donate, cutting prediction error by 27.0% in the final quartile while the generic rubric under that same judge does no better than the base rate. The instrument gives developers behavior-level feedback and researchers a measure of how an agent's behavior relates to the decisions people make.

### 🤖 AI 总结

**一句话总结**：AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition f...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Measuring, How, Persuade, Negotiate, Outcome-Grounded, Process, Evaluation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13673v1) | [下载PDF](https://arxiv.org/pdf/2612.13673v1.pdf)

---

## [23. Why Does Deep Learning Generalize? Coherent Fitting](https://arxiv.org/abs/2612.13660v1)

**作者**：Takuo Hamaguchi  
**分类**：cs.LG  
**发布时间**：2026-12-08

### 📄 论文摘要

Why do deep learning models memorize 100% random labels yet generalize on structured data? How do they avoid overfitting? We find a ratchet mechanism in which Cancellation Tension forces models to progress from simple, shared features to finer ones ahead of memorization--whereas random labels offer no shared features and jump straight to memorization. We call this process coherent fitting. To establish it, we begin with an inherent Kronecker structure that stratifies neural networks into nested stages, along which Cancellation Tension gates effective capacity regardless of width. To connect these stages to mild data assumptions that hold broadly in practice, we introduce two bridges between model and data: the Cross-Hessian and discrete holonomy. Together, they show how SGD pinches Cancellation Tension early in training and cross-entropy loss releases it stage by stage. Remarkably, this resolves the rethinking-generalization puzzle directly in the actual and practical setting of deep learning--without infinite-width limits, continuous-time or SDE approximations, full-batch assumptions, linear or squared-loss surrogates, or synthetic data generators--and the algebraic, variational, and discrete-dynamical core of all main theorems is machine-checked in Lean 4.

### 🤖 AI 总结

**一句话总结**：Why do deep learning models memorize 100% random labels yet generalize on structured data? How do they avoid overfitting? We find a ratchet mechanism in which Cancellation Tension forces models to pro...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：do, Why, Does, Deep, Learning, Generalize?, Coherent, Fitting

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13660v1) | [下载PDF](https://arxiv.org/pdf/2612.13660v1.pdf)

---

## [24. When Early Offline Evaluation Rejects Better Conversion Models](https://arxiv.org/abs/2612.13650v1)

**作者**：Zhe Dong  
**分类**：cs.LG, cs.IR  
**发布时间**：2026-12-08

### 📄 论文摘要

Conversion-rate models are often compared offline on recent clicks whose conversions are still arriving. Such comparisons favor the model with lower average logits on the pending conversions. On Criteo data with 30-day labels, a network trained with a delayed-feedback loss had the lower mature log loss in all 8 development and holdout windows, yet a comparison one day after each window rejected it every time. Inverse probability of censoring weighting and label imputation remove most of this bias, but each fails under conditions found in real data, and their residual error matters more as traffic grows. Using only information available at each decision, a rule that declares a winner only when both corrections agree beyond a bias margin chose wrongly in 2.5% of Criteo comparisons with 7-day labels, and only between nearly tied models, against 25.0% for direct comparison. In a 21-week e-commerce replay with 30-day labels, it never chose wrongly and decided 1.4 days sooner on average than an equally safe test on imputed labels after three days. Opposite shifts in conversion rate and delays can still mislead both corrections. Delayed feedback thus changes how such models should be evaluated, not just trained.

### 🤖 AI 总结

**一句话总结**：Conversion-rate models are often compared offline on recent clicks whose conversions are still arriving. Such comparisons favor the model with lower average logits on the pending conversions. On Crite...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：When, Early, Offline, Evaluation, Rejects, Better, Conversion, Models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13650v1) | [下载PDF](https://arxiv.org/pdf/2612.13650v1.pdf)

---

## [25. Safe Deployment-Time Learning from Untrusted Users](https://arxiv.org/abs/2612.13633v1)

**作者**：Derda Kaymak, Bing Liu  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-08

### 📄 论文摘要

An agent learning after deployment must get labels for novel classes from users. A practical pipeline, which we call DTL, checks each label against a vision-language model (VLM) and the agent's classifier, and asks a large language model (LLM) whether a new word is a synonym of a known one. These checks open two attack channels. An adversary who names a new class first and steers the LLM gets it absorbed by an existing one without a wrong label, misnaming up to 89.1% of its test images. One that shows only images the VLM accepts under a wrong name gets almost all false labels learned. We propose SafeDTL, where the agent's visual evidence decides: the learner consents before a label joins a known class, an LLM synonym verdict stays a proposal until images under both names look alike, and repeatedly refuted claims are removed. Given the best of several attacker strings in full, a real LLM (GPT-5.6 Terra) proves as steerable as our worst case, and prompt hardening leaves the channel open. Across four benchmarks, SafeDTL holds the first attack to at most 2.2% and camouflaged false labels to at most 26.2% (DTL: 95.0-100.0%), changing clean accuracy by -1.1 to +2.0 points.

### 🤖 AI 总结

**一句话总结**：An agent learning after deployment must get labels for novel classes from users. A practical pipeline, which we call DTL, checks each label against a vision-language model (VLM) and the agent's classi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, Agent, Safe, Deployment-Time, Learning, Untrusted, Users, after

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13633v1) | [下载PDF](https://arxiv.org/pdf/2612.13633v1.pdf)

---

## [26. Noise Schedule Tuning for Flow Matching](https://arxiv.org/abs/2612.13634v1)

**作者**：Maria-Florina Balcan, Nicholas M. Boffi, Andreas Kalavas 等 4 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-08

### 📄 论文摘要

Flow matching is a major framework for generative modeling in AI, where the goal is to generate new data samples from the same distribution as training data. At a high level, flow matching generates data by transforming a Gaussian distribution into the data distribution through an ordinary differential equation (ODE). A key design choice is the noise schedule, which specifies the path of this transformation, and has a significant effect on performance. While there has been a growing body of work recently on how the noise schedule affects the error incurred by the numerical solver of the ODE, much less is understood about its interaction with training.   In this paper, we study an emerging training approach for flow matching that we call train and tune. Under this approach, one first trains a model without committing to a particular noise schedule, and then uses separate tuning data to select a schedule on which the trained model performs well. We propose the first theoretical formulation of this tuning procedure as a statistical learning problem, which allows us to isolate the statistical complexity of noise schedule tuning from other sources of complexity in the flow matching pipeline. We focus on the following fundamental question: how much tuning data is needed to learn a near-optimal noise schedule? Our main result gives an upper bound on this sample complexity, establishing a first statistical foundation for noise schedule tuning. Our analysis brings together tools from reproducing kernel Hilbert space analysis, algebraic geometry, and statistical learning theory.

### 🤖 AI 总结

**一句话总结**：Flow matching is a major framework for generative modeling in AI, where the goal is to generate new data samples from the same distribution as training data. At a high level, flow matching generates d...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Noise, Schedule, Tuning, Flow, Matching, major, framework, generative

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13634v1) | [下载PDF](https://arxiv.org/pdf/2612.13634v1.pdf)

---

## [27. TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification](https://arxiv.org/abs/2612.13610v1)

**作者**：Etienne Le Naour, Tahar Nabil, Nicolas Vautier  
**分类**：cs.LG  
**发布时间**：2026-12-08

### 📄 论文摘要

Time series foundation models have recently demonstrated strong zero-shot forecasting capabilities, but their potential extends beyond forecasting to other fundamental tasks, including imputing missing observations and extracting representations for downstream applications. This report presents TS-ICL v2, the second generation of TS-ICL, a time-indexed In-Context Learning encoder--regressor Transformer (39M parameters) that unifies forecasting and imputation as timestamp-aligned regression, while also learning general-purpose representations for time series classification.TS-ICL v2 introduces a simplified channel-independent encoder, a regressor that attends both along time and across variates in every layer, and a substantially larger training budget on a richer synthetic prior featuring a new causal covariate generator. Empirically, (i) TS-ICL v2 delivers strong zero-shot forecasting performance across multiple forecasting benchmarks. Notably, it remains robust to missing observations and irrelevant covariates at inference time, making it particularly suitable for real-world forecasting scenarios. (ii) It also establishes a new state of the art in zero-shot imputation. (iii) Finally, its frozen representations, combined with random convolutions and a ridge classifier, achieve the best mean rank on the UCR archive, significantly outperforming HIVE-COTE 2 at a fraction of its computational cost.

### 🤖 AI 总结

**一句话总结**：Time series foundation models have recently demonstrated strong zero-shot forecasting capabilities, but their potential extends beyond forecasting to other fundamental tasks, including imputing missin...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：v2, TS-ICL, Continuous, Time, Series, Foundation, Model, Forecasting

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13610v1) | [下载PDF](https://arxiv.org/pdf/2612.13610v1.pdf)

---

## [28. TimeH2O: A Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2612.13597v1)

**作者**：Branden Murray, Brendan Artley, Fatih Ozturk 等 9 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-08

### 📄 论文摘要

We present TimeH2O, a foundation model for zero-shot probabilistic forecasting trained on a mixture of real time series and series drawn from a prior over temporal causal models. Each draw from this prior specifies how patterns such as trends and seasonal cycles evolve within a series and how changes in one series propagate to another. As a prior-data fitted network, TimeH2O learns to estimate future quantiles from the observed history of each series. A decoder predicts contiguous spans of withheld values, so a single training series supplies prediction targets at several forecast origins and lead times. A separately trained adapter lets TimeH2O use covariates known over the forecast horizon. As of October 2026, TimeH2O-v1 ranks first on the official fev-bench leaderboard, with a skill score of 50.83% and a win rate of 91.9%. A synthetic-only variant reaches 49.79% skill. On GIFT-Eval, TimeH2O-v1 achieves the lowest relative MASE (0.654) and CRPS (0.441) among zero-shot foundation models.

### 🤖 AI 总结

**一句话总结**：We present TimeH2O, a foundation model for zero-shot probabilistic forecasting trained on a mixture of real time series and series drawn from a prior over temporal causal models. Each draw from this p...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, TimeH2O, Foundation, Model, Time, Series, Forecasting, present

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13597v1) | [下载PDF](https://arxiv.org/pdf/2612.13597v1.pdf)

---

## [29. Recovery, Transfer and Forgetting with On-Policy Distillation](https://arxiv.org/abs/2612.13544v1)

**作者**：Ashutosh Adhikari, Florian Strub, Tom Hosking  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-08

### 📄 论文摘要

On-policy distillation (OPD) is a crucial part of modern language model post-training, allowing practitioners to combine multiple experts into a single model and to train performant small models by distilling from larger teachers.   Yet little is known about what a student actually inherits from its teacher with OPD: how much of the teacher's expertise it acquires, how its skills change in domains it is not distilled on, and how both depend on the teacher.   We present a rigorous study of OPD in a realistic experimental setting, that tests \emph{recovery} of the teacher's expertise in the   distilled domain, \emph{transfer} of the teacher's expertise in domains the student never sees, and   \emph{forgetting} of skills that neither the teacher nor the distillation data covers.   Across two model families, three domains, RL and SFT teachers, and single and multi-teacher setups we find that students \emph{recover} over 95\% of the teacher's expertise; without seeing a single prompt from it, significantly but partially \emph{transfer} their teachers' expertise in other domains; and show no systematic \emph{forgetting}.   We find \emph{recovery} is reached early and is maintained as training continues, \emph{transfer} grows with additional steps, and longer training does not cause \emph{forgetting}. We confirm that our findings hold for multi-teacher distillation, distillation from SFT teachers, and distilling across model sizes. We conclude that OPD is a sample-efficient and robust method, and practitioners can safely scale OPD without trading away students' other capabilities.

### 🤖 AI 总结

**一句话总结**：On-policy distillation (OPD) is a crucial part of modern language model post-training, allowing practitioners to combine multiple experts into a single model and to train performant small models by di...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Recovery, Transfer, Forgetting, On-Policy, Distillation, OPD, crucial, part

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13544v1) | [下载PDF](https://arxiv.org/pdf/2612.13544v1.pdf)

---

## [30. OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs on Camera Streams](https://arxiv.org/abs/2612.13518v1)

**作者**：Jianxin Zhao, Mohammad Khoshkdahan, Jiawen Meng 等 6 位作者  
**分类**：cs.LG, cs.DC, cs.RO  
**发布时间**：2026-12-08

### 📄 论文摘要

Vision-language models are becoming the reasoning core of autonomous driving, e.g., in trajectory planning programs. However, serving these VLM programs efficiently on a vehicle in real time is challenging. Unlike a traditional batch-oriented model serving scenario, a driving program handles a continuous stream of camera frames, each potentially affecting the vehicle's immediate actions. This adds strict latency requirements and makes frame dropping or batching strategies inadequate. Though there is already work on optimizing specific VLM models, the heterogeneity of different driving programs means hand-written optimizations for one program are not applicable across all. Moreover, optimizing the inference latency of VLM involves many interacting techniques and configurations, making it challenging to find good optimizations without careful analysis and search. Thus we present the OverDrive system. It describes each driving program in a common language and derives from it which work every frame must do. Offline, OverDrive uses this structure to search for a faster implementation that stays faithful to the original. Online, it produces a schedule that keeps the vehicle's trajectory fresh. OverDrive achieves single-frame speedups of 1.5-1.9x on four driving programs, and 1.20x over expert optimization on another. Compared to a standard autotuner, OverDrive finds an optimized program that runs 1.41x faster. It also raises the fraction of time the vehicle holds a fresh enough trajectory from at most 3% to 49-63%.

### 🤖 AI 总结

**一句话总结**：Vision-language models are becoming the reasoning core of autonomous driving, e.g., in trajectory planning programs. However, serving these VLM programs efficiently on a vehicle in real time is challe...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, OverDrive, Fast, Fresh, Serving, Vision-Language, Driving, Programs

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.13518v1) | [下载PDF](https://arxiv.org/pdf/2612.13518v1.pdf)

---

