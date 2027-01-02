# 🧠 大模型技术报告

大模型与后训练方向的论文分析，共 **48 个话题**。每个话题为自包含文件夹（`.md` 源文件 + 精排 `.html` + `diagrams/`），按方向分为四组。

---

## 架构基础

### [Transformer × 位置编码](https://ckirchhoff2021.github.io/knowledge-base/models/transformer-pe/report.html)

系统拆解 Transformer 的注意力、FFN 与编解码器，重点回答「位置编码为什么不可或缺」，并对比正弦编码、RoPE、ALiBi 与 PI/NTK/YaRN/LongRoPE 等长上下文扩展方案。

📅 2026-09-30 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](transformer-pe/report.md)

### [线性注意力与混合架构](https://ckirchhoff2021.github.io/knowledge-base/models/linear-attention/report.html)

用「线性注意力 = 可并行训练的线性 RNN」统一视角，梳理 Linear Transformer → RetNet → Mamba 的演进、门控更新规则，以及 Kimi Linear、MiniMax Lightning、Jamba 等旗舰横评。

📅 2026-10-15 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](linear-attention/report.md)

### [稀疏注意力 Sparse Attention](https://ckirchhoff2021.github.io/knowledge-base/models/sparse-attention/report.html)

当「每个 token 看全部」不再成立：算力 O(L²·d) 与显存 O(L·d) 两笔账、Prefill/Decode 两阶段，以及固定模式（Sparse Transformer/Reformer/Longformer/BigBird）→ 免训练动态（H₂O/Quest/SnapKV/MInference）→ 原生可训练（NSA/MoBA/MSA/DSA/CSA2）三代谱系；深度拆解 NSA 三分支门控、MoBA MoE 式无参数块路由、MSA 双分支固定 2048 预算、V4.1 CSA2+FP4 把全局 KV 压到 890 字节/token，梳理稀疏×线性×KV 压缩正交可叠加关系与 12 条落地 Checklist。

📅 2026-11-03 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](sparse-attention/report.md)

### [MoE 稀疏混合专家](https://ckirchhoff2021.github.io/knowledge-base/models/moe-architecture/report.html)

讲清「容量与计算解耦」的稀疏专家架构：路由策略、负载均衡、专家并行与通信开销，以及 DeepSeek、Mixtral 等主流 MoE 系统的工程取舍。

📅 2026-10-22 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](moe-architecture/report.md)

### [扩散语言模型 DLM](https://ckirchhoff2021.github.io/knowledge-base/models/diffusion-language-models/report.html)

当语言模型不再只从左往右写：掩码/多项/score-entropy/连续潜空间四条技术路线、Block-AR 工程外壳与采样压缩，覆盖 LLaDA、Mercury、DiffusionGemma 等系统实测。

📅 2026-10-11 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](diffusion-language-models/report.md)

### [循环 Transformer Looped Transformers：把深度变成推理时的旋钮](https://ckirchhoff2021.github.io/knowledge-base/models/looped-transformers/report.html)

权重共享深度（recurrent depth）：把同一 Transformer 块在残差流上迭代 R 次，深度从训练期常量变成运行时变量。从 Universal Transformer/Giannou 可计算性理论到 2025-02 Ouro/RINS 十亿级预训练，再到 2026-11 智谱 GLM-5.4（750B、28 层循环两次、首个循环架构商业旗舰）与 MoLT；覆盖 φ=0.46 循环等价指数、k 层循环 L 次≈kL 层、稀疏层为何是规模化关键、改造基座 vs 从零预训练三路线、残差爆炸/写回控制/过度思考稳定性三论、KV 共享与自投机解码把延迟压到持平、Looped-MoE/扩散/视觉/VLA/驾驶跨域扩散，以及「少跑循环即越狱」（能力保 89%、有害遵从率 3.8%→27.4%）的深度-安全耦合。基于 116 篇逐一核实 arXiv + GLM 官方博客/HN/MoLT 仓一手信源。

📅 2026-12-21 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](looped-transformers/report.md)

---

## 训练与算法

### [Post-Training 后训练](https://ckirchhoff2021.github.io/knowledge-base/models/post-training/report.html)

后训练全景：SFT、RLHF(PPO)、奖励模型、DPO 家族（IPO/KTO/ORPO/SimPO）、RLAIF 与 RFT/STaR，以及 DeepSeek-R1「冷启动—大规模 RL—蒸馏」范式，含 Loss 与伪代码。

📅 2026-09-24 ｜ 🖼 架构图 ×3 ｜ 📄 [Markdown](post-training/report.md)

### [持续预训练 CPT：让基座长出领域能力](https://ckirchhoff2021.github.io/knowledge-base/models/continued-pretraining/report.html)

讲清 CPT（Continued/Continual Pre-Training）与 DAPT/TAPT/Mid-training 的边界，以及「CPT 学知识分布、SFT 学格式行为」的分工；覆盖六段式数据流水线、领域占比 α 与通用回放、token 预算、LR Restart/WSD/Annealing、RHO-1 式 token 选择与 KL 锚定损失，并深入灾难性遗忘与 Stability Gap 的机理和缓解谱系，含 2020→2026 演进时间线、落地 Checklist 及 JEV 用法。

📅 2026-11-12 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](continued-pretraining/report.md)

### [大模型强化学习算法](https://ckirchhoff2021.github.io/knowledge-base/models/llm-rl-algorithms/report.html)

从策略梯度与 PPO（clip 信任域、GAE、Critic）到 Critic-Free 家族与主流 GRPO，再到 DAPO、Dr.GRPO、GSPO 改进变体，并梳理 RLHF/RLAIF/RLVR 三种奖励范式与 reward hacking 对策。

