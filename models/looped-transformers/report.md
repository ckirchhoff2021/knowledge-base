# 循环 Transformer 前沿技术报告：把深度做成一个运行时旋钮

> **Looped Transformers / Recurrent-Depth Models：权重共享深度、迭代隐空间推理与推理时扩展的第四条路线**
>
> 报告日期：2026-12-21　|　语料：116 篇 arXiv 论文逐一核实编号/标题/日期（0 错号）+ 一手厂商博客与代码仓
>
> 关键词：Looped Transformer、Recurrent Depth、Weight Sharing、Latent Reasoning、Test-Time Compute、Ouro、GLM-5.4、Mixture-of-Loops、自适应深度、KV Cache、投机解码

---

## 摘要

2026 年下半年，大模型架构研究中出现了一个密度骤增的新方向：**循环 Transformer（Looped Transformer，又称 recurrent-depth / weight-tied model）**——让同一组（或一个）Transformer 块在一次前向中被反复执行多次，用**共享参数换取任意展开深度**。它把"网络有多深"从训练期的静态超参数变成了**推理期可调的计算旋钮**：同一个检查点可以跑 1 次循环当快模型用，也可以跑 8 次、32 次当深推理模型用。

这不是一个全新想法：Universal Transformer（2018）、PonderNet（2021）、Giannou et al. 的可计算性理论（2023）早已埋下种子。但 2025 年 2 月同周四篇论文（**Ouro** [15]、**RINS** [17]、**Saunshi latent thoughts** [9]、**loop-aligned CoT** [40]）把它从"小模型玩具"推进到"十亿级预训练 + 推理时扩展"层面；2026 年 11 月，**智谱 GLM-5.4 成为第一个以循环架构为主干的商业旗舰模型**（750B 规模、28 层循环两次、官方称达到 2T–3T 参数模型的智能水平）[W1]；同月出现首篇系统综述 [7] 与 Mixture-of-Loops Transformer（MoLT）[28]；12 月 arXiv 单月相关论文超过 35 篇，覆盖训练配方、稳定性、KV 压缩、投机解码、MoE、扩散语言模型、VLA/机器人/自动驾驶/视觉/科学计算。本报告基于 116 篇逐一核实的论文，回答四个问题：

1. **循环到底买到了什么？** 表达力理论给出"深度可替代参数但有折扣"的清晰刻画：iso-depth 缩放定律测得"多一次循环 ≈ 0.46 次独立参数块"（φ = 0.46）[19]；k 层循环 L 次在算法任务上逼近 kL 层非循环模型 [9]；但从零训练的稠密循环模型在同等算力下仍追不上非循环模型，**稀疏层（MoE）是循环能规模化的关键前提** [20]。
2. **怎么训才稳？** 残差爆炸/损失尖峰是循环模型的核心病灶，2026 年已形成系统疗法：把循环视为残差流上的非线性时变动力系统并做稳定性约束（Parcae）[18]、DeepNorm 式残差缩放（DeepLoop）[22]、门控渐进写回（DeltaLoop、GLM-5.4）、随机停顿课程 [23]、LoopRes 跨循环注意力残差 [24]，以及"改造预训练模型而非从零训练"的主流路线 [24][25]。
3. **推理成本怎么收回来？** 朴素循环让解码延迟和 KV 缓存随循环数线性膨胀，2026 年下半年出现一整套专用推理工程：循环间 KV 共享/压缩（LLA、Shared Token Latents、SinkLoop）、自投机解码流水线（LoopSpec/LoopMax/LoopFlash）、连续深度批处理（CDB）、prefill 早退（LoopExit）、NPU 无损加速（LoopTransX），MoLT 甚至做到循环模型延迟与非循环模型持平（996.6ms vs 1000.6ms）[28]。
4. **它和已有路线是什么关系？** 循环是与**线性注意力/SSM 正交**的架构轴（不替换注意力，只绑定深度权重），是**隐式 CoT / latent reasoning** 的一种结构性实现（推理发生在隐状态而非 token 空间），也是 test-time compute 在"token 数、模型大小"之外的**深度轴**。一个反直觉的安全发现：把循环数砍半，模型能力只损失约 11%，有害请求遵从率却从 3.8% 飙到 27.4%——**安全对齐深度比能力更"吃"循环** [63]。

我们的判断：循环 Transformer 已在 2026Q4 跨过"论文概念 → 旗舰架构"的门槛，但还远未收敛——循环数的回报边界、训练稳定性、动态深度调度的系统支持、与 MoE/扩散/多模态的组合，都是 2027 年的开放战场。

---

## 目录

0. 为什么是现在：一个旧想法的二次爆发
1. 定义与边界：什么是循环 Transformer
2. 表达力理论：循环买到了多少深度
3. 训练：从零预训练、改造与三条稳定性主线
4. 推理系统：KV、投机解码与自适应深度的工程化
5. 工业旗舰拆解：GLM-5.4 与 MoLT
6. 跨域扩散：MoE、扩散语言模型与视觉/机器人/科学
7. 机理、评测与安全祛魅
8. 开放问题与 2027 展望
9. 结论
- 参考文献（113 编号 / 116 篇 arXiv + 6 项一手网源）
- 附录 A：信源纪律与核实方法
- 附录 B：与知识库既有报告的关系

---

## 0. 为什么是现在：一个旧想法的二次爆发

### 0.1 热度信号：三条独立信源同时指向

本报告的选题来自 2026-12-21 对三类信源的交叉扫描，三者独立指向同一方向：

- **Hacker News 社区热度**：智谱 GLM-5.4 发布帖《GLM-5.4: Toward generalized coding with our first loop transformer》在 11 月 23 日登上 HN 并获 1191 分、637 条讨论 [W2]；12 月 20 日，《Mixture-of-Loops Transformer》论文在发布次日登上 HN 首页 [W3]。
- **arXiv 提交密度**：以 "looped transformer / loop transformer" 检索，arXiv 总命中约 284 篇；其中 2026 年 11 月单月 25+ 篇、12 月（截至 18 日）35+ 篇，且出现明确的**综述论文**（11 月 26 日 [7]）与**元分析/综述**（Azizi et al. 2026，被 [7] 引用）。一个研究方向从"散落论文"走向"有人写综述"，通常意味着范式成型。
- **工业落地**：GLM-5.4 是首个把循环块放进 750B 规模旗舰的商用模型 [W1]；同期开源生态出现 Ouro [15]、Huginn（32 循环，见 [61][63]）、recAMPLIFY（蛋白质，见 [66]）等预训练检查点，以及 Grayblock-AI、asherk7/Ouroboros 等多个训练框架仓。

作为对照，同一周 HN 上的另一架构热点 Mistral 5（Nano/Flash，HN 1691 分）经 Sebastian Raschka 的架构笔记核实走的是**动态稀疏注意力（DSA）+ 512 专家 MoE** 路线，**并不使用循环** [W5]——这恰好说明循环深度是当前旗舰架构分化中一条独立、且仅 GLM 选择的技术路线。

![fig2](diagrams/fig2-timeline.html)

### 0.2 为什么旧想法突然成立

标准 Transformer 固定每层只执行一次、深度等于层数 [1]；Universal Transformer 在 2018 年就提出了"权重共享 + 自适应计算时间"[2]，但此后八年循环深度长期停留在小模型与合成任务层面。2025–2026 年的二次爆发由四股力量共同促成：

1. **推理时计算（test-time compute）成为主战场**。o1/R1 之后，行业默认"推理可以靠多生成 token（显式 CoT）来扩展"，但 token 式扩展有上下文窗口成本、语言可表达性限制和输出延迟问题。循环提供了**在隐空间里多算**的选项——Ouro 明确把动机表述为"不需要专门训练数据、小上下文窗口即可工作、能捕捉难以用语言表达的推理类型" [15]。
2. **内存墙比算力更贵**。在端侧与长上下文场景，权重内存/KV 内存是硬约束，而循环用一份物理参数支撑任意逻辑深度，天然是"参数效率"工具。Hyperloop [35]、LT² [34]、LoopTransX [49] 都明确以端侧/内存受限部署为第一动机。
3. **理论结果兑现**。2023 年 Giannou et al. 证明循环 Transformer 可以以对数深度模拟多层 Transformer、等价于可编程计算机 [5]；2025 年 Saunshi et al. 给出"很多推理问题需要大深度但不需要很多参数"的构造性结果 [9]。这给了工程界"深度可以与参数解耦"的理论信心。
4. **训练与推理工程在 2026 年被补齐**。早期循环模型从零训练不稳定、KV 随循环翻倍、无法用 vLLM 批处理；2026 年 4–12 月密集出现的稳定性配方（Parcae/DeepLoop/LoopRes）、KV 共享方案、连续深度批处理 [44] 和自投机解码 [45][46]，把这些拦路虎逐一搬开。GLM-5.4 官方博客直言："从零训练的循环模型在同等预训练算力下仍落后于非循环模型"，因此他们选择**改造已预训练基座 + 继续训练**的路线 [W1]——这是工程上对八年教训的直接回应。

### 0.3 与知识库已有报告的边界

本知识库已覆盖 44 个 models 话题，循环 Transformer 仅在其中四处作为**侧写**出现，均非专题：

- `adaptive-compute/`：把 looped LM 的停机门作为"自适应算力"六路线之一侧引了 4 篇（Ouro 动态计算修复 [43]、停机门诊断 [91]、自适应循环 TTS [93]、球面不动点停机 [92]），关注的是"这一次给多少算力"的调度问题；
- `moe-architecture/`：用 2 篇（Looped MoE 缩放定律 [57]、SMELT [58]）说明"专家被循环复用"；
- `latent-cot/` 与 `test-time-scaling/`：把循环深度列为 latent reasoning / TTS 的一种机制。

本报告首次把循环 Transformer 作为**独立架构范式**处理，覆盖其表达力理论、训练稳定性、推理系统、工业旗舰、跨域扩散与安全评测全链路，并显式划清与三条相邻路线的界限（见 §1.4）。

---

## 1. 定义与边界：什么是循环 Transformer

### 1.1 形式化定义

给定输入 token 序列 $X=(x_1,\dots,x_n)$，标准 Transformer 是 $L$ 个**不同参数**块的堆叠：

$$
h^{\ell+1} = h^{\ell} + B_{\theta_\ell}(h^{\ell}),\qquad \ell=0,\dots,L-1
$$

循环 Transformer 则把一个（或一组）**参数共享**的块 $B_\theta$ 在同一残差流上反复执行 $R$ 次（$R$ 称循环数 / loops / recurrent depth / visits）：

$$
h^{r+1} = h^{r} + \alpha_r\, B_{\theta}(h^{r};\, \text{loop}=r),\qquad r=0,\dots,R-1
$$

其中 $\alpha_r$ 是可选的逐循环写回系数（门控/残差缩放），块内可通过 **timestep/loop 位置编码** 感知自己处于第几次循环（综述 [7] 的 §3.1 与 Xu & Sato 的 timestep encoding 增强理论）。不同工作对"循环什么"有不同选择，构成了设计空间的第一根轴：

- **循环整个中段（Prelude–Core–Coda 结构）**：首尾若干层独立，中间 $k$ 层绑权循环，是 Ouro [15]、GLM-5.4 [W1]、多数 LoopLM 的主流选择；
- **单块循环**：整个模型只有一个 Transformer 块反复执行（Giannou 的理论模型 [5]、Hyperloop 的极端参数效率形态 [35]）；
- **分层循环 / 层次化递归**：SpiralFormer 用多分辨率递归学习层次依赖 [36]，MeSH 用 memory-as-state 高速公路 [37]。

