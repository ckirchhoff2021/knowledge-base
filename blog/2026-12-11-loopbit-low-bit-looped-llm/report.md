# LoopBit：不到 2 比特、1.42 GB 的循环推理模型，如何让循环学会"求精"而非"重复"

> **发布日期**：2026-12-11
> **前沿方向**：极致模型压缩 × 循环 Transformer（Looped Transformer）× 测试时计算 × 后训练
> **论文来源**：Luo, Zheng, Yu, Ma，*LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine*，Weekends Lab / TUM / UniPD / UTokyo，arXiv:2612.15928v1（2026-12-10，cs.LG）
> **arXiv 链接**：https://arxiv.org/abs/2612.15928
> **一句话概括**：把一个 4B 稠密 checkpoint 通过蒸馏直接改造成 1.42 GB 的三值（ternary）循环模型，再冻结三值核心、只用 RL 训练 16-bit 循环参数，在文件体积不变的前提下显著救回长链推理能力。

---

## 一、背景与问题：为什么现在值得关注

端侧部署 4B 级推理模型的核心矛盾，正在从"显存够不够"变成"比特够不够"。长思维链（long CoT）让 4B 稠密模型在数学、代码、工具调用上变得可用，但要在资源受限设备上本地运行，权重量化往往要压到 **4 bit 以下、甚至 2 bit 以下**。

论文给出了一个很尖锐的量化观察。基座 Qwen3.5-4B（bf16，8.41 GB）被压成 1.30 GB 的三值模型（约 1.745 bit/权重）后：

- **六科核心均分（thinking core）保留了 bf16 的 86%**（77.9 vs 90.5）——基础知识大体还在；
- **AIME 只保留 29%**（22.7 vs 77.1）——长链推理几乎崩塌。

原因是误差复利（error compounding）：单 token 的量化误差很小，但在数万思考 token 的自回归轨迹上逐层累积，最终把长程推理带偏。这与近期 Alimaskina 等（arXiv:2606.02011）对推理模型低比特失效模式的分析一致。

既然**加不了比特（存储受限），那就加每 token 的计算量**。循环 Transformer（looped / latent-recurrent transformer，Dehghani 2019、Geiping 2025 等）把同一个层块执行 $R$ 次，用固定参数量换深度。但已有强循环语言模型（如 Fishman 等 2026）都是**从零按循环结构预训练**的，而开源推理模型都是固定深度预训练的；现有工作要么量化"已经是循环结构"的模型，要么在全精度下做稠密 checkpoint 的"上循环升级"（upcycling）。

LoopBit 要解决的就是这个空白：**不做任何循环预训练，直接把一个现成稠密 checkpoint 蒸馏成低比特循环模型**。它还撞上一个朴素障碍——如果每一遍循环都复用同一套量化权重，更深的遍次计算的是近乎相同的函数，在消融实验里会**主动把门控关掉**（gate 衰减到 0）。让循环"求精而非重复"，正是这篇论文的技术主线。

## 二、核心方法：把机制讲透

整体是一条三段式流水线：**量化 → 循环 → 强化**。基座是 Qwen3.5-4B，32 层混合架构（3 层 GatedDeltaNet 线性注意力 + 1 层门控全注意力构成一个 4 层 period，共 8 个 period，hidden size 2560）。

### 2.1 三值线性层：约 48% 权重为 0

200 个大线性层全部三值化（阈值 $\theta=0.015$），48 个小型门控投影（3.9M 参数）保留 bf16：

$$
\widehat{T}_{ij}=\mathbf{1}[W_{\text{lat},ij}>\theta]-\mathbf{1}[W_{\text{lat},ij}<-\theta],\qquad
\widehat{\bm{W}}^{(0)}=\operatorname{diag}(\bm{u}_1)\,\widehat{\bm{T}}\,\operatorname{diag}(\bm{v}_2)+\bm{S}^{(0)}
$$

其中 $\widehat{\bm{T}}\in\{+1,0,-1\}$，约 48% 的三值权重为 0，按"每字节打包 5 个 trit"存储；$\bm{u}_1,\bm{v}_2$ 是逐行/逐列的 bf16 缩放因子；$\bm{S}^{(0)}$ 是一个 **rank-16 的 bf16 旁路**，用三值量化残差做激活白化 SVD 初始化。反向传播用窗口式直通估计器（windowed STE），其支持域覆盖整个零区间，使被置零的权重可以"复活"。连同缩放与旁路，解码器约 1.745 bit/权重。

### 2.2 Period 级局部循环 + token 门控

早期层 $L_0$–$L_7$、晚期层 $L_{28}$–$L_{31}$、embedding 和绑定的 LM head 只跑一次并冻结；中间 **5 个 period（$L_8$–$L_{27}$）各自对一个共享三值核心跑 $R$ 遍**。$R\in\{1,2,3,4\}$ 时，单次前向执行 $12+20R\in\{32,52,72,92\}$ 个层遍次。

