# paper-taste digest — 2026-12-04

Ranked by heuristic quality × recency (10-day half-life). Scores are a first pass from metadata and abstracts; see [TASTE.md](TASTE.md) for the rubric an agent applies on top, and [AGENTS.md](AGENTS.md) to get recommendations matched to your own repos.

## Papers (last 7 days, 2928 kept in the last 14)

1. **[WBench-Long: Benchmarking Interactive World Models from Minute to Hour](https://arxiv.org/abs/2612.05396)** — quality 63  
   Kaining Ying, Hengrui Hu, Siyu Ren et al. · 2026-12-03  
   _why:_ multiple benchmarks; variance / significance; code released; weights/data released; 50 pages; HF daily papers: 11 upvotes  
   > Interactive world models must follow navigation commands and preserve spatial memory over long interactions. Existing benchmarks rarely evaluate interactions beyond several minutes. We introduce WBench-Long, a benchmark of 840 first-person navigation sessions across 120…

2. **[Recurloop Transformer: Superposition Across Depth and Tokens](https://arxiv.org/abs/2612.03907)** — quality 65  
   Wenjun Feng, Yifei Shen, Hao Liu et al. · 2026-12-02  
   _why:_ ablations; strong baselines; mechanistic / causal analysis; weights/data released; code released; HF daily papers: 17 upvotes  
   > Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at fixed parameter count, in both finite-data and fresh-data regimes. A natural route is superposition, reusing shared weights for multiple…

3. **[EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback](https://arxiv.org/abs/2612.02431)** — quality 67  
   Muzhao Tian, Anzhe Cheng, Zezi Zeng et al. · 2026-12-01  
   _why:_ strong baselines; multiple benchmarks; human evaluation; contamination check; code released; HF daily papers: 70 upvotes  
   > Evaluating open-ended outputs requires task-dependent judgments across multiple aspects of quality that must be balanced in context. Existing proxy metrics and model-based evaluators do not consistently align with human preferences. Although humans can often identify the better…

4. **[Variable-size Discovery and Representation of Atomic Propositions](https://arxiv.org/abs/2612.04123)** — quality 58  
   Francesco Ortame, Roberto Navigli · 2026-12-02  
   _why:_ ablations; mechanistic / causal analysis; code released; weights/data released; accepted: EMNLP  
   > Sentence embeddings represent meaning as a single fixed-size vector, regardless of the complexity of the input sentence. This design compresses all propositional structure into a single point, losing part of the internal structure of the sentence in the process. To address this,…

5. **[CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users](https://arxiv.org/abs/2612.04785)** — quality 56  
   Hyeongjun Yun, Taesan Kim, Dongjoon Hong et al. · 2026-12-03  
   _why:_ strong baselines; variance / significance; code released; weights/data released; accepted: NeurIPS  
   > Cross-Domain Recommendation is essential for enabling cross-sell in multi-service platforms; however, limited user overlap and strict cross-service data-sharing constraints often result in little to no ground-truth supervision for cross-domain learning. To bridge this gap, we…

6. **[Rover: Interaction-Preserving Video Reshooting](https://arxiv.org/abs/2612.04354)** — quality 56  
   Chaoyue Song, Tianshi Cao, Kangxue Yin et al. · 2026-12-02  
   _why:_ ablations; human evaluation; contamination check; code released; HF daily papers: 12 upvotes  
   > Extending video reshooting from general scenes to object interactions requires preserving contact, motion, and object state across viewpoints. However, existing synchronized multi-view datasets offer limited coverage of interaction dynamics under diverse camera trajectories. We…

7. **[Rethinking Active Perception with Passive VLMs](https://arxiv.org/abs/2612.03306)** — quality 57  
   Sangoh Lee, Sangwoo Mo, Wook-Shin Han · 2026-12-02  
   _why:_ strong baselines; multiple benchmarks; contamination check; code released; HF daily papers: 15 upvotes  
   > Vision-language models (VLMs) excel at interpreting what they see, but the evidence a question needs is often out of view, e.g., inside a closed container or behind an occluding object. Active perception acquires such missing evidence, yet choosing an informative action requires…

8. **[DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](https://arxiv.org/abs/2612.03900)** — quality 56  
   Zhenglin Cheng, Peng Sun, Jun Xie et al. · 2026-12-02  
   _why:_ strong baselines; code released; HF daily papers: 63 upvotes  
   > Reinforcement learning (RL) directly on few-step generators reduces rollout cost and avoids the reward degradation incurred when multi-step RL is followed by distillation. However, existing few-step RL methods still rely on pretrained teachers, composite training objectives,…

9. **[Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies](https://arxiv.org/abs/2612.05317)** — quality 52  
   Jianheng Hu, Yunpeng Zhang, Dongfang Xu et al. · 2026-12-03  
   _why:_ mechanistic / causal analysis; negative results / limitations; code released; accepted: AAAI; 29 pages  
   > Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing…

10. **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428)** — quality 59  
   Xinye Li, Liuzhou Zhang, Te Sun et al. · 2026-12-01  
   _why:_ code released; 82 pages; HF daily papers: 128 upvotes; 42-author team  
   > Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one generator. Recent systems are separating them again: what a video contains and how it unfolds are increasingly specified upstream -- through…

11. **[When Does Preference Optimization Transfer to Reasoning? A Preference-Signal Ablation on Llama-3.2-3B-Instruct](https://arxiv.org/abs/2612.03912)** — quality 55  
   Abbas Sani · 2026-12-02  
   _why:_ ablations; strong baselines; variance / significance; code released; weights/data released  
   > Direct Preference Optimization (DPO) is a default post-training recipe, but its effect on mathematical reasoning is unclear, and reports of an "alignment tax" rarely separate the optimization method from the preference data. We run a controlled ablation on Llama-3.2-3B-Instruct…

12. **[EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments](https://arxiv.org/abs/2612.04362)** — quality 53  
   Chengyang Li, Bai Xu, Chi Su et al. · 2026-12-02  
   _why:_ code released; HF daily papers: 211 upvotes; 55-author team  
   > Existing benchmarks for physical AI remain concentrated on a narrow range of robotic platforms and activities, limiting their ability to assess unfamiliar embodiment use in unexpected conditions. We introduce EmbodiVerse, the first large-scale benchmark focused on open-world…

13. **[OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights](https://arxiv.org/abs/2612.02432)** — quality 56  
   Yanqing Liu, Letian Zhang, Huaxiu Yao et al. · 2026-12-01  
   _why:_ ablations; weights/data released; code released; HF daily papers: 13 upvotes  
   > Industry labs offer leading multimodal embedding models only via proprietary APIs (e.g., Google, Amazon, ByteDance) or open weights (e.g., Alibaba, Tencent, NVIDIA), without releasing their full post-training data, recipes, and code. We present OpenEmbed, a family of 0.8B-9B…

14. **[HyperTree: Scalable Unsupervised Hierarchy Discovery in Hyperbolic Space](https://arxiv.org/abs/2612.02190)** — quality 56  
   Thomas Lang, Kevin Sidak, Anna Beer et al. · 2026-12-01  
   _why:_ strong baselines; negative results / limitations; code released; weights/data released; accepted: NeurIPS  
   > Real-world image datasets are deeply hierarchical, yet unsupervised hierarchical representation learning remains underdeveloped. Hyperbolic space is geometrically ideal for embedding trees with low distortion due to its exponential volume growth, but existing unsupervised…

15. **[DoomShift: How Much Adaptation Do World Models Need Under Domain Shift?](https://arxiv.org/abs/2612.04225)** — quality 52  
   Rohan Nagabhirava, Keerthana Chirumamilla, Changliu Liu · 2026-12-02  
   _why:_ reproduction / replication; negative results / limitations; contamination check; code released; accepted: CoRL  
   > World models have become capable simulators, but they are evaluated almost exclusively on held-out rollouts from the domain they were trained on. A small domain shift, such as a new map of the same game, lighting, textures or enemies, can make their outputs drift even when the…

16. **[Search Pathology Diagnosis for Automated Discovery](https://arxiv.org/abs/2612.05687)** — quality 50  
   Alistair Cheong Liang Chuen, Zerui Chen, Soham Raychaudhuri et al. · 2026-12-03  
   _why:_ strong baselines; code released; weights/data released; accepted: NeurIPS  
   > Automated Discovery Systems (ADSes) search for solution artifacts that optimize a task-specific metric. They are usually compared on the score of their best artifact, which reveals little about pathologies in the search. Reading the search trace can motivate targeted fixes and…

17. **[VeriScope: Measuring Verification-Ready Verilog Artifacts](https://arxiv.org/abs/2612.01356)** — quality 58  
   Wei Zhang, Jian Yang, Jiajun Wu et al. · 2026-12-01  
   _why:_ strong baselines; mechanistic / causal analysis; code released; weights/data released; accepted: NeurIPS; 29 pages  
   > Large language models (LLMs) are increasingly used in hardware-oriented coding workflows, yet open resources for evaluating first-pass RTL beyond execution remain limited. We present VeriScope, an open benchmark and evaluation suite of 568 problems spanning basic combinational…

18. **[SniffQA: Smelling and Reasoning about Hidden Sources in Odor Mixtures](https://arxiv.org/abs/2612.02438)** — quality 56  
   Like Liu, Shriram Damodaran, Soumyaratna Debnath et al. · 2026-12-01  
   _why:_ strong baselines; multiple benchmarks; contamination check; code released; HF daily papers: 8 upvotes  
   > Smell often reveals what sight misses, such as fruit sealed in a bag, and electronic noses (e-noses) now let machines record odors. However, olfactory reasoning lacks benchmarks: existing olfaction datasets focus on odor classification or retrieval, and multimodal benchmarks…

19. **[Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding](https://arxiv.org/abs/2612.04349)** — quality 52  
   Woojeong Jin, Ho-Deok Jang, Inwoong Lee et al. · 2026-12-02  
   _why:_ controlled experiments; code released; HF daily papers: 63 upvotes ⚠ survey/position piece  
   > Understanding motion and evolving spatial relationships in 3D remains challenging for multimodal large language models (MLLMs). 3D trajectories provide explicit motion evidence for such 4D understanding, but from whose motion and which perspective should MLLMs see? Our…

20. **[EZCAM: Data, Benchmark, and Policy for Embodied Photography](https://arxiv.org/abs/2611.40699)** — quality 61  
   Guanzhou Lan, Xukun Qin, Pingrui Zhang et al. · 2026-11-30  
   _why:_ strong baselines; human evaluation; code released; 40 pages; HF daily papers: 33 upvotes  
   > Photography represents one of the largest consumer markets worldwide. However, capturing compelling photographs has long relied on human judgment to actively adjust 3D viewpoints and framing, giving rise to professional photographers. We introduce Embodied Photography, which…

21. **[Dynamic Subsidy Allocation with Budget-Feasible Stochastic Policies and Reliable Reinforcement Learning](https://arxiv.org/abs/2612.03654)** — quality 53  
   Qianglin Wen, Xiangkun Wu, Ting Li et al. · 2026-12-02  
   _why:_ strong baselines; mechanistic / causal analysis; reproduction / replication; code released; accepted: KDD  
   > Online marketplaces increasingly rely on subsidy allocation as a key mechanism to regulate marketplace dynamics, stimulate participation, and improve service efficiency. In ride-hailing platforms, allocating a shared subsidy budget across heterogeneous cities and time periods…

22. **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)** — quality 55  
   Zezi Zeng, Yuke Zhao, Muzhao Tian et al. · 2026-12-01  
   _why:_ code released; 31 pages; HF daily papers: 167 upvotes; shared on X by 1 account  
   > The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to…

23. **[WAMderer: Spatially Grounded World-Action Model for Coherent Traversals](https://arxiv.org/abs/2612.04359)** — quality 52  
   Siyoon Jin, Dahyun Chung, Deokhwa Kim et al. · 2026-12-02  
   _why:_ code released; weights/data released; HF daily papers: 41 upvotes  
   > Imagining traversals from sparse egocentric observations and a goal image requires predicting where to move and what to see. Yet joint generation can produce camera trajectories that disagree with viewpoint changes in the video. We introduce WAMderer, a spatially grounded…

24. **[USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://arxiv.org/abs/2612.03411)** — quality 53  
   Chuanrui Zhang, Duomin Wang, Zaijia Yang et al. · 2026-12-02  
   _why:_ negative results / limitations; code released; HF daily papers: 30 upvotes  
   > Simulation-ready everyday objects are essential for robot learning in simulation, where policies must handle objects that combine physically different parts. Existing generators cannot give every part of an object its own physical model. Even with the right physical models, an…

25. **[InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research](https://arxiv.org/abs/2611.40962)** — quality 60  
   Hanzuo Liu, Kaicheng Yang, Junfeng Tian et al. · 2026-11-30  
   _why:_ strong baselines; mechanistic / causal analysis; code released; weights/data released; 35 pages; HF daily papers: 15 upvotes  
   > Research ideation is a pivotal first step toward autonomous scientific discovery. Human researchers often identify important problems in accumulated literature knowledge and connect insights within or across fields to propose new explanations or mechanisms for solving problems.…


## Blog posts & lab write-ups (last 14 days)

1. **[Wellbeing and AI use: a study of 2,000 Claude users](https://www.anthropic.com/research/wellbeing-ai-use)** — quality 71  
   Anthropic Research · 2026-12-02  
   _why:_ variance / significance; negative results / limitations; long-form (36k chars); source tier 1; shared on X by 1 account  
   > We studied how about 2,000 Claude users’ wellbeing relates to their AI use. How they approached AI tended to be more closely linked to wellbeing than how much they used Claude.

2. **[Interpretability team priorities update](https://transformer-circuits.pub/2026/priorities-update/index.html)** — quality 58  
   Transformer Circuits · 2026-12-04  
   _why:_ mechanistic / causal analysis; negative results / limitations; source tier 1  
   > We describe our team's current research directions, which are now geared toward present-day safety applications. We're focusing on monitoring unverbalized misalignment and root-causing unwanted behaviors, alongside basic science of model cognition and generalization.

3. **[Introducing MedGemma 2: Our most capable open model for health AI developers](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)** — quality 53  
   Google Research · 2026-12-03  
   _why:_ strong baselines; negative results / limitations; weights/data released; source tier 2  
   > Generative AI

4. **[Delete the Paper, Beat the Authors: Introducing FrontierCS 2](http://bair.berkeley.edu/blog/2026/12/02/fcs2/)** — quality 58  
   BAIR · 2026-12-02  
   _why:_ strong baselines; variance / significance; theory; mechanistic / causal analysis; contamination check; code released  
   > We took 48 published CS papers, deleted each one's key contribution from its own repository, and asked frontier agents to write it back better than the authors did. The best agent pulls it off on 28 of them. The top three are within a point of each other. Paper · Leaderboard ·…

5. **[Measuring AI Uplift on a Fixed Research Task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/)** — quality 66  
   METR · 2026-11-30  
   _why:_ strong baselines; variance / significance; controlled experiments; negative results / limitations; long-form (27k chars); source tier 1  
   > Summary We piloted a method for measuring researcher uplift by randomly assigning participants to different AI models while they all work on the same fixed task. In this pilot, participants used either Fable 5 or Opus 4.6 and had eight hours of active human time to optimize the…

6. **[Introducing Mistral Crash Dynamics.](https://mistral.ai/news/mistral-crash-dynamics/)** — quality 52  
   Mistral AI · 2026-12-03  
   _why:_ strong baselines; model-scale sweep; variance / significance; contamination check; source tier 3; Hacker News: 1 submission, 152 points  
   > Mistral Crash Dynamics, aka Crashtral, predicts full-vehicle crash trajectories in seconds with millimeter-scale accuracy.

7. **[A cat-belling problem for FDT](https://www.lesswrong.com/posts/drteSvhc4fX3Tu9y7/a-cat-belling-problem-for-fdt)** — quality 54  
   LessWrong (curated) · 2026-12-02  
   _why:_ theory; mechanistic / causal analysis; negative results / limitations; source tier 2  
   > [AI disclosure: I used Opus 5.5 for light edits after my first draft] Functional decision theory (Yudkowsky and Soares 2017) proposes choosing actions as follows (equation 4 in the paper): Here is the agent's probability distribution, is a graph saying how changing a logical…

8. **[How AI systems are becoming harder to monitor](https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor)** — quality 57  
   UK AI Security Institute · 2026-12-02  
   _why:_ mechanistic / causal analysis; negative results / limitations; source tier 1  
   > How AI systems are becoming harder to monitor | AISI Work Read the Frontier AI Trends Report Please enable javascript for this website. A A About Research Grants Blog Contact Careers Home About Research Grants Blog Careers Blog Model Transparency How AI systems are becoming…

9. **[Safety Nudges: Supporting User Judgment in the Age of AI Chatbots](https://blog.ml.cmu.edu/2026/12/02/safety-nudges-supporting-user-judgment-in-the-age-of-ai-chatbots/)** — quality 53  
   CMU ML Blog · 2026-12-02  
   _why:_ mechanistic / causal analysis; negative results / limitations; code released; source tier 2  
   > What if your browser could automatically flag a potentially misleading or overly agreeable chatbot response as you read it? We built Safety Nudges, a browser extension that draws attention to potential safety risks during everyday chatbot conversations. In a two-week field study…

10. **[Toward a science of RL dynamics](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics)** — quality 48  
   AI Alignment Forum · 2026-12-03  
   _why:_ strong baselines; model-scale sweep; controlled experiments; source tier 2 ⚠ hype: agi  
   > TL;DR . In this blog post, we argue for a science of RL dynamics as a crucial pillar in AI safety [1] to enable principled mitigations that remain robust for future RL training. [2] This is the first post in a series of two. In our second post ( arXiv ), we describe a specific…

11. **[Looking back on the 2026 midterms](https://www.anthropic.com/research/2026-midterms)** — quality 51  
   Anthropic Research · 2026-12-03  
   _why:_ source tier 1  
   > We look at how people used Claude during the 2026 US midterms. On Election Day, about 10% of US Claude.ai conversations touched on politics, and most election conversations involved users seeking information.

12. **[HyperTransport: Amortized Conditioning of T2I Generative Models](https://machinelearning.apple.com/research/hypertransport-amortized-conditioning)** — quality 50  
   Apple Machine Learning Research · 2026-12-03  
   _why:_ strong baselines; mechanistic / causal analysis; negative results / limitations; contamination check; source tier 2  
   > As foundation models grow in capability, the ability to efficiently and reliably control their behavior becomes critical. Fine-tuning these models can be costly, and while prompting can be practical for controllability, it offers no continuous, interpretable control over the…


## Shared on X, in newsletters & on HN/Reddit (last 14 days)

1. **[Wellbeing and AI use: a study of 2,000 Claude users](https://www.anthropic.com/research/wellbeing-ai-use)** — quality 71  
   Anthropic Research · 2026-12-02  
   _why:_ variance / significance; negative results / limitations; long-form (36k chars); source tier 1; shared on X by 1 account  
   > We studied how about 2,000 Claude users’ wellbeing relates to their AI use. How they approached AI tended to be more closely linked to wellbeing than how much they used Claude.

2. **[Introducing Mistral Crash Dynamics.](https://mistral.ai/news/mistral-crash-dynamics/)** — quality 52  
   Mistral AI · 2026-12-03  
   _why:_ strong baselines; model-scale sweep; variance / significance; contamination check; source tier 3; Hacker News: 1 submission, 152 points  
   > Mistral Crash Dynamics, aka Crashtral, predicts full-vehicle crash trajectories in seconds with millimeter-scale accuracy.

3. **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)** — quality 55  
   Zezi Zeng, Yuke Zhao, Muzhao Tian et al. · 2026-12-01  
   _why:_ code released; 31 pages; HF daily papers: 167 upvotes; shared on X by 1 account  
   > The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to…

4. **[Introducing Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo)** — quality 54  
   aboutamazon.com · 2026-12-01  
   _why:_ strong baselines; contamination check; long-form (26k chars); source tier 3; shared on X by 2 accounts; in newsletters: AINews, The Rundown AI  
   > A fast, cost-effective frontier open-weights model for software engineering and agentic workflows.

5. **[Suffix Decoding on the GPU: Draft-Model-Free Speculation in vLLM's Model Runner V2](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2)** — quality 55  
   vLLM · 2026-11-30  
   _why:_ theory; source tier 2; shared on X by 1 account  
   > vLLM v0.34.0 runs suffix decoding on the GPU in Model Runner V2: a hash-indexed corpus of past responses, frequency voting, no host sync and adaptive verificati

6. **[Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)** — quality 74  
   Anthropic Research · 2026-11-25  
   _why:_ theory; reproduction / replication; negative results / limitations; long-form (26k chars); source tier 1; shared on X by 2 accounts  
   > How we used the existing Messages API to verify the new one, with teams of Claude agents tracking down and fixing differences between the Python and Rust versions.

7. **[Introducing Mistral Multimodal Embed](https://mistral.ai/news/mistral-multimodal-embed/)** — quality 46  
   Mistral AI · 2026-11-30  
   _why:_ strong baselines; source tier 3; shared on X by 1 account  
   > Clipstral is Mistral's 1.2B open-weight multimodal embedding model unifying images, videos and multilingual text, with fast, flexible deployment.

8. **[PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090](https://arxiv.org/abs/2611.37942)** — quality 52  
   Stephen Chung, Wenyu Du · 2026-11-27  
   _why:_ weights/data released; code released; HF daily papers: 6 upvotes; shared on X by 1 account  
   > It is now common to post-train large language models with reinforcement learning with verifiable rewards (RLVR), but its heavy memory use, and hence high cost, is an important bottleneck for RLVR research and a major expense in training frontier models. We introduce PocketRL, a…

9. **[People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future)** — quality 43  
   OpenAI · 2026-11-30  
   _why:_ source tier 3; shared on X by 4 accounts; Hacker News: 1 submission, 311 points; in newsletters: Don't Worry About the Vase (Zvi), The Rundown AI  
   > OpenAI proposes a starting point for shared AI safety standards to help ensure people remain in control as AI becomes more capable.

10. **[Anthropic & OpenAI should release their secret internal models](https://www.dwarkesh.com/p/no-internal-external-gap)** — quality 35  
   Dwarkesh Patel · 2026-12-02  
   _why:_ source tier 3; Hacker News: 1 submission, 859 points ⚠ hype: agi, incredibly  
   > Mr. Amodei, if you seek transparency, if you seek pacing for Anthropic and OpenAI, if you seek alignment, come here to this gate. Mr. Amodei, open this gate! Mr. Amodei, tear down this wall!

11. **[Plato’s Key](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)** — quality 60  
   Hazy Research · 2026-11-25  
   _why:_ model-scale sweep; negative results / limitations; source tier 2; shared on X by 1 account  
   > A rotation and one global scale, fit in closed form, let one LLM use another’s representations. We test the Platonic Representation Hypothesis on factual recall across 12 LLMs.

12. **[Interpreting a recent acceleration in pretraining loss](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/)** — quality 62  
   METR · 2026-11-24  
   _why:_ model-scale sweep; contamination check; source tier 1; in newsletters: Don't Worry About the Vase (Zvi)  
   > OpenAI recently published the base-model log-perplexity of 13 models it has trained since GPT-3.5, measured on a fixed held-out dataset sourced from its own codebase. It shows an acceleration in pretraining loss: since early 2026, loss on this dataset has been falling several…