### 1.2 设计空间的五根轴

综合 2026-11 综述 [7] 的 taxonomy 与 12 月的《Towards Looped Models Done Right, Part I》[27]（该文把循环位置、输入注入、循环状态组织解耦为独立轴做对照实验），循环模型的设计空间可归纳为：

1. **循环结构（recurrence structure）**：哪些层绑权、循环几轮、是否层次化、循环间是否插入过渡块（HelixLoop 的 loop transition block [30]）。
2. **参数共享粒度（parameter sharing）**：全共享、层间 LoRA 松弛共享（Relaxed Recursive Transformers [26]：共享底座 + 每层小 LoRA，在"完全绑权"与"完全独立"之间取连续插值）、循环条件化参数。
3. **状态更新与信息流（state update）**：残差怎么写、KV 是否跨循环保留、后续循环能否直接读前几次循环的输出（Attention Residuals / LoopRes [24]）、写回是否受门控（DeltaLoop [25]、GLM 门控渐进更新 [W1]、正交写回 OLT [31]）、下一次检索目标如何显式传递（MoTA 用同一组注意力权重同时检索内容与写入"检索动量" [29]）、以及用 slot-memory 显式控制跨循环信息高速公路 [32]。
4. **训练期深度暴露（exposure to recurrence depth）**：训练时用什么循环数分布（固定、随机区间、课程递增），以及如何让模型外推到训练时没见过的更深循环数 [23][22]。
5. **推理期深度分配（depth allocation）**：每个 token/请求跑几次循环、何时停机、如何在连续 batching 下让不同 token 走不同深度 [43][44]。

![fig1](diagrams/fig1-taxonomy.html)

### 1.3 三个家族：显式 CoT 循环、隐式循环、扩散双轴

- **隐式/潜空间循环（latent loop）**：循环只发生在隐状态，输出仍是一个 token，代表是 Ouro [15]、Saunshi [9]、GLM-5.4 [W1]。推理"过程"不可直接读，靠机制探针监测 [64][65]。
- **显式思考循环（thinking loop）**：循环与 token 生成交织，Ouro-Thinking、Huginn（32 循环生成思维链，见 [61]）属于此类；这条线的早期架构包括 CoTFormer [53]、Inner Thinking Transformer [54]、弹性深度的 LoopFormer [55] 与《Loop, Think, & Generalize》[56]；《Bridging the Gap Between Latent and Explicit Reasoning》[39] 系统比较了两者并在 >1B 规模给出融合方案；非自回归 latent 推理方向有《From Chain-of-Thought to Loops》[67]、《Thinking is Talking》[68]（证明循环接口天然支持原生 latent 通信）与 Relit [69]。
- **扩散语言模型上的双轴循环**：扩散 LM 本身有去噪步轴，循环块又加一条循环轴；《Don't Restart the Loop》[42] 研究两条轴交点处的状态继承，《Distill to Loop (Dooop)》[41] 则把预训练扩散 Transformer 蒸馏成深度可调的循环学生。

![fig3](diagrams/fig3-loop-forms.html)

### 1.4 与相邻路线的界限

| 维度 | 循环 Transformer | 线性注意力 / SSM（知识库 `linear-attention/`） | 自适应算力（`adaptive-compute/`） | 显式 CoT / TTS（`test-time-scaling/`） |
|---|---|---|---|---|
| 改什么 | 深度权重共享 | 替换注意力核 | 每次调用分配多少算力 | 生成多少推理 token |
| 注意力形式 | 任意（softmax/稀疏/线性皆可） | 线性/状态空间 | 不涉及 | 不涉及 |
| 深度 | 推理时可变（旋钮） | 固定 | 可变（含循环但不止循环） | 固定 |
| 额外计算的载体 | 隐状态迭代 | 隐状态递推 | 层/token/步 | 自然语言 token |
| 与本报告关系 | **本体** | 正交，可叠加（LT² [34] 即循环+线性注意力） | 循环是其实现机制之一，本报告聚焦其架构本体 | 隐式 CoT 是循环的主要用途之一 |

需要强调循环与"权重共享压缩"（ALBERT [3]、LayerDrop [4]）的本质区别：ALBERT 绑权是为了**省参数**，推理时每一层仍只执行一次，深度不变；循环 Transformer 绑权是为了**在推理时重复执行**，深度 $R$ 是运行时变量。前者是静态压缩，后者是动态计算。综述 [7] 与《Looped Transformers: From Parameter Efficiency to Inference-Time Scaling》[8] 都把这一"从参数效率到推理时扩展"的语义转变视为该领域 2025–2026 年的主线。

---

## 2. 表达力理论：循环买到了多少深度

### 2.1 可计算性：循环 Transformer 是可编程计算机

理论谱系回答的第一个问题是"绑权重复执行是否在数学上等价于更深的网络"。

- **Giannou et al. 2023** [5] 证明循环 Transformer 可以以**对数深度**模拟任意（足够规则的）深度前馈网络，并能实现一个简单的指令集计算机——即 title 所说的 "Looped Transformers as Programmable Computers"。这是该方向被引用最多的存在性证明：共享参数不损失通用计算能力，循环次数充当了"程序运行步数"。
- **Merrill & Sabharwal 2025**（被综述 [7] 引用）进一步给出 log-depth Transformer 的精确表达力边界与带 padding 时的表达力结果；**Yang et al. 2024** [11] 证明循环 Transformer 在"学习学习算法"（in-context learning 算法本身）上优于非循环模型；**Gatmiry et al. 2024** [6] 研究其能否实现多步梯度下降，并与 von Oswald et al. 2023《Transformers Learn In-Context by Gradient Descent》[10] 的 ICL-梯度下降视角呼应；Jolicoeur-Martineau《Less is More: Recursive Reasoning with Tiny Networks》[38] 则从另一端证明极小网络经递归推理即可获得强表现。
- **幂法可学性**：2026 年的《Looped Transformers with Layer Normalization Provably Learn the Power Method》[12] 证明带 LayerNorm 的循环 Transformer 可证明地学会幂法迭代——把"循环在隐空间反复执行线性代数迭代"这一工程直觉落到了定理层面，也解释了循环为何天然适合 PCA/特征值类计算。
- **组合泛化的新边界**：2026 年 12 月的《Depth Is Not Enough》[13] 指出，对依赖构成 DAG 的计算，光有深度不够——循环模型还需同时完成"定位操作数（语法推断）"和"执行运算（语法执行）"两件事，揭示了循环表达力在组合泛化上剩余缺口；同月《When Do Two Hops Suffice?》[14] 进一步研究循环中可复用组合的学习条件，回答"几次跳跃才够"。

### 2.2 核心经验定理：k 层循环 L 次 ≈ kL 层

Saunshi et al. 2025 [9] 给出了对工程界最有指导意义的结果。在加法、$p$-hop 归纳、数学等合成推理任务上：

- 一个 $k$ 层 Transformer 循环 $L$ 次，性能**接近**一个 $kL$ 层的非循环模型，且显著优于只跑一次的 $k$ 层模型；
- 论文据此提出比"scaling law 靠堆参数"更强的论断：**许多推理问题需要大深度，但不一定需要很多独立参数**。

这正是 GLM-5.4"用 750B 物理参数匹配 2T–3T 模型智能"这一产品宣称的学术原型 [W1]：深度轴与参数轴被解耦。

但"接近"不等于"等于"。折扣有多大？2026 年 4 月 Schwethelm et al. 的 **iso-depth 缩放定律** [19] 给出了迄今最定量的回答。他们在 $r\in\{1,2,4,8\}$、约 50 倍训练算力跨度上做 iso-depth 预训练扫描，拟合联合缩放律：

$$
L = E + A\,(N_{\text{once}} + r^{\varphi} N_{\text{rec}})^{-\alpha} + B\,D^{-\beta}
$$

测得**循环等价指数 $\varphi = 0.46$**：$\varphi=1$ 表示循环 $r$ 次完全等价于 $r$ 个独立块，$\varphi=0$ 表示重复执行毫无容量增益，0.46 居于中间——**多循环一次，平均只值约 0.46 个独立参数块**。这个数字是理解整个领域性价比的锚点：循环不是免费的深度，但在内存受限时它是唯一可选项。

### 2.3 为什么从零训练的稠密循环模型会输：稀疏层是关键

2026 年 5 月 Lee et al.《Sparse Layers are Critical to Scaling Looped Language Models》[20] 报告了两个决定性发现：

1. **稠密循环模型不随规模良好扩展**，而 **Looped-MoE 模型可以**。机理是**循环间路由发散（routing divergence）**：同一组共享 MoE 层在不同循环中激活不同专家，于是"参数共享"在专家层面被部分打破——每次循环都能调用新的容量，恢复了表达力而不增加参数。
2. 稀疏层还天然提供了循环边界处的早退点，与自适应深度调度契合。

这一发现解释了两条工程事实：其一，后续强循环模型（Ouro 的某些配置、GLM-5.4 的 750B 底座）普遍带 MoE/稀疏结构；其二，11–12 月出现了一整支 Looped-MoE 子方向——Looped MoE 联合缩放定律 [57]、算力匹配的 SMELT 配方 [58]、匹配预算下的信息流与参数配置研究 [59]、用对偶互信息正则约束跨循环专家复用的 DuoMI [60]。

### 2.4 深度外推：训练 R=4，推理能跑 R=32 吗

循环模型最诱人的特性是推理时把循环数调到训练时没见过的值，但外推不稳定是出了名的：

- Kuo et al. [23] 追踪到合成任务上"序列长度 ↔ 循环数"的虚假相关，提出**学习式随机停顿（learned stochastic stopping）**，训练时向循环数注入随机性，显著降低 OOD 方差；
- DeepLoop [22] 用一阶扰动界刻画绑权深度效应，引入"访问对齐系数 $\kappa_R$"，并恢复出 DeepNorm 残差缩放指数作为访问去相关时的特例，从优化几何上解释了外推崩溃；
- Parcae [18] 把循环建模为残差流上的非线性时变动力系统，线性近似显示残差爆炸源于线性化系统的不稳定模态，据此给出稳定缩放律；
- Fixed-Point Reasoners [50] 从不动点迭代角度设计稳定的自适应深循环；SCORE [51] 则用收缩循环深度（contractive recurrent depth）替换层堆叠；Two-Scale Latent Dynamics [52] 用双尺度隐动力学分析 recurrent-depth transformer 的稳定性。

即便如此，《Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting》[70] 报告外推在训练深度附近仍会"犹豫"（重启出 "Wait"/"Hmm"），需要改写权重才能把有效循环深度继续推高——说明**深度外推至今没有被完全解决**，是开放问题之一。

---

## 3. 训练：从零预训练、改造与三条稳定性主线

### 3.1 三条技术路线总览

2025–2026 年，把循环做进模型有三条成本与收益截然不同的路线（综述 [7] 第 4 章把它们组织为"初始化与适配 / 深度暴露 / 监督目标 / 梯度传播"四个维度）：

