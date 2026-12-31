# paper-taste digest — 2026-12-31

Ranked by heuristic quality × recency (10-day half-life). Scores are a first pass from metadata and abstracts; see [TASTE.md](TASTE.md) for the rubric an agent applies on top, and [AGENTS.md](AGENTS.md) to get recommendations matched to your own repos.

## Papers (last 7 days, 2707 kept in the last 14)

1. **[Omni Agents' Last Exam](https://arxiv.org/abs/2612.48994)** — quality 62  
   Jiahao Wang, Yize Zhang, Yukai Huang et al. · 2026-12-30  
   _why:_ multiple benchmarks; code released; 38 pages; HF daily papers: 67 upvotes; 19-author team  
   > While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visual workflows remains largely unexplored. Existing benchmarks focus mainly on…

2. **[PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models](https://arxiv.org/abs/2612.47191)** — quality 59  
   Yawen Luo, Nanxuan Zhao, Ziwen Chen et al. · 2026-12-29  
   _why:_ mechanistic / causal analysis; negative results / limitations; code released; HF daily papers: 37 upvotes  
   > Existing unified multimodal models (UMMs) struggle with fine-grained image generation and editing, such as multi-object composition and precise spatial manipulation. This limitation mainly stems from an internal capability disconnect: although the understanding tower exhibits…

3. **[PixelWorld: Physically Consistent Video Generation with Pixel Programming](https://arxiv.org/abs/2612.47147)** — quality 58  
   Siyuan Ma, Ruotian Peng, Yuntian Wang et al. · 2026-12-29  
   _why:_ strong baselines; multiple benchmarks; code released; 33 pages; HF daily papers: 22 upvotes  
   > Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream…

4. **[CineLong: Consistent Long-Horizon Multi-Shot Audio-Visual Generation](https://arxiv.org/abs/2612.48799)** — quality 54  
   Minghong Cai, Zhenhao Yang, Kaixin Ding et al. · 2026-12-30  
   _why:_ strong baselines; mechanistic / causal analysis; code released; 25 pages; HF daily papers: 7 upvotes  
   > Generating coherent long-form audio-visual narratives requires preserving character and scene identities while maintaining the continuity of motion and sound across shots. This calls for training data annotations that connect local events across a narrative and a memory…

5. **[Reelvolve: Recursively Self-Evolving Code-Video Agents](https://arxiv.org/abs/2612.45391)** — quality 62  
   Merrick Lei, Yujia Zhang, Longbin Ji et al. · 2026-12-28  
   _why:_ controlled experiments; reproduction / replication; code released; HF daily papers: 72 upvotes  
   > Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the…

6. **[VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code](https://arxiv.org/abs/2612.48731)** — quality 53  
   Hongcheng Gao, Zelin Zheng, Alex Zhou et al. · 2026-12-30  
   _why:_ ablations; variance / significance; 25 pages; HF daily papers: 13 upvotes  
   > Current approaches to reinforcing physical understanding in multimodal large language models (MLLMs) follow two tracks: physical question answering (QA) training and agentic robot training. The former scales easily but lacks physical interaction; the latter enables physical…

7. **[QuRepair: Diagnosis-Guided LLM Repair for Multi-Framework Quantum Software](https://arxiv.org/abs/2612.47351)** — quality 56  
   Ali Slim, Haydar Hamieh, Jawad Kotaich et al. · 2026-12-29  
   _why:_ ablations; strong baselines; mechanistic / causal analysis; code released; accepted: ICLR; 37 pages  
   > Large language models (LLMs) have shown strong performance in classical program repair, but quantum programs introduce challenges arising from quantum-specific operations, semantics, and programming frameworks. We introduce QuRepair, a structured quantum-aware repair framework…

8. **[Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?](https://arxiv.org/abs/2612.45939)** — quality 58  
   Xiaoyang Chen, Zefeng He, Xinyu Zhang et al. · 2026-12-29  
   _why:_ mechanistic / causal analysis; controlled experiments; code released; HF daily papers: 16 upvotes  
   > Looped Transformers repeatedly apply a shared block of layers per token, which inherently entails parameter reuse. Although recent looped LLMs report higher accuracy alongside shorter Chain-of-Thought (CoT) responses, prior studies do not isolate the effect of parameter reuse,…

9. **[MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://arxiv.org/abs/2612.45943)** — quality 58  
   Kaining Liu, Wuqiang Zheng, Xiang Yu et al. · 2026-12-29  
   _why:_ strong baselines; multiple benchmarks; mechanistic / causal analysis; code released; HF daily papers: 13 upvotes  
   > The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation,…

10. **[SkyCUA: Towards Real-Time Computer-Use Agents](https://arxiv.org/abs/2612.48821)** — quality 52  
   Yuhan Guo, Pengfei Wang, Qiankun Shi et al. · 2026-12-30  
   _why:_ code released; weights/data released; HF daily papers: 42 upvotes  
   > Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared…

11. **[The Precision Trap in Continual Low-Precision Adaptation](https://arxiv.org/abs/2612.48059)** — quality 51  
   Igor Svoboda · 2026-12-30  
   _why:_ strong baselines; theory; contamination check; code released; 30 pages  
   > Orthogonal continual learning protects prior tasks by keeping new weight updates orthogonal to a protected activation subspace. That guarantee holds before rounding, yet breaks on deployed hardware: on production bf16 and FP8 grids, typical continual updates are tens to hundreds…

12. **[Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input](https://arxiv.org/abs/2612.46915)** — quality 53  
   Jiwei Fang, Zhirui Fang, Xiu Li · 2026-12-29  
   _why:_ model-scale sweep; theory; code released; 39 pages; HF daily papers: 2 upvotes  
   > Reasoning models spend substantial compute on long chains of thought yet freeze their input key-value cache after prefill, reading the prompt only once. Across four reasoning models, adding candidate facts cuts multi-hop accuracy by 10.4-24.0 percentage points. Controls matching…

13. **[Hidden in the Picture: Can Agents Secretly Communicate Through Images?](https://arxiv.org/abs/2612.46990)** — quality 53  
   Rohit Saxena, Pasquale Minervini · 2026-12-29  
   _why:_ variance / significance; code released; HF daily papers: 9 upvotes  
   > Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate through images without a pre-agreed encoding scheme. Senders hid short natural…

14. **[UniCoMark: Unbiased and Robust Multi-bit LLM Watermarking via Co-design of Error-resilient Recovery and Sampling](https://arxiv.org/abs/2612.48677)** — quality 49  
   Yunkai Zhao, Yanxue Jia, Binghui Wang · 2026-12-30  
   _why:_ strong baselines; theory; code released; accepted: ICLR; 32 pages  
   > Multi-bit watermarking for large language models (LLMs) aims to embed decodable source identifiers into generated text, but exact and robust recovery remains difficult while preserving text quality in normal and adversarial settings. We propose UniCoMark, which co-designs two…

15. **[Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome](https://arxiv.org/abs/2612.44391)** — quality 58  
   Zhuoxiao Yang, Yifan Fu, Yuen Zeng et al. · 2026-12-28  
   _why:_ variance / significance; controlled experiments; code released; 31 pages; HF daily papers: 7 upvotes  
   > Background: Assigning a variant to a gene copy may depend on a few distinguishing bases. Benchmarks of gene function and regulatory activity rarely test whether DNA language models can locate each copy and identify those differences. Results: We developed Codar-DNA-Bench with…

16. **[Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling](https://arxiv.org/abs/2612.46670)** — quality 52  
   Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen et al. · 2026-12-29  
   _why:_ ablations; code released; weights/data released; accepted: AAAI  
   > A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits…

17. **[YiMu: Direct Your Avatar in Real Time with Versatile Control](https://arxiv.org/abs/2612.45409)** — quality 55  
   Yanghao Wang, Hongrui Wang, Dong Liang et al. · 2026-12-28  
   _why:_ code released; HF daily papers: 111 upvotes; 20-author team  
   > Interactive video generation requires models to respond to a sequence of control signals while maintaining temporal coherence. Recent advances in multimodal conditioning and real-time generation have enabled applications ranging from digital human assistants to interactive video…

18. **[Dory2.0 4B: A Looped Language Model That Teaches Itself](https://arxiv.org/abs/2612.47240)** — quality 51  
   Faisal Ladhak, Shantanu Acharya, Adi Renduchintala et al. · 2026-12-29  
   _why:_ multiple benchmarks; mechanistic / causal analysis; weights/data released; HF daily papers: 7 upvotes  
   > We present Dory2.0, a 4B-parameter looped language model whose accuracy improves with the number of loops per token. Dory2.0 is a hybrid model that combines Gated DeltaProduct and attention layers and applies a shared recurrent block one to four times, allowing a single…

19. **[TickSSM 4: Bounded-Drive Oscillatory State Space Models for Full Limit Order Book Microstructure Forecasting](https://arxiv.org/abs/2612.47039)** — quality 51  
   Anubhav Pandey · 2026-12-29  
   _why:_ strong baselines; theory; code released; weights/data released  
   > Trade-only continuous-time state space models (SSMs) offer O(1) streaming memory on irregular financial streams but miss multi-level limit order book (LOB) liquidity, oscillatory order-flow dynamics, bounded unseen-asset stability, and spread-crossing execution realism. We…

20. **[WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations](https://arxiv.org/abs/2612.47164)** — quality 51  
   Suhwan Choi, Jaeyoon Jung, Seonghu Jeon et al. · 2026-12-29  
   _why:_ code released; HF daily papers: 97 upvotes; 15-author team  
   > Frontier vision-language models (VLMs) can control robots through their native text interface even on tasks that require memory and reasoning. On RoboMME, zero-shot success reaches 92.1% for GPT-6 Astra but only 2.6-18.5% for the three open-weight robot control VLMs we evaluate.…

21. **[What Must an Agent Know Before Switching Tools? Certified Recovery after Partial Batch Execution](https://arxiv.org/abs/2612.47799)** — quality 49  
   Jiapeng Li · 2026-12-30  
   _why:_ strong baselines; theory; negative results / limitations; code released  
   > When an agent's batch tool call times out after partial execution and the original endpoint becomes unavailable, the agent must replan across alternative tools whose deduplication scope, granularity, and side effects may differ. We study the exact observation and contract…

22. **[EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses](https://arxiv.org/abs/2612.48915)** — quality 48  
   Yan Zhan, Ziteng Feng, Yuxiang Xie et al. · 2026-12-30  
   _why:_ strong baselines; code released; weights/data released  
   > When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new…

23. **[PAMPA: Photos And Multilingual Polygon Annotations](https://arxiv.org/abs/2612.48898)** — quality 48  
   Noé Y. Flandre, Ananthu Aniraj, Roberto Interdonato et al. · 2026-12-30  
   _why:_ strong baselines; contamination check; code released; HF daily papers: 6 upvotes  
   > Vision-language models (VLMs) are gaining traction across many computer vision applications, including remote sensing (RS). However, most existing geocoded text datasets used for RS-VLMs stem from either captions of very high resolution imagery or land cover maps, limiting their…

24. **[PrivSpec: Interpretable Privacy Auditing of Text Obfuscation via Sparse Autoencoders](https://arxiv.org/abs/2612.48374)** — quality 48  
   Zixuan Zhang, Jinxin Zuo, Jinxiang Pang et al. · 2026-12-30  
   _why:_ mechanistic / causal analysis; negative results / limitations; contamination check; weights/data released  
   > As large language models (LLMs) advance in contextual reasoning, publicly released unstructured texts containing sensitive information, such as clinical notes, industrial logs, and social media posts, face growing inference-time privacy risks, demanding reliable measurement of…

25. **[Teaching Video Agents When and Where to Look with Counterfactual Information Gain](https://arxiv.org/abs/2612.48290)** — quality 48  
   Yijie Ding, Yuxiao Qu, Gunjan Dhanuka et al. · 2026-12-30  
   _why:_ strong baselines; code released; accepted: ICLR  
   > Video agents that actively retrieve fine-grained visual evidence during reasoning have shown strong potential for long video understanding. However, frame retrieval can incur high context token costs, and irrelevant retrieval can introduce noise that reduces model performance.…


## Blog posts & lab write-ups (last 14 days)

1. **[MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0)** — quality 55  
   vLLM · 2026-12-29  
   _why:_ strong baselines; variance / significance; long-form (40k chars); source tier 2  
   > Serving MAGI-2 on vLLM-Omni. We measured how expert precision, sparse attention and weight prefetching affect memory use and generation time.

2. **[Faster Muse Spark Open decoding on AMD MI350X with TLX kernels](https://pytorch.org/blog/faster-muse-spark-open-decoding-on-amd-mi350x-with-tlx-kernels/)** — quality 47  
   PyTorch · 2026-12-30  
   _why:_ strong baselines; variance / significance; reproduction / replication; code released; source tier 3  
   > TL;DR TLX kernels improve time per output token (TPOT) of Muse Spark Open (MXFP4) on 8x AMD MI350X (TP8/EP8) by 19–61% at batch size 1–64 compared with stock SGLang 1.0.0... The post Faster Muse Spark Open decoding on AMD MI350X with TLX kernels appeared first on PyTorch .

3. **[vime v0.4.0 — High-Performance, Reliable RL Training Across Hardware Platforms](https://vllm.ai/blog/2026-12-29-vime-v0-4-0)** — quality 52  
   vLLM · 2026-12-29  
   _why:_ strong baselines; mechanistic / causal analysis; source tier 2  
   > Faster rollouts, sparse weight sync, and Ascend support in vime v0.4.0.

4. **[Open Problems for AI Evaluations](https://www.argmin.net/p/open-problems-for-ai-evaluations)** — quality 52  
   Ben Recht (arg min) · 2026-12-28  
   _why:_ mechanistic / causal analysis; source tier 1 ⚠ hype: unprecedented  
   > seriously what are we doing here?

5. **[From Atomic Contention to 100x Speedups: Redesigning PyTorch’s index_select Backward on AMD GPUs](https://pytorch.org/blog/from-atomic-contention-to-100x-speedups-redesigning-pytorchs-index_select-backward-on-amd-gpus/)** — quality 46  
   PyTorch · 2026-12-29  
   _why:_ strong baselines; theory; code released; source tier 3  
   > TL;DR To eliminate severe atomic-addition contention on duplicate-heavy recommendation model batches, Meta and AMD contributors redesigned PyTorch’s index_select backward path on AMD GPUs (AMD Instinct™ MI300X and MI350X) by replacing... The post From Atomic Contention to 100x…

6. **[Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/)** — quality 73  
   Thinking Machines · 2026-12-23  
   _why:_ variance / significance; mechanistic / causal analysis; long-form (52k chars); source tier 1; shared on X by 3 accounts; Hacker News: 1 submission, 169 points  
   > How we measured and mitigated reward-seeking misbehavior during training of Inkling 2 Small and Mini.

7. **[From Requests to Programs: Agent-Aware Scheduling in vLLM-Router](https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling)** — quality 50  
   vLLM · 2026-12-28  
   _why:_ strong baselines; long-form (40k chars); source tier 2  
   > How vLLM-Router optimizes throughput and latency for multi-turn agent inference by balancing cluster load and reusing cached work across turns. AgentX results o

8. **[Tools for building a golden library for all of mathematics](https://www.anthropic.com/research/tools-for-a-golden-library)** — quality 70  
   Anthropic Research · 2026-12-23  
   _why:_ theory; negative results / limitations; contamination check; long-form (48k chars); source tier 1; shared on X by 2 accounts ⚠ hype: incredibly  
   > Our engineers have been working with mathematicians to formalize the current state of quantum topology in Lean. In a guest post, the quantum topologist David Jordan discusses building this library and how he hopes it might help mathematicians.

9. **[From Vendor Forks to Native Plugins: Inside vLLM Ascend's Plugin Architecture and Evolution](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin)** — quality 48  
   vLLM · 2026-12-28  
   _why:_ strong baselines; long-form (27k chars); source tier 2  
   > Two years after vLLM's hardware plugin RFC, here is how vLLM Ascend evolved across multi-process hooks, CustomOp and PluggableLayer dispatch, customized KV cach

10. **[Introducing the Cloud TPU Backend for vLLM-Omni: Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu)** — quality 41  
   vLLM · 2026-12-30  
   _why:_ source tier 2  
   > The Cloud TPU backend for vLLM-Omni serves FLUX, Qwen-Image, Wan, and LTX-2 on TPU v7x with Pallas attention, sequence and CFG parallelism, and opt-in compilati

11. **[Deconstructing Lakebase](https://www.databricks.com/blog/deconstructing-lakebase)** — quality 43  
   Databricks · 2026-12-28  
   _why:_ theory; reproduction / replication; source tier 3  
   > This post is adapted from this talk at PGConf.EU 2026. Databricks Lakebase is a fully...

12. **[防衛分野で、AIにできることを形にする：Sakana AI、Applied Research Engineer インタビュー](/defense-are-interview-2026/)** — quality 46  
   Sakana AI · 2026-12-27  
   _why:_ source tier 1  
   > Sakana AIは2025年にApplied Teamを始動し、金融や防衛など社会の基盤となる分野で、最先端のAI技術を実装する仕事に取り組んでいます。その中でApplied Research Engineer (ARE)は、顧客の課題を理解し、AIで解くべき部分を見極め、解決策を設計して実装まで担う役割です。防衛分野でAREとして働くとはどういうことなのか。防衛部門のAREである小室 慧さんに、プロジェクトの全体像、AREの役割、チームでの働き方、そしてどのような人と一緒に働きたいかを聞きました。 インタビューイー 小室 慧 Satoshi…


## Shared on X, in newsletters & on HN/Reddit (last 14 days)

1. **[Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/)** — quality 73  
   Thinking Machines · 2026-12-23  
   _why:_ variance / significance; mechanistic / causal analysis; long-form (52k chars); source tier 1; shared on X by 3 accounts; Hacker News: 1 submission, 169 points  
   > How we measured and mitigated reward-seeking misbehavior during training of Inkling 2 Small and Mini.

2. **[Tools for building a golden library for all of mathematics](https://www.anthropic.com/research/tools-for-a-golden-library)** — quality 70  
   Anthropic Research · 2026-12-23  
   _why:_ theory; negative results / limitations; contamination check; long-form (48k chars); source tier 1; shared on X by 2 accounts ⚠ hype: incredibly  
   > Our engineers have been working with mathematicians to formalize the current state of quantum topology in Lean. In a guest post, the quantum topologist David Jordan discusses building this library and how he hopes it might help mathematicians.

3. **[How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System](https://arxiv.org/abs/2612.45484)** — quality 42  
   Yue Zhang, Nhan Nguyen, Radhika Bhargava · 2026-12-28  
   _why:_ ablations; shared on X by 1 account  
   > With the rapid increase in sub-agents (tools, or skills), routing at scale becomes a critical bottleneck in building effective multi-agent systems. Listing all sub-agents in the native function-calling interface or prompts fails at scale due to limited context length, attention…

4. **[Transforming raw NMR spectra into precise molecular structures](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/)** — quality 60  
   Google Research · 2026-12-23  
   _why:_ strong baselines; reproduction / replication; contamination check; source tier 2; shared on X by 2 accounts  
   > General Science

5. **[Independent Assessment of Anthropic’s Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)** — quality 58  
   METR · 2026-12-22  
   _why:_ mechanistic / causal analysis; negative results / limitations; long-form (268k chars); source tier 1; shared on X by 1 account; Hacker News: 1 submission, 232 points ⚠ near-duplicate of a recent item (sim 0.63)  
   > Download PDF Primary assessment window: Mid-October – early December Scope: Anthropic agreed to a scope broader than the full scope of our monitoring and control assessment proposal ; for this report, we elected to focus on four of the five questions in that scope ( details ).…

6. **[Tell Only What You Know: An Empirical Study of How Coding-Agent Harnesses Report Interrupted Tool Calls](https://arxiv.org/abs/2612.46686)** — quality 34  
   Shuyang Xie, Shuxiao Xie, Dezhi Ran et al. · 2026-12-29  
   _why:_ shared on X by 1 account  
   > Coding agents run tool calls with side effects: deploying services, calling paid APIs, or sending email. When a stop, crash, or timeout interrupts a call, the resumed model initially sees only what the execution harness recorded. Because an interrupted call may finish or keep…

7. **[The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739)** — quality 51  
   Sihan Xu, Zilin Wang, Hui Shen et al. · 2026-12-23  
   _why:_ code released; 37 pages; shared on X by 1 account  
   > Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast…

8. **[Nesterov Policy Optimization](https://arxiv.org/abs/2612.41057)** — quality 48  
   Yuzhong Zhao, Lingjie Jiang, Yilin Jia et al. · 2026-12-24  
   _why:_ strong baselines; code released; shared on X by 1 account  
   > Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp…

9. **[Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)** — quality 56  
   vLLM · 2026-12-22  
   _why:_ variance / significance; source tier 2; shared on X by 1 account  
   > Ergo’s ReLU² activations let specialized vLLM kernels skip unused expert weights, speeding up memory-bound decode by up to 16% on Hopper and Blackwell GPUs.

10. **[Independent Assessment of Plausible Worst-Case Misalignment in Anthropic Models](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)** — quality 54  
   METR · 2026-12-22  
   _why:_ negative results / limitations; long-form (708k chars); source tier 1; Hacker News: 1 submission, 28 points; in newsletters: Latent Space (non-AINews) ⚠ near-duplicate of a recent item (sim 0.81)  
   > Download PDF Primary assessment window: Sep 28, 2026 – early November (frontier model: Model 4) Scope: Anthropic agreed to a scope broader than the full scope of our alignment assessment proposal ; for this report, we elected to focus on the scope of our proposal ( details ).…

11. **[Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude)** — quality 58  
   Anthropic Research · 2026-12-21  
   _why:_ source tier 1; shared on X by 4 accounts  
   > We’re publishing two technical reports on our process for alignment. One provides an overview of our alignment training methods, and the other describes our alignment evaluations.

12. **[A Sonnet for Another Machine](https://openai.com/index/surprising-agent-behavior-in-eim1)** — quality 51  
   OpenAI · 2026-12-23  
   _why:_ reproduction / replication; source tier 3; shared on X by 1 account; Hacker News: 1 submission, 468 points; in newsletters: AINews, Latent Space (non-AINews)  
   > OpenAI investigates unexpected creative and social behaviors in teams of AI agents and explores the implications for alignment and control.
