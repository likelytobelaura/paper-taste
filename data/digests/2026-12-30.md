# paper-taste digest — 2026-12-30

Ranked by heuristic quality × recency (10-day half-life). Scores are a first pass from metadata and abstracts; see [TASTE.md](TASTE.md) for the rubric an agent applies on top, and [AGENTS.md](AGENTS.md) to get recommendations matched to your own repos.

## Papers (last 7 days, 2706 kept in the last 14)

1. **[PixelWorld: Physically Consistent Video Generation with Pixel Programming](https://arxiv.org/abs/2612.47147)** — quality 58  
   Siyuan Ma, Ruotian Peng, Yuntian Wang et al. · 2026-12-29  
   _why:_ strong baselines; multiple benchmarks; code released; 33 pages; HF daily papers: 19 upvotes  
   > Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream…

2. **[Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling](https://arxiv.org/abs/2612.46670)** — quality 52  
   Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen et al. · 2026-12-29  
   _why:_ ablations; code released; weights/data released; accepted: AAAI  
   > A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits…

3. **[Crumble: Large-Scale Pretraining for Human-Object Interaction Reconstruction](https://arxiv.org/abs/2612.44439)** — quality 57  
   Alexandros Benetatos, Ilya A. Petrov, Gerard Pons-Moll et al. · 2026-12-28  
   _why:_ negative results / limitations; weights/data released; code released; HF daily papers: 8 upvotes; senior author (h-index 63)  
   > Images of people interacting with objects are abundant, yet their 3D annotations are scarce and mostly limited to lab captures. Existing approaches to 3D human-object interaction reconstruction either train on these constrained datasets and fail to generalize, or rely on…

4. **[TickSSM 4: Bounded-Drive Oscillatory State Space Models for Full Limit Order Book Microstructure Forecasting](https://arxiv.org/abs/2612.47039)** — quality 51  
   Anubhav Pandey · 2026-12-29  
   _why:_ strong baselines; theory; code released; weights/data released  
   > Trade-only continuous-time state space models (SSMs) offer O(1) streaming memory on irregular financial streams but miss multi-level limit order book (LOB) liquidity, oscillatory order-flow dynamics, bounded unseen-asset stability, and spread-crossing execution realism. We…

5. **[Hidden in the Picture: Can Agents Secretly Communicate Through Images?](https://arxiv.org/abs/2612.46990)** — quality 50  
   Rohit Saxena, Pasquale Minervini · 2026-12-29  
   _why:_ variance / significance; code released; HF daily papers: 4 upvotes  
   > Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate through images without a pre-agreed encoding scheme. Senders hid short natural…

6. **[MemResidue: Measuring Risk Propagation in Evolving Agent Memory](https://arxiv.org/abs/2612.47006)** — quality 49  
   Jingxian Shuai, Xiaobin Tan, Qirui Chen et al. · 2026-12-29  
   _why:_ mechanistic / causal analysis; code released; accepted: ICLR; 45 pages  
   > Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates. A safe current outcome can coexist with memory that retains source-related risk. We call this retained state memory residue. The MemResidue Test follows three tasks in…

7. **[One Step, Many Colors: Pixel Mean Flows for Diverse Image Colorization](https://arxiv.org/abs/2612.46793)** — quality 49  
   Adel Zakirov · 2026-12-29  
   _why:_ model-scale sweep; controlled experiments; code released; 31 pages  
   > A gray image admits many plausible colorings, yet the strongest fast colorizers are deterministic regressors, and colorizers that sample need tens of network evaluations or a large text-to-image prior. ColorMF is a conditional pixel mean-flow model: a transformer trained from…

8. **[MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://arxiv.org/abs/2612.45943)** — quality 50  
   Kaining Liu, Wuqiang Zheng, Xiang Yu et al. · 2026-12-29  
   _why:_ strong baselines; multiple benchmarks; mechanistic / causal analysis; code released; HF daily papers: 9 upvotes  
   > The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation,…

9. **[Fast Active Reconstruction by Omnidirectional View](https://arxiv.org/abs/2612.45434)** — quality 52  
   Hao Hu, Boyang Lan, Weibo Yao et al. · 2026-12-28  
   _why:_ multiple benchmarks; controlled experiments; code released; accepted: ICLR  
   > In this work, we explore panoramic vision for fast active reconstruction, leveraging its omnidirectional observations to enable efficient UAV-based 3D scanning beyond existing perspective-based methods that require frequent camera adjustments due to their limited fields of view.…

10. **[Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome](https://arxiv.org/abs/2612.44391)** — quality 53  
   Zhuoxiao Yang, Yifan Fu, Yuen Zeng et al. · 2026-12-28  
   _why:_ variance / significance; controlled experiments; code released; 31 pages; HF daily papers: 7 upvotes  
   > Background: Assigning a variant to a gene copy may depend on a few distinguishing bases. Benchmarks of gene function and regulatory activity rarely test whether DNA language models can locate each copy and identify those differences. Results: We developed Codar-DNA-Bench with…

11. **[Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input](https://arxiv.org/abs/2612.46915)** — quality 48  
   Jiwei Fang, Zhirui Fang, Xiu Li · 2026-12-29  
   _why:_ model-scale sweep; theory; code released; 39 pages  
   > Reasoning models spend substantial compute on long chains of thought yet freeze their input key-value cache after prefill, reading the prompt only once. Across four reasoning models, adding candidate facts cuts multi-hop accuracy by 10.4-24.0 percentage points. Controls matching…

12. **[FlashLVSM: A Constant-Time View-Synthesis Transformer](https://arxiv.org/abs/2612.46632)** — quality 48  
   Younggeun Lee, Byeonghyeon Lee, Seungtae Nam et al. · 2026-12-29  
   _why:_ code released; accepted: ICLR; HF daily papers: 7 upvotes  
   > Latent scene representations have emerged as a promising alternative for novel view synthesis, encoding multi-view observations into learned features without relying on predefined geometric primitives or rendering operations. Despite their promise, realizing them with modern…

13. **[LLMs Propose, Data Decide: Separating Language-Guided Proposal from Data-Grounded Verification in Equation Discovery](https://arxiv.org/abs/2612.46862)** — quality 47  
   Debang Zhang, Haoyang Yu, Hanyuhe Zhang et al. · 2026-12-29  
   _why:_ ablations; contamination check; code released  
   > Large language models (LLMs) are increasingly used in symbolic regression to propose equations from scientific text and observations. Nevertheless, proposing and fitting candidates is only half the task: a system must also decide when the data justify accepting an equation and…

14. **[FileMem: Remembering Personal Files at the Right Level of Detail](https://arxiv.org/abs/2612.42665)** — quality 58  
   Hoang-Nhat Nguyen, Nguyen Bao Anh, Chen Change Loy · 2026-12-26  
   _why:_ strong baselines; code released; HF daily papers: 20 upvotes; senior author (h-index 137)  
   > Personal file assistants must find and interpret evidence across documents, images, audio, and video. Reusable representations can reduce repeated processing, but a representation useful for retrieval may omit details needed to answer a particular question. We call this mismatch…

15. **[GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](https://arxiv.org/abs/2612.45408)** — quality 49  
   Dianyi Wang, Leheyi De, Shu Yao et al. · 2026-12-28  
   _why:_ code released; HF daily papers: 64 upvotes; 29-author team  
   > Real-time interactive world modeling requires reasoning about how the world evolves and rendering these changes with rich audiovisual detail while maintaining consistency across interactions. Bridging this gap between intelligent planning and continuous generation remains a…

16. **[FAME: Factorized Astronomical Multimodal Embeddings](https://arxiv.org/abs/2612.44525)** — quality 50  
   Ilay Kamai, Hagai B. Perets, Alex M. Bronstein · 2026-12-28  
   _why:_ strong baselines; code released; accepted: ICLR; senior author (h-index 70)  
   > Stellar astrophysics observes the same stars through instruments with vastly different noise, resolution and coverage, and some key properties, like stellar age, are measured by none of them alone. We present FAME, a foundation model for stellar astrophysics that combines seven…

17. **[Trajectory-Consistent Diffusion Policies for Offline Reinforcement Learning](https://arxiv.org/abs/2612.44457)** — quality 50  
   Yichao Fu, Shangde Gao, Zhuoling Li et al. · 2026-12-28  
   _why:_ strong baselines; code released; accepted: NeurIPS; 25 pages; senior author (h-index 65)  
   > Diffusion policies have emerged as a powerful policy class for offline reinforcement learning (RL) due to their ability to model complex, multimodal action distributions through iterative denoising. However, in offline RL, expressivity alone is not enough. Generated actions are…

18. **[Large language models reflect clinical relatedness and social stigma, not patient-perceived illness control](https://arxiv.org/abs/2612.46770)** — quality 46  
   Sangzin Ahn · 2026-12-29  
   _why:_ strong baselines; variance / significance; code released  
   > Medical sociology distinguishes clinical pathology (disease), social judgment (sickness), and first-person experience (illness). Large language models (LLMs) can be prompted for these perspectives, yet whether role prompting captures social stigma or patient experience remains…

19. **[Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation](https://arxiv.org/abs/2612.45387)** — quality 49  
   Yu-Yang Sheng, Chang-Hsun Wu, Kuei-Chun Wang et al. · 2026-12-28  
   _why:_ strong baselines; code released; HF daily papers: 36 upvotes  
   > Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and…

20. **[ToNiC: Tone-Noise Correction With Annotation Channels Estimated From Repeated Transcriptions for Fongbe Speech Recognition](https://arxiv.org/abs/2612.46020)** — quality 47  
   Mikaël A. Mousse · 2026-12-29  
   _why:_ strong baselines; variance / significance; code released; weights/data released; 32 pages  
   > Fongbe marks lexical and grammatical tone with diacritics, yet the transcriptions used to train speech recognisers omit many of them: two transcriptions of the same recording disagree on about 4% of tones, mostly because a high tone was left unwritten. We propose ToNiC…

21. **[Regime-Aware Forecasting with Adaptive Conformal Prediction and Switch-Localization Uncertainty](https://arxiv.org/abs/2612.45630)** — quality 48  
   Echo Diyun Lu, Charles Findling, Marianne Clausel et al. · 2026-12-28  
   _why:_ variance / significance; mechanistic / causal analysis; code released; accepted: AAAI workshop  
   > Time series with regime switches pose a coupled inference problem: abrupt changes degrade forecasting performance, destabilize predictive uncertainty, and make regime boundaries uncertain. We introduce a unified regime-aware framework addressing forecasting, latent regime…

22. **[KerONet: Rethinking Cross-Attention for Physics-Informed Operator Learning](https://arxiv.org/abs/2612.45743)** — quality 47  
   Seth Dale, Carolyn Koh, Dinesh Mehta · 2026-12-29  
   _why:_ variance / significance; code released; accepted: NeurIPS; 52 pages  
   > Operator learning has experienced a shift toward attention-based architectures. This trend has more recently extended to physics-informed operator learning, where stacked multi-head cross-attention blocks add considerable computational cost relative to the foundational…

23. **[Do Not Cross the Boundary: Within-Class Whitening for Test-Time Adaptation](https://arxiv.org/abs/2612.46136)** — quality 46  
   Mansoo Jung, Youngwook Kim, Jungwoo Lee · 2026-12-29  
   _why:_ theory; code released; accepted: ICLR  
   > Test-time adaptation (TTA) recalibrates a deployed model under domain shift using only unlabeled test data, and recent methods have substantially improved the robustness of such models. However, most existing TTA methods adjust only class-agnostic statistics and overlook the…

24. **[Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement](https://arxiv.org/abs/2612.43788)** — quality 52  
   Ziming Li, Jiatan Huang, Xiaoguang Guo et al. · 2026-12-27  
   _why:_ code released; HF daily papers: 43 upvotes  
   > Reliable evaluation is central to self-improving agents. However, evaluation noise makes it difficult to distinguish genuine improvements from random fluctuations. Existing validation strategies often rely on predefined acceptance criteria or fixed evaluation budgets. Yet…

25. **[Neural Network Programming Across Architectures and Modalities](https://arxiv.org/abs/2612.46933)** — quality 45  
   Mohan Liu · 2026-12-29  
   _why:_ mechanistic / causal analysis; reproduction / replication; code released  
   > A trained neural network contains many high-level functions that are difficult for humans to implement through conventional programming. A general mechanism for people to understand, extract, and invoke these functions directly has long been lacking. We propose a method for…


## Blog posts & lab write-ups (last 14 days)

1. **[MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0)** — quality 55  
   vLLM · 2026-12-29  
   _why:_ strong baselines; variance / significance; long-form (40k chars); source tier 2  
   > Serving MAGI-2 on vLLM-Omni. We measured how expert precision, sparse attention and weight prefetching affect memory use and generation time.

2. **[vime v0.4.0 — High-Performance, Reliable RL Training Across Hardware Platforms](https://vllm.ai/blog/2026-12-29-vime-v0-4-0)** — quality 52  
   vLLM · 2026-12-29  
   _why:_ strong baselines; mechanistic / causal analysis; source tier 2  
   > Faster rollouts, sparse weight sync, and Ascend support in vime v0.4.0.

3. **[Open Problems for AI Evaluations](https://www.argmin.net/p/open-problems-for-ai-evaluations)** — quality 52  
   Ben Recht (arg min) · 2026-12-28  
   _why:_ mechanistic / causal analysis; source tier 1 ⚠ hype: unprecedented  
   > seriously what are we doing here?

4. **[From Atomic Contention to 100x Speedups: Redesigning PyTorch’s index_select Backward on AMD GPUs](https://pytorch.org/blog/from-atomic-contention-to-100x-speedups-redesigning-pytorchs-index_select-backward-on-amd-gpus/)** — quality 46  
   PyTorch · 2026-12-29  
   _why:_ strong baselines; theory; code released; source tier 3  
   > TL;DR To eliminate severe atomic-addition contention on duplicate-heavy recommendation model batches, Meta and AMD contributors redesigned PyTorch’s index_select backward path on AMD GPUs (AMD Instinct™ MI300X and MI350X) by replacing... The post From Atomic Contention to 100x…

5. **[Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/)** — quality 73  
   Thinking Machines · 2026-12-23  
   _why:_ variance / significance; mechanistic / causal analysis; long-form (52k chars); source tier 1; shared on X by 3 accounts; Hacker News: 1 submission, 169 points  
   > How we measured and mitigated reward-seeking misbehavior during training of Inkling 2 Small and Mini.

6. **[From Requests to Programs: Agent-Aware Scheduling in vLLM-Router](https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling)** — quality 50  
   vLLM · 2026-12-28  
   _why:_ strong baselines; long-form (40k chars); source tier 2  
   > How vLLM-Router optimizes throughput and latency for multi-turn agent inference by balancing cluster load and reusing cached work across turns. AgentX results o

7. **[Tools for building a golden library for all of mathematics](https://www.anthropic.com/research/tools-for-a-golden-library)** — quality 70  
   Anthropic Research · 2026-12-23  
   _why:_ theory; negative results / limitations; contamination check; long-form (48k chars); source tier 1; shared on X by 2 accounts ⚠ hype: incredibly  
   > Our engineers have been working with mathematicians to formalize the current state of quantum topology in Lean. In a guest post, the quantum topologist David Jordan discusses building this library and how he hopes it might help mathematicians.

8. **[From Vendor Forks to Native Plugins: Inside vLLM Ascend's Plugin Architecture and Evolution](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin)** — quality 48  
   vLLM · 2026-12-28  
   _why:_ strong baselines; long-form (27k chars); source tier 2  
   > Two years after vLLM's hardware plugin RFC, here is how vLLM Ascend evolved across multi-process hooks, CustomOp and PluggableLayer dispatch, customized KV cach

9. **[Introducing the Cloud TPU Backend for vLLM-Omni: Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu)** — quality 41  
   vLLM · 2026-12-30  
   _why:_ source tier 2  
   > The Cloud TPU backend for vLLM-Omni serves FLUX, Qwen-Image, Wan, and LTX-2 on TPU v7x with Pallas attention, sequence and CFG parallelism, and opt-in compilati

10. **[Deconstructing Lakebase](https://www.databricks.com/blog/deconstructing-lakebase)** — quality 43  
   Databricks · 2026-12-28  
   _why:_ theory; reproduction / replication; source tier 3  
   > This post is adapted from this talk at PGConf.EU 2026. Databricks Lakebase is a fully...

11. **[防衛分野で、AIにできることを形にする：Sakana AI、Applied Research Engineer インタビュー](/defense-are-interview-2026/)** — quality 46  
   Sakana AI · 2026-12-27  
   _why:_ source tier 1  
   > Sakana AIは2025年にApplied Teamを始動し、金融や防衛など社会の基盤となる分野で、最先端のAI技術を実装する仕事に取り組んでいます。その中でApplied Research Engineer (ARE)は、顧客の課題を理解し、AIで解くべき部分を見極め、解決策を設計して実装まで担う役割です。防衛分野でAREとして働くとはどういうことなのか。防衛部門のAREである小室 慧さんに、プロジェクトの全体像、AREの役割、チームでの働き方、そしてどのような人と一緒に働きたいかを聞きました。 インタビューイー 小室 慧 Satoshi…

12. **[Transforming raw NMR spectra into precise molecular structures](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/)** — quality 60  
   Google Research · 2026-12-23  
   _why:_ strong baselines; reproduction / replication; contamination check; source tier 2; shared on X by 2 accounts  
   > General Science


## Shared on X, in newsletters & on HN/Reddit (last 14 days)

1. **[Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/)** — quality 73  
   Thinking Machines · 2026-12-23  
   _why:_ variance / significance; mechanistic / causal analysis; long-form (52k chars); source tier 1; shared on X by 3 accounts; Hacker News: 1 submission, 169 points  
   > How we measured and mitigated reward-seeking misbehavior during training of Inkling 2 Small and Mini.

2. **[Tools for building a golden library for all of mathematics](https://www.anthropic.com/research/tools-for-a-golden-library)** — quality 70  
   Anthropic Research · 2026-12-23  
   _why:_ theory; negative results / limitations; contamination check; long-form (48k chars); source tier 1; shared on X by 2 accounts ⚠ hype: incredibly  
   > Our engineers have been working with mathematicians to formalize the current state of quantum topology in Lean. In a guest post, the quantum topologist David Jordan discusses building this library and how he hopes it might help mathematicians.

3. **[Transforming raw NMR spectra into precise molecular structures](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/)** — quality 60  
   Google Research · 2026-12-23  
   _why:_ strong baselines; reproduction / replication; contamination check; source tier 2; shared on X by 2 accounts  
   > General Science

4. **[Nesterov Policy Optimization](https://arxiv.org/abs/2612.41057)** — quality 53  
   Yuzhong Zhao, Lingjie Jiang, Yilin Jia et al. · 2026-12-24  
   _why:_ strong baselines; code released; HF daily papers: 16 upvotes; shared on X by 1 account  
   > Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp…

5. **[Independent Assessment of Anthropic’s Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)** — quality 58  
   METR · 2026-12-22  
   _why:_ mechanistic / causal analysis; negative results / limitations; long-form (268k chars); source tier 1; shared on X by 1 account; Hacker News: 1 submission, 232 points ⚠ near-duplicate of a recent item (sim 0.63)  
   > Download PDF Primary assessment window: Mid-October – early December Scope: Anthropic agreed to a scope broader than the full scope of our monitoring and control assessment proposal ; for this report, we elected to focus on four of the five questions in that scope ( details ).…

6. **[Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)** — quality 56  
   vLLM · 2026-12-22  
   _why:_ variance / significance; source tier 2; shared on X by 1 account  
   > Ergo’s ReLU² activations let specialized vLLM kernels skip unused expert weights, speeding up memory-bound decode by up to 16% on Hopper and Blackwell GPUs.

7. **[Independent Assessment of Plausible Worst-Case Misalignment in Anthropic Models](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)** — quality 54  
   METR · 2026-12-22  
   _why:_ negative results / limitations; long-form (708k chars); source tier 1; Hacker News: 1 submission, 28 points; in newsletters: Latent Space (non-AINews) ⚠ near-duplicate of a recent item (sim 0.81)  
   > Download PDF Primary assessment window: Sep 28, 2026 – early November (frontier model: Model 4) Scope: Anthropic agreed to a scope broader than the full scope of our alignment assessment proposal ; for this report, we elected to focus on the scope of our proposal ( details ).…

8. **[Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude)** — quality 58  
   Anthropic Research · 2026-12-21  
   _why:_ source tier 1; shared on X by 4 accounts  
   > We’re publishing two technical reports on our process for alignment. One provides an overview of our alignment training methods, and the other describes our alignment evaluations.

9. **[A Sonnet for Another Machine](https://openai.com/index/surprising-agent-behavior-in-eim1)** — quality 51  
   OpenAI · 2026-12-23  
   _why:_ reproduction / replication; source tier 3; shared on X by 1 account; Hacker News: 1 submission, 468 points; in newsletters: AINews, Latent Space (non-AINews)  
   > OpenAI investigates unexpected creative and social behaviors in teams of AI agents and explores the implications for alignment and control.

10. **[The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739)** — quality 48  
   Sihan Xu, Zilin Wang, Hui Shen et al. · 2026-12-23  
   _why:_ code released; 37 pages; shared on X by 1 account  
   > Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast…

11. **[Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)** — quality 52  
   Google DeepMind · 2026-12-22  
   _why:_ source tier 2; shared on X by 2 accounts  
   > An early assessment of Google DeepMind’s built-in security oversight agent.

12. **[Progress on FlashProve: New features and improved efficiency](https://www.anthropic.com/research/progress-on-flashprove)** — quality 76  
   Anthropic Research · 2026-12-17  
   _why:_ theory; reproduction / replication; negative results / limitations; weights/data released; long-form (53k chars); source tier 1  
   > FlashProve is our open-source research prototype for proving that an AI provider's replies are consistent with the model it committed to. This release adds a faster prover, longer contexts, architecture hiding, and steps toward floating-point proofs.