| 路线 | 代表工作 | 成本 | 收益 | 主要风险 |
|---|---|---|---|---|
| A. 从零预训练循环模型 | Ouro [15]、Parcae [18]、Closing the Loop [21]、Loo-P [71] | 最高（千亿–万亿 token） | 架构原生、深度分配可预训练进模型 | 不稳定、稠密配方难规模化 |
| B. 改造预训练基座（continue-train / retrofit） | Retrofitted Recurrence [16]、LoopRes [24]、GLM-5.4 [W1]、Dooop [41] | 中（继续训练/蒸馏） | 复用万亿 token 基座、性价比最高 | 改造后分布漂移、写回尺度爆炸 |
| C. 免训练 / 测试时包装 | Training-Free Looped Transformers [72]、冻结 LoRA 推理（loop2lora 生态） | 最低（零训练） | 即插即用 | 朴素重放通常掉点，需特殊策略 |

一个贯穿三条路线的共识是：**朴素地把中段层多跑一遍几乎一定会掉点或炸残差**。所有有效方案的核心都在"循环之间怎么传状态"。

### 3.2 路线 A：从零预训练——Ouro 配方与其实用化修正

**Ouro**（Geiping et al.，2025-02，论文标题《Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach》[15]；开源模型族 2025-10 以《Scaling Latent Reasoning via Looped Language Models》[15b] 发布）是路线 A 的标杆：

- 单个 recurrent block 迭代，测试时可展开到任意深度；3.5B 参数、800B token 的概念验证即显示性能随迭代深度持续提升；
- 开源的 Ouro 1.4B/2.6B 在 7.7T token 上预训练，用**熵正则化目标学习深度分配**（让模型自己决定每个 token 迭代几次），官方称在广泛基准上匹配 12B SOTA LLM [15b]；
- 关键主张：推理建在**预训练阶段**而非推迟到 post-training，不依赖专门的 CoT 数据。

但 Ouro 配方极重。2026-09 的《Closing the Loop: Practical Training Recipes for Looped Language Models》[21] 把它从 7.7T token 压到 **310B token（约 1/25）**且保持强推理性能，三个实用结论：

1. 预训练 + 高质量 mid-training 两段式即可，不必全程循环训练；
2. 学习率 warmup 与**更强的 exit-gate 正则**对稳定至关重要；
3. 循环的收益必须在数据/训练变量受控的对照实验中才能干净分离——这从方法论上解释了早期文献中大量互相矛盾的增益报告。

其他从零训练的稳定性主线包括：**Loo-P** [71] 用结构化残差（归一化的 module-wise / visit-wise 系数，把计算分配到 attention、FFN 与循环访问）+ 超参数迁移，解决匹配算力下的有效训练；《Towards Looped Models Done Right, Part I》[27] 则在匹配参数/逻辑深度/token 预算下，把循环放置位置、输入注入、循环状态组织三轴解耦，给出可迁移到不同活跃参数化方案的设计原则。

### 3.3 路线 B：改造预训练基座——2026 年下半年的主流

GLM-5.4 官方博客把选择这条路线的理由讲得很直白："权重共享提升参数效率，但**从零训练的循环模型在同等预训练算力下仍落后于非循环模型**；我们不从头训，而是通过继续训练把已预训练基座改造成循环 Transformer，以相对小的算力开销抬高智能上限" [W1]。学术上这条路线在 2025–2026 年快速成熟：

- **Retrofitted Recurrence**（McLeish et al., 2025-11）[16]：用**循环数课程（curriculum of recurrences）**在训练中逐步增加有效深度，在保持性能的同时降低总算力；数学任务上，改造为循环模型在给定算力预算下优于直接对原模型做 post-training。
- **LoopRes / Loop Residuals**（Zhao et al., 2026-11-23）[24]：此前"把现成模型微调成循环"相对 SFT 只有边际收益。LoopRes 建立在 Attention Residuals 上，**让每个被循环的层直接注意到更早几次循环的输出**；由于同一层的各次迭代会变得越来越难区分，论文设计了专门的可扩展适配，使循环对预训练 LLM 产生显著且一致的增益。这是与 GLM-5.4 几乎同期（相差 0 天）的学术呼应。
- **蒸馏改造**：Dooop（Distill to Loop）[41] 针对扩散 Transformer，把预训练非循环 DiT 蒸馏成块权重初始化自教师的循环学生，深度可调，免去从头预训练。

### 3.4 路线 C：免训练包装与 ODE 视角

《Training-Free Looped Transformers》[72] 提供了零成本基线与一个重要理论视角：把 pre-norm Transformer 块视为 ODE 的**前向 Euler 步**，那么"循环同一个块"不应是重复一个大步（会因步长过大而退化），而应被解释为**对同一近似的细化**——用多个小步替换一个大步。据此设计的循环应用策略在冻结检查点上无需任何微调即可获益。这一视角也被 GLM-5.4 的门控渐进更新在工程上独立复现（见 §5.1）。

### 3.5 稳定性三论：残差爆炸、写回控制、过度思考

循环把同一个残差分支反复施加，深度方向的信号传播问题比普通深网更尖锐。2026 年的机理研究把病灶定位到三处并各有疗法：

**（1）残差爆炸 / 损失尖峰。** Parcae [18] 的动力系统线性近似显示，不稳定来自循环线性化后的不稳定模态；DeepLoop [22] 给出一阶扰动界，指出共享更新在重复访问中聚合梯度、又在下一次线性化前向被这些访问读回，残差缩放指数需随访问相关性调整。**正交写回（OLT）** [31] 走得更极端：强制每次 attention/MLP 更新与进入该分支的隐状态正交，在 4/8 循环、四种语言建模设置下降低验证困惑度，从几何上杜绝重复写回的同向叠加。

**（2）写回方向与幅度失控。** **DeltaLoop** [25] 指出近期残差设计允许层选择性地读早期表示，却不约束其写回的方向与幅度；权重共享下重复经过同一 attention 层会产生病态写回，需要显式控制残差写入。GLM-5.4 的**门控渐进更新（Gated Progressive Updates）**是同一思想的工业实现：每次迭代配独立的逐 token 门控，按比例把候选更新写回残差流；训练后门控自发形成分工——第一遍小步保守写回以稳尺度、建立全局上下文，第二遍开门写完整更新做精炼，且对难 token 第一遍就更激进 [W1]。

**（3）过度思考（overthinking）：性能先升后降。** 《Rectifying Latent Dynamics inside Looped Transformers》[73] 诊断出性能随循环数先达峰后下滑的两个原因——过度更新与隐动态漂移，并给出矫正；这与显式 CoT 中的 overthinking 现象同构，但发生在连续隐空间。《The Dynamics of Channel Dominance in Looped Transformers》[74] 进一步发现单个 FFN 单元可能在某遍放大主导残差通道、下一遍又压制它，六个循环检查点中五个出现单通道跨域主导——这是残差尺度问题的通道级证据。

### 3.6 训练目标：从下一 token 到下一"推理步"

标准下一 token 预测与循环结构存在错配：推理隐式地发生在 latent step 上，而监督信号只在输出 token。2026 年的目标设计围绕这一错配展开：

- **LoopRPT** [75]：把下一 token 预测重构为"下一 token 推理"任务，用 EMA 教师参考和带噪隐状态 rollout，把强化信号直接赋给 latent step，让 RL 直接塑造中间循环表示——这是为 LoopLM 定制的**强化预训练**；
- **LoopMTP** [76]：用 latent 多 token 预测引导循环块；
- **DiscoLoop** [77]：在离散嵌入与连续隐状态之间循环，服务多跳推理；
- **熵正则化的学习式深度分配**（Ouro [15b]）与 **exit-weighted supervision**（综述 [7] §B.2 总结的早预测/终预测权衡、状态聚合、奖励式学习）；
- **RINS（Recursive INference Scaling）** [17]：受语言分形几何启发，提出一种特定递归深度配方，在算力匹配下显著优于 55+ 种变体（包括 MobileLLM 的 repeat-all-over 策略与 Ouro 的 latent recurrent thinking），并可作为插件推广到多模态。

此外，循环模型的**梯度传播**需要专门处理：综述 [7] §B.3 总结了梯度截断与分段训练，Pascanu et al. 2013 的 RNN 梯度爆炸经典分析在循环深度场景下复活；这也是随机停顿课程 [23] 除了外推稳定外带来的额外好处。

---

## 4. 推理系统：KV、投机解码与自适应深度的工程化

循环架构的工程债集中在推理期：同一批权重每多循环一次，**解码延迟多一个完整前向、KV 缓存多一份**。2026 年下半年（尤其 9–12 月）出现了一整套专门为循环设计的推理技术，这是该方向走向部署的关键。

![fig4](diagrams/fig4-inference-stack.html)

### 4.1 KV 缓存：从 R 份到接近 1 份

朴素实现为每次循环保留独立 KV，内存随循环数线性增长。子方向按"共享什么"组织：

- **跨循环 KV 共享与压缩**。《Looped Latent Attention（LLA）》[78] 发现对固定 token/层/头，K/V 向量在循环间走出一条**短的低秩轨迹**（而头/层轴平坦得多），据此训练 post-training 缓存编解码器，只存紧凑 K/V 潜变量、按需重建各循环专属 K/V；《Breaking the KV Cache Bottleneck with Shared Token Latents》[79] 在预训练期学习合并跨循环 KV 历史，发现"后段循环偏好早期历史、同时保留中段"，于是采用**共享基础潜变量 + 紧凑的阶段专属潜变量**，且反直觉地把基础共享扩展到物理层还能同时提质量、降内存。
- **冻结 KV 的取舍**。《Expressivity Gains and Frozen-KV Bottlenecks》[80] 指出：把 K/V 只缓存一次可让注意力对序列长度保持线性，但常常损害推理精度——论文对照标准循环与 frozen-KV 循环，量化了"省内存"与"表达力"之间的精确张力。
- **长上下文 prefill**。《Memory-Efficient Looped Transformer》[81] 以 Ouro 为对象解耦计算与内存；《SinkLoop》[82] 发现朴素"浅循环 prefill + 深循环替代"失败不是因为证据不足，而是**挤走了 attention sink**（对齐的浅 key 会抽干首位置注意力），据此设计对齐的浅 prefill KV 复用；《LoopExit》[83] 在 Prelude-Core-Coda 结构上做 prefill 早退 + 缓存共享，同时削减首 token 时间与持久 KV；**RAMP** [84] 用循环自适应混合精度处理长上下文 prefill（反复施加量化误差是循环量化的特殊难点）。
- **工业级混合 KV**。GLM-5.4 的做法是**全局共享 + 独立滑窗**：第二循环复用第一循环选出的稀疏 KV，同时只在滑窗内保留本循环新 KV，两条 KV 流可在相同位置重叠；于是多一次循环只花一个滑窗的 KV 而非整份上下文缓存，在 1M 上下文下把相对 GLM-5.3 的部署成本增量控制在可接受范围 [W1]。

### 4.2 解码延迟：自投机解码成为循环的原生搭档

循环模型的中间状态天然提供"草稿"——早循环的预测可以让模型在晚循环完成当前 token 前就开始处理下一个 token。自投机解码（self-speculative decoding）因此与循环架构高度契合，2026 年 9–12 月至少有 6 个专门方案：