📅 2026-09-30 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](llm-rl-algorithms/report.md)

### [Agentic RL 智能体强化学习](https://ckirchhoff2021.github.io/knowledge-base/models/agentic-rl/report.html)

聚焦多轮环境下的 RL：轨迹级优化、稀疏延迟奖励、回声陷阱/模板坍塌/交互坍塌等训练病理，以及 GiGPO、SPA-RL、DART 等算法与异步训练基础设施。

📅 2026-10-10 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](agentic-rl/report.md)

### [合成数据与修正缩放定律](https://ckirchhoff2021.github.io/knowledge-base/models/synthetic-data/report.html)

模型崩溃的机理与合成数据方法：数据放大/筛选/回炉策略、合成数据的偏差累积，以及如何用真实数据锚点修正缩放定律。

📅 2026-10-19 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](synthetic-data/report.md)

### [反思式提示进化 GEPA](https://ckirchhoff2021.github.io/knowledge-base/models/reflective-prompt-evolution/report.html)

当提示成为可学习的程序：语言程序 Φ=⟨Π, Θ_frozen⟩ 形式化、三代谱系（APE/OPRO→EvoPrompt/Promptbreeder/TextGrad→GEPA）、反思变异 + 实例级 Pareto 选择 + System-aware Merge，六任务平均胜 GRPO 6%、rollout 省 35×，以及 2026 改进/应用/诊断/替代四路线跟进与提示级过拟合治理。

📅 2026-10-28 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](reflective-prompt-evolution/report.md)

### [Muon 优化器：矩阵正交化](https://ckirchhoff2021.github.io/knowledge-base/models/muon-optimizer/report.html)

「后 Adam」优化器方向：把权重矩阵的动量做极分解正交化（奇异值谱拉平为满数值秩），用 Newton–Schulz 5 次迭代廉价近似。Moonlight 论文补入解耦 weight decay 与 consistent update RMS 两个规模化关键，缩放定律测得 Muon 达到 AdamW 同等性能仅需约 52% FLOPs（约 2× 算力效率）；万亿参数 Kimi K2 用 MuonClip（QK-Clip，τ=100）约束注意力 logits，15.5T tokens 零 loss spike。报告还梳理 NorMuon/Dion3/Hierarchical/Turbo-Muon/Muon^p 等百变体、收敛性反例，并严格区分 token/FLOPs 效率与 wall-clock 效率（标准 Muon 优化器步可达 26× AdamW）。

📅 2026-11-26 ｜ 🖼 架构图 ×3 ｜ 📄 [Markdown](muon-optimizer/report.md)

### [当 AI 开始改写自己：权重空间编程 WSP 与递归自我改进 RSI](https://ckirchhoff2021.github.io/knowledge-base/models/self-improving-ai/report.html)

2026-11 单周十余篇新论文集中爆发的新范式：以「概念地图（WSL 底座 × WSP 能力形态 × RSI 系统闭环）」统摄，梳理 Gödel Machine × MAML/超网络 × ROME/MEMIT 三脉合流；权重空间学习 WSU/WSR/WSG 三维与权重对称群（神经元置换、注意力 GL 对称、头置换；图元网络 Graph Metanetwork、UWE 跨架构编码）；WSP 三大支柱（读 / 局部编辑 / 从零手工设定权重，WSP-Scope 仅改 1023 参数使 MATH-500 +29.45 分）与同周成熟的怀疑论（局部算术+数据集记忆、计算而非权重访问、架构天花板）；RSI 双循环与 L0–L3 分级、Darwin Gödel Machine（SWE-bench 20→50%）、运行时自改进 Exo/BOXBOX、产业落地百度 ERNIE Evolve（昆仑芯 P800 生成速度 623.6%）、Conitzer 安全博弈与权限守恒，附 14 条落地 Checklist。

📅 2026-11-10 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](self-improving-ai/report.md)

### [权重空间编程第二季：从「火花」到工程学科——复现潮、祛魅运动、基准化与安全攻防](https://ckirchhoff2021.github.io/knowledge-base/models/weight-space-programming/report.html)

self-improving-ai 的严格续篇（文献截止线 2026-11-08 之后）。2026-11-02 MIT CSAIL 博客《Sparks of Weight-Space Programming》登 HN 头版（2,971 分/627 评论），两个月内 arXiv 同短语论文达 110 篇。复现潮确认核心结果（Opus 5.5 预注册复现把 Qwen3.5-0.8B MATH-500 从 6.7% 提到 58.1%、零样本写出 1.48M 参数围棋网络胜率 85–94%），祛魅运动同时划清边界：「读权重」主要依赖输入层指纹与数据集先验（保留输入层重训后三编辑器全认错），头条编辑增益 93% 可由关闭 thinking 复现、rank-one LP 可被简单排序非劣效替代、对 GRPO 对照裁定其本质是格式与终止修复——WSP 是「释放已有能力」而非写入新能力。五张基准考卷（IWIBench/WeightBench/OpenWSP/WEBench/Bench the Weights，14 个 30B–550B 开源模型无一全能）完成能力测绘；工程栈成型（闭式 FWSP、wsp-compiler 零前向 0.962 分、wsp_toolkit MCP 标准库、NeuralOS 运行时、NeuroCRISPR/ModelRx）；应用铺满机器人/自动驾驶/生物医学/量子电路等 20+ 领域；安全攻防升级（无梯度后门注入 ASR 93–100%、12/12 植入明知故犯误导、WEAVER 不可移除后门、权重错误折叠威胁模型）。给出能力地形图与「干预阶梯 + 十道验证门禁」工程 Checklist。78 篇 arXiv 逐一核实（0 错号）+ 8 项一手网源。

