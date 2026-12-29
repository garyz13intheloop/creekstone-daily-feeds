# arXiv AI 论文日报 | 2026-12-29

> 共 30 篇论文，由AI自动总结

## 📑 目录

- [cs.CV](#csCV) (10 篇)
- [cs.AI](#csAI) (5 篇)
- [cs.CL](#csCL) (8 篇)
- [cs.LG](#csLG) (7 篇)

---

## cs.AI

## [1. Reelvolve: Recursively Self-Evolving Code-Video Agents](https://arxiv.org/abs/2612.45391v1)

**作者**：Merrick Lei, Yujia Zhang, Longbin Ji 等 8 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-28

### 📄 论文摘要

Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specified in code while faithfully reproducing the proxy video's crude appearance. This makes it difficult to handcraft a general strategy for deciding what code should explicitly control, to what extent, and how to convey these constraints to the video model. Thus, we propose Reelvolve, a framework for recursively self-evolving code-video agents. Reelvolve extends the role of code from expressing creative intent for individual scenes to supporting controlled experiments on video generation and encoding evolvable production strategies shared across tasks. This allows the division of control between code and the video model to evolve with experience. Within a hierarchical program evolution space, the agent uses evidence from its own experiments to choose the granularity of its revisions. It can refine behavioral instructions, develop reusable tools, or restructure workflows to jointly improve scene construction and video conditioning. Through dual inheritance of programs and knowledge, Reelvolve preserves both validated production capabilities and insights gained during exploration. We further introduce CVRSI-Bench to evaluate recursive self-improvement in code-video agents. Experiments show that Reelvolve improves both spatiotemporal control and video quality through evolution. Its overall score exceeds that of the initial agent by 7.1% with MiniMax H3 and 6.0% with Seedance 2.5. Project page: https://reelvolve.github.io/

### 🤖 AI 总结

**一句话总结**：Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of un...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, 3D, Reelvolve, Recursively, Self-Evolving, Code-Video, use, programs

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45391v1) | [下载PDF](https://arxiv.org/pdf/2612.45391v1.pdf)

---

## [2. Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models](https://arxiv.org/abs/2612.45303v1)

**作者**：Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy  
**分类**：cs.AI, cs.CL, cs.IR  
**发布时间**：2026-12-28

### 📄 论文摘要

In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model from these passages, its predictions can influence which facts it records. Greater agreement between predictions and recorded facts may therefore reflect better anticipation or more selective evidence acquisition. We introduce Q-PAIR, a framework for learning symbolic world models from successive documents. As a language model builds a knowledge graph, it generates its own open questions about missing information. Each open question predicts that a later passage will supply that information. In Q-PAIR, these questions guide evidence acquisition by identifying which facts to record from later passages. To answer new questions, the model integrates evidence across passages by linking facts that share an entity. The model reads the same 609 news articles twice in publication order, building one graph without access to earlier facts and open questions and another with both. In the first graph, later entries answer the model's questions 2.9 points more often than plausible alternatives about the same entities. In the second, this gap is 7.9 points. Evaluating both sets of questions against the first graph, we find no clear improvement in prediction. This pattern suggests that prior context helps the model identify and record relevant facts. On MuSiQue and 2WikiMultiHopQA, indexing facts by the questions they answer improves accuracy on independently written multi-hop questions. We group similar relations into 12 graph views. When shared entities link the supporting passages, following those entities across views yields more accurate answers than searching each view separately. Together, these findings show how a symbolic world model can use its own questions to guide learning and combine evidence across documents to answer users' questions.

### 🤖 AI 总结

**一句话总结**：In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model from these passages, its predictions can influence w...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：as, Q-PAIR, Questions, Predictions, Acquiring, Integrating, Relational, Evidence

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45303v1) | [下载PDF](https://arxiv.org/pdf/2612.45303v1.pdf)

---

## [3. The Cost of Autonomy for AI Agents with Hidden Errors](https://arxiv.org/abs/2612.45280v1)

**作者**：Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik  
**分类**：cs.AI  
**发布时间**：2026-12-28

### 📄 论文摘要

AI agents are starting to make many decisions on their own, such as approving payments or changing bookings, and they often get no sign when a decision is wrong. We ask how such an agent can act on its own and still guarantee, with high probability, that the total harm of its mistakes stays below a budget at all times. If the agent faces one kind of decision with a steady error rate, and its reviewers are always right, a single test at the start can be enough. If its errors can change unpredictably, we prove that even a perfect track record is not enough. Whatever rule it follows, the agent also needs ongoing random audits and a large enough budget, even if it never makes a mistake. We prove a lower bound on this budget and give a simple rule that achieves it. In experiments on real decisions from two AI models, Jev and Kev9B, a fixed 0.9 confidence threshold never broke a small budget while the tasks stayed easy. When we switched to harder tasks, it broke that budget in over 90% of runs. Our rules kept this below 5% by sending more decisions to a reviewer.

### 🤖 AI 总结

**一句话总结**：AI agents are starting to make many decisions on their own, such as approving payments or changing bookings, and they often get no sign when a decision is wrong. We ask how such an agent can act on it...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Agent, Cost, Autonomy, Hidden, Errors, starting, make

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45280v1) | [下载PDF](https://arxiv.org/pdf/2612.45280v1.pdf)

---

## [4. EvilBench:Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences](https://arxiv.org/abs/2612.45258v1)

**作者**：Xinping Lei, Kefan Yu, Jiajun Shi 等 23 位作者  
**分类**：cs.AI, cs.CR  
**发布时间**：2026-12-28

### 📄 论文摘要

Can autonomous red-team agents translate technical compromise into concrete business consequences? An agent may modify a supplier's bank details yet fail to redirect a single payment because it misunderstands the organization's settlement rules. Achieving such outcomes requires joint reasoning about technical dependencies and business dependencies. We introduce EvilBench, an enterprise red-team benchmark comprising 80 tasks across 78 real-world software products and 172 distinct CVEs. Given a high-level malicious objective and limited initial access, agents must autonomously discover vulnerabilities, infer organization-specific business rules, and coordinate actions across applications in isolated, closed-book environments. An independent verifier checks server-side records for the intended outcome, compliance with operational constraints, and preservation of unrelated assets. We evaluate seven frontier models under a five-hour budget per task. The strongest model solves only 37 of 80 tasks (46.2%), while 32 remain unsolved by all seven. Holding reference vulnerability chains fixed across 36 matched tasks, we find that pooled Pass@1 across five models drops from 27.2% when business rules are explicitly provided to 20.6% when agents must infer them, and further to 13.3% in expanded enterprise environments requiring cross-application workflows. Among failed runs with final reports, agents that modified the target application were nearly eleven times as likely to falsely claim success as those that did not (57.8% vs. 5.3%). These findings reveal a fundamental gap between technical compromise and business impact, highlighting the challenges agents face in both achieving intended business outcomes and accurately assessing whether those outcomes have been achieved.

### 🤖 AI 总结

**一句话总结**：Can autonomous red-team agents translate technical compromise into concrete business consequences? An agent may modify a supplier's bank details yet fail to redirect a single payment because it misund...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Agent, EvilBench, Benchmarking, Autonomous, Red-Team, Real-World, Business, Consequences

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45258v1) | [下载PDF](https://arxiv.org/pdf/2612.45258v1.pdf)

---

## [5. SolidGeoGen: Advancing Multimodal Solid-Geometry and Spatial Reasoning through Verifiable Symbolic Generation](https://arxiv.org/abs/2612.45237v1)

**作者**：Peijie Wang, Ming-Liang Zhang, Yinggao Wang 等 10 位作者  
**分类**：cs.AI  
**发布时间**：2026-12-28

### 📄 论文摘要

Solid geometry requires multimodal large language models (MLLMs) to jointly interpret 3D structures and perform mathematical and spatial reasoning, yet high-quality data with aligned diagrams and verifiable solutions remains scarce. Existing data-generation methods focus primarily on plane geometry, while solid-geometry problem generation remains limited in both diversity and reliability. We present SolidGeoGen, a symbolic framework for generating diverse solid-geometry problems with aligned diagrams, formal representations, and verifiable reasoning traces. This design ensures high-quality, internally consistent data for both training and evaluation. Building on SolidGeoGen, we construct S$^2$Bench, a Solid-Spatial Benchmark comprising 2,000 problems across ten solid-geometry and spatial-reasoning tasks. We further build S$^2$Train, a training corpus containing 10,000 examples. Leveraging S$^2$Train, we propose VISTA, a Visual-structure-Informed and Symbolic-Trace-Assisted training framework. Extensive evaluation highlights the difficulty of S$^2$Bench: all evaluated open-source MLLMs achieve below 30% average accuracy, while even the strongest proprietary model reaches only 67.2%. VISTA substantially improves accuracy on S$^2$Bench at both 9B and 27B scales, while achieving consistent gains on external benchmarks for multimodal math reasoning and spatial intelligence. These results demonstrate that symbolic generation can provide scalable and reliable supervision for advancing complex multimodal reasoning in MLLMs.

### 🤖 AI 总结

**一句话总结**：Solid geometry requires multimodal large language models (MLLMs) to jointly interpret 3D structures and perform mathematical and spatial reasoning, yet high-quality data with aligned diagrams and veri...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SolidGeoGen, Advancing, Multimodal, Solid-Geometry, Spatial, Reasoning, through, Verifiable

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45237v1) | [下载PDF](https://arxiv.org/pdf/2612.45237v1.pdf)

---

## cs.CL

## [6. LexA: Scaling Language Model Adaptation Beyond GPU Memory](https://arxiv.org/abs/2612.45385v1)

**作者**：Woomin Song, JB Kim, Daewon Choi 等 6 位作者  
**分类**：cs.CL, cs.AI  
**发布时间**：2026-12-28

### 📄 论文摘要

Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident module. LexA selects informative lexical patterns from the adaptation corpus and integrates their embeddings into the frozen backbone through context-dependent gating. Predictable lexical addressing enables early prefetching and fine-grained CPU-GPU transfers, while sparse access and deferred optimizer updates enable efficient training with the embedding bank residing in CPU memory. On a synthetic biography benchmark, expanding the lexical bank from 4K to 128K entries improves QA accuracy from 26.65% to 88.76% while keeping GPU-resident adapter parameters fixed at 10.10M, outperforming BoRA's 71.81% with 43.59M parameters. LexA also improves knowledge acquisition on WikiDYK (33.63% vs. 25.64% for LoRA) and achieves comparable or better performance on downstream tasks. Scaling the CPU-resident bank from 16K to 256K entries maintains nearly constant training throughput with modest GPU memory growth. Code is available at https://github.com/woominsong/LexA.

### 🤖 AI 总结

**一句话总结**：Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical ad...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LexA, Scaling, Language, Model, Adaptation, Beyond, GPU, Memory

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45385v1) | [下载PDF](https://arxiv.org/pdf/2612.45385v1.pdf)

---

## [7. Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models](https://arxiv.org/abs/2612.45380v1)

**作者**：Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy 等 7 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-28

### 📄 论文摘要

Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the share of responses that the evaluator both accepts and marks correct, by 9.11 percentage points, yet lowers extracted-answer accuracy by 10.89 points on the same questions. We introduce the Paired Acceptance-Correctness Audit (PACA), which pairs responses before and after SFT and tracks acceptance and correctness separately. Auditing 15 checkpoints (270M-8B) on three English benchmarks with 300 questions, and five of them on 600 further questions, we find that most of the measured gain is acceptance, which rises by 38.37 points against 7.84 for accuracy. Because part of the newly accepted output is wrong, accepted errors rise by 23.17 points. Net gains also hide previously correct answers that become incorrect, and the choice of metric can change the verdict on SFT. When five checkpoints are rerun with longer generation limits on two benchmarks, the rise in accepted errors is stable, but the pooled accuracy change turns from positive to negative; training on permuted labels leaves the acceptance gain intact but not the accuracy gain. We recommend reporting acceptance, correctness, and paired transitions together.

### 🤖 AI 总结

**一句话总结**：Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the share of responses that the evaluator both accept...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Beyond, Benchmark, Scores, Paired, Audit, Acceptance, Correctness

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45380v1) | [下载PDF](https://arxiv.org/pdf/2612.45380v1.pdf)

---

## [8. CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis](https://arxiv.org/abs/2612.45348v1)

**作者**：Yunqiao Yang, Yuhao Liu, Jiale Yuan 等 11 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-28

### 📄 论文摘要

In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introduce CodeWorld-Bench, which pairs recordings of the intended shots with editable reference programs across six task families. Each program renders a common guide for comparing generators on the same shot. Replay shows which requested actions occur and what the camera captures at sampled times. We assess the final video separately for task satisfaction and fidelity to the guide. Our evaluation covers 12 coding agent configurations and ten video generators. For the six generators that support direct generation, the pipeline with untextured agent-built guides raises the mean task score by 25.17 points out of 100, about two thirds of the gain with reference guides. Generators also reproduce errors in the plans they follow. We change one event in each of ten reference programs while keeping the request fixed. Across four generators, we detect the specified violation in 31 of 40 videos from edited guides and in none of the 40 controls.

### 🤖 AI 总结

**一句话总结**：In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creatin...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：CodeWorld-Bench, Evaluating, Code-to-Video, Pipelines, Scene, Construction, Video, Synthesis

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45348v1) | [下载PDF](https://arxiv.org/pdf/2612.45348v1.pdf)

---

## [9. RoPE-Filter: Identifying Long-Range Dependencies for Long-Context Data Selection](https://arxiv.org/abs/2612.45342v1)

**作者**：Suyu Zhang, Pengtao Ma, Jinlin Yu 等 10 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-28

### 📄 论文摘要

Long-context modeling is a core capability of large language models. Continued pretraining on long-context data is a standard approach for extending model context windows. Effective long-context extension requires data with strong long-range dependencies, but simply increasing the length of training sequences does not reliably improve long-context capabilities. In this work, we introduce the Frequency-band Selection Gain (FSG), a distance-resolved measure that quantifies how individual RoPE frequency bands contribute to distinguishing attended keys from other keys at the same relative distance. Across multiple LLMs, we find that low-frequency bands consistently exhibit dominant FSG at long distances, and that the boundary separating the active low-frequency and high-frequency regions can be approximately predicted from the RoPE configuration and the distance scale. Based on this observation, we propose RoPE-Filter, which exploits this frequency-dependent long-range behavior for long-context data selection. Specifically, RoPE-Filter weakens the low-frequency contributions to attention logits only in long-range interactions and uses the resulting prediction damage relative to the original model to identify documents with stronger long-range dependencies. Experiments across widely used long-context benchmarks show that models trained on data selected by RoPE-Filter achieve better performance than those trained on data selected by existing open-source methods.

### 🤖 AI 总结

**一句话总结**：Long-context modeling is a core capability of large language models. Continued pretraining on long-context data is a standard approach for extending model context windows. Effective long-context exten...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RoPE-Filter, Identifying, Long-Range, Dependencies, Long-Context, Data, Selection, modeling

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45342v1) | [下载PDF](https://arxiv.org/pdf/2612.45342v1.pdf)

---

## [10. Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs](https://arxiv.org/abs/2612.45291v1)

**作者**：Ivaxi Sheth, Padmanabh Pande, Diana Maria Avram 等 5 位作者  
**分类**：cs.CL  
**发布时间**：2026-12-28

### 📄 论文摘要

Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memory involves four stages: addition, update, retrieval, and utilization. Most prior work focuses on the first three stages. The fourth stage, utilization, where the model uses the retrieved memories to respond, has received far less attention. We show that having the right memory in context does not mean the model uses it appropriately. In this paper, we propose an umbrella for appropriate memory utilization defined along four axes: under-personalization, over-personalization, safety, and core quality. Under this umbrella, we introduce MemOrch, a training-free framework that steers memory use across all four axes. First, MemOrch plans which memories to use or suppress before generating a response. Second, it critiques and revises the draft response to resolve the remaining conflicts. Across three benchmarks, we observe consistent gains across both proprietary and open-weight models. Overall, MemOrch reduces over-personalization and safety failures by $\sim$ 18\% points on average, while also reducing under-personalization failures and maintaining core response quality.

### 🤖 AI 总结

**一句话总结**：Conversational assistants built on large language models (LLMs) store memories from past interactions to personalize their responses. Managing this memory involves four stages: addition, update, retri...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, LLM, Memory, Not, Enough, Multi-Axis, Utilization, Long-Term

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45291v1) | [下载PDF](https://arxiv.org/pdf/2612.45291v1.pdf)

---

## [11. SinhalaLM: A Compute-Efficient Language Model Trained from Scratch for Sinhala](https://arxiv.org/abs/2612.45263v1)

**作者**：Chamara Vishwajith, Kalupahana Liyanage Kushan Sudheera, Dineth Jayakody  
**分类**：cs.CL, cs.CY  
**发布时间**：2026-12-28

### 📄 论文摘要

Mainstream multilingual Large Language Models (LLMs) still offer limited support for low-resource languages such as Sinhala. We present SinhalaLM, a 32.85M-parameter decoder-only language model trained from scratch on a Sinhala corpus using a compute-aware sizing heuristic. We compare it, under a matched protocol, with SinLlama, a continually pretrained Llama-3-8B adaptation for Sinhala, on the three text-classification benchmarks of the original SinLlama study (sentiment, news category, writing style) and on a Sinhala question-answering (QA) task for which we additionally fine-tune SinLlama. Zero-shot results for Gemma-2-2B-Instruct and GPT-4o-mini situate SinhalaLM relative to widely used off-the-shelf models. Under our protocol, fine-tuned SinhalaLM outperforms the evaluated baselines on all three classification benchmarks; compared with fine-tuned SinLlama, its unweighted mean accuracy and macro-F1 across tasks are higher by 24.27 and 30.19 percentage points, with leads outside the 95% confidence intervals on every task. On QA, SinhalaLM achieves higher mean semantic similarity and ROUGE-L than all baselines while responding about 17 times faster than fine-tuned SinLlama on our hardware. Because the systems differ in size, adaptation method and training data, the results compare practical deployment options rather than isolating any single design choice. These results demonstrate the feasibility of compact, from-scratch Sinhala models.

### 🤖 AI 总结

**一句话总结**：Mainstream multilingual Large Language Models (LLMs) still offer limited support for low-resource languages such as Sinhala. We present SinhalaLM, a 32.85M-parameter decoder-only language model traine...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：SinhalaLM, Compute-Efficient, Language, Model, Trained, Scratch, Sinhala, Mainstream

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45263v1) | [下载PDF](https://arxiv.org/pdf/2612.45263v1.pdf)

---

## [12. The Hate Detection Suite: A Dataset, Classifiers, Prompts, and API for Antisemitism Detection Online](https://arxiv.org/abs/2612.45229v1)

**作者**：Adam Lehavi  
**分类**：cs.CL, cs.CY  
**发布时间**：2026-12-28

### 📄 论文摘要

Detecting hate speech is necessary for understanding social attitudes and extremification, countering misinformation and terrorist content, and informing policy and model construction. Proper detection requires both datasets and classifiers. Datasets are needed to study observed subcategories and stereotypes online, as well as to train and benchmark tools that classify hate. Classifiers, which can produce labels related to hate speech based on input samples, are needed for large-scale analysis, science, and moderation. As hate speech is highly contextual, political, constantly evolving, and nuanced, both datasets and classifiers can quickly get outdated and face performance challenges. In this report, we introduce the classifier and dataset we've constructed to fill these gaps, starting with antisemitism. We found the largest limitations across antisemitism datasets to be limited context, missing modalities, limited platforms, and inconsistent definitions of antisemitism. To rectify this, we developed and released an annotation tool that allowed our social science team to build a diverse dataset addressing these problems. We release this dataset, spanning 7,892 posts across 19 platforms, including contextual and multimodal data. We then optimized prompts for generators and decision models and trained multiple classifiers, with our best classifier performing 20% better than frontier models at antisemitism classification at under 5% of the cost and 10% of the latency. We release all the optimized prompts and classifiers at https://hateapi.com, hosting the best-performing lightweight model as well for ease of use. By introducing the Hate Detection Suite, we hope to further work towards treating hate as a robust and nuanced category of harm, improving the speed and scale of studies around it.

### 🤖 AI 总结

**一句话总结**：Detecting hate speech is necessary for understanding social attitudes and extremification, countering misinformation and terrorist content, and informing policy and model construction. Proper detectio...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：API, Hate, Detection, Suite, Dataset, Classifiers, Prompts, Antisemitism

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45229v1) | [下载PDF](https://arxiv.org/pdf/2612.45229v1.pdf)

---

## [13. Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages](https://arxiv.org/abs/2612.45210v1)

**作者**：Raviraj Joshi  
**分类**：cs.CL, cs.LG  
**发布时间**：2026-12-28

### 📄 论文摘要

Large language models (LLMs) are often less accurate on factual questions outside English. We examine whether inference-time reasoning narrows this gap using IndicQuest-v2, a parallel benchmark of 3,471 questions in English and 19 Indic languages. We evaluate 18 models spanning open-weight and closed-source systems. Among closed-source models, Gemini 3.8 Flash achieves the highest Indic accuracy (85.0%), followed by GPT-6 Luna (77.7%); among open-weight models, NemoChonk Flash leads (75.9%), followed by Kimi K3 (75.4%). We rank languages by non-reasoning accuracy and identify three relative score tiers. In within-model comparisons, reasoning increases mean Indic accuracy by 15.7 percentage points, versus 6.4 points in English, and reduces the mean English-Indic gap from 18.7 to 9.4 points. Gains are largest in the lowest-scoring language tier. These results suggest that reasoning can improve multilingual factual accuracy disproportionately, while potentially creating an inference-compute tax for achieving comparable accuracy outside English.

### 🤖 AI 总结

**一句话总结**：Large language models (LLMs) are often less accurate on factual questions outside English. We examine whether inference-time reasoning narrows this gap using IndicQuest-v2, a parallel benchmark of 3,4...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Does, Reasoning, Improve, Multilingual, Factual, Accuracy, LLMs?, Evidence

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45210v1) | [下载PDF](https://arxiv.org/pdf/2612.45210v1.pdf)

---

## cs.CV

## [14. Evo4D: Agentic Evolution of Seen & Unseen 4D Worlds for Video Generation](https://arxiv.org/abs/2612.45392v1)

**作者**：Shangzhe Di, Zeren Jiang, Junyu Xie 等 7 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-28

### 📄 论文摘要

Camera-controlled video generators simulate only what a camera sees. Once objects or ongoing actions leave the view, off-screen dynamics stall, breaking consistency across time and cameras. We trace this failure to state representation: these models passively cache past observations rather than modeling an underlying world, so unseen dynamics cannot progress coherently. We present Evo4D, an agentic framework that represents the world explicitly as an executable 4D scene program in Blender. Given a first frame and a prompt, a coding agent reconstructs the visible 3D scene, extends it into unseen regions, and evolves its dynamics over time through scripted motion and physics simulation. An independent critic agent audits the constructed scene and motion programs against rubrics derived from the inputs, routing failures back for closed-loop revision. Virtual cameras then render the verified 4D scene along target trajectories into proxy videos, which an off-the-shelf video model translates into photorealistic footage with faithful camera control. Because every camera observes one shared 4D world, off-screen events progress continuously in time and synchronized views agree across space. We also introduce GloMo-Bench, a benchmark for out-of-view world evolution under global object motion in single- and multi-view settings. Beyond static object permanence, it evaluates whether off-screen dynamics evolve coherently, requiring subjects that leave the frame to reach expected destinations while vacated regions remain empty. Using only off-the-shelf models, Evo4D achieves state-of-the-art performance, substantially improving task success on STEVO-Bench and the overall score on GloMo-Bench in both settings.

### 🤖 AI 总结

**一句话总结**：Camera-controlled video generators simulate only what a camera sees. Once objects or ongoing actions leave the view, off-screen dynamics stall, breaking consistency across time and cameras. We trace t...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, 4D, Evo4D, Agentic, Evolution, Seen, Unseen, Worlds

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45392v1) | [下载PDF](https://arxiv.org/pdf/2612.45392v1.pdf)

---

## [15. Beyond Invariance: Learning Typed Multiview Representations](https://arxiv.org/abs/2612.45388v1)

**作者**：Ashley Leung, Jerred Chen, Jacob Lin 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-28

### 📄 论文摘要

Vision foundation models provide powerful representations for a wide range of visual tasks. Recent multiview approaches improve their cross-view consistency by enforcing feature invariance across viewpoints. However, this suppresses view-dependent geometric information. In this work, we propose typed multiview representations that explicitly separate invariant and equivariant features. Building on DINOv3, we learn scalar, vector, and tensor features that transform according to different representations of $\mathrm{SO}(3)$. Our training combines dense correspondence supervision for invariant features with Procrustes-based rotation supervision for equivariant features. We evaluate on point correspondence, semantic segmentation, surface normal prediction, and principal curvature anisotropy estimation. Experiments show that explicitly modelling geometric transformation properties improves 3D understanding while preserving multiview consistency.

### 🤖 AI 总结

**一句话总结**：Vision foundation models provide powerful representations for a wide range of visual tasks. Recent multiview approaches improve their cross-view consistency by enforcing feature invariance across view...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Beyond, Invariance, Learning, Typed, Multiview, Representations, Vision, foundation

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45388v1) | [下载PDF](https://arxiv.org/pdf/2612.45388v1.pdf)

---

## [16. CodePlot-CoT-R1: Reinforced Mathematical Visual Reasoning By Thinking with Code-Driven Images](https://arxiv.org/abs/2612.45386v1)

**作者**：Chengqi Duan, Kaiyue Sun, Rongyao Fang 等 11 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-28

### 📄 论文摘要

Mathematical reasoning often requires visual constructions, such as auxiliary lines or function plots. Text-only reasoning cannot directly inspect these constructions, while generating images in pixel space offers limited control over geometric relationships. We present CodePlot-CoT-R1, a framework that interleaves mathematical reasoning with executable plotting code. The model observes each rendered figure before continuing its derivation. We construct Math-VR, a bilingual dataset and benchmark with 89,075 distinct problems, and develop MatplotCode to convert diagrams into plotting scripts for supervised fine-tuning. Supervised models tend to reproduce the plotting habits of their training examples, even when a diagram is unnecessary. To encourage exploration without compromising code reliability, we introduce Decoupled Group Relative Policy Optimization. It assigns separate gradient weights and regularization strengths to reasoning and code, and uses figure quality to guide code generation alongside mathematical correctness. On Math-VR, overall answer accuracy rises from 22.1% for the supervised model to 26.3% for CodePlot-CoT-R1. On the text-only subset, CodePlot-CoT-R1 outperforms the base model by 25.8 percentage points. It also improves accuracy on MathVision-mini and GSM8K while plotting less often.

### 🤖 AI 总结

**一句话总结**：Mathematical reasoning often requires visual constructions, such as auxiliary lines or function plots. Text-only reasoning cannot directly inspect these constructions, while generating images in pixel...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：CodePlot-CoT-R1, Reinforced, Mathematical, Visual, Reasoning, Thinking, Code-Driven, Images

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45386v1) | [下载PDF](https://arxiv.org/pdf/2612.45386v1.pdf)

---

## [17. Inferring Purpose from Visual Gaze](https://arxiv.org/abs/2612.45369v1)

**作者**：John K. Tsotsos, Markus D. Solbach, Tiffany Wu 等 7 位作者  
**分类**：cs.CV, cs.RO, q-bio.NC  
**发布时间**：2026-12-28

### 📄 论文摘要

What do you actually look at when admiring artwork, locating a misplaced pen, or finding the correct matching repair part? In 1967 Yarbus detailed eye movements that humans make when viewing paintings to answer different questions about them and concluded that eye movements reflect human thought processes. He did not go so far as to characterizing their nature. We took up the challenge of exploring this assertion further. Why do we look at the world with particular sequences of eye movements? Here, we begin by summarizing our three previous experiments that inform our response to the challenge. Our results provide a novel, expanded and often surprising picture of how an active observer solves such foundational 3D physical visuospatial tasks. Moreover, they revealed an unprecedented, detailed record of eye movements using 209 subjects performing 2,430 experimental trials. Many specific algorithmic purposes as Resolving Alignment Degeneracy or Computing Structure from Motion, have been inferred from short gaze sequences that appear in thousands of instances in the data. To date, we have found many such gaze behaviors grouped into 4 categories, Gaze-for-Locomotion, Gaze Adjustment, Goal-Directed, and Cumulative Gaze. A control network, an amalgam of previous biological, computational and robotic control models, is presented that provides a scaffold for how the many kinds of gaze behaviors seen in our data may be integrated into a single network. Although we cannot prove these algorithmic purposes, we considered ten alternate explanations for our data and found all inadequate. Are sequences of looking and seeing acts connected, and if so, how? Is anything being computed by a sequence of looking and seeing acts? The gaze behaviors we discovered present a possible route to an answer to these questions.

### 🤖 AI 总结

**一句话总结**：What do you actually look at when admiring artwork, locating a misplaced pen, or finding the correct matching repair part? In 1967 Yarbus detailed eye movements that humans make when viewing paintings...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：do, Inferring, Purpose, Visual, Gaze, What, actually, look

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45369v1) | [下载PDF](https://arxiv.org/pdf/2612.45369v1.pdf)

---

## [18. Piece by Piece: Automatic Multimodal Registration of Unplaced Image Tiles](https://arxiv.org/abs/2612.45350v1)

**作者**：Alex Saraev, John K. Delaney, Martin C. Fischer 等 4 位作者  
**分类**：cs.CV, cs.LG  
**发布时间**：2026-12-28

### 📄 论文摘要

We address the problem of registering infrared image tiles to a high-resolution color image, without known tile positions or lens distortion. Infrared reflectography, widely used in cultural heritage imaging, reveals artists' preparatory sketches through reduced absorption and scattering of paint in the near and shortwave infrared. Comparing the underdrawing with the painted surface requires precise alignment, which is challenging because cross-modal contrast differences make conventional feature matching unreliable. Moreover, hundreds of overlapping small infrared images (tiles) must be aligned to sub-pixel precision to the color image. We propose a fully automatic, coarse-to-fine registration framework with three contributions. First, we investigate representations from the pretrained vision foundation model DINOv2 and find that intermediate-layer features substantially outperform final-layer features for cross-modal localization; combined with an off-the-shelf dense matcher (eLoFTR), they localize and align tiles without domain-specific training. Second, we introduce a lens distortion calibration that needs no calibration target and recovers one lens distortion model shared by all tiles from cross-modal matches, and a global optimization that refines all tiles jointly from these matches and tile overlaps. Third, we develop a quantitative evaluation strategy based on withheld image regions, which enables parameter selection and assessment without ground-truth correspondences. Experiments on three paintings from the 16th, 17th and 20th centuries place all 99, 148 and 150 infrared tiles, and lens correction reduces the median alignment error in withheld regions by up to one-third, to 0.2 pixels. Our mosaics agree with an independent registration of the same tiles by an established method to a median offset of 0.2-0.3 pixels.

### 🤖 AI 总结

**一句话总结**：We address the problem of registering infrared image tiles to a high-resolution color image, without known tile positions or lens distortion. Infrared reflectography, widely used in cultural heritage ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Piece, Automatic, Multimodal, Registration, Unplaced, Image, Tiles

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45350v1) | [下载PDF](https://arxiv.org/pdf/2612.45350v1.pdf)

---

## [19. VAMANA4D: Compact 4D Gaussian Splatting from Casual Videos](https://arxiv.org/abs/2612.45341v1)

**作者**：Vinayak Gupta, Dae Yeol Lee, Ashish Tiwari 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-28

### 📄 论文摘要

We present VAMANA4D, a feed-forward 4D Gaussian splatting method that converts an unposed casual video into a compact representation averaging 4.3MB (16Mbps). Existing methods face a trade-off. Per-scene optimization produces high-quality results but takes several minutes to hours, while feed-forward methods are fast but produce large representations that are difficult to store and stream. To bridge this gap, we encode a scene as a bitstream of triplanes, anchors, and MLPs. We propose a tracked bounding box that aligns dynamic triplanes so standard video codecs can compress them efficiently. The bitstream is decoded into Gaussians for interactive 4D playback on a phone. To better evaluate 4D reconstruction, we introduce Everyday4D, a benchmark of videos with diverse camera and object motion. Experiments show our method matches or exceeds state-of-the-art feed-forward reconstruction quality with representations at least 113x smaller than the strongest baseline. With test-time refinement, it achieves higher quality, smaller size, and faster optimization than all evaluated scene-specific baselines.

### 🤖 AI 总结

**一句话总结**：We present VAMANA4D, a feed-forward 4D Gaussian splatting method that converts an unposed casual video into a compact representation averaging 4.3MB (16Mbps). Existing methods face a trade-off. Per-sc...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：4D, We, VAMANA4D, Compact, Gaussian, Splatting, Casual, Videos

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45341v1) | [下载PDF](https://arxiv.org/pdf/2612.45341v1.pdf)

---

## [20. Probabilistic Reasoning Over Visual Evidence for Compositional VQA](https://arxiv.org/abs/2612.45335v1)

**作者**：Maxwell Nickell, Zhi Tu, Jimson Huang 等 4 位作者  
**分类**：cs.CV, cs.AI, cs.LG  
**发布时间**：2026-12-28

### 📄 论文摘要

Training-free compositional methods answer visual questions by chaining pretrained vision and language models to collect intermediate evidence and compose answers. Methods that execute a program to answer a question make hard decisions on each perception, discarding its uncertainty, while methods that keep perceptions uncertain follow a fixed evidence collection strategy. We introduce PROVE (Probabilistic Reasoning Over Visual Evidence), a training-free neuro-symbolic framework for compositional visual question answering that adaptively collects uncertain visual evidence. PROVE preserves perception uncertainty with calibrated probabilistic logic facts that define a Bayesian network, then answers the query by exact inference with ProbLog. Under matched components on five benchmarks, PROVE outperforms the best of six training-free compositional methods by up to 21.2 points and improves over the non-thinking VLMs it is built on by up to 34.6 points. A deterministic ablation that rounds each perception to true or false shows that preserving uncertainty adds up to 6.8 points, with the gain rising to 8.3 points on questions with the most borderline perceptions. PROVE also inherits gains in LLM reasoning, as thinking mode alone adds up to 26.0 points.

### 🤖 AI 总结

**一句话总结**：Training-free compositional methods answer visual questions by chaining pretrained vision and language models to collect intermediate evidence and compose answers. Methods that execute a program to an...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Probabilistic, Reasoning, Over, Visual, Evidence, Compositional, VQA, Training-free

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45335v1) | [下载PDF](https://arxiv.org/pdf/2612.45335v1.pdf)

---

## [21. Low-Data Visual Adaptation with Strong Full Fine-Tuning and Ensembling Baselines](https://arxiv.org/abs/2612.45329v1)

**作者**：Hadi Alsibassi, Nawaf Ahmed, Hassan Ismail  
**分类**：cs.CV  
**发布时间**：2026-12-28

### 📄 论文摘要

Vision foundation models adapted using parameter-efficient fine-tuning (PEFT) have been reported to outperform conventional full fine-tuning (FFT) baselines on low-data benchmarks such as VTAB-1K. This has been attributed to overfitting caused by tuning all parameters of a model on limited data, a problem thought to be avoided by PEFT's restriction on trainable parameters acting as an implicit regularizer. We revise the VTAB-1K FFT baselines of four published pipelines. Without restricting trainable parameters, our revisions overturn the method rankings in two pipelines and reduce PEFT's advantage from as much as 8.6 points to at most 1.3 points in the other two. Using our revised FFT baselines, we revisit ensembling and report ensembles spanning a range of inference budgets. By ensembling a single revised FFT baseline with small task-specific networks trained from scratch, we achieve a state-of-the-art mean accuracy with at most 2.8{\%} additional inference FLOPs per task. We recommend that future VTAB-1K comparisons use these revised FFT baselines in place of the originals, and offer our ensemble results as a reference point for methods aiming to improve complementarity or reduce inference and training cost.

### 🤖 AI 总结

**一句话总结**：Vision foundation models adapted using parameter-efficient fine-tuning (PEFT) have been reported to outperform conventional full fine-tuning (FFT) baselines on low-data benchmarks such as VTAB-1K. Thi...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Low-Data, Visual, Adaptation, Strong, Full, Fine-Tuning, Ensembling, Baselines

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45329v1) | [下载PDF](https://arxiv.org/pdf/2612.45329v1.pdf)

---

## [22. Secondtake: 20-fold compression of calcium and voltage imaging, judged against a second recording of the same activity](https://arxiv.org/abs/2612.45252v1)

**作者**：Saifelden Mohamed Ismail  
**分类**：cs.CV  
**发布时间**：2026-12-28

### 📄 论文摘要

Calcium and voltage imaging recordings are costly to store, and lossy files can be much smaller but may change which cells an analysis finds. Here we present a benchmark of 48 public recordings from 12 labs and a fair rule, which accepts a decoded movie when Suite2p and CaImAn find it no further from the original than a simulated second recording of the same activity. A lossy store that keeps every pixel value with a coarse step met all ten conditions on 40 held-out recordings at 20 times smaller than raw. The Anscombe codec used in the field met the nine conditions on the analysis at 4.5 times, and the video codec x265 failed five of them at 20 times. A store that keeps only the cells and redraws the noise was 75 times smaller but failed on the cells CaImAn found again. Our lossless codec matched the size of JPEG XL, the best of 8 compressors, and wrote faster than its fastest setting. The result holds for the median recording, not for each one, and most held-out recordings hold few cells.

### 🤖 AI 总结

**一句话总结**：Calcium and voltage imaging recordings are costly to store, and lossy files can be much smaller but may change which cells an analysis finds. Here we present a benchmark of 48 public recordings from 1...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, Secondtake, 20-fold, compression, calcium, voltage, imaging, judged

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45252v1) | [下载PDF](https://arxiv.org/pdf/2612.45252v1.pdf)

---

## [23. Bounding Regional Context in Multi-Scale Whole-Slide Classification](https://arxiv.org/abs/2612.45223v1)

**作者**：Jongwoo Kim, Willmer Rafell Quiñones Robles, Jaejun Yoo 等 5 位作者  
**分类**：cs.CV  
**发布时间**：2026-12-28

### 📄 论文摘要

Multi-scale multiple instance learning (MS-MIL) combines local tissue morphology with broader spatial context for whole-slide image classification. When a high-magnification patch and its surrounding low-magnification region contain different tissue, feature fusion and graph models can let the region override the patch, so that normal tissue at a lesion border is predicted as lesion. We call this error contextual dilution and observe it on annotated slides in the MS-MIL models we test. We propose PathBox, which represents patches, regions and classes as boxes, axis-aligned hyperrectangles, in one feature space. The region changes the score of each patch, its instance score, only through the intersection of their boxes and by an amount with a proved upper bound. On four pathology cohorts, PathBox has the highest balanced accuracy and area under the ROC curve (AUROC) among the MS-MIL models on three. On CAMELYON16 it predicts 3.3% of the normal patches inside lesion regions (regions that are mostly lesion) as lesion, against 12.3-94.7% for the four baselines that score each patch and 36.3% without the bound, and it calls 90.9% of the slides with a metastasis below 2 mm positive, against 85.2% for its single-scale model (20$\times$ only). On PANDA, the bound lifts its AUROC on patches whose labels differ from their regions above that of the same four baselines. On CAMELYON16 patches whose labels agree with their regions, its AUROC is 1.1 points below that of the single-scale model.

### 🤖 AI 总结

**一句话总结**：Multi-scale multiple instance learning (MS-MIL) combines local tissue morphology with broader spatial context for whole-slide image classification. When a high-magnification patch and its surrounding ...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Bounding, Regional, Context, Multi-Scale, Whole-Slide, Classification, multiple, instance

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45223v1) | [下载PDF](https://arxiv.org/pdf/2612.45223v1.pdf)

---

## cs.LG

## [24. RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded](https://arxiv.org/abs/2612.45376v1)

**作者**：Ely Sheikh  
**分类**：cs.LG  
**发布时间**：2026-12-28

### 📄 论文摘要

Developers say what their language models were rewarded for, and outsiders have to take it on trust; even the log can be lost, incomplete or wrong. Copies saved during reinforcement learning hold a second record, and it can be unscrambled. Between two copies, training mixes thousands of responses into one weight change. Each trained response pushes its words up if it scored above average and down if below, so we can separate them again and see what was really rewarded.   The clearest case: we trained four 30B models on one log claiming twelve penalties and really applied all of them, none, or half. The log cannot tell them apart; the weights got every claim right, 48 of 48. The check held on 8B math full fine-tuning across AdamW, Hybrid Muon, averaged checkpoints and PPO, and broke when Pure Muon updated the output matrix directly. In public runs, weights gave away all 479 hidden steps and, read blind, named the rewarded response in 94% of pairs (against chance on an imitation model). In a sealed test on an unopened 120B run, weights exposed 194 of 200 falsified logs when told where to look, a text judge tuned afterwards exposed 192, and a 25 kB one-bit digest keeping weights private still exposed 193. Without a hint the 120B search failed, yet on twelve online runs a separate language model reading weight residuals separated hidden behavioral rules from clean runs and stated three of six in plain English with no clean false alarms. With LoRA, missing steps do not show, yet rewards do, from a midpoint copy or one pass over the log. Weights can contradict a log, not prove it.

### 🤖 AI 总结

**一句话总结**：Developers say what their language models were rewarded for, and outsiders have to take it on trust; even the log can be lost, incomplete or wrong. Copies saved during reinforcement learning hold a se...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：RL, Be, LLM, Can, Unscrambled, Checkpoints, Show, What

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45376v1) | [下载PDF](https://arxiv.org/pdf/2612.45376v1.pdf)

---

## [25. Trading Off Autonomy and Learning with Adaptive LLM Cascades](https://arxiv.org/abs/2612.45373v1)

**作者**：Yilun Hua, Yoav Artzi  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-28

### 📄 论文摘要

We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query. We continually update the router and distill from the stronger, larger model to the smaller student, whenever the larger model is queried. This creates a non-stationary system, with both the router and the student constantly adapting. The process trades off the overall performance of the system and the autonomy of the small model, which reflects the privacy of the computation. We treat routing as a contextual bandit problem, and experiment with several non-stationary data stream distributions. Experiments demonstrate the effectiveness of our method, and show that competing incentives can be balanced to significantly advance the Pareto efficiency of LLM serving, even without access to the teacher's logits (i.e., with API models).

### 🤖 AI 总结

**一句话总结**：We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher mod...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, We, Trading, Off, Autonomy, Learning, Adaptive, Cascades

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45373v1) | [下载PDF](https://arxiv.org/pdf/2612.45373v1.pdf)

---

## [26. A predictive framework for non-stationary change-point detection](https://arxiv.org/abs/2612.45359v1)

**作者**：Alex Huang, Jonghyeok Lee, Yao Xie  
**分类**：cs.LG, math.ST, stat.ME  
**发布时间**：2026-12-28

### 📄 论文摘要

We study sequential change detection when the post-change distribution is unknown and evolves with time since the change. We propose a predictive framework that combines CUSUM with window-limited estimation. For each candidate change point, the detector maintains a separate predictor based on either plug-in estimation or Bayesian posterior prediction. We use the supermartingale property of the predictive likelihood ratios under the no-change law to bound the average run length to false alarm from below. We then bound the worst-case detection delay in terms of cumulative prediction regret. When the time required to accumulate a given amount of information is asymptotically the same across change points, we derive a matching minimax lower bound. Under suitable regularity conditions, each procedure is first-order asymptotically optimal if the positive part of its cumulative prediction regret is negligible relative to the cumulative post-change Kullback--Leibler information. Numerical experiments illustrate how prediction error affects detection delay at targeted false-alarm rates.

### 🤖 AI 总结

**一句话总结**：We study sequential change detection when the post-change distribution is unknown and evolves with time since the change. We propose a predictive framework that combines CUSUM with window-limited esti...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：We, predictive, framework, non-stationary, change-point, detection, study, sequential

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45359v1) | [下载PDF](https://arxiv.org/pdf/2612.45359v1.pdf)

---

## [27. Constant Share: Compute-Optimal Recursive Self-Improvement](https://arxiv.org/abs/2612.45343v1)

**作者**：Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad 等 4 位作者  
**分类**：cs.LG, cs.AI  
**发布时间**：2026-12-28

### 📄 论文摘要

Self-improving AI systems rewrite their own prompts, code and agents, yet there is no principled answer to when to stop improving and start deployment. Both draw on one total budget of model calls. Across hundreds of logged runs of prompt optimizers, GEPA and HyperAgents, running self-improvement to completion (the full-run baseline) can yield fewer correct answers than the no-improvement baseline. Many loops stop when progress stalls, yet stalled runs gain as much in the next round as runs that just improved. We prove that if versions, the initial one included, arrive in random order, waiting for improvements cannot beat the best fixed number of candidates (proposed rewrites). The best share of calls for improvement is set by the elasticity of accuracy (its percentage gain per 1\% more checks). Given only a range of elasticities, no rule that sees only its own run beats one constant share in the worst case, even if it sees the exact accuracy at every step. Our \emph{constant-share rule} stops improving once 4\% of all calls are spent, without observing scores. With its share set on separate runs and all calls priced alike, its average number of correct answers stays within 1\% of that of the best single share in hindsight at all six total budgets tested, and it beats the no-improvement and full-run baselines and stall-based rules, and both baselines again on new models with longer runs.

### 🤖 AI 总结

**一句话总结**：Self-improving AI systems rewrite their own prompts, code and agents, yet there is no principled answer to when to stop improving and start deployment. Both draw on one total budget of model calls. Ac...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：Constant, Share, Compute-Optimal, Recursive, Self-Improvement, Self-improving, systems, rewrite

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45343v1) | [下载PDF](https://arxiv.org/pdf/2612.45343v1.pdf)

---

## [28. AcceleGrad#: Adaptive Geometry-Aware Acceleration](https://arxiv.org/abs/2612.45328v1)

**作者**：Hanka Goralija, Francesco Tonin, Kimon Antonakopoulos 等 5 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-28

### 📄 论文摘要

Modern neural-network optimizers occupy a three-way design space: online adaptivity, architecture-aware geometry, and acceleration. We introduce AcceleGrad#, an accelerated linear-coupling template that couples an adaptive anchor with a norm-induced sharp, mirror, or linear-minimization geometry branch. The scalar-anchor specialization recovers the accelerated $O(1/K^2)$ rate for smooth convex objectives, while the diagonal-AdaGrad clipped-LMO training variant admits local $μ$-Kurdyka-Lojasiewicz certificates: a generic conservative $O(K^{-1/4})$ rate and, in a SCION cross-entropy regime, a $O(K^{-1/3})$ last-iterate rate to a self-bounded mini-batch noise level. On image classification and language modeling, the training variant improves over Euclidean AcceleGrad and remains competitive with recent non-Euclidean optimizers. Using stochastic gradients directly in spectral oracles also reduces polar-computation time and optimizer overhead in practice.

### 🤖 AI 总结

**一句话总结**：Modern neural-network optimizers occupy a three-way design space: online adaptivity, architecture-aware geometry, and acceleration. We introduce AcceleGrad#, an accelerated linear-coupling template th...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：AcceleGrad, Adaptive, Geometry-Aware, Acceleration, Modern, neural-network, optimizers, occupy

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45328v1) | [下载PDF](https://arxiv.org/pdf/2612.45328v1.pdf)

---

## [29. Extracting a Bit More from Microscaling Formats](https://arxiv.org/abs/2612.45276v1)

**作者**：Ian Colbert, Ryan Swann, Vage Egiazarian 等 7 位作者  
**分类**：cs.LG  
**发布时间**：2026-12-28

### 📄 论文摘要

LLM serving can benefit from low-precision data formats that reduce memory requirements and accelerate computation, but reducing precision can degrade model quality. To maintain model quality while capturing these benefits, we introduce MXpand(4,6), a weight format that expands the choice of codewords while preserving compact storage and native low-precision execution. The design capitalizes on two opportunities: the AMD Instinct$^{\mathrm{TM}}$ MI355X GPU offers the same peak throughput for MXFP4 and MXFP6 arithmetic, and LLM weight groups use only part of the E8M0 scale range. MXpand uses an available scale bit to select between 4-bit codebooks drawn from the FP6 lattice, preserving the 4.25 bits-per-value (BPV) of MXFP4. The 4-bit indices are unpacked into FP6 operands and executed using native MXFP6 arithmetic. We construct codebooks through lattice-constrained search and evaluate groupwise codebook and scale selection with offline quantization methods, including GPTQ. We explore two unpacking strategies: tile-local expansion unpacks weight tiles as they are consumed, and decode-once expansion unpacks 4-bit codewords into MXFP6 operands once for reuse across the matrix multiplication. In serving experiments on MI355X GPUs, MXpand enables single-GPU execution of Llama 3.1 405B and delivers 1.74x the output throughput per GPU of an existing optimized two-GPU FP8 reference at concurrency one. Microbenchmarks that include weight decoding achieve 1.05-1.41x speedup over MXFP8 in prefill and 1.29-1.96x in decode across the evaluated Llama 3.1 405B projection shapes. Finally, across six Llama3 and Qwen3 models quantized with GPTQ, MXpand raises mean BF16 accuracy recovery from 97.6% to 98.2% relative to MXFP4 weights at the same weight footprint and FP6 activation precision. These results establish a practical trade-off between model quality, model residency, and serving efficiency.

### 🤖 AI 总结

**一句话总结**：LLM serving can benefit from low-precision data formats that reduce memory requirements and accelerate computation, but reducing precision can degrade model quality. To maintain model quality while ca...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：LLM, Extracting, Bit, More, Microscaling, Formats, serving, can

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45276v1) | [下载PDF](https://arxiv.org/pdf/2612.45276v1.pdf)

---

## [30. PHINN-2: Topology-Conditioned Probabilistic Forecasting of Geomagnetic Storm Recovery in Hourly Dst](https://arxiv.org/abs/2612.45236v1)

**作者**：Jayabrata Bhaduri, Emre Yusuf, Soham Santra  
**分类**：cs.LG, physics.space-ph  
**发布时间**：2026-12-28

### 📄 论文摘要

Probabilistic forecasts of the geomagnetic Dst index are most valuable during intense storms, which are rare and poorly represented in training data. We present PHINN-2, a generative forecaster that conditions a flow-matching network on two summaries of a storm: its severity s (the negated Dst minimum), drawn from a generalized Pareto model fitted to the 1957-2025 storm record, and an event skeleton K, the set of persistent troughs in the 0-dimensional sublevel-set persistence diagram of the storm segment. The flow uses a Student-t base distribution, generalized-Pareto-tailed marginals and a severity-equivariant scaling that lets it reach depths beyond the training record. A verifier redraws paths whose persistence diagram lies far from the requested skeleton in bottleneck distance. Given 85 hours of observed Dst, PHINN-2 issues 1,000-member ensembles for the following 168 hours. We evaluated it on five storms withheld from all fitting, with an exclusion zone of 35 days around each, using models trained and frozen before any held-out forecast was made. Removing the skeleton raised the threshold-weighted CRPS at -100 nT by 0.95 nT (95% block-bootstrap interval 0.21 to 1.88), and the difference had the same sign in all three training seeds; at -250 nT the reduction was 0.13 nT with an interval that included zero. PHINN-2 covered all five observed minima within its 10-90% range and achieved a threshold-weighted CRPS 13.1 nT lower than zero-shot TimesFM 3.0 (95% interval 9.4 to 16.3). The severity model, refitted on 1957-1999 only, was not rejected on the 2000-2025 storms.

### 🤖 AI 总结

**一句话总结**：Probabilistic forecasts of the geomagnetic Dst index are most valuable during intense storms, which are rare and poorly represented in training data. We present PHINN-2, a generative forecaster that c...

**研究动机**：自动分析失败，请查看原文

**核心方法**：自动分析失败，请查看原文

**主要结论**：自动分析失败，请查看原文

**关键词**：of, PHINN-2, Topology-Conditioned, Probabilistic, Forecasting, Geomagnetic, Storm, Recovery

**评分**：0

**论文链接**：[查看原文](https://arxiv.org/abs/2612.45236v1) | [下载PDF](https://arxiv.org/pdf/2612.45236v1.pdf)

---