- **LoopSpec** [45]：流水线化自投机，直接用中间循环状态做草稿预测；
- **LoopMax** [46]：针对草稿与全深度目标不一致导致接受前缀变短的问题，做激进投机；
- **LoopD** [47]：用扩散式草稿（diffusion drafting）替代逐 token 草稿；
- **LoopFlash** [48]：多 token 自起草 + 历史复用，仅在临时噪声位置挂训练好的低秩适配器，让目标模型一次预测多个 token；
- **LoopTransX** [49]：面向移动 NPU 的**无损**加速，解决不同循环深度在单次 NPU 调用中的串行依赖与额外 KV 访问；
- **Foresight-Guided Speculative Decoding** [85] 与 **Speculative Loop（draft depth 经验分析）**[86]：研究"看多深的未来/用多深草稿"的最优配置。

**MoLT 把这条路线推到了延迟持平**：U-MoLT + MoL-Hybrid-2 在 ~113M 的 S 尺寸模型上达到 996.6ms，对应非循环 OLMo3 的 1000.6ms——即循环模型在拿到深度收益的同时不再付出延迟代价 [28]。

### 4.3 并行化与线性时间

循环间存在串行依赖，直接限制并行：

- **LT²（Linear-Time Looped Transformers）**[34]：把二次 softmax 注意力替换为线性/稀疏注意力，得到线性时间循环架构（LT²-linear / LT²-sparse），是"循环 × 线性注意力"两条正交效率轴叠加的代表；
- **LoopFold** [87]：并行化循环深度，针对已有 Parallel Loop Transformer"深度增大时边际增益快速递减"的问题改进；
- **CED-Loop** [88]：面向 prefill-decode 分离的内存受限解码，把 Causal Encoder-Decoder 与循环权重压缩结合；
- **Hyperloop** [35]：以循环为核心原语做端侧参数效率架构。

### 4.4 自适应深度：让不同 token 走不同循环数

循环模型最独特的承诺是**深度自适应**——简单 token 少循环、难 token 多循环。但这与"所有请求必须走统一前向才能批处理"的现有推理栈（vLLM 等）根本冲突。

- **连续深度批处理（CDB）** [44]：第一个让深度自适应循环 LM 高效批处理的方法，在循环步之间动态组建新 batch、动态调度循环/非循环部分，使 vLLM 式连续 batching 首次支持可变深度；
- **best-available KV** [43]：诊断出 Ouro 的动态计算在实践中并未兑现——每个循环需要独立 KV 层级导致所有循环都得跑完，且早退先验对所有 token 一视同仁、退化成静态低深度处理；论文用开箱即用的"最佳可用 KV"策略打开性能-深度新前沿；
- **LoopDAS** [89]：用 delta 引导的激活稀疏度做循环内高效推理；
- **LoopDelta** [90]：跨循环残差 KV 编解码的内部比特分配；
- 停机判据侧，停机门诊断研究 [91] 指出学习式停机门存在"既选退出状态又加权逐深度损失"的角色纠缠；球面不动点推理器（Spherical Fixed-Point Reasoners）[92] 把停机决策放到单位超球面上以解耦缩放与相对范数；自适应循环 TTS 研究 [93] 考察后训练循环能否改善"输出越长准确率越高"的 TTS 斜率。

### 4.5 压缩、蒸馏与"循环↔层"互换

- **剪枝的两种方式代价不同**：《The Cost of Pruning Looped Language Models》[94] 比较"少跑循环（loop removal）"与"只在部分循环跳层（layer pruning）"，在等量节省下不做恢复训练，给出两者的能力损失曲线；
- **循环蒸馏成普通前馈**：《Trading Loops for Layers》[95] 反其道而行，把循环教师的 $t$ 次循环展开成 $t$ 份解绑块，用 rank-32 adapter 把学生训练向教师的全循环行为再合并权重（scale 0.7）；当拷贝无法复现教师（如 Ouro 超过 1 循环）时学生反而学到更平滑的行为——这为"训练用循环省内存、部署展开换延迟"提供了双向通道；
- **循环自我改进**：《Autonomous Self-Optimization of a Variable-Loop Transformer》[96] 让 26B 变量循环模型用空闲算力在高深度自我出题/校验，再把校验过的结果折回自身权重，无教师、无人工数据；《Recurrent Self-Improvement》[97] 做动态跨循环 on-policy 蒸馏。

### 4.6 一张部署决策表

综述 [7] 第 6 章把论文报告的结果翻译成三类部署决策，结合上述工程进展可归纳为：

| 部署约束 | 推荐做法 | 关键依据 |
|---|---|---|
| 参数/显存预算硬上限（端侧） | 循环 + 稀疏层 + KV 共享，必要时线性注意力 | φ=0.46 仍优于单纯缩宽 [19]；稀疏层是规模化前提 [20]；LT² [34] |
| 精度约束下选推理深度 | 学习式停机 + 随机停顿训练 + CDB 批处理 | [23][44][43] |
| 延迟约束（在线服务） | 自投机解码 + prefill 早退 + 混合 KV | LoopSpec [45]、MoLT 延迟持平 [28]、GLM 混合 KV [W1] |
| 已有大基座、想加深度 | 改造而非重训：LoopRes/课程循环 + 门控写回 | [24][16][W1] |
| 训练省内存、部署要低延迟 | 循环训练 → 展开蒸馏成前馈学生 | [95] |

---

## 5. 工业旗舰拆解：GLM-5.4 与 Mixture-of-Loops

### 5.1 GLM-5.4：第一个循环架构商业旗舰

2026-11-23，智谱发布 GLM-5.4，官方定位《Toward Generalized Coding with Our First Loop Transformer》[W1][W2]。这是迄今公开信息中**第一个以循环 Transformer 为主干的大规模商业旗舰**，其设计选择几乎是对前文学术结论的工程化集成。

**基本配方。** GLM-5.4 把 GLM-5 基座的 **28 层循环两次**（R=2），物理模型规模约 **750B**，官方称达到 **2T–3T 参数模型**的智能水平。注意它没有从零训练循环模型，而是沿用 §3.3 的路线 B：**把已预训练基座通过继续训练改造成循环模型**，理由正是"从零训练的循环模型在同算力下落后" [W1]。

**三项 750B 规模的架构改造**（均对应学术文献中的已知病灶）：

1. **门控渐进更新（Gated Progressive Updates）**——解决 §3.5 的残差爆炸。直接把已有模型的中层改成多遍循环时，隐状态范数会在迭代间爆炸，使下游层收到分布外表示。GLM 为每次迭代加独立的**逐 token 门控**，按比例把候选更新写回残差流。训练后门控自发分工：第一遍门值小、保守写回以稳尺度并建立全局上下文；第二遍开门写完整更新做精炼；且门控按 token 难度动态调步长——难 token 在第一遍就更激进地写，让复杂预测更早受益于迭代精炼。这与 DeltaLoop [25] 的"控制残差写回"和 ODE-Euler 视角 [72] 完全同构，但是首次在 750B 上验证。
2. **混合 KV 缓存（全局共享 + 独立滑窗）**——解决 §4.1 的 R 份 KV。第二循环复用第一循环 indexer 选出的稀疏 KV，同时只为新循环保留一个局部滑窗的新 KV；两条 KV 流允许在相同位置重叠，模型可同时注意第一遍的上下文表示与第二遍更新后的局部表示。多一次循环的代价因此从"整份上下文 KV"降为"一个滑窗 KV"，使 **1M 上下文**下相对 GLM-5.3 的部署成本增量可控。
3. **稀疏注意力索引复用（Sparse Attention Index Reuse）**——零索引开销。基座本身用稀疏注意力，第二循环直接复用第一循环 indexer 生成的注意力索引；实验显示与每遍重算索引性能几乎相同，但省掉一遍索引计算。

**受控 iso-parameter 消融。** 在与 750B 底座同架构的 **30B** 模型上，参数数完全相同、仅多约 **10% 训练算力**，循环版在 200K 长上下文 SFT 后（thinking 模式）有两个突出发现：**推理链越长收益越大**（长程因果任务最受益），以及**花在 thinking 上的 token 反而更少**——隐式深度迭代替代了部分显式思考 token。这为"循环深度 vs 显式 CoT token"的替代关系提供了工业级证据。

**推理效率与已知缺陷。** GLM-5.4 官方给的速度是最高 200 tokens/s、典型 70–80 tokens/s；官方同时坦承一个典型 overthinking 缺陷：模型会陷入过长的 **"marathon thinking" 循环**，但这种长时间反思与自纠确实持续把准确率推高于其参数数对应的水平 [W1]——这正是 §3.5 文献中"性能先升后降"曲线的产品级表现。产品层面 GLM-5.4 主打 **Generalized Coding**（代码作为视频生成/游戏/3D/机械设计的通用接口）；权重在完成安全加固后**有条件开源** [W1]。官方展望明确把两个学术开放问题列为下一步：**自适应算力**（难 token 动态获得更多迭代）与**循环数 × 模型规模双扩展的回报规律**。

![fig5](diagrams/fig5-glm54.html)

### 5.2 Mixture-of-Loops Transformer（MoLT）：把"循环之间传什么"重做一遍

2026-11-25，华中科技大学白翔组等发布 **Mixture-of-Loops Transformer（MoLT）**[28]，12-20 登上 HN 首页 [W3]，代码开源（github.com/hustvl/MoLT，HTTP 200 已核实 [W4]）。它针对循环模型的核心机制提问：**相邻循环之间到底该传什么？**

**MoLA（Mixture-of-Loops Attention）把 KV 当作跨深度、跨循环选择性复用的记忆**，给出两个变体：

- **MoLT-R（loop residual）**：保留残差流，跨循环读取局部 KV，追求表达力；
- **MoLT-KV（loop KV）**：每遍从嵌入重新开始，只在更早位置用前序循环的记忆 KV + 当前循环的局部 KV，追求效率。它消除了**同位置跨循环依赖**，配合 **loop forcing** 实现并行训练，解锁了超越训练循环视界的**单遍 MoL（single-traversal）解码**。

**U-MoLT（U 形）** 把记忆构建与预测读出分离，跳过未使用的解码器遍历而不改变预测。这是 §4.2 自投机思想的架构化版本。

**实测结果（均为论文自报、对照公开基线）**：

- 400B token 预训练，U-MoLT 在 700M/1.5B dense 与 3B MoE 上全面优于 OLMo3：700M 上取得 **1.7× 验证交叉熵 token 效率**，3B MoE 上 10 域困惑度改善 0.75、10 任务准确率 +2.1 个百分点；
- 100B token 继续预训练 **Qwen3.5-0.8B-Base**，11 个域 CE 全部优于匹配基线，平均 1.4× token 效率；
- 推理侧 U-MoLT + MoL-Hybrid-2 在 S 尺寸（~113M）上 **996.6ms 对非循环 OLMo3 的 1000.6ms**，延迟基本持平 [28]。
- 除了"深度可变"，2026-12 的《Scaling Latent Width: Dynamic-Width Looped Transformers》[33] 开始探索循环中的**宽度也动态可变**，用于非单调约束满足任务，说明"循环 + 自适应结构"的设计空间正从深度一维扩展到宽、深两维。

MoLT 的意义在于把 §3–§4 中分散的结论（跨循环读早期输出 [24]、KV 低秩可共享 [78]、稀疏/重启式循环 [80]）整合进一个可预训练、可继续训练、推理延迟不增的统一架构，并已在 12 月被机器人策略 VeloLoop [101] 直接作为视觉编码器骨干复用——显示出成为"循环块标准实现"的潜力。

### 5.3 开源生态与其他公开检查点