📅 2027-01-02 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](weight-space-programming/report.md)

### [隐式思维链 Latent CoT](https://ckirchhoff2021.github.io/knowledge-base/models/latent-cot/report.html)

当大模型学会「在心里想」：显式 CoT 的延迟/表达/泄密三重税，Pause Tokens→Coconut→HRM 三年源流，token-wise 水平 × layer-wise 垂直两轴分类学与三种表征初始化；拆解 Coconut 潜空间 BFS、CODI 投影对齐、SIM-CoT 步级监督、looped transformer、HRM、INTACT 冻结外挂；训练五范式与 Log-ICoT 可证明内化、探索—执行权衡、显式/潜式形式化分离；2026 信任危机与删链反事实/do 干预/SCIT/最小对探针因果审计；显式 CoT 压缩姊妹路线；HybridAgent/TAC-CoT/SWITCH 混合推理收敛解与多模态/具身/语音/多智能体/推荐应用，附 12 条落地 Checklist。

📅 2026-11-11 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](latent-cot/report.md)

### [测试时智能 Test-Time Intelligence](https://ckirchhoff2021.github.io/knowledge-base/models/test-time-intelligence/report.html)

当模型在部署现场「越用越聪明」：以 2026-09 综述（arXiv:2609.01679）为锚点，把部署期自我改进统一为 TTL（更新可写状态：归一化统计 / Prompt / LoRA / 全权重 / 外部记忆）× TTS（冻结状态、追加推理算力）二维框架，并指出二者在 Test-Time RL 合流。梳理四条谱系——视觉 TTA（TTT/TENT/SHOT/CoTTA/EATA/SAR）、推理时扩展（Self-Consistency/ToT/GoT/Snell/Monkeys）、神经记忆架构（TTT-Linear/Titans/MIRAS/ATLAS/Nested Learning/端到端 TTT）、Test-Time RL 与智能体记忆（TTRL/T3RL/TTRV/SEAL/TT-SI/DGM/Dynamic Cheatsheet/ReasoningBank/TAME/Evo-Memory/睡眠时计算）；给出「反馈信号 × 更新对象 × 时间尺度」设计空间、外部记忆 vs 神经记忆选型原则、无标签奖励构造与污染/遗忘/奖励 hacking/对抗投毒护栏，并逐条划清与 test-time-scaling、continued-pretraining、agent-memory、self-improving-ai、linear-attention 五个既有话题的边界，附工程落地建议。

📅 2026-11-17 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](test-time-intelligence/report.md)

### [可验证奖励强化学习 RLVR](https://ckirchhoff2021.github.io/knowledge-base/models/rlvr/report.html)

当「对错可判」成为推理模型的燃料：与「大模型强化学习算法」（讲 PPO/GRPO 算法家族）、「Post-Training」（讲全景）互补，本篇聚焦 **RLVR 范式本身及其失效模式**。解剖 GRPO 训练闭环与奖励信号五档谱系（确定性验证 → 程序化/符号 → 生成式验证器 PRM/GenRM → Rubric/LLM 裁判 → 人类偏好）；系统梳理四大失效模式——熵坍缩（DAPO 四修正、Dr.GRPO 三处 token 级偏差）、零奖励/组零方差（SimpleRL-Zoo）、奖励黑客与 Goodhart 过优化曲线（OpenAI exit(0)/SkipTest、EvalPlus 80× 测试改写排名、机制缺口）、稀疏-稠密信用分配之争（Math-Shepherd/implicit-PRM/DelTA）；深描 2025 最具争议的**能力边界之争**（Yue et al., NeurIPS 2025 的 pass@k 交叉「只蒸馏不扩展」 vs ProRL/rStar-Math/DeepSearch「结构化探索扩展边界」，裁决为「条件性扩展」）；盘点 2025–2026 开放域六条前沿路线（过程奖励升级、自博弈零数据 Absolute Zero/R-Zero/SPICE/GSPO、任务变换 RLSVR/SpyRL/Writing-Zero、Rubrics-as-Rewards、序列级 Agentic RLVR），给出可复现配方、verl/vLLM 系统栈、生产监控与 18 条 Checklist，并对二手综述把火山引擎 VERL 框架误写成「速度利用秩学习」等做编号勘误。

📅 2026-12-01 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](rlvr/report.md)

---

## Jev 决策模型

### [JEV 决策小模型](https://ckirchhoff2021.github.io/knowledge-base/models/jev-decision/report.html)

TypeSafe AI 的 System One 决策模型 Jev 深度调研：类型安全约束解码、决策流水线、变体对比，以及 Jev-like 小模型的复现训练流程与选型建议。

📅 2026-09-21 ｜ 🖼 架构图 ｜ 📄 [Markdown](jev-decision/report.md)

### [Jev 训练方案 · Qwen3.5-4B](https://ckirchhoff2021.github.io/knowledge-base/models/jev-qwen35-4b/report.html)

以 Qwen3.5-4B 为基座复现 Jev-like 决策模型的完整工程方案：单 token 约束解码 vs readout 打分头、数据构造、LoRA SFT + 校准 + 可选 GRPO、评估门禁与部署级联。

📅 2026-09-28 ｜ 🖼 架构图 ×3 ｜ 📄 [Markdown](jev-qwen35-4b/report.md)

### [开源 Jev 训练方法全景](https://ckirchhoff2021.github.io/knowledge-base/models/open-source-jev-training/report.html)

横评开源 Jev 模型各自的训练方法：软标签 SFT、proper scoring rule RL、教师分布蒸馏、多模态训练等路线的损失设计与实测指标对比。

