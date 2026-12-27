# CREMA：不要重要性比率、不要路由器回放，异步 LLM RL 如何做到 200 步不崩

- **发布日期**：2026-12-27
- **前沿方向**：大模型后训练 / 异步强化学习稳定性（Off-policy Policy Gradient）
- **论文来源**：Laurence Aitchison（Mistral AI），*CREMA: Stable RL in LLMs without importance ratios or router replay*，2026-12-24 提交
- **arXiv 链接**：[arXiv:2612.40955](https://arxiv.org/abs/2612.40955)
- **一句话概括**：把「分数中心化（score centering）」和「对 EMA 参考策略的逐 token KL 惩罚」组合成一个更新，并证明该更新恰好是「对数重要性权重方差」的负梯度——于是陈旧生成器的轨迹无需任何重要性采样修正就能稳定训练。

## 一、背景与问题：异步 RL 的两块「创可贴」

工业级 LLM 强化学习几乎必然是**离策略（off-policy）**的：真正产生回答的生成器（generator / sampler）与正在被更新的训练器（trainer）从来不是同一个策略。生成器落后若干个优化步（陈旧度 staleness）、用 FP4/不同推理引擎跑（vLLM），若是 MoE 模型，甚至会把同一个 token 路由到不同专家。这种训练器—生成器错配（Trainer-Generator Mismatch）会引入一种**逐步累积的持久偏差（drift）**：分数函数 $\nabla_\theta \log Q_\theta(a\mid h)$ 在生成器分布下不再是零均值的，于是哪怕乘以一个常数系数，更新里也会凭空多出一个漂移项，训练往往在几十步内彻底崩塌。

主流系统靠两块补丁续命：

1. **逐 token 重要性比率**（PPO、GRPO 系、MiniMax 的 CISPO）：用 $\pi_{\text{trainer}}/\pi_{\text{generator}}$ 乘回梯度并裁剪。但比率是随机乘性修正，会抬高梯度方差；稀有 token 的比率爆炸，裁剪/掩码之后又把漂移重新放了回来。
2. **路由器回放（router replay）**：MoE 场景下记录每个 token 当时走了哪些专家、回放给训练器，工程负担重，且只解决路由不一致这一种错配。

2026 年 9 月 Marek & Ryabinin 的[《Score Centering Stabilizes Off-policy RL》](https://arxiv.org/abs/2609.20807)已经证明：错配不稳定的主因是漂移，并给出加性的分数中心化修正；社区也在 10 月独立验证了「分数中心化 + 训练器-生成器 KL」的组合（[HF 博客](https://huggingface.co/blog/NormalUhr/sfc-kl)）。CREMA 这篇 Mistral 预印本的价值在于把这条路**推到了极端的简洁并补上了收敛理论**：既不用重要性比率，也不用路由器回放，只用三个可解析计算的量，就给出了一个固定、已知的收敛目标。

## 二、核心方法：让更新变成某个损失函数的梯度

记号：$h$ 为前缀（提示 + 已生成回答），$a$ 为下一 token，$r$ 为回合末奖励，$Q_\theta$ 为训练器，$B$ 为固定生成器，$P$ 为固定参考策略。定义对数比率与分数：

$$
\delta_\theta(h,a)=\log\frac{Q_\theta(a\mid h)}{P(a\mid h)},\qquad g_\theta(h,a)=\nabla_\theta\log Q_\theta(a\mid h).
$$

### 2.1 两个零件

**逐 token 的局部 KL 惩罚（K2）**：在每个采样 token 的损失上加 $\lambda\delta_\theta^2/2$，求导给出 $\lambda\delta_\theta g_\theta$。它是逐前缀反向 KL 的无偏梯度，且是**局部**的——后一个 token 的 KL 不会反过来奖励前面的选择（这一点很关键，见第四节）。

**分数中心化**：token 由另一个模型 $B$ 采样时，分数均值不再为零。修法是减去生成器下的分数均值 $\bar g_\theta(h)=\sum_{a'}B(a'\mid h)\,g_\theta(h,a')$。只要保存了生成器的下一 token 概率，这个量在词表上**精确可算、无需额外采样**；它本质上是 $\sum_{a'}B(a')\log Q_\theta(a')$ 的梯度。中心化后期望更新退化为一个协方差：

$$
\mathbb E[\Delta_\theta\mid h]=\mathrm{Cov}_B(c,\,g_\theta),
$$

与「减去条件均值基线」完全等价，但基线不用学。在 logits 参数化下，中心化分数简洁到只剩 $e_a-B$。

### 2.2 CREMA 更新

CREMA 把两者刻意组合，并要求**中心化作用于乘以整个更新的系数（含 KL 项）**：

$$
\boxed{\;\Delta_\theta=\Big[(r-\bar r)-\lambda\big(\delta_\theta(h,a)-\bar\delta_\theta(h)\big)\Big]\big(g_\theta(h,a)-\bar g_\theta(h)\big)\;}
$$

其中 $\bar r$ 是同提示其他 $K-1$ 条回答的平均奖励，$\bar\delta_\theta(h)=\sum_{a'}B(a'\mid h)\delta_\theta(h,a')$ 称为 **KL 基线**。注意式中**没有任何重要性比率**。参考策略 $P$ 取训练器权重的 EMA（衰减 0.85），生成器每 8 个优化步刷新一次——锚点移动速度与生成器刷新频率因此解耦。

### 2.3 目标分布与核心定理

固定 $B$、$P$ 时，定义生成器的动作价值 $U_B(h,a)=\mathbb E_{z\sim B}[r(haz)]$，则「生成器续写、当前 token 由我选」的带 KL 局部目标的最优解，是参考策略被动作价值做 Gibbs 倾斜后的分布：

$$
T_B(a\mid h)=\frac{P(a\mid h)\,e^{U_B(h,a)/\lambda}}{Z_B(h)},\qquad Z_B(h)=\sum_{a'}P(a'\mid h)e^{U_B(h,a')/\lambda}.
$$

定义非归一化重要性权重 $w_\theta(h,a)=P(a\mid h)e^{U_B/\lambda}/Q_\theta(a\mid h)$，其对数满足 $\lambda\log w_\theta=U_B-\lambda\delta_\theta$——去掉不依赖 $a$ 的基线后，正是更新里的系数。论文据此构造损失

$$
L(\theta)=\mathbb E_{h\sim\nu}\Big[\frac{\lambda}{2}\,\mathrm{Var}_{a\sim B(\cdot\mid h)}[\log w_\theta(h,a)]\Big],
$$

并证明（Proposition 1）：在 $P$、$B$ 对所有训练前缀满支撑的条件下，

$$
\mathbb E[\Delta_\theta]=-\nabla_\theta L(\theta),\qquad L(\theta)=0\iff Q_\theta(\cdot\mid h)=T_B(\cdot\mid h)\ \text{对所有训练前缀}.
$$

证明的核心是「方差的梯度等于分数与对数权重的协方差」$\nabla\mathrm{Var}_B[s]=2\,\mathrm{Cov}_B(s,\nabla s)$，而 $\nabla s=-\lambda g_\theta$。这给出了离策略学习的合法性：**从一个与被更新策略不同的固定生成器采样，只需一条续写，就能得到该损失的无偏梯度**。代价是诚实写明的——每次刷新生成器或更新 EMA，目标本身会移动，命题只保证两次刷新之间的收敛，不提供跨刷新的整体收敛保证。在线性化附录里，作者还给出陈旧续写的遗憾界：若续写分布的全变差距离处处不超过 $\epsilon$，完美拟合陈旧目标的损失至多为 $2\epsilon$（奖励归一化到 $[0,1]$）。

### 2.4 为什么还需要 KL 基线：方差不是免费的

分数中心化只对齐期望，不改变方差。在目标点处 $U_B-\lambda\delta_\theta=\lambda\log Z_B$ 对所有 token 是常数，若不减基线，这个常数乘在零均值分数上纯属噪声。论文用一个两 token 玩具例（$K=16$，以两条 logit 更新的协方差迹度量方差）给出：

| 基线方案 | 单回答更新方差 |
|---|---|
| 无基线 | 0.0166 |
| 仅留一法奖励均值 $\bar r$ | 0.0589（反而更差） |
| $\bar r$ + KL 基线（CREMA） | 0.0083 |
| 精确条件均值 | 0 |

反直觉的是「只减奖励均值」会更糟：$\bar r$ 估计的是提示起点的期望奖励，与当前前缀的条件均值可能差很远。KL 基线 $\bar\delta_\theta$ 则可以从中心化本就需要的生成器概率直接算出，把系数里已知无关的部分精确消掉。

## 三、实验与证据：2×2 消融的断崖

实验配置：Mistral 5 Nano（512 专家的 MoE），vLLM 以 FP4 生成、FSDP 下 BF16/FP8 训练，生成器陈旧度 8，Muon 优化器、学习率 $9.6\times10^{-6}$；Reasoning Gym v0.1.25 六个谜题族（Largest Island、Maze、String Insertion、Binary Alternation、Cube Rotation、Path Star）各 1536 条训练提示，200 步，每小批 32 组 × 8 回答。CREMA：$\lambda=0.02$、EMA 衰减 0.85、top-32 概率近似；对照 CISPO+RR 用裁剪到 3 的重要性比率加路由器回放。

| 方法 | step 48 | step 96 | step 200 留出 Pass@1 | 正常终止率 |
|---|---|---|---|---|
| SFT 起点 | — | — | 35.0 ± 1.4% | 99.0% |
| **CREMA** | 85.5 | 90.0 | **93.2 ± 0.7%** | 96.7% |
| CREMA（去掉 KL 基线） | 84.2 | 89.2 | 91.0 ± 0.8% | 98.7% |
| CISPO + 路由器回放 | 81.8 | 53.3 | 47.1 ± 1.6% | 73.7% |
| 仅分数中心化（无 KL） | 58.3 | 70.8 | 63.5 ± 1.6% | 79.4% |
| REINFORCE + KL（无中心化） | 18.8 | 1.4 | —（第 96 步已崩） | 8.0% |
| 朴素 REINFORCE | 0.1 | 0.0 | 0.0% | 0.6% |

几个值得注意的读数（均出自论文 Table 1 / Fig. 1）：

- CREMA 全程单调上升，step 96 时比 CISPO+RR 高 **36.8 ± 1.7 个点**（z=21.4），step 200 差距 46.1 个点（z=28.2）；带路由器回放的 CISPO 在 step 48 后持续劣化，Path Star 崩到 0%。
- **两个零件缺一不可**：去掉 KL 惩罚，Path Star 归零；去掉分数中心化，即使保留 KL 也在 96 步内崩到 1.4%——说明 KL 本身并不能救非零均值分数带来的漂移。
- KL 基线是「锦上添花」而非生存件：去掉它仍有 91.0%，但显著落后完整版 2.2 ± 1.0 点（z=2.3），与方差分析一致。

## 四、局限与风险：漂亮结论的边界

1. **定理只管两次刷新之间**。Proposition 1 要求 $B$、$P$ 固定；异步训练中两者周期性移动，论文明确声明没有跨刷新的收敛保证。EMA 衰减与刷新周期成为新的超参，实验只报告了单一配置。
2. **证据规模偏小**。一个模型、六个可验证奖励的合成谜题族、每个配置仅 1 次训练运行；标准误只跨 768 条留出提示计算，不含多次训练的种子间方差。数学/代码等真实 RLVR 任务、稠密模型、更大规模均未验证。
3. **top-32 近似破坏精确性**。中心化均值只取生成器 top-32 token，尾部质量按训练器概率摊派（附录 B）：近似偏差正比于系数的条件均值，KL 基线只能消掉其中 KL 部分，消不干净。尾部概率大或两模型尾部分歧大时有偏。
4. **目标依赖陈旧续写**。$T_B$ 用生成器的普通动作价值定义，换续写策略就换目标；这是它相对 GVPO（响应级、采样器与参考分离）的结构性代价。
5. **局部 KL 的取舍是双向的**。论文附录 A 指出，把 KL 放进奖励（序列级、带「前缀引导项」）会鼓励模型钻进重复循环——循环里两模型几乎确定一致、KL≈0，引导项梯度与推理长度 $T$ 成正比（$T=1000,\kappa=0.01$ 时对 logit 的梯度达 $-2.5$）。固定前缀的局部 KL 避开了这个陷阱，但也意味着后期 token 的 KL 无法约束前期的动作选择，长程信用分配仍需奖励信号自己解决。

## 五、工程启示

1. **异步 RL 栈可以先砍掉两块复杂度**。若已在 trainer 侧拿到生成器的下一 token 概率（分数中心化本就需要），CREMA 式更新不需要回传/裁剪重要性比率，MoE 也不必回放专家路由——这对 rollout 与 trainer 分离部署的系统是实打实的带宽与工程减负。建议在中小规模 RLVR 流水线上做 A/B：陈旧度 4–16、FP8/FP4 生成区间正是前作验证中心化优势最大的区间。
2. **锚点解耦是关键设计动作**。用训练器自身权重的 EMA 作 KL 参考（在 trainer 精度下评估），而不是用采样器检查点：同一批不同「年龄」的轨迹因此共享同一个锚点，参考衰减也能独立于 rollout 年龄分布调节。实现时注意 KL 必须放在损失里（K2 形式 $\lambda\delta^2/2$），不要塞进 reward。
3. **三个均值都值得做**：留一法组均值优势、KL 基线 $\bar\delta_\theta$、分数均值 $\bar g_\theta$，后两者复用同一份 top-k 生成器概率即可，几乎零额外成本；论文和社区代码都已给出验证脚本（梯度恒等式、基线方差表可数值自检）。
4. **上线前的验证清单**：监控逐 token 更新均值是否近零（漂移探针）、$L(\theta)$ 即 $\mathrm{Var}_B[\log w]$ 是否随训练下降、正常终止率（崩塌的最早信号往往是 EOS 率下跌而非奖励下跌）、以及 top-k 尾部质量占比（近似偏差上界）。
5. **不要外推过度**：在把学习率提到常规 4 倍这类激进设置之前，先在自己的任务族上复现 2×2 消融——本论文的因果可信度正是建立在「去掉任一组件即崩」的对照上，这套消融模板本身比绝对数字更值得照搬。

## 六、参考资料

1. Laurence Aitchison. *CREMA: Stable RL in LLMs without importance ratios or router replay*. arXiv:2612.40955, 2026. https://arxiv.org/abs/2612.40955
2. Martin Marek, Max Ryabinin. *Score Centering Stabilizes Off-policy Reinforcement Learning*. arXiv:2609.20807, 2026. https://arxiv.org/abs/2609.20807
3. Yihua Zhang. *Score Function Centering + Trainer-Generator KL*（Hugging Face 社区博客，含 0.6B 至 GLM-4.5-Air 异步训练实验与开源代码）, 2026-10-16. https://huggingface.co/blog/NormalUhr/sfc-kl
4. Yifan Zhang. *On KL-Regularized Policy Optimization (KLPO)*. arXiv:2610.08963, 2026. https://arxiv.org/abs/2610.08963
5. MiniMax. *MiniMax-M1: Scaling Test-Time Compute Efficiently with Lightning Attention*（CISPO）. arXiv:2506.13585, 2025. https://arxiv.org/abs/2506.13585
6. Wenhan Ma et al. *Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers*（路由器回放）. arXiv:2510.11370, 2025. https://arxiv.org/abs/2510.11370
7. Zafir Stojanovski et al. *Reasoning Gym: Reasoning Environments for RL with Verifiable Rewards*. arXiv:2505.24760, 2025. https://arxiv.org/abs/2505.24760
8. Kaichen Zhang et al. *GVPO: Group Variance Policy Optimization for LLM Post-Training*. arXiv:2504.19599, 2025. https://arxiv.org/abs/2504.19599
9. John Schulman. *Approximating KL Divergence*（K1/K2/K3 术语）, 2020. http://joschu.net/blog/kl-approx.html