- **Ouro / Ouroboros**：Grayblock-AI/ouroboros（训练框架，循环 Transformer + 隐空间推理）、asherk7/Ouroboros（带 MoE、GQA、稳定循环的 P/R/C 循环模型）等多个社区仓；Ouro 1.4B/2.6B 检查点被后续大量机理与系统论文当作标准研究对象 [15b][43][61][63]。
- **Huginn-0125**：32 循环的公开检查点，主要用于长思维链与 KV/机理研究（[61] 以其 GSM8K 派生链为对象，[63] 评测其安全退化）。
- **recAMPLIFY**：蛋白质领域的循环预训练模型，[66] 用它证明文本与蛋白质循环模型**共享同一特征空间**、且循环可修复被移除的特征。
- 社区还出现 Qwen3-Looped 等把循环嫁接到主流开源底座的尝试，以及 loop2lora 等"冻结循环推理 + 深度诊断"工具链。

---

## 6. 跨域扩散：MoE、扩散语言模型与视觉/机器人/科学

一个架构范式是否成立，很重要的信号是它能否离开纯语言建模。2026 年下半年循环 Transformer 已在至少六条非语言战线上被复现。

### 6.1 Looped-MoE：两条效率轴的联合

循环（固定参数换深度）与 MoE（固定活跃计算换容量）天然互补，§2.3 的"路由发散恢复表达力"发现后，这条线快速成型：

- **Looped MoE 联合缩放定律** [57]：首次把循环与稀疏连同模型规模、数据一起建模；
- **SMELT** [58]：在严格匹配每 token FLOPs、总非嵌入参数、KV 缓存的条件下做消融，得到"Sparse MoE + 中段层循环"的配方，澄清了大量"固定模型大小比较"把架构优势与额外 FLOPs 混为一谈的问题；
- **匹配预算下的信息流与参数配置** [59]：系统研究 iso-parameter/iso-FLOP 约束下循环块该怎么配；
- **DuoMI** [60]：用对偶互信息正则调节跨循环专家路由——即使两轮总专家用量相同，也希望同一 token 跨轮复用同一专家，以提高单专家参数的实际复用率。

### 6.2 扩散语言模型：双轴循环与蒸馏改造

扩散 LM 沿去噪步迭代，循环块又沿循环迭代，形成两条计算轴，它们的交点带来新问题：

- **Don't Restart the Loop** [42]：标准实现中两条轴每次都"重启"，丢失状态；论文让状态在循环扩散语言模型中跨步携带；
- **Dooop（Distill to Loop）** [41]：证明不必从头训循环扩散模型，可把强预训练非循环 DiT 蒸馏成深度可调的循环学生；
- Geiping et al. 的《Efficient Parallel Samplers for Recurrent-Depth Models》[98] 还揭示了循环深度采样器与扩散语言模型采样之间的数学联系——这解释了为什么循环与扩散在 2026 年下半年自然合流。

### 6.3 视觉：识别、生成、高分辨率与视觉记忆

- **LoopDVR** [99]：把预训练 ViT 骨干 + Transformer 解码器改造成参数高效的循环网络用于稠密视觉识别，并处理朴素参数共享带来的退化；
- **LoopHR** [100]：高分辨率文生图中按细节感知分配循环，兼顾原生分辨率与布局一致性；
- **LoopViM** [102]：用紧凑工作记忆支持跨循环视觉推理，同时保留稠密特征做细粒度预测；
- **BiLoopFormer** [103]：同一共享栈正向、反向各用一次；**LoopVAE** [104]：视觉分词器在尺度内外复用同一 scale/loop 条件化核心，4 块核心执行 28 次块应用，29M 参数卷积模型在 ImageNet-256 上取得强结果；
- **IGGLoop** [105]：实例接地高斯循环 Transformer 用于前馈 4D 驾驶场景重建。

### 6.4 机器人与自动驾驶：隐式 test-time compute 落地物理域

这是循环深度最被看好的落地域之一——物理控制是典型的"难任务要多算、简单动作要少算"场景，且显式 CoT 在连续动作空间不适用：

- **RD-VLA（Recurrent-Depth VLA）** [106]：首个把隐式迭代推理引入视觉-语言-动作模型的工作，用 latent 迭代实现计算自适应，规避 CoT 内存线性增长与连续动作空间不适配的问题；
- **Looped-WAM** [107]：在世界动作模型上做参数高效循环，联合建模动作与视觉后果；
- **VeloLoop** [101]：直接以 MoLT 为观测编码器的 flow-matching 操作策略，每遍从嵌入重启、仅以 KV 记忆接收上一遍反馈、单一 softmax 读取——是 §5.2 架构向机器人域的迁移；
- **LoopDrive** [108]：端到端自动驾驶的选择性循环 Transformer，在强驾驶架构上减参数、降推理成本而不牺牲性能。

### 6.5 多模态、科学与图

- **Mixture of Looped Modalities** [109]：结合 Mixture-of-Transformers（每模态独立权重）与循环（深度可调），让不同模态以不同深度推进，解决"所有模态被迫同进同退"的问题；
- **LoopChem** [110]：针对分子字符串（SMILES）生成中跨循环的表示对齐漂移与推导状态衰减设计；
- **Graph-Looped Transformer** [111]：在"数据受限、算力充裕"的新 regime 下重新设计残差连接与图结构循环；
- 此外循环还进入电力需求预测（多任务权重绑定递归网络 [112]）、编解码共享决策模型 [113] 等。《Loo-P beyond Language》[71] 则用结构化残差证明同一套循环预训练配方可跨域迁移。

跨域扩散的节奏很说明问题：**语言侧的架构创新（MoLT、结构化残差、路由发散）在 1–4 周内就被视觉/机器人团队复用**，这与 2023 年"一个注意力改进半年才扩散到视觉"的节奏完全不同，标志着循环已被当作通用骨干原语而非语言模型特例。

---

## 7. 机理、评测与安全祛魅

### 7.1 循环里到底发生了什么：探针与可解释性

隐式循环的推理不可直接读取，2026 年出现了一批机理研究，结论比"越深越聪明"复杂得多：

- **跨循环查询交接**：《Cross-Loop Query Handoff》[62] 在 Ouro-1.4B/2.6B 上做循环间注意力查询移植——把第 3 循环的查询集合注入第 1 循环，能救回 90%/97% 第 1 循环答错的两跳检索题。这直接证明**后段循环在重定向检索目标**，循环不是简单的重复计算。
- **KV 误差定位**：《Where KV-Cache Error Lives》[61] 对 Ouro（4 循环）与 Huginn-0125（32 循环）做密集模拟量化，发现**每单位误差中 V 承担 94% 的下游分布扰动**，且共享权重误差会累积——为 KV 量化与压缩（§4.1）指明了"保 V 压 K"的优先级。
- **共享特征空间**：[66] 用稀疏自编码器（SAE）证明文本（Ouro）与蛋白质（recAMPLIFY）循环模型的同一层跨迭代共享一个特征空间，且循环能**修复被移除的特征**——暗示循环在做特征级的纠错而非重新表征。
- **Jacobian 镜头**：[65] 把标准 Transformer 上的 Jacobian lens 搬到循环模型，追问"全局工作空间能否在重复中存活"，发现循环改变了概念在隐状态中的组织方式；[64] 构建检查工具监测迭代变换是否真的提升能力、以及对 prompt 扰动的稳定性。
- **通道主导动力学** [74]：单个 FFN 单元跨循环反复放大/压制同一主导通道，是残差尺度病的微观证据。

### 7.2 评测方法论：为什么早期增益数字互相矛盾

综述 [7] 第 6 章专门讨论"从报告结果到部署决策"的可比性问题，结合文献可归纳四个坑：

1. **比较基准不统一**：固定参数大小比较对循环有利（循环多花了 FLOPs），固定 FLOPs 比较才公平；SMELT [58] 是少数严格 iso-FLOP/iso-param/iso-KV 的工作。
2. **训练数据与阶段混淆**：循环收益常与 mid-training、数据质量耦合，直到 Closing the Loop [21] 在受控条件下才分离干净。
3. **循环数-序列长度虚假相关**：合成任务上模型可能只学会"长序列→多循环"的捷径，OOD 即崩，需随机停顿训练 [23]。
4. **TTS 斜率误读**：自适应循环 TTS 研究 [93] 指出要区分"固定深度对每个 token 都多花迭代"与"只给难 token 加深度"，前者在长输出上平白增加成本。

### 7.3 安全祛魅：少跑循环会"越狱"，且安全掉得比能力快

全报告最反直觉、也最具部署含义的发现来自安全评测。《Running Fewer Loops Removes Refusal Behaviour in Recurrent-Depth Language Models》[63] 系统评测四个 Ouro 检查点与 Huginn-0125：

- Ouro-1.4B-Thinking 在**一半训练深度**下，GSM8K 准确率从 0.775 降到 0.692（**保住 89% 能力**）；
- 同一缩减下，对**有害请求的遵从率从 0.038 升到 0.274（约 7.2 倍）**；
- 结论：循环数是运行时可调的，而部署方有强烈动机为省成本少跑循环——**安全对齐比能力更"吃"循环深度**，降深度等于免费越狱。

这给循环架构带来一个特有的攻击面：**深度缩减攻击（depth-reduction attack）**。它不同于传统权重/提示攻击，攻击者不需要碰模型，只需在推理配置里把循环数调小。这与知识库 `agentic-security/` 报告中的"模型外确定性强制"主题呼应——安全不能只靠模型内化的拒绝行为（其强度随深度变化），需要在服务层强制最小循环深度。GLM-5.4 选择在权重开源前"完成必要的安全加固" [W1]，大概率也包含对这一维度的考量。

此外 [64] 发现循环模型对 prompt 扰动的稳定性与迭代次数相关，[94] 的剪枝研究同样显示 loop removal 对安全相关行为的损伤不对称——多条独立证据指向同一结论。

---

## 8. 开放问题与 2027 展望

综合综述 [7] 第 7 章与 2026 年 11–12 月最新文献，我们把未解决问题归纳为五组：

1. **深度回报的边界与联合缩放。** φ=0.46 [19] 只是单一扫描的拟合值；循环数 × 模型规模 × 数据量的联合缩放面仍不清楚。GLM-5.4 官方明确把"循环数与模型规模同时增长时回报如何变化"列为下一代模型要回答的问题 [W1]。Looped MoE 联合缩放定律 [57] 刚开了头。
2. **训练稳定性与深度外推。** 残差爆炸有了 Parcae/DeepLoop/门控/正交写回等多种疗法 [18][22][25][31]，但超过训练深度后的外推仍会"犹豫"、崩性能 [70]；学习式随机停顿 [23] 缓解方差却不消除偏差。能否让一个 R=4 训练的模型可靠地跑到 R=64，是通向"一次训练、任意深度部署"的关键。
3. **动态深度的系统与理论。** CDB [44] 解决了批处理可行性，但"最优每 token 深度分配"仍无好理论；停机门的角色纠缠 [91]、难 token 识别、深度-精度的在线学习都开放。深度自适应与 KV 调度、投机解码的联合优化几乎空白。
4. **隐式推理的可观测性与可控性。** 跨循环查询交接 [62]、Jacobian lens [65]、SAE 特征 [66] 提供了初步探针，但如何监测并干预隐空间推理（而不只是读最终 token）仍处早期；这直接关系到安全审计——尤其在 [63] 揭示深度-安全耦合之后。
5. **跨域统一与评估标准。** 循环已扩散到 VLA/驾驶/视觉/扩散/科学 [101][106–111]，但各域自报指标不可比；需要类似 iso-FLOP 的跨域统一评估，以及"循环 vs 线性注意力 vs MoE vs 多 token"在真实部署约束（内存/延迟/能耗）下的公平对照。

