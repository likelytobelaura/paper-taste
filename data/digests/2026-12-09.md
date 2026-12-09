# paper-taste digest — 2026-12-09

Ranked by heuristic quality × recency (10-day half-life). Scores are a first pass from metadata and abstracts; see [TASTE.md](TASTE.md) for the rubric an agent applies on top, and [AGENTS.md](AGENTS.md) to get recommendations matched to your own repos.

## Papers (last 7 days, 3063 kept in the last 14)

1. **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://arxiv.org/abs/2612.11702)** — quality 66  
   Chaofan Luo, Zihao Yang, Wangbo Yu et al. · 2026-12-07  
   _why:_ mechanistic / causal analysis; negative results / limitations; code released; HF daily papers: 79 upvotes; senior author (h-index 44)  
   > Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world models. Scaling this paradigm requires models to handle diverse proxy types and…

2. **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838)** — quality 56  
   Xinyu Ye, Kaiwen Xiong, Haoqin Tu et al. · 2026-12-08  
   _why:_ code released; 36 pages; HF daily papers: 59 upvotes; senior author (h-index 67); 146-author team  
   > Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it…

3. **[Nanolize Code with Agents](https://arxiv.org/abs/2612.10354)** — quality 60  
   Yukang Chen, Weian Mao, Yi Ge et al. · 2026-12-07  
   _why:_ strong baselines; multiple benchmarks; code released; HF daily papers: 19 upvotes; senior author (h-index 61)  
   > Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify…

4. **[RiboLoop: A parameter-efficient and interpretable RNA foundation Model](https://arxiv.org/abs/2612.12434)** — quality 56  
   Jiahao Zhang, Shiyu Jiang, Xinyue Xu et al. · 2026-12-08  
   _why:_ mechanistic / causal analysis; code released; HF daily papers: 17 upvotes; senior author (h-index 124)  
   > RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we introduce RiboLoop, a family of RNA foundation models that…

5. **[Armil: Verifiable Recursive Self-Improvement of AI Infrastructure](https://arxiv.org/abs/2612.11567)** — quality 57  
   Xingyu Yi, Chen Zhao, Yunshen Zhou et al. · 2026-12-07  
   _why:_ strong baselines; code released; 33 pages; HF daily papers: 68 upvotes  
   > Large language models can now optimize the kernels and runtimes that execute them, enabling an optimizer to accelerate its own infrastructure across rounds. Yet when a model runs on and inherits its own modifications, gating promotions solely by aggregate metrics admits silent…

6. **[Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths](https://arxiv.org/abs/2612.11172)** — quality 56  
   Hen Davidov, Bat-Sheva Einbinder, Yarin Gal et al. · 2026-12-07  
   _why:_ strong baselines; theory; code released; HF daily papers: 6 upvotes; senior author (h-index 79)  
   > LLMs are highly capable, yet they may still be imperfect with respect to a variety of success criteria, such as safety, contextual faithfulness, or reasoning. Given such a criterion, we seek to take a capable, trained LLM and tune it to increase its rate of successful responses.…

7. **[ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration](https://arxiv.org/abs/2612.10424)** — quality 57  
   Keda Tao, Yuxuan Wang, Zhenghao Xing et al. · 2026-12-07  
   _why:_ strong baselines; code released; HF daily papers: 15 upvotes; senior author (h-index 121)  
   > Long-form video understanding requires localizing and integrating sparse evidence within a constrained context budget, where passive perception offers limited flexibility for acquiring query-relevant observations. Although video agents inspired by "thinking with images"…

8. **[PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.11717)** — quality 55  
   Yujie Guo, Lingteng Qiu, Yihui Yang et al. · 2026-12-07  
   _why:_ strong baselines; code released; HF daily papers: 16 upvotes; senior author (h-index 63)  
   > On-the-fly dynamic reconstruction is crucial for real-time spatial computing and immersive applications, requiring 4D representations that render stably from free viewpoints. Existing feed-forward methods rapidly reconstruct scenes by predicting Gaussian representations aligned…

9. **[ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training](https://arxiv.org/abs/2612.09708)** — quality 59  
   ZGCM Team, Haoxiang Guan, Jiyan He et al. · 2026-12-06  
   _why:_ contamination check; weights/data released; code released; HF daily papers: 72 upvotes; 28-author team  
   > We study a form of benchmaxxing: using public benchmarks to diagnose capability gaps and guide post-training on newly constructed tasks screened for contamination. We introduce ZGCM-1.5-27B, a fully open model built from Qwen3.8-27B. Through Environment-Task RSI, we iteratively…

10. **[MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion](https://arxiv.org/abs/2612.13005)** — quality 51  
   Minkyung Kwon, Youngjin Shin, Jooho Son et al. · 2026-12-08  
   _why:_ strong baselines; code released; HF daily papers: 40 upvotes  
   > Reconstructing city meshes from aerial images typically relies on per-scene optimization, which requires dense observations and is repeated for every new city. 3D generative models learn a prior that completes unobserved regions from a single image, but they generate objects in…

11. **[Estimation of Dense Pinna Landmarks from 3D Head Meshes](https://arxiv.org/abs/2612.12910)** — quality 51  
   Zhenxian Li, Yi Zhu, Yuanyuan Bao · 2026-12-08  
   _why:_ ablations; strong baselines; variance / significance; code released; weights/data released  
   > Pipelines that compute individual head-related transfer functions (HRTFs) from 3D head scans use pinna landmarks for anthropometry, parametric pinna models and mesh processing. We present an estimator for the dense 205-point scheme of Fantini et al. on 3D head meshes. It fits a…

12. **[Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](https://arxiv.org/abs/2612.13645)** — quality 49  
   Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli et al. · 2026-12-08  
   _why:_ strong baselines; mechanistic / causal analysis; code released; accepted: IJCAI workshop; senior author (h-index 50)  
   > Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains…

13. **[SynOphsis: Unified Ophthalmic Image and Volume Generation Across Modalities and Dimensions](https://arxiv.org/abs/2612.10113)** — quality 56  
   Yuekai Xu, Zixuan Liu, Aaron Honjaya et al. · 2026-12-06  
   _why:_ strong baselines; contamination check; code released; weights/data released; 72 pages; senior author (h-index 52)  
   > An ophthalmic examination records several 2D modalities, an OCT volume and the en-face image registered to it. Clinicians often read several of these images together. However, existing generative models handle one modality or dimensionality at a time, and none generates a volume…

14. **[ECOS: Exploration-Calibrated On-Policy Self-Distillation](https://arxiv.org/abs/2612.09310)** — quality 58  
   Chengxiang Huang, Haopeng Zhang, Rui Dai et al. · 2026-12-06  
   _why:_ variance / significance; code released; HF daily papers: 76 upvotes  
   > On-policy self-distillation (OPSD) provides dense token-level supervision on a student's own trajectories. Reward extrapolation strengthens this supervision by amplifying teacher--student log-probability gaps, producing more discriminative targets that can improve student…

15. **[What Memory Do World Models Need?](https://arxiv.org/abs/2612.13504)** — quality 48  
   Mingxuan Cui, Shihua Zhang, Haiquan Lu et al. · 2026-12-08  
   _why:_ strong baselines; code released; HF daily papers: 15 upvotes  
   > Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retaining the growing history is increasingly costly. To reduce this cost, learned memory compression condenses long-range context into…

16. **[ReHedge: Replay-Enhanced Hedge for Active Learning Under Audited Annotation Budgets on Imbalanced Drifting Streams](https://arxiv.org/abs/2612.13138)** — quality 48  
   Haopeng Duan, Hang Zhang, Jibing Wu et al. · 2026-12-08  
   _why:_ ablations; strong baselines; code released; accepted: AAAI  
   > Online active learning on imbalanced and drifting streams needs to adapt from scarce supervision that it selects itself. Selectively acquired labels may not reflect the stream's class composition, and realized annotation counts can deviate from nominal budgets. The first…

17. **[Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](https://arxiv.org/abs/2612.11222)** — quality 52  
   Hyunwook Choi, Jungho Lee, Hyunsung Kim et al. · 2026-12-07  
   _why:_ code released; HF daily papers: 114 upvotes  
   > For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-view image, so these models…

18. **[GeoFedGNN: Unifying Urban Graph Federation through Ownership-Conditioned Transfer](https://arxiv.org/abs/2612.13178)** — quality 48  
   Minwei Zhao, Guangyu Xiang, Zhecheng Shi et al. · 2026-12-08  
   _why:_ code released; weights/data released; accepted: AAAI; senior author (h-index 57)  
   > Urban graph learning often spans agencies holding complementary attributes for the same locations (e.g., environmental indicators versus census records in London, inducing vertical federation) and jurisdictions controlling disjoint spatial units and their local topology (e.g.,…

19. **[Variable-size Discovery and Representation of Atomic Propositions](https://arxiv.org/abs/2612.04123)** — quality 72  
   Francesco Ortame, Roberto Navigli · 2026-12-02  
   _why:_ ablations; mechanistic / causal analysis; code released; weights/data released; accepted: EMNLP; HF daily papers: 9 upvotes  
   > Sentence embeddings represent meaning as a single fixed-size vector, regardless of the complexity of the input sentence. This design compresses all propositional structure into a single point, losing part of the internal structure of the sentence in the process. To address this,…

20. **[Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation](https://arxiv.org/abs/2612.13564)** — quality 47  
   Dionysis Christopoulos, Bill Psomas, Sotirios Spanos et al. · 2026-12-08  
   _why:_ strong baselines; code released; 49 pages; HF daily papers: 3 upvotes  
   > Earth observation archives hold decades of imagery, yet finding where and when a described change occurred remains an open problem. We formulate open-vocabulary change localization: given a change query in natural language, find where it happened in an archive of image…

21. **[ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer](https://arxiv.org/abs/2612.11007)** — quality 51  
   Yichen Liu, Guodong Lv, Yintianrun Zhang et al. · 2026-12-07  
   _why:_ strong baselines; code released; HF daily papers: 35 upvotes  
   > Robot datasets continue to grow, yet a new embodiment can still lack training data for tasks already demonstrated on other robots. Differences in mechanics, action interfaces, and camera observations limit the transfer of these recordings, creating a gap between the availability…

22. **[Code Any Shape: Feedforward 3D Program Generation from a Single Image](https://arxiv.org/abs/2612.11712)** — quality 50  
   Zehan Zheng, Wei Cao, Chenlong Wang et al. · 2026-12-07  
   _why:_ code released; HF daily papers: 48 upvotes  
   > Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable compositions of parametric operations and can be generated autoregressively by…

23. **[Computing an Accuracy-Complexity Tradeoff Frontier of Sum-of-Rules Models](https://arxiv.org/abs/2612.11962)** — quality 50  
   George Lyu, Youngjae Shim, Paulo Cortez et al. · 2026-12-07  
   _why:_ strong baselines; mechanistic / causal analysis; code released; accepted: KDD  
   > Sum-of-rules (SoR) models balance accuracy with interpretability: a user can easily read through the yes/no conditions that make up each rule, which is useful in critical domains where predictions must be auditable. Thus, in addition to accuracy, a SoR model must optimize for…

24. **[VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://arxiv.org/abs/2612.11416)** — quality 50  
   Tiancheng Zhao, Peng Liu, Yibo Ma et al. · 2026-12-07  
   _why:_ strong baselines; contamination check; code released; HF daily papers: 10 upvotes  
   > Multimodal agents operating in digital and physical environments must repeatedly choose among alternatives grounded in the current observation, from interface elements on a screen to feasible robot trajectories. We introduce VLX-Decide, a System 1 decision model that maps an…

25. **[WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild](https://arxiv.org/abs/2612.11709)** — quality 50  
   Shihao Wang, Zhiyuan Qi, Xinyu Wei et al. · 2026-12-07  
   _why:_ strong baselines; code released; HF daily papers: 20 upvotes  
   > Driven by large-scale, multi-domain 3D data, recent monocular 3D detectors generalize across novel categories, scenes, and cameras. However, most only support simple, direct prompts (e.g., category names, points, boxes) to identify targets. Natural requests, by contrast, often…


## Blog posts & lab write-ups (last 14 days)

1. **[vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)** — quality 64  
   vLLM · 2026-12-07  
   _why:_ variance / significance; mechanistic / causal analysis; negative results / limitations; weights/data released; long-form (26k chars); source tier 2  
   > A sleeping vLLM engine now leaves 3 MiB per GPU, down from 16,730 MiB, with sleep in 3–6 s and wake in 4–7 s after the first cycle and accuracy unchanged. Built

2. **[Can coding agents accelerate social science?](https://www.anthropic.com/research/social-science-rct)** — quality 63  
   Anthropic Research · 2026-12-07  
   _why:_ strong baselines; variance / significance; reproduction / replication; long-form (26k chars); source tier 1  
   > We randomly gave 400 social scientists access to Claude Code. After six months, they had started 14% more empirical projects than a control group, but hadn’t submitted or posted more papers.

3. **[What have we learnt about how AI systems can influence people?](https://www.aisi.gov.uk/blog/what-have-we-learnt-about-how-ai-systems-can-influence-people)** — quality 62  
   UK AI Security Institute · 2026-12-07  
   _why:_ mechanistic / causal analysis; controlled experiments; human evaluation; long-form (26k chars); source tier 1  
   > What have we learnt about how AI systems can influence people? | AISI Work Read the Frontier AI Trends Report Please enable javascript for this website. A A About Research Grants Blog Contact Careers Home About Research Grants Blog Careers Blog Human Influence What have we…

4. **[Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)** — quality 57  
   UK AI Security Institute · 2026-12-08  
   _why:_ strong baselines; negative results / limitations; source tier 1  
   > Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges | AISI Work Read the Frontier AI Trends Report Please enable javascript for this website. A A About Research Grants Blog Contact Careers Home About Research Grants Blog Careers Blog Cyber & Autonomous…

5. **[Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)** — quality 73  
   Anthropic Research · 2026-12-04  
   _why:_ model-scale sweep; theory; negative results / limitations; contamination check; source tier 1; shared on X by 3 accounts ⚠ hype: superhuman  
   > Jared Kaplan shares Anthropic’s pretraining loss curve, and weighs the advantages and drawbacks of using loss to pace frontier AI.

6. **[Global models, local rivers: our flood forecasting pilot with the WMO](https://research.google/blog/global-models-local-rivers-our-flood-forecasting-pilot-with-the-wmo/)** — quality 52  
   Google Research · 2026-12-08  
   _why:_ negative results / limitations; contamination check; weights/data released; source tier 2  
   > Climate & Sustainability

7. **[Helpful, Honest, and Harmless Robots](https://alignment.anthropic.com/2026/hhh-robots/)** — quality 64  
   Anthropic Alignment Science · 2026-12-05  
   _why:_ negative results / limitations; contamination check; long-form (312k chars); source tier 1  
   > Helpful, Honest, and Harmless Robots Alignment Science Blog Helpful, Honest, and Harmless Robots Contents 1 The Boy Who Cried Robot 2 The Evaluation Gap 3 Helpful, Honest, and Harmless Robots 4 Practical Interventions 5 Conclusion Acknowledgments References Appendix Logan…

8. **[Carnegie Mellon at NeurIPS 2026](https://blog.ml.cmu.edu/2026/12/06/carnegie-mellon-at-neurips-2026/)** — quality 57  
   CMU ML Blog · 2026-12-07  
   _why:_ strong baselines; negative results / limitations; human evaluation; long-form (140k chars); source tier 2  
   > CMU researchers are presenting 246 papers at the Fortieth Annual Conference on Neural Information Processing Systems (NeurIPS 2026), held from December 6-12 at the International Convention Centre in Sydney, Australia. Here is a quick overview of the areas our researchers are…

9. **[MixFusion in vLLM-Omni: Mixed-Resolution Batching for Diffusion Serving](https://vllm.ai/blog/2026-12-07-mixfusion)** — quality 57  
   vLLM · 2026-12-07  
   _why:_ strong baselines; mechanistic / causal analysis; reproduction / replication; long-form (60k chars); source tier 2  
   > MixFusion separates reusable mixed-resolution batching machinery from model adaptation in vLLM-Omni. We explain the shared abstractions and evaluate the current

10. **[OpenAI perplexity shows a trend break, but we don’t see this in agentic capability measures like ECI and MCI. We present a possible reconciliation: models differ in their ability to utilize multiple output tokens.](https://metr.org/notes/2026-12-05-possible-explanation-for-trend-break-discrepancies/)** — quality 63  
   METR · 2026-12-05  
   _why:_ variance / significance; mechanistic / causal analysis; negative results / limitations; source tier 1  
   > In this post we present a possible explanation for why OpenAI’s perplexity data shows a pronounced trend break, whilst some capability metrics like ECI (Epoch Capability Index) and MCI ( METR Capability Index ) do not. In short, we think that models also differ in their ability…

11. **[Interpretability team priorities update](https://transformer-circuits.pub/2026/priorities-update/index.html)** — quality 66  
   Transformer Circuits · 2026-12-04  
   _why:_ mechanistic / causal analysis; negative results / limitations; source tier 1; shared on X by 1 account  
   > We describe our team's current research directions, which are now geared toward present-day safety applications. We're focusing on monitoring unverbalized misalignment and root-causing unwanted behaviors, alongside basic science of model cognition and generalization.

12. **[Textual User Taste: Building and Evaluating Natural-Language User Context at Spotify](https://research.atspotify.com/2026/12/textual-user-taste-building-and-evaluating-natural-language-user-context-at-spotify/)** — quality 44  
   Spotify Research · 2026-12-09  
   _why:_ variance / significance; mechanistic / causal analysis; negative results / limitations; source tier 3  
   > TL;DR: In a paper presented at the CARS workshop at RecSys 2026, we introduced Textual User Taste, a... The post Textual User Taste: Building and Evaluating Natural-Language User Context at Spotify appeared first on Spotify Research .


## Shared on X, in newsletters & on HN/Reddit (last 14 days)

1. **[vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)** — quality 64  
   vLLM · 2026-12-07  
   _why:_ variance / significance; mechanistic / causal analysis; negative results / limitations; weights/data released; long-form (26k chars); source tier 2  
   > A sleeping vLLM engine now leaves 3 MiB per GPU, down from 16,730 MiB, with sleep in 3–6 s and wake in 4–7 s after the first cycle and accuracy unchanged. Built

2. **[Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)** — quality 73  
   Anthropic Research · 2026-12-04  
   _why:_ model-scale sweep; theory; negative results / limitations; contamination check; source tier 1; shared on X by 3 accounts ⚠ hype: superhuman  
   > Jared Kaplan shares Anthropic’s pretraining loss curve, and weighs the advantages and drawbacks of using loss to pace frontier AI.

3. **[Interpretability team priorities update](https://transformer-circuits.pub/2026/priorities-update/index.html)** — quality 66  
   Transformer Circuits · 2026-12-04  
   _why:_ mechanistic / causal analysis; negative results / limitations; source tier 1; shared on X by 1 account  
   > We describe our team's current research directions, which are now geared toward present-day safety applications. We're focusing on monitoring unverbalized misalignment and root-causing unwanted behaviors, alongside basic science of model cognition and generalization.

4. **[Recurloop Transformer: Superposition Across Depth and Tokens](https://arxiv.org/abs/2612.03907)** — quality 71  
   Wenjun Feng, Yifei Shen, Hao Liu et al. · 2026-12-02  
   _why:_ ablations; strong baselines; mechanistic / causal analysis; weights/data released; code released; HF daily papers: 134 upvotes  
   > Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at fixed parameter count, in both finite-data and fresh-data regimes. A natural route is superposition, reusing shared weights for multiple…

5. **[LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2612.11533)** — quality 49  
   Haiquan Lu, Zigeng Chen, Xinchao Wang · 2026-12-07  
   _why:_ code released; HF daily papers: 68 upvotes; shared on X by 1 account  
   > Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, this recurrence incurs higher decoding latency than standard Transformer models of comparable parameter size.…

6. **[Wellbeing and AI use: a study of 2,000 Claude users](https://www.anthropic.com/research/wellbeing-ai-use)** — quality 72  
   Anthropic Research · 2026-12-02  
   _why:_ variance / significance; negative results / limitations; long-form (35k chars); source tier 1; shared on X by 1 account; in newsletters: Don't Worry About the Vase (Zvi)  
   > We studied how about 2,000 Claude users’ wellbeing relates to their AI use. How they approached AI tended to be more closely linked to wellbeing than how much they used Claude.

7. **[JELLO: Learning to Loop Diffusion Transformers for Reward Alignment](https://arxiv.org/abs/2612.09015)** — quality 55  
   Leo Zhu, Abhinav Shrivastava, Anirud Aggarwal · 2026-12-05  
   _why:_ human evaluation; code released; HF daily papers: 1 upvotes; senior author (h-index 49); shared on X by 1 account  
   > Diffusion transformers (DiTs) generate images and videos by spending test-time compute on iterative denoising, yet execute each transformer block only once per denoising step. Recent work loops DiT blocks to increase effective depth without adding parameters, but relies on…

8. **[TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs](https://arxiv.org/abs/2612.10823)** — quality 48  
   Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu et al. · 2026-12-07  
   _why:_ code released; HF daily papers: 2 upvotes; shared on X by 1 account  
   > Diffusion Transformers (DiTs) have strong generative capabilities, but their large parameter counts limit deployment efficiency. Existing depth-pruning approaches reduce model size by removing redundant Transformer blocks directly, often at the cost of degraded generation…

9. **[Introducing MedGemma 2: Our most capable open model for health AI developers](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)** — quality 60  
   Google Research · 2026-12-03  
   _why:_ strong baselines; negative results / limitations; weights/data released; source tier 2; shared on X by 1 account  
   > Generative AI

10. **[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)** — quality 58  
   Melissa Z. Pan, Shuo Yang, Negar Arabzadeh et al. · 2026-12-03  
   _why:_ controlled experiments; code released; HF daily papers: 3 upvotes; senior author (h-index 164); shared on X by 1 account  
   > Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect…

11. **[Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)** — quality 57  
   Adnen Abdessaied, Ravichandra Addanki, Axel Sauer et al. · 2026-12-03  
   _why:_ strong baselines; weights/data released; HF daily papers: 11 upvotes; shared on X by 1 account  
   > We give a scalable recipe for training language flow models from scratch, geared toward the discrete nature of language and guided by an analysis of the noise level at which a token becomes decodable from its noisy embedding. With this recipe, we train FLUNG 8B with variational…

12. **[Scaling a coordinated response to critical vulnerabilities](https://openai.com/index/vulnerability-response-with-ai)** — quality 39  
   OpenAI · 2026-12-08  
   _why:_ source tier 3; shared on X by 1 account  
   > Learn how OpenAI uses Codex to coordinate vulnerability response, assess risks across software products, and test defenses before patches are available.
