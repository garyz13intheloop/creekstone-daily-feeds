# arXiv AI 论文日报 | 2026-12-12

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (17 篇)
- [cs.AI](#csAI) (6 篇)
- [cs.LG](#csLG) (5 篇)
- [cs.CL](#csCL) (2 篇)

---

## cs.AI

## [1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333v1)

**作者**：Jiacheng Zhu, Yuxiang Wei, Fred Zhang 等 25 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of frontier models. Our benchmark consists of 29 long-horizon, open-ended research tasks on large-scale architectures, realistic LLM training stacks and an 8-GPU node. Key to the realism and difficulty of the benchmark is \emph{chain-of-environments}, where an agent carries its deliverable from one task into the next, an evaluation setup that mirrors the full R\&D cycle of frontier models. For instance, in the ``full-loop'' setting, we take 5 of the 29 tasks, on pre-training, mid-training, SFT, RL and RLHF, and evaluate an agent in building an LLM from scratch. We complement each open-ended task with a frontier bar: a level of performance, set by human experts, that an agent must reach to solve the task. We find our benchmark extremely difficult for current models: across 8 frontier models, the best can reach the bar at a rate of 3.4\% (pass@1). Overall, our benchmark suggests a meaningful gap between current AI capabilities and full RSI.

### 🤖 AI 总结

**一句话总结**：AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Mini-Frontier-Lab, Can, Automate, Research, Train, Language, Models

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17333v1) | [下载PDF](https://arxiv.org/pdf/2612.17333v1.pdf)

---

## [2. Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts](https://arxiv.org/abs/2612.17306v1)

**作者**：Augusto Camargo  
**分类**：cs.AI, cs.CY  
**发布时间**：2026-12-10

### 📄 论文摘要

AI alignment involves both making systems follow intended objectives and deciding whose intentions and values should guide them. Technical control and independent safety evaluation do not, by themselves, establish the legitimacy of those choices or the accountability of the institutions making them.   This perspective examines alignment through seven representational shifts drawing on sociology, industrial history, urban planning, oncology, and philosophy of technology. The tobacco precedent distinguishes declared benevolence from independently supported assurance; urban planning separates operational safety from contested social purposes; oncology motivates differentiated risk assessment and adaptive intervention. A dialogue with Shannon Vallor's AI mirror raises questions about human agency and, drawing on her published talk abstract, epistemic dispossession. Demis Hassabis's call for research outside technology companies connects technical safeguards with independent scrutiny. Each shift makes its assumptions, questions, and limits explicit.   Building on work on normative and technical alignment, the article develops a definition-matching distinction, five conceptual propositions, and a Dual Alignment Framework. The framework examines system behavior alongside institutional accountability: who can authorize, contest, and revise objectives, and what evidence supports confidence in the resulting behavior? Reliable behavior and legitimate objective-setting require distinct but interacting forms of scrutiny. The contribution is an analytical instrument for AI safety and governance, not an empirically validated solution. Its analogies establish neither equivalence between industries nor the effectiveness of proposed interventions.

### 🤖 AI 总结

**一句话总结**：AI alignment involves both making systems follow intended objectives and deciding whose intentions and values should guide them. Technical control and independent safety evaluation do not, by themselv...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Smoke, Waters, Benevolent, Intentions, Unintended, Consequences, Perspective, Alignment

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17306v1) | [下载PDF](https://arxiv.org/pdf/2612.17306v1.pdf)

---

## [3. Intervened partial replay for multi-turn agent trajectory repair](https://arxiv.org/abs/2612.17271v1)

**作者**：Hanav Modasiya, R. Patrick Xian, Ahmed Alaa 等 4 位作者  
**分类**：cs.AI, cs.CL, cs.MA  
**发布时间**：2026-12-10

### 📄 论文摘要

The growing presence of AI agents in real-world applications is contrasted by their very limited reliability in task execution, resulting in agent failures that are intrinsically context-dependent and laborious to fix on a case-by-case basis. Failures in multi-turn interactions often occur at long horizons that are hard to foresee at task initiation. To understand and mitigate these failures, we consider measuring agent reliability in multi-turn interactions as life testing and construct local insertion fixes through agent-agent interactions. Inspired by repair mechanisms in conversations and programs, we propose an offline replay method to produce quality instruction interventions using best-of-N sampling, which induce behavioral changes in the agent trajectory leading to repair. Our replay-based approach delegates trajectory intervention to a separate agent, thereby eliminating the cognitive capacity needed for self-initiated repair. Using a single, localized feedback around the failure onset within the agent trajectory, we reduce the inference cost and demonstrate significant performance improvement on existing long-horizon agent tasks without any model capability enhancement, as quantified by the success rate and turn-indexed survival metrics. The results offer insights to designing verbalized controls to shape multiagent interactions that underlie many existing AI agent operations.

### 🤖 AI 总结

**一句话总结**：The growing presence of AI agents in real-world applications is contrasted by their very limited reliability in task execution, resulting in agent failures that are intrinsically context-dependent and...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, Intervened, partial, replay, multi-turn, trajectory, repair, growing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17271v1) | [下载PDF](https://arxiv.org/pdf/2612.17271v1.pdf)

---

## [4. FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241v1)

**作者**：Yi-Chia Chen, Kha Vu Chan, Manh Nguyen 等 12 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert human assessment. Our model exists first and foremost as a research artifact: It enables the community, for the first time in detail, to assess how mathematical competence emerges in a language model. The competition results serve primarily to show that it clears a meaningful bar of mathematical performance: In a complete six-problem evaluation the system scored 21 / 42 points on the IMO26 problems, receiving full credit on Problems 1, 4, and 5, exceeding the Bronze threshold of 16 / 42. Higher-budget reruns reproduced full-credit solutions on Problems 1, 4, and 5 The same human expert verified our 28 / 42 result on IMO 2025, equivalent to a Silver medal. Our approach combines supervised fine-tuning, multi-agent on-policy full-vocabulary distillation, and a proof-search procedure that generates, verifies, refines, and selects candidate solutions. We completed training and publicly released the evaluated weights before the IMO 2026 examination began, establishing a verifiable cutoff that rules out training on the subsequently released competition problems and solutions. We release model weights, intermediate checkpoints, training data and code, selected proofs, complete reasoning traces, grading records, and a containerized inference harness. By fixing the weights before IMO26, opening every stage of the pipeline, and having an expert human grader verify our results, we set a standard for transparent and reproducible development and evaluation of AI mathematical reasoning.

### 🤖 AI 总结

**一句话总结**：We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, cod...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, FM-Pochi-32B, Beyond, Open, Weights, Fully, IMO-Medalist, Study

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17241v1) | [下载PDF](https://arxiv.org/pdf/2612.17241v1.pdf)

---

## [5. Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents](https://arxiv.org/abs/2612.17231v1)

**作者**：Akshat Pandey, Aryan Jain, Sarwari Mallela 等 4 位作者  
**分类**：cs.AI, cs.CV, cs.MA  
**发布时间**：2026-12-10

### 📄 论文摘要

Tool-calling agents let language models act through external APIs and are now used in many assistants and automation pipelines. Existing works improve tool planning by adding a large reviewer model that checks every provisional call, or by structuring the problem with graphs and search-based methods. These approaches have two problems. They are costly, because they run a heavy model on every call, even for simple tasks that a small model could handle. They are also not deterministic: an LLM reviewer can hallucinate, so it may approve a wrong plan or break a correct one, and the outcome cannot be predicted in advance. We propose a JEV-based architecture that adds certainty to planning at lower cost. A Qwen3-4B[17] planner writes a typed intermediate representation (IR) with explicit data references, return types and a safe/danger tag; JEV, a decision-only verifier that returns label probabilities and is applied with a fixed threshold, screens the plan before execution and each step after it; and a 27B editor and judge run only when JEV flags a problem. We compare with Reinforced Agent (GPT-4o with an o3-mini reviewer) on BFCL. On BFCL Non-Live, our 4B planner matches the reviewer system (91.2 vs. 91.8 relevance, and above the 90.9 of GPT-4o alone) while using 9.5x fewer reviewer calls, 19x less harm (0.6% vs. 11.7%) and a 2.9x higher help : harm ratio (9.1:1 vs. 3.1:1). LoRA tuning raises relevance to 94.9, and typed IR is broken less by the reviewer than a graph plan (help : harm 9.1:1 vs. 3.7:1). Similar performance is seen on TaskBench and τ2-bench. Typed plans with selective, probabilistic verification thus match a large reviewer at a fraction of the cost.

### 🤖 AI 总结

**一句话总结**：Tool-calling agents let language models act through external APIs and are now used in many assistants and automation pipelines. Existing works improve tool planning by adding a large reviewer model th...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Typed, Plans, Lightweight, Judges, Rethinking, Representation, Verification, Tool-Calling

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17231v1) | [下载PDF](https://arxiv.org/pdf/2612.17231v1.pdf)

---

## [6. Weight Space Misfolding](https://arxiv.org/abs/2612.17230v1)

**作者**：Chris von Csefalvay, Pranav Doma, Achyuthan Unni Krishnan 等 4 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

Weight space editing changes a neural network's knowledge, behaviour and alignment through direct modification of its weights. Model-mediated weight space manipulation, also known as weight space programming or intra-weight injection, has emerged as a capability of advanced frontier models. While it offers benefits for gradient-free adaptation, it also creates an opportunity for one model to induce unauthorised behaviour in another. We call this weight space misfolding, by analogy with protein misfolding in prion disease, and consider both direct interference and hypothetical onward propagation. The asymmetry between an attacker seeking a harmful intervention, who merely needs to generate the payload attack once, and a defender who needs to find that needle in the haystack of weights, creates an impossible choice for the latter: they can either prohibit weight editing altogether, forfeiting its benefits, or be bound to cover the burden and cost. We develop a threat model and a non-exhaustive taxonomy covering factual substitution, capability denial and selective omission, including offensive uses of selective unlearning, then illustrate it on the basis of three selected case studies using the IWIBench interface. We find that while targeted disruption is possible, the limitations in reliability and functional preservation are significant. While the cases explored in this paper do not demonstrate self-propagation or actual offensive capabilities, it is abundantly clear that the building blocks are present and identifiable in frontier models. While these cases by no means directly establish self-propagation, they show why imperfect editing capabilities can still pose a security risk. We examine defensive approaches, including control of the path from authorised editing to deployment, acceptance and recovery requirements and the implications for physical AI.

### 🤖 AI 总结

**一句话总结**：Weight space editing changes a neural network's knowledge, behaviour and alignment through direct modification of its weights. Model-mediated weight space manipulation, also known as weight space prog...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Weight, Space, Misfolding, editing, changes, neural, network's, knowledge

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17230v1) | [下载PDF](https://arxiv.org/pdf/2612.17230v1.pdf)

---

## cs.CL

## [7. ATLAS: Agentic ASR Tuning for Research Labor Scaling](https://arxiv.org/abs/2612.17287v1)

**作者**：Masao Someki, Samuele Cornell, Kuang-Da Wang 等 4 位作者  
**分类**：cs.CL, eess.AS  
**发布时间**：2026-12-10

### 📄 论文摘要

Multilingual automatic speech recognition (ASR) models now cover a wide range of languages, but adapting them to a specific low-resource language still requires substantial research labor. This labor does not scale easily, because adaptation to each new language remains dependent on human trial-and-error. We tackle this bottleneck by introducing \textit{A}gentic ASR \textit{T}uning for Research \textit{LA}bor \textit{S}caling (\textit{ATLAS}), an open-source agent workflow built on ESPnet3 that automates iterative experimentation. Given a natural-language objective and an initial recipe, ATLAS executes experiments and accumulates empirical knowledge to guide subsequent decisions. We evaluate ATLAS in two complementary settings: low-resource ASR tasks on seven languages for assessing the agent's capability to autonomously adapt systems, and the 100-hour subset of LibriSpeech as a controlled setting for analyzing compute and research labor efficiency. We compare against Optuna, a standard hyperparameter-optimization framework, zero-shot multilingual ASR baselines and expert human tuning in terms of ASR performance. Results suggest that autonomous agents can reduce manual trial-and-error in low-resource ASR, approaching strong non-agent performance on most languages while requiring substantially less human effort.

### 🤖 AI 总结

**一句话总结**：Multilingual automatic speech recognition (ASR) models now cover a wide range of languages, but adapting them to a specific low-resource language still requires substantial research labor. This labor ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：ATLAS, Agentic, ASR, Tuning, Research, Labor, Scaling, Multilingual

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17287v1) | [下载PDF](https://arxiv.org/pdf/2612.17287v1.pdf)

---

## [8. Combinatorial grammar without lexical conservation in the Voynich codex](https://arxiv.org/abs/2612.17262v1)

**作者**：Per E. Kummervold  
**分类**：cs.CL  
**发布时间**：2026-12-10

### 📄 论文摘要

The early-fifteenth-century Voynich manuscript (Yale University, Beinecke MS 408) contains roughly 38,000 words written in an undeciphered script across botanical, astronomical, anatomical and recipe folios. Although five scribal hands and two statistical dialects have been distinguished, computational analyses remain divided because word-frequency scaling and character entropies resemble natural language whereas decipherments fail. Here, an analysis of a locked single-codex partition leaving 125 of 226 indexed pages (55.3%) unopened shows that the script reduces to eleven functional sign classes governed by a shared two-dimensional transition graph, yet its scribes systematically overwrite the remaining word-distinguishing slots to satisfy physical page layout. Unsupervised distributional clustering retains 91.9% of within-word spelling predictability at eleven classes (88.1% blind test), and a 24-link planar topology accounts for 98.3% of recurring vocabulary on unseen validation pages (97.8% blind test), unifying all five scribes along one routing gradient (P = 2.2 x 10^-9). Across page-top headroom, wrapped right margins (38.5-fold enrichment versus 0.97-fold across 108,836 medieval Latin manuscript words), vertically alternating left margins and pre-drawn illustration outlines, scribes alter or truncate load-bearing word positions without contextual recoverability, and word-boundary memory resets across every line break in all five hands. These findings indicate rule-governed visual composition rather than conservation of an encoded linguistic text.

### 🤖 AI 总结

**一句话总结**：The early-fifteenth-century Voynich manuscript (Yale University, Beinecke MS 408) contains roughly 38,000 words written in an undeciphered script across botanical, astronomical, anatomical and recipe ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Combinatorial, grammar, without, lexical, conservation, Voynich, codex, early-fifteenth-century

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17262v1) | [下载PDF](https://arxiv.org/pdf/2612.17262v1.pdf)

---

## cs.CV

## [9. MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347v1)

**作者**：Kartik Narayan, Tian Cao, Zhen Yang 等 8 位作者  
**分类**：cs.CV, cs.AI, cs.IR  
**发布时间**：2026-12-10

### 📄 论文摘要

Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral components of reasoning. This setup fails to capture challenges such as cross-image evidence aggregation, visual disambiguation, and reasoning over distributed visual context. To quantify these limitations, we introduce MI-MMSearch, a benchmark of 339 questions spanning 1-image, 2-image, and 3-image settings. Our tasks require joint reasoning over interconnected visual and textual evidence distributed across multiple images and external knowledge sources, preventing reliance on single-image or text-only shortcuts. The evaluations of state-of-the-art multimodal search agents on our benchmark reveals significant performance degradation as image cardinality increases, exposing failures in cross-image grounding, planning, and multimodal tool use. These findings highlight the need for deeper integration of visual evidence in future MLLM-based research agents.

### 🤖 AI 总结

**一句话总结**：Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow mul...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MI-MMSearch, Multi-Image, Vision, Centric, Benchmark, Multimodal, Agentic, Search

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17347v1) | [下载PDF](https://arxiv.org/pdf/2612.17347v1.pdf)

---

## [10. Code as Pixels: Language Model Programs for Better Image Diffusion](https://arxiv.org/abs/2612.17346v1)

**作者**：Hongyang Du, Yunfei Xie, Cheng Wan 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via inversion, velocity editing, or attention manipulation, yet entangled latent representations remain hard to control. We argue that precise control belongs instead in explicit pixel space, and introduce Code as Pixels, a training-free framework that guides image diffusion with language model programs. At an intermediate step, we decode the one-step clean latent estimate for a coding agent to inspect and edit pixels, then re-encode and denoise only the modified region. In single-round text-to-image generation, Code as Pixels sets open-source state of the art on six of seven benchmarks, surpassing Qwen-Image and Nano-Banana-Pro overall. Within three refinement rounds, it enables frozen text-to-image models to perform single-turn and drift-free multi-turn editing without fine-tuning, surpassing Nano-Banana-2 and GPT-Image-2. Scaling test-time compute further lifts frozen MiniMax-H3-Image past proprietary Nano-Banana-3. Code as Pixels thus pairs deterministic code for precise control with diffusion for realistic generation and editing.

### 🤖 AI 总结

**一句话总结**：Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, Code, Pixels, Language, Model, Programs, Better, Image

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17346v1) | [下载PDF](https://arxiv.org/pdf/2612.17346v1.pdf)

---

## [11. VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing](https://arxiv.org/abs/2612.17345v1)

**作者**：Li-Zhong Szu-Tu, Ting-Lin Wu, Chia-Jui Chang 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Museum specimens sealed in jars of preserving fluid or embedded in resin can only be photographed through their containers, where straight-ray methods bake the refraction into the object. Implicit methods trace refracted rays through a closed container but render at less than one frame per second, while fast Gaussian methods handle only one open water surface or thin glass that does not bend light. We present VITRO, a Gaussian ray tracing method that refracts each ray through a closed container and confines a medium to its interior. With the container, medium, and object kept separate, the object renders alone at 394 FPS, over 4,000x faster than implicit methods. In real captures, however, occluders and reflections leave some directions poorly observed, wrapping the extracted object in a semi-transparent haze that the medium hides until the container is removed. We suppress this haze by adapting two priors to refracted rays: a Refracted Visual Hull (RVH) that marks empty space during training, and a Referenced Iterative Dataset Update (Ref-IDU) that repairs object-only renders with a diffusion model guided by the distorted photographs. On seven objects captured in water-filled containers with pseudo ground truth, VITRO halves the Chamfer distance of the best implicit, Gaussian, or coding-agent baseline (1.96 vs. 3.86 mm). On real specimens, including three jars we imaged, adding RVH and Ref-IDU reduces haze magnitude by about two-thirds, particularly in novel views. Project page: https://sytwu.github.io/VITRO/

### 🤖 AI 总结

**一句话总结**：Museum specimens sealed in jars of preserving fluid or embedded in resin can only be photographed through their containers, where straight-ray methods bake the refraction into the object. Implicit met...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：VITRO, Extracting, Objects, Sealed, Refractive, Containers, Gaussian, Ray

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17345v1) | [下载PDF](https://arxiv.org/pdf/2612.17345v1.pdf)

---

## [12. SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)

**作者**：Md Haider Zama, David Romero, Salman Khan 等 5 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Video diffusion models can synthesize visually realistic scenes but often struggle to generate physically plausible motion and interactions. Recent approaches address this limitation by transferring knowledge from separately pretrained video understanding models. We investigate whether useful physical guidance can instead be obtained from the generative model itself. Our approach builds on a simple observation: conditioning a video model on sparse keyframes improves the physical plausibility of the videos generated through interpolation. Motivated by this property, we introduce SoPhy, a method for improving physical plausibility with self-distillation. We first adapt a pretrained video diffusion model to keyframe interpolation and use it as a teacher for a student without the additional keyframe information. By aligning pairwise relations between their intermediate features, we transfer the physical plausibility benefits of interpolation to video generation. We update the teacher through an exponential moving average of the student to benefit from improved physical plausibility. Our experiments demonstrate improved physical plausibility over representation alignment baselines using large pretrained models.

### 🤖 AI 总结

**一句话总结**：Video diffusion models can synthesize visually realistic scenes but often struggle to generate physically plausible motion and interactions. Recent approaches address this limitation by transferring k...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Diffusion, SoPhy, Physically, Plausible, Video, Generation, via, Self-Distillation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17344v1) | [下载PDF](https://arxiv.org/pdf/2612.17344v1.pdf)

---

## [13. MAGE: Metric Agentic Geometry Estimation using Accidental Rulers](https://arxiv.org/abs/2612.17342v1)

**作者**：Guangzhao He, Linyi Jin, Pratul P. Srinivasan 等 11 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Modern geometry estimation models can reliably recover relative scene geometry from an image or video, but often struggle to accurately estimate its metric scale. Learning to estimate scale accurately requires large amounts of real-world data, which are difficult to collect outside of controlled indoor environments or driving vehicles. As a result, current metric depth estimators rely heavily on synthetic datasets or narrow sensor domains, causing severe generalization errors when applied to arbitrary and unconstrained real-world inputs. In this work, we unlock vast quantities of in-the-wild supervision by leveraging accidental rulers - objects present in images and videos, whose physical dimensions are known or can be found on the Internet. To utilize these cues, we introduce an agentic pipeline that automatically identifies these rulers, retrieves their physical size distributions, and uses them as scale references to convert relative geometry into accurate metric depth. Using this pipeline, we curate a diverse metric depth dataset of 100K frames derived from 2.3 million video clips, and use it to train a monocular metric depth model. Our model outperforms existing state-of-the-art baselines, reducing average absolute relative error by 24.2% on standard metric depth benchmarks across a varied collection of indoor and outdoor datasets, demonstrating that our agentic data curation pipeline offers a highly effective approach to obtaining scalable 3D vision training data grounded in real-world metric scale.

### 🤖 AI 总结

**一句话总结**：Modern geometry estimation models can reliably recover relative scene geometry from an image or video, but often struggle to accurately estimate its metric scale. Learning to estimate scale accurately...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：MAGE, Metric, Agentic, Geometry, Estimation, Accidental, Rulers, Modern

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17342v1) | [下载PDF](https://arxiv.org/pdf/2612.17342v1.pdf)

---

## [14. SoundingBoxes: What, When, and Where Sounds Occur in Videos](https://arxiv.org/abs/2612.17343v1)

**作者**：Mengyu Yang, Oriol Nieto, Johannes Imort 等 10 位作者  
**分类**：cs.CV, cs.SD  
**发布时间**：2026-12-10

### 📄 论文摘要

Understanding the sounds in a video requires knowing what each sound is, when it occurs, and where it is coming from. Existing works address these questions through separate tasks, such as sound source localization, diarization, sound event detection, and captioning, leading to specialized models and disconnected outputs. We instead unify these into one task called dense audio-visual grounding and train a single model, SoundingBoxes, that jointly captions, timestamps, transcribes, and localizes every sound event. To train our model, we develop an annotation pipeline that cascades specialized and reasoning models to generate labels at scale. On a new benchmark that evaluates all three jointly, SoundingBoxes nearly doubles the accuracy of Gemini 3.1 Pro. It also achieves the state of the art on sound source localization and speaker attribution, while remaining competitive on timestamping and captioning.

### 🤖 AI 总结

**一句话总结**：Understanding the sounds in a video requires knowing what each sound is, when it occurs, and where it is coming from. Existing works address these questions through separate tasks, such as sound sourc...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SoundingBoxes, What, When, Where, Sounds, Occur, Videos, Understanding

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17343v1) | [下载PDF](https://arxiv.org/pdf/2612.17343v1.pdf)

---

## [15. Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)

**作者**：Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee 等 8 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven video motion editing. First, a coding agent measures the motion of the source video as point tracks with vision tools and writes code that turns these source tracks into target tracks for the prompt. We then use a track-conditioned video-to-video model to generate the edited video. The target tracks specify where each tracked point moves, so the model follows the edit instead of inferring it from text. The unchanged tracks preserve the rest of the scene. Finally, a fresh session of the agent reviews the result and, if the user approves, revises the tracks. Experiments on edits to actions, interactions, and physical events show that our method improves edit accuracy and preservation compared with open video editors and commercial video generation models. Project page: https://agentic-video-motion-editing.github.io/

### 🤖 AI 总结

**一句话总结**：Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agentic, Video, Motion, Editing, Point, Tracks, Many, edits

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17336v1) | [下载PDF](https://arxiv.org/pdf/2612.17336v1.pdf)

---

## [16. Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding](https://arxiv.org/abs/2612.17323v1)

**作者**：Deheng Zhang, Letian Shi, Sayan Deb Sarkar 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Video spatial reasoning requires models to integrate visual information across frames to understand spatial relationships. Models trained with final-answer-only supervision can exploit biases in the training distribution without learning to identify the visual evidence that supports their predictions. This motivates explicit supervision of both what spatial evidence a model should extract and how it should reason from that evidence. We present Thinking with Spatial Evidence, a framework for learning task-driven 3D evidence grounding and spatial question answering by reasoning on the same geometric evidence. Our approach decomposes spatial question answering into two stages. First, the vision-language model (VLM) predicts task-driven object instances as frame-wise oriented 3D bounding boxes. Using estimated camera poses, these predictions are aligned and fused into a shared reference coordinate frame. Second, the VLM answers the question based on both the video and the predicted 3D evidence. We supervise evidence grounding and evidence-conditioned spatial reasoning with stage-specific objectives. For evidence grounding, we combine structured-output supervision with a multi-view reprojection objective that enforces geometric consistency across views. For question answering, we distill geometric computation rules into the answering VLM through chain-of-thought (CoT) supervision, and generate response from the video, question, and boxes. Compared with a direct-answer-only baseline, our model improves performance by 13.1 points on ReVSI. By directly supervising the 3D evidence underlying spatial answers, Thinking with Spatial Evidence teaches models not only to predict the correct answer, but also to identify and reason from the spatial evidence. Our code, checkpoints will be publicly available. Project page: https://insait-institute.github.io/EvidenceThinker/

### 🤖 AI 总结

**一句话总结**：Video spatial reasoning requires models to integrate visual information across frames to understand spatial relationships. Models trained with final-answer-only supervision can exploit biases in the t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Thinking, Spatial, Evidence, 3D-Grounded, Learning, Video, Understanding, reasoning

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17323v1) | [下载PDF](https://arxiv.org/pdf/2612.17323v1.pdf)

---

## [17. Learning Without Looking Back: Spherical Prototype Routing and Chebyshev Adaptation for Domain-Incremental Learning](https://arxiv.org/abs/2612.17312v1)

**作者**：Soham Lahiri, Bikash Santra  
**分类**：cs.CV, cs.AI, cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Domain-incremental learning (DIL) requires adapting to sequential domains without catastrophic forgetting or access to domain identities at inference. We propose ScePA, a rehearsal-free framework that integrates spherical prototype-based domain routing with parameter-efficient continual adaptation. First, our k-nearest-neighbor Domain Spherical Codebooks (kNN-DSC) identify domains by aggregating top-$k$ cosine similarities over spherical prototypes constructed from frozen DINOv3 features. Second, we introduce domain-specific low-rank adaptation of higher-order Chebyshev coefficients in a pretrained Kolmogorov--Arnold Network (ChebyKAN), with GPM-inspired null-space initialization to mitigate cross-domain interference. Third, a regularized shared classifier reduces parameter overhead while limiting forgetting through weight anchoring and cosine constraints. Experiments across six DIL benchmarks demonstrate strong routing and classification performance with limited forgetting. On DomainNet, kNN-DSC achieves $91.01\%$ routing accuracy and $88.28\%$ macro-F1, exceeding the strongest baselines by $6.72$ and $8.06$ percentage points, respectively. ScePA achieves oracle/routed average accuracies of $75.45/74.29\%$, $91.30/91.56\%$, and $99.54/99.54\%$ on DomainNet, Office-Home, and PACS, respectively, with oracle accuracy gains of $6.34$, $2.70$, and $0.70$ points over the strongest reported baselines. These results demonstrate the effectiveness of combining explicit domain routing with interference-aware coefficient-space adaptation for rehearsal-free DIL.

### 🤖 AI 总结

**一句话总结**：Domain-incremental learning (DIL) requires adapting to sequential domains without catastrophic forgetting or access to domain identities at inference. We propose ScePA, a rehearsal-free framework that...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Learning, Without, Looking, Back, Spherical, Prototype, Routing, Chebyshev

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17312v1) | [下载PDF](https://arxiv.org/pdf/2612.17312v1.pdf)

---

## [18. Know Where Photos Don't: A Place-Knowledge Prior for Image Geolocation](https://arxiv.org/abs/2612.17307v1)

**作者**：Dinura Dissanayake, Vishal M. Patel  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Worldwide image geolocators learn from geotagged images, yet these images cover the world unevenly. In MP-16, the standard training set, 28% of inhabited 71 km cells contain no photos and 59% have at most five photographers. A gazetteer like GeoNames does not have this gap. We call a cell inhabited when GeoNames lists a populated place in it, so every inhabited cell, photographed or not, comes with a named place, region, and country. We turn this knowledge into a training-free prior that plugs into any geolocator. CLIP matches the query photo against GeoNames descriptions of 15,850 inhabited cells, and the resulting text prior re-scores the candidates that the geolocator proposes with no geotagged training photos and no retraining. A few hyperparameters per model are selected on a labeled validation split under one rule. Across four distinct geolocator families (GeoCLIP, G3, GeoRanker, and the OSV-5M baseline) and five test sets, it significantly improves 31 of 38 comparisons and never significantly hurts at 200 km or beyond. On held-out images from sparse cells, it adds 2.1 to 11.5 points at 750 km and enables GeoCLIP to match or exceed zero-shot open MLLMs that we tested at country scale. Used standalone, the prior is not beaten by any specialized geolocator at 750 km in these sparse cells. Geolocators pull ahead only as training coverage grows, and adding targeted photos to a retrieval database helps only the cells that receive them, confirming that visual coverage still matters at city scale. Ablations verify that the gain comes from the correct place names rather than a population prior. We release coverage-stratified test splits alongside a leakage audit of YFCC4k. Our project page https://dinuransika.github.io/know-where-photos-dont/

### 🤖 AI 总结

**一句话总结**：Worldwide image geolocators learn from geotagged images, yet these images cover the world unevenly. In MP-16, the standard training set, 28% of inhabited 71 km cells contain no photos and 59% have at ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Know, Where, Photos, Don't, Place-Knowledge, Prior, Image, Geolocation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17307v1) | [下载PDF](https://arxiv.org/pdf/2612.17307v1.pdf)

---

## [19. Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators](https://arxiv.org/abs/2612.17285v1)

**作者**：Qianqi Yan, Jinru Han, Kaizhi Zheng 等 5 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

Image and video generators are increasingly tested as visual reasoners: given a problem as an image, they must generate the answer. When they succeed, it is unclear whether the reasoning happened in pixels or in words, and when they fail, whether they lacked the answer or the ability to draw it. We separate these cases with PixelProbe, a diagnostic suite curated from existing benchmarks: 1,800 problems from ten benchmarks, from text-only math to visual math to mazes, ARC and Queens, posed in paired views: solve and draw the answer, draw an answer we give, and answer in the model's own words. We test generators grouped by where reasoning can happen: in the denoiser, in a vision-language encoder, or in written text. Only one model solves text and visual math, and it does so by reasoning in text and rewriting the task into an instruction that states the answer; all others, including a unified model with its thinking mode on, solve almost nothing. Yet the same models draw a given answer most of the time, and one model's thinking trace states the correct answer for 28% of numeric problems while its image shows none of them; the successful model draws the value its rewritten instruction states in 98% of filled answer boxes. Apparent solving in pixels is mostly a shortcut: models solve the mazes whose path follows the outer corridor and few others, and given the full solution they still cannot draw ARC grids or Queens boards. Today's generators reason in words, not pixels, and fail most at carrying the answer from words to the image.

### 🤖 AI 总结

**一句话总结**：Image and video generators are increasingly tested as visual reasoners: given a problem as an image, they must generate the answer. When they succeed, it is unclear whether the reasoning happened in p...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Do, Generators, Think, Pixels?, Locating, Reasoning, Image, Video

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17285v1) | [下载PDF](https://arxiv.org/pdf/2612.17285v1.pdf)

---

## [20. Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead](https://arxiv.org/abs/2612.17284v1)

**作者**：Jessica Bader, Mateusz Pach, Serge Belongie 等 5 位作者  
**分类**：cs.CV, cs.AI, cs.LG  
**发布时间**：2026-12-10

### 📄 论文摘要

Telling whether a video plays forward or backward, the Arrow of Time (AoT), is a natural test of temporal understanding in video and world models. We revisit evaluations of AoT and reveal that asymmetric video codec artifacts persist in videos and their embeddings, providing shortcuts to solving the AoT. To investigate reliance on these cues, we introduce two complementary approaches: COCOCHAOS measures sensitivity to video codec information, and AoT Codec-Free evaluates performance when video codec cues are unavailable. Using two common evaluation paradigms, probing and violation of expectation, we find that AoT assessment is sensitive to video codec artifacts, suggesting that some performance previously attributed to semantic AoT understanding may instead arise from video codec shortcuts. Code is available at https://github.com/gmum/aot-cheat.

### 🤖 AI 总结

**一句话总结**：Telling whether a video plays forward or backward, the Arrow of Time (AoT), is a natural test of temporal understanding in video and world models. We revisit evaluations of AoT and reveal that asymmet...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Video, World, Models, Should, Understand, Arrow, Time

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17284v1) | [下载PDF](https://arxiv.org/pdf/2612.17284v1.pdf)

---

## [21. DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection](https://arxiv.org/abs/2612.17277v1)

**作者**：Qianqi Yan, Richard Y. Chen, Chi Zhang 等 5 位作者  
**分类**：cs.CV, cs.AI  
**发布时间**：2026-12-10

### 📄 论文摘要

Generative AI has turned document forgery from a craft into a commodity: an amount, a date or a name can be rewritten in the page's own font while every other pixel stays untouched. We argue that measuring forensics in the generative era requires twins: a forged page that differs from a genuine page only by the edits. We present DocTwin, a paired and factorized dataset and evaluation framework built on this principle with 32k/3.7k/7.6k train/val/test samples. DocTwin spans six public corpora of receipts, invoices, multilingual forms and technical documents and three attack scopes, from one spliced field through coupled, semantically consistent edits to a whole regenerated page. One unified evaluation harness asks state-of-the-art vision detectors, general MLLMs and forensics-tuned MLLMs the same questions on the same items: whether the page was altered and which field was, so the two model families can be compared directly on detection and localization. Across twelve zero-shot models, generative document forgery is unsolved: vision detectors are near chance at the page level, and the strongest MLLM flags one genuine page in three. Training on DocTwin lifts both families. A compact vision detector trained on it reaches 0.87 AUC against 0.77 for the best zero-shot model Claude Opus 5, at a fifth of its false-alarm rate (6% against 33%); fine-tuning on the same pages lifts Qwen3-VL-8B from 41% to 75% localization accuracy, above every zero-shot MLLM. As training data, DocTwin carries further than an existing generative training set: at equal size, a detector trained on DocTwin transfers to AIForge-Doc, an outside dataset forged with two unseen generators, while one trained on AIForge-Doc's own training split is at chance on DocTwin.

### 🤖 AI 总结

**一句话总结**：Generative AI has turned document forgery from a craft into a commodity: an amount, a date or a name can be rewritten in the page's own font while every other pixel stays untouched. We argue that meas...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：DocTwin, Paired, Factorized, Dataset, Generative, Document, Forgery, Detection

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17277v1) | [下载PDF](https://arxiv.org/pdf/2612.17277v1.pdf)

---

## [22. Understanding and Harnessing Latent Knowledge in Large Foundation Models](https://arxiv.org/abs/2612.17246v1)

**作者**：Fei Shen, Linrui Xu, Chuancheng Shi 等 14 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual question correctly without using the image. To study this gap, we define latent knowledge as learned information and regularities whose expression or use is limited under specified task and access conditions. We trace its formation and organization, relate it to parametric and implicit knowledge and to dark knowledge in distillation, and compare studies by content, internal carrier, method, and supporting evidence. Behavioral comparisons reveal when answers change, but attributing a change to knowledge access requires accounting for the evidence each condition provides. Probes can recover information absent from an answer, while targeted interventions on components and computational paths test whether the model uses it to reach a decision. When performance improves, we must also ask where the information comes from. A prompt may cue prior knowledge, a supervised readout may learn part of the task, and a donor model may supply an item-specific clue. We therefore assess reuse by asking how recipients perform on new inputs, whether they still need the donor at inference, and which original capabilities they retain. We also review how studies measure accessibility and stability, use internal signals to assess answer reliability and model capabilities, and weigh gains against computational costs. Open questions include how to validate perceptual and action knowledge that is hard to verbalize, distinguish elicitation from new learning, and trace changes across architectures and updates. For scientific discovery, world models, and agents, the question is whether inferred regularities withstand independent tests, guide prediction and action in new settings, and can be revised in light of counterexamples.

### 🤖 AI 总结

**一句话总结**：Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual quest...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Understanding, Harnessing, Latent, Knowledge, Large, Foundation, Models, LFMs

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17246v1) | [下载PDF](https://arxiv.org/pdf/2612.17246v1.pdf)

---

## [23. PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents](https://arxiv.org/abs/2612.17240v1)

**作者**：Yuxuan Xue, Pradyumna YM, Margaret Kostyrko 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Reconstructing human activity from a single photograph requires understanding of both scene geometry and the interactions between people and their surroundings. Due to monocular ambiguity, a reconstruction can agree with the source image while leaving a person floating above a seat or reaching past an object in depth. We introduce PRIMA, a system that reconstructs editable holistic 3D scenes with separate objects and articulated people, organized around an interaction scene graph. A multi-modal agent infers person--object relations, each identifying a target entity and regions of the human body surface. These relations provide a shared specification for geometric optimization, agentic editing, and candidate assessment. A contact solver proposes bounded body updates, while an editing agent addresses unresolved checks by revising people, objects, and scene appearance. Candidate scenes are assessed against fixed criteria using geometric contact measurements and system-rendered multi-view evidence. On PROX and HOI-M3, PRIMA achieves contact F1 scores of 0.44 and 0.66, representing relative improvement by 22% and 50% over strongest baselines. Comparisons from a shared initialization show complementary benefits from relation-driven contact optimization and agentic refinement. The resulting scenes support reposing, relighting, material editing, and composition across reconstructions, enabling diverse downstream applications.

### 🤖 AI 总结

**一句话总结**：Reconstructing human activity from a single photograph requires understanding of both scene geometry and the interactions between people and their surroundings. Due to monocular ambiguity, a reconstru...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, PRIMA, Plausible, Human-Object-Scene, Reconstruction, Interaction-Guided, Multi-modal, Reconstructing

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17240v1) | [下载PDF](https://arxiv.org/pdf/2612.17240v1.pdf)

---

## [24. UpMimic: Unified Physical Grounding of Heterogeneous Motion and Diverse Shapes in Human-Object Interaction](https://arxiv.org/abs/2612.17239v1)

**作者**：Junyu Zhang, Sirui Xu, Margaret Kostyrko 等 10 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-10

### 📄 论文摘要

Human-object interaction references from motion capture, video reconstruction, and generative models often contain inaccurate contacts and missing finger articulation. Reusing them on different body shapes introduces further mismatches in reach and contact. We present UpMimic, a unified physics-based framework that learns a single shape-conditioned policy to execute heterogeneous interaction references while repairing these errors during simulation. UpMimic adapts a pretrained body controller through interaction features and bounded reference corrections, while object-relative grasp targets guide hand motion independently of demonstrated finger articulation. A jointly learned preparation phase, pretrack, establishes initial contacts before tracking and receives learning signals from subsequent execution. The framework requires neither subject-specific physical teachers nor separate full-body trajectory optimization for each target shape. Trained directly on diverse, noisy datasets, UpMimic turns unseen text-generated motions and video reconstructions, including interactions with entirely novel objects, into physically plausible interactions complete with functional finger articulation. We show that one policy achieves success rates of 90.1% on held-out captured interactions, with strong zero-shot generalization at 89.7% on novel text-generated motions, and 70.0% on video-reconstructed interactions with unseen objects. To demonstrate applicability beyond the human body, we train the framework for the Unitree G1 humanoid with dexterous hands. These results support unified physical execution and interaction adaptation across motion sources and body shapes.

### 🤖 AI 总结

**一句话总结**：Human-object interaction references from motion capture, video reconstruction, and generative models often contain inaccurate contacts and missing finger articulation. Reusing them on different body s...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, UpMimic, Unified, Physical, Grounding, Heterogeneous, Motion, Diverse

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17239v1) | [下载PDF](https://arxiv.org/pdf/2612.17239v1.pdf)

---

## [25. A Judge Is All You Need: Adding Control to Editing Models without Paired Data](https://arxiv.org/abs/2612.17229v1)

**作者**：Chen Liu, Michael Fischer, Iliyan Georgiev 等 6 位作者  
**分类**：cs.CV, cs.GR  
**发布时间**：2026-12-10

### 📄 论文摘要

Modern image-editing models produce high-quality results from source images and text prompts, but text alone provides limited control over properties like lighting or pose. Adding such controls typically means training on paired source and edited images, which may not exist or may require expensive, task-specific pipelines. We propose a general framework for adding new control modalities to pre-trained image editing models without paired data. Our key insight is to replace supervision from ground-truth edits with two complementary objectives: a judge that measures whether a generated edit satisfies the target condition, and a distribution-matching regularizer that preserves the pre-trained model's realism. We build our judges on off-the-shelf models (e.g., a pose estimator) and use their predictions to provide differentiable feedback for fine-tuning the editing model. We demonstrate this framework across four distinct control modalities: mask-localized editing, lighting, human pose, and camera viewpoint. On in-the-wild images, our method outperforms task-specific models trained with paired data; applied zero-shot, it performs on par on specialized datasets. A user study confirms that our edits are on par with or preferred over those of task-specific and general-purpose editing baselines.

### 🤖 AI 总结

**一句话总结**：Modern image-editing models produce high-quality results from source images and text prompts, but text alone provides limited control over properties like lighting or pose. Adding such controls typica...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Judge, All, Need, Adding, Control, Editing, Models, without

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17229v1) | [下载PDF](https://arxiv.org/pdf/2612.17229v1.pdf)

---

## cs.LG

## [26. On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models](https://arxiv.org/abs/2612.17319v1)

**作者**：Tommaso Green, Ava Batchkala, Henry Conklin 等 4 位作者  
**分类**：cs.LG, cs.AI, cs.CL  
**发布时间**：2026-12-10

### 📄 论文摘要

On-policy self-distillation (OPSD) is a post-training technique in which a model teaches itself by distilling from a copy which is granted privileged context, such as the ground-truth answer to the task. It has been reported to match or outperform reinforcement learning with verifiable rewards, such as GRPO, while producing much shorter reasoning. However, on some tasks OPSD cuts reasoning so aggressively that accuracy drops sharply, a phenomenon called thinking collapse. Using the framework of usable, or $\mathcal{V}$-, information, we find that the longer and more relevant to the answer the privileged context is, the more the student shortens its reasoning. Yet this shortening turns into collapse when the privileged context is a model-generated rollout for the task, most strongly the model's own. To explain why, we draw on a classic distinction from cognitive neuroscience between slow, deliberate thinking (controlled) and fast, practised responses (automatic). Like repeated practice, OPSD can make reasoning automatic: the model gains little usable information about the correct answer from its reasoning. Such automatic reasoning no longer matches its effort to the task: it cuts most where the model reasoned longest before training, leading to performance degradation as task difficulty increases, even outside the training domain. We additionally uncover a previously undocumented failure mode of OPSD: students inherit the teacher's trust in context, which makes them easier to misalign when that context is malicious, a risk for robustness and safety. Thinking collapse is thus practice-driven automatisation rather than a training fault.

### 🤖 AI 总结

**一句话总结**：On-policy self-distillation (OPSD) is a post-training technique in which a model teaches itself by distilling from a copy which is granted privileged context, such as the ground-truth answer to the ta...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：As, On-Policy, Self, Distillation, Automatisation, When, Why, Thinking

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17319v1) | [下载PDF](https://arxiv.org/pdf/2612.17319v1.pdf)

---

## [27. Random Splits Overstate Knowledge Tracing](https://arxiv.org/abs/2612.17303v1)

**作者**：Haiwei Yu  
**分类**：cs.LG, cs.CY  
**发布时间**：2026-12-10

### 📄 论文摘要

Knowledge tracing (KT) models predict whether a learner will answer the next question correctly. Public KT benchmarks, including the widely used pyKT protocol, assign whole learners at random to training and test sets, so a model is trained on other learners' interactions that happen later in calendar time than the interactions it is tested on. A deployed model never has that information. We introduce KT-Timeline, a paired protocol that measures what this does to reported accuracy. On five public benchmarks we fix a cut-off time and score every model twice on exactly the same test interactions after the cut-off: once trained under the standard random learner split and once trained only on interactions before the cut-off. An amount-matched control separates the loss of training data from the shift in time, and a negative control repeats the comparison on interactions before the cut-off. Across four sequence models and a tree-based population-statistics probe, the standard split gives AUC that is 0.5 to 7.2 points higher on these future interactions, on every benchmark more than the margin between the two best sequence models. The gap comes from training on the future rather than from having less data in 17 of 25 model-benchmark pairs, is much smaller on interactions before the cut-off, and reaches 11.9 points on ASSISTments 2017 items never seen before the cut-off. Holding out the test learners' schools lowers AUC as well. The protocol also reorders models: on NeurIPS tasks 3-4 a feature-based logistic model moves from below to above every deep sequence model (Kendall tau = 0.50 over eight models). We argue that KT benchmarks should report a global-timeline evaluation alongside the random learner split, and we release code that regenerates every split from public data.

### 🤖 AI 总结

**一句话总结**：Knowledge tracing (KT) models predict whether a learner will answer the next question correctly. Public KT benchmarks, including the widely used pyKT protocol, assign whole learners at random to train...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：KT, Random, Splits, Overstate, Knowledge, Tracing, models, predict

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17303v1) | [下载PDF](https://arxiv.org/pdf/2612.17303v1.pdf)

---

## [28. Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth](https://arxiv.org/abs/2612.17256v1)

**作者**：Tatiana Bielakova  
**分类**：cs.LG, cs.CL, stat.ME, stat.ML  
**发布时间**：2026-12-10

### 📄 论文摘要

Evaluating an LLM often involves sampling multiple responses to the same task. Because generations from the same task tend to be clustered, they should not be treated as independent experimental units. More generations reduce uncertainty within tasks, while more tasks provide information across tasks. We study this breadth--depth trade-off in sequential paired model comparison using a bounded task-level aGRAPA e-process with generation depth selected predictably from completed tasks. We relate the classical cost-optimal allocation rule to local e-value growth and derive an effect-aware depth under the quadratic aGRAPA approximation. Across the cost scenarios, the data-driven policies averaged over the six discovery-selected HumanEval comparisons differed from the validation-best fixed depths by at most 1.1 percentage points in rejection probability and 1.5 percentage points of budget in restricted decision cost.

### 🤖 AI 总结

**一句话总结**：Evaluating an LLM often involves sampling multiple responses to the same task. Because generations from the same task tend to be clustered, they should not be treated as independent experimental units...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Anytime-Valid, Evaluation, Cost-Aware, Adaptive, Generation, Depth, Evaluating

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17256v1) | [下载PDF](https://arxiv.org/pdf/2612.17256v1.pdf)

---

## [29. Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection](https://arxiv.org/abs/2612.17247v1)

**作者**：Rahul Pemmaraju, Anshul Voleti, Aaron D Milstein  
**分类**：cs.LG, eess.SP  
**发布时间**：2026-12-10

### 📄 论文摘要

While deep learning algorithms have achieved impressive performance for automatic arrhythmia detection, they typically require significant computational resources, making them infeasible for continuous on-device monitoring. In this work we introduce a neuromorphic architecture, a hierarchically-gated recurrent spiking neural network (HG-RSNN), whose learnable gates allow information to flow selectively between layers, enabling the extraction of multi-timescale features. Visualization of gate activity across time highlights important regions of ECG waveforms, providing a method for interpreting model activity. On a binary arrhythmia detection task using the MIT-BIH Arrhythmia Database, our model achieves an average area under the receiver-operator curve of 0.914, an improvement of +0.036 over a standard recurrent SNN, while requiring approximately $6\times$ less energy. HG-RSNN performs comparably to non-spiking baselines while using $2$-$4\times$ fewer parameters and $40$-$240\times$ less estimated energy. We further show that HG-RSNN can be trained using a variant of eligibility propagation, a biologically plausible and memory-efficient approximation of backpropagation through time, with marginal loss in performance while requiring $13.5\times$ less memory, indicating its potential for on-device learning.

### 🤖 AI 总结

**一句话总结**：While deep learning algorithms have achieved impressive performance for automatic arrhythmia detection, they typically require significant computational resources, making them infeasible for continuou...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Hierarchically, Gated, Spiking, Neural, Networks, Interpretable, Arrhythmia, Detection

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17247v1) | [下载PDF](https://arxiv.org/pdf/2612.17247v1.pdf)

---

## [30. AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems](https://arxiv.org/abs/2612.17228v1)

**作者**：Yueli He, Haotai Weng, Aavyan Kapoor 等 6 位作者  
**分类**：cs.LG, cs.AI, cs.MA, cs.SE  
**发布时间**：2026-12-10

### 📄 论文摘要

Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows.   AgentOpt is a framework-agnostic software package for evaluating and selecting LLM agent configurations. It tracks model usage, cost, and latency while evaluating candidate model assignments. Building on the single-objective search in v0.1, v0.2 adds Pareto recommendations over task quality and deployment cost. The core algorithm for these recommendations, Cost-Coupled Gittins (CC-Gittins), uses the coupling between evaluation and deployment costs to decide which assignments to evaluate next. An interactive interface lets developers follow the search and inspect the recommended configurations before choosing one that fits their deployment budget.   Our companion study evaluated CC-Gittins through offline replay on eight benchmarks spanning two to five roles and up to 1,681 candidate assignments. At the checkpoint corresponding to 30% of exhaustive evaluation cost, mean precision against the empirical reference Pareto frontier ranged from 82% to 100%, and mean recall ranged from 65% to 100% across benchmarks. Results for each fixed benchmark matrix were averaged over 20 search seeds.

### 🤖 AI 总结

**一句话总结**：Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：v0.2, AgentOpt, Technical, Report, Cost-Efficient, Multi-Objective, Client-Side, Optimization

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.17228v1) | [下载PDF](https://arxiv.org/pdf/2612.17228v1.pdf)

---