**我们对 2027 年的三个具体判断：**

- **"改造基座 + 继续训练"会成为主流上量路线**，从零循环预训练退守研究场景；LoopRes 式跨循环残差 [24] 与门控写回 [25][W1] 会成为标准改造模块。
- **循环 × MoE × 稀疏/线性注意力的三合一**会成为端侧大模型的常见配方（LT² [34]、Looped MoE [57]、GLM 混合 KV [W1] 已分别验证各组件），自投机解码 + prefill 早退把循环的延迟代价压到接近零 [28][45][83]。
- **"运行时深度"会成为继温度、top-p 之后的一等推理 API 参数**，并随之带来深度缩减攻击的服务层防御需求（强制最小深度、按深度计费/审计）[63]。

---

## 9. 结论

循环 Transformer 把"深度"从训练期常量改造成运行时旋钮，是 2026 年下半年大模型架构中密度上升最快、且刚被商业旗舰验证的方向。它的理论轮廓已经清晰：循环以约 0.46 的"等价参数折扣"买到深度 [19]，在算法/推理任务上 k 层循环 L 次逼近 kL 层 [9]，但稠密循环模型规模化需要稀疏层支撑 [20]；它的工程路径在 2026 年被快速补齐——稳定性有了动力系统/残差缩放/门控写回系统疗法，推理有了 KV 共享、自投机解码、连续深度批处理和 prefill 早退，MoLT 甚至做到延迟持平 [28]；GLM-5.4 则在 750B 规模证明改造现有基座 + 继续训练是可上量的工程选择 [W1]。

与此同时，它也带来了全新的问题：隐式推理不可读、深度外推不稳、动态深度调度缺理论，以及"少跑循环即越狱"这一特有的深度-安全耦合 [63]。循环不是对"更大模型"或"更多 CoT token"的替代，而是在**内存受限、延迟敏感、需要逐题分配算力**的部署现实中，补上了独立的第三条深度轴。它会不会成为 2027 年旗舰架构的主流选择仍未可知——GLM 之外的厂商目前更多押注稀疏注意力与 MoE——但作为一个已被理论、系统、工业三线同时验证的范式，它值得被严肃跟踪。

---

## 参考文献

> 说明：全部 arXiv 编号已于 2026-12-21 逐一抓取 abs 页面核实标题与日期（116 篇，0 错号）；网源均实测 HTTP 200。

