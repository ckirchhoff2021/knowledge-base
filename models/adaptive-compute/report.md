# 输入自适应推理算力前沿技术报告：当「不是每个问题都值得深思」

> ——从均匀追加测试时算力，到按输入、按步骤、按验证需求分配推理预算的第四条效率轴
>
> 报告日期：2026-12-04　·　信源：**105 篇 arXiv 论文编号全部经 `arxiv.org/abs` 摘要页逐一核实标题与日期（0 错号）**，另含 OpenAI / Anthropic / Google DeepMind / 阿里 Qwen / DeepSeek / 智谱 / Moonshot / MiniMax 官方文档与博客一手信源。论文自报指标均标注「论文口径」，厂商功能以官方文档为准并区分云平台转述。

## 目录

0. [TL;DR：十条硬结论](#0-tldr十条硬结论)
1. [问题：均匀分配算力为什么是一种浪费](#1-问题均匀分配算力为什么是一种浪费)
2. [形式化：把「想多久」变成一个决策问题](#2-形式化把想多久变成一个决策问题)
3. [思想源流：从 ACT 到混合推理模型的十年](#3-思想源流从-act-到混合推理模型的十年)
4. [设计空间：三个正交轴的分类学](#4-设计空间三个正交轴的分类学)
5. [六条技术路线深拆](#5-六条技术路线深拆)
6. [理论视角：资源理性、元推理与分布无关保证](#6-理论视角资源理性元推理与分布无关保证)
7. [祛魅：关于「多想一会儿」的七个反常识证据](#7-祛魅关于多想一会儿的七个反常识证据)
8. [产业落地：八家厂商的 reasoning effort 矩阵](#8-产业落地八家厂商的-reasoning-effort-矩阵)
9. [评测方法学：怎样才算「省了且没变差」](#9-评测方法学怎样才算省了且没变差)
10. [开放问题与 18 条落地 Checklist](#10-开放问题与-18-条落地-checklist)
11. [与知识库相邻话题的边界](#11-与知识库相邻话题的边界)
12. [参考文献](#12-参考文献)

---

## 0. TL;DR：十条硬结论

1. **测试时扩展（TTS）回答的是「要不要加算力」，本报告的主题回答的是「这一次该给多少」。** 从 o1 起，推理模型默认对每个问题都生成冗长思维链；但实证表明收益高度异质——Snell et al. 的奠基实验显示，**按输入难度最优分配算力可比固定 Best-of-N 基线提升 4 倍以上效率**，FLOPs 对齐时小模型可击败 14 倍大的模型 [Snell2024]。这是继参数缩放、训练算力、测试时扩展之后，第四条、也是目前投产 ROI 最高的效率轴。

2. **输入天然分成四类，均匀预算同时犯两个错误。** 多篇论文独立观察到同一结构：**容易题（一次就对）/ 响应题（多采样显著提分）/ 饱和题（早增后平）/ 顽石题（多少算力都不对）**。固定高预算在容易题与顽石题上空转，固定低预算又饿死响应题；拉格朗日 oracle 实验里，即便总预算放到最宽，仍有 63–69% 的数学题只值最低档 b=1 [AdaCompute2026]。**最优分配曲线是倒 U 形，而非随难度单调上升。**

3. **「过度思考」不是小毛病，而是会把对的答案改错。** 模型在已经得出正确答案后继续推理，可能发生逻辑漂移、自我推翻；prefix 级轨迹分析发现，早停最多能砍掉约 50% 的冗余 token，却治不住「有害过度思考」——这是一种独立于「啰嗦过度思考」的可靠性风险 [ThinkingPast2026]。在 DAPO-MATH 失败子集上，**89% 的失败属于「思维陷阱」：早期错误承诺之后，后续反思、换路、验证都无法纠正根错误** [ThinkingTraps2026]。

4. **提高 reasoning effort 买到的常常是「信心」而不是「正确」。** 2026-11 对十个前沿模型、三个商品决策基准的对照实验显示：加大思考力度在统计上**显著抬高模型自报置信度，却不显著改善选择质量**，且各档努力下普遍校准不良 [HarderConf2026]。另一组六类认知偏差剂量-反应实验表明，**更长的思考并不会像双过程理论预言的那样消除锚定/框架/损失厌恶等偏差** [LongRoad2026]。

5. **控制器有三个安放位置，对应三种工程代价。** 事前（ex-ante，看题估难度选档）、事中（in-process，边生成边看置信/答案稳定性决定停不停）、事后（ex-post，先出草稿再用验证器决定在哪里追加算力）。2025–2026 的共识是**事中信号最准但实现最难，纯事前的「看题长度估难度」基本无效**——非线性分类器比长度启发式多拿 5 个百分点，因为难度边界本质是非线性的 [AdaCompute2026]。

6. **免训练方法正在成为主流补丁。** 草稿一致性（两份草稿答案一致就直接答）、熵/注意力状态监控、rollout 间动作一致率、语义回溯等信号无需标注、无需梯度即可上线：DART 草稿路由在 0.6B–32B、多个模型族与 API-only 设置上通用，**思考 token 降 32–73%，奥赛数学最多 +9.0 分、代码等价任务最多 +22.5 分** [DARTroute2026]；ROM 用末层隐状态流式检测「生产性→冗余」相变，**回答长度平均降 45%、端到端延迟降 20–70%，检测器每步开销 <0.5%** [ROM2026]。

7. **训练派的性价比同样惊人，但机制不同。** SelfBudgeter 让模型先自报预算再用预算引导 GRPO，数学任务平均压缩 **61%** 输出长度 [SelfBudgeter2025]；DART 截断蒸馏在 GSM8K 上做到 **81.2% 思维链截断、5.33 倍吞吐** [DARTtrunc2025]；Settle 只训练「结束推理」token，MATH-500 上 token 减 40%、精度仅掉 0.5 分 [Settle2026]；StratEdit 干脆**不做 RL，只编辑 0.3% 的权重**就把思考长度砍 57%、易题答后回溯从 14–20 次降到约 4 次 [StratEdit2026]。

8. **Agent 场景把「每题一预算」升级为「每步/每轮一预算」。** 多轮任务中前一步的推理可以继续支撑后续动作，并非每一轮都要重新深思；工业对照给出的朴素策略出奇有效——**从最低档起步、仅在可验证失败后升级，在所有模型与基准上持平或超过固定最高档，且多数专有模型上成本更低** [EffortEcon2026]。日常办公任务上低档相比最高档省约 **43% 输出 token、20% 时间**，规则遵循率不变 [LowEffort2026]。

9. **验证本身也要自适应：稀疏错误假设催生亚线性验证。** 长推理轨迹的失败往往只集中在少数几个转移步。2026-12 的 SparseCheck 用区间二分 + 序贯概率比检验，对含 k 个错步的 T 步轨迹只需 **O(k log(T/k)) 次区间判定（而非 T 次逐步检查）** [SparseCheck2026]；CAIR 把草稿建成主张 DAG、按「错误概率 × 下游影响」分配验证预算并定向生成反例探针 [CAIR2026]；SemCDCL 借鉴 SAT 求解的冲突子句学习实现语义回溯 [SemCDCL2026]。

10. **产业已全面产品化，但「档位」是一份模型特定的、不可跨模型比较的合同。** OpenAI GPT-5 的 `reasoning_effort` 四档、Anthropic Claude 3.7「首个混合推理模型」与思考预算（≤128K token）、Google Gemini 2.5 Thinking、Qwen3 思考/非思考双模与 `thinking_budget`、DeepSeek low/high/max、智谱 GLM-4.5 默认按简单/中等/困难三档动态分配、Kimi K2 Thinking「边想边调工具」、MiniMax M2 交错思维链——八家厂商形态各异。研究表明同名档位在不同模型间语义不可迁移，显式高档相对省略档位每次调用平均多花 \$0.01031 [PriceThinking2026]；阿里云文档披露某思考模型思考 token 可占总输出 **60% 以上**，关闭思考总耗时可降 **60–75%**（云平台口径）。
---

## 1. 问题：均匀分配算力为什么是一种浪费

### 1.1 三条缩放曲线之后，第四条轴浮出水面

大模型的能力提升长期依赖三条曲线：参数缩放（Kaplan 缩放定律）、训练 token 缩放（Chinchilla 式 compute-optimal），以及 2024 年 9 月随 OpenAI o1 被产品化的**测试时算力缩放（Test-Time Compute Scaling, TTS）**——在推理阶段通过长思维链、重复采样、树搜索、过程验证等方式追加计算。o1 的官方发布给出了标志性数字：2024 AIME pass@1 74.4%，64 样本多数投票 83.3%，而 GPT-4o 仅 9.3% [OpenAI-o1]。

但这三条曲线默认了一个昂贵的假设：**对每个输入一视同仁地花算力**。生产环境中这个假设迅速破产：

- **成本端**：思考模型对简单问题也生成数千 token。阿里云百炼文档披露，其平台上某思考模型的思考 token 可占总输出 **60% 以上**，关闭思考总耗时可下降约 **60–75%**（云平台口径，非原厂数据）；DeepSeek API 文档显示思考默认开启、默认 effort=high。
- **延迟端**：Best-of-N、MCTS 等并行/串行搜索的执行时间方差极大，p99 长尾在在线服务中不可接受 [AdaptivePMCTS2026]。
- **可靠性端**：更多算力并非单调有益——模型会在答对之后继续想，把答案改错（见第 7 章）。

于是 2024 年 10 月起，一个独立问题被正式提出：**给定一笔共享的推理算力预算，应当给哪些输入多花、给哪些输入少花？** Damani et al.《Learning How Hard to Think》与 Snell et al.《Scaling LLM Test-Time Compute Optimally》在同一周（2024-08/10）分别从机器学习与缩放定律两侧把它形式化 [Damani2024][Snell2024]。本报告称之为**输入自适应推理算力分配（Input-Adaptive Test-Time Compute Allocation）**，产业语境里更常见的名字是**动态推理预算 / 自适应思考（Adaptive Reasoning Effort）/ 混合推理路由（Hybrid Reasoning Routing）**。

### 1.2 四类输入：倒 U 形的算力响应曲线

对一批输入分别测量「准确率随预算 b 的变化」$Acc(x,b)$，会稳定地聚出四个原型（AdaCompute 在三款模型 + MATH/GSM8K 上用 K-means 复现了这一结构）[AdaCompute2026]：

| 原型 | 单样本表现 | 加算力的响应 | 最优策略 |
|---|---|---|---|
| **容易题 Easy** | $Acc(x,1)\ge 0.75$，曲线近水平 | 边际增益极小 | $b=1$，直接答 |
| **响应题 Responsive** | 约 0.35，随采样数升到约 0.9 | 增益最大（MATH 中等难度 +7.2–8.5 分） | 集中预算 |
| **饱和题 Diminishing** | 中等，早增后平 | 少量增益后饱和 | 中档预算 |
| **顽石题 Hard** | 始终 <0.25 | 多采样救不回来 | $b=1$，转人工/弃疗 |

关键反直觉点有两个：

1. **最优预算对难度不是单调的，而是倒 U 形**：最容易与最困难的题都应拿最低预算，只有「模型偶尔能做对、但单次不稳定」的中间带值得追加采样。GSM8K 上 91–92% 的问题在任何总预算下都只配 $b=1$，因为基座已达 94.6%。
2. **难度不能用题面长度代理**。以「prompt 长度」分配预算的启发式只带来 +0.3–1.2 分，而学到的非线性映射能带来 +3–6 分；线性分类器/MLP 会坍缩成对所有题都预测最低档，只有树模型（GBM/随机森林）能学出非线性分配边界 [AdaCompute2026]。

### 1.3 与相邻概念的一句话区分

- **推理优化（inference-optimization）** 让「每个 token 更便宜」（量化、KV cache、投机解码、PD 分离）；本方向决定「**这次生成多少 token / 走多深的推理**」。二者正交，可叠加。
- **测试时扩展（test-time-scaling）** 论证「为什么加算力、有哪些加法（CoT/SC/ToT/MCTS）」；本方向研究「**在总预算约束下把算力分给谁**」，是 TTS 的调度层。
- **模型路由（LLM routing）** 在强/弱模型之间选一个；它只是自适应算力的一个特例（预算轴 = 模型档位），而本方向还包括同一模型内的采样数、思考长度、提前退出、验证强度、agent 每轮预算。
- **过度思考治理** 是本方向的一个子问题（事中/事后的停机决策），但本报告同时覆盖「欠思考」与「验证/路由/结构深度」的完整设计空间。

---

## 2. 形式化：把「想多久」变成一个决策问题

### 2.1 预算约束下的期望效用最大化

沿用 AdaCompute 的形式化 [AdaCompute2026]。设输入空间 $\mathcal{X}$ 上有部署分布 $\mathcal{D}$，离散算力档位集合 $\mathcal{B}=\{b_1,\dots,b_K\}$ 按成本递增（如 Best-of-$K$ 的采样数 $\{1,2,4,8,16\}$）。$Acc(x,b)\in[0,1]$ 是输入 $x$ 在档位 $b$ 下的期望效用，$C(b)$ 是该档成本。分配策略 $\pi:\mathcal{X}\to\mathcal{B}$ 在目标平均预算 $B$ 下求解：

$$
V(B):=\max_{\pi}\ \mathbb{E}_{x\sim\mathcal{D}}\big[Acc(x,\pi(x))\big]\quad\text{s.t.}\quad \mathbb{E}_{x\sim\mathcal{D}}\big[C(\pi(x))\big]\le B
$$

这个问题有三个让教科书优化失效的特征：**(i) 黑盒奖励**——$Acc(x,b)$ 没有解析形式，只能跑模型估计；**(ii) 函数型决策变量**——要学的是一个策略函数而非标量；**(iii) 全局耦合**——预算约束把所有输入绑在一起，各自贪心最优在 $B<C(b_K)$ 时不可行。

### 2.2 拉格朗日分解：一个影子价格 λ 解耦全部输入

引入对偶变量 $\lambda\ge 0$（算力的「影子价格」），拉格朗日函数按输入可加而**完全解耦**，每个输入独立求解：

$$
b^\star(x;\lambda)=\arg\max_{b\in\mathcal{B}}\big[Acc(x,b)-\lambda\,C(b)\big]
$$

其经济含义直白：$\lambda$ 是单位算力的价格，每个输入选择「准确率增益减去算力成本」的净价值最大的档位。$\lambda=0$ 时算力免费、全部给满；$\lambda$ 增大时，最容易的题最先退到便宜档。可以证明聚合成本 $\bar C(\lambda)=\frac1N\sum_i C(b^\star(x_i;\lambda))$ 对 $\lambda$ **单调不增**（两两净价值之差是关于 $\lambda$ 斜率为负的仿射函数），因此可用二分搜索精确命中任意目标预算；经验问题（有限个独立离散变量 + 单一耦合约束）还是**零对偶间隙**的，oracle 分配即原约束问题的精确解。

工程上落地为 **Solve-then-Learn 两段式**：离线阶段对 $N\times K$ 种（输入，档位）组合跑模型填出效用表、二分求出 oracle 标签；再训练一个轻量分类器（16 个题面特征 + XGBoost，训练 <1 秒）从廉价特征预测 oracle 档位，在线只增加一次可忽略的分类开销。其模仿遗憾有干净上界：

$$
Reg_\lambda(\hat\pi)\le \bar M\cdot \mathbb{P}\big(\hat\pi(x)\neq \pi^\star_\lambda(x)\big)
$$

即**模仿误差每降低 1 个百分点，任务级遗憾按最坏逐输入差距成比例下降**——把受约束推理归约成了监督分类。实验中该方法在 MATH 上相对均匀分配最高带来 +6.4 分（Qwen2.5-7B），模仿准确率 91–99%，且学到的策略经常用**少于**预算上限的成本达到更高准确率。

### 2.3 更一般的元理性视角：计算的价值

Russell & Wefald 经典元推理（metareasoning）框架把上述问题推广为**信息价值/计算价值（value of computation, VOC）**：在任何时刻，智能体应在「继续思考的期望边际收益」超过「思考的时间成本」时继续，否则立即行动。2024 年的《Rational Metareasoning for LLMs》指出 LLM 的推理调用天然是一连串可定价的计算动作，成本-性能权衡应在**每一步**而非整题层面优化 [RationalMeta2024]。后续 ODAR 进一步用主动推断（active inference）的自由能原理给出原则化停机/路由规则 [ODAR2026]，《Are More Tokens Rational?》则检验「资源理性能否从缩放中自发涌现」，结论是指令微调模型与 RL 推理模型（LRM）在成本-效用理性上行为不同 [MoreTokens2026]。

![图2](diagrams/fig2_optimization.svg)

### 2.4 三个时间尺度的决策

| 决策时机 | 可观测信息 | 代表动作 | 主要风险 |
|---|---|---|---|
| **事前 ex-ante** | 仅题面（长度/嵌入/一次廉价草稿） | 选 effort 档、选强/弱模型、定 BoN 数 | 难度误判，纯题面信号弱 |
| **事中 in-process** | 已生成轨迹的熵、隐状态、答案稳定性、草稿一致性 | 提前停机、继续/回溯、动态加采样 | 信号噪声、误杀有效自我纠错 |
| **事后 ex-post** | 完整草稿/多个候选 | 验证、定向修复、升级模型重算 | 验证成本、验证器被 hack |

三层可以级联：事前粗分流 → 事中监控停机 → 事后只对低置信部分追加算力。第 4 章的分类学沿此展开。

---

## 3. 思想源流：从 ACT 到混合推理模型的十年

![图3](diagrams/fig3_timeline.svg)


自适应算力不是 LLM 时代的发明，它是「**条件计算（conditional computation）**」五十年脉络在推理模型上的最新落点。理解源流能避免把 2025 年的论文误当成全新概念。

### 3.1 前 LLM 时代（2016–2021）：自适应深度与「学会停顿」

- **Graves《Adaptive Computation Time for RNN》(2016)**：为循环网络引入可微的「暂停概率」$p_t$ 与累积概率 $N(t)=\sum_{t'}p_{t'}$，用 ponder cost 正则鼓励更早停机，首次让 RNN 按输入决定计算步数 [GravesACT2016]。
- **BranchyNet (2016)** 与早退网络（early-exit）：在中间层加出口分支，简单样本提前退出，是「同一网络、不同深度」的视觉版。
- **Universal Transformers (2018)**：把 Transformer 的深度从固定改为 ACT 控制的递归步数，符号推理等任务上按例子自适应深度 [UniversalTF2018]。
- **PonderNet (2021)**：把 ACT 的加权平均停机改为几何先验下的概率停机，改善了训练稳定性与泛化 [PonderNet2021]。
- 另一条平行脉络是**条件计算/MoE**（Shazeer 2017 稀疏门控）按 token 选择**宽度**（激活哪些专家）；2024 年的 **Mixture-of-Depths（MoD）** 则按 token 选择**深度**（部分 token 跳过 transformer 块）[MoD2024]。宽度（MoE）与深度（MoD/早退）是条件计算的两个正交轴。

### 3.2 测试时扩展奠基期（2022–2024）：先证明「加算力有用」

- Self-Consistency（2022）、Tree of Thoughts（2023）、Let's Verify Step by Step（2023）分别确立多采样投票、树搜索、过程奖励三条加算力路径；
- **Snell et al.（2024-08）** 首次系统测量两条 TTS 机制（基于稠密 PRM 的搜索 / 基于序列奖励的自适应分布更新），发现**最优策略强烈依赖 prompt 难度**，compute-optimal 分配相对 BoN 提升 >4× 效率，并在 FLOPs 对齐下让小模型击败 14× 大模型 [Snell2024]；
- 同期 Wu et al.《Inference Scaling Laws》(2024-08)、Liu et al.《Can 1B Surpass 405B》(2025-02) 给出推理缩放的经验定律与「小模型 + 大量测试时算力」的边界 [InferSL2024][1B405B2025]；Large Language Monkeys（2024-07）证明重复采样的收益呈幂律、覆盖率随 log(采样数) 线性增长 [Monkeys2024]。

### 3.3 自适应分配元年（2024-10 → 2025）：从「均匀加」到「按需给」

- **2024-10-07 是标志性的一周**：Damani et al.《Learning How Hard to Think》训练边际奖励预测器，在**批量在线**设置中同时驱动自适应 Best-of-$k$ 与强/弱程序路由，在代码、数学、对话上以更低成本匹配或超过均匀计算 [Damani2024]；同周《Rational Metareasoning for LLMs》把它接到经典 VOC 理论 [RationalMeta2024]。
- 2025 年上半年方法爆发：SelfBudgeter 自报预算 + 预算引导 GRPO（2025-05，压缩 61%）[SelfBudgeter2025]；Think in Blocks 先预测「块数」再分块推理（2025-08）[ThinkBlocks2025]；Certainty-Guided Reasoning 周期探测置信度提前终止（2025-09）[CGR2025]；FR-Ponder 在潜空间用 <1M 参数控制器决定停顿（2025-09）[FRPonder2025]；DART 截断蒸馏（2025-11，GSM8K 截断 81.2%）[DARTtrunc2025]；DiffAdapt 发现推理熵的 U 形模式并做免微调三档分流（2025-10）[DiffAdapt2025]。
- **混合推理模型成为产品形态**：Anthropic Claude 3.7 Sonnet（2025-02-24）是官方定义的「首个混合推理模型」，同一模型支持标准与扩展思考两态；OpenAI 在 GPT-5（2025-08-07）把 `reasoning_effort` 做成 minimal/low/medium/high 四档 API 合同；Qwen3（2025-04-29）原生双模并开源思考开关；DeepSeek、GLM、Kimi、MiniMax 同年全部跟进（详见第 8 章）。

### 3.4 2026：收敛、祛魅与「验证的自适应」

进入 2026，方向从「如何省 token」扩展为三件更成熟的事：

1. **Agent 化与多轮化**：预算单位从「每题」细化到「每步/每轮」（Not All Turns Are Equally Hard [NotAllTurns2026]、When Should Agents Think [CrossTurn2026]、Ares [Ares2026]、TrACE [TrACE2026]）；
2. **风险保证与经济学**：Conformal Thinking 用分布无关的保形预测给停机阈值提供风险保证 [ConformalThinking2026]；一系列论文把 effort 当作「信任品（credence good）」做反事实经济学测量 [EffortEcon2026][PriceThinking2026]；
3. **验证侧的自适应**（2026-12 最新集群）：SparseCheck 亚线性验证、CAIR 反例感知影响路由、SemCDCL 冲突回溯，把「省算力」从生成端推进到验证端 [SparseCheck2026][CAIR2026][SemCDCL2026]；
4. **祛魅同步成熟**：「多想不更优」「努力买到的是信心」「努力是天花板而非旋钮」等反事实证据在 2026 年集中出现（第 7 章），方向从乐观的效率叙事进入精细的边界刻画阶段。

---

## 4. 设计空间：三个正交轴的分类学

![图1](diagrams/fig1_taxonomy.svg)


把 2025–2026 数十篇系统放进一张图，需要三个正交轴。

### 4.1 轴一：何时决策（When）——事前 / 事中 / 事后

如 §2.4 表所示。再补充各时机的代表信号与方法：

- **事前**：题面词法/嵌入特征（AdaCompute 的 16 特征 GBM [AdaCompute2026]）、一份廉价草稿的熵（DART 草稿协议 [DARTroute2026]、DiffAdapt [DiffAdapt2025]）、多指标分流器（CoFiCot 综合语义熵、共识可靠度、预测推理深度 [CoFiCot2026]）。
- **事中**：token 概率熵轨迹（DiffAdapt 的 U 形熵 [DiffAdapt2025]）、末层隐状态相位（ROM 检测「生产性→冗余」相变 [ROM2026]）、答案稳定性（Settle 的结束 token [Settle2026]、Attention-State 自适应生成 [StopFurther2026]）、跨 rollout 动作一致率（TrACE [TrACE2026]）。
- **事后**：PRM/验证器打分（What-if 框架的 PRM 统一控制信号 [WhatIf2026]）、反例探针（CAIR [CAIR2026]）、区间验证（SparseCheck [SparseCheck2026]）、失败后升级（Effort Economics 的 low-start-escalate [EffortEcon2026]）。

### 4.2 轴二：控制哪种算力（What lever）

| 杠杆 | 含义 | 代表 |
|---|---|---|
| **思考长度** | 思维链 token 上限 / 何时停 | SelfBudgeter、DART、Settle、ROM、CGR |
| **采样并行度** | Best-of-$N$ 的 N、SC 票数、MCTS 宽度 | Damani 自适应 Bo$k$、Latency-Aware BoN、Adaptive Parallel MCTS |
| **模型/档位** | 强↔弱模型、reasoning_effort 档、思考↔直答 | RouteLLM、DART 草稿路由、Ares、CoordRoute |
| **验证强度** | 逐步验证 vs 抽样 vs 亚线性区间验证 | SparseCheck、CAIR、Learned Heuristics |
| **结构深度** | 经过多少层/多少循环、token 是否跳层 | MoD、TSA、Looped LM halting、ConceptMoE |
| **工具与搜索** | 要不要调工具、检索、换策略 | When to Trust Tools、Meta-Reasoner、ODAR |

### 4.3 轴三：怎样实现（How）——四大机制族

1. **免训练启发式/控制器（training-free）**：不动权重，用熵、一致性、注意力、草稿协议等现成信号做阈值或路由。上线最快、可跨模型迁移（DART 草稿信号在 0.6B–32B 与 API-only 设置通用），但阈值需要标定、信号可能被分布漂移打破。
2. **外挂学习控制器（learned controller）**：训练一个小模型/分类器/隐状态探针预测难度或停机点（Damani 的边际奖励预测器、AdaCompute 的 GBM、ROM 的末层探针、FR-Ponder 的 <1M 潜空间控制器）。控制器与骨干解耦，代价是要采集 oracle 标签或标注轨迹。
3. **RL/偏好训练内生（trained-in）**：通过长度惩罚、预算引导 GRPO、多教师蒸馏、层级偏好优化，让模型自己学会按难度伸缩（SelfBudgeter、e1、ThinkDial、DART 截断、HiPO、Budget-Adaptive Curriculum）。效果最彻底但训练不稳定、对奖励设计敏感。
4. **架构原生（architecture-native）**：把可变深度做进权重——ACT/Universal Transformer、MoD、token 级层门控（TSA）、循环 transformer 的停顿门、单模型多压缩比（ConceptMoE）。省的是**真实 FLOPs 与延迟**而非仅生成 token，但需要重新预训练/改造推理引擎。

### 4.4 轴四（补充）：预算的粒度

请求级（整题一个预算）→ 步级（每个推理步/每次工具调用）→ token 级（每个 token 走几层）→ 轮级（多轮对话/agent 轨迹中哪一轮要想）。粒度越细，理论节省越大，但信用分配与信号噪声也越难；2026 年的前沿正从请求级向步级/轮级与 token 级两端推进。

> **读图方式**：一篇论文 = 在四个轴上各取一个位置。例如 ROM = 事中 × 思考长度 × 外挂学习控制器 × 步级；SparseCheck = 事后 × 验证强度 × 免训练算法 × 步级；ConceptMoE = 事前 × 结构深度 × 架构原生 × 轮级。

---

## 5. 六条技术路线深拆

![图4](diagrams/fig4_techmap.svg)


### 5.1 路线一：事前难度预测与档位/模型路由

**动机**：在花大钱之前先做一次廉价判断。Damani et al. 是这条路线的范式确立者：预测「给定输入与算力预算的奖励分布」$p(r\mid x,b)$，用它同时驱动自适应 Best-of-$k$（动态决定再生成几个候选送给 reranker）与强/弱解码程序路由；其关键设定是**批量在线（batch-online）**——同一批请求共享算力预算，把预算从「注定低收益」的题转移给高收益题，这比逐题独立决策更贴近真实服务 [Damani2024]。

后续工作沿三个方向改进：

- **更原则化的优化**：AdaCompute 用拉格朗日对偶 + 模仿学习给出可证明遗憾界（§2.2），发现指数间隔的档位 $\{1,2,4,8,16\}$ 已近最优——粗档位 $\{1,8,16\}$ 因缺少中间档被迫双峰分配，细到 8 档相对 5 档收益不足 0.1 分 [AdaCompute2026]。ODAR 用主动推断的期望自由能替代手工阈值 [ODAR2026]。
- **更强的事前信号**：单看题面不够，于是先出廉价草稿。**DART（Draft-Agreement Routing）** 先生成两份短草稿：草稿一致就直接回答，不一致则按草稿熵预测思考预算；免训练、免标注、免梯度，在 0.6B–32B、多个模型族与 API-only 设置上通用，思考 token 降 32–73%，奥赛数学最多 +9.0 分、代码执行等价任务最多 +22.5 分 [DARTroute2026]。CoFiCot 用语义熵 + 共识可靠度 + 预测深度三指标粗到细分流，难题进入有状态的上下文感知纠正环 [CoFiCot2026]。
- **从单请求路由到组合预算**：RouteLLM 用偏好数据训练强/弱模型路由器 [RouteLLM2024]，HybridLLM 做质量感知路由 [HybridLLM2024]；但逐请求最优不等于总体最优——**CoordRoute** 指出共享预算下需要「预测-规划-纠正」的协调路由：相对需求预测、前瞻求解（为每个选择计入其算力本可在未来请求上赚得的收益）、生成中纠正，在固定 API 开支/GPU 容量下最大化总体效用 [CoordRoute2026]。《Adaptive LLM Routing under Budget Constraints》则在没有最优查询-模型配对标签的现实约束下做自适应路由 [AdaptiveRoute2025]。

**取舍**：事前路由开销最小，但天花板受限于「难度可从题面/一份草稿预测」的程度；顽石题与响应题在题面可能一模一样，纯事前方法必然误判，需要事中信号兜底。

### 5.2 路线二：事中置信/熵/隐状态监控与提前停机

这是论文最密集、也最反直觉的路线：**模型其实「知道」自己什么时候已经想完了，只是被训练成继续写**。

- **熵信号**：DiffAdapt 在三款模型上发现推理 token 概率熵呈 **U 形**——容易题高熵（模型其实早有把握却在铺陈）、中等题低熵、难题又高熵（真不确定）；容易→中等区间熵降 22–25%，据此免微调分 Easy/Normal/Hard 三策略（不同 prompt/温度/token 上限）[DiffAdapt2025]。
- **隐状态相位**：ROM 证明「生产性推理 → 冗余推理」的转变可从**末层隐状态**解码，且该分离超出位置与词法控制变量的解释力；为每个骨干单独训练的探针在 MATH-500 监督下零样本迁移到四个未见基准，五个骨干 × 五个基准共 25 个设置全部显著缩短，长度降 28–77%（均值 45%），22/25 设置精度持平或更高，端到端延迟降 20–70%，每步检测开销 <0.5% [ROM2026]。
- **答案稳定性**：Settle 不另加探针，而是训练模型自带的「结束推理」token——从完整轨迹中的答案稳定性学习停机，同时用 KL 让其余预测贴近原模型；MATH-500/Qwen3-4B 上 token 减 40%、精度仅降 0.5 分，比「在首次稳定答案处截断后 SFT」多拿 6.16 分，说明**截断示范教学不如让模型自己学停机分数** [Settle2026]。《Stop When Further Reasoning Won't Help》用注意力状态做免训练早退 [StopFurther2026]；CALM 在解码空间做一致性感知 logit 掩码 [CALM2026]。
- **置信周期探测**：CGR 周期性地探测当前推理是否已支撑一个高置信答案，达到阈值即停，否则继续到结束 token 或预算上限 [CGR2025]。
- **结构形态学证据**：《The Shape of Overthinking》在 6000 条 Qwen3-8B AIME 轨迹上标注回溯（backtracking）事件，发现**早期孤立的修复常与正确推理相容，而晚期密集的回溯爆发是失败征兆** [ShapeOver2026]——这为「何时该停、何时该让它自我纠错」提供了可测量的形态学分界。

**取舍**：事中方法最省、最准，但两大风险——(1) 误杀有效自我纠错（早期回溯是有益的）；(2) 置信度校准不良时，高置信可能恰恰是错的（第 7 章）。ROM 类方法用「相位而非单点置信」缓解，Settle 用「稳定性而非置信度」缓解。

### 5.3 路线三：RL/偏好训练把自适应内生进模型

外挂控制器终究是「事后补丁」，第三条路线让自适应成为模型自身的行为。

- **预算自估 + RL**：**SelfBudgeter** 先训练模型根据查询自估所需推理预算（用户还能看到预估时长决定是否继续），再用预算引导 GRPO 在保精度的同时压长度，数学任务平均压缩 61% [SelfBudgeter2025]。**e1（Adaptive Effort Control）** 解决「绝对 token 数需要预知难度」的痛点：训练模型使用「相对当前平均 CoT 长度的比例」作为目标，用户在推理时用一个连续努力参数即可调节成本-精度，无需按数据集/阶段调超参 [e12025]。
- **可控档位的开源复现**：**ThinkDial** 是首个复现 gpt-oss 式离散档位（高/中/低三态）的开源端到端配方，让开源模型也能无缝切换推理体制 [ThinkDial2025]。
- **蒸馏简洁推理**：**DART（截断版）** 从强模型蒸馏简洁推理模式、插值出连续的推理风格谱、并精选兼顾正确性与紧凑性的训练数据，让模型学会「何时停止思考」；DeepSeek-R1-Distill-Qwen-7B 在 GSM8K 上截断 81.2%、算力效率 5.33× [DARTtrunc2025]。《Correct, Concise and Complete》用 SFT + 多阶段训练同时治过度与欠思考 [CCC2026]。
- **偏好优化与课程**：HiPO 用层级偏好优化对多步解答的子区段给出细粒度反馈（整段 DPO 粒度太粗）[HiPO2026]；Budget-Adaptive Curriculum 按难度调度预算课程，避免易题过度、难题欠思考 [BudgetCurr2026]；《Difficulty-aware RL》把过度思考归因于后训练奖励诱导的生成偏好，从奖励侧治理 [DiffRL2026]；Dynamic Rollout Editing 则把过度思考表述为 GRPO 的**信用分配问题**而非解码停机问题——在 rollout 中正确答案出现后的 token 不应分得信用 [RolloutEdit2026]。
- **训练范式之争（2026-11 最新）**：《Rethinking Reasoning Effort Training》系统对比 RL 与在策略蒸馏（OPD）：**长度惩罚 RL 能可靠压缩单一策略（AIME25 思考量 −70% 不掉点），但联合训练多档位时会把档位坍缩；多教师 OPD 能分开档位却压不动长度**——压缩与分档由不同信号支配，需要分工 [RethinkEffort2026]。
- **免 RL 的权重编辑**：**StratEdit** 抽取与长度耦合的方向，对不到 0.3% 的权重做校准更新，零推理开销、无需答案、无需 RL，就把思考长度砍 57%，易题答后回溯从 14–20 次降到约 4 次，并自发拉开易/难题长度比（3.0×→4.2–4.3×）；仅从数学题提取的编辑还迁移到逻辑与非数学任务，35B MoE 上盲测 MATH 反升 +10.1 分 [StratEdit2026]。

**取舍**：内生训练最彻底、推理时零额外开销，但 RL 长度惩罚容易误伤难题（与「分档」目标冲突）、奖励黑客风险高，且每个骨干都要重训；权重编辑类方法的跨域迁移性仍需更多独立复现。

### 5.4 路线四：架构原生的自适应深度

真正的 FLOPs/延迟节省要求「少算的 token 真的少过几层」，而非生成后截断。

- 从 ACT 的暂停概率 [GravesACT2016]、Universal Transformers 的递归深度 [UniversalTF2018]、PonderNet 的几何停机 [PonderNet2021]，到 **Mixture-of-Depths** 让部分 token 跳过整个 transformer 块 [MoD2024]，形成「按 token 分配深度」的架构谱系。
- 2026 年的进展集中在**可学习 token 路由与循环骨干**：Token-Selective Attention（TSA）在残差更新上挂一个两层 MLP 连续停顿门，端到端可微、仅增 1.7% 参数 [TSA2026]；循环 LM 方向解决了 Ouro 模型「每层循环都要独立 KV cache 导致动态深度无法兑现」的工程问题 [DynamicLooped2026]，并诊断了停顿门「既选退出状态、又加权逐深度损失」的角色纠缠 [LoopDiag2026]；后训练循环 transformer 被研究能否改善「输出越长准确率越高」的 TTS 斜率 [AdaLoopTTS2026]；球面不动点推理器（SFPRM）把循环停机放到单位超球面上以解耦缩放与相对范数停机 [SFPRM2026]。
- **单模型多预算**是面向多轮场景的新形态：**Multi-Ratio ConceptMoE** 在一个共享骨干内同时支持 2/4/8 三种 token→概念压缩比，跨轮可自由切换而无需像「在独立模型间路由」那样重建历史状态；三种固定模式在 6/6 对比中胜过算力匹配的 MoE 基线 [ConceptMoE2026]。
- **安全副作用**：token 级跳层并非免费午餐。**SafeDepth** 发现现有 token 级自适应推理模型的有害回答率高于参考骨干，且安全效应取决于跳过哪些层、在什么位置跳——把执行选择与安全对齐联合设计是必需的 [SafeDepth2026]。
- 与 System-1 决策模型的连接也很有意思：把 LLM 改造成 System-1 决策头时，决策信息集中在中间层，**最后 6 层可直接移除而不损失**，说明「决策需要多深」本身是可自适应的 [SystemOne2026]；而《A Token Is Not a Unit of Difficulty》提醒 token 不是难度的稳定单位——不同语言分词器把一个词切成不同片数，早退策略会因此把预算花在词内错误的位置上，自适应计算必须与分词联合审视 [TokenNotUnit2026]。

**取舍**：架构原生是唯一能省真实 FLOPs 的路线，但要改预训练/推理引擎、有安全与 KV-cache 工程障碍，短期内更多以 MoD、概念压缩等形式落地在新模型设计中。

### 5.5 路线五：验证的自适应——稀疏错误假设与亚线性验证

长推理轨迹让「逐步验证」本身成为新的成本中心。2026 年的一个关键转折是：**失败轨迹通常只有少数错误转移，而不是处处皆错**（稀疏错误假设）。这让验证也可以按需分配。

- **SparseCheck（2026-12-03）**：把长轨迹切成区间，查询黑盒「区间验证器」，只对判定含错的区间二分细分、只重生成局部窗口并保留可信检查点；每次区间判定是一次**序贯概率比检验（SPRT）**，在验证器有噪声时仍能控制漏报/幻觉错误的概率。对含 $k$ 个错步的 $T$ 步轨迹，只需 $O(k\log(T/k))$ 次区间判定而非 $T$ 次原子检查 [SparseCheck2026]。
- **CAIR（Counterexample-Aware Influence Routing，2026-12-03）**：把草稿表示为有向主张 DAG，同时估计每个主张「出错的概率」与「出错后对下游的影响」，把有限验证预算路由到「每 token 期望错误削减最大」的主张；不问模型某步「看起来对不对」，而是**定向生成反例探针**，失败则触发局部回滚与重算 [CAIR2026]。
- **SemCDCL（2026-12-03）**：借鉴 SAT 求解的 CDCL（冲突驱动子句学习）：每步声明所依赖的先前主张，验证失败时提取最小冲突集、学习一条阻止语义等价组合的 nogood，并**回溯（backjump）到最近的相关决策**而非简单重启，nogood 可跨题复用 [SemCDCL2026]。
- **验证成本受限的一般框架**：《Learned Heurics over Categorical Structure》研究「验证调用预算」应如何在中间状态间分配，用结构化移动接口上的确定性可行性门控 + 学习型状态距离/残差排序做选择性验证 [LearnedHeur2026]；《What If We Allocate TTC Adaptively?》把 PRM 作为统一控制信号，在每次迭代内用步级 PRM 分数引导剪枝与展开 [WhatIf2026]。
- **搜索层面的负向早退**：Adaptive Parallel MCTS 指出正向早退（顺利时提前结束）对「搜索在无意义地继续」无效，提出**负向早退**剪去无产出轨迹，并把回收的算力自适应再分配给并发搜索，集成进 vLLM 显著压低 p99 延迟 [AdaptivePMCTS2026]。
- **延迟也是成本**：Latency-Aware Adaptive BoN 指出在线服务中延迟随负载变化，固定阈值会在生成快时花得太少、慢时花得太多；它用「首批奖励 + 首批延迟」联合决定是否抽第二批及批量大小，阈值随延迟递减而无需显式测量服务器负载 [LatencyBoN2026]。

**取舍**：验证自适应的收益建立在「错误稀疏 + 验证器可靠」两个假设上；验证器本身会被 reward hacking（见知识库 RLVR 报告），SPRT 类方法的价值正在于对验证器噪声给出显式错误率控制。

### 5.6 路线六：Agent 多轮场景——每步/每轮的预算与元推理

Agent 把决策从「每题一次」拉长到「一条轨迹上几十上百次」，预算问题发生质变。

- **不是每一轮都同等难**：《Not All Turns Are Equally Hard》把多轮推理形式化为**序列算力分配问题**，针对多轮的序列依赖分配思考预算（单轮方法会忽略前轮推理对后轮的持续支撑）[NotAllTurns2026]。《When Should Agents Think?》进一步指出**先前轮次产生的推理可以继续支撑后续动作**，无需每轮重新深思，并用跨轮估计在不依赖昂贵生成式信号的情况下判断「既有推理何时仍然够用」 [CrossTurn2026]。
- **步级 effort 选择**：Ares 为 agent 的每一步在 high/medium/low 间选择——复杂网页导航用高 effort、点开目标链接这类简单动作用低 effort；静态低档显著掉点、随机选档省不下钱，学习型步级选择才能两全 [Ares2026]。TrACE 用 rollout 间动作一致率作为**免费的**步级信号：高一致立即提交、低一致追加采样，无学习组件、无外部验证器、无人工标签 [TrACE2026]。
- **元推理 harness**：《Thinking Before Thinking》提出 agentic meta-reasoning——把「在哪些部分上继续、要不要推倒重来、何时停止」做成显式的结构化推理过程，由 worker 与 meta-reasoner 分工 [MetaThinking2026]；Meta-Reasoner 在多步推理中动态引导回溯与策略切换 [MetaReasoner2025]；Cognitive Demand Steering 用前瞻的认知需求信号替代粗糙的回溯式奖励 [CogDemand2026]；《Don't Overthink, Don't Underthink》强调 agentic 工作流中推理需求是**动态演化**的，固定预算、事前难度估计、激活空间干预在完整 agent 场景下都会失效 [DontOverUnder2026]。
- **具身/实时控制**：机器人「边动边规划」面临深思-反应权衡——规划器运行期间机器人必须执行一段开环动作块，动作块越长规划越好但反馈越稀疏；Learning Robot Metareasoning 让机器人**学习自适应动作承诺时长** [RobotMeta2026]；VLA-ATTC 用相对动作 critic 给视觉-语言-动作模型加自适应测试时算力 [VLAATTC2026]；ELASTIC 研究生成式控制策略在「串行（更多去噪步）× 并行（采样更多候选动作）」两轴上如何弹性分配 TTC [ELASTIC2026]。
- **工具信任与领域特化**：《When to Trust Tools?》让模型自适应决定何时调用工具、何时相信自身推理 [TrustTools2026]；AdaThink-Med 面向医疗、CA-SQL 面向 Text-to-SQL 做难度感知预算 [AdaThinkMed2025][CASQL2026]；TwiSTAR 在推荐系统里实现「快思考/慢思考再行动」 [TwiSTAR2026]。

---

## 6. 理论视角：资源理性、元推理与分布无关保证

### 6.1 资源理性（Resource Rationality）

人类认知被认为是「在计算约束下最大化效用」的资源理性系统。把 LLM 推理缩放放进该框架，《Are More Tokens Rational?》发现：指令微调模型靠显式生成长推理、LRM 靠 RL 自行发现推理路径，二者在没有显式计算成本奖励时，**资源理性并不会自动从缩放中涌现**——这解释了为什么需要显式的预算/惩罚信号 [MoreTokens2026]。《Rational Metareasoning for LLMs》则直接论证：LLM 的每一步推理都应按「计算的价值 > 计算的成本」来调度 [RationalMeta2024]。

### 6.2 难度-努力的经验缩放与临界复杂度

《Reasoning Effort and Problem Complexity》用有线性时间精确解、可无限放大的 Tents 谜题做受控实验，发现**推理努力只随问题规模增长到某个临界复杂度，超过后努力不再增长甚至下降**——当前模型的推理-难度映射存在逻辑连贯性上限 [EffortComplex2025]。医学领域的大规模研究（Qwen3 1.7B–235B、DeepSeek-R1 1.5B–70B，15 个数据集，预算从零到无限）则拟合出**准确率关于思考预算的对数缩放关系**，为「给多少预算」提供了可预测的经验曲线 [MedBudget2025]。

### 6.3 分布无关的风险保证：保形预测派上用场

阈值类方法最大的问题是「这个阈值在新分布上还成立吗」。**Conformal Thinking** 用保形预测（conformal prediction）的分布无关风险控制，从校准集同时确定「提前停止的上阈值」与「判定不可解、预先止损的下阈值」，在用户给定风险目标下保证停机的错误率，并可在多个预算准则中选计算最省的退出机制 [ConformalThinking2026]。更一般的《Adaptive Computation with Conformal Certification》把保形认证推广到自适应计算 [ConformalCert2026]，Selection-Safe Conformal Early Exit 则研究自适应深度下的覆盖率保证。这一脉给了生产环境最需要的东西：**对停机决策的可证明风险上界，而非经验平均**。

### 6.4 优化与控制论根基

除 §2 的拉格朗日对偶与模仿遗憾界外，2026 年还出现：把早退建立在最优控制/turnpike 理论上的尝试 [OptControlExit2026]；把循环推理器的停机放到球面不动点框架以获得稳定性 [SFPRM2026]；以及把「是否继续」建模成背包约束下的上下文老虎机（bandits with knapsacks）——AdaCompute 的相关工作明确连接了预算分类、选择性预测与背包老虎机三条经典脉络 [AdaCompute2026]。

---

## 7. 祛魅：关于「多想一会儿」的七个反常识证据

这一方向在 2026 年最重要的成熟标志，是从「加算力万能」转向精细的边界审计。以下证据均来自对照/反事实实验，写作时已逐一核对原文。

1. **边际收益递减且会转负——过度思考真实存在。** 《When More Thinking Hurts》系统测量额外推理 token 的边际效用：高预算段回报大幅递减，且延长推理与「放弃先前正确答案」相关；最优思考长度随难度而异，均匀分配次优，中等预算停机可大幅省算力而精度相当 [WhenMoreHurts2026]。

2. **答对之后继续想，可能把对的改错——「有害过度思考」独立于「啰嗦」。** 《Thinking Past the Answer》用 prefix 级轨迹评估器发现：模型到达正确答案后，继续推理并非精炼而是偏离；早停能砍掉最多 50% 的冗长，**却治不住有害过度思考**，偏离主要由逻辑漂移与（多模态中的）视觉重新解释驱动，且该现象在纯文本基准同样成立 [ThinkingPast2026]。

3. **89% 的失败是「思维陷阱」：早期错误承诺锁死后续。** 《Thinking Traps in Long CoT》在 DAPO-MATH 失败子集上发现 89% 属于 prefix-dominant deadlock——一旦早期承诺错误，后续反思、换路、验证都无法纠正根错误；这意味着「无差别追加算力」对这类失败完全无效，需要的是陷阱感知的自适应重启 [ThinkingTraps2026]。

4. **更努力买到的是信心，不是正确。** 十个前沿模型在三个多模态购物决策基准上的实验：加大 effort **不显著**提升选择质量，却**显著**抬高自报置信度；各档努力下模型普遍校准不良，且错误高度共享（一个模型错，多个模型在同一题错、甚至选同一个错误商品）[HarderConf2026]。

5. **更长思考不消除认知偏差。** 六类偏差（锚定、框架、损失厌恶、承诺升级、可得性、确认）×四个模型族的剂量-反应研究：推理模型与配对的非推理兄弟相比，提高思考天花板并未如双过程理论预言般削弱偏差；锚定是唯一呈人类方向的偏差（d=1.89），其余五种中有四种在七个模型里方向相反；一句「作答前重述锚点」的指令做到了再多思考也没做到的事 [LongRoad2026]。

6. **effort 是「天花板」而不是「旋钮」。** 《Effort as Ceiling, Not Dial》在 GPT-OSS-20B/120B、三档努力、六个认知任务上发现：思考长度与人类反应时的对齐在各档努力下保持不变（贝叶斯因子倾向零假设），操纵检验表明 effort 参数设定的是**长度上限**而非连续调制认知投入——把它当作「思考深度旋钮」是一种误用 [EffortCeiling2026]。

7. **日常任务用最低档就够，且「低起步、失败再升级」严格占优。** GPT-5.6 两档模型做 14 个日常办公任务（840 次运行，含诱导使用违禁工具的规则陷阱）：低档与最高档规则遵循率相同（均未违规），低档省约 43% 输出 token、20% 时间 [LowEffort2026]。而跨专有/开源模型 × 四基准的反事实测量显示：高 effort 下 agent 更多自检、更多搜索，但轨迹变长未必改变结果；**「最低档起步 + 可验证失败后升级」在所有模型与基准上持平或优于固定最高档，多数专有模型上成本更低** [EffortEcon2026]。编程场景的观察性研究也发现：是 reasoning effort（而非工具数量）买来首次成功率 [EffortFirstTry2026]，但提示词措辞本身就能诱发不必要的推理与验证开销 [PromptWaste2026]。

**补充的两条「经济学」证据**：(a) reasoning effort 是一种**信任品（credence good）**——买家看到结果却无法判断所购算力的边际价值，这使档位选择天然需要外部反事实评测 [EffortEcon2026]；(b) 同名档位是**模型特定的 API 合同**，一次对 Sonnet 5「显式高档 vs 省略档位」的注册配对对照（30 道 AIME 2026、每题 5 次）显示显式高档每次调用平均多花 \$0.01031，且合同包含请求/实际服务模型、档位条款、输出轨、产品、prompt、价目表等多个维度——跨模型比较「high 档」没有意义 [PriceThinking2026]。
---

## 8. 产业落地：八家厂商的 reasoning effort 矩阵

![图5](diagrams/fig5_architecture.svg)


学术论文的「自适应算力」在产业界以「思考开关 + effort 档位 + 思考预算」三种 API 形态落地。以下信息全部来自厂商官方文档/博客（2026-12-04 前可访问版本），云平台转述单独标注；**注意同名档位在不同模型间语义不可迁移**（见 §7 证据 7b）。

| 厂商 / 模型 | 形态 | 开关 | 档位 / 预算参数 | 官方文档中的默认与自适应行为 |
|---|---|---|---|---|
| **OpenAI o1/o3** | 纯推理模型 | 隐藏原始 CoT，仅返回摘要 | o1 系列有限 effort 控制 | 官方明确性能随训练算力与测试时算力两条曲线提升；o1 2024 AIME 74.4%/64 票 83.3% [OpenAI-o1] |
| **OpenAI GPT-5 系列** | API 纯推理模型（gpt-5/mini/nano） | — | `reasoning_effort`: **minimal/low/medium/high 四档**；独立 `verbosity` 控输出长度 | 上下文 400K、推理+输出上限 128K；high 档 SWE-bench Verified 74.9%，相比 o3 high 输出 token −22%、工具调用 −45% [OpenAI-GPT5] |
| **Anthropic Claude 3.7 Sonnet** | **官方定义的首个混合推理模型**，标准/扩展思考同一模型 | API 选模式 | 思考 token 预算，最高 **128K**；思考 token 计入输出按同价收费 | SWE-bench Verified 无脚手架 pass@1 63.7%、高计算配置 70.3% [Claude37] |
| **Google Gemini 2.5** | 思考模型，思考能力集成至全系列 | 思考可开关（第三方实测预算 0 / 24,576 token，**非官方措辞**） | 官方参数页（AI Studio `thinkingBudget`）本次调研时连接超时，**具体取值不标为官方口径** | 官方确认响应前内部推理、支持 1M 上下文（2M 规划中）、SWE-Bench Verified 自定义配置 63.8% [Gemini25] |
| **阿里 Qwen3** | 原生思考/非思考双模，Dense 版 Apache-2.0 | `enable_thinking=true/false`、对话内 `/think`、`/no_think` | `thinking_budget` 平滑控制思考 token 上限 | 后训练四阶段（长 CoT 冷启动→推理 RL→思考模式融合→通用 RL）；预训练 36T token [Qwen3]；技术报告 arXiv:2505.09388 [Qwen3TR] |
| **DeepSeek** | 思考默认开启 | `thinking.type` / `extra_body` | OpenAI 兼容 `reasoning_effort: low/high/max`；Anthropic 兼容 `none/low/high/max` | 默认 high；思考模式下温度等采样参数不生效但不报错；CoT 经 `reasoning_content` 返回；工具调用须完整回传历史推理 [DeepSeekAPI] |
| **智谱 GLM-4.5 系列** | 混合推理 Agent MoE（4.5：3550 亿总参/320 亿激活） | `thinking.type: enabled/disabled` | `reasoning_effort`（GLM-5.2+，最多 7 档：max/xhigh/high/medium/low/minimal/none） | **GLM-4.5 等默认开启动态思考，官方明确按简单/中等/困难三类任务自动分配思考算力**；GLM-5.4/5.3 等新旗舰强制思考、不再支持关闭 [GLM45][GLMThinking] |
| **Moonshot Kimi K2 Thinking / K3** | K2 Thinking 定位「Thinking Agent」，原生边思考边调工具 | K3.1 Pro/K3 始终推理，不支持 `thinking` 参数 | K3.1 Pro 顶层 `reasoning_effort: low/high/max`，**默认 max** | 多轮/工具调用须原样回传完整 `reasoning_content`；建议 `max_tokens≥16000`、温度固定 1.0 [KimiK2T][KimiEffort] |
| **MiniMax M2** | **交错思维链（Interleaved Thinking）**：推理与工具调用交替、多轮保留思考状态 | 经 `reasoning_details` / `thinking_blocks` 交互 | 专门参数页未取得正文（侧栏入口已指向更新的 M3/M4） | 官方称保留完整思考状态相对丢弃状态在 SWE-Bench Verified、Tau²、BrowseComp、GAIA、xBench 均提升；正与 OpenRouter/Ollama/Cline 推进跨平台交错思考标准（**市场排名数据为厂商自述**）[MiniMaxM2] |

**横向观察**：

1. **三种形态收敛中**：纯推理模型（o 系列/GPT-5 API）、双模式混合模型（Claude 3.7/Qwen3/GLM）、交错思考 agent（K2 Thinking/M2）。GLM 文档甚至显示新旗舰在**取消关闭思考的能力**（传 disabled 报错），但同时把 effort 档位越分越细（最多 7 档）——「能不能不想」与「想多少」正在解耦。
2. **国产文档对「按难度自动分配」表述最直白**：智谱明确写出简单/中等/困难三档自动分配；阿里云百炼文档（云平台口径）显示平台侧已在做混合思考的默认策略管理（qwen-plus/flash 默认不开思考，Qwen3.5+ 多数默认开），并披露关闭思考可降总耗时 60–75% [AlibabaDS]。
3. **思考状态的多轮保留成为新接口契约**：DeepSeek、Kimi、MiniMax 的文档都强调工具调用/多轮场景必须原样回传历史推理块，否则可能报错或掉性能——「思考」从一次性输出变成了有状态的会话资源，这与学术界 Not All Turns/Cross-Turn 的发现一致。
4. **成本结构改变**：思考 token 按输出价计费（Claude 明确两模式同价、思考计入输出），使得「自适应分配」直接对应真金白银；这也是 effort 经济学论文（§7）兴起的产业背景。

> ⚠️ 口径纪律：本节只采信厂商官方域名文档/博客。第三方流传的「GPT-5 有 90% 查询走快速路径」「某模型路由实时训练」等说法均无官方文档支撑，不予采信；Google 的动态思考具体参数因官方页超时未取证，明确标注。

---

## 9. 评测方法学：怎样才算「省了且没变差」

自适应算力领域最大的可复现性陷阱，是「省了 token」与「没掉点」很难同时严格证明。综合多篇论文的实验设计，给出评测规范。

### 9.1 必须对齐的三件事

1. **算力对齐（compute-matched），而非只比同一模型**：报告 Pareto 前沿（准确率-成本曲线），在相同平均预算下比较自适应 vs 均匀分配，而不是只挑一个甜点档。AdaCompute 给出的标准做法是在密集预算网格 $B\in[1,16]$ 上画整条前沿 [AdaCompute2026]。
2. **成本口径要完整**：token 数 ≠ 端到端成本。Prompt-Induced Waste 研究强调成本 = prompt 语义 × effort × harness 策略 × 模型 × 难度 × 工具使用 × 上下文管理 × 提供商计费的联合函数 [PromptWaste2026]；Latency-Aware BoN 进一步要求把**延迟（随负载变化）**计入成本 [LatencyBoN2026]；agent 场景还要算工具调用与轮次数。
3. **反事实测量**：effort 的边际价值是信任品，必须对同一题跑多档 effort 做配对对照（counterfactual），单看一次成功运行无法判断高档是否必要 [EffortEcon2026]。注册式配对对照（registered paired contrast）是更严格的形式 [PriceThinking2026]。

### 9.2 过度思考的两层度量必须分开

- **冗长型过度思考（verbose overthinking）**：答案已对但继续写，早停可省最多 50% token；
- **有害型过度思考（harmful overthinking）**：答案已对后被改错。早停治前者不治后者，必须用 **prefix 级轨迹评估**（在每个前缀处探测答案）分别度量 [ThinkingPast2026]。
- 辅助形态学指标：回溯爆发（backtracking bursts）的位置与密度——早期孤立修复多为良性，晚期密集爆发预示失败 [ShapeOver2026]；「结论守恒但承诺漂移」也是识别有害过度思考的信号 [ConservedVerdicts2026]。

### 9.3 难度分层与四类原型报告

按单样本准确率或题目自带难度分级报告收益（MATH Level 2/3/4），验证倒 U 形：Level 3 从 $b=1$ 到 $b=16$ 增益最大（+7.2–8.5 分），Level 4 增益最小（+2.7–4.3）[AdaCompute2026]。只报整体平均会掩盖「预算从容易/顽石题转移给响应题」的核心机制。

### 9.4 风险保证与校准

- 停机阈值类方法应报告**保形风险保证**（在用户给定错误率目标下的覆盖率），而非仅经验错误率 [ConformalThinking2026]；
- 报告置信度校准（ECE/可靠性图）：因为加 effort 会系统性抬高置信度却不提升正确率，单看模型自报置信会得出错误结论 [HarderConf2026]；
- 熵轨迹形状本身可预测推理可靠性，可作为免标注诊断 [EntropyShape2026]。

### 9.5 安全评测不可省

自适应深度/跳层改变了安全对齐：token 级自适应模型有害回答率可能高于骨干，需按跳过的层与位置做红队评测 [SafeDepth2026]；流式推理还需深度-时间联合防护（ADTGuard）[ADTGuard2026]。更隐蔽的是**对抗性过度思考**——攻击者可诱导模型超长思考实施 DoS：层级遗传算法黑盒 DoS [GeneticDoS2026]、LVLM 机器人系统的过度思考减速攻击 [SlowdownAtk2026] 都已被证明可行，自适应控制器本身成为攻击面，必须设硬性预算上限与异常长度检测。

### 9.6 跨模型/跨规模泛化测试

好的免训练信号应跨规模、跨模型族、跨 API-only 设置成立（DART 草稿一致性在 0.6B–32B 验证 [DARTroute2026]；ROM 探针为每个骨干单独训练后零样本迁移到未见基准 [ROM2026]）。评测时应显式区分「同分布 hold-out」「跨模型族迁移」「API 黑盒迁移」三档难度。

---

## 10. 开放问题与 18 条落地 Checklist

### 10.1 开放问题

1. **顽石题的识别与处置**：倒 U 形右端（多少算力都不对的题）目前只能事后识别；事前/事中如何及早判定「此题不值得继续」并优雅弃权/转人工，仍无可靠解——它与响应题在题面几乎不可分。
2. **难度信号的理论极限**：纯题面分类器的天花板在哪？信息论上，难度需要多少计算才能估计（估计难度本身也要花算力）？「元推理的算力」如何计入预算尚缺系统研究。
3. **置信度与正确性脱钩**：既然加努力只买信心，停机控制器若依赖模型自报置信必然失效；如何获得校准的、不随 effort 膨胀的停机信号（ROM 式隐状态相位、Settle 式答案稳定性）是核心方向。
4. **多档位训练的信号分工**：RL 压缩长度但坍缩档位、OPD 分开档位但压不动长度 [RethinkEffort2026]——能否在一个目标里同时得到「可分档 + 可压缩」？
5. **Agent 长轨迹的预算信用分配**：哪一步的深思对最终成功贡献最大？跨轮推理复用（一次思考支撑多步动作）如何定价？与长程信用分配（HCAPO/AgentPRM 等，见知识库 long-horizon 报告）的结合刚起步。
6. **验证器不可信时的自适应验证**：SPRT 控制了验证器噪声，但验证器被 reward hacking 时（RLVR 报告四大失效之一）亚线性验证可能漏掉系统性错误；验证预算分配与对抗性验证需要联合设计。
7. **架构原生路线的工程化**：动态深度需要 KV-cache、调度器、批处理全部感知可变深度（Ouro 的教训 [DynamicLooped2026]）；连续 batching 下「不同请求走不同层数」的吞吐收益建模仍不清晰。
8. **安全与效率的联合优化**：跳层改变安全行为 [SafeDepth2026]、过度思考可被武器化 [GeneticDoS2026]，自适应算力需要「安全感知的预算策略」而非事后补丁。
9. **统一基准缺失**：各论文用不同模型/数据集/成本口径，难以横向比较；社区需要一个同时报告 Pareto 前沿、风险保证、校准、延迟、安全的标准基准（2511.10788 综述已在呼吁 [AdaptSurvey2025]）。

### 10.2 工程落地 Checklist

**A. 决策与建模**
1. 先测你自己工作负载的 $Acc(x,b)$ 曲线：抽样 200–500 条真实请求，跑 $\{1,2,4,8,16\}$ 档，确认四类原型占比与倒 U 形是否成立，再决定是否值得上自适应。
2. 明确优化目标与成本口径：平均 token？P50/P99 延迟？API 费用？工具调用次数？多目标时用拉格朗日影子价格 $\lambda$ 做单旋钮，而非手调一堆阈值。
3. 区分请求级/步级/轮级/ token 级预算粒度：单轮问答从请求级起步；多轮 agent 必须做到步级/轮级。

**B. 控制器实现**
4. 上线顺序：免训练草稿一致性/熵信号（DART、DiffAdapt）→ 外挂轻量分类器/探针（AdaCompute GBM、ROM）→ 内生训练（SelfBudgeter/e1）→ 架构改造；先用前两者拿到 70% 收益再考虑重投入。
5. 事前路由不要用题面长度等单一启发式；至少用非线性分类器 + 多特征，或先出一份廉价草稿再判。
6. 档位数用指数间隔（2 的幂），3–5 档足够；粗于 3 档损失明显，细于 5–8 档收益递减。
7. 事中停机优先用「答案稳定性/隐状态相位」而非自报置信度；务必保留早期良性自我纠错窗口，避免一刀切早退。
8. 所有停机/路由决策设**硬预算上限**与异常长度熔断，防对抗性过度思考 DoS。

**C. 评测与上线**
9. 算力对齐比较：在相同平均预算下画准确率-成本 Pareto 前沿，不用单点对比。
10. 分别度量冗长型与有害型过度思考（prefix 级轨迹评估），早停策略必须证明不增加后者。
11. 按难度分层报告收益，确认预算确实从容易/顽石题流向了中间响应带。
12. 用反事实/配对对照评估每档 effort 的真实边际价值；默认策略采用「低起步 + 可验证失败后升级」而非固定高档。
13. 报告延迟（含 p99）与吞吐，不只 token；在线服务引入延迟感知的批量决策。
14. 停机阈值用校准集做保形风险控制，给出错误率上界；定期在新分布上重新校准。
15. 做安全红队：跳层/早退是否提高有害回答率、是否可被诱导超长思考；安全关键路径可强制走固定深度。

**D. 运营与治理**
16. 把 reasoning effort 当作「模型特定合同」管理：在配置里记录模型版本 + 档位 + 价目 + 日期，不跨模型复用档位假设；升级模型时重新标定。
17. 多轮/工具调用完整回传思考块并校验提供商契约（DeepSeek/Kimi/MiniMax 均有此要求），否则可能静默掉点或报错。
18. 建立预算可观测性：按请求类型、难度桶、档位分布、升级率、停机原因、每类成本出报表；异常升级率本身也是难度分布漂移的监控指标。

---

## 11. 与知识库相邻话题的边界

本报告与 knowledge-base `models/` 已有 41 个话题去重后选定，边界如下：

- **test-time-scaling（测试时扩展）**：该报告回答「为什么加测试时算力、有哪些加法（CoT/SC/ToT/搜索）、过度思考如何治理」，是**能力轴**；本报告是其**调度层**，回答「总预算约束下这一次/这一步给多少」，并把过度思考作为七条祛魅证据之一而非主题。两者是「发动机 vs 油门控制」的关系。
- **inference-optimization（推理优化）**：量化/KV cache/投机解码/PD 分离让**每个 token 更便宜**（供给侧效率）；本方向决定**生成多少 token、走多深**（需求侧效率）。正交可叠加，如 Latency-Aware BoN 需感知服务器负载。
- **llm-rl-algorithms / rlvr / agentic-rl**：提供 GRPO、长度惩罚、信用分配等**训练算法**；本报告把它们用作「把自适应内生进模型」的实现手段（SelfBudgeter 的预算引导 GRPO、Dynamic Rollout Editing 的信用分配），主题是算力分配而非算法本身。
- **llm-routing（草稿，尚未入库）**：跨强/弱模型路由只是本报告 §5.1 的一个特例（杠杆 = 模型档位）；本报告还覆盖思考长度、采样并行度、验证强度、结构深度、agent 每轮预算共六种杠杆。
- **post-training / continued-pretraining**：训练阶段话题；本报告聚焦推理/部署阶段，仅在 §5.3 讨论「为自适应而做的后训练」。
- **linear-attention / moe-architecture / sparse-attention / diffusion-language-models**：架构话题；MoD、循环 LM halting、块扩散的自适应解码在本报告中作为「架构原生路线」的实例出现，不展开架构本身。
- **long-horizon-agents / agent-harness / context-engineering / multi-agent-systems / coding-agents / web-agent**：Agent 系统话题；本报告只在 §5.6 讨论其**步级/轮级预算分配**子问题。
- **self-improving-ai / test-time-intelligence**：部署期权重/状态更新；本报告不更新任何持久状态，每次决策独立（控制器可外挂但属推理时）。
- **formal-theorem-proving**：其 Proof Agent 的 edit–check–revise 与本报告验证自适应（§5.5）思想相通，但领域与对象不同。

---

## 12. 参考文献

> 全部 arXiv 编号于 2026-12-04 经 `https://arxiv.org/abs/<id>` 摘要页逐一核实标题与日期（共 105 篇，0 错号；调研中另发现并纠正了 4 个二手资料常见错号：Universal Transformers 应为 1807.03819、Damani 应为 2410.04707、医学思考预算应为 2508.12140、Adaptive Reasoning Executor 应为 2510.13214）。厂商信源均为官方域名页面。

### 12.1 奠基与形式化

- [Snell2024] Snell C., Lee J., Xu K., Kumar A. **Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters.** arXiv:2408.03314, 2024-08-06. https://arxiv.org/abs/2408.03314
- [Damani2024] Damani M., Shenfeld I., Peng H., Agrawal A., Andreas J. **Learning How Hard to Think: Input-Adaptive Allocation of LM Computation.** arXiv:2410.04707, 2024-10-07. https://arxiv.org/abs/2410.04707
- [RationalMeta2024] Raparthy A. C., et al. **Rational Metareasoning for Large Language Models.** arXiv:2410.05563, 2024-10-07. https://arxiv.org/abs/2410.05563
- [AdaCompute2026] Zhai Z., Li B., Xiao B., Li M., Wang X. **Adaptive Test-Time Compute Allocation for Reasoning LLMs via Constrained Policy Optimization.** arXiv:2604.14853, 2026-04-16. https://arxiv.org/abs/2604.14853
- [WhatIf2026] **What If We Allocate Test-Time Compute Adaptively?** arXiv:2602.01070, 2026-02-01. https://arxiv.org/abs/2602.01070
- [LearnedHeur2026] **Adaptive Test-Time Compute Allocation via Learned Heuristics over Categorical Structure.** arXiv:2602.03975, 2026-02-03. https://arxiv.org/abs/2602.03975
- [EvolvingIC2026] **Adaptive Test-Time Compute Allocation with Evolving In-Context Demonstrations.** arXiv:2604.21018, 2026-04-22. https://arxiv.org/abs/2604.21018
- [BlockDiff2026] **Adaptive Test-Time Compute Allocation for Block Diffusion Language Models in Complex Reasoning.** arXiv:2602.09555, 2026-02-10. https://arxiv.org/abs/2602.09555
- [ODAR2026] **ODAR: Principled Adaptive Routing for LLM Reasoning via Active Inference.** arXiv:2602.23681, 2026-02-27. https://arxiv.org/abs/2602.23681
- [MoreTokens2026] **Are More Tokens Rational? Inference-Time Scaling in Language Models as Adaptive Resource Rationality.** arXiv:2602.10329, 2026-02-10. https://arxiv.org/abs/2602.10329
- [InferSL2024] Wu Y., Sun Z., Li S., Welleck S., Yang Y. **Inference Scaling Laws: An Empirical Analysis of Compute-Optimal Inference for Problem-Solving with LLMs.** arXiv:2408.00724, 2024-08-01. https://arxiv.org/abs/2408.00724
- [1B405B2025] Liu R., et al. **Can 1B LLM Surpass 405B LLM? Rethinking Compute-Optimal Test-Time Scaling.** arXiv:2502.06703, 2025-02-10. https://arxiv.org/abs/2502.06703
- [Monkeys2024] Brown B., Juravsky J., Ehrlich R., Clark Q., Le Q. V., Ré C., Roelofs A. **Large Language Monkeys: Scaling Inference Compute with Repeated Sampling.** arXiv:2407.21787, 2024-07-31. https://arxiv.org/abs/2407.21787
- [TTSSurvey2025] Zhang Q., et al. **A Survey on Test-Time Scaling in Large Language Models: What, How, Where, and How Well?** arXiv:2503.24235, 2025-03-31. https://arxiv.org/abs/2503.24235
- [AdaptSurvey2025] **From Efficiency to Adaptivity: A Deeper Look at Adaptive Reasoning in Large Language Models（综述）.** arXiv:2511.10788, 2025-11-13. https://arxiv.org/abs/2511.10788
- [EffortComplex2025] **Reasoning Effort and Problem Complexity: A Scaling Analysis in LLMs.** arXiv:2503.15113, 2025-03-19. https://arxiv.org/abs/2503.15113
- [MedBudget2025] **Exploring Efficiency Frontiers of Thinking Budget in Medical Reasoning: Scaling Laws between Computational Resources and Reasoning Quality.** arXiv:2508.12140, 2025-08-16. https://arxiv.org/abs/2508.12140
- [TokenEffLaw2025] **A Scaling Law for Token Efficiency in LLM Fine-Tuning Under Fixed Compute Budgets.** arXiv:2505.06150, 2025-05-09. https://arxiv.org/abs/2505.06150

### 12.2 条件计算思想源流（架构原生）

- [GravesACT2016] Graves A. **Adaptive Computation Time for Recurrent Neural Networks.** arXiv:1603.08983, 2016-03-29. https://arxiv.org/abs/1603.08983
- [UniversalTF2018] Dehghani M., et al. **Universal Transformers.** arXiv:1807.03819, 2018-07-10. https://arxiv.org/abs/1807.03819
- [PonderNet2021] Banino A., et al. **PonderNet: Learning to Ponder.** arXiv:2107.05407, 2021-07-12. https://arxiv.org/abs/2107.05407
- [MoD2024] Raparthy A. C., et al. **Mixture-of-Depths: Dynamically Allocating Compute in Transformer-Based Language Models.** arXiv:2404.02258, 2024-04-02. https://arxiv.org/abs/2404.02258
- [TSA2026] **Adaptive Computation Depth via Learned Token Routing in Transformers（Token-Selective Attention）.** arXiv:2605.05222, 2026-04-18. https://arxiv.org/abs/2605.05222
- [DynamicLooped2026] **Enabling Dynamic Computation in Looped LMs.** arXiv:2610.09013, 2026-10-06. https://arxiv.org/abs/2610.09013
- [LoopDiag2026] **Adaptive Depth in Looped Transformers: Diagnosing Learned Halting Gates and Trajectory Readouts.** arXiv:2607.20519, 2026-07-08. https://arxiv.org/abs/2607.20519
- [AdaLoopTTS2026] **Improving Test-Time Scaling with Adaptive Looped Transformers.** arXiv:2609.35748, 2026-09-28. https://arxiv.org/abs/2609.35748
- [SFPRM2026] **Spherical Fixed-Point Reasoners: Adaptive Loop Halting on the Hypersphere.** arXiv:2610.25646, 2026-10-19. https://arxiv.org/abs/2610.25646
- [ConceptMoE2026] **One Model, Multiple Compute Budgets: Multi-Ratio ConceptMoE for Flexible Compute Across Turns.** arXiv:2610.14074, 2026-10-08. https://arxiv.org/abs/2610.14074
- [SafeDepth2026] **SafeDepth: Safety-Aware Token-Level Adaptive Computation.** arXiv:2610.00815, 2026-09-30. https://arxiv.org/abs/2610.00815
- [SystemOne2026] **From Large Language Models to Efficient System One Models via Adaptive Computation.** arXiv:2611.16321, 2026-11-12. https://arxiv.org/abs/2611.16321
- [TokenNotUnit2026] **A Token Is Not a Unit of Difficulty: Segmentation Controls Where Adaptive Computation Goes Inside a Word.** arXiv:2611.00983, 2026-10-31. https://arxiv.org/abs/2611.00983
- [OptControlExit2026] **Towards an Optimal Control Foundation of Early Exits – Turnpikes and ResNets.** arXiv:2611.05120, 2026-11-03. https://arxiv.org/abs/2611.05120
- [ConformalCert2026] **Adaptive Computation with Conformal Certification.** arXiv:2610.19189, 2026-10-13. https://arxiv.org/abs/2610.19189

### 12.3 事前路由与档位/模型选择

- [RouteLLM2024] Ong I., et al. **RouteLLM: Learning to Route LLMs with Preference Data.** arXiv:2406.18665, 2024-06-26. https://arxiv.org/abs/2406.18665
- [HybridLLM2024] Ding D., et al. **HybridLLM: Cost-Efficient and Quality-Aware Query Routing.** arXiv:2404.14618, 2024-04-22. https://arxiv.org/abs/2404.14618
- [AdaptiveRoute2025] Panda P., et al. **Adaptive LLM Routing under Budget Constraints.** arXiv:2508.21141, 2025-08-28. https://arxiv.org/abs/2508.21141
- [RouterBench2024] Hu Q. J., et al. **RouterBench: A Benchmark for Multi-LLM Routing System.** arXiv:2403.12031, 2024-03-18. https://arxiv.org/abs/2403.12031
- [FrugalGPT2023] Chen L., Zaharia M., Zou J. **FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance.** arXiv:2305.05176, 2023-05-09. https://arxiv.org/abs/2305.05176
- [CoordRoute2026] **CoordRoute: Coordinated Multi-Model Routing for Maximum Compute-Budget Utility.** arXiv:2611.34161, 2026-11-25. https://arxiv.org/abs/2611.34161
- [DARTroute2026] **DART: Draft-Agreement Routing for Training-Free Adaptive Thinking Budgets in Hybrid Reasoning Models.** arXiv:2606.23181, 2026-06-22. https://arxiv.org/abs/2606.23181 （代码 https://github.com/js-lee-AI/DART）
- [CoFiCot2026] **Not All Queries Need Deep Thought: CoFiCot for Adaptive Coarse-to-fine Stateful Refinement.** arXiv:2603.08251, 2026-03-09. https://arxiv.org/abs/2603.08251
- [DiffAdapt2025] **DiffAdapt: Difficulty-Adaptive Reasoning for Token-Efficient LLM Inference.** arXiv:2510.19669, 2025-10-22. https://arxiv.org/abs/2510.19669
- [LatencyBoN2026] **Latency-Aware Adaptive Best-of-$N$.** arXiv:2611.07453, 2026-11-05. https://arxiv.org/abs/2611.07453
- [AdaptivePMCTS2026] **Adaptive Parallel Monte Carlo Tree Search for Efficient Test-time Compute Scaling.** arXiv:2604.00510, 2026-04-01. https://arxiv.org/abs/2604.00510

### 12.4 事中监控与提前停机

- [SelfBudgeter2025] **SelfBudgeter: Adaptive Token Allocation for Efficient LLM Reasoning.** arXiv:2505.11274, 2025-05-16. https://arxiv.org/abs/2505.11274
- [CGR2025] **Certainty-Guided Reasoning in Large Language Models: A Dynamic Thinking Budget Approach.** arXiv:2509.07820, 2025-09-09. https://arxiv.org/abs/2509.07820
- [FRPonder2025] **Learning to Ponder: Adaptive Reasoning in Latent Space（FR-Ponder）.** arXiv:2509.24238, 2025-09-29. https://arxiv.org/abs/2509.24238
- [ROM2026] **ROM: Real-time Overthinking Mitigation via Streaming Detection and Intervention.** arXiv:2603.22016, 2026-03-23. https://arxiv.org/abs/2603.22016 （代码 https://github.com/SaFo-Lab/ROM）
- [Settle2026] **Settle: Learning When to Stop Reasoning.** arXiv:2609.38997, 2026-09-30. https://arxiv.org/abs/2609.38997
- [StopFurther2026] **Stop When Further Reasoning Won't Help: Attention-State Adaptive Generation in Reasoning Models.** arXiv:2606.15070, 2026-06-13. https://arxiv.org/abs/2606.15070
- [CALM2026] **CALM: Consistency-Aware Logit Masking in Decoding Space for Mitigating Overthinking of Large Reasoning Models.** arXiv:2610.25908, 2026-10-19. https://arxiv.org/abs/2610.25908
- [ShapeOver2026] **The Shape of Overthinking: Backtracking Bursts in Long Reasoning Traces.** arXiv:2605.27965, 2026-05-27. https://arxiv.org/abs/2605.27965
- [GoGI2025] **Adaptive GoGI-Skip: Coupling Goal-Gradient Importance with Dynamic Uncertainty for Efficient Reasoning.** arXiv:2505.08392, 2025-05-13. https://arxiv.org/abs/2505.08392
- [EntropyShape2026] **Entropy Trajectory Shape Predicts LLM Reasoning Reliability: A Diagnostic Study of Uncertainty Dynamics in Chain-of-Thought.** arXiv:2603.18940, 2026-03-19. https://arxiv.org/abs/2603.18940
- [ParetoStop2026] **Constructing Pareto Frontiers of Optimal Reasoning Termination Methods for Overthinking in Reasoning Models.** arXiv:2610.13570, 2026-10-09. https://arxiv.org/abs/2610.13570

### 12.5 训练派：RL / 蒸馏 / 偏好优化 / 权重编辑

- [e12025] **e1: Learning Adaptive Control of Reasoning Effort（Adaptive Effort Control）.** arXiv:2510.27042, 2025-10-30. https://arxiv.org/abs/2510.27042
- [ThinkDial2025] **ThinkDial: An Open Recipe for Controlling Reasoning Effort in Large Language Models.** arXiv:2508.18773, 2025-08-26. https://arxiv.org/abs/2508.18773
- [DARTtrunc2025] **DART: Difficulty-Adaptive Reasoning Truncation for Efficient Large Language Models.** arXiv:2511.01170, 2025-11-03. https://arxiv.org/abs/2511.01170
- [ThinkBlocks2025] **Think in Blocks: Adaptive Reasoning from Direct Response to Deep Reasoning.** arXiv:2508.15507, 2025-08-21. https://arxiv.org/abs/2508.15507
- [SynAdapt2025] **SynAdapt: Learning Adaptive Reasoning in Large Language Models via Synthetic Continuous Chain-of-Thought.** arXiv:2508.00574, 2025-08-01. https://arxiv.org/abs/2508.00574
- [CCC2026] **Correct, Concise and Complete: Multi-stage Training For Adaptive Reasoning.** arXiv:2601.02972, 2026-01-06. https://arxiv.org/abs/2601.02972
- [HiPO2026] **HiPO: Hierarchical Preference Optimization for Adaptive Reasoning in LLMs.** arXiv:2604.20140, 2026-04-22. https://arxiv.org/abs/2604.20140
- [BudgetCurr2026] **Avoiding Overthinking and Underthinking: Curriculum-Aware Budget Scheduling for LLMs.** arXiv:2604.19780, 2026-03-29. https://arxiv.org/abs/2604.19780
- [DiffRL2026] **Mitigating Overthinking in Large Reasoning Models via Difficulty-aware Reinforcement Learning.** arXiv:2601.21418, 2026-01-29. https://arxiv.org/abs/2601.21418
- [RolloutEdit2026] **Dynamic Rollout Editing for Reducing Overthinking in RL-Trained Reasoning Models.** arXiv:2606.17890, 2026-06-16. https://arxiv.org/abs/2606.17890
- [RethinkEffort2026] **Rethinking Reasoning Effort Training in Large Language Models: On-Policy Distillation or Reinforcement Learning?** arXiv:2611.32131, 2026-11-24. https://arxiv.org/abs/2611.32131
- [StratEdit2026] **StratEdit: Curing Overthinking via 0.3% Weight Edits Without RL.** arXiv:2612.04220, 2026-12-02. https://arxiv.org/abs/2612.04220
- [ThinkRight2025] **Think Right: Learning to Mitigate Under-Over Thinking via Adaptive, Attentive Compression.** arXiv:2510.01581, 2025-10-02. https://arxiv.org/abs/2510.01581
- [AdaR2025] **AdaR: A Framework for Equipping LLMs with Adaptive Reasoning.** arXiv:2510.04617, 2025-10-06. https://arxiv.org/abs/2510.04617

### 12.6 验证的自适应与稀疏错误

- [SparseCheck2026] **SparseCheck: Sublinear Verification and Targeted Repair for Long Language-Model Reasoning Traces.** arXiv:2612.05417, 2026-12-03. https://arxiv.org/abs/2612.05417
- [CAIR2026] **Counterexample-Aware Influence Routing for Budgeted LLM Reasoning.** arXiv:2612.05356, 2026-12-03. https://arxiv.org/abs/2612.05356
- [SemCDCL2026] **SemCDCL: Conflict-Driven Semantic Backjumping for Efficient Language Model Reasoning.** arXiv:2612.05374, 2026-12-03. https://arxiv.org/abs/2612.05374
- [ConformalThinking2026] **Conformal Thinking: Risk Control for Reasoning on a Compute Budget.** arXiv:2602.03814, 2026-02-03. https://arxiv.org/abs/2602.03814
- [ReasonOnlyNeeded2026] **Reason Only When Needed: Efficient Generative Reward Modeling via Model-Internal Uncertainty.** arXiv:2604.10072, 2026-04-11. https://arxiv.org/abs/2604.10072

### 12.7 Agent 多轮、元推理与领域特化

- [NotAllTurns2026] **Not All Turns Are Equally Hard: Adaptive Thinking Budgets For Efficient Multi-Turn Reasoning in Agents.** arXiv:2604.05164, 2026-04-06. https://arxiv.org/abs/2604.05164
- [CrossTurn2026] **When Should Agents Think? Adaptive Reasoning via Cross-Turn Estimation.** arXiv:2610.12061, 2026-10-08. https://arxiv.org/abs/2610.12061
- [Ares2026] **Ares: Adaptive Reasoning Effort Selection for Efficient LLM Agents.** arXiv:2603.07915, 2026-03-09. https://arxiv.org/abs/2603.07915
- [TrACE2026] **Don't Overthink It: Inter-Rollout Action Agreement as a Free Adaptive-Compute Signal for LLM Agents.** arXiv:2604.08369, 2026-04-09. https://arxiv.org/abs/2604.08369
- [DontOverUnder2026] **Don't Overthink, Don't Underthink: Toward Adaptive Reasoning in Agentic AI.** arXiv:2608.26442, 2026-08-26. https://arxiv.org/abs/2608.26442
- [MetaThinking2026] **Thinking Before Thinking: Scaling Agentic Inference Through Meta-Reasoning.** arXiv:2609.38147, 2026-09-29. https://arxiv.org/abs/2609.38147
- [MetaReasoner2025] **Meta-Reasoner: Dynamic Guidance for Optimized Inference-time Reasoning in Large Language Models.** arXiv:2502.19918, 2025-02-27. https://arxiv.org/abs/2502.19918
- [MRP2024] **Meta Reasoning for Large Language Models.** arXiv:2406.11698, 2024-06-17. https://arxiv.org/abs/2406.11698
- [CogDemand2026] **Cognitive Demand Steering for Adaptive Meta-Reasoning in Large Language Models.** arXiv:2608.01319, 2026-08-02. https://arxiv.org/abs/2608.01319
- [RobotMeta2026] **Learning Robot Metareasoning: Adaptive Computation Budgets for Real-Time Control.** arXiv:2610.23662, 2026-10-16. https://arxiv.org/abs/2610.23662
- [VLAATTC2026] **VLA-ATTC: Adaptive Test-Time Compute for VLA Models with Relative Action Critic Model.** arXiv:2605.01194, 2026-05-02. https://arxiv.org/abs/2605.01194
- [ELASTIC2026] **ELASTIC: Efficiently Learning to Adaptively Scale Test-Time Compute for Generative Control Policies.** arXiv:2606.31132, 2026-06-30. https://arxiv.org/abs/2606.31132
- [TrustTools2026] **When to Trust Tools? Adaptive Tool Trust Calibration For Tool-Integrated Math Reasoning.** arXiv:2604.08281, 2026-04-09. https://arxiv.org/abs/2604.08281
- [AdaThinkMed2025] **AdaThink-Med: Optimizing Inference-Time Compute for Medical Reasoning via Uncertainty Quantification.** arXiv:2509.24560, 2025-09-29. https://arxiv.org/abs/2509.24560
- [CASQL2026] **CA-SQL: Complexity-Aware Inference Time Reasoning for Text-to-SQL via Exploration and Compute Budget Allocation.** arXiv:2605.08057, 2026-05-08. https://arxiv.org/abs/2605.08057
- [TwiSTAR2026] **TwiSTAR: Think Fast, Think Slow, Then Act — Generative Recommendation with Adaptive Reasoning.** arXiv:2605.11553, 2026-05-12. https://arxiv.org/abs/2605.11553
- [ThinkingTraps2026] **Thinking Traps in Long Chain-of-Thought: A Measurable Study and Trap-Aware Adaptive Restart.** arXiv:2601.11940, 2026-01-17. https://arxiv.org/abs/2601.11940

### 12.8 祛魅、努力经济学与认知科学审计

- [WhenMoreHurts2026] **When More Thinking Hurts: Overthinking in LLM Test-Time Compute Scaling.** arXiv:2604.10739, 2026-04-12. https://arxiv.org/abs/2604.10739
- [ThinkingPast2026] Caldarella S., et al. **Thinking Past the Answer: Evaluating Harmful Overthinking in Large Reasoning Models.** arXiv:2606.02835, 2026-06-01. https://arxiv.org/abs/2606.02835 （项目页 https://simonecaldarella.github.io/thinking-past-the-answer）
- [HarderConf2026] **Thinking Harder Doesn't Lead to Better Choices: Reasoning Effort Increases the Confidence but Not the Correctness of LLM Shopping Agents.** arXiv:2611.22033, 2026-11-17. https://arxiv.org/abs/2611.22033
- [LongRoad2026] **The Long Road to the Same Answer: Cognitive Bias Under Escalating Reasoning Budgets in Large Language Models.** arXiv:2610.10049, 2026-10-07. https://arxiv.org/abs/2610.10049
- [EffortCeiling2026] **Effort as Ceiling, Not Dial: Reasoning Budget Does Not Modulate Cognitive Cost Alignment Between Humans and Large Reasoning Models.** arXiv:2605.16938, 2026-05-16. https://arxiv.org/abs/2605.16938
- [EffortEcon2026] **What Effort Level Should I Choose? On the Economics of Reasoning Effort in LLM Agents.** arXiv:2610.34491, 2026-10-25. https://arxiv.org/abs/2610.34491
- [PriceThinking2026] **The Price of Thinking: Reasoning Effort as a Model-Specific API Contract.** arXiv:2608.16956, 2026-08-16. https://arxiv.org/abs/2608.16956
- [LowEffort2026] **Low Reasoning Effort Is Enough for Routine Office Work by Language-Model Agents.** arXiv:2608.03169, 2026-08-04. https://arxiv.org/abs/2608.03169
- [EffortFirstTry2026] **Reasoning Effort, Not Tool Access, Buys First-Try Reliability in Agentic Code Generation: An Observational Study.** arXiv:2607.02436, 2026-07-02. https://arxiv.org/abs/2607.02436
- [PromptWaste2026] **Prompt-Induced Waste in Coding Agents: Reasoning, Effort, Harness Design, and End-to-End Cost.** arXiv:2608.01347, 2026-08-02. https://arxiv.org/abs/2608.01347
- [BudgetNotAll2025] **Increasing the Thinking Budget is Not All You Need.** arXiv:2512.19585, 2025-12-22. https://arxiv.org/abs/2512.19585
- [HigherEffortVerif2026] **Higher Reasoning Effort Improves Reference Verifiability and Changes Reasoning Summaries in GPT-5.5.** arXiv:2610.34212, 2026-10-25. https://arxiv.org/abs/2610.34212
- [SCScoring2026] **The Impact of LLM Self-Consistency and Reasoning Effort on Automated Scoring Accuracy and Cost.** arXiv:2604.26954, 2026-04-03. https://arxiv.org/abs/2604.26954
- [ConservedVerdicts2026] **Conserved Verdicts, Drifting Commitments: Identifying Harmful Overthinking.** arXiv:2611.21946, 2026-11-16. https://arxiv.org/abs/2611.21946
- [OverthinkOneStep2026] **Are We Overthinking One-Step Generation?** arXiv:2610.20331, 2026-10-14. https://arxiv.org/abs/2610.20331
- [SegmentCredit2026] **Know When to Stop: Segment-Level Credit Assignment for Reducing Overthinking.** arXiv:2607.00482, 2026-07-01. https://arxiv.org/abs/2607.00482
- [AdaptiveExecutor2025] **Adaptive Reasoning Executor: A Collaborative Agent System for Efficient Reasoning.** arXiv:2510.13214, 2025-10-15. https://arxiv.org/abs/2510.13214

### 12.9 安全：自适应算力的攻击面

- [GeneticDoS2026] **Inducing Overthink: Hierarchical Genetic Algorithm-based DoS Attack on Black-Box Large Language Reasoning Models.** arXiv:2605.13338, 2026-05-13. https://arxiv.org/abs/2605.13338
- [SlowdownAtk2026] **Overthink-Triggered Slowdown Attacks on LVLM-Based Robotic Systems.** arXiv:2607.01518, 2026-07-01. https://arxiv.org/abs/2607.01518
- [ADTGuard2026] **ADTGuard: Adaptive Depth-Time Safeguard for Streaming Inference in Large Language Models.** arXiv:2610.36574, 2026-10-27. https://arxiv.org/abs/2610.36574
- [EffortHacking2025] **Is It Thinking or Cheating? Detecting Implicit Reward Hacking by Measuring Reasoning Effort.** arXiv:2510.01367, 2025-10-01. https://arxiv.org/abs/2510.01367

### 12.10 厂商与产业一手信源（官方域名，2026-12-04 核验可达性）

1. [OpenAI-o1] OpenAI. *Learning to Reason with LLMs*（o1 系统卡/发布博客，2024-09-12）. https://openai.com/index/learning-to-reason-with-llms/
2. [OpenAI-GPT5] OpenAI. *Introducing GPT-5 for Developers*（2025-08-07，reasoning_effort 四档/400K 上下文/SWE-bench 74.9%）. https://openai.com/index/introducing-gpt-5-for-developers/
3. [Claude37] Anthropic. *Claude 3.7 Sonnet: Our First Hybrid Reasoning Model*（2025-02-24）. https://www.anthropic.com/news/claude-3-7-sonnet
4. [Gemini25] Google DeepMind. *Gemini 2.5 Model Thinking Updates*（2025-03-25）. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-model-thinking-updates-march-2025/
5. [Qwen3] Qwen Team. *Qwen3: Think Deeper, Act Faster*（2025-04-29，enable_thinking / thinking_budget / 四阶段后训练）. https://qwenlm.github.io/blog/qwen3/
6. [Qwen3TR] Qwen Team. *Qwen3 Technical Report*. arXiv:2505.09388. https://arxiv.org/abs/2505.09388
7. [DeepSeekAPI] DeepSeek. *Thinking Mode API 文档*（reasoning_effort low/high/max、reasoning_content）. https://api-docs.deepseek.com/guides/thinking_mode/
8. [GLM45] 智谱 AI. *GLM-4.5 模型文档*（3550 亿总参/320 亿激活、动态思考三档自动分配）. https://docs.bigmodel.cn/cn/guide/models/text/glm-4.5
9. [GLMThinking] 智谱 AI. *深度思考能力文档*（thinking.type、reasoning_effort 七档、新旗舰强制思考）. https://docs.bigmodel.cn/cn/guide/capabilities/thinking.md
10. [KimiK2T] Moonshot AI. *Kimi K2 Thinking: A Thinking Agent*（2025-11-06，边思考边调工具）. https://platform.kimi.com/blog/posts/k2-think
11. [KimiEffort] Moonshot AI. *推理强度文档*（kimi-k3.1-pro：low/high/max，默认 max，2026-12-03 修改）. https://platform.kimi.com/docs/guide/use-reasoning-effort
12. Moonshot AI. *思考模型使用文档*（K3 始终推理、reasoning_content 回传契约）. https://platform.kimi.com/docs/guide/use-thinking-models
13. [MiniMaxM2] MiniMax. *M2：交错思维链（Interleaved Thinking）发布*（2025-11-03，市场数据为厂商自述）. https://www.minimax.cn/news/
14. [AlibabaDS] 阿里云 Model Studio. *深度思考（Deep Thinking）文档*（混合/仅思考模式、thinking_budget、preserve_thinking、60–75% 耗时数据；**云平台口径**，页面 2026-12-04 更新）. https://www.alibabacloud.com/help/en/model-studio/deep-thinking

---

> **复用提示**：本报告全部论文元数据与摘要存档于同目录 `sources/verified.json` 与 `sources/abstracts.json`，核实脚本为 `sources/fetch_abs.py`（105 篇逐一抓 `arxiv.org/abs` 摘要页），可复跑审计。报告中的「论文口径」数字请以原文为准；产业功能与价格可能随版本变化，落地前请重新核对官方文档。