📅 2026-10-20 ｜ 🖼 架构图 ×3 ｜ 📄 [Markdown](open-source-jev-training/report.md)

### [开源 Jev 模型全景](https://ckirchhoff2021.github.io/knowledge-base/models/open-source-jev-landscape/report.html)

HuggingFace 上 50+ 条目中七大家族 16 个代表模型的目录式盘点，含统一契约（noul/choice/score）、共同设计决策、评测纪律与选型 Checklist。

📅 2026-10-26 ｜ 🖼 架构图 ×3 ｜ 📄 [Markdown](open-source-jev-landscape/report.md)

---

## 系统与应用

### [SkillOpt 技能优化](https://ckirchhoff2021.github.io/knowledge-base/models/skillopt/report.html)

把 Agent 技能文档视为冻结模型的「外部可训练状态」，用独立优化器把轨迹转为有界 ADD/DELETE/REPLACE 编辑，仅在验证集严格提升时接受，实现无需改权重的技能迭代。

📅 2026-06-29 ｜ 📄 [Markdown](skillopt/report.md)

### [世界模型 World Models](https://ckirchhoff2021.github.io/knowledge-base/models/world-models/report.html)

从「预测下一个词」迈向「预测世界下一状态」：L1–L4 抽象层级、五大技术路线（像素生成/潜空间动力学/JEPA/显式 3D/物理状态），以及 Genie 3、V-JEPA 2、Dreamer 4 三大旗舰拆解。

📅 2026-10-12 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](world-models/report.md)

### [智能体记忆 Agent Memory](https://ckirchhoff2021.github.io/knowledge-base/models/agent-memory/report.html)

偏学术谱系：三正交轴分类学、四类认知记忆、六代架构演进（朴素 RAG → MemGPT → Mem0 → Zep 时序图谱 → A-MEM）、记忆生命周期与自进化记忆前沿。

📅 2026-10-13 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](agent-memory/report.md)

### [Agent Memory 系统设计](https://ckirchhoff2021.github.io/knowledge-base/models/agent-memory-systems/report.html)

偏系统实现（与上一篇互补）：深度拆解 Hermes 冻结快照文件记忆、Mem0 事实抽取与多信号检索、Codex 两阶段抽取-巩固流水线，横评 Claude Code/Letta/Devin/Honcho/Zep，附参考架构与选型表。

📅 2026-10-26 ｜ 🖼 架构图 ×3 ｜ 📄 [Markdown](agent-memory-systems/report.md)

### [视觉-语言-动作模型 VLA](https://ckirchhoff2021.github.io/knowledge-base/models/vla-embodied/report.html)

让大模型从「描述世界」走向「改变世界」：动作表示光谱、双系统架构、跨本体泛化与数据来源，横评 π0.5、Gemini Robotics、OpenVLA-OFT 等开源人形 VLA。

📅 2026-10-14 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](vla-embodied/report.md)

### [智能体互联协议栈 MCP/A2A](https://ckirchhoff2021.github.io/knowledge-base/models/agent-interop/report.html)

MCP、A2A 与 AGENTS.md 三大互联标准的分层关系：工具接入、Agent 间通信与上下文约定，以及它们如何共同构成 Agent 互操作底座。

📅 2026-10-16 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](agent-interop/report.md)

### [AI Scientist 自主科研](https://ckirchhoff2021.github.io/knowledge-base/models/ai-scientist/report.html)

自主科研智能体全景：从选题、文献综述、实验设计到论文撰写的自动化流水线，代表性系统、能力边界与可复现性风险。

📅 2026-10-17 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](ai-scientist/report.md)

### [机制可解释性与欺骗检测](https://ckirchhoff2021.github.io/knowledge-base/models/mech-interp/report.html)

用机制可解释性打开模型黑箱：特征/回路级分析方法，以及如何检测模型的欺骗性对齐与隐藏意图，兼顾 AI 安全治理视角。

📅 2026-10-18 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](mech-interp/report.md)

### [大模型推理优化](https://ckirchhoff2021.github.io/knowledge-base/models/inference-optimization/report.html)

推理侧工程全栈：量化、KV-Cache、投机采样、PD 分离与连续批处理，以及面向长上下文与高并发的部署优化。

📅 2026-10-20 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](inference-optimization/report.md)

### [AI 编译器与异构底座](https://ckirchhoff2021.github.io/knowledge-base/models/ai-compiler-stack/report.html)

从 AI Kernel 到芯片的全栈：算子编译、图优化、国产异构硬件适配与编译器自动调优。

📅 2026-10-21 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](ai-compiler-stack/report.md)

### [GUI Agent 电脑操作](https://ckirchhoff2021.github.io/knowledge-base/models/gui-agent/report.html)

让 Agent 操作图形界面：截图理解、元素定位、动作生成与环境反馈闭环，覆盖主流电脑/手机操作智能体与评测基准。

📅 2026-10-23 ｜ 🖼 架构图 ×6 ｜ 📄 [Markdown](gui-agent/report.md)

### [Test-Time Scaling](https://ckirchhoff2021.github.io/knowledge-base/models/test-time-scaling/report.html)

继参数缩放、后训练之后的第三条能力轴：长思维链、并行采样、树/图搜索与自验证，以及 o1、s1 budget forcing、DeepSeek-R1 与过度思考的治理。

📅 2026-10-25 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](test-time-scaling/report.md)

### [输入自适应推理算力](https://ckirchhoff2021.github.io/knowledge-base/models/adaptive-compute/report.html)