第 0 遍是普通无门控残差块（$g_0\equiv1$）。第 $r\ge1$ 遍加入**逐 token 残差门**：

$$
\bm{x}\leftarrow \bm{x}+g_r(\bar{\bm{x}})\,\operatorname{Sub}_{\widehat{\bm{W}}^{(r)}}(\bar{\bm{x}}),\quad
g_r(\bar{\bm{x}})=2\tilde{\gamma}_r\,\sigma(\bm{w}_g^\top\bar{\bm{x}}+b_r)
$$

初始 $\bm{w}_g=\bm{0},b_r=0,\gamma_r=2^{-(r+1)}$，因此第 $r$ 遍起步是一个阻尼步（门值为 0.25/0.125/0.0625），之后再学逐 token 调制。论文还对深遍次门加了平滑下界（softplus floor，$\beta=200$），防止蒸馏中深遍次门退化到零——这是让 $R=3,4$ 不塌缩到 $R=2$ 的关键设计。

### 2.3 递归式逐遍低秩修正（本文最核心的机制）

为了让每遍循环计算不同的函数，每遍在共享核心上**累加一个 rank-16 的 bf16 修正**：

$$
\widehat{\bm{W}}^{(r)}=\widehat{\bm{W}}^{(r-1)}+\bm{B}_r\bm{A}_r
=\widehat{\bm{W}}^{(0)}+\sum_{j=1}^{r}\bm{B}_j\bm{A}_j
$$

关键点在于**初始化**：$\bm{B}_r\bm{A}_r$ 取为"上一遍残差误差在激活白化输出空间下的最佳 rank-16 拟合"。给定 16 个校准块上的输入协方差 $\bm{C}$ 与 Cholesky 因子 $\bm{L}$：

$$
(\bm{W}-\widehat{\bm{W}}^{(r-1)})\bm{L}=\bm{U}\bm{\Sigma}\bm{V}^\top,\quad
\bm{B}_r=\bm{U}_{:16}\bm{\Sigma}_{:16}^{1/2},\quad
\bm{A}_r=\bm{\Sigma}_{:16}^{1/2}\bm{V}_{:16}^\top\bm{L}^{-1}
$$

于是各遍权重构成一个朝教师权重收敛的**部分和级数**，初始化时 125 个循环线性层的平均白化误差单调下降：0.297 → 0.282 → 0.271 → 0.263。三套修正库共 57.1M 参数（0.114 GB），加上逐遍 norm 和门，循环只增加 0.116 GB，且与 $R$ 无关。执行前各项先求和成 $\widehat{\bm{W}}^{(r)}$，所以**每遍只付一次矩阵乘法的代价**。

### 2.4 多深度联合蒸馏

每个训练步随机采样一个深度 $R$，用一个目标函数同时训练多个深度：

$$
\mathcal{L}=\mathcal{L}_{\text{KD}}+\lambda\,\tau(t)\big(\mathcal{L}_{\text{anchor}}+\mu\,\mathcal{L}_{\text{mono}}\big)
$$

其中 KD 项除了对教师的 token 级前向 KL，还加了一个**渐进式 hinge**，要求深度 $R$ 的 KL 至少比 $R-1$ 低 2%：

$$
\mathcal{L}_{\text{KD}}=\sum_j \mathrm{KL}_R(j)+\sum_j\big[\mathrm{KL}_R(j)-0.98\,\mathrm{sg}[\mathrm{KL}_{R-1}(j)]\big]_{+}
$$

$\mathcal{L}_{\text{mono}}$ 在隐状态空间施加同样的"每遍至少靠近教师 2%"的单调约束；隐状态项权重 $\tau(t)$ 在前 15% 步从 1 余弦退火到 0.05 并保持，使后期训练接近纯 KD。消融显示：去掉 hinge 和门下界后，浅层 KL 略低但深门关闭，$R=3/4$ 直接平台化在 $R=2$。

### 2.5 仅循环 RL + LoopCD 零开销引导

蒸馏只对齐教师的下一 token 分布，救不回全部推理能力，于是进入 RL 阶段。这里有一个优雅的解耦：

- **冻结**共享三值核心（含缩放与 $\bm{S}^{(0)}$）、非循环层、embedding；
- **只更新** 16-bit 的循环参数（三套 $\bm{B}_r,\bm{A}_r$、逐遍 norm、门）。

因此 **$R=1$ 的单遍模型与冻结核心逐 bit 不变，文件体积也不变**——RL 只增加"深度收益"，不污染基座。RL 用 GRPO 式裁剪目标（clip 0.8–1.28），奖励为可验证任务分（数学符号校验 boxed 答案、代码沙箱隐藏测试、指令约束严格判定）加长度成本与触顶软惩罚：

