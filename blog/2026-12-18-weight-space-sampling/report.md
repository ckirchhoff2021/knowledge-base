# 不靠掷骰子、靠换模型：权重空间采样把温度旋钮装进了 LLM 的参数里

> **发布日期**：2026-12-18
> **前沿方向**：推理机制 / 测试时扩展 / 权重空间探索
> **论文来源**：Gupta, Lu, Lin, Ellis, Choshen, Anumanchipalli, Li. *Sampling a Language Model by Perturbing Its Weights*. UC Berkeley / IBM Research / Weizmann / Google，2026-12-16
> **arXiv 链接**：[arXiv:2612.27227](https://arxiv.org/abs/2612.27227)
> **一句话概括**：与其在一个冻结模型上逐 token 掷骰子，不如抽取一批"附近的模型"各自贪心解码——扰动强度就是隐式温度，而只动占参数不到 0.01% 的归一化层即可恢复绝大部分采样多样性。

## 一、背景与问题：随机数一定要在解码时产生吗？

测试时扩展（test-time scaling）的整个范式建立在一个隐含前提上：**模型只有一个，多样性全部来自解码端**。无论是 temperature、top-p，还是 self-consistency 采样 16 条候选，权重 $\theta$ 始终冻结，随机数在每一步选 token 时才注入。一条上千 token 的生成本质上是上千次独立掷骰子的乘积。

但训练好的模型只是高维参数空间中的一个点，它周围密布着功能略有差异的邻近模型。2026 年初的 "Neural Thickets"（arXiv:2603.12228）已经观察到：预训练权重附近随机扰动就能"撞出"不同的任务专家。这引出一个更基础、此前没人系统回答的问题：

> **在已训练模型的参数邻域里探索，能获得什么样的随机变异？它和解码采样得到的变异是同一种东西吗？**

这篇论文给出的回答相当反直觉：**两种变异高度重合**。同一个问题采样 16 个解，既可以"一个模型掷 16 次骰子"，也可以"抽 16 个附近模型各贪心生成一次"——后者的每个 token 在生成开始前就已被权重决定，但二者解题覆盖率、解的结构家族都几乎相同。

这个结论不只是概念上的对称美。它直接为两条正在兴起的技术路线提供了理论支点：一是用进化策略（ES）做 LLM 后训练（Qiu et al., 2025, arXiv:2509.24372）——ES 正是从扰动模型贪心 rollout，却一直缺乏"为什么它能像 GRPO 一样有效探索"的解释；二是作者团队自己提出的 **population serving**（部署一群扰动副本，让推理算力反过来驱动持续学习）。

## 二、核心方法：top-1 分布与"扰动强度 ≈ 温度"的一阶证明

### 2.1 权重空间采样的形式化

普通 token 空间采样在温度 $T$ 下从 softmax 分布抽取：

$$
p_T^\theta(v|x) = \frac{\exp(z^\theta(x)_v / T)}{\sum_{u \in V} \exp(z^\theta(x)_u / T)}
$$

权重空间采样（Weight-Space Sampling, WSS）把随机源前移到解码之前：对每个参数张量 $W$ 加入按其 RMS 缩放的各向同性高斯噪声，然后**永远取贪心 top-1**：

$$
\widetilde{W} = W + s \cdot \mathrm{RMS}(W) \cdot \varepsilon, \quad \mathrm{RMS}(W) = \frac{\|W\|_F}{\sqrt{|W|}}, \quad \varepsilon_{ij} \sim \mathcal{N}(0,1)
$$

其中 $s \geq 0$ 是相对扰动强度。由此定义模型的 **top-1 分布**——各 token 在邻域模型中排第一的频率：

$$
q_s^\theta(v|x) = \Pr_{\widetilde{\theta}}\left[v = \arg\max_{u \in V} z^{\widetilde{\theta}}(x)_u\right]
$$

实验上用每个提示词、每个 $s$ 下 1,000 个扰动模型的贪心预测频率来估计。注意 $s=0$ 时所有扰动模型都还原为原模型的贪心输出，恰好对应 $T=0$。

### 2.2 为什么扰动权重等价于调温度：Gumbel-max 视角

机制解释非常干净。**token 采样一侧**，由 Gumbel-max trick，从 $p_T^\theta$ 采样精确等价于给 logits 加独立 Gumbel 噪声后取 argmax：

$$
v = \arg\max_u \left[ z^\theta(x)_u + T \cdot G_u \right], \quad G_u \sim \mathrm{Gumbel}(0,1) \tag{1}
$$

**权重扰动一侧**，令 $\delta = \widetilde{\theta} - \theta = s\eta$，对 logits 做一阶 Taylor 展开：

$$
z^{\widetilde{\theta}}(x) \approx z^\theta(x) + J_\theta(x)\,\delta = z^\theta(x) + s\,G_w, \quad G_w = J_\theta(x)\eta \tag{2,3}
$$

$G_w$ 是零均值高斯向量的线性组合，故仍是零均值高斯（但经 Jacobian 加权后变为**各向异性、token 间相关**）。并排比较：

$$
\text{token 采样：}\ v = \arg\max_u[z_u + T\,G_u] \qquad \text{权重采样：}\ v \approx \arg\max_u[z_u + s\,G_u^w] \tag{4}
$$

$s$ 和 $T$ 坐在完全相同的位置——都是噪声相对 logit 间隙的缩放系数。这就是"扰动强度充当温度"的一阶机理。

### 2.3 两者的两处本质差异（等价性的边界）

| 维度 | token 空间采样 | 权重空间采样 |
|---|---|---|
| 随机源位置 | 解码时，逐 token 独立注入 | 生成前一次性注入权重，整条轨迹共用 |
| 噪声结构 | i.i.d. Gumbel，token 间独立 | 各向异性高斯，token 间相关、随提示词变化 |
| 是否保序 | 温度缩放**严格保持** token 排序 | **不保序**：低排名 token 可获得更大噪声而反超，甚至换掉冠军 token |
| 大扰动行为 | 仍是良定义的温度分布 | Taylor 高阶项失效，top-1 分布不再匹配任何单一温度 |

论文用 Qwen3-8B-Base 的事实回忆提示词给出了三种典型现象：$s=0.10$ 时有的提示词 top-1 分布与 $T=0.8$ 几乎重合且排序不变；有的冠军不变但后续 token 重排；有的连冠军 token 都被换掉——第三种情况是 token 采样永远做不到的。

## 三、实验与证据：从单 token 分布到 16 路推理扩展

### 3.1 扰动强度是可靠的"温度旋钮"，但只在中低区间

在 LAMA-TREx + PopQA 构建的 1,000 条事实回忆提示词上，对每个 $s$ 找使全词表 Jensen–Shannon 散度最小的 $T^*$（每提示词配 1,000 次扰动）：

| 扰动强度 | Qwen3-8B 的最佳温度分布 | OLMo-3-7B |
|---|---|---|
| $s=0.005$ | $T^*=0$ 占 **87.9%** | $T^*=0$ 占 **92.3%** |
| $s=0.025$ | $T^*=0.3$ 占 **75.8%** | $T=0$ 占 51.3%，$T=0.3$ 占 46.8% |
| $s=0.15$ | $T^*=0.8$ 但仅 **56%** 提示词一致 | $T^*=0.8$ 仅 **42%** 一致 |

趋势单调明确：扰动越大，等价温度越高；但 $s=0.15$ 时最佳温度开始发散，最小 JSD 的中位数也随 $s$ 持续增大（而前/后各 500 次抽样的自洽基线远低于该残差，排除了有限样本噪声）。**旋钮成立的范围是"小到中等扰动"**。

### 3.2 多 token 推理：pass@16 全面打平，六组设置五组不退步

真正的考验是长轨迹：token 采样每步换新噪声，WSS 整条生成都复用同一组扰动权重。在 OLMo-3-7B-Instruct 与 Qwen3-8B 上、每问题 16 个候选：

| 模型 | 基准 | Greedy | token pass@1 / pass@16 | WSS pass@1 / pass@16 | pass@16 差（WSS−token） |
|---|---|---|---|---|---|
| OLMo-3-7B | MBPP+ | 61.38 | 56.07 / **80.54** | 56.21 / 80.19 | −0.35 |
| OLMo-3-7B | LiveCodeBench | 18.71 | 18.66 / **40.94** | 19.74 / 40.16 | −0.78 |
| OLMo-3-7B | MathArena | 38.54 | 36.84 / **61.69** | 36.75 / 60.07 | −1.62 |
| Qwen3-8B | MBPP+ | 68.78 | 66.29 / 80.10 | 61.84 / **83.64** | **+3.54** |
| Qwen3-8B | LiveCodeBench | 26.02 | 25.58 / 40.74 | 24.74 / **42.30** | **+1.56** |
| Qwen3-8B | MathArena | 17.36 | 17.79 / **43.40** | 17.33 / 37.38 | −6.02 |

（数字均来自论文 Table 1，单位为百分点。）六个设置中五个 WSS 与 token 采样差距在 1.6 pp 内或直接反超，且 WSS 用的是固定扰动 + 贪心解码——**没有逐 token 随机性，也基本没有出现贪心解码臭名昭著的退化**。

附录的参考校正排他覆盖率分析（200 次子采样、预算对齐）进一步显示：两种方法解出的问题集差异大多在 ±2 pp 内，与"同方法两批采样之间"的自然波动同量级；对正确程序做归一化 AST/控制流/导入库的结构重叠分析，两者生成的解也属于相似的结构家族。这排除了"分数相近但做对的是完全不同的题、用完全不同的解法"这一质疑。

**唯一的大缺口**是 Qwen3/MathArena（−6.02 pp）：该设置下 28.6% 的 WSS 生成撞到 token 长度上限——贪心解码的重复与过度生成老问题在纯权重采样下复活。补救方法也直接：4.2 节证明 WSS 与温度采样**叠加使用**，加中等温度即可修复。MathArena 上 Qwen 的 pass@16 从 36.11% 拉回 40.97%、OLMo 从 58.33% 回到 61.11%；四个代码设置上联合采样比更强的单一方法还高 1.23–2.34 pp（OLMo/MBPP+ 从贪心 61.38% → 单方法约 80% → 联合再多 1.52 pp）。两种随机性是正交可叠加的，而非互相替代。

### 3.3 只扰动归一化层：不到 0.01% 参数恢复绝大部分变异

全参数扰动每次要给数十亿权重加噪声，部署不现实。论文尝试了按层类型扰动、低秩扰动等方案后发现最省力的落点：**只扰动 LayerNorm/RMSNorm**。归一化层直接坐在残差流上、控制每个 block 前隐藏表示的几何与尺度，微小改动会结构化地传播到全网络。

- **分布层面**：Qwen3-8B、1,000 条提示词上，Norm-Layer WSS 与全参数 WSS 的中位 JSD 仅 **0.000–0.047 nats**；只需重新标定尺度——$s_{\text{norm}}=0.05/0.10/0.15$ 分别对应 $s_{\text{full}}=0.025/0.05/0.075$（匹配点整体偏离对角线，因为动的参数少，单个参数要扰得更狠）。
- **任务层面**：Qwen3-1.7B（关闭 thinking）在 MATH-500 与 MBPP+ 各随机 100 题、$s\in[0,0.2]$ 扫 12 个强度，Norm-Layer 的 pass@1/pass@16 曲线紧贴全参数版本，峰值几乎相同；退化点只是整体右移（如 pass@16 跌破 60% 从 $s_{\text{full}}=0.075$ 推迟到 $s_{\text{norm}}=0.10$）。

这意味着 WSS 可以做成类似 adapter 的轻量推理路径：维护一份冻结主权重 + 极小的归一化层扰动副本池。

## 四、局限与风险：不吹不黑

1. **等价性是局部、一阶的。** $s$ 一旦偏大（约 0.15 以上），top-1 分布不再能用任何单一温度解释，JSD 残差单调上升；论文没有给出"安全扰动半径"的理论判据，$s$ 的可用区间目前靠逐模型、逐任务扫描标定。
2. **同样的 $s$ 在不同提示词上等效温度不同。** 因为 $G_w = J_\theta(x)\eta$ 依赖 Jacobian，而 Jacobian 随前缀变化。工程上这意味着 $s$ 不像 $T$ 那样是全局可移植的旋钮，可能需要按输入自适应校准。
3. **贪心退化并未被根治。** MathArena/Qwen 上 28.6% 撞长度上限就是证据；纯 WSS 在长链数学推理上仍需叠加温度或重复惩罚，论文自己的联合实验也承认了这一点。
4. **证据规模偏小且模型偏中小。** 核心实验是 7B/8B 模型、100–1000 条提示词/题目的量级；pass@1 上 WSS 已出现系统性略低的迹象（Qwen/MBPP+ 低 4.45 pp，用单样本质量换覆盖率）。结论能否外推到 70B+、MoE 或强 thinking 模型，尚无数据。
5. **"附近模型能力保持"仍是经验观察而非保证。** 论文刻画的是分布相似度与任务分数，没有证明扰动后模型在安全/对齐相关行为上不漂移。把随机扰动副本直接面向用户部署（population serving），其可靠性、滥用面、输出分布的合规性都需要独立评估。
6. 同期工作 Dufour et al.（arXiv:2610.40649）已提出反例：在冻结模型 logits 上加持久随机偏置就能复现"神经丛林"的大部分增益，温度采样+投票在强模型上同样有竞争力——权重邻域里是否真的住着"专家"，还是只是换了形状的采样噪声，学界仍在争论。本文的立场相对克制：它证明的是**分布等价**，而非邻域存在额外知识。

## 五、工程启示：对实际系统可操作的五点

1. **测试时扩展可以换随机源。** 批量采 16/64 个候选时，"每候选一份权重扰动 + 贪心解码"在代码任务上覆盖率与温度采样持平、Qwen 上甚至更高。贪心解码意味着候选内确定、可缓存、易复现，且天然没有采样路径的 kernel 分歧——对投机解码、确定性回放、审计友好的推理管线是实质优势。
2. **ES 后训练的噪声尺度有了温度计。** 既然 WSS 的 $s$ 对应推理温度，那么用进化策略做后训练（arXiv:2509.24372）时，可以把 ES 噪声尺度与 GRPO 的采样温度在"等价探索强度"下做公平对照，而不是各自调参各说各话；RLVR 中参数空间噪声探索类方法（如 arXiv:2602.02555、2608.09805）的超参也有了先验标定锚点。
3. **归一化层扰动是低成本的"模型分身"接口。** 显存敏感场景只需为每份副本维护归一化层的少量偏移（论文模型中占比 <0.01%），即可近似整模型扰动的多样性——适合多候选投票、不确定性估计（扰动间分歧度）、A/B 流量分桶等场景。落地前务必在自己模型上重画 $s$–JSD/pass@k 曲线确定安全区间。
4. **长链生成用"权重扰动 + 轻度温度"混合配方。** 论文证据表明两者正交：纯 WSS 解决不了的重复/超长问题，叠加 $T=0.3\sim0.6$ 即基本闭合，还能再拿 1–2 pp 覆盖率。这可以作为高并发推理服务中替代纯高温采样的默认配置候选。
5. **population serving 的质量顾虑可先放下一半。** 作者团队的一手博客（[Learning Continually from Inference Compute](https://akshat57.github.io/blog/population-serving/)，2026-11）提出部署扰动副本群、按真实流量打分再用 ES 合并，让推理算力直接驱动持续学习；本文补上了关键前提验证——六个模型-基准对中五个，扰动模型的单次回答正确率与原模型采样相差至多 1.1 pp。但该博客同时报告 27 项基准分数中 26 项出现遗忘，**"服务质量不掉"与"持续学习不遗忘"是两道独立的门**，上线方案必须同时配备防遗忘回归测试（GSM8K/MMLU/IFEval 类固定电池）。

## 六、参考资料

1. Gupta A., Lu A., Lin J. M., Ellis M., Choshen L., Anumanchipalli G., Li C.-L. **Sampling a Language Model by Perturbing Its Weights**. arXiv:2612.27227, 2026. https://arxiv.org/abs/2612.27227
2. Qiu X. et al. **Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning**. arXiv:2509.24372, 2025. https://arxiv.org/abs/2509.24372
3. Shao Z. et al. **DeepSeekMath: GRPO**. arXiv:2402.03300, 2024. https://arxiv.org/abs/2402.03300
4. Gan Y., Isola P. **Neural Thickets: Diverse Task Experts Are Dense Around Pretrained Weights**. arXiv:2603.12228, 2026. https://arxiv.org/abs/2603.12228
5. Dufour N. et al. **Rethinking Neural Thickets Without Weight Perturbations**. arXiv:2610.40649, 2026. https://arxiv.org/abs/2610.40649
6. Gupta A., Ellis M., Anumanchipalli G., Choshen L. **Learning Continually from Inference Compute（Population Serving）**. 官方博客，2026-11-11. https://akshat57.github.io/blog/population-serving/
7. Holtzman A. et al. **The Curious Case of Neural Text Degeneration**. arXiv:1904.09751, 2019. https://arxiv.org/abs/1904.09751
8. Plappert M. et al. **Parameter Space Noise for Exploration**. arXiv:1706.01905, 2017. https://arxiv.org/abs/1706.01905