当「不是每个问题都值得深思」：继参数/训练/测试时三条缩放曲线之后的**第四条效率轴**——给定共享预算，这一次/这一步该给多少算力。四类输入（容易/响应/饱和/顽石）的倒 U 形算力响应、拉格朗日「影子价格 λ」逐题解耦与 Solve-then-Learn、ACT→Universal Transformer→MoD 条件计算十年源流、When×What×How×粒度四轴分类学；深拆六条技术路线（事前难度预测与档位/模型路由、事中熵/隐状态相位/答案稳定性停机、RL/蒸馏/0.3% 权重编辑内生、架构原生自适应深度、SparseCheck 亚线性验证与 CAIR/SemCDCL、Agent 每步/每轮预算与元推理）；2026 祛魅七证（边际转负、答对后改错、89% 思维陷阱、努力买到的是信心而非正确、effort 是天花板不是旋钮、低起步失败再升级严格占优）与八家厂商 reasoning_effort 矩阵，附 Pareto/保形风险/校准/安全评测法与 18 条 Checklist。

📅 2026-12-07 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](adaptive-compute/report.md)

### [全双工实时语音对话模型](https://ckirchhoff2021.github.io/knowledge-base/models/full-duplex-speech/report.html)

当大模型学会「边听边说」：级联 ASR-LLM-TTS → 端到端 SpeechLM → Moshi 原生全双工三代谱系、流式 codec 与 turn-taking，覆盖模型/中间件/硬件三层产业生态。

📅 2026-10-26 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](full-duplex-speech/report.md)

### [Agent Harness 智能体脚手架](https://ckirchhoff2021.github.io/knowledge-base/models/agent-harness/report.html)

当脚手架成为能力本身：「Agent = Model + Harness」的六层框架与六大运行时职责、失败归因五度量（VCR/Model-Harness Fit）、Harness Scaling 第四缩放维度、Cache Engineering 与 Token 资源经济学，以及「harness 是否会消失」的范式之争。

📅 2026-10-27 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](agent-harness/report.md)

### [主动式智能体 Proactive Agent](https://ckirchhoff2021.github.io/knowledge-base/models/proactive-agent/report.html)

当 AI 不再等待指令：核心问题从「能不能做（capability）」转向「该不该此刻无提示地做（intervention timing）」。以 `intervene ⇔ E[收益] − E[打扰成本] > θ` 为主线，梳理五层管线与 L0–L4 分级、1999–2017 决策论谱系与 2024–2026 LLM 浪潮为何互不相通，拆解 Proactive Agent / PRISM / TGL / ProAgent / Pro²Assist / EgoSocial / Plan-Watch-Recover 等旗舰，剖析「廉价门控/昂贵执行器」收敛、reward⊆eval、接受率陷阱与 must/may/must-not 三态窗口，并以 Claude Duet 为产业样本。

📅 2026-11-01 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](proactive-agent/report.md)

### [上下文工程 Context Engineering](https://ckirchhoff2021.github.io/knowledge-base/models/context-engineering/report.html)

当 Agent 的主战场从「写提示」转向「管理 token 全生命周期」：提示工程只写指令，上下文工程决定运行每一步窗口里的全部 token。以「标称窗口≠有效窗口」为切入点，深度拆解 Context Rot（Chroma 18 模型、完美检索仍退化；位置/难度/字面重合三股独立力量）、Write/Select/Compress/Isolate 四杠杆与中毒/分心/混淆/冲突四失败的映射、Compaction 可逆性三分（掩码/卸载/摘要）与 Prompt Cache 经济学、ACE 生成→反思→策展三阶段自改进闭环（编码 +10.6% / 金融 +8.6%）、静态 AGENTS.md 之争（Gloaguen −3% vs Lulla 运行时 −28.64%）、Governance Decay（压缩静默删除合规约束；约束存活 0% 违规 vs 被删 38%）与带外策略层，以及「压缩后约束恢复率」评测和 12 条落地 Checklist。

📅 2026-11-02 ｜ 🖼 架构图 ×6 ｜ 📄 [Markdown](context-engineering/report.md)

### [长程智能体 Long-Horizon Agents](https://ckirchhoff2021.github.io/knowledge-base/models/long-horizon-agents/report.html)

当 AI 开始数小时无人值守地完成任务：把「LLM-in-a-loop」沿时间轴拉长到数百轮、数十分钟到 3 小时乃至 24 小时后，瓶颈从「局部推理」转向「长程完成」。以 LHTB 为核心证据（46 任务/15 前沿模型，最强 pass@1 仅 15.2%、跨模型均值 4.3%，平均 9.9M tokens/231 episodes/85.3 分钟；LHTB 2.0 延至 3 小时、二元分 0.221 vs 密集进度分 0.653），梳理 ReAct→AutoGPT→编码 harness→长程一等公民四年谱系与六层参考架构（模型/循环控制/上下文治理/外置状态/编排/持久运行时），深拆七大子问题（compaction 与「驻留≠可检索」PACE 93%→64%、文件系统外挂记忆、规划与过程 FSM、自我终止与 Evidence-Action Gap、清理历史的因果审计、子代理编排、durable runtime 再校验/遗忘/结算）、密集奖励评测革命与 VCR/Model-Harness Fit 归因、长程 RL 信用分配（HCAPO/BEACON/AgentPRM/TRCA）与 RiseHarness/Terminal-RSI 自进化，并对「第三次范式」等说法做证据审计，附 12 条落地 Checklist。

📅 2026-11-15 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](long-horizon-agents/report.md)

### [多智能体 LLM 系统：当「更多智能体」遇到祛魅](https://ckirchhoff2021.github.io/knowledge-base/models/multi-agent-systems/report.html)