$$
r(y)=s(y)\Big(1-0.1\frac{n}{c}\Big)-\mathrm{clip}\Big(\frac{n-(c-6144)}{6144},0,1\Big)
$$

解码端配合 **LoopCD**（Liu 等，arXiv:2610.02185，2026-10，已独立核实存在）。它把循环第 0 遍的弱预测作为参照，对最终隐状态做零额外算力的外推：

$$
\tilde{\bm{s}}_R=\bm{s}_R+\omega(\bm{s}_R-\bm{s}_0)
$$

LoopCD 原本是免训练、免辅助模型的对比解码框架。但 LoopBit 发现：**在刚蒸馏完的模型上固定 $\omega=1$ 反而会过度外推、降低 thinking core**；于是 RL 时混合无引导（$\omega=0$）与有引导（$\omega>0$）rollout，各自同组 on-policy 打分。由于 RL 不动第 0 遍，LoopCD 外推的"位移"里恰好包含 RL 更新本身——消融证明，只外推 RL 更新分量就能复现完整 LoopCD 的收益。

## 三、实验与证据：引用具体数字

实验在 Qwen3.5-4B 上进行，19 个基准、4 个分组均分，关键数字如下（均出自论文 Table 2，R=3，72 遍，1.420 GB；分数为百分比）：

| 指标 | bf16 (8.41GB) | 非循环三值 (1.30GB) | LoopBit 蒸馏 | +RL, $\omega$=0 | +RL, $\omega$=1 |
|---|---|---|---|---|---|
| Thinking core（6 科） | 90.5 | 77.9 | 80.0 | 81.7 | **82.1** |
| AIME 2025/26 均分 | 77.1 | 22.7 | 27.1 | 31.2 | **33.5** |
| Agentic & reasoning（4 项） | 64.9 | 42.8 | 43.7 | 46.5 | **50.7** |
| Non-thinking core（6 科） | 86.4 | 73.5 | 75.5 | 76.8 | **78.6** |
| LiveCodeBench v6 | 54.3 | 15.4 | 24.0 | 25.7 | 22.3 |
| $\tau^2$-bench（智能体） | 77.3 | 19.1 | 23.7 | 22.7 | **36.3** |

可直接读出的结论：

1. **循环本身有效**：同样数据蒸馏，1.42 GB 的循环模型比 1.30 GB 的非循环三值模型 thinking core 高 2.1 分（80.0 vs 77.9）、AIME 高 4.4 分（27.1 vs 22.7）——体积略大却被压得更狠，收益仍成立。
2. **仅循环 RL 全面抬升**：相对蒸馏版，$\omega=1$ 时 core +2.1、AIME 2025/26 +6.5、agentic & reasoning +7.0、non-thinking core +3.1，且无任何基准显著掉点（带 95% bootstrap 置信区间）。
3. **RL 只扩大"深度优势"**：因为 $R=1$ 被冻结，RL 后循环对自身单遍的领先从 core 3.4→4.8、AIME 7.1→11.5 分；而单遍模型 RL 前后不变。
4. **LoopCD 的角色在 RL 后被翻转**：RL 前固定 $\omega=1$ 有害；RL 后 AIME 从 31.2→33.5、$\tau^2$-bench 从 22.7→36.3。Table 7 的位移分解显示，"只外推 RL 更新"即可在三组基准上以 0.8 分内复现完整 LoopCD。
5. **深度扩展（Table 5）**：AIME 上 $R=1/2/3/4$（$\omega$=0，RL 后）为 22.1/29.2/31.2/33.1，收益随深度持续；$R=3,\omega=1$ 时 AIME 蒸馏版 24.8→RL 后 33.5（+8.7）。

训练规模：蒸馏两阶段共约 70 亿 token（phase 1 用 2.92B token 跑 2 epoch / 89,124 步，8K 块；phase 2 在 32K 块上 1.17B token）；RL 仅 150 步、每步 32 prompt×8 rollout，8×B300 GPU、每步约 6.2 分钟（约 7.5 GPU·小时量级），选 checkpoint 的规则在跑基准前就固定（step 75，math/code 各 +4.8，教师 KL 仅 +0.9%）。这个"轻 RL"成本对复现者很友好。

## 四、局限与风险：客观分析

论文 Limitations 一节相当坦诚，主要有五点：

