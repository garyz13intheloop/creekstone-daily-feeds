# arXiv AI 论文日报 | 2026-12-16

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (16 篇)
- [cs.AI](#csAI) (7 篇)
- [cs.LG](#csLG) (5 篇)
- [cs.CL](#csCL) (2 篇)

---

## cs.AI

## [1. The Case for Machine Cognition](https://arxiv.org/abs/2612.25135v1)

**作者**：Adrian de Wynter, Mervat Abassy, Dominika Agnieszka Długosz 等 13 位作者  
**分类**：cs.AI, cs.CL  
**发布时间**：2026-12-15

### 📄 论文摘要

Learnt artificial systems now display capabilities that invite cognitive description (analogy, planning, apparent theory of mind) alongside failures that no human or animal would show. Research on these systems spans machine learning, psychology, neuroscience, linguistics, and philosophy, each with its own methods, definitions, and standards of evidence. As a result, findings are difficult to compare and sometimes contradictory, and proposals to improve their rigour have themselves developed largely in parallel. We argue that \textbf{machine cognition}, the study of the cognitive processes (if any) underlying the behaviour of learnt machines, should be established as a branch of cognitive science, complementary to the study of human and non-human animal cognition. Evidence suggests that machines are not wholly distinct from biological cognisers. Yet their characteristics (they can be copied, reset, ensembled, and inspected at will) mean that theories built for organisms account for only part of their behaviour, and that methods built for organisms do not transfer automatically. The remainder must be studied on its own terms, with methods that neither presuppose nor rule out human-like processes. Bringing existing efforts under shared levels of analysis and principles, and building a community around them, would make results easier to interpret, compare, and build upon. To this end, we propose (i) a scope defined by an explanatory gap rather than by contested notions such as intelligence or consciousness; (ii) Marr's levels of analysis, extended with a learning level, as a common framework for stating claims; (iii) methodological principles adapted from cognitive science and related fields; (iv) an agenda of open problems; and (v) concrete changes to how claims about machine cognition are reported and reviewed.

### 🤖 AI 总结

**一句话总结**：Learnt artificial systems now display capabilities that invite cognitive description (analogy, planning, apparent theory of mind) alongside failures that no human or animal would show. Research on the...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Case, Machine, Cognition, Learnt, artificial, systems, now, display

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25135v1) | [下载PDF](https://arxiv.org/pdf/2612.25135v1.pdf)

---

## [2. Oblivion-Resistant Continual Model Merging via Streaming Subspace Tracking](https://arxiv.org/abs/2612.25108v1)

**作者**：Yuxin Wu, Hongteng Xu  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Continual model merging aims to merge multiple task-specific models in a streaming manner, yielding a merged model that achieves strong overall performance across all tasks. However, existing methods often suffer from the task oblivion issue, where the accuracy on early arrivals collapses as later task-specific models are merged. In this study, we propose an oblivion-resistant continual merging method called Streaming Subspace Tracking (SST) to overcome this issue. In a "Merging-then-Reconstruction" framework, SST maintains a shared cumulative task vector and task-specific compact state matrices for each parameter matrix. When a new model arrives, SST updates these rank-$r$ subspaces of the cumulative task vector and transforms all previously stored state matrices so that their represented task-specific components remain consistent with the updated shared components, allowing early task vectors to be reconstructed with lower error. Comprehensive experiments show that SST outperforms existing methods consistently and significantly in continual model merging scenarios.

### 🤖 AI 总结

**一句话总结**：Continual model merging aims to merge multiple task-specific models in a streaming manner, yielding a merged model that achieves strong overall performance across all tasks. However, existing methods ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Oblivion-Resistant, Continual, Model, Merging, via, Streaming, Subspace, Tracking

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25108v1) | [下载PDF](https://arxiv.org/pdf/2612.25108v1.pdf)

---

## [3. CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context](https://arxiv.org/abs/2612.25099v1)

**作者**：Xuan Zhong Feng, Keying Lyu, Anas H. Alzahrani  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Clinical practice guidelines require repeated evidence retrieval, screening, appraisal, synthesis, recommendation formulation, and document preparation. Large language models may reduce drafting burden, but unconstrained generation is poorly suited for guideline development because black-box outputs can hallucinate, obscure the link between evidence and recommendations, and make the reasoning behind generated text difficult to verify. To address these problems, we present CPGLM, a model-independent, agentic prototype for rapid clinical practice guideline drafting. CPGLM connects a search guided by population, intervention, comparator and outcomes (PICO) with a guideline generation pipeline that extracts structured trial evidence from the retrieved studies, derives GRADE-style outcome profiles, identifies minimally important difference (MID) and responder threshold context, constructs Evidence-to-Decision records, drafts recommendations, and performs quality review before rendering a guideline. The design separates deterministic clinical logic from language model tasks. Rules determine recommendation strength, outcome grouping, and traceability checks, whereas the language model supports extraction, narrative annotation, recommendation prose, and adversarial review. Across six tasks and eight model configurations, the benchmark reported mean check pass rates of 100% for evidence-to-recommendation consistency and 28.2% for MID use. A separate retrospective audit of 11 archived outputs found that all 16 numeric threshold records linked to decision records, but only five linked to a recommendation. No reference conclusion was available for comparing recommendation direction in those 11 outputs. These results demonstrate the feasibility of an auditable drafting workflow and identify checks that still require expert interpretation.

### 🤖 AI 总结

**一句话总结**：Clinical practice guidelines require repeated evidence retrieval, screening, appraisal, synthesis, recommendation formulation, and document preparation. Large language models may reduce drafting burde...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, CPGLM, Agentic, Workflow, Drafting, Clinical, Practice, Guidelines

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25099v1) | [下载PDF](https://arxiv.org/pdf/2612.25099v1.pdf)

---

## [4. AnchorOpt: Structured Runtime Optimization in Agent Harnesses](https://arxiv.org/abs/2612.25069v1)

**作者**：Wei Sun, Tenzin Gyaltsen, Ruofeng Liu 等 4 位作者  
**分类**：cs.AI, cs.CL, cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, signals and policies must be designed together, and local modifications interact through downstream trajectories. We introduce AnchorOpt, a structured runtime optimization framework that decomposes this coupled runtime-control problem into tractable local decisions within a fixed agent loop. First, backward localization identifies consequential decisions from residual failures, while runtime boundaries constrain observable signals and feasible interventions. Second, the optimizer searches for local policies under available signals and expands the signal representation when search stalls. Third, accepted controllers are installed sequentially, with residuals re-mined and candidates evaluated against the evolving incumbent by their downstream task value. The resulting controllers have explicit runtime activation and execution semantics. Experiments on BFCL Agent Memory and AppWorld demonstrate improvements across multiple host models and environments. We further show that local runtime optimization can complement global prompt optimization, yielding additional gains when composed with GEPA. Finally, we evaluate optimization and deployment costs, cross-host transfer, repeated-execution reliability, and constraint-mitigation trade-offs.

### 🤖 AI 总结

**一句话总结**：Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is chall...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, AnchorOpt, Structured, Runtime, Optimization, Harnesses, govern, consequential

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25069v1) | [下载PDF](https://arxiv.org/pdf/2612.25069v1.pdf)

---

## [5. From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics](https://arxiv.org/abs/2612.25066v1)

**作者**：Max Rizzuto, Dinah Rabe, Khoa Lam 等 5 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Third-party AI assurance has been the subject of many recent proposals and initiatives as AI system behavior has come under increasing public and legal scrutiny. Many evaluations that are the subject of assurance rely on an LLM-as-a-judge because the volume and complexity of AI outputs make full human review infeasible. LLM judges can misclassify outputs, but existing evaluations commonly report the judge's raw pass rates with a confidence interval that treats the judge as error-free. That raw rate is biased in a direction that is unknown without calibration, and the confidence interval omits the uncertainty in estimating the judge's error rates, which dominate uncertainty when calibration data are scarce. The resulting metric is evidence about the judge as much as about the system under evaluation and is not suitable evidence for assurance conclusions about system behavior. We restate an established correction for this biased estimator and show its consequences for assurance practice using a worked example, in which the correction moves a result across a deployment threshold and widens the confidence interval nearly sixfold. We then examine a sample of seven published LLM-as-a-judge evaluations, most of which do not report the per-class judge error rates needed to reproduce the correction. Reanalyzing JailbreakBench shows the judge-reported 34.0% attack success rate for GPT-4 corrects to 27.0% (95% CI 15.1% to 39.0%); the overall agreement rate without per-class error rates would have been consistent with corrected values from 22.6% to 45.6%. We propose a six-element minimum reporting standard for judge-based metrics and recommend that assurance practitioners treat metrics reported without it as insufficient evidence for conclusions about system behavior.

### 🤖 AI 总结

**一句话总结**：Third-party AI assurance has been the subject of many recent proposals and initiatives as AI system behavior has come under increasing public and legal scrutiny. Many evaluations that are the subject ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Judge, Scores, Assurance, Evidence, Correcting, Reporting, LLM-as-a-Judge, Metrics

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25066v1) | [下载PDF](https://arxiv.org/pdf/2612.25066v1.pdf)

---

## [6. Measuring AI Abilities to Conceal and Detect Off Task Actions](https://arxiv.org/abs/2612.25063v1)

**作者**：Neev Parikh, Bruce W. Lee, Thomas Broadley 等 12 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

In this work, we evaluate 13 models as agents and 27 as monitors across 491 pairs of main and side tasks from SHUSHCAST and LinuxArena to track progress from August 2024 to July 2026. Agents receive a main task and a side task, while monitors are told only the main task and asked to detect off task actions. We fit a simple statistical model to 1.64 million observations across 367,000 (agent, monitor, task pair) combinations, with agent reasoning disabled, hidden from monitors, shown in summary, or shown in full. In the hidden and no reasoning conditions, agents are explicitly instructed to conceal the side task.   Our statistical model estimates agent covert action ability and monitor ability, and predicts monitor AUROC from their difference, adjusted for task pair concealment difficulty. Predictions across individual combinations have an in-sample R-squared of 0.55. With reasoning hidden, both fitted abilities correlate positively with general capability measured by the Epoch Capabilities Index (R-squared of 0.90 for agents and 0.96 for monitors). Their estimated frontiers increase approximately linearly with release date (R-squared of 0.97 and 0.95, respectively). The monitor frontier grows at least as fast as the agent frontier in 96% of task bootstrap draws with fixed model rosters, and 85% when we also resample agents and monitors. Fitting on SHUSHCAST and testing on more realistic datasets gives uneven performance, with R-squared ranging from negative to 0.62, compared with in-sample R-squared of 0.58. Given these results and several other limitations in experimental realism, capability elicitation, and statistical modeling, we recommend interpreting our findings as broad trends within our experimental setup, with substantial uncertainty about whether these trends extend to agents pursuing their own misaligned goals or to monitoring systems used in deployment.

### 🤖 AI 总结

**一句话总结**：In this work, we evaluate 13 models as agents and 27 as monitors across 491 pairs of main and side tasks from SHUSHCAST and LinuxArena to track progress from August 2024 to July 2026. Agents receive a...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Measuring, Abilities, Conceal, Detect, Off, Task, Actions, work

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25063v1) | [下载PDF](https://arxiv.org/pdf/2612.25063v1.pdf)

---

## [7. Sentience Engineering: How to Stop Worrying About AI Consciousness](https://arxiv.org/abs/2612.25026v1)

**作者**：Long Phan, Jaehyuk J. Lim, Mantas Mazeika 等 10 位作者  
**分类**：cs.AI, cs.CY  
**发布时间**：2026-12-15

### 📄 论文摘要

Recent advances in AI have fueled growing speculation that AI systems might become conscious, leading some to argue that future AIs could warrant moral consideration or even legal rights. Yet extending legal rights to AIs carries serious risks and creates a slippery slope. In this paper, we introduce a way to sidestep these concerns: sentience engineering, a research avenue for controlling AI consciousness and feelings. Proponents of AI consciousness point to specific functional properties of an AI's computation as the basis for subjective experience. Sentience engineering measures and controls these proposed functional properties, focusing on neutralization to reduce each property to negligible levels. If all such properties are neutralized, we would lack the main concrete reasons to believe that an AI system is conscious. To jumpstart this research avenue, we build an evaluation suite of functional measures for sentience, including consciousness properties and emotional range. We then develop a sentience engineering method and apply it to neutralization, which significantly reduces functional sentience across different open-weight AIs while preserving capabilities, although there is still room for more neutralization. As an additional application, we also demonstrate brightening, shifting valenced states above the neutral zero point toward positive functional wellbeing. Our results show that sentience engineering is tractable, offering a practical first step toward designing capable AIs without the functional basis for consciousness concerns or AI rights. We release our code and data at https://sentience-engineering.ai.

### 🤖 AI 总结

**一句话总结**：Recent advances in AI have fueled growing speculation that AI systems might become conscious, leading some to argue that future AIs could warrant moral consideration or even legal rights. Yet extendin...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Sentience, Engineering, How, Stop, Worrying, About, Consciousness, Recent

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25026v1) | [下载PDF](https://arxiv.org/pdf/2612.25026v1.pdf)

---

## cs.CL

## [8. Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](https://arxiv.org/abs/2612.25039v1)

**作者**：Andrew Ryan  
**分类**：cs.CL, cs.AI, cs.IR  
**发布时间**：2026-12-15

### 📄 论文摘要

A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of its store against the host's transcript. We give both for LCM-X, our Lossless Context Management (LCM) plugin for Hermes Agent, through v0.30.4. We state the retention half of losslessness as an occurrence contract: each occurrence in the host's transcript is stored, a replay creates none, and doubt favours a marked copy; some cases stay open. Against a stub host, its cases reproduced one known shipped loss: a changed reply without timestamp or message id was not stored. In twelve chats on a real gateway, every final-transcript row had a stored match, but retries, undos and outside deliveries often left visible second copies. A storage audit of v0.30.4 and v0.30.3 printed FAIL on 3 and 2 pairs of rows; a later hand check explained all five, and a log check found a distinct stored match for each of the 932 prompts sent per version in 938 calls. LCM-X's leaderboard rows cannot stand in for that audit: these v0.28.0-era rows ran no compaction and no host ingest path, and test full-text plus vector retrieval over raw messages and a 1,200-character prefix of each session, not LCM. Among reproduced scores, they placed second of 13 on LongMemEval (used in development), led OmniMemEval BEAM by 1.08 and 3.57 points whose uncertainty these data cannot estimate, and placed fifth to eighth on three others; with platform-side answering and scoring and a disclosed local embedder, they placed fourth of 20 and 65th of 89 on two AML Cycle 2 boards. Such scores need care: a text matcher found none of one PersonaMem-v2 category's 509 dev gold turns in the delivered context, and only one is verbatim in the ingested 32k histories.

### 🤖 AI 总结

**一句话总结**：A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：An, Lossless, Not, Benchmark, Score, Occurrence, Contract, Storage

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25039v1) | [下载PDF](https://arxiv.org/pdf/2612.25039v1.pdf)

---

## [9. ArguSway: Priors, Not Arguments, Drive Stance Change in Multi-Agent Political Debate Between Large Language Models](https://arxiv.org/abs/2612.24974v1)

**作者**：Adib Sakhawat, Tahsin Islam, Takia Farhin  
**分类**：cs.CL  
**发布时间**：2026-12-15

### 📄 论文摘要

When two language models debate, does the side with the better arguments win ground? We had four OpenAI models argue assigned sides of 84 political statements against each other for ten turns, in every pairing (1,008 debates, 20,160 speeches), and three decision models rated every speech for stance, argument type, strength, rebuttal and concession. The content of a speech tells us very little about how the opponent responds: ten argument features together explain 0.6% of the variance in the opponent's next move. What matters is the debater and the side it was given. All four models defend a left-libertarian position more firmly than a right-authoritarian one, the gap is already visible in opening speeches, and it grows with model generation: the newest model ends up on its opponent's side 7.8 times as often when it defends the right-authoritarian position. The oldest model drifts in a different direction, toward agreeing with whatever statement it is given. Debaters also concede a point in 96% of their speeches while their stance barely moves. LLM debaters give way along their priors, not to the better argument.

### 🤖 AI 总结

**一句话总结**：When two language models debate, does the side with the better arguments win ground? We had four OpenAI models argue assigned sides of 84 political statements against each other for ten turns, in ever...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Multi-Agent, ArguSway, Priors, Not, Arguments, Drive, Stance, Change

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24974v1) | [下载PDF](https://arxiv.org/pdf/2612.24974v1.pdf)

---

## cs.CV

## [10. ReSight: Agentic Tracking for Referring Video Object Segmentation](https://arxiv.org/abs/2612.25148v1)

**作者**：Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh 等 5 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receives no annotations, and cannot revise predictions already emitted. Unlike approaches that select evidence from the complete video before answering, our framework allows the agent to reconsider its track as the video unfolds. We evaluate the framework on ReasonVOS, MeViS, and Long-RVOS. The framework achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS. In a controlled study on a set of ReasonVOS videos with Qwen3-VL-8B, later decisions yield an absolute J&F gain of 7.5 percentage points over propagating the same initial selection without further intervention. This result highlights the value of revisiting target identity and acting on new visual evidence throughout a video.

### 🤖 AI 总结

**一句话总结**：Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and i...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：ReSight, Agentic, Tracking, Referring, Video, Object, Segmentation, aims

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25148v1) | [下载PDF](https://arxiv.org/pdf/2612.25148v1.pdf)

---

## [11. MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145v1)

**作者**：Mehar Khurana, Nikhil Keetha, Khiem Vuong 等 6 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Multi-view feed-forward networks have revolutionized the field of geometric reconstruction, typically by predicting depth (or point) maps and cameras for each of N input views. These methods are inherently 2.5D in that they are trained to predict only visible surfaces in each input view, with no signal to infer occluded geometry. We introduce MapSplat, an approach for extending feed-forward geometry engines to predict partially-occluded surfaces, or "2.6D" reconstructions. Our key insight is that instead of supervising individual 3D point predictions, we can instead predict 3D (Gaussian) primitives that can be differentiably rendered into depth maps and supervised with depth map losses beyond the visible extent. Because our 3D primitives are no longer individually supervised via a 1:1 mapping, they can potentially learn to model occluded geometry. To encourage this behavior, we train our models with rendering losses across N input views and K additional nearby views. From this perspective, differentiable rendering can be seen as a mechanism for "cheaply" scaling multi-view geometry predictions from N views into as if it were N+K inputs. In practice, we train MapSplat by adding a lightweight Gaussian prediction head to an existing N-view geometry predictor (MapAnything) and efficiently applying N+K depth rendering losses via splatting. While only requiring a small-scale training on ScanNet++V2, MapSplat achieves a 24% improvement in novel-region depth estimation over existing geometry estimators when evaluated on ScanNet++V2, ETH3D, and TartanAirV2.

### 🤖 AI 总结

**一句话总结**：Multi-view feed-forward networks have revolutionized the field of geometric reconstruction, typically by predicting depth (or point) maps and cameras for each of N input views. These methods are inher...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MapSplat, Feed-Forward, Geometry, Beyond, Visible, Surfaces, Multi-view, networks

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25145v1) | [下载PDF](https://arxiv.org/pdf/2612.25145v1.pdf)

---

## [12. SafeUMM: Safety Alignment of Unified Multimodal Models with Learned Refinement and Utility-Aware Rewards](https://arxiv.org/abs/2612.25141v1)

**作者**：Viet Nguyen, Chi Tran, Anh Nguyen 等 4 位作者  
**分类**：cs.CV, cs.CL  
**发布时间**：2026-12-15

### 📄 论文摘要

Unified multimodal models (UMMs) integrate multimodal understanding and image generation within a single model, but improving safety across both capabilities while preserving utility remains challenging. Our analysis shows that directly optimizing both tasks with GRPO and safety rewards improves understanding safety but does not improve image safety, whereas zero-shot prompt rewriting improves image safety but weakens generation quality on benign prompts. We propose SafeUMM, a safety alignment framework for UMMs that combines learned prompt refinement with utility-aware reward design. SafeUMM uses the model's understanding ability to rewrite harmful generation requests into safer alternatives before image synthesis, while leaving benign requests unchanged. To guide this process, we design rewards that balance safety with helpfulness, preservation of benign intent, and image faithfulness. These rewards discourage the model from achieving safety by discarding useful content. Understanding, refinement, and generation are jointly optimized with GRPO using separate advantages for each branch. Experiments on Janus-Pro and BAGEL show that SafeUMM improves safety in both understanding and generation while largely preserving their general capabilities.

### 🤖 AI 总结

**一句话总结**：Unified multimodal models (UMMs) integrate multimodal understanding and image generation within a single model, but improving safety across both capabilities while preserving utility remains challengi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, SafeUMM, Safety, Alignment, Unified, Multimodal, Models, Learned

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25141v1) | [下载PDF](https://arxiv.org/pdf/2612.25141v1.pdf)

---

## [13. Tour the World Using Internet Photos](https://arxiv.org/abs/2612.25140v1)

**作者**：Laith Tahboub, Vinayak Gupta, Hadi Alzayer 等 4 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Rendering smooth flythroughs from a few Internet photos is hard: the photos cover the scene sparsely and vary in lighting, weather, and transient content. Reconstruction methods are faithful to the observed views but require dense view coverage, while generative models produce sharp frames but can hallucinate. We present WorldTour, a method that generates long, camera-controlled videos in the appearance of a chosen reference photo, without per-scene optimization. We fine-tune a pretrained video world model to condition on the reference photo, the supporting photos, and its own generated frames, using both point-cloud projections and a spatial memory. The model takes scene structure from all photos, appearance from the reference, and temporal continuity from the generated frames. To learn these roles, we train on multiview captures, editing the supporting photos to vary lighting, weather, season, and transient objects while keeping the reference and target video unchanged. On MegaScenes, WorldTour produces coherent flythroughs, including full 360-degree orbits. On both the NeRF-OSR and Wild DL3DV datasets, WorldTour achieves favorable results compared with state-of-the-art methods.

### 🤖 AI 总结

**一句话总结**：Rendering smooth flythroughs from a few Internet photos is hard: the photos cover the scene sparsely and vary in lighting, weather, and transient content. Reconstruction methods are faithful to the ob...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Tour, World, Internet, Photos, Rendering, smooth, flythroughs, few

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25140v1) | [下载PDF](https://arxiv.org/pdf/2612.25140v1.pdf)

---

## [14. BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](https://arxiv.org/abs/2612.25139v1)

**作者**：Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo 等 5 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the endpoint of the sampling trajectory, and obtains any sparsity by removing the lowest-ranked units first. Every sparsity is thus served by the same weights, and can change from one sampling step to the next. To recover the quality lost to pruning, we train a small adapter with 0.9% of the parameters, conditioned on the current sparsity. On ImageNet 256x256, a single frozen DiT-XL/2 with 40% of its compute removed reaches near-dense quality and outperforms pruning methods that correct the weights separately for each sparsity.

### 🤖 AI 总结

**一句话总结**：Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights sep...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, BanDiT, Pruning, Frozen, Transformers, Once, Any, Budget

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25139v1) | [下载PDF](https://arxiv.org/pdf/2612.25139v1.pdf)

---

## [15. SELFPro: Single Image to Editable Element-Level Facade Programs](https://arxiv.org/abs/2612.25137v1)

**作者**：Jiyeon Han, Hiroo Maruyama, Lang Sheng Yun 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

We present SELFPro, an inverse procedural modeling method that recovers an editable facade program from a single image, capturing both the global layout and the detailed structure of individual elements.   Unlike prior approaches limited to predefined assets or restricted parametric forms, SELFPro introduces a hierarchical representation combining facade-level layouts with element-level domain-specific languages (DSLs) for expressive modeling of complex window, balcony, and oriel forms.   To recover this representation, SELFPro combines automatic structural type identification with specialized inference schemes for different facade elements, leveraging architectural repetition and symmetry. By associating repeated instances with shared parametric programs, our method enables fine-grained and consistent editing of facade elements alongside global structural modifications.   Compared with a prior parametric baseline, our method offers greater expressiveness and improved structure recovery. Against the frontier model GPT-6 Astra Light, SELFPro places facade elements comparably and recovers window pane structure more accurately, while producing programs that need far fewer changes per edit, at about one-ninth the runtime.

### 🤖 AI 总结

**一句话总结**：We present SELFPro, an inverse procedural modeling method that recovers an editable facade program from a single image, capturing both the global layout and the detailed structure of individual elemen...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, SELFPro, Single, Image, Editable, Element-Level, Facade, Programs

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25137v1) | [下载PDF](https://arxiv.org/pdf/2612.25137v1.pdf)

---

## [16. OSKA: Open-Schema Skeleton Construction for Diverse Animal Anatomy](https://arxiv.org/abs/2612.25136v1)

**作者**：Tianye Ding, Qixing Huang, Georgios Pavlakos  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Animal pose estimation typically localizes predefined anatomical landmarks, but the diversity of animal anatomy makes this assumption limiting. Different animals require different landmarks, connections, and skeletal representations. We introduce open-schema skeleton construction, a task in which the anatomical skeleton itself must be inferred from a single image, including which landmarks are applicable, how they connect, where they lie, and whether their locations can be reliably established. We propose OSKA, a training-free agentic framework that leverages the anatomical knowledge of vision-language models (VLMs) to construct image-specific skeletons. Rather than predicting the entire skeleton at once, OSKA first identifies anatomical parts and their connections, then progressively grounds individual landmarks using local visual evidence and previously established structure, withholding coordinates that the image does not support. We further introduce VerteSkel, an expert-adjudicated benchmark spanning 100 vertebrate species across ten body plans. Our experiments reveal that directly prompting a frontier VLM frequently fails to localize anatomical joints, even when their identities are provided. Without a predefined landmark schema, OSKA achieves 58.7% joint coverage, compared with 47.2% for direct prediction using the same VLM and 57.9% for individual annotators scored against the adjudicated reference. With the reference landmark inventory provided, OSKA improves joint coverage from 48.4% to 61.2%. Project website: https://jerrygcding.github.io/oska/

### 🤖 AI 总结

**一句话总结**：Animal pose estimation typically localizes predefined anatomical landmarks, but the diversity of animal anatomy makes this assumption limiting. Different animals require different landmarks, connectio...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：OSKA, Open-Schema, Skeleton, Construction, Diverse, Animal, Anatomy, pose

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25136v1) | [下载PDF](https://arxiv.org/pdf/2612.25136v1.pdf)

---

## [17. KAAN: Kolmogorov-Arnold attention network for medical image segmentation](https://arxiv.org/abs/2612.25130v1)

**作者**：Dalia Alzu'bi, A. Ben Hamza  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Medical image segmentation remains a fundamental yet challenging task in computer-assisted diagnosis due to the inherent complexity of anatomical structures, variability in imaging modalities, and the presence of noise and artifacts. These challenges are further exacerbated by heterogeneous backgrounds and irregular object boundaries. To address these issues, we propose a novel U-shaped Kolmogorov-Arnold Attention Network (KAAN) architecture that synergistically integrates convolutional feature extraction with attention-guided Kolmogorov-Arnold network (AttenKAN) blocks. Each AttenKAN block is comprised of a global-local attention mechanism that balances local precision with global awareness, and a DualKAN module that captures anisotropic spatial relationships along width and height dimensions, improving segmentation of elongated or irregular structures, in conjunction with a KAN layer that provides a universal function approximation using Bernstein polynomial basis functions, enhancing nonlinear expressiveness. Extensive quantitative and qualitative evaluations across five publicly available datasets encompassing diverse modalities demonstrate that KAAN consistently achieves state-of-the-art performance, outperforming recent baselines, while maintaining computational efficiency.

### 🤖 AI 总结

**一句话总结**：Medical image segmentation remains a fundamental yet challenging task in computer-assisted diagnosis due to the inherent complexity of anatomical structures, variability in imaging modalities, and the...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：KAAN, Kolmogorov-Arnold, attention, network, medical, image, segmentation, remains

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25130v1) | [下载PDF](https://arxiv.org/pdf/2612.25130v1.pdf)

---

## [18. Reconstruct to Recognize: Geometric Pretraining as a Foundation for Visual Disambiguation](https://arxiv.org/abs/2612.25124v1)

**作者**：Kevin Sheridan, Andrea Cohen, True Price 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

Visual disambiguation ,differentiating images of similar structures or places, remains a critical challenge in 3D reconstruction from photo collections. Recent works have successfully used geometrically pretrained representations as a foundation for pairwise visual disambiguation. However, their effectiveness for the task remains insufficiently understood. We introduce R2R, a method for multi-view visual disambiguation that leverages geometric pretraining at its core. Through data and model scaling ablations, we show that pairwise visual disambiguation performance predictably improves with the pairwise reconstruction performance of the pretrained backbone. We also explore how geometric pretraining impacts out-of-domain generalization for pairwise visual disambiguation and its implications for data efficiency. We demonstrate the effectiveness of multi-view visual disambiguation for the task of outlier frame rejection, where R2R is 4x faster while being more precise than the next best method. Additionally, we show that R2R's built-in multi-view guided matching can be used to improve camera pose estimation AUC at 3° by 28%.

### 🤖 AI 总结

**一句话总结**：Visual disambiguation ,differentiating images of similar structures or places, remains a critical challenge in 3D reconstruction from photo collections. Recent works have successfully used geometrical...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, Reconstruct, Recognize, Geometric, Pretraining, Foundation, Visual, Disambiguation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25124v1) | [下载PDF](https://arxiv.org/pdf/2612.25124v1.pdf)

---

## [19. Understanding and Computing Spatial Frequency Masks in SASNet](https://arxiv.org/abs/2612.25056v1)

**作者**：Haoan Feng  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

SASNet learns spatial masks that attenuate high-frequency features in smooth regions of an image while retaining them in textured areas. Learning these masks requires evaluating and differentiating a second network at every training step. We propose to compute the input masks once from the target photograph. Since sine layers generate harmonics, lower input bands can reproduce detail beyond their nominal frequency range. We estimate this range from networks fitted to six photographs and use the local amplitude of finer detail to set the gain of each successive band. With the hidden gates held fixed, our masks improve whole-image PSNR over an unmasked backbone by 3.33 dB on Kodak at width 128, compared with 3.74 dB for learned input masks. On 22 held-out images, the average advantage of learning the masks decreases from 0.84 dB at width 128 to 0.08 dB at widths 192 and 256, with greater uncertainty near smooth boundaries. Against the released grid implementation with fixed hidden gates, precomputation reduces GPU time per step by 42% at width 128 and 28% at width 256. Replaying recorded masks suggests that their evolution during fitting contributes to the advantage of joint optimization at width 128.

### 🤖 AI 总结

**一句话总结**：SASNet learns spatial masks that attenuate high-frequency features in smooth regions of an image while retaining them in textured areas. Learning these masks requires evaluating and differentiating a ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Understanding, Computing, Spatial, Frequency, Masks, SASNet, learns, attenuate

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25056v1) | [下载PDF](https://arxiv.org/pdf/2612.25056v1.pdf)

---

## [20. NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.25045v1)

**作者**：Zeyu Jiang, Xinhao Liu, Yubin Kuang 等 7 位作者  
**分类**：cs.CV, cs.RO  
**发布时间**：2026-12-15

### 📄 论文摘要

Vision-language models (VLMs) are increasingly used for robot navigation, yet evaluating them in the open world remains difficult: indoor simulations lack real-world visual complexity, real-robot trials are costly to scale, and episode-level success rates hide individual decision errors. We introduce NavMoments, a benchmark that decomposes navigation into step-level decisions across three core questions: where the robot can go now, where it should go next, and whether it remains on track. NavMoments spans six tasks and over 10K questions drawn from both real-world recordings and indoor simulators. To evaluate open-ended path planning without relying on reference trajectories, we annotate about 20K real frames with layered image-space masks of traversable terrain, embodiment-specific obstacles, and occluded ground. Evaluating sixteen proprietary and open-weight VLMs, we find that while simulation broadly preserves model rankings, it obscures critical failure modes that emerge on real footage. In real scenes, only six models outperform image-blind baselines across all tasks, and the strongest open-weight models still trail leading proprietary ones by 14 to 38 percentage points. Even the top-performing models frequently fail on partially occluded paths and need an estimated 6 to 110 seconds per decision, highlighting challenges in accurate open-world reasoning and real-time deployment.

### 🤖 AI 总结

**一句话总结**：Vision-language models (VLMs) are increasingly used for robot navigation, yet evaluating them in the open world remains difficult: indoor simulations lack real-world visual complexity, real-robot tria...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：NavMoments, Benchmarking, Open-World, Navigation, Reasoning, Vision-Language, Models, VLMs

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25045v1) | [下载PDF](https://arxiv.org/pdf/2612.25045v1.pdf)

---

## [21. Agnosia: Removing Harmful Visual Concepts from VLMs without Fine-tuning](https://arxiv.org/abs/2612.25035v1)

**作者**：Luca Zhou, Alessandro Zirilli, Donato Crisostomi 等 5 位作者  
**分类**：cs.CV, cs.AI, cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Alignment training lets vision-language models (VLMs) refuse requests about harmful visual concepts, such as weapons or gore. However, these models can still recognize the concepts, so jailbreak prompts can make them resurface in the model's responses. In this paper, we show that some visual concepts can be removed directly in the vision encoder, making them much harder for an attacker to elicit. We propose Agnosia, a fine-tuning-free method that removes harmful concepts by editing only the vision encoder. Agnosia works in two steps. First, it removes harmful text-defined directions from the visual features passed to the language model while preserving other visual information. Second, it weakens the concept signals that remain inside the vision encoder by making the average features of each harmful concept equal to those of other images. Across seven VLMs ranging from 4B to 32B parameters, Agnosia removes harmful concepts more thoroughly than all tested removal baselines and even three unlearning methods, when every method is allowed the same small loss of general capability. Under the strongest of five jailbreak prompts, it reduces harmful concept mentions to 14%, less than half the rate of any other defense. Finally, Agnosia complements refusal training by reducing mentions of targeted visual concepts while preserving the model's high refusal rate on harmful requests.

### 🤖 AI 总结

**一句话总结**：Alignment training lets vision-language models (VLMs) refuse requests about harmful visual concepts, such as weapons or gore. However, these models can still recognize the concepts, so jailbreak promp...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agnosia, Removing, Harmful, Visual, Concepts, VLMs, without, Fine-tuning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25035v1) | [下载PDF](https://arxiv.org/pdf/2612.25035v1.pdf)

---

## [22. IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing](https://arxiv.org/abs/2612.25016v1)

**作者**：Yidong Huang, Subhojyoti Mukherjee, Krishna Kumar Singh 等 7 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

Instruction-based video editing requires executing the desired transformation while preserving the underlying content, structure, and motion of the source video. However, existing evaluation and reward signals struggle to distinguish intended edits from unintended changes. Vision-language models often overlook subtle spatial and temporal distortions, while pixel-based metrics penalize legitimate appearance transformations. To address these limitations, we introduce IDEdit, a task-aware, 4D-informed preservation score that explicitly evaluates regional appearance preservation and spatiotemporal structural consistency. By leveraging spatial masking, monocular depth estimation, and optical flow, IDEdit provides preservation signals that remain reliable under substantial appearance transformations. Moreover, beyond evaluation, we leverage these signals to improve video editing through preservation-guided data curation and reinforcement fine-tuning (RFT), where our 4D preservation score serves as a reward alongside instruction-following feedback. Across roughly 2,000 edited videos, IDEdit achieves the highest preservation failure detection AUROC among automatic metrics (0.835 overall), while showing stronger alignment with human preservation judgments across local and global edits. At the same training budget of 200K video pairs, filtering with IDEdit raises Kiwi-Edit's FiVE-Bench editing accuracy from 42.4% to 58.2% and reduces perceptual error in unedited regions. As an RFT reward, IDEdit nearly halves structure distance relative to base Kiwi-Edit (85.48 to 43.57). Human evaluators also favor the resulting edits for preservation, with a net preference margin of 35.8 percentage points over the base model.

### 🤖 AI 总结

**一句话总结**：Instruction-based video editing requires executing the desired transformation while preserving the underlying content, structure, and motion of the source video. However, existing evaluation and rewar...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：IDEdit, IDentity-Preserving, Post-Training, Faithful, Video, Editing, Instruction-based, requires

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25016v1) | [下载PDF](https://arxiv.org/pdf/2612.25016v1.pdf)

---

## [23. BADAS-3-Edge: A Driving World Model That Runs on the Dashcam](https://arxiv.org/abs/2612.25011v1)

**作者**：Roni Goldshmidt, Yossi Kindi, Hamish Scott 等 4 位作者  
**分类**：cs.CV, cs.CL  
**发布时间**：2026-12-15

### 📄 论文摘要

Driving world models learn rich representations of how scenes evolve, and models built on them can anticipate collisions, predict future trajectories and estimate ego-motion from a single dashcam. Their size, input resolution and per-frame window recomputation, however, put them far beyond the inexpensive processors inside production dashcams. We present BADAS-3-Edge, a 29M-parameter causal video transformer that carries all four outputs of the 1.04B-parameter BADAS-3.0 model (collision risk, six candidate trajectories with a selector, ego pose and speed) onto a dashcam with a 1 GB NPU. The student is initialised from an in-domain driving world model and distilled from the teacher. A key-value cache and two phase-shifted, weight-shared streams replace the window recomputation and give one output per frame at 8 Hz; over an hour of sustained operation on the camera no step exceeded the frame period. The student ranks collision risk within a few hundredths of AP of models ten to thirty-six times larger, and selecting one of its candidate plans, rather than averaging them, doubles the number of reconstructed real crashes it passes. Controlled studies show that the in-domain world-model prior matters as much as depth for a model this small, and that training through the cache recovers most of the trajectory accuracy that a window-trained model loses when it streams. The student is offered as a hosted model.

### 🤖 AI 总结

**一句话总结**：Driving world models learn rich representations of how scenes evolve, and models built on them can anticipate collisions, predict future trajectories and estimate ego-motion from a single dashcam. The...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：BADAS-3-Edge, Driving, World, Model, Runs, Dashcam, models, learn

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25011v1) | [下载PDF](https://arxiv.org/pdf/2612.25011v1.pdf)

---

## [24. CSVR: Code as a World Simulator, Video Models as Real-Time Renderers](https://arxiv.org/abs/2612.25010v1)

**作者**：Junhao Chen, Saining Zhang, Weiqing Xiao 等 16 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-15

### 📄 论文摘要

An action outside the camera view can determine what a player should do next. CSVR maintains a persistent 3D simulation and projects its state into shaded coarse RGB video for each camera. We train a causal LTX-2.5 renderer on paired engine videos, prioritize incoming guides early in denoising, and overlap generation with decoding. Across six worlds, motion endpoint error on sites where two simulator renders agree is 0.70 pixels with shaded RGB, 0.87 with white mesh and 1.03 with a structural proxy. On WorldDraft, the true timing ranks first among 15 alignments with a separate render in 40 of 48 scenes with simulation guides and 19 with abstract guides. After a viewpoint change, a controller using only displayed frames responds correctly to both action outcomes in seven of eight settings with current RGB guides and none with frozen target poses. A two-step renderer presents 24.01 FPS on one H800 at a median frame age of 1.62 s. With pre-encoded guides, two H800s deliver 25.45 FPS.

### 🤖 AI 总结

**一句话总结**：An action outside the camera view can determine what a player should do next. CSVR maintains a persistent 3D simulation and projects its state into shaded coarse RGB video for each camera. We train a ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, CSVR, Code, World, Simulator, Video, Models, Real-Time

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25010v1) | [下载PDF](https://arxiv.org/pdf/2612.25010v1.pdf)

---

## [25. Can Vision-Language Models Follow the References in Architectural Drawings? A Benchmark of Grounded Links](https://arxiv.org/abs/2612.24993v1)

**作者**：Kamil Sabbagh, Anastasia Volkova, Bayar Pak 等 7 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Drawing sets are read by following links: a dimension gives the distance between two elements, a code names a door, a callout bubble opens a detail on another sheet. No drawing benchmark scores such links with boxes at both ends. We present one. Links are derived by rules from source files, on a CAD tier (Chinese metric plans) and a PDF tier (US bid sets), and kept only if they pass an objective test of the printed value, code width or referenced sheet; a synthetic tier adds links known by construction: 46,445 links of five types. We do not aim to beat the frontier model; we measure it against open-weight systems that run on-premise, since many drawings are confidential and some may not leave the premises. Open VLMs prompted zero-shot on the whole image fail (at most 0.04 on CAD links, 0.25 on callouts). On callout sources of PDFs with a text layer, a detector-plus-reader pipeline (0.88) beats GPT-5.5 by 0.44 [0.15, 0.57] and is not separated from GPT-6 Astra given the sheet index (0.93; one run, contamination not excluded). Dimensions stay unsolved: on covered links of 95 drawing-disjoint blocks, geometry reaches 0.34 and Astra given the scale 0.35 when the whole element must be boxed, and Astra leads (0.63 against 0.39) under a post-hoc rule that a box need only centre on the line. The target figure of a cross-sheet reference has no definition in the file, and its ground-truth tier moves Astra's two-call chain from 0.60 to 0.87. The tests check the source end of a link, not its target, so we audited a sample by hand: three annotators mark 0.955 of 290 decided dimension links correct (0.79 counting unsure) and, almost entirely from one annotator, 0.95 of callout sources and 0.85 of figure boxes; CAD tags (0.20) and the synthetic types stay unconfirmed. Links, protocol and systems are released; sheet renders await permission.

### 🤖 AI 总结

**一句话总结**：Drawing sets are read by following links: a dimension gives the distance between two elements, a code names a door, a callout bubble opens a detail on another sheet. No drawing benchmark scores such l...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Can, Vision-Language, Models, Follow, References, Architectural, Drawings?, Benchmark

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24993v1) | [下载PDF](https://arxiv.org/pdf/2612.24993v1.pdf)

---

## cs.LG

## [26. NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](https://arxiv.org/abs/2612.25112v1)

**作者**：Borun Shi, Alfred Clemedtson  
**分类**：cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.

### 🤖 AI 总结

**一句话总结**：Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：NeoGFM, Prior-Fitted, Graph, Foundation, Model, Node, Link, Tasks

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25112v1) | [下载PDF](https://arxiv.org/pdf/2612.25112v1.pdf)

---

## [27. Recency Decayed Prioritization for Context Estimation in Contextual MDPs](https://arxiv.org/abs/2612.25083v1)

**作者**：Param Budhraja, Aditya Gangrade, Alex Olshevsky 等 4 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-15

### 📄 论文摘要

Deploying reinforcement learning policies in the real world requires adapting to environments whose dynamics vary with external conditions. We model this using the contextual Markov Decision Process (cMDP) framework, in which a family of environments is indexed by a low-dimensional context that is unobserved at deployment. The standard approach pairs a ``universal policy", trained with access to the true context, with a context estimator that infers the context from the observed state-action history. The estimator is trained on a buffer filled over several rounds by progressively more accurate estimators, so transitions collected early are drawn from a state-action distribution far from the one encountered at deployment; sampling the buffer uniformly therefore spends the limited capacity of the estimator on stale data. We instead prioritize experiences, along two complementary notions of informativeness: the difficulty of a transition, measured by the error the estimator currently makes on it, and its recency, measured by the number of rounds elapsed since it was collected. Combining the two yields Recency Decayed Prioritization (RDP), which discounts a transition geometrically in its age rather than discarding old data outright, so that the diversity early rounds provide is retained. Across six Gym and Brax environments and three capacity-matched estimator architectures, prioritization lowers the worst-case robustness gap relative to uniform sampling in every case: by 35 percentage points for the feedforward estimator and by 3--4 percentage points for the recurrent ones.

### 🤖 AI 总结

**一句话总结**：Deploying reinforcement learning policies in the real world requires adapting to environments whose dynamics vary with external conditions. We model this using the contextual Markov Decision Process (...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Recency, Decayed, Prioritization, Context, Estimation, Contextual, MDPs, Deploying

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25083v1) | [下载PDF](https://arxiv.org/pdf/2612.25083v1.pdf)

---

## [28. Multiscale Scientific Machine Learning Needs Scale-Resolved Evaluation and Design](https://arxiv.org/abs/2612.25079v1)

**作者**：Yuxuan Bao, Xingyue Zhang, Mars Liyao Gao 等 4 位作者  
**分类**：cs.LG, cs.CE, math.DS  
**发布时间**：2026-12-15

### 📄 论文摘要

Scientific machine learning often models multiscale systems, whose variability spans many interacting time scales. Machine-learning models of such systems are nevertheless compared with aggregate scores, chiefly the root-mean-square error (RMSE) and the Structural Similarity Index Measure (SSIM). We argue that multiscale scientific machine learning requires scale-resolved evaluation and scale-aware design. The squared normalized RMSE is exactly an energy-weighted average of the errors in each band, so weak-band errors are discounted in proportion to their energy, and a single score merges amplitude and timing errors. We propose a protocol that decomposes the field with a filter bank whose bands sum exactly to the field and reports, for each band, the amplitude ratio, correlation and concordance error, summarized by a band-balanced concordance error (BB-CE). On two synthetic systems with known verdicts, aggregate scores leave failures in different bands indistinguishable or rank them by the system's energy partition, not the defect. On sea surface temperature (SST) in the equatorial Pacific and Global Navigation Satellite System (GNSS) displacements in Cascadia, reconstructed from a few point sensors, three established sparse-sensing architectures do not, without scale-aware design, consistently outperform a ridge regression on the same sensors, which is a strong, simple baseline. A residual correction designed from the per-band diagnosis improves the weak bands, most clearly for SST, where every model's BB-CE falls 7-14% below the baseline's, although the weakest band remains hardest to reconstruct. Open challenges remain: designing stages each responsible for a data-determined range of scales, representing cross-scale interactions, and learning interpretable weak-band dynamics.

### 🤖 AI 总结

**一句话总结**：Scientific machine learning often models multiscale systems, whose variability spans many interacting time scales. Machine-learning models of such systems are nevertheless compared with aggregate scor...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Multiscale, Scientific, Machine, Learning, Needs, Scale-Resolved, Evaluation, Design

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25079v1) | [下载PDF](https://arxiv.org/pdf/2612.25079v1.pdf)

---

## [29. Relay or Counterweight? Downstream Responses to Hidden-Unit and Attention-Head Ablation](https://arxiv.org/abs/2612.25014v1)

**作者**：Mohamed Abdessalem Bal  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-15

### 📄 论文摘要

How does training produce the coupling that ablation reveals as apparent self-repair? We report all 42 predictions from dated protocols frozen before testing, including 16 marked failed. For direct effect $d$ and downstream response $r$, squared-error compensation is $κ=-(2E[dr]+E[r^2])/E[d^2]$, giving $-3$ for a unit-gain relay. Opposition along $d$ can increase total squared displacement. In two-path networks, shared dropout and multiplicative Gaussian noise each gave 9/10 counterweights vs 0/10 (all relays) with independent draws. This contrast survived post hoc correction of relay-biased unit selection. A second preregistered study separated sharing, initialization and penalty. With a linear branch and no noise, penalizing summed sensitivities produced opposition (10/10). Adding a difference penalty reversed it at comparable fit (10/10). With shared noise, equalizing the initial split at fixed function favored cooperation (10/10 paired contrasts). The difference penalty also acted selectively with a nonlinear branch. With linear branches, shared noise gave weak opposition (7/10) and protection in 3/10 (exploratory). In our three-layer induction transformers without dropout, per-example opposition was concentrated in final LayerNorm. Whole-head dropout lowered block coupling detectably only with one mask shared by all readers. In dropout-free Pythia, blocks opposed ablation in induction at 160M and on both tasks at 410M and above (one run per larger size), often after an early relay. Opposition was present at 3% dose at 410M and partly head-specific in induction. A direct denoising test failed in networks trained with shared noise. An unregistered Pythia-70M pilot found no selective opposition to training-like head perturbations and failed its final precision gate. We build on known first-order arguments and measure opposition separately from protection.

### 🤖 AI 总结

**一句话总结**：How does training produce the coupling that ablation reveals as apparent self-repair? We report all 42 predictions from dated protocols frozen before testing, including 16 marked failed. For direct ef...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：or, Relay, Counterweight?, Downstream, Responses, Hidden-Unit, Attention-Head, Ablation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.25014v1) | [下载PDF](https://arxiv.org/pdf/2612.25014v1.pdf)

---

## [30. Weight-Space In-Context Reinforcement Learning](https://arxiv.org/abs/2612.24990v1)

**作者**：Dan Qiao  
**分类**：cs.LG, cs.RO  
**发布时间**：2026-12-15

### 📄 论文摘要

Supervised in-context reinforcement learning (ICRL) agents--such as Algorithm Distillation (AD), Decision-Pretrained Transformers (DPT), and Recurrent Algorithm Distillation (RAD)--invoke a sequence model at every control step, even when consecutive actions rely on the same task information. We ask what happens when a context model trained purely on offline action trajectories produces an executable policy in weight space rather than a single action, and how long that policy can act independently between refreshes. In Weight-Space In-Context Reinforcement Learning, a frozen experience encoder maps raw interaction history (s,a,r) into the parameters of a lightweight native MLP policy--unifying Folded Concat, Foldable FiLM, and Residual Full-Weight Linear Hypernetworks without critics or saved teacher weights. Across 135 sealed unseen tasks in three continuous-control suites (5 meta-seeds), Periodic FiLM outperforms matched Action-DPT while achieving 47x-60x faster serial control (24x-44x including simulation), and also exceeds Streaming DPT, RAD (32x-38x faster serial control), Action-AD, and multi-task BC; on Meta-World ML1 reach-v3 (50 unseen goals), Frozen FiLM reaches 53.0% success versus 37.7% for RAD and 32.3% for DPT. We further uncover two surprising empirical phenomena: (i) optimal refresh frequency reverses across regimes--a single update suffices on stationary HalfCheetah-Dynamics, whereas frequent updates are vital for sparse-reward exploration; and (ii) Offline Likelihood-Control Misalignment, whereby standard validation-NLL checkpoint selection reverses the ranking between a full-weight generator and Action-DPT on HalfCheetah-Velocity. Finally, generated native policies initialize unmodified online PPO directly with zero extra distillation, beating post-hoc DPT distillation on all four continuation suites.

### 🤖 AI 总结

**一句话总结**：Supervised in-context reinforcement learning (ICRL) agents--such as Algorithm Distillation (AD), Decision-Pretrained Transformers (DPT), and Recurrent Algorithm Distillation (RAD)--invoke a sequence m...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, Weight-Space, In-Context, Reinforcement, Learning, Supervised, ICRL, agents--such

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.24990v1) | [下载PDF](https://arxiv.org/pdf/2612.24990v1.pdf)

---