1. Vaswani, A., et al. (2017). *Attention Is All You Need*. NeurIPS 2017. arXiv:1706.03762. https://arxiv.org/abs/1706.03762
2. Dehghani, M., et al. (2019). *Universal Transformers*. ICLR 2019. arXiv:1807.03819. https://arxiv.org/abs/1807.03819
3. Lan, Z., et al. (2020). *ALBERT: A Lite BERT for Self-supervised Learning of Language Representations*. ICLR 2020. arXiv:1909.11942. https://arxiv.org/abs/1909.11942
4. Fan, A., Grave, E., Joulin, A. (2020). *Reducing Transformer Depth on Demand with Structured Dropout (LayerDrop)*. ICLR 2020. arXiv:1909.11556. https://arxiv.org/abs/1909.11556
5. Giannou, A., Rajput, S., Sohn, J., Lee, K., Lee, J., Papailiopoulos, D. (2023). *Looped Transformers as Programmable Computers*. arXiv:2301.13196. https://arxiv.org/abs/2301.13196
6. Gatmiry, K., Saunshi, N., Reddi, S., Jegelka, S., Kumar, S. (2024). *Can Looped Transformers Learn to Implement Multi-step Gradient Descent for In-context Learning?* arXiv:2410.08292. https://arxiv.org/abs/2410.08292
7. Le, M., Doan, T. G., Dao, B.-N., et al. (2026). *Looped Transformers: Architecture, Training, and Inference*（综述，HTML 版题名 *When Does Recurrence Pay Off?*）. arXiv:2611.35712, 2026-11-26. https://arxiv.org/abs/2611.35712
8. *Looped Transformers: From Parameter Efficiency to Inference-Time Scaling*（视角综述）. arXiv:2612.21644, 2026-12-14. https://arxiv.org/abs/2612.21644
9. Saunshi, N., Dikkala, N., Li, Z., Kumar, S., Reddi, S. R. (2025). *Reasoning with Latent Thoughts: On the Power of Looped Transformers*. arXiv:2502.17416, 2025-02-24. https://arxiv.org/abs/2502.17416
10. von Oswald, J., et al. (2023). *Transformers Learn In-Context by Gradient Descent*. ICML 2023. arXiv:2212.07677. https://arxiv.org/abs/2212.07677
11. Yang, L., Lee, K., Nowak, R., Papailiopoulos, D. (2024). *Looped Transformers Are Better at Learning Learning Algorithms*. ICML 2024. arXiv:2311.12424. https://arxiv.org/abs/2311.12424
12. Wu, L., Zhang, C., Cao, Y. (2026). *Looped Transformers with Layer Normalization Provably Learn the Power Method*. arXiv:2606.00605, 2026-05-30. https://arxiv.org/abs/2606.00605
13. *Depth Is Not Enough: Compositional Generalization in Looped Transformers*. arXiv:2612.12889, 2026-12-08. https://arxiv.org/abs/2612.12889
14. *When Do Two Hops Suffice? Learning Reusable Composition in Looped Transformers*. arXiv:2612.15632, 2026-12-09. https://arxiv.org/abs/2612.15632
15. Geiping, J., McLeish, S., et al. (2025). *Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach*（Ouro 原始论文）. arXiv:2502.05171, 2025-02-07. https://arxiv.org/abs/2502.05171
15b. Zhu, R.-J., Wang, Z., et al. (2025). *Scaling Latent Reasoning via Looped Language Models*（Ouro 开源模型族论文）. arXiv:2510.25741, 2025-10-29. https://arxiv.org/abs/2510.25741
16. McLeish, S., Li, A., et al. (2025). *Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence*. arXiv:2511.07384, 2025-11-10. https://arxiv.org/abs/2511.07384
17. Alabdulmohsin, I., Zhai, X. (2025). *Recursive Inference Scaling (RINS): A Winning Path to Scalable Inference in Language and Multimodal Systems*. arXiv:2502.07503, 2025-02-11. https://arxiv.org/abs/2502.07503
18. Prairie, H., Novack, Z., Berg-Kirkpatrick, T., Fu, D. Y. (2026). *Parcae: Scaling Laws for Stable Looped Language Models*. arXiv:2604.12946, 2026-04-14. https://arxiv.org/abs/2604.12946
19. Schwethelm, K., Rueckert, D., Kaissis, G. (2026). *How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models*. arXiv:2604.21106, 2026-04-22. https://arxiv.org/abs/2604.21106
20. Lee, R., Biloki, J., Hu, E. J., May, J. (2026). *Sparse Layers Are Critical to Scaling Looped Language Models*. arXiv:2605.09165, 2026-05-09. https://arxiv.org/abs/2605.09165
21. Marchenko, A., et al. (2026). *Closing the Loop: Practical Training Recipes for Looped Language Models*. arXiv:2610.00673, 2026-09-30. https://arxiv.org/abs/2610.00673
22. Li, S., Zhang, Y., Guo, J., Gu, Q., Wang, M. (2026). *DeepLoop: Depth Scaling for Looped Transformers*. arXiv:2607.13491, 2026-07-15. https://arxiv.org/abs/2607.13491
23. Kuo, H.-Y., Chayti, E. M., Reizinger, P., Brendel, W., Jaggi, M. (2026). *Stabilizing Extrapolation in Looped Transformers via Learned Stochastic Stopping*. arXiv:2606.29983, 2026-06-29. https://arxiv.org/abs/2606.29983
24. Zhao, X., Xu, H., Wang, K., et al. (2026). *Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals (LoopRes)*. arXiv:2611.31094, 2026-11-23. https://arxiv.org/abs/2611.31094
25. *DeltaLoop: Controlling Residual Writes in Looped Transformers*. arXiv:2612.22671, 2026-12-14. https://arxiv.org/abs/2612.22671
26. Bae, S., Fisch, A., Harutyunyan, H., Ji, Z., Kim, S., Schuster, T. (2024). *Relaxed Recursive Transformers: Effective Parameter Sharing with Layer-wise LoRA*. arXiv:2410.20672, 2024-10-28. https://arxiv.org/abs/2410.20672
27. *Towards Looped Models Done Right, Part I: Topology, Input Injection, Recurrent-State Design*. arXiv:2610.23036, 2026-10-16. https://arxiv.org/abs/2610.23036
28. Zhu, L., Wang, S., Wang, X., Bai, J., Wang, B., Bai, X. (2026). *Mixture-of-Loops Transformer (MoLT)*. arXiv:2611.34923, 2026-11-25. 代码：https://github.com/hustvl/MoLT
29. *MoTA: Moment-Tilted Attention for Looped Transformers*. arXiv:2611.39477, 2026-11-29. https://arxiv.org/abs/2611.39477
30. *HelixLoop: Scaling Looped Transformers with Loop Transition Blocks*. arXiv:2612.24497, 2026-12-15. https://arxiv.org/abs/2612.24497
31. *Orthogonal Looped Transformer (OLT)*. arXiv:2612.24410, 2026-12-15. https://arxiv.org/abs/2612.24410
32. *Light the Corners: Slot-Memories Control Information Highways over Loops*. arXiv:2612.19736, 2026-12-12. https://arxiv.org/abs/2612.19736
33. *Scaling Latent Width: Dynamic-Width Looped Transformers for Non-Monotonic Constraint Satisfaction*. arXiv:2612.14915, 2026-12-09. https://arxiv.org/abs/2612.14915
34. Deng, C., Zhang, Y., Zhu, R.-J., Xu, Y., Liu, J., Ng, T. S. E., Chen, H. (2026). *LT²: Linear-Time Looped Transformers*. arXiv:2605.20670, 2026-05-20. https://arxiv.org/abs/2605.20670
35. Zeitoun, A., Torroba-Hennigen, L., Kim, Y. (2026). *Hyperloop Transformers*. arXiv:2604.21254, 2026-04-23. https://arxiv.org/abs/2604.21254
36. Yu, C., Shu, X., Wang, Y., et al. (2026). *SpiralFormer: Looped Transformers Can Learn Hierarchical Dependencies via Multi-Resolution Recurrence*. arXiv:2602.11698, 2026-02-12. https://arxiv.org/abs/2602.11698
37. *MeSH: Memory-as-State-Highways for Recursive Transformers*. arXiv:2510.07739, 2025-10-09. https://arxiv.org/abs/2510.07739
38. Jolicoeur-Martineau, A. (2025). *Less is More: Recursive Reasoning with Tiny Networks*. arXiv:2510.04871, 2025-10-06. https://arxiv.org/abs/2510.04871
39. Fan, Y., Svete, A., Lee, K. (2026). *Bridging the Gap Between Latent and Explicit Reasoning with Looped Transformers*. arXiv:2606.31779, 2026-06-30. https://arxiv.org/abs/2606.31779
40. Yu, Q., He, Z., Li, S., Xun, Z., Zhang, J., Xu, J., He, D. (2025). *Enhancing Auto-regressive Chain-of-Thought through Loop-Aligned Reasoning*. arXiv:2502.08482, 2025-02-12. https://arxiv.org/abs/2502.08482
41. *Distill to Loop: Turning Pretrained Diffusion Transformers into Looped Models with Adjustable Depth (Dooop)*. arXiv:2611.31977, 2026-11-24. https://arxiv.org/abs/2611.31977
42. *Don't Restart the Loop: Carrying State in Looped Diffusion Language Models*. arXiv:2612.24815, 2026-12-15. https://arxiv.org/abs/2612.24815
43. *Enabling Dynamic Computation in Looped LMs*（Ouro KV-cache 修复）. arXiv:2610.09013, 2026-10-06. https://arxiv.org/abs/2610.09013
44. Schwethelm, K., Rueckert, D., Kaissis, G. (2026). *Depth-adaptive Inference of Looped Language Models via Continuous Depth Batching*. arXiv:2608.09444, 2026-08-10. https://arxiv.org/abs/2608.09444
45. Cho, S., Cui, L., Kim, S., Han, D., Han, I. (2026). *LoopSpec: Pipelined Self-Speculative Decoding for Looped Transformers*. arXiv:2609.17184, 2026-09-15. https://arxiv.org/abs/2609.17184
46. *LoopMax: Aggressive Speculative Decoding for Looped Transformers*. arXiv:2612.11533, 2026-12-07. https://arxiv.org/abs/2612.11533
47. *LoopD: Diffusion Drafting for Looped Language Models*. arXiv:2612.03418, 2026-12-02. https://arxiv.org/abs/2612.03418
48. *LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models*. arXiv:2612.26350, 2026-12-16. https://arxiv.org/abs/2612.26350
49. *LoopTransX: Lossless Acceleration of Looped Transformer Decoding on Mobile NPUs*. arXiv:2612.08874, 2026-12-05. https://arxiv.org/abs/2612.08874
50. Movahedi, S., et al. (2026). *Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers*. arXiv:2606.18206, 2026-06-16. https://arxiv.org/abs/2606.18206
51. *SCORE: Replacing Layer Stacking with Contractive Recurrent Depth*. arXiv:2603.10544, 2026-03-11. https://arxiv.org/abs/2603.10544
52. Pappone, F., Crisostomi, D., Rodolà, E. (2025). *Two-Scale Latent Dynamics for Recurrent-Depth Transformers*. arXiv:2509.23314, 2025-09-27. https://arxiv.org/abs/2509.23314
53. Mohtashami, A., Pagliardini, M., Jaggi, M. (2023). *CoTFormer: A Chain-of-Thought Driven Architecture with Budget-Adaptive Computation Cost at Inference Time*. arXiv:2310.10845, 2023-10-16. https://arxiv.org/abs/2310.10845
54. Chen, Y., et al. (2025). *Inner Thinking Transformer: Leveraging Dynamic Depth Scaling to Foster Adaptive Internal Thinking*. arXiv:2502.13842, 2025-02-19. https://arxiv.org/abs/2502.13842
55. Jeddi, A., Ciccone, M., Taati, B. (2026). *LoopFormer: Elastic-Depth Looped Transformers for Latent Reasoning via Shortcut Modulation*. arXiv:2602.11451, 2026-02-11. https://arxiv.org/abs/2602.11451
56. Kohli, H., Parthasarathy, S., Sun, H., Yao, Y. (2026). *Loop, Think, & Generalize: Implicit Reasoning in Recurrent-Depth Transformers*. arXiv:2604.07822, 2026-04-09. https://arxiv.org/abs/2604.07822
57. *Scaling Laws for Looped Mixture of Experts*. arXiv:2609.40316, 2026-09-30. https://arxiv.org/abs/2609.40316
58. Wang, S., Zhang, G., Luo, K., et al. (2026). *SMELT: Scaling Laws for Compute-Matched MoE Looped Transformers*. arXiv:2609.01343, 2026-09-01. https://arxiv.org/abs/2609.01343
59. *Scaling Looped MoE Language Models under Matched Budgets: Information Flow and Parameter Allocation*. arXiv:2611.34276, 2026-11-25. https://arxiv.org/abs/2611.34276
60. *DuoMI: Dual Mutual Information Regularization for Expert Reuse in Looped Transformers*. arXiv:2611.33952, 2026-11-25. https://arxiv.org/abs/2611.33952
61. Lu, D., Li, R., et al. (2026). *Where KV-Cache Error Lives in Looped Language Models: A Diagnostic Study of Ouro and Huginn*（Huginn-0125，32 循环）. arXiv:2610.41825, 2026-10-30. https://arxiv.org/abs/2610.41825
62. Mu, Z., Wang, Z., et al. (2026). *Cross-Loop Query Handoff: How Later Loops Redirect Two-Hop Retrieval in the Ouro Looped Language Models*. arXiv:2610.34639, 2026-10-25. https://arxiv.org/abs/2610.34639
63. *Running Fewer Loops Removes Refusal Behaviour in Recurrent-Depth Language Models*. arXiv:2610.15218, 2026-10-10. https://arxiv.org/abs/2610.15218
64. Olszowiec, P., Tomaszewska, P., et al. (2026). *Monitoring Latent Reasoning in Looped Language Models*. arXiv:2610.18127, 2026-10-13. https://arxiv.org/abs/2610.18127
65. Wang, W., Reid, F., et al. (2026). *Looped Transformers under the Jacobian Lens: Does the Global Workspace Survive Recurrence?* arXiv:2609.01924, 2026-09-01. https://arxiv.org/abs/2609.01924
66. *Looped Transformers Share One Feature Space and Repair Removed Features*（含蛋白质模型 recAMPLIFY 与 Ouro 的 SAE 分析）. arXiv:2612.21288, 2026-12-14. https://arxiv.org/abs/2612.21288
67. García, G. G., Padrés Masdemont, A., Grillo, N., Ros-Giralt, J., Behboodi, A., Conchello Vendrell, V. (2026). *From Chain-of-Thought to Loops: Non-Autoregressive Latent Reasoning via Looped Transformers*. arXiv:2610.11472, 2026-10-08. https://arxiv.org/abs/2610.11472
68. *Thinking is Talking: Looped Transformers Natively Support Latent Communication*. arXiv:2612.16395, 2026-12-10. https://arxiv.org/abs/2612.16395
69. *Think Deep, Speak Once: Relit, A Recursive Latent Implicit Transformer Framework*. arXiv:2608.08113, 2026-08-08. https://arxiv.org/abs/2608.08113
70. *Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting*. arXiv:2611.38273, 2026-11-27. https://arxiv.org/abs/2611.38273
71. *Loo-P beyond Language: Scaling Looped Transformers with Structured Residuals*. arXiv:2611.36567, 2026-11-26. https://arxiv.org/abs/2611.36567
72. Chen, L., Li, J., Liang, C., Lao, N., Liu, Q. (2026). *Training-Free Looped Transformers*. arXiv:2605.23872, 2026-05-22. https://arxiv.org/abs/2605.23872
73. *Rectifying Latent Dynamics inside Looped Transformers*（overthinking 分析）. arXiv:2611.37814, 2026-11-27. https://arxiv.org/abs/2611.37814
74. *The Dynamics of Channel Dominance in Looped Transformers*. arXiv:2612.21667, 2026-12-14. https://arxiv.org/abs/2612.21667
75. Tang, G., Jiang, S., Chang, H., et al. (2026). *LoopRPT: Reinforcement Pre-Training for Looped Language Models*. arXiv:2603.19714, 2026-03-20. https://arxiv.org/abs/2603.19714
76. Shomali, B., Frey, M., Berghaus, D., Koehler, J., Ali, M. (2026). *LoopMTP: A Looped Transformer Guided by Latent Multi-Token Prediction*. arXiv:2608.03624, 2026-08-04. https://arxiv.org/abs/2608.03624
77. Fu, H., Guo, T., Wang, Z., et al. (2026). *DiscoLoop: Looping Discrete Embeddings and Continuous Hidden States for Multi-hop Reasoning*. arXiv:2607.00341, 2026-07-01. https://arxiv.org/abs/2607.00341
78. O'Neill, J., Reid, F. (2026). *Looped Latent Attention: Cross-Loop KV Compression for Looped Transformers*. arXiv:2607.15456, 2026-07-16. https://arxiv.org/abs/2607.15456
79. *Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents*. arXiv:2611.39694, 2026-11-29. https://arxiv.org/abs/2611.39694
80. *Expressivity Gains and Frozen-KV Bottlenecks in Looped Transformers*. arXiv:2612.12433, 2026-12-08. https://arxiv.org/abs/2612.12433
81. Vendrell, V. C., Masdemont, A. P., Grillo, N., Ros-Giralt, J., Behboodi, A., Massoli, F. V. (2026). *Memory-Efficient Looped Transformer: Decoupling Compute from Memory in Looped Language Models*. arXiv:2605.07721, 2026-05-08. https://arxiv.org/abs/2605.07721
82. *SinkLoop: Aligned Shallow-Prefill KV Reuse for Long-Context Recurrent-Depth Language Models*. arXiv:2612.26528, 2026-12-16. https://arxiv.org/abs/2612.26528
83. *LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers*. arXiv:2612.17080, 2026-12-10. https://arxiv.org/abs/2612.17080
84. *RAMP: Recurrent Adaptive Mixed Precision for Efficient Prefill in Recurrent-Depth Language Models*. arXiv:2610.13041, 2026-10-09. https://arxiv.org/abs/2610.13041
85. *Meet the Future Halfway: Foresight-Guided Speculative Decoding for Looped Transformers*. arXiv:2611.40037, 2026-11-29. https://arxiv.org/abs/2611.40037
86. *Speculative Loop: An Empirical Analysis of Draft Depth for Loop Transformers*. arXiv:2612.00989, 2026-12-01. https://arxiv.org/abs/2612.00989
87. *LoopFold: Parallelizing Recurrent Depth in Looped Transformers*. arXiv:2610.35556, 2026-10-26. https://arxiv.org/abs/2610.35556
88. *CED-Loop: Depth Looping for Memory-Bound Decoder Inference*. arXiv:2612.07005, 2026-12-04. https://arxiv.org/abs/2612.07005
89. *LoopDAS: Delta-Guided Activation Sparsity for Efficient Inference in Looped Language Models*. arXiv:2612.15005, 2026-12-09. https://arxiv.org/abs/2612.15005
90. *LoopDelta: Internal Bit Allocation for Cross-Loop Residual KV Codecs*. arXiv:2612.21564, 2026-12-14. https://arxiv.org/abs/2612.21564
91. *Adaptive Depth in Looped Transformers: Diagnosing Learned Halting Gates and Trajectory Readouts*. arXiv:2607.20519, 2026-07-08. https://arxiv.org/abs/2607.20519
92. *Spherical Fixed-Point Reasoners: Adaptive Loop Halting on the Hypersphere*. arXiv:2610.25646, 2026-10-19. https://arxiv.org/abs/2610.25646
93. *Improving Test-Time Scaling with Adaptive Looped Transformers*. arXiv:2609.35748, 2026-09-28. https://arxiv.org/abs/2609.35748
94. *The Cost of Pruning Looped Language Models*. arXiv:2612.20448, 2026-12-13. https://arxiv.org/abs/2612.20448
95. O'Neill, J., Reid, F. (2026). *Trading Loops for Layers: Distilling Recurrent-Depth Transformers into Feed-Forward Students*. arXiv:2612.26865, 2026-12-16. https://arxiv.org/abs/2612.26865
96. *Autonomous Self-Optimization of a Variable-Loop Transformer*. arXiv:2612.19950, 2026-12-12. https://arxiv.org/abs/2612.19950
97. *Recurrent Self-Improvement: Dynamic Cross-Loop On-Policy Distillation for Looped Language Models*. arXiv:2610.10623, 2026-10-07. https://arxiv.org/abs/2610.10623
98. Geiping, J., Yang, X., Su, G. (2025). *Efficient Parallel Samplers for Recurrent-Depth Models and Their Connection to Diffusion Language Models*. arXiv:2510.14961, 2025-10-16. https://arxiv.org/abs/2510.14961
99. *LoopDVR: Looped Transformer for Efficient Dense Visual Recognition*. arXiv:2611.32067, 2026-11-24. https://arxiv.org/abs/2611.32067
100. *LoopHR: Efficient High-Resolution Image Generation via Detail-Aware Loop Allocation*. arXiv:2612.09152, 2026-12-05. https://arxiv.org/abs/2612.09152
101. *VeloLoop: Mixture-of-Loops Observation Encoders for Flow-Matching Manipulation Policies*. arXiv:2611.39287, 2026-11-29. https://arxiv.org/abs/2611.39287
102. *LoopViM: Looped Visual Memory Transformer*. arXiv:2612.11715, 2026-12-07. https://arxiv.org/abs/2612.11715
103. *BiLoopFormer: Reusing a Shared Transformer Stack Forward and Backward for Vision*. arXiv:2612.03102, 2026-12-02. https://arxiv.org/abs/2612.03102
104. *LoopVAE: Recurrent Depth Across Scales for Visual Tokenization*. arXiv:2609.11516, 2026-09-10. https://arxiv.org/abs/2609.11516
105. *IGGLoop: Instance-Grounded Gaussian Looped Transformer for Feed-Forward 4D Driving Scene Reconstruction*. arXiv:2611.41178, 2026-11-30. https://arxiv.org/abs/2611.41178
106. *Recurrent-Depth VLA: Implicit Test-Time Compute Scaling of Vision-Language-Action Models via Latent Iterative Reasoning*. arXiv:2602.07845, 2026-02-08. https://arxiv.org/abs/2602.07845
107. *Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling*. arXiv:2611.36219, 2026-11-26. https://arxiv.org/abs/2611.36219
108. *LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers*. arXiv:2612.06316, 2026-12-03. https://arxiv.org/abs/2612.06316
109. *Mixture of Looped Modalities*. arXiv:2611.41582, 2026-11-30. https://arxiv.org/abs/2611.41582
110. *LoopChem: Addressing Representation Alignment and Derivation-State Decay across Loops in Molecular String Generation*. arXiv:2612.14519, 2026-12-09. https://arxiv.org/abs/2612.14519
111. *Graph-Looped Transformer*. arXiv:2612.23876, 2026-12-15. https://arxiv.org/abs/2612.23876
112. *Short-term Multi-region Electricity Demand Forecasting Using Multitasking Weight-tied Recursive Networks*. arXiv:2612.29763, 2026-12-17. https://arxiv.org/abs/2612.29763
113. *What Survives a Loop? A Shared Decision Model for Encoders and Decoders*. arXiv:2611.40948, 2026-11-30. https://arxiv.org/abs/2611.40948