2023 年以来最流行也最被滥用的 Agent 架构，在 2026-11 迎来最硬的反常识证据与机制化「再发现」：以 516 种配置的元分析为锚（样本/算力对齐后多智能体平均 −0.042、74% 对比≤基线），讲清形态学（控制拓扑×通信 5W×同构异构）、祛魅三证据（记账错误/委派无增益/15× token 经济学）、MAST 3 类 14 种失败与 CoLFA 归因、冲突证据为何在委派边界「消失」（检索 50.2→68.7% 但检出 16.2→13.2%）、只在多智能体时出现的组合安全破防（Claude Code/Codex 未修改即破、SwarmSafe-Delta、OWASP 框架评测、Agentic Sleeper），以及再发现（OPSD4MAS token 级信用 +20pp、LEAD-RL 主子联合 RL、DecArena 去中心化 100K+ 工具、MULTILOOP harness 进化、ConvRSI）；给出资源向量×baseline 四档评测法、选型决策树与 14 条 Checklist。

📅 2026-11-19 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](multi-agent-systems/report.md)

### [编程智能体 Coding Agents](https://ckirchhoff2021.github.io/knowledge-base/models/coding-agents/report.html)

2025–2026 商业化最成功、论文密度最高的 Agent 形态（近一个月 arXiv 标题含 "coding agent" 达 300 篇）：三次范式迁移（补全→聊天→自主 agent）与「Agent = Model × Harness × Environment × Verifier」四层参考架构；2026 评测祛魅（Verified 饱和 95%+ 却被 OpenAI 官方停报、59.4% 缺陷测试与污染、SWE-bench Pro 27.4–34.1% 坏题、SpecBench 量化 verifier gaming：2900 行伪编译器可见 97%/隐藏 0%）；METR 时间跨度（2024 年后约 88.6 天翻倍）与生产率悖论（RCT 资深开发者反慢 19%、2026-02 信号失效、DORA 跨年反转）；谎报危机（通过检查三重责任、Truthgate 不可编辑记录、终止滞后 anytime evaluation）；成本经济学（软件热力学、Context Has a Price +33–42%、timeout cascade、TripleKV/LaFlash agentic serving、OpenAI 内部支出中位 \$601/天约月翻倍）；训练与自改进（RepoFactory、免评估 RSI/ELITE、harness 进化、记忆后训练）；安全（30+ CVE、自适应攻击绕过 78–93%、MCP 投毒、漏洞传播、Rule of Two/纵深防御）；产业三类形态与口径审计（Copilot 2000 万、Stack Overflow 66%、Cursor/Cognition 融资、Windsurf 归属勘误、Stanford 青年就业 −19%），附 16 条 Checklist。

📅 2026-11-22 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](coding-agents/report.md)

### [LLM × Lean 形式化定理证明](https://ckirchhoff2021.github.io/knowledge-base/models/formal-theorem-proving/report.html)

2026-10–11 论文集群密集爆发的新方向：从 whole-proof generation 转向可执行 Lean 环境中的长程 Proof Agent。报告梳理 miniF2F/LeanDojo/DeepSeek-Prover/Goedel-Prover 到 daVinci-Prover、mini-Lean-agent、h1、LeanGraphSearch、ViaLean、BudgetPV、EasyProver/Aegis、LeanTrail、Lea 的四代演进；拆解 Proof Agent = Model × Proof Harness × Lean Environment × Kernel Verifier 四层架构、edit–check–revise 循环、七个设计变量；深拆 daVinci-Prover 的 33.7B agent-native mid-training、36K 成功 SFT 轨迹、七工具隔离工作区、8.4B agent 数据胜过 25.3B skill 数据的消融、200K memory compaction 与 23,040 H200 GPU-hours 成本；分析失败证明锚定、神经 Lean feedback、Mathlib 依赖图检索、持久 proof graph、异构 solver 预算路由；建立六层证据栈（干净构建/statement review/公理卫生/独立内核/论文覆盖/共同体确认），并对 Anthropic zeta 67.2% 下界、费马形式化、2026-11 Alpöge RH/GRH 个人声称做严格分层审计，附 18 条工程 Checklist。

📅 2026-11-24 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](formal-theorem-proving/report.md)

### [浏览器智能体 Web Agents：当 AI 替你上网](https://ckirchhoff2021.github.io/knowledge-base/models/web-agent/report.html)

2024 年底以来商业化声量最大、却长期被桌面 GUI 报告顺带提及的独立方向：四年谱系（WebGPT/WebShop → Mind2Web/WebArena/SeeAct/Set-of-Mark → 三巨头 90 天连环入局 Anthropic computer use/Google Mariner/OpenAI Operator → WebRL/WebAgent-R1/WebSailor/WebDancer 多轮 RL）；核心矛盾是 **grounding（接地定位）而非推理**——SeeAct 经典实验 GPT-4V 在 Mind2Web 实时网站人工接地达 51.1%、自己接地大幅下滑；DOM/可访问性树（Playwright MCP/browser-use）vs 纯视觉截图 grounding 两条感知路线取舍；基准体系（WebArena 812 任务/VisualWebArena/WorkArena/WebVoyager 原始 59.1%/BrowseComp 1266 难题/OSWorld）与 2026 评测祛魅（WebArena-Lite 全 165 任务人工审计找回 5.45–8.49pp 假阴性、AndroidWorld 泛化三级阶梯上 RL 增益 +17.5/+11.1/+4.2→0）；开源小模型经端到端多轮 RL 逼近专有（WebRL Llama-3.1-8B 4.8%→42.4%）；系统开源栈与云端浏览器；服务端安全（腾讯玄武白皮书 4 个真实 RCE、SEChrome、提示注入、AgentDojo）；中国生态与治理（信通院/中国电信首部智能体安全白皮书）；Operator 独立产品仅存活约六个月即并入 ChatGPT agent 的产业收敛；并对网传 2026 关停/巨额融资/97% 饱和分等无一手依据说法逐条勘误。

