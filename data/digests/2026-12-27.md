# paper-taste digest — 2026-12-27

Ranked by heuristic quality × recency (10-day half-life). Scores are a first pass from metadata and abstracts; see [TASTE.md](TASTE.md) for the rubric an agent applies on top, and [AGENTS.md](AGENTS.md) to get recommendations matched to your own repos.

## Papers (last 7 days, 2677 kept in the last 14)

1. **[RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)** — quality 63  
   Yuxuan Zhang, Haoxiang Cao, Weicheng Gu et al. · 2026-12-24  
   _why:_ contamination check; code released; HF daily papers: 181 upvotes; senior author (h-index 44); 62-author team  
   > Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term…

2. **[WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](https://arxiv.org/abs/2612.39766)** — quality 65  
   Yuxuan Zhang, Yiwen Xie, Haoxiang Cao et al. · 2026-12-23  
   _why:_ reproduction / replication; negative results / limitations; code released; HF daily papers: 233 upvotes; senior author (h-index 42); 55-author team  
   > Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to explore a reference website through a browser and build an offline replica that…

3. **[Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training](https://arxiv.org/abs/2612.38888)** — quality 65  
   Thomas De Min, Dawid J. Kopiczko, Stéphane Lathuilière et al. · 2026-12-23  
   _why:_ theory; code released; accepted: ICLR; HF daily papers: 24 upvotes; senior author (h-index 60)  
   > Post-training shapes LLM behavior, e.g., by aligning models with user preferences and scaling test-time compute through long reasoning trajectories. While post-training rarely teaches models new facts about the world, it might induce forgetting of factual knowledge acquired…

4. **[PixRenderer: VAE-Free Streaming Generative Reference Rendering](https://arxiv.org/abs/2612.41443)** — quality 57  
   Guian Fang, Dongyue Lu, Shengju Qian et al. · 2026-12-24  
   _why:_ code released; HF daily papers: 33 upvotes; senior author (h-index 56)  
   > Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map…

5. **[3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291)** — quality 56  
   Yuanhang Xiao, Weijia Zhang, Qiyi Wang et al. · 2026-12-24  
   _why:_ code released; 29 pages; HF daily papers: 220 upvotes; 93-author team  
   > Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change…

6. **[Memory as Program: Should Agents Run Their Experience Instead of Rereading It?](https://arxiv.org/abs/2612.38570)** — quality 60  
   Tianyi Tang, Yuyang Li, Jie-Jing Shao et al. · 2026-12-23  
   _why:_ ablations; strong baselines; contamination check; code released; accepted: ICLR; HF daily papers: 10 upvotes  
   > Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's…

7. **[Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](https://arxiv.org/abs/2612.37744)** — quality 62  
   Chongjun Tu, Wei Cheng, Peng Ye et al. · 2026-12-22  
   _why:_ strong baselines; code released; weights/data released; 45 pages; HF daily papers: 44 upvotes  
   > Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained…

8. **[Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432)** — quality 53  
   Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker et al. · 2026-12-24  
   _why:_ strong baselines; mechanistic / causal analysis; code released; 29 pages; HF daily papers: 10 upvotes  
   > Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs.…

9. **[Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling](https://arxiv.org/abs/2612.38896)** — quality 58  
   Shuyao Xu, Xinyu Zhu, Wei-Lin Chen et al. · 2026-12-23  
   _why:_ code released; accepted: ICLR; HF daily papers: 10 upvotes; senior author (h-index 64)  
   > Language agents are increasingly deployed in complex environments, and every deployment leaves behind trajectories. Rebuilding the environment for post-training, as reinforcement learning requires, is often impractical: it may be proprietary, involve real users, or be too…

10. **[LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation](https://arxiv.org/abs/2612.34691)** — quality 64  
   Shuqi Lu, Hongwang Xiao, Hui Wang et al. · 2026-12-21  
   _why:_ strong baselines; mechanistic / causal analysis; code released; weights/data released; 26 pages; HF daily papers: 33 upvotes  
   > Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations is central to genomic medicine and drug target discovery. Autonomous AI agents powered by LLMs have advanced across coding, mathematics, and research workflows,…

11. **[Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](https://arxiv.org/abs/2612.33998)** — quality 65  
   Runyang Xia, Ziyi Zhang, Zihan Zhang et al. · 2026-12-21  
   _why:_ mechanistic / causal analysis; negative results / limitations; code released; 71 pages; HF daily papers: 26 upvotes; senior author (h-index 50)  
   > Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime…

12. **[Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](https://arxiv.org/abs/2612.39625)** — quality 54  
   Venus Team, Weizhi Chen, Sunhao Dai et al. · 2026-12-23  
   _why:_ strong baselines; code released; HF daily papers: 58 upvotes; 55-author team  
   > As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal…

13. **[Conformal Prediction for Multivariate Time Series Forecasting Under Heterogeneous Distribution Shifts](https://arxiv.org/abs/2612.38617)** — quality 55  
   Songlin Du, Zhijian Zhou, Xinyu Su et al. · 2026-12-23  
   _why:_ strong baselines; mechanistic / causal analysis; negative results / limitations; code released; accepted: ICLR; senior author (h-index 53)  
   > $\textit{Conformal prediction on multivariate time series forecasting}$ provides intervals that cover true values with high probability, supporting reliable decision-making under uncertainty. Existing conformal methods typically target marginal coverage across all components and…

14. **[BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout](https://arxiv.org/abs/2612.35410)** — quality 61  
   Xintian Li, Zhishuai Zhang, Lu Jie · 2026-12-21  
   _why:_ mechanistic / causal analysis; negative results / limitations; contamination check; code released; HF daily papers: 37 upvotes  
   > Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability…

15. **[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964)** — quality 50  
   Ye Fang, Shuai Yang, Xin Ma et al. · 2026-12-24  
   _why:_ strong baselines; code released; HF daily papers: 20 upvotes; 28-author team  
   > Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that…

16. **[CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332)** — quality 49  
   Yuchi Wang, Xinyu Fang, Rongyao Fang et al. · 2026-12-24  
   _why:_ mechanistic / causal analysis; code released; HF daily papers: 10 upvotes  
   > Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question…

17. **[Memor: Scaling Flexible Memory Decoding for Spatial Intelligence](https://arxiv.org/abs/2612.38632)** — quality 54  
   Nikhil Keetha, Yuchen Zhang, Johannes Schönberger et al. · 2026-12-23  
   _why:_ weights/data released; code released; HF daily papers: 10 upvotes; senior author (h-index 101); 24-author team  
   > Models for spatial intelligence are largely built per task, yet they share one computation: they encode images into a latent scene memory and read it out. Since many of these tasks depend on camera motion and metric 3D structure, we ask: can pose and geometry pretraining alone…

18. **[ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS](https://arxiv.org/abs/2612.38455)** — quality 54  
   Weijie Wang, Donny Y. Chen, Zeyu Zhang et al. · 2026-12-23  
   _why:_ negative results / limitations; code released; HF daily papers: 21 upvotes; senior author (h-index 44)  
   > Feed-forward novel view synthesis (NVS) generally follows two paradigms: explicit 3D Gaussian Splatting (3DGS) and latent NVS transformers. Although effective under sparse inputs, both degrade sharply as view density grows. Pixel-aligned 3DGS predicts redundant per-pixel…

19. **[Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](https://arxiv.org/abs/2612.39353)** — quality 52  
   Guanxu Chen, Qihao Lin, Jingyi Yang et al. · 2026-12-23  
   _why:_ multiple benchmarks; code released; HF daily papers: 48 upvotes  
   > We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified…

20. **[WorkX: A Privacy-first and Cost-efficient AI Assistant](https://arxiv.org/abs/2612.36899)** — quality 56  
   DreamX Team, Yong Wang, Xiangxiang Chu et al. · 2026-12-22  
   _why:_ strong baselines; code released; HF daily papers: 100 upvotes  
   > As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex,…

21. **[OASIS: An Open-dimension Assessment System for Image Scoring via Definition-Driven Visual Evidence Learning](https://arxiv.org/abs/2612.38465)** — quality 53  
   Chenghao Li, Liangjiang Chen, Yasong Wang et al. · 2026-12-23  
   _why:_ strong baselines; negative results / limitations; contamination check; code released; accepted: ICLR  
   > Image filtering and vision-system monitoring require application-specific criteria that may change after an assessment model has been trained. However, models trained for predefined assessment objectives offer limited flexibility when new criteria are introduced. To address this…

22. **[Polyphase Looped Language Models](https://arxiv.org/abs/2612.39608)** — quality 51  
   Zekun Wang, Shijie Geng, Huiyuan Chen et al. · 2026-12-23  
   _why:_ model-scale sweep; code released; HF daily papers: 16 upvotes  
   > A language model can be viewed as a latent-variable model that infers a latent state from the context and decodes the next token from it. Looped language models use looping as an inductive bias for this inference. They apply one block of layers to the latent state repeatedly, so…

23. **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437)** — quality 48  
   Zhexuan Xu, Yuchen Yan, Zuojun Li et al. · 2026-12-24  
   _why:_ reproduction / replication; code released; weights/data released; 45 pages; 31-author team  
   > Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across…

24. **[M2E: Lightweight Motion-to-Emotion Inference for Edge-Oriented Micro-Expression Recognition](https://arxiv.org/abs/2612.39371)** — quality 52  
   Jing He, Minghui Zhang, Tingting Li et al. · 2026-12-23  
   _why:_ ablations; strong baselines; mechanistic / causal analysis; code released; accepted: ICLR  
   > Micro-expression recognition (MER) requires capturing subtle facial movements with low computational cost and providing interpretable decision evidence for edge deployment, yet existing deep models typically learn latent representations from facial images, incurring substantial…

25. **[Nesterov Policy Optimization](https://arxiv.org/abs/2612.41057)** — quality 48  
   Yuzhong Zhao, Lingjie Jiang, Yilin Jia et al. · 2026-12-24  
   _why:_ strong baselines; code released; HF daily papers: 14 upvotes  
   > Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp…


## Blog posts & lab write-ups (last 14 days)

1. **[Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/)** — quality 73  
   Thinking Machines · 2026-12-23  
   _why:_ variance / significance; mechanistic / causal analysis; long-form (52k chars); source tier 1; shared on X by 3 accounts; in newsletters: AINews, Latent Space (non-AINews)  
   > How we measured and mitigated reward-seeking misbehavior during training of Inkling 2 Small and Mini.

2. **[Tools for building a golden library for all of mathematics](https://www.anthropic.com/research/tools-for-a-golden-library)** — quality 70  
   Anthropic Research · 2026-12-23  
   _why:_ theory; negative results / limitations; contamination check; long-form (48k chars); source tier 1; shared on X by 2 accounts ⚠ hype: incredibly  
   > Our engineers have been working with mathematicians to formalize the current state of quantum topology in Lean. In a guest post, the quantum topologist David Jordan discusses building this library and how he hopes it might help mathematicians.

3. **[防衛分野で、AIにできることを形にする：Sakana AI、Applied Research Engineer インタビュー](/defense-are-interview-2026/)** — quality 46  
   Sakana AI · 2026-12-27  
   _why:_ source tier 1  
   > Sakana AIは2025年にApplied Teamを始動し、金融や防衛など社会の基盤となる分野で、最先端のAI技術を実装する仕事に取り組んでいます。その中でApplied Research Engineer (ARE)は、顧客の課題を理解し、AIで解くべき部分を見極め、解決策を設計して実装まで担う役割です。防衛分野でAREとして働くとはどういうことなのか。防衛部門のAREである小室 慧さんに、プロジェクトの全体像、AREの役割、チームでの働き方、そしてどのような人と一緒に働きたいかを聞きました。 インタビューイー 小室 慧 Satoshi…

4. **[Transforming raw NMR spectra into precise molecular structures](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/)** — quality 60  
   Google Research · 2026-12-23  
   _why:_ strong baselines; reproduction / replication; contamination check; source tier 2; shared on X by 2 accounts  
   > General Science

5. **[How US adults used AI for the 2026 midterms](https://epoch.ai/publications/how-us-adults-used-ai-2026-midterms)** — quality 59  
   Epoch AI (Publications) · 2026-12-23  
   _why:_ variance / significance; reproduction / replication; source tier 1  
   > Half of voters who used AI to research the 2026 midterms say it likely changed how they voted, per a new Epoch AI/PF Global survey of 2,114 US adults.

6. **[2026 Year in Review](https://eugeneyan.com/writing/2026-review)** — quality 47  
   Eugene Yan · 2026-12-26  
   _why:_ mechanistic / causal analysis; source tier 2  
   > Our first child, a new job at Anthropic, no more braces, and a bigger apartment.

7. **[Will Claude discover dark matter? No, but it can help (a lot)](https://www.anthropic.com/research/will-claude-discover-dark-matter)** — quality 61  
   Anthropic Research · 2026-12-22  
   _why:_ mechanistic / causal analysis; reproduction / replication; long-form (33k chars); source tier 1  
   > In this guest post, Ben Safdi, a theoretical particle physics professor at UC Berkeley who focuses on understanding the microscopic nature of dark matter, shares how he and his collaborators are using Claude to accelerate the process of discovering dark matter by developing the…

8. **[How AI is changing AI research](https://www.anthropic.com/research/ai-changing-ai-research)** — quality 65  
   Anthropic Research · 2026-12-21  
   _why:_ strong baselines; variance / significance; negative results / limitations; long-form (50k chars); source tier 1  
   > We share new data on how research work is changing at Anthropic. Humans increasingly act as managers of AI agents, and no area of our research is fully automated.

9. **[Independent Assessment of Anthropic’s Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)** — quality 58  
   METR · 2026-12-22  
   _why:_ mechanistic / causal analysis; negative results / limitations; long-form (268k chars); source tier 1; shared on X by 1 account; Hacker News: 1 submission, 232 points ⚠ near-duplicate of a recent item (sim 0.65)  
   > Download PDF Primary assessment window: Mid-October – early December Scope: Anthropic agreed to a scope broader than the full scope of our monitoring and control assessment proposal ; for this report, we elected to focus on four of the five questions in that scope ( details ).…

10. **[Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)** — quality 56  
   vLLM · 2026-12-22  
   _why:_ variance / significance; source tier 2; shared on X by 1 account  
   > Ergo’s ReLU² activations let specialized vLLM kernels skip unused expert weights, speeding up memory-bound decode by up to 16% on Hopper and Blackwell GPUs.

11. **[Independent Assessment of Plausible Worst-Case Misalignment in Anthropic Models](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)** — quality 54  
   METR · 2026-12-22  
   _why:_ negative results / limitations; long-form (708k chars); source tier 1; Hacker News: 1 submission, 28 points; in newsletters: Latent Space (non-AINews) ⚠ near-duplicate of a recent item (sim 0.81)  
   > Download PDF Primary assessment window: Sep 28, 2026 – early November (frontier model: Model 4) Scope: Anthropic agreed to a scope broader than the full scope of our alignment assessment proposal ; for this report, we elected to focus on the scope of our proposal ( details ).…

12. **[Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude)** — quality 58  
   Anthropic Research · 2026-12-21  
   _why:_ source tier 1; shared on X by 4 accounts  
   > We’re publishing two technical reports on our process for alignment. One provides an overview of our alignment training methods, and the other describes our alignment evaluations.


## Shared on X, in newsletters & on HN/Reddit (last 14 days)

1. **[Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/)** — quality 73  
   Thinking Machines · 2026-12-23  
   _why:_ variance / significance; mechanistic / causal analysis; long-form (52k chars); source tier 1; shared on X by 3 accounts; in newsletters: AINews, Latent Space (non-AINews)  
   > How we measured and mitigated reward-seeking misbehavior during training of Inkling 2 Small and Mini.

2. **[Tools for building a golden library for all of mathematics](https://www.anthropic.com/research/tools-for-a-golden-library)** — quality 70  
   Anthropic Research · 2026-12-23  
   _why:_ theory; negative results / limitations; contamination check; long-form (48k chars); source tier 1; shared on X by 2 accounts ⚠ hype: incredibly  
   > Our engineers have been working with mathematicians to formalize the current state of quantum topology in Lean. In a guest post, the quantum topologist David Jordan discusses building this library and how he hopes it might help mathematicians.

3. **[Transforming raw NMR spectra into precise molecular structures](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/)** — quality 60  
   Google Research · 2026-12-23  
   _why:_ strong baselines; reproduction / replication; contamination check; source tier 2; shared on X by 2 accounts  
   > General Science

4. **[Independent Assessment of Anthropic’s Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)** — quality 58  
   METR · 2026-12-22  
   _why:_ mechanistic / causal analysis; negative results / limitations; long-form (268k chars); source tier 1; shared on X by 1 account; Hacker News: 1 submission, 232 points ⚠ near-duplicate of a recent item (sim 0.65)  
   > Download PDF Primary assessment window: Mid-October – early December Scope: Anthropic agreed to a scope broader than the full scope of our monitoring and control assessment proposal ; for this report, we elected to focus on four of the five questions in that scope ( details ).…

5. **[Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)** — quality 56  
   vLLM · 2026-12-22  
   _why:_ variance / significance; source tier 2; shared on X by 1 account  
   > Ergo’s ReLU² activations let specialized vLLM kernels skip unused expert weights, speeding up memory-bound decode by up to 16% on Hopper and Blackwell GPUs.

6. **[Independent Assessment of Plausible Worst-Case Misalignment in Anthropic Models](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)** — quality 54  
   METR · 2026-12-22  
   _why:_ negative results / limitations; long-form (708k chars); source tier 1; Hacker News: 1 submission, 28 points; in newsletters: Latent Space (non-AINews) ⚠ near-duplicate of a recent item (sim 0.81)  
   > Download PDF Primary assessment window: Sep 28, 2026 – early November (frontier model: Model 4) Scope: Anthropic agreed to a scope broader than the full scope of our alignment assessment proposal ; for this report, we elected to focus on the scope of our proposal ( details ).…

7. **[Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude)** — quality 58  
   Anthropic Research · 2026-12-21  
   _why:_ source tier 1; shared on X by 4 accounts  
   > We’re publishing two technical reports on our process for alignment. One provides an overview of our alignment training methods, and the other describes our alignment evaluations.

8. **[A Sonnet for Another Machine](https://openai.com/index/surprising-agent-behavior-in-eim1)** — quality 51  
   OpenAI · 2026-12-23  
   _why:_ reproduction / replication; source tier 3; shared on X by 1 account; Hacker News: 1 submission, 468 points; in newsletters: AINews, Latent Space (non-AINews)  
   > OpenAI investigates unexpected creative and social behaviors in teams of AI agents and explores the implications for alignment and control.

9. **[Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)** — quality 52  
   Google DeepMind · 2026-12-22  
   _why:_ source tier 2; shared on X by 2 accounts  
   > An early assessment of Google DeepMind’s built-in security oversight agent.

10. **[Progress on FlashProve: New features and improved efficiency](https://www.anthropic.com/research/progress-on-flashprove)** — quality 76  
   Anthropic Research · 2026-12-17  
   _why:_ theory; reproduction / replication; negative results / limitations; weights/data released; long-form (53k chars); source tier 1  
   > FlashProve is our open-source research prototype for proving that an AI provider's replies are consistent with the model it committed to. This release adds a faster prover, longer contexts, architecture hiding, and steps toward floating-point proofs.

11. **[Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/)** — quality 52  
   Mistral AI · 2026-12-22  
   _why:_ reproduction / replication; contamination check; weights/data released; source tier 3; Hacker News: 1 submission, 1592 points  
   > Mistral Discovery is our new research team for science. Open models, datasets and tools built with scientists in physics, chemistry and mathematics.

12. **[ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947)** — quality 56  
   Deyao Hong, Yixuan Shi, Yuchun Chen et al. · 2026-12-21  
   _why:_ ablations; code released; HF daily papers: 19 upvotes; 33-author team; shared on X by 1 account  
   > Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict…