1. **恢复仍不完整**：LoopBit+RL 只回到 bf16 thinking core 的 91%（82.1 vs 90.5），AIME 仅 43%（33.5 vs 77.1）。最难的竞赛数学上，2 bit 以下的鸿沟依然显著。
2. **延迟代价真实存在**：以"物化 bf16 权重"方式服务时，$R=3$ 每 token 解码慢 2.3×、$R=2$ 慢 1.7×（部分被更短的循环轨迹抵消）。论文指出需要打包三值 kernel、跨遍 KV-cache 共享、自投机解码（LoopAhead，arXiv:2610.21594）等工程手段才能补上延迟差距——目前**没有打包内核的端到端实测**。
3. **对照仍不干净**：缺少"用相同 phase-2 代码数据蒸馏、并对非循环模型 rank-16 旁路做相同 16-bit RL"的对照组，因此第 5.2 节非循环对比把"循环、数据、RL"三个因素混在了一起；也没有 $\omega=0$ 纯无引导 RL 的对照。
4. **证据面偏窄**：只研究了一个 4B 混合架构、单个 RL seed；消融还提到"无 hinge/门下界"模型蒸馏出的 thinking core 反而更高，但没在它上面跑最终 RL 配方。
5. **安全外部性**：作者自述约 1.4 GB 即可获得强推理能力，降低了在未受监控硬件上运行的门槛；模型蒸馏自 Qwen3.5-4B，继承其安全对齐且不增加超越教师的能力。

此外需要注意：LoopCD 收益对 RL 配方存在耦合（RL 前有害、RL 后有益），这意味着"免费的推理技巧"并非无条件可迁移；三值打包（5 trit/byte）也依赖专门内核才能兑现体积与速度优势。

## 五、工程启示：对实际系统/产品的可操作启发

1. **"加深度"是低比特场景被低估的第二轴**。当存储把比特数卡死时，与其死磕量化算法，不如把有限预算花在重复计算上。LoopBit 用 0.116 GB 的 16-bit 循环参数换来显著推理增益，这对手机、PC、边缘盒子的本地推理模型分发是一条实用路线。
2. **冻结大权重、只训练小的高精度旁路，是后训练的稳健范式**。三值核心全部冻结、只更新 57M 量级 16-bit 参数，RL 成本极低（约 7.5 GPU·小时）、文件体积不变、且保证单遍退化模式逐 bit 可用——天然支持"同一权重文件、多档算力（$R=1\sim4$）"的自适应服务。
3. **低秩适配项的初始化决定成败**。用"上一遍残差的激活白化 SVD"做递归初始化，把多遍权重组织成朝教师收敛的部分和级数，是避免"循环=重复"的直接手段；配合门控下界防止深遍次被优化器关掉。这两条可直接迁移到任何 weight-tying 循环/递归结构。
4. **多深度联合训练 + 渐进单调约束**让一个 checkpoint 同时在多个 $R$ 下可用；部署时可按延迟预算动态选择遍数（$R=2$ 已有大部分收益，延迟 1.7×）。
5. **免训练解码技巧要在后训练之后重新评估**。LoopCD 在蒸馏模型上有害、在 RL 后有益，提醒团队：任何 contrastive/extrapolative 解码开关都应纳入 RL rollout 混合训练，而非上线时直接打开。
6. **奖励与数据治理细节值得照搬**：按 $R=1/R=3$ 解题率对 prompt 做难度分层与动态升降级、对所有评测集做去污染（精确匹配 + 13 词片段）、checkpoint 选择规则预先固定以防挑数据——这些是让小型 RLVR 实验可信的基本纪律。

## 六、参考资料

1. G. Luo, Q. Zheng, T. Yu, J. Ma. *LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine*. arXiv:2612.15928v1, 2026-12-10. 摘要页：https://arxiv.org/abs/2612.15928 ；HTML 全文：https://arxiv.org/html/2612.15928v1 ；PDF：https://arxiv.org/pdf/2612.15928v1
2. W. Liu, H. Zheng, T. Chen, et al. *Decoding Looped Transformers Better for (Almost) Free*（LoopCD）. arXiv:2610.02185, 2026-10-01. https://arxiv.org/abs/2610.02185
3. E. Alimaskina, et al. *Extreme Low-Bit Inference in Reasoning Models: Failure Modes and Targeted Recovery*. arXiv:2606.02011, 2026（LoopBit 引用，用于低比特误差复利论据）。
4. Z. Liu, et al. *LoopAhead: Speculating Ahead for Faster Decoding in Looped Language Models*. arXiv:2610.21594, 2026（LoopBit 用于讨论循环模型自投机解码降延迟）。
5. M. Ma, et al. *The Era of 1-bit LLMs*（LoopBit 相关工作中引用的低比特 LLM 路线代表）。

> 注：本文所有实验数字、超参与公式均取自 arXiv:2612.15928v1 原文（含 Table 2/4/5、§2、§4.2–4.3、§7），LoopCD 机制已对照其原始论文 arXiv:2610.02185 核实。论文截至发稿未提供公开代码仓库，工程复现细节以原文为准。