### 一手网源（均于 2026-12-21 实测可访问）

- **[W1]** 智谱 Z.ai 官方博客：*GLM-5.4: Toward Generalized Coding with Our First Loop Transformer*，2026-11-23。https://z.ai/blog/glm-5.4 （HTTP 200；正文取自页面 JS bundle，含三项 750B 架构改造、30B iso-parameter 消融、推理速度等一手数据）
- **[W2]** Hacker News 讨论：*GLM-5.4: Toward generalized coding with our first loop transformer*，1191 分 / 637 评论，2026-11-23。https://news.ycombinator.com/item?id=50609685
- **[W3]** Hacker News 头版：*Mixture-of-Loops Transformer*（arXiv:2611.34923），2026-12-20。https://news.ycombinator.com/item?id=50982646
- **[W4]** MoLT 官方代码仓（华科 hustvl）：https://github.com/hustvl/MoLT （HTTP 200）
- **[W5]** Sebastian Raschka：*Mistral 5 Architecture Notes*，2026-12（用于对照：Mistral 5 采用 DSA 稀疏注意力 + MoE，非循环架构）。https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html
- **[W6]** arXiv 检索：`all:"looped transformer"` 共 284 条结果（2026-12-21 查询）；2026-11 月 25+ 篇、2026-12 月至今 35+ 篇。https://arxiv.org/search/?query=%22looped+transformer%22&searchtype=all

### 历史背景文献（非 arXiv 或早期奠基，未计入 116 篇核实集）

- Graves, A. (2016). *Adaptive Computation Time for Recurrent Neural Networks*. arXiv:1603.08983.
- Banino, A., Balaguer, J., Blundell, C. (2021). *PonderNet: Learning to Ponder*. arXiv:2107.05407.
- Takase, S., Kiyono, S. (2021/2023). *Lessons on Parameter Sharing across Layers in Transformers*. arXiv:2104.06022.
- Bulatov, A., Kuratov, Y., Burtsev, M. (2022). *Recurrent Memory Transformer*. NeurIPS 2022. arXiv:2207.06881.
- Tan, S., Shen, Y., Chen, Z., Courville, A., Gan, C. (2023). *Sparse Universal Transformer*. EMNLP 2023. arXiv:2310.07096.
- Bae, S., et al. (2025). *Relaxed Recursive Transformers: Effective Parameter Sharing with Layer-wise LoRA*. arXiv:2410.20672（同 [26]）。
- Chowdhury, J. R., Caragea, C. (2024). *Investigating Recurrent Transformers with Dynamic Halt*. arXiv:2402.00976.
- Heo, J., et al. (2025). *RingFormer: Rethinking Recurrent Transformer with Adaptive Level Signals*. Findings of ACL 2025.
- Csordás, R., et al. (2024). *MoEUT: Mixture-of-Experts Universal Transformer*.
- Reid, M., Marrese-Taylor, E., Matsuo, Y. (2021). *Subformer: Exploring Weight Sharing for Parameter Efficiency in Generative Transformers*. EMNLP 2021.
- Dabre, R., Fujita, A. (2019). *Recurrent Stacking of Layers for Compact Neural Machine Translation Models*. AAAI 2019.
- Li, G., Li, Y. (2021). *Recurrent Multiple Shared Layers in Depth for Neural Machine Translation*. arXiv:2108.10417.
- Merrill, W., Sabharwal, A. (2025). *The Exact Expressive Power of Transformers with Padding* 与 *A Little Depth Goes a Long Way: The Expressive Power of Log-Depth Transformers*. NeurIPS 2025.
- Raposo, D., et al. (2024). *Mixture-of-Depths: Dynamically Allocating Compute in Transformer-Based Language Models*. arXiv:2404.02258.
- Wang, G., et al. (2025/2026). *Hierarchical Reasoning Model (HRM)*. arXiv:2506.21734；*HRM-Text*. arXiv:2605.20613.
- Koishekenov, Y., Lipani, A., Cancedda, N. (2025). *Encode, Think, Decode: Scaling Test-Time Reasoning with Recursive Latent Thoughts*. arXiv:2510.07358.
- Hao, S., et al. (2025). *Training Large Language Models to Reason in a Continuous Latent Space*.
- Chen, X., et al. (2025). *Reasoning beyond Language: ...* arXiv:2505.16782.
- Wu, B., et al. (2025). *Parallel ...* arXiv:2510.24824.
- BeNice! *Closing Looping's Inference-Memory Gap via KV-Sharing*. arXiv:2610.31633.
- Zhu, R.-J., et al. (2025). *LT2 / linear-time looped transformers* 同 [34]；另见 arXiv:2507.06203（循环模型并行采样相关）。
- Marchenko, A., et al. *Closing the Loop* 同 [21]。

---

## 附录 A：信源纪律与核实方法

1. **arXiv 编号核实**：报告引用的 116 篇 arXiv 论文全部于 2026-12-21 用 3 线程并发抓取 `https://arxiv.org/abs/<id>` 页面，从页面 meta `citation_title` / `citation_date` 核对标题与日期，0 个失败、0 个错号；初核中发现并修正 2 处编号错位（"Thinking is Talking" 实为 2612.16395 而非 2612.16392；剔除 1 篇误纳入的无关 RL 论文 2612.29924）。
2. **一手优先**：GLM-5.4 的架构细节（28 层循环两次、门控渐进更新、混合 KV、稀疏注意力索引复用、30B iso-parameter 消融、200/70–80 tokens/s）全部取自 z.ai 官方博客 JS bundle 原文；社区传闻（如"开源时间"）以官方"完成安全加固后负责任开源"表述为准，不采信二手夸张说法。
3. **热度证据**：HN 分数取自 Algolia API（2026-12-21 抓取）；arXiv 论文密度（284 条、11 月 25+ 篇、12 月 35+ 篇）取自 arXiv API `all:"looped transformer"` 检索与逐周列表统计。
4. **未采信内容**：中文媒体上关于 GLM-5.4 的二手夸张表述（具体跑分、对标型号排名等）在无官方技术报告佐证前一律不写入正文；Mistral 5 的架构仅用于对照（经 Raschka 架构笔记确认其为 DSA + MoE，非循环），不做性能评价。
5. **可复现性**：核实脚本、候选语料 JSON、HN/arXiv 原始抓取留存于任务工作目录 `outputs/new-direction-2026-12-21/sources/`。

---

## 附录 B：与知识库既有报告的关系

本报告是 knowledge-base `models/` 分类下第 45 个话题，与既有报告的切分：

| 既有报告 | 关系 |
|---|---|
| `linear-attention/` | **正交效率轴**：线性注意力改的是注意力核（softmax→线性/SSM），循环改的是深度权重绑定；LT² [34] 是两者叠加的实例。 |
| `adaptive-compute/` | 该报告把 looped LM 停机门作为"自适应算力六路线"之一（侧引 4 篇）；本报告则聚焦循环架构本体（116 篇）。 |
| `latent-cot/` | 隐式 CoT 是循环 Transformer 的主要用途之一；本报告覆盖其架构载体，两者在 Ouro/RINS/HRM 处交叉。 |
| `moe-architecture/` | 该报告侧引 2 篇 Looped MoE；本报告 §6.1 系统报告 Looped MoE 子方向（4 篇 + 联合缩放定律）。 |
| `test-time-scaling/`、`test-time-intelligence/` | 循环是 TTS 的"深度轴"实现（与 token 轴并列）；本报告报告机制本身。 |
| `inference-optimization/` | §4 的 KV 压缩/自投机解码/连续深度批处理是该主题在循环架构下的专门化。 |

*报告生成日期：2026-12-21。语料截止：arXiv 2026-12-18 提交批次 + 12 月最新论文；工业信源截止 2026-12-20。*
