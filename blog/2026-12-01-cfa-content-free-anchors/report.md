# 用随机 token 锚住能力：CFA 如何解决 RL 后训练的隐性遗忘

| 元信息 | 内容 |
|---|---|
| 发布日期 | 2026-12-01 |
| 前沿方向 | 强化学习后训练 / 灾难性遗忘 / 正则化方法 |
| 论文来源 | Kumar 等，《CFA: Mitigating Forgetting in RL Post-Training with Content-Free Anchors》（UCLA、Google Research；ICLR 2027 在投） |
| arXiv | [2611.39202](https://arxiv.org/abs/2611.39202)（2026-11-29 提交，v1） |
| 一句话概括 | RL 后训练对单一新域的微调会在平均分掩盖下静默摧毁模型的尾部能力，而用**完全随机的 token 序列**做函数级锚定，就能把最差十分位的遗忘压到 10% 以内，无需任何真实数据。 |

## 一、背景与问题：平均分是一张"遮羞布"

RLHF、RLVR 及其变体是当前把预训练模型适配到新能力的默认配方，业界普遍带着一个乐观假设：on-policy RL 与基础策略的 KL 距离很小（Shenfeld et al., 2026）、奖励方差起到隐式正则作用（Lai et al., 2025）、RL 的 mode-seeking 特性比 SFT 的 mode-covering 更能保住旧能力（Chen et al., 2026，即普林斯顿的 *Retaining by Doing*）。于是"在新域上 RL 一把然后直接上线"成了常见做法。

这篇论文用实验表明：这个结论只在**预训练语料大概率已经覆盖的基准**上成立。作者在多模态模型 Qwen3-VL（2B/4B/8B 三个规模）上，对 MRCL 基准中的单一新域做 RL 后训练（GRPO/GSPO），再在包含 10 个外部基准的通用能力套件上评测，发现：

- **CountBenchQA 相对基座最多下降 67%**，局部题目下降高达 80%；同一轮训练中 STEM、推理类基准却在**涨分**；
- 套件平均分把两者抵消，显示"几乎没有遗忘"；
- 在 MedBookVQA 域上，无正则 GRPO（wd=0）取得 99.8% 的域内精度，却录得本研究最严重的 **−67.4% 最差十分位退化**；
- 退化不是语言流畅性丧失：模型仍输出结构完整、措辞通顺的推理链，但推理链与图像内容的对应关系退化为三种典型故障——**虚构实例、捷径答案、放弃验证**。

作者为此提出 **worst-$k$ 曲线**作为新的报告口径：受影响最严重的 $k$ 个域外基准的平均相对变化，用来暴露平均分掩盖的尾部崩塌。这对生产系统的评测设计是直接的警示：**模型上线前的回归评测必须看最差尾部，不能看 suite 均值**。

## 二、核心方法：锚点需要的是"覆盖"，不是"相关"

### 2.1 旧防线的共同假设

已有的抗遗忘手段——参数重要性惩罚（EWC）、回放缓冲、对参考策略的 KL 正则、近期的 CPO（Luo et al., 2026，无回放的参数位移惩罚）——都隐含同一个假设：**约束模型所用的锚点集必须代表被保护的真实能力**。但保护少数可预见域已经很贵，想保护"通用能力"则要求锚点几乎覆盖整个预训练分布，实践上不可行，且直接拿评测集做锚点属于作弊。

论文的关键反直觉发现是：**这个假设并不承重**。由均匀随机 token 构成的、与任何能力都无关的"无内容锚点"（content-free anchors），在预算达到 N=640 后即追平、在 worst-1 指标上超过横跨五个能力维度精选的真实数据锚点集（RDA）。

### 2.2 CFA 目标函数

冻结预训练策略 $\pi^*$ 作为参考，在固定锚点集上只做一次 no-grad 前向并缓存输出；训练中惩罚当前策略 $\pi_\theta$ 与参考策略**下一 token 分布**的偏离。设 token embedding 矩阵为 $E \in \mathbb{R}^{V\times d}$，定义核 $K=\frac{1}{d}EE^\top$，则：

$$
\mathcal{L}_{\text{anchor}}=\frac{\lambda}{BT}\sum_{i=1}^{B}\sum_{t=1}^{T}\tilde{w}_{t}^{(i)}\cdot\mathrm{MMD}_{\phi}^{2}\!\left(\pi_{\theta}(\cdot\mid c_{<t}^{(i)}),\,\pi^{*}(\cdot\mid c_{<t}^{(i)})\right)
$$

其中 MMD 在模型**自己的 token embedding 空间**中有闭式解，无需采样：

$$
\mathrm{MMD}_{\phi}^{2}(\pi_\theta,\pi^*)=\big\|\mathbb{E}_{v\sim\pi_\theta}[\phi(v)]-\mu_t^*\big\|_2^2=(\pi_\theta-\pi^*)^\top K(\pi_\theta-\pi^*)
$$

每位置计算成本 $\mathcal{O}(Vd)$。总目标为 $\mathcal{L}=\mathcal{L}_{\text{RL}}+\mathcal{L}_{\text{anchor}}$。

两个设计选择值得展开：

1. **为什么用 embedding-MMD 而不是 KL**：离散 KL 把每个 token 视为等距、互不相干的类别，良性改写与语义崩坏受到同等惩罚；MMD 在 embedding 空间度量，"意思相近的换词"几乎不被罚，语义漂移才被罚。
2. **$\tilde{w}_t$ 是 Fisher/varentropy 权重**：在模型真正面临"决策分叉"的少数活候选 token 处加大权重，在近均匀与近确定两端都趋于零。消融证明去掉该权重后，两种散度、两种锚点下的保持效果都一致下降。

### 2.3 理论：CFA 是换了度量矩阵的 EWC

论文在参考策略附近证明（Propositions 1–3，Corollaries 1–2）：离散 KL 与 embedding-MMD 是**同一个 Gauss-Newton 模板**，只差度量矩阵——KL 诱导 Fisher-Rao 度量 $M_{\mathrm{KL}}=\mathrm{diag}(1/\pi^*)$，而 MMD 处处恰为二次型，$M_{\mathrm{MMD}}=2K$。经由参数 Jacobian 拉回后：**KL 正则的领头项恰好就是 EWC 的 Fisher 信息惩罚，CFA 则是把 Fisher-Rao 度量换成 $K$、再加自适应 varentropy 权重的同一配方**。EWC 与 CFA 只是度量不同。

更核心的是**传递系数**（transfer coefficient）：

$$
\kappa_S(\tau\|\nu):=\sup_{u\in S,\;u^\top G_\tau u>0}\frac{u^\top G_\tau u}{u^\top G_\nu u}
$$

即被保护能力 $\tau$ 的曲率与锚点分布 $\nu$ 的曲率在训练实际移动子空间 $S$ 上的最大广义特征值。锚点损失为 $\varepsilon$ 时，能力 $\tau$ 上的漂移二阶意义下不超过 $\kappa_S\varepsilon$（Theorem 1）；$\kappa_S=\infty$ 意味着存在锚点"看不见"的方向。由此得出三条清晰结论：

- 锚点内容只通过 $\kappa_S$ 起作用——**锚点要提供的是方向覆盖，而不是语义相关性**；
- 精选锚点在其池的张成空间内 $\kappa_S$ 很小，但在空间外永远为无穷大，预算再大也饱和；各向同性的随机锚点最小化最坏情况（Proposition 9），这解释了预算交叉点（Corollary 4）：N≤320 真实锚点高效，N=640 随机锚点追平，N=2560 后随机锚点在 worst-1 上反超；
- 论文同时给出边界：随机锚点能消除的是**连带漂移（collateral drift）**；若新任务本身必须沿某旧能力依赖的方向移动，属于**干扰（interference）**，任何能力盲的正则都挡不住（Theorem 2），此时仍需含内容锚点或减小目标增益。

### 2.4 方法对比

| 方法 | 锚点数据 | 约束对象 | 主要短板 |
|---|---|---|---|
| GRPO + KL | 在线 batch | 词表离散 KL | 改写与崩坏同罚；开销 +37.2% |
| EWC | 真实精选集 | 参数位移（冻结 Fisher） | 曲率陈旧，MedBookVQA-4B 上 −94.1% |
| CPO | 无 | 纯参数位移 | 不约束输出函数；大模型上反而更差 |
| Replay | 真实数据（许可风险） | 输出分布 | 数据获取/版权成本 |
| RDA（本文基线） | 五维精选真实集 | Fisher 加权 MMD | 小预算高效，覆盖随池饱和 |
| **CFA（本文）** | **均匀随机 token，零真实数据** | Fisher 加权 embedding-MMD | 需较大锚点预算；+11.4% 开销 |

## 三、实验与证据

**主实验（九个"域 × 规模"组合，Qwen3-VL 2B/4B/8B）**：CFA 在全部九个组合中把最差十分位变化控制在 **−0.1% ～ −9.1%**；而没有任何一个基线在全网格上可靠安全，各基线的最差崩塌在 −36.0%（GRPO+KL）到 −94.1%（GSPO+EWC）之间。逐域数字：

- Navigation-2B：最差十分位从 GRPO 的 −40.5%、最强基线 CPO 的 −23.0%，降到 CFA 的 **−3.5%**，且域内增益为所有方法最高；RDA 为 −14.1%。
- MedBookVQA-2B：−67.4% → **−0.3%**；同域 4B 规模 GSPO+EWC 出现 −94.1%（DocVQA 从 64.4 崩到 3.8）。
- Puzzle：−24.8% → **−9.1%**；8B 规模 CFA 三域为 −0.1%/−3.6%/−5.5%。

**架构泛化**：超参不变（N=1280, T=2048）直接用于 InternVL3.5-1B 与 Gemma 4 E2B（视觉编码器、语言骨干均不同），MedBookVQA 训练 600 步：相对其正则化的 GSPO，worst-1 遗忘分别从 −43.1% 降到 **−5.1%**、从 −48.0% 降到 **−3.6%**，域内精度持平或更高（78.0 vs 77.9；77.0 vs 68.7）。同一研究还发现"最强基线"随模型而变（GRPO+KL 在 InternVL 上次之，却在 Gemma 上崩 52.7%），意味着想靠逐格挑基线来防遗忘，必须事先知道遗忘结果——不具有可操作性。

**最小可枚举验证**：3 层 MLP，FashionMNIST（Task A）上预训练后用 GRPO 学 ParityMNIST（Task B），Task A 从 88.7% 崩到 16.7%。作者扫了 12 种优化器/参数空间干预（AdamW、SGD、Muon 及变体、SPECTRA、Pion、ISO、L2、CPO），最好也只能保住 47.9–54.2%；而真实回放（86.6%）与随机锚定（86.4%）都接近基座——**决定保持效果的是"是否对参考策略做函数级约束"，而不是缓存真实数据或限制参数移动**。

**成本**：参考策略只在训练前做一次前向并缓存 $\mu_t^*$ 与权重，随即释放显存；每步仅一次锚点 mini-batch 前后向，相对 GSPO 墙钟开销 **11.4%**，显著低于 GRPO+KL 的 37.2%。

## 四、局限与风险

论文附录 J 的自我披露相当坦率，工程采用前必须正视：

1. **护不住视觉编码器**：文本锚点不经过视觉编码器/投影器，CFA 只约束语言模型如何处理视觉 token；实验中遗忘恰好源于此路径（仅对编码器做 EWC 约等于无正则），若退化源自编码器本身，需要冻结编码器或增加图像侧锚点——本文未测。
2. **护不住"干扰型"遗忘**：与目标域高度邻近的能力若与任务更新方向冲突，随机锚点无能为力，需混合真实锚点（50/50 混合在 testbed 中接近纯 CFA，且满足调和均值界，Proposition 11）。
3. **MMD 核有零空间**：在 $K=\frac1d EE^\top$ 零空间内的漂移（均值 embedding 相同的 token 间概率重分配）不被罚；这是对改写的有意容忍，但依赖精细 token 选择的能力不受保护。
4. **规模与设置边界**：主实验最大 8B、单域、最多 600 步；未测多任务序列、长上下文（锚点长 2048，更长位置仅被间接约束）；多数配置单 seed；另两类 VLM 只用单一未调学习率。
5. **理论的保守性**：二阶信任域在训练早期就被实际更新越过；传递系数在生产模型上无法精确计算（只能在合成 testbed 精确测量），论文检验的是理论预测而非理论量本身。
6. **它不是对齐方法**：CFA 让模型贴近参考策略，也会连同参考策略的不良行为一起保住。
7. 论文 2026-11-29 刚提交、尚在 ICLR 2027 在审阶段，结论有待同行复现；代码基于开源 CPO 仓库（github.com/MaolinLuo/CPO）实现，但作者尚未单独放出 CFA 代码。

## 五、工程启示

1. **把 worst-$k$ 纳入后训练的发布门禁**：任何 RL/SFT 后训练流水线，除域内指标外必须固定一个跨能力回归套件，报告最差 $k$ 个基准的相对变化；平均分合格不构成上线理由。
2. **数据合规友好的防遗忘方案**：CFA 全程不使用任何真实、授权或精选数据，锚点即生成即用，对因版权/隐私无法构造回放集的团队（尤其 VLM、医疗、金融域）是可直接落地的路径；实现上仅是 GSPO/GRPO trainer 的一个子类，加一项锚点 mini-batch 损失。
3. **优先选"函数级约束"而非"参数级约束"**：自研抗遗忘正则应作用在输出分布与冻结参考之间，纯权重位移惩罚（L2/CPO）在大规模非线性模型上已被证明不可靠；预计算参考输出并缓存、用完释放参考模型，可把开销压到约 11%。
4. **散度选型**：对生成类模型，embedding 空间 MMD + 决策点加权优于词表 KL，避免"改写被当成遗忘"导致的欠拟合。
5. **预算策略**：锚点紧张（N≈320）时用精选真实锚点；预算到 640+ 可切换/混合随机锚点换取最坏情况保证；邻近目标域的关键能力建议走 50/50 混合锚点。
6. **多模态训练要分别保护编码器与语言侧**：文本锚点不覆盖视觉编码器，关键视觉能力建议配合编码器冻结或图像锚点。
7. 更长流程（多 epoch、多阶段）中应在阶段间刷新参考策略，使保证针对最近 checkpoint 而非遥远基座，并监控论文给出的余项因子（其 600 步实验中锚点侧因子 ≤1.08）。

## 六、参考资料

1. Ramnath Kumar, Jiong Zhang, Wei-Cheng Chang, Fei Wang, Hsiang-Fu Yu, Inderjit Dhillon, Cho-Jui Hsieh. **CFA: Mitigating Forgetting in RL Post-Training with Content-Free Anchors**. arXiv:2611.39202, 2026-11-29. 摘要页：https://arxiv.org/abs/2611.39202 ；HTML 全文：https://arxiv.org/html/2611.39202v1
2. Maolin Luo et al. **CPO / MRCL：持续后训练遗忘基准与无回放参数正则**（本文训练框架与数据来源）。代码与数据：https://github.com/MaolinLuo/CPO ；https://huggingface.co/datasets/MaolinLuo/MRCL
3. Howard Chen, Noam Razin, Karthik Narasimhan, Danqi Chen (Princeton). **Retaining by Doing: The Role of On-Policy Data in Mitigating Forgetting**. arXiv:2510.18874. https://arxiv.org/abs/2510.18874
4. Song Lai et al. **Reinforcement Fine-Tuning Naturally Mitigates Forgetting in Continual Post-Training**. arXiv:2507.05386（v6, 2026-06）. https://arxiv.org/abs/2507.05386
5. James Kirkpatrick et al. **EWC: Overcoming catastrophic forgetting in neural networks**. PNAS, 2017（CFA 的 Gauss-Newton 推广对象）。
6. 作者履历页对本工作的独立记载（Google Research 实习期间完成，ICLR 2027 在投）：https://ramnathkumar181.github.io/assets/Ramnath_CV.pdf