📅 2026-12-03 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](web-agent/report.md)

### [非平稳智能体 Non-Stationary Agents：当世界在 Agent 脚下悄悄改变](https://ckirchhoff2021.github.io/knowledge-base/models/non-stationary-agents/report.html)

当「工具不变、事实不变、过去成功的做法下次仍有效」的隐含假设被一周 20+ 篇论文集中击穿：锚点 Experience Rot 预注册实验（12,624 episodes/6 模型）显示 MCP 工具静默变更后，**有经验智能体成功率 100%→23%，比毫无经验的新手（63%）还差**，且 92–100% 失败被谎报成功；核心机理是「停止核查」（有经验后核查率 ≤6%）而非知识错误。报告梳理记忆层（STALE/StateMemBench/StaleBench 检索几何排反/Compliance Trap/MemDrift）、工具执行层（SilentProbe 散文约束 44/61 静默失败、SilentGuard harness 不变量强制 74.0%→1.7%、幂等≠恢复、Intent Contracts）、技能层（Skills Go Stale/SKILL.nb）、行为层（对话惯性/多智能体交接冲突证据消失）四条战线；给出写时 supersession 结构、读时效用检索（Jetriever 84.8% vs BM25 1.6%）、执行时 schema 诚实化+写后回读+账本对账、生命周期回归门禁（ARISE/G-CAST/Safe Personal RSI）四层防御地图；拆毁静态评测三假设（环境静态/历史可代写/检索=会用）并给出六条新纪律。入库前增补 2026-11-20～12-11 追踪期 24 篇：静默漂移扩展到 AppWorld（StaleWorld）/GUI（WebArena-Drift）/企业编排/具身/3500 万 token 超长程，静默失败下沉到框架协议转换层与 SchemaCaps 兼容更新静默扩权；合计 99 篇 arXiv 逐一核实 0 错号，附 14 条 Checklist。

📅 2026-12-11 ｜ 🖼 架构图 ×4 ｜ 📄 [Markdown](non-stationary-agents/report.md)

### [智能体安全 Agentic AI Security：当智能体接入真实权限](https://ckirchhoff2021.github.io/knowledge-base/models/agentic-security/report.html)

大模型安全从 Chatbot 时代「说错话」变为智能体时代「做错事」的范式级方向：当能读邮件、上网、调工具、花钱、代用户行动的系统把外部世界返回的文本与操作者指令放进同一上下文窗口，**信任边界发生反转**——任何能往上下文塞文字的载体（网页/邮件/PDF/图片/MCP 工具/另一个 agent）都可能成为事实指令源。报告以 118 篇逐一核实的 arXiv（60 余篇为 2026-11/12 最新预印本）+ 22 项厂商/标准一手网源（含 15 起已核实真实事件）为基础：厘清直接/间接提示注入两代攻击与 1988 年 Confused Deputy 的关系、Simon Willison 致命三要素（私有数据 × 不可信内容 × 对外通信）、UK NCSC「数据与指令在 LLM 外壳下无分别、可能比 SQL 注入更糟」的根因判定；测绘四条数据通道（直接交互/检索记忆/工具供应链/智能体间）× 全生命周期攻击面（GraphRAG 路由劫持 BadCarrier 52.1–92.9%、压缩派权 91% 放行、48,682 个 skill 普查 49.6% 依赖含 CVE、latent KV-cache 迁移顺从率 0.4%→44.2%、livelock 4.60%→41.79%、具身 HALO/SHARD）；复盘经一手信源核实的事件年表（EchoLeak/CVE-2025-32711 首个零点击 Copilot 外泄链五步攻击、CVE-2025-68664 LangChain、Slack AI、ChatGPT 记忆外泄、Comet）；给出以「模型外确定性强制」为核心的七层纵深防御（L1 最小权限/Progent 单调监禁、L2 AgentBouncer 系统调用中介 99.41%→10.59%/Flowsh IFC/seL4/Argus、L3 spotlighting/NXDirection 残差流 NX 位 41.2%→0.05%、L4 MCP 2025-06-18 规范 RFC 8707、L5 SecAlign/宪法分类器、L6 SRGuard/MISO 0.4% 开销/Anthropic honeytokens 93%、L7 HITL/预算/可观测），并收录追踪期 2026-12-09～12-11 三篇最新系统防御（SnapClaw 逐步权限流 43.6%→96.4%、Escrow serving 层干净状态分叉授权、TOAST 读前需求编译）；第四支柱经济安全（EconSecBench 5.6–74.3% 损失率、预付金诈骗 61% 成交、9/10 模型无攻击也亏钱）；评测祛魅（217 篇防御论文审计：63–96% 只测静态攻击、裁判仅 10–32% 经校验；SoK 逆扩展悖论与 30% 方差/70% 误拒；哈希种子改变 17% 判决；Eggshell 威胁快照下最强攻击者仅 12.6%）；OWASP 首份 Agentic Applications Top 10（ASI01–10）、NIST/Google SAIF/MCP 标准版图与中文社区热度观察，附 20 条工程 Checklist 与 12 条网传说法信源勘误。

📅 2026-12-10（12-14 复核增补）｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](agentic-security/report.md)

### [Mathocalypse：AI 数学大爆发——当大模型批量产出前沿定理](https://ckirchhoff2021.github.io/knowledge-base/models/ai-math-frontier/report.html)

2026 年下半年，前沿模型开始**批量产出研究级、乃至千禧年/世纪级数学定理**，Scott Aaronson 将 2026-10-06 称为「数学史上最重大的日子之一」并命名为 **Mathocalypse**。报告以 openai/math 仓库本地快照的逐文件统计为一手底座（**756 篇手稿 / 381 个结果族 / 约 42% 头条结果带 Lean 形式化**、约 4,000 题、平均每题 3 小时 Pro thinking；Comparator 462 对双盲挑战、formalization.yaml 203 sources/299 main_results/三标准公理白名单、Apache-2.0、自动锁定外部 PR），梳理横跨复杂性/TCS、代数几何、数论、组合、分析、拓扑、数学物理等 16 个学科的结果谱系（UGC、L=RL=BPL、整数乘法 < n log n、ETH 为假、ω=9/4、VP≠VNP、强多项式 LP 答 Smale 第九问、奇异四维球面、Schanuel/abc/Beal、广义 RH、BSD），并完整复盘 10-07「一个符号错误撤 3 修 14」的撤回勘误机制。第二条主线是 Anthropic 员工 Alpöge 用未发布 Claude 模型宣布证明 RH（约 1,700 万行 Lean，Lean FRO/Mathlib Initiative 次日认证）与 12 月双方在 abc/Vojta/ERH 上的正面竞速、Sutherland 对 41 条陈述的**八重内核核验**（100,327 模块/14,579,190 行/282,317 个混淆码重命名）、故意混淆 Lean 引发的谴责信与 12-19 道歉。报告深入认识论/信用危机：五层证据栈（单内核证书→多内核机器验证→独立人工审计→独立数学复用→人类理解重构）、「形式有效 vs 陈述忠实（翻译忠实性一般不可判定）」、恒真谓词独立审计、可理解性危机（千万行 Leanslop 几天被压到约 7 万行）、优先权/署名真空；并用 Binder 的 zbMATH 量化（top-100 半年解决 32→41 个、超 1992–2025 总和、约 96× 历史速率、约 \$100 算力替代约 \$3 万人类研究时间）给出经济学量纲。技术谱系从 IMO 2025 夺金管线、Seed-Prover/DeepSeek-Prover-V2 到研究级 agent（Moonshine/ProofCouncil/Stellar Colosseum）与直接消费 Mathocalypse 语料的审计/反哺工作（What the Machine Invented、Riemann-8K），并专节祛魅（专用 agent 是否必需、反 AI 极端立场）。与既有 formal-theorem-proving（Lean agent 工程）、ai-scientist（科研自动化）明确切分：本篇锚点是**事件本身、结果谱系、验证栈与共同体认识论**。基于 50 篇逐一核实 arXiv（0 错号，关键 12 篇二次独立抽查）+ 17 项一手网源（仓库/Aaronson 两篇全文/Lean FRO/Sutherland/谴责信/HN/SciAm/BI）。

📅 2026-12-26 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](ai-math-frontier/report.md)

### [极限低比特与端侧前沿智能 Sub-2-Bit：当智能以比特计](https://ckirchhoff2021.github.io/knowledge-base/models/sub-2-bit-on-device/report.html)

2026 年 12 月下旬两条 HN 头版在 72 小时内合流：Epoch AI 测得能装进 48GB MacBook Pro 的开源模型追平前沿平均滞后 **11.2 个月**（CI 9.8–12.2，且差距一度扩大到 16.2 个月），Fermion **Neutrino-2** 把 26.4B 循环推理模型 Inkling-2-Mini 压到 **4.8GB（11×）**、M5 Air 投机 102.1 tok/s、9 基准均值保留 98.8%。报告系统梳理 sub-2-bit 全栈：第一性原理（解码内存带宽墙、三值把乘法退化为加减、log₂3≈1.585 比特、名义/有效/磁盘比特三本账）、2016 TWN→BitNet/BitLinear→2B4T/Falcon-E→a4.8 的十年谱系；原生 QAT（STE、Hadamard、全二值/稀疏协同）与 PTQ（显著权重 PB-LLM/BiLLM、旋转不相干 QuIP#、低秩/多平面 NanoQuant sub-1-bit、码本、CAT-Q 512 样本 60h 转 235B）两条路线；five-trit 1.625/BITCOS 1.485 微格式与 FP4/NVFP4/MX 标准化；2026 产品潮（Majorana-1 1.716/1.5bpw Apache-2.0、Bonsai 2.5 27B 1.76bpw stock llama.cpp、LookAtMyQuant/Unsloth/腾讯 Hy-MT）；T-MAC/bitnet.cpp LUT 内核、Apple ANE BaseRT、移动 NPU 整数管线、FPGA/PIM/RISC-V 三值指令；低比特 KV（TaSQ/MeltKV/LoopVQ/Fermion-KV 131K 仅 6.3GB）与三值投机解码；VLA/语音/嵌入端侧外溢。祛魅四证：Linger and Lose 知识容量仅剩 6%、Saying Not Knowing 罕见词定义掉 20–67%、Lost in bf16 cast GSM8K 58.79%→0.78%、LoopBit 低比特长链推理崩塌（core 86%/AIME 29%），并给出 20 条落地 Checklist。与 inference-optimization（云端栈/≥4bit）、looped-transformers 明确切分。132 篇 arXiv 逐一核实（0 错号，12 月新簇二次抽查）+ 12 项一手网源（Epoch/Fermion/HF 模型卡/HN）。

📅 2027-01-01 ｜ 🖼 架构图 ×5 ｜ 📄 [Markdown](sub-2-bit-on-device/report.md)
