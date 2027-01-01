# 当智能以比特计：Sub-2-Bit 极限低比特大模型与端侧前沿智能技术报告

> **选题定位**：2026 年 12 月下旬，两条 HN 头版新闻在 72 小时内相继出现——Epoch AI 12 月 22 日数据报告《前沿 AI 性能约 11 个月后抵达笔记本大小的开源模型》（1,171 分）与 Fermion Research 12 月 23 日发布的 Neutrino-2（26.4B 循环推理模型压到 4.8 GB，758 分）。它们共同指向同一个在 2026 年下半年走向爆发的方向：**权重低于 2 比特的大模型（Sub-2-Bit LLMs）与围绕它形成的端侧智能全栈**。本报告系统梳理 2016–2027 年初该方向的原理、谱系、工程系统、专用硬件、产品生态与可信度争议。
>
> **信源与核实**：全文引用 120+ 篇 arXiv 论文（编号取自 197 篇逐一核实语料库，标题/日期以 arxiv.org 摘要页元数据为准）与 Epoch AI、Fermion Research、Hugging Face 模型卡、Hacker News 讨论等一手网源交叉验证；厂商自报数据均标注「厂商口径」。所有网源快照时间为 2026-12-28 至 2027-01-01。
>
> **与知识库既有话题的边界**：本库《推理优化》（inference-optimization）讲云端推理全栈，量化只覆盖到 INT4/FP4 与 SmoothQuant/GPTQ/AWQ；本篇专门下探 **2 比特以下**（1.58-bit 三值、1-bit 二值、sub-1-bit），且重心是**原生低比特训练、PTQ 极限压缩与端侧（手机/笔记本/边缘芯片）生态**。与《循环 Transformer》（looped-transformers）在 LoopBit/LoopVQ 两处交叉，本篇只取其「低比特化」侧面。

---

## 摘要

2026 年秋天发生了一件安静但结构性的事：**「sub-2-bit」从论文术语变成了 Hugging Face 上的发布档位**。12 月的三周内，围绕 Thinking Machines Lab 11 月 20 日发布的 26.4B 循环推理模型 Inkling-2-Mini，Syzygy Research（Majorana-1，1.716/1.5 bpw）、Fermion Research（Neutrino-2，4.8 GB）、PrismML（Bonsai 2.5 27B，1.76 bpw）、社区量化者 shinmegamiboson（LookAtMyQuant 系列）与 Unsloth 各自拿出了 5–6 GB 的 sub-2-bit 构建，在 M5 MacBook Air 上跑出 44–102 tok/s，基准保留率 93.6%–98.8%【厂商口径，W2/W5/W6】。几乎同期，Epoch AI 用 Epoch Capabilities Index 测得：能装进 48 GB MacBook Pro 的开源模型追平前沿的平均滞后为 **11.2 个月**（90% CI 9.8–12.2），且差距在 2026 年 12 月已扩大到 16.2 个月——压缩与架构创新正在与前沿缩放赛跑【W1】。

这条线的技术内核并不新。2016 年的三值网络（TWN）[1] 已给出 {-1,0,+1} 权重的基本形式；2023 年 10 月微软 BitNet [2] 把 1-bit Transformer 扩展到语言模型规模；2024 年 2 月《The Era of 1-bit LLMs》[3] 定义了 log₂3 ≈ **1.585 比特**的三值范式。新的是三件事在 2026 年合流：

1. **原生路线走出实验室**：BitNet b1.58 2B4T（4T tokens）[5]、TII Falcon-E 1B/3B 产品线【W11】证明从头训练的三值模型在同尺寸可匹配 FP16；BitNet v2 把激活也原生压到 4-bit [7]；
2. **PTQ 路线攻克「现有强模型」**：从 BiLLM [14]、PTQ1.61 [18] 到 NanoQuant（sub-1-bit PTQ）[19]、CAT-Q（512 条校准样本/8–60 小时把 14B–235B 模型三值化）[22]，后训练量化第一次能以可接受损失把当代主流开源模型压进 sub-2-bit；
3. **系统与硬件补齐最后一公里**：T-MAC 的查表内核 [64]、bitnet.cpp [8][9]、Apple M5 Neural Accelerator 专用内核（BaseRT）[78]、手机 NPU/GPU 整数原生管线 [72][73]，以及 TOM/VitaLLM/BitAcc/Ankhdjet 等一大批从 FPGA、存内计算到开源 ROM 芯片的专用硅方案 [91][92][95][97]，让「磁盘上 4.8 GB」第一次等于「实测 100 tok/s」而不是「运行时解压回 17 GB」。

但 2026 年同样是祛魅之年。受控复现表明：三值模型的知识容量在标准学习率调度下可能崩塌到 FP16 的 6%，而困惑度只上升 1.4–1.6 倍 [112]；激进 GGUF 量化让小模型「会写不会定义」罕见词，定义正确率掉 20–67%，且困惑度无法预警 [110]；三值导出时一次 bf16 强转可以把 GSM8K 从 58.79% 打到 0.78% [111]；社区产品则普遍存在「有效比特」账目不透明、基准保留率口径不一、自定义内核绑定单一运行时等问题。本报告以 13 章 + 130 篇 arXiv 文献与 12 项网源给出完整技术图景与 20 条落地 Checklist。

---

## 目录

1. 缘起：11.2 个月差距与 4.8 GB 拐点
2. 第一性原理：内存墙、三值算术与比特预算账本
3. 十年谱系：从三值网络到 sub-2-bit 发布潮
4. 路线一：原生 1-bit 量化感知训练
5. 路线二：后训练量化冲击 1.58 与 sub-1-bit
6. 2026 产品化爆发：模型发布潮与生态格局
7. 系统栈：查表内核、CPU/GPU/NPU 与「不许解压」
8. 另一半战场：激活、KV Cache 与投机解码
9. 专用硬件：FPGA、存内计算与把权重烧进硅片
10. 端侧外溢：VLA 机器人、语音、嵌入与 Agent
11. 祛魅与能力科学：什么在低比特下真正死去
12. 开放问题、选型建议与落地 Checklist
13. 参考文献

---

## 1. 缘起：11.2 个月差距与 4.8 GB 拐点

### 1.1 Epoch AI 的测量：笔记本模型落后前沿多久

2026 年 12 月 22 日，Epoch AI 研究员 Avery Yen 发布数据洞察《Frontier AI performance arrives in laptop-sized open models approximately 11 months later》【W1】。基于 12 月 21 日重拟合的 Epoch Capabilities Index（ECI），报告给出几个关键数字：

- 自 2024 年 1 月起，**能装进 48 GB MacBook Pro 的开源权重模型（<40B 参数）追平前沿模型能力的平均滞后为 11.2 个月**（90% CI：9.8–12.2 个月）；
- 两条趋势线的年增速不同：前沿 17.2 ECI 分/年（90% CI 16.6–17.8），<40B 开源线约 13.5 分/年（90% CI 10.9–14.9），因此**差距本身在扩大**：2024 年 1 月为 6.3 个月，2026 年 12 月已达 16.2 个月；
- 分项基准差异巨大：智能体编程与 STEM 推理只落后约 5–7 个月（Terminal-Bench 4.1、FrontierCode 2.0、CritPt v2），而离线事实记忆（SimpleQA Verified）落后约 28 个月；
- 外推：若趋势延续，**2027 年年中**（90% CI 5–11 月）笔记本大小的开源模型可达 Claude Fable 5 水平。

报告把小模型的进步归因于五项工程创新，其中两项直接是本报告主题：**权重压缩（weight compression）**与**层循环（layer looping）**；其余为多 token 预测、n-gram 查找表卸载、稀疏/线性注意力与 MoE【W1】。研究者还实测在 48 GB MacBook Pro 上用前三名模型跑编码 Agent，确认它们已具备实用的本地工作流能力。

HN 头版讨论（1,171 分）中，高票观察包括：「差距曲线在扩大，至少在笔记本内存配置不涨的前提下」；「过去六个月本地 AI 简直疯狂，8–9 月 Qwen 3.6/3.8 27B dense 已经很强，这个月同尺寸的又把它们淘汰了」；以及大量关于 4-bit 以下量化导致**重复循环（repetition loops）**的一手用户反馈——「8-bit 我从没见过循环，低于它就容易循环」【W4】。这一可靠性问题正是 12 月 sub-2-bit 发布潮中各家重点解决的工程目标。

### 1.2 72 小时后的另一只靴子：Neutrino-2

2026 年 12 月 23 日，Fermion Research 发布 Neutrino-2：把 Thinking Machines Lab 的 Inkling-2-Mini（26.4B 循环推理模型，11 月 20 日发布，ECI 151.0）压缩 **10.87×** 到 **4.80 GB**【W2】。官方口径的关键数字：

- 九项基准（MMLU-Pro/GPQA-Diamond/MATH-500/HumanEval+/MBPP+/IFEval/GSM8K/BFCL/MGSM）平均保留官方 19.5 GB 版本准确率的 **98.8%**（86.97% vs 88.01%），MATH-500 持平、HumanEval+/BFCL/MGSM 反超；
- 无风扇 16 GB M5 MacBook Air 上持续 **102.1 tok/s**（配合 131 MB 自研投机头，单步峰值 150 tok/s），无投机头 44.4 tok/s，纯 CPU 17.3 tok/s；单张 H100 batch=288 时 2,073 tok/s；
- 自研 Fermion-KV 压缩使完整 131,072 token 上下文在 **6.3 GB 总内存**内放下（缓存仅 0.85 GB）；
- 11,689 条评测提示零重复循环——直接回应前述 HN 社区痛点。

Fermion 同时给出了 sub-2-bit 同类发布的对比表（厂商口径）：Majorana-1 5.6 GB 保留 98.3%、Bonsai 2.5 27B 6.0 GB 保留 97.4%（厂商自报套件）、LookAtMyQuant v4 4.7 GB 保留 93.6%、Loyal-Puli 30B 7.0 GB 保留 85%【W2】。HN 讨论（758 分）的焦点则集中在**开放性争议**：基础模型 Inkling-2-Mini 是 Apache-2.0，但 Neutrino-2 的权重许可限制大公司商用、压缩方法与核心内核闭源，帖主直言「我会死守这个观点：这叫 weights-available，不叫 open-weight 更不叫 open-source」；另有用户用 Agent 20 分钟逆向出格式，但发现转成 GGUF 后会膨胀到约 17 GB——「磁盘小」与「运行时小」的鸿沟成为讨论核心【W3】。

### 1.3 为什么是现在：三股力量的合流

这不是一次单点发布，而是三股积累多年的力量在 2026 年 Q4 的合流：

1. **基座模型的架构转向**：主流开源基座普遍采用混合注意力（Qwen3.8 约 75% 线性/25% 全注意力）、MoE、MTP 与层循环，参数效率本身大幅提升；<40B 密集模型成为 Epoch 榜单上的纪录常客【W1】。
2. **压缩算法跨过 2-bit 门槛**：2024 年初 sub-2-bit PTQ 还需要显著牺牲（OneBit 约保留 83% [26]），到 2026 年 QAT 原生模型同尺寸近无损 [5]、PTQ 在 26B 级达到 97–99% 保留 [22][30][W5]。
3. **内核与硬件不再「解压回 16-bit」**：Neutrino-2 明确把「通用运行时在矩阵乘前把权重膨胀回 16-bit，56–112 GB」列为旧 sub-2-bit 构建不可用的首因 [W2]；而 2024–2026 年 T-MAC、bitnet.cpp、Metal 4/NEON/CUDA 打包权重直读内核、手机 NPU 整数管线与专用芯片论文集中出现（第 7、9 章）。

本报告的判断是：**sub-2-bit 是「端侧前沿智能」目前最具体、可验证、且有独立技术栈的载体**。它不是云端推理优化的边角料，而是一整套从训练算法、数值格式、算子内核、芯片架构到产品形态的独立技术体系。

---

## 2. 第一性原理：内存墙、三值算术与比特预算账本

### 2.1 解码是内存带宽问题，量化首先省的是「搬运」

自回归解码每生成一个 token，都要把模型全部权重从显存/内存读入计算单元一次。对 batch=1 的生成，算术强度（operational intensity）极低，单请求解码常常只有个位数百分比的算力利用率——这是本库《推理优化》报告详述的内存墙。低比特量化的第一收益不是减少乘法，而是把**权重搬运量**按比特数等比缩小：FP16 → 1.58-bit 意味着每 token 权重流量降到约 1/10。

Roofline 分析把这一直觉量化：FairyFuse 测得 16× 权重压缩使带宽受限的 GEMV 在 CPU 上向计算受限区移动，内核加速 29.6×（GPU 上收益很小，因为 GPU 算力过剩、相对不那么带宽受限）[71]；RooflineDiag 框架在多种端侧部署上证实「量化对内存受限的生成最有用、更深的模型更早撞内存墙、KV 高效注意力提升硬件利用率」[106]。

### 2.2 三值算术：乘法如何退化为加减法

当权重 $w\in\{-1,0,+1\}$，线性层 $y=Wx$ 的每个输出元素

$$y_i=\sum_j w_{ij}x_j=\sum_{w=+1}x_j-\sum_{w=-1}x_j$$

**完全不需要乘法**：+1 做加法、−1 做减法、0 直接跳过。这带来三重收益：

1. **存储**：每个权重的信息论下界为 $\log_2 3\approx1.585$ bit；
2. **计算**：整数加减替代浮点乘加，CPU SIMD（AVX-512/NEON）可用掩码加减一条指令处理多个权重；
3. **稀疏**：真实三值模型的 0 占比最高达 51.5%，0 权重对应的既是存储节省也是天然计算稀疏 [29]。

工程上有两种主流执行方式（第 7 章详述）：**符号选择累加**（sign-controlled accumulation，按权重符号把激活加/减进累加器）与**查表**（lookup table，LUT：把低比特激活组合的点积结果预计算成表，权重只作索引；T-MAC 把传统「以数据类型为中心的乘法」变为「按位查表」，且内核复杂度随权重比特数线性扩展）[64]。

### 2.3 比特预算的三本账：名义比特、有效比特、磁盘字节

「1.58-bit」是这个领域最容易误导人的标签。严谨的报告必须区分三本账：

**账一：信息论名义比特。** 三值 $\log_2 3=1.585$ bit；二值 1 bit。但这只是权重符号本身，不含任何元数据。

**账二：打包有效比特。** 部署格式必须考虑：

- 五三值打包（five-trit packing，5 个三值权重塞进 8 bit）实际为 **1.625 bit/权重** [29]；
- 分组缩放因子：如每 128 个权重共享一个 FP16 scale，额外开销 $16/128=0.125$ bit，Bonsai 的 g128 格式因此为 1.76 bit/权重【W6】；
- 非等概率编码：BITCOS 实测 29 个三值模型的 0 密度 $z$ 最高 51.5%，提出 presence bitmap + 压实符号向量的 $2-z$ bit 布局，在 26/29 个模型上比五三值打包更省，最稀疏模型达 **1.485 bit/权重** [29]；
- Sherry 用 3:4 细粒度稀疏（4 个权重打包成 5 bit）达到对齐的 **1.25 bit**，解决 2-bit 对齐浪费 vs 1.67-bit 不规则打包慢的矛盾 [30]。

**账三：磁盘/运行时字节。** 这是用户实际看到的数字，但口径最乱：

- embedding 与 lm-head 常常保留 16-bit，在小模型中可占文件大头。「Embeddings Are Overpriced?」测得 Gemma 3 270M 的 embedding 表占 168M/268M 参数，且量化方法通常不动它 [113]；
- 视觉塔、MTP 草稿头可能保持高精度（Majorana-1 的视觉塔和 MTP drafter 直接从基座复制不量化）【W5】；
- **运行时膨胀**：通用运行时解压回 BF16 再算，4.8 GB 文件瞬间变 50+ GB 占用——HN 用户逆向 Neutrino-2 转 GGUF 后膨胀到约 17 GB【W3】；Fermion 称竞品在服务端运行时解压到 56–112 GB【W2】。

Qwen3-4B 三值化的端到端研究给出了诚实的账本范例：量化线性层 1.641 有效 bit、覆盖 81.62% 参数，打包后模型从 8.29 GiB 降到 3.96 GiB 且困惑度不变；但作者明确指出「打包产物尚未做端到端任务精度与吞吐基准」，且初步 Triton GEMV 微基准比 FP16 cuBLAS 慢 4.6× [46]。其 8B 扩展研究同样记录了「直接打包执行 15.52 tok/s、占 7.35 GiB」的真实系统数据 [47]。**磁盘小 ≠ 推理快，这是 sub-2-bit 工程的第一定律。**

### 2.4 两条根本路线：原生 QAT 与后训练量化

| 维度 | 原生量化感知训练（QAT，from scratch / 转换训练） | 后训练量化（PTQ） |
|---|---|---|
| 做法 | 训练全程权重经量化器，STE 估计梯度 | 取 FP 预训练 checkpoint，校准+少量/零训练 |
| 代表 | BitNet [2][3]、FBI-LLM [17]、BitNet 2B4T [5]、Falcon-E【W11】 | BiLLM [14]、QuIP# [15]、PTQ1.61 [18]、NanoQuant [19]、CAT-Q [22] |
| 成本 | 高（需预训练/持续训练量级 token） | 低（512 校准样本到数天 8 卡） |
| 极限比特质量 | 最好（同尺寸近无损，激活也可低比特） | 2026 年已大幅追近，26B 级 97–99% 保留 |
| 灵活性 | 低，绑定专门训练的模型 | 高，任意现有模型（含 235B）可转 |
| 典型风险 | 训练不稳定、知识容量崩塌 [112] | 能力分层退化、罕见词/事实记忆损伤 [110][112] |

此外还有第三条混合路线在 2026 年兴起：**蒸馏式转换**——把稠密 checkpoint 蒸馏成低比特（LoopBit 把稠密模型蒸馏成低比特循环模型 [51]）、在线蒸馏学习三值连接（Ternix-9B 从 Qwen3.5-9B 蒸馏 [23]），以及 QAT+KD 结合（BitDistiller [16]）。

---

![图 1 · Sub-2-Bit 智能压缩技术全景：三条路线 × 一条比特预算轴](diagrams/fig1_taxonomy.svg)

## 3. 十年谱系：从三值网络到 sub-2-bit 发布潮

### 3.1 史前时代（2016–2022）：三值/二值网络与低比特量化奠基

- **TWN（2016）**[1]：权重约束 {+1,0,−1}，最小化 FP 权重与「三值权重×缩放因子」的欧氏距离，给出阈值化三值化方法，是后续所有 ternary LLM 的数值祖先。
- **GPTQ（2022）**[10]：基于二阶 Hessian 信息的逐层逐列权重量化，把 OBQ 扩展到 GPU 上的百亿模型，成为 4-bit PTQ 事实标准和众多 sub-2-bit 方法（QTEA 等）的误差补偿骨架。
- **SmoothQuant（2022）**[11] / **AWQ（2023）**[12]：激活离群值迁移与激活感知权重保护，确立「LLM 量化难点在激活离群通道」的共识——这一共识在 sub-2-bit 时代以 Hadamard 旋转、离群通道分裂等形式延续。

### 3.2 范式确立（2023–2024H1）：BitNet 与 1.58-bit 时代

- **BitNet（2023-10）**[2]：用 BitLinear 替换 nn.Linear（权重量化为 {-1,0,+1} 的对称量化，absmean 归一化），从头训练 1-bit Transformer，展示与 FP 模型类似的缩放律。
- **Era of 1-bit LLMs / BitNet b1.58（2024-02）**[3]：微软提出 b1.58 变体（每个参数三值、1.58 bit），宣称在同规模同训练 token 下困惑度与端任务匹配 FP16 Transformer，延迟/内存/吞吐/能耗全面更优，并定义「1-bit LLM 的新缩放律与专用硬件」的研究议程。
- **PB-LLM（2023-09）**[13]：部分二值化，只把不重要的通道二值化、保留少量显著权重高精度——「混合精度 + 显著权重」思路的开端。
- **BiLLM（2024-02）**[14]：首个高准确率 1-bit PTQ，把权重按显著性划分，非显著权重利用钟形分布做最优分割二值化，LLaMA2-70B 压到 1.08 bit 仍达 8.41 困惑度，70B 模型单卡 0.5 小时转完。
- **QuIP#（2024-02）**[15]：随机 Hadamard 不相干变换 + E8 晶格码本向量量化 + 微调，成为极端压缩 PTQ 的另一支柱（llama.cpp IQ 系列的思想源头之一）。
- **BitDistiller（2024-02）**[16]：QAT+自蒸馏框架，非对称量化裁剪 + 置信度感知 KL 目标，系统提升 sub-4-bit。
- **DB-LLM（2024-02）**[27]：双二值化——2-bit 权重拆成两组独立二值，兼顾 2-bit 精度与二值位运算效率及高稀疏。
- **FBI-LLM（2024-07）**[17]：首个从零训练的全二值化（权重和激活都二值，非部分二值）大规模 LM，用自回归蒸馏损失在 130M/1.3B/7B 匹配 FP，并发现「预训练权重对从零训二值 LM 并非必要」。
- **T-MAC（2024-06）**[64]：查表内核的里程碑，CPU 上低比特 LLM 无需反量化直接做 mpGEMM，BitNet-b1.58-3B 在 M2-Ultra 单核 30 tok/s、八核 71 tok/s，树莓派 5 上 11 tok/s——「超过成人平均阅读速度」成为端侧叙事的标志性数字。

### 3.3 工程化（2024H2–2025）：推理栈、2B4T 与 sub-2 PTQ 攻坚

- **bitnet.cpp 系列（2024-10/2025-02）**[8][9]：微软官方 CPU 推理栈。1-bit AI Infra Part 1.1 在 x86 上 2.37–6.17×、ARM 上 1.37–5.07× 加速；bitnet.cpp 提出 TL（Ternary Lookup）与 I2_S（Int2 with Scale，无损）两类 mpGEMM 内核，最高 6.25× 于 FP 基线。
- **BitNet a4.8（2024-11）**[6]：1-bit 权重 + 4-bit 激活，混合量化+稀疏化处理离群通道，仅激活 55% 参数，支持 3-bit KV。
- **PTQ1.61（2025-02）**[18]：首次把 PTQ 推到 1.61 bit——一维结构化显著掩码（额外仅 0.0002 bit/权重）把显著通道分到 4-bit，非显著通道二值化，并提出「量化前预处理」改变权重分布。
- **BitNet b1.58 2B4T（2025-04）**[5]：**首个 20 亿参数规模的开源原生 1-bit LLM**，4T token 训练，同尺寸匹配领先 FP 开源模型，权重与 GPU/CPU 推理实现全部开源——原生路线的旗舰证据点。
- **BitNet v2（2025-04）**[7]：H-BitLinear 在激活量化前做在线 Hadamard 变换把尖锐分布抹平成近高斯，原生 4-bit 激活下性能损失极小，为 W1.58A4 端到端低比特铺路。
- **OneBit（2024-02）**[26]：早期 1-bit QAT 框架，约保留 83% 非量化性能，是中文社区常引用的对比基线。
- **LLMPi（2025-04）**[132]：树莓派上的 k-quant 与 BitNet 三值 QAT 系统研究，低功耗嵌入式端到端验证。
- 同期 QAT 稳定性技巧成熟：「An Extra RMSNorm is All You Need」发现在每个线性投影前插 RMSNorm + 逐层渐进量化调度，即可稳定把 FP checkpoint 微调成三值，无需复杂蒸馏 [25]；Continual Quantization-Aware Pre-Training 研究何时从 16-bit 切换到 1.58-bit 预训练 [24]。

### 3.4 爆发（2026）：sub-1-bit、235B PTQ、循环模型低比特化与产品潮

**算法面**，2026 年的关键词是「越过 1.58」和「规模化」：

- **NanoQuant（2026-02）**[19]：首个同时支持 1-bit 与 **sub-1-bit** 的 PTQ，把量化表述为低秩二值分解、ADMM 初始化+块重建；LLaMA2-70B 在单张 H100 上 13 小时压缩 25.8×，可在 8 GB 消费卡运行。LittleBit-2 [20]、ShamAN-Q [21] 沿潜空间几何/Fisher 曲率继续刷新 sub-1-bit Pareto 前沿。
- **CAT-Q（2026-06）**[22]：仅 512 条校准样本、8×A100 上 8–60 小时即可把 **14B–235B** 预训练模型三值化，训练 token 相比 BitNet 原生方案少约 10 万倍——PTQ 灵活性对 QAT 的决定性胜利。
- **QTEA（2026-09）**[31]：显著残差权重 + 1:4 半结构化稀疏 + 逐列优化，Qwen3-14B 压到 1.7 有效 bit 且平均精度比最强三值 PTQ 基线高 16.7%，LUT 内核每 token 生成比 FP16 快 7.2×。
- **ExTernD（2026-07）**[32]：扩展秩三值分解 $A\approx B\,\mathrm{diag}(D)\,C$，数学证明残差随内秩 $k$ 单调下降可低于任意 ε——三值方案可以任意逼近 bf16，内存随 μ 连续可调，Qwen3.5-4B 在 μ=3 时 WikiText-2 10.10 vs bf16 9.78。
- **LoopBit（2026-12）**[51]：直击低比特长链推理痛点——1.30 GB 三值 Qwen3.5-4B 保留 86% core 分却只剩 29% AIME 分；通过每遍循环加 16-bit 低秩校正（初始化为上一遍留下的量化误差），让循环「精炼而非重复」，1.42 GB 模型比同数据训练的非循环三值模型 core 高 1.9 分、AIME 高 3.8 分；再用只训练循环的 RL 把 AIME 再抬 6.5 分，文件大小不变。这是「循环架构 × 低比特」合流的代表（与本库 looped-transformers 话题互补）。
- **比特数第一性原理（2026-12-24）**[52]：《How Many Bits Does Intelligence Need?》给出连接位平面算术、Fisher 注水与决策翻转的三项闭式定律 $b^\star$，6 个开源模型 × 完整 14,042 题 MMLU × 7 个比特宽度（126 万次评估）显示翻转率服从 KL$^{1/2}$（$R^2_{\log}=0.994$–0.9997），预注册 8 万人盲测命中 0.486%/0.483% 翻转（目标 0.5%）——把「该用几比特」从经验试错推向可计算。

**系统面**，2026 年内核论文密集到可按硬件分类（第 7、9 章）：CPU 有 FairyFuse [71]、Litespark（Apple Silicon 18.15×、Intel/AMD 最高 95.81×）[72]、RegLUT [70]、多 NUMA 节点同步研究 [76]；Apple 硬件有 BaseRT（M5 Neural Accelerators）[78]、ANE 编码-放置研究 [79]；手机有 BitLLM（移动 GPU）[73]、MixFold（骁龙 8 Elite Gen5 Hexagon NPU）[74]；FPGA/ASIC/PIM 有 PENSA [93]、BitAcc [95]、PALUTE [96]、Ankhdjet（开源 SKY130 compute-in-ROM 编译器，2027 年流片）[97] 等。

**产品面**，12 月的发布潮（第 6 章）标志 sub-2-bit 成为与 Q4/Q8 并列的常规发布档位。

### 3.5 一张时间线

![图 3 · 十年谱系：从 TWN 到 2026 冬季的 27B 级端侧三值产品潮](diagrams/fig3_timeline.svg)

| 时间 | 事件 | 意义 |
|---|---|---|
| 2016-05 | TWN 三值网络 [1] | {-1,0,+1} 数值祖先 |
| 2022-10/11 | GPTQ [10]、SmoothQuant [11] | 低比特 PTQ 工程基础 |
| 2023-10 | BitNet [2] | 1-bit Transformer 可规模化 |
| 2024-02 | BitNet b1.58 Era 论文 [3]、BiLLM [14]、QuIP# [15]、OneBit [26] | 范式确立：原生 1.58 + PTQ 1-bit 双线 |
| 2024-06 | T-MAC [64] | CPU 查表内核，端侧可用速度 |
| 2024-10/11 | bitnet.cpp [8]、BitNet a4.8 [6] | 官方推理栈 + 4-bit 激活 |
| 2025-02 | bitnet.cpp 论文 [9]、PTQ1.61 [18] | 1.61-bit PTQ |
| 2025-04 | BitNet b1.58 2B4T [5]、BitNet v2 [7] | 首个 2B 原生开源旗舰 |
| 2026-02 | NanoQuant [19] | sub-1-bit PTQ |
| 2026-06 | CAT-Q [22] | 235B 模型 60 小时三值化 |
| 2026-07 | PrismML Bonsai 27B（1-bit 手机版）【W10】 | 27B 首次上手机 |
| 2026-09 | QTEA [31]、Qwen3 三值化复现 [46][47] | 14B/8B PTQ 高保真 |
| 2026-11-20 | Inkling-2-Mini 26.4B 循环基座发布【W1】 | 12 月压缩潮的共同基座 |
| 2026-12-16 | Majorana-1（Syzygy）HF 发布【W5】 | 1.716/1.5 bpw，Apache-2.0 |
| 2026-12-22 | Epoch AI 11.2 个月差距报告【W1】 | 宏观锚点（HN 1171 分） |
| 2026-12-23 | Neutrino-2（Fermion）4.8 GB【W2】 | 98.8% 保留 + 102 tok/s（HN 758 分） |
| 2026-12 | Bonsai 2.5 27B 智能体版【W6】、LoopBit [51]、三比特定律 [52] | 产品+科学同步收口 |

---

## 4. 路线一：原生 1-bit 量化感知训练

### 4.1 BitLinear：三值量化器与 STE

BitNet 的核心是把每个线性层替换为 BitLinear [2][3]：训练时维护全精度隐权重 $\widetilde W$，前向先做归一化（absmean：除以权重绝对值均值并乘 $\gamma=\|\widetilde W\|_\infty$ 截断），再量化

$$W_q=\mathrm{Round}\!\left(\frac{\widetilde W}{|\widetilde W|_{\mathrm{mean}}+\epsilon}\right)\in\{-1,0,+1\},\qquad y=W_q\,x_q\,\alpha$$

反向传播用直通估计器（straight-through estimator, STE）：前向是阶跃函数，反向把量化器梯度近似为 1。STE 的梯度失真是低比特 QAT 不稳定的根源，2026 年的一系列改进都围绕它展开：

- **可微软化**：HESTIA 用温度控制的 softmax 松弛替代硬阶跃，训练早期保持梯度流动、逐步硬化，并用张量级 Hessian 迹作为曲率信号驱动逐张量温度退火，Llama-3.2 1B/3B 零样本平均提升 5.39%/4.34% [33]；
- **渐进式 QAT**：Bit-by-Bit 逐阶段降精度的块级渐进训练 + 嵌套整数网格（一次训练、任意比特部署）+ 舍入感知离群通道分裂，W2A2 下 Llama2/3 仅比 FP 高 2.25 PPL，并自研 W2A2/W2A16 算子最高 11× 加速 [34]；
- **归一化技巧**：每个线性投影前插 RMSNorm + 逐层渐进调度即可稳定三值微调 [25]；
- **持续预训练切换时机**：Continual QAP 研究从 16-bit 预训练何时切换到 1.58-bit 最稳 [24]；随机舍入的直接量化训练 [35] 给出另一条无 STE 路径。

![图 2 · BitLinear 如何工作：三值量化、STE 训练与乘法免费化](diagrams/fig2_bitlinear.svg)

### 4.2 激活也要低比特：a4.8、v2 与 Hadamard 抹平

只压权重，推理时激活仍是 16-bit，端到端加速受限。激活量化的敌人是**离群通道**（少数通道幅度比其余大 2–3 个数量级）。

- **BitNet a4.8**[6]：注意力/FFN 输入激活 4-bit，中间状态先稀疏化再 8-bit；只激活 55% 参数，支持 3-bit KV。
- **BitNet v2 / H-BitLinear**[7]：激活量化前做**在线 Hadamard 变换**，把尖锐、重尾的激活分布抹平成近高斯，量化误差大幅下降；8-bit 激活训练即可匹配 b1.58，原生 4-bit 激活下损失极小。Hadamard 路线此后成为 PTQ 与 QAT 共同的主流预处理（QuaRot、SpinQuant、ITQ3_S、TWLA 都用旋转）。
- **W2A4KV2 联合压缩**：CanonQ 用固定旋转+能量归一化把权重/激活/KV 异构张量源映射到规范坐标，冻结高斯参考码本跨层复用，再联合训练适应耦合误差；LLaMA3 1B/8B 上 W2A4KV2 困惑度比前 SOTA 低最多 14.28×、零样本平均高 57.9% [36]。
- **TWLA**[37]：PTQ 侧实现 1.58-bit 权重 + 4-bit 激活，Kronecker 正交旋转（KOTMS）同时把权重整成三峰分布、统计性压制激活离群值，再用层间感知的混合精度分配防止弱层级联崩溃。

### 4.3 全二值化与稀疏协同

- **FBI-LLM**[17]：权重与激活全二值，靠自回归蒸馏从零扩展到 7B；**STBLLM**[28] 用 N:M 结构化稀疏实现「低于 1 bit」的结构二值化，标准化重要性（SI）指标同时考虑权重幅度与输入特征范数，逐层不同 N:M 比例。
- **Sparse-BitNet**[38]：系统证明 1.58-bit 比 FP 模型**天然更兼容 N:M 半结构化稀疏**——同等稀疏下退化更小、能容忍更高稀疏度才崩溃；自定义稀疏张量核训练/推理最高 1.30×。
- **Q-Sparse**[39]：激活 top-K 稀疏化 + STE，与 BitNet b1.58 协同（还可叠加 MoE），给出稀疏激活模型的推理最优缩放律。
- **Sherry 1.25-bit**[30]：3:4 细粒度稀疏（4 权重打包 5 bit）达到 2 的幂对齐；并发现稀疏三值训练中的 **weight trapping**（权重被陷阱在某个值导致表征坍塌），用 Arenas 退火残差突触机制保持表征多样性；i7-14700HX 上 1B 模型零精度损失、省 25% 比特、快 10%。

### 4.4 原生路线的规模化证据与产品化

- **BitNet b1.58 2B4T**[5]：4T token、2B 参数，语言理解/数学/代码/对话全面对标同尺寸 FP 开源模型，权重与 GPU/CPU 内核开源，是原生路线的旗舰证据。
- **TII Falcon-E 系列**【W11】：1B/3B Base/Instruct 及官方 GGUF，基于 onebitllm + Axolotl 训练，形成原生三值模型的完整产品线（HF 上可下载）。
- **小模型侧**：BitNet b1.58 Reloaded 研究 10 万–4800 万参数区间，发现把隐藏层加宽后三值小模型可达甚至超越 FP [4]；但 60K 参数受控复现警告「基线形状决定结论」——98 次字节级运行显示深度/宽度选择带来 22.6% 的验证损失差异，远超架构效应，三值惩罚还随架构不同（+5.3% 到 +28.1%）[40]。
- **微调生态**：LowRA（2-bit 下 LoRA 微调）[41]、Low-Rank Ternary Adaptation [42]、TerMeZO（三值零阶优化，边缘微调 BitNet）[43]、TACO（三值优化器，优化器状态比 AdamW8bit 少 174×）[44] 让低比特模型也能在资源受限条件下适配。

### 4.5 原生路线的软肋

原生训练质量最好，但代价是**必须重新预训练**，且 2026 年的审计暴露出训练动力学隐患：

1. **知识容量崩塌**：合成传记实验中，标准 cosine 调度下三值模型只保留 FP16 模型 6% 的事实比特容量，且模型越大缺口越大，而困惑度仅升 1.4–1.6×；机理是学习率驻留不稳定（LR dwell），崩塌定位在 output head，warmup-stable-decay + 10% cooldown 可把容量提升 2.7–4.3× [112]（详见第 11 章）。
2. **导出陷阱**：三值模型用高精度隐权重微调、导出时先转 bf16 再量化——审计三家实验室发布物，发现 bf16 强转可使 Falcon-E-1B GSM8K 从 58.79% 跌到 0.78%，2B4T 一次 bf16 存取掉 27.54 分；直接写训练好的 code 可修复 [111]。
3. **规模天花板**：原生三值目前最大开源规模仍在 2–3B（BitNet 2B4T、Falcon-E 3B）；20B+ 的当代强模型全部依赖 PTQ 转换（第 5、6 章）。

---

## 5. 路线二：后训练量化冲击 1.58 与 sub-1-bit

### 5.1 PTQ 为什么能在极限比特下工作：四大机理

当代 sub-2-bit PTQ 已远非「round 一下」，四个机理反复出现：

**（1）旋转不相干（rotation/incoherence）。** 用 Hadamard/Walsh 正交变换把重尾、离群的权重/激活分布抹平成近高斯子高斯，量化误差在各通道均匀化。QuIP# 用随机 Hadamard + E8 晶格码本 [15]；QuaRot 用旋转实现无离群 4-bit [45]；SpinQuant 把旋转变成可学习参数 [81]；HeRo-Q 从 Hessian 视角证明旋转降低最大曲率即可治「低误差、高损失」悖论，W3A16 下把 Llama3-8B GSM8K 抬到 70.15% [80]；ITQ3_S 把 256 点逆 FWHT 融进 CUDA 共享内存加载 [48]。

**（2）显著权重/通道保护。** PB-LLM [13]、BiLLM [14] 开先河：把少量显著权重留在高精度，其余二值化。PTQ1.61 把额外开销压到 0.0002 bit/权重 [18]；QTEA 用显著列 1:4 稀疏残差补偿 [31]；D²Quant 为 down-projection 设计双尺度量化器 + LayerNorm 内均值偏移校正 [49]。

**（3）低秩/多平面分解。** 二值/三值矩阵表达力不足，就用多个平面组合：DB-LLM 双二值 [27]、RaBiT 残差二值化（每条二值路径纠正前一条误差，RTX 4090 上 4.49× 推理加速）[50]、加法即一切的双二值因子分解 [53]、ExTernD 扩展秩三值分解（可证明任意逼近 bf16）[32]。NanoQuant 把它表述为低秩二值分解 + ADMM [19]，ShamAN-Q 再用 Shampoo 式 Kronecker Fisher 曲率替代对角重建几何 [21]。

**（4）码本/向量量化与格编码。** QuIP# E8 晶格 [15]、TesseraQ 块重建 [54]、CRVQ 通道松弛向量量化 [55]、ClusComp [56]、CubicQuant 参数化非均匀码本 [57]、XOR-Trellis 极低复杂度反量化 + 曲率感知无 Hadamard 量化 [58]、Computed Permutation Trellis（两次乘法 + 64 字节表实现近最优量化）[59]、TQIR 整数重建 Trellis [60]。

### 5.2 sub-1-bit：信息论地板之下

低于 1 bit/权重在信息论上意味着必须利用权重间的统计结构（非等概率、跨权重相关）：

- **NanoQuant**[19]：低秩二值分解使平均比特可低于 1，LLaMA2-70B 压缩 25.8×、单 H100 13 小时、8 GB 卡可跑；
- **LittleBit-2**[20]：识别「谱能量增益」（重尾谱下低秩二值近似优于小秩浮点基线）但标准奇异向量与二值超立方体几何失配，用内部潜旋转 + 联合迭代量化做几何预条件，在 1–0.1 bpp 建立 SOTA；
- **STBLLM**[28]：利用「部分权重随机翻转也不影响性能」做 N:M 结构稀疏实现 <1 bit；
- **BITCOS**[29]：利用三值符号非等概率（0 占比最高 51.5%）的熵编码压到 1.485 bit——注意 sub-1-bit 与「1.485 bit 的三值」都依赖同一事实：**真实权重分布远非均匀，名义等概假设高估了实际熵**。

### 5.3 规模化：8B、14B、235B 与「有效比特」诚实账本

2026 年 PTQ 的主战场是把方法在**当代主流模型**上端到端跑通并诚实记账：

- **CAT-Q**[22]：可学习调制（LM）+ 软化三值化（ST），512 校准样本即可，1.7B–8B 模型质量反超用 100B token 训练的 BitNet v1/v2（训练 token 少约 10 万倍），并首次把 14B–235B 模型在 8×A100 上 8–60 小时转成领先三值模型。
- **Qwen3-4B/8B 端到端三值化复现**[58 邻/59 邻]：TWLA 的 KOTMS+E2M-ATQ+GPTQ 补偿，4B 有效 1.641 bit（81.62% 参数量化）、十项能力比较准确率 64.5%→54.7%（BoolQ 保留 84.6%、ARC-C 仅 43.8%），打包 8.29→3.96 GiB；8B 保留 78.5% chance-corrected，比 4B 高 8.9 分——**规模本身提升抗压缩性**，但初步打包 GEMV 仍比 FP16 cuBLAS 慢，说明「压得下」与「跑得快」是两件事。
- **Qwen3 量化实证研究**[61]：1–8 bit 系统评测，中比特稳健、超比特语言任务显著退化。
- **混合精度自动化**：RAMP 用强化学习（SAC）逐层分配比特，Llama2-7B 3.68 GB 达 5.54 PPL，且只在 7B 上训练的策略零样本迁移到 13B/Mistral——支持「量化敏感度主要是架构性的」假说 [62]；ScaleBITS 硬件对齐比特宽度搜索 [63]；APreQEL 边缘自适应混合精度 [82]。

### 5.4 微格式战场：FP4/NVFP4/MX/HiF4 与 4-bit 以下的标准化

sub-2-bit 并不孤立，它下面垫着一层正在硬件化的 4-bit 微格式标准，二者共享离群值处理与内核工程：

- **Microscaling（MX）**[65]：块级缩放因子 + 窄浮点/整数，OCP 标准，首次在生成式 LM 上演示 sub-8-bit 权重激活梯度训练；
- **NxFP**[66]：NanoMantissa + 自适应微指数 + 码回收，解决 MX 在 6 bit 以下的离群值跟踪、量化电平空置、二进制码浪费三病；
- **NVFP4/FAAR**[67]：针对 Blackwell NVFP4 非均匀网格的可学习自适应舍入，仅 4 GPU 小时；**HiCal/HiF4**[68] 分层尺度编码离线校准；MXCode [69]、dMX [83]、AdaMX [84]、Advancing R&R microscaling [85] 持续把 MX 类格式推向推理与训练；
- **FP4 训练**[86][87]：可微量化估计器 + 离群值钳制补偿，13B/100B token 上训练精度可比 BF16。

这些格式是「云端 4-bit」与「端侧 sub-2-bit」之间的桥梁：端侧 SoC 的矩阵单元往往只原生支持少数整数/微格式类型，sub-2-bit 必须想办法映射进去（第 7 章 MixFold 的核心矛盾）。

---

![图 5 · 2026 冬季产品格局、祛魅证据与 2027 开放问题](diagrams/fig5_landscape.svg)

## 6. 2026 产品化爆发：模型发布潮与生态格局

### 6.1 共同基座：Inkling-2-Mini 与「12 月压缩潮」

2026 年 11 月 20 日 Thinking Machines Lab 发布 Inkling-2-Mini（26.4B，循环架构，ECI 151.0，Apache-2.0）【W1】。它在一个月内成为 sub-2-bit 社区的「共同基座」——原因恰是 Fermion 指出的工程难点：**循环模型是最难压缩的模型**，核心网络在每个 token 上反复执行，核心中的任何误差都会自馈并在长推理链上复合；标准低比特格式不适配该架构，社区构建被迫在网络大部分层退回 4-bit/8-bit，停在 7–9 GB 且仍掉精度【W2】。谁攻克它，谁就证明了 sub-2-bit 技术栈对最新架构的通用性。

12 月的主要发布（均为厂商/社区口径，保留率定义各不相同，不可直接横比）：

| 发布 | 主体 | 基座 | 体积/格式 | 自报保留率 | 运行时 | 许可 |
|---|---|---|---|---|---|---|
| Majorana-1 / 1S | Syzygy Research | Inkling-2-Mini | 5.59 GB（1.716 bpw）/ 4.89 GB（1.5 bpw） | 14 项总均 99.5% / 96.9%（EvalScope 11 项 99.1%/98.5%） | 自研 llama.cpp-mach、vLLM 解码 | Apache-2.0【W5】 |
| Neutrino-2 | Fermion Research | Inkling-2-Mini | 4.80 GB（10.87×） | 同套件 9 项 98.8% | 自研 Metal 4/NEON/CUDA 内核（闭源），pip 包 | 权重可用、限大公司商用【W2】 |
| Bonsai 2.5 27B | PrismML | Qwen3.8-27B（混合注意力） | 5.93 GB，1.76 bpw，g128+块 Hadamard | 16 项 82.1 vs FP16 84.3；工具调用 77.2 vs 77.7 | 官方 llama.cpp/MLX fork，Q2_0 已进上游 | Apache-2.0【W6】 |
| LookAtMyQuant v4 | shinmegamiboson（个人） | Inkling-2-Mini 等 | 4.7 GB 等多档位 | 同套件 93.6% | MLX runner | 见各 HF 卡【W7】 |
| Loyal-Puli 30B 等 | Loyal 等 | 多家 | 7.0 GB | 85%（自报） | 各自 | 各异【W2】 |

### 6.2 Majorana-1：最开放的一档

Syzygy Research 的 Majorana-1 是这波发布中工程透明度最高的【W5】：

- 格式明确：1.716 bpw 默认档（5.59 GB 打包权重，GGUF 5.71 GB）与 1.5 bpw 的 1S（4.89 GB，GGUF 5.01 GB）；视觉塔与 MTP drafter 从基座原样复制不量化；
- 基准完整：14 项含智能体任务（Terminal-Bench 2.1、AutomationBench、DeepSWE），1.716-bit 档在 DeepSWE（Claude Code 智能体）上反超基座 116.3%，AIME 2025 101.3%，MATH-500/HumanEval+/MBPP+/BFCL 100%–100.6%；但 1.5-bit 档智能体均分掉到 91.0%——**0.2 bit 的差异在长程智能体任务上被放大**；
- 生态友好：提供 GGUF（llama.cpp-mach 分支）与 vLLM 解码路径，Apache-2.0；HF 记录 408 likes、3,604 下载（2027-01-01 快照）。

### 6.3 Neutrino-2：最激进的系统工程与最激烈的开放性质疑

Fermion 的差异化不在单点算法而在全栈【W2】：

1. **打包权重直读内核**：Metal 4、ARM64 NEON、CUDA（Turing 到 Blackwell，SM75–SM120）从零编写，打包权重直接进 SIMD lane 与 warp 寄存器，从不在内存中展开；
2. **131 MB 投机头**：仅模型体积 2.7%，用 Neutrino-2 自产的 1.65 亿 token 推理/数学/代码/工具调用数据训练，读模型内部表征，Metal 4 管线并行验证最多 16 个草案 token；44.4 → 80.5（数学）→ 102.1 tok/s，且每个草案 token 经验证、精度不变；
3. **Fermion-KV**：131K 上下文总占用 6.3 GB（KV 仅 0.85 GB），65K 上下文 prefill 快 1.85×、decode 快 1.35×；跨四个模型族在同内存预算下优于 SealKV，H100 vLLM 集成 16/16 配置吞吐 1.1–2.2× BF16；
4. **可靠性**：11,689 提示零重复循环，并内置思考环路断路器。

但开放性争议也是最大的【W3】：权重许可限制大公司；压缩方法语焉不详（HN 头评：「他们把压缩方法视为秘方」）；核心内核与 pip 包闭源；社区逆向发现格式「没什么真正专有内容」，但转 GGUF 会膨胀到约 17 GB，danslo 放出 neutrino2-vulkan（llama.cpp + Vulkan，Radeon 8060S 约 70 tok/s）。这一案例典型展示了 sub-2-bit 生态的新矛盾：**价值正从模型权重转向「格式 + 打包内核 + KV 方案」的系统栈**，而系统栈可以在不违反基座 Apache-2.0 的情况下保持专有。

### 6.4 Bonsai 2.5：为智能体而生的三值 GGUF

PrismML 的 Ternary Bonsai 2.5 27B 基于 Qwen3.8-27B（24.35B 语言 + 0.47B 视觉 + 2.54B embedding/lm-head；约 75% 线性/25% 全注意力的混合架构），权重为 g128 三值（每 128 权重一个 FP16 scale，块级 Hadamard 基），1.76 bpw、5.93 GB（FP16 53.8 GB，约 9× 压缩）【W6】：

- 工具调用五基准（τ²/τ³-Bench、BFCL v3/v4、AppWorld）平均 77.2 vs FP16 77.7；智能体编程达 FP16 的 90%（Bonsai 2 时仅 63%）；
- MTP 草稿头在 NVIDIA GPU 上 decode 加速 1.5–1.8×，H200/B200 约 300 tok/s；内核比 Bonsai 2 发布日快 2.3–3.0×；
- `Q2_0` 文件可在**上游原版 llama.cpp** 运行，`PTQ1_0` 正在合入评审——这是与 Neutrino-2 相反的生态策略：最大化运行时中立性。

更早的 2026 年 7 月，Bonsai 27B 的 1-bit 版（二值 + group scaling，约 1.125 有效比特，3.9 GB）首次让 27B 级模型跑上 iPhone 17 Pro（约 11 tok/s），中文技术社区广泛报道【W10】。

### 6.5 大众路线：Unsloth Dynamic、llama.cpp IQ 与腾讯落地

不是所有 sub-2-bit 都追求 26B 前沿。更大的用户量在「把任意开源模型压到自己硬件能跑」：

- **Unsloth Dynamic GGUF**：逐层动态量化，imatrix 评估层敏感度，不敏感的 MoE 专家层压到 1-bit/TQ1_0，敏感层保留 2–8 bit；DeepSeek-R1/V3.1、GLM-5.2 等超大 MoE 在发布后数天内即有 1-bit 档位（社区二手资料称 V3.1 671→170 GB、GLM-5.2 744B 级→约 217 GB，具体数字以 unsloth.ai 官方博客与 HF 卡为准，本报告未直连核实，不作为硬数据）【W10】；
- **llama.cpp IQ 家族**：IQ1_S/IQ1_M/IQ2 等基于码本/格的 I-Quant 是消费硬件上最通用的 sub-2-bit 格式；HN 用户实测 Inkling-2-Mini IQ4_NT 14 GB 在 48K 上下文稳定可用，而更低比特的循环模型更容易循环【W3】；
- **腾讯 Hy-MT 翻译模型**：`tencent/Hy-MT2-1.8B-GGUF`（HF 实际仓名，下载量 42 万+）与 Hy-MT3 系列把离线翻译模型压到手机可跑档位；Hy-MT3 还有 30B-A3B MoE 版本（GGUF 下载 21 万+）【W12】。这是 sub-2-bit/低比特在消费级 App 中规模化落地的样本；
- **LookAtMyQuant**：个人量化者 shinmegamiboson 的多档位系列（Qwen4-35B-A3B 各档下载 4.5 万–17 万、Inkling 各档数千到 1.8 万），显示**个人量化者已成为与公司实验室并行的发布力量**【W7】。

### 6.6 生态格局：三层结构

2026 年底的 sub-2-bit 生态可分为三层：

1. **前沿模型压缩层**（Syzygy/Fermion/PrismML）：争夺最新基座的最高保留率与最快端侧速度，竞争焦点是定制内核与 KV 方案；
2. **通用工具链层**（llama.cpp、Unsloth、bitnet.cpp、MLX 生态）：格式标准（GGUF Q2_0/PTQ1_0/IQ 系列）、上游合入、跨硬件覆盖；
3. **产品落地层**（腾讯 Hy-MT、手机厂商 NPU 工具链、边缘 Agent）：不追求前沿能力，追求离线、隐私、功耗与单位成本。

---

![图 4 · 端侧部署栈：格式 × 运行时 × 硬件后端，与 27B 的内存/速度账](diagrams/fig4_stack.svg)

## 7. 系统栈：查表内核、CPU/GPU/NPU 与「不许解压」

### 7.1 为什么通用运行时会把优势丢光

sub-2-bit 的系统铁律是 **decode 以权重为中心（weight-centric）**：batch=1 时每 token 把全部权重从 DRAM 读一遍，每个权重只用一次。若运行时在矩阵乘前把权重反量化成 BF16：（a）内存占用回到 16-bit 水平（Neutrino-2 竞品 56–112 GB、GGUF 转换 17 GB 的现象）；（b）权重流量回到 16-bit，带宽优势归零；（c）还要付反量化开销。因此 2024–2026 年系统研究的全部核心可概括为一句话：**让打包权重一路流到执行单元，中间不展开**。

### 7.2 CPU：查表与符号加减两条内核路线

- **T-MAC（2024）**[64]：LUT 路线奠基作。把低比特权重 × 高精度激活的 mpGEMM 转成按位查表，统一支持多种比特宽度且内核复杂度随比特数线性；对比 llama.cpp 最高 4× 吞吐、70% 节能；BitNet-b1.58-3B 在 M2-Ultra 单核 30/八核 71 tok/s，树莓派 5 达 11 tok/s。
- **bitnet.cpp（TL 与 I2_S）**[9]：TL（Ternary Lookup）解决旧按位法的空间低效；I2_S（Int2 with Scale）保证无损边缘推理；x86 2.37–6.17×、ARM 1.37–5.07×。
- **FairyFuse（2026）**[71]：把 widely-linear 层的 8 个实值子 GEMV 融进一个 AVX-512 循环，掩码加减、零浮点乘法；Roofline 显示 16× 压缩把 GEMV 从内存受限推向计算受限，内核 29.6×；单路 Xeon 8558P 端到端 32.4 tok/s，比 Q4_K_M 快 1.24× 且近无损（WikiText-2 PPL 5.52 vs 5.47）。**关键观察：该收益在 GPU 上很小——CPU 才是三值乘法免费化的最大受益者。**
- **Litespark（2026）**[72]：整数点积指令替代矩阵乘，Apple Silicon 18.15× 吞吐、7.15× TTFT、6.03× 内存缩减，Intel/AMD 最高 95.81×，pip 可装。
- **RegLUT（2026-12）**[70]：指出 LUT 内核「优化错了成本」——表读是缓存加载，真正瓶颈是部分和在哪里累加；旧内核窄部分和落盘在真实层尺寸下溢出 L1。RegLUT 把权重直接当 L1 大小表的索引、部分和留在向量寄存器，prefill 比 Vec-LUT 快 1.69×、比 llama.cpp 三值内核快 2.97×（跨四款边缘 CPU 含手机），节能 28%。
- **多节点 CPU**[76]：双路四 NUMA 服务器即使权重本地化，线程仍有 20–48% 时间在同步点等待；Megatron 式列切分优于行拥有切分，引擎快 1.5–2.1×。
- **RISC-V 原生三值指令**[88]：在开源 Rocket 核加单周期 SIMD 三值点积自定义指令，内核级 10.58× 于标量、LUT 仅增 1.25%，全栈从 Chisel RTL 贯通到 llama.cpp——通用 ISA 开始为三值让路。

### 7.3 Apple 平台：ANE/GPU 的「放置」玄学与 M5 红利

- **ANE 编码-放置效应**[79]：通过 Core ML 公共路径研究五个检查点发现，压缩改变的不只是内存流量还有**加速器放置**——M1 上较小的 fp16 导出竟在 CPU 执行（即便允许 ANE），而压缩版本触发 ANE 活动；int8 导出暖身延迟降 1.9×。压缩比较必须联合测量后端选择、延迟与流量。
- **BaseRT（2026-07）**[78]：Apple M5 Neural Accelerators 上的同类最佳 LLM 推理方案，是 Neutrino-2 宣称「深度利用 M5 GPU Neural Accelerators 与 M3 后新缓存架构（Dynamic Caching）」的学术背景【W2】；M1/M2 尚不能饱和内存带宽。
- **Ternix-9B**[23]：2.53 GB CPU 执行权重，Intel Core Ultra 5 笔记本 32.19 tok/s、Apple M6 达 51.85 tok/s（九款 x86/ARM CPU 评测）。

### 7.4 移动 GPU/NPU：整数原生管线

- **BitLLM（2026-10）**[73]：移动 GPU 上量化 LLM 的差距主要来自频繁的量化↔浮点转换与 KV 增长导致的低效访存；自适应 KV 布局打包 + 整数原生执行管线（转换推迟并重叠到热路径外），对 llama.cpp/MNN-LLM/LiteRT-LM/MLC-LLM 平均 1.78×/1.73×/1.58×/1.47×。
- **MixFold（2026-11）**[74]：骁龙 8 Elite Gen5 的 Hexagon NPU 矩阵单元每 tile 只支持单一数据类型，3-bit 与对称 2-bit 权重用原生整数运算执行、解码中不展开；按输出通道组对齐 tile 分配精度，比 llama.cpp Hexagon 后端快 1.16–1.41×、每焦耳多生成 1.5–4.3× token。
- **TileFuse（AMD NPU）**[75]：融合混合精度内核库；**BitPrefill**[77]：W1.58A4 算子把权重三值、激活 4-bit，直接跑在原生 INT4 tensor core 上，把计算受限的 prefill 从 BF16 矩阵乘变低比特，RTX 4090 与 Jetson Orin Nano 上 prefill 约 1.42×、精度几乎无损。
- **LazyWeights**[100]：GPTQ 码本调优使整数码可压缩 + Huffman 交织车道无损编码 + DRAM/L2 间按需解码，GPU 内核不变、只搬编码字节；在 1%/3.5% 困惑度预算下比最佳 GGUF 再小 5.7–31.4%，Orin 上每 token 时间/能耗再降 36%/38%。

### 7.5 服务端：批量场景的收益边界

祛魅研究《Twice as Fast, Until It Isn't》系统整理可核实的公开测量后给出一条铁律 [103]：**小批量解码受内存带宽限制，4-bit 权重大致翻倍速度（Qwen2.5-14B 在 A100 上 2.12×），但大批量使 GPU 计算受限时收益消失（Gemma 3 12B batch=256 仅 1.02×），那时 FP8 才是仍有用的方案**。且公开数据极其残缺：只有两个 checkpoint（都是 Gemma 3 12B INT4）同时有 vLLM 计时与精度分，许多 HumanEval 精度差落在基准采样噪声内。这意味着 sub-2-bit 在云端的价值主要在**小批量/长尾/每用户成本**，而非高吞吐饱和服务——后者应交给 FP8/FP4。Neutrino-2 的 H100 2,073 tok/s@B=288 仍用满 78 GiB 显存【W2】，也印证批量场景内存节省大于算力节省。

---

## 8. 另一半战场：激活、KV Cache 与投机解码

权重只占端侧内存问题的一半。长上下文下 KV Cache 线性增长，16 GB 笔记本跑大模型常在远未到 131K 时就 OOM；而低比特权重配高精度 KV 还造成执行引擎不匹配。

### 8.1 低比特 KV：从 2-bit 到 sub-1-bit

- **KIVI（2-bit KV，免调优）**[107] 与 **KVQuant（支撑千万级上下文）**[108] 是云端先驱；端侧侧《Don't Waste Bits!》给出轻量端侧模型的自适应 KV 量化 [109]。
- **TaSQ（1-bit KV 向量量化）**[101]：查询引导通道加权 + 跨头归一化 + 协方差感知通道分组，裁剪 VQ 目标空间，RoPE 兼容且可融进投影权重；SGLang 实现支持 14× 批量、1.87× 峰值吞吐。
- **GSRQ（sub-1-bit KV）**[102]：增益-形状残差量化，用 GSK-means 修复高维 K-means 的质心收缩，1 bit 下 LongBench 平均从 11.34 抬到 33.54。
- **MeltKV**[104]：内存对齐可变比特打包 VQ + 头间码本共享，压到 1 bit 仍比 SOTA VQ 省 48.1% 内存、降 52.9% 延迟。
- **LoopVQ**[105]：专门针对循环模型——KV 沿循环轴高度冗余且各循环步量化敏感度差异大，多步通道联合编码，0.5 bit/元素即优于标准模型的通用 VQ；与 TaSQ 组合 0.25 bit 仍保留大部分 BF16 精度；SGLang 中 32K 上下文解码延迟近减半，Ouro 1.4B/2.6B 峰值吞吐 +4.3×/6.1×。
- **服务态动态降级 Downshift**[114]：vLLM 把 KV 数据类型当作系统原语，内存压力下在一个 decode 步内把运行请求的 KV 从 INT8 原地丢位降到 INT4/2-bit，压力缓解后新页写高精度——KV 精度从「启动时固定」变成「随负载伸缩」。

### 8.2 三值统一引擎与 Fermion-KV

《Unified LUT Inference with Signed-Digit K/V Caches》指出：只压 KV 不解决引擎错配——注意力在线生成 K/V，通常由独立的高精度引擎处理 [115]。它把运行时 K/V 状态存为围绕注意力归约结构组织的多平面有符号数字（signed-digit），直接被激活派生的表消费，线性投影与注意力共享多流数据通路，无需稠密 K/V 物化。产业侧 Fermion-KV 是同一思想的产品化：131K 上下文 KV 仅 0.85 GB，跨模型族优于 SealKV【W2】。

### 8.3 低比特时代的投机解码

- **BitMTP**[116]：超低比特骨干 + 多 token 预测直接结合会因掩码起草缺中间输入、宽计算与 KV 更新抵消节省而失败；联合 NTP+MTP 目标 + 置信度/投机/混合三模式 + 已接受前缀对齐契约（提交前缀、KV 边界、CUDA Graph 重放一致），H20 上 BitNet b1.58-2B 均速 2.2×、Bonsai 1.7B–4B 2.1–2.4×。
- **TriSpec**[117]：三值投机解码，轻量代理批准易验证草案、仅不确定 token 才唤起完整目标模型，比标准投机解码再快 35%、目标模型调用少 50%，可叠加 EAGLE-3。
- 产业侧 MTP 草稿头成为标配：Bonsai 2.5 MTP 版 1.5–1.8×【W6】；Neutrino-2 用 131 MB（模型 2.7%）自训练投机头把 44.4 抬到 102 tok/s【W2】。

---

## 9. 专用硬件：FPGA、存内计算与把权重烧进硅片

当权重只有三个值，硬件可以被彻底重构。这是 2026 年 sub-2-bit 论文密度最高的学术方向，也是「1-bit 时代真正杀手锏」所在。

### 9.1 为什么通用芯片浪费三值模型

三值线性层无需乘法器，但 GPU/CPU 仍按浮点/整数矩阵乘组织：要么反量化（搬运与转换开销），要么用不到位宽的整数单元。Roofline 分析表明三值 decode 的瓶颈是**打包权重投送、归约与算子占用率**，不是算术 [93]。专用硬件沿四条路线演进。

### 9.2 FPGA：从边缘卡到 HBM 加速卡

- **TerEffic**[89]：370M 模型全片上设计 16,300 tok/s（比 Jetson Orin Nano 快 192×），能效 455 tok/s/W（19×）；HBM 辅助设计在单板处理 2.7B 达 727 tok/s（3× A100）。
- **TeLLMe**[90]：首个在 7W 低功耗 FPGA（AMD KV260）上完整支持 prefill+decode 的三值加速器，查表矩阵引擎 + 融合注意力。
- **PENSA（2026-11）**[93]：AMD Alveo U50 HBM 上端到端加速 BitNet b1.58 2B4T，双行分区三值矩阵引擎每周期每引擎处理 1,280 个三值权重，104.1 MHz 下上下文 128 时 58.09 tok/s，2.14–3.14× 于同模型 Xeon 基线。
- **SPARTA**[94]：自适应注意力 + 统一数据通路的稀疏三值加速器，面向长上下文边缘推理。
- **BitVLA（2026-12）**[98]：2.82B 三值 VLA 模型在 Kria KV260 上端到端运行（四个流式三值矩阵引擎 + 自研整数注意力单元），8 动作块 15.24 s/96 J，比板载 CPU 快 51×，LIBERO-Spatial 仿真 488/500 集——首个 FPGA 端到端三值 VLA。

### 9.3 ASIC：mW 级三值核与 ROM 化

- **VitaLLM**[91]：TSMC 16nm，异构双核（TINT-Core 海量三值投影 + BoothFlex-Core 混合精度注意力），Leading-One 预测剪枝 KV 读取；70.70 tok/s 仅占 0.223 mm²、65.97 mW，FOM 17.4 TOPS/mm²/W。
- **TOM**[92]：把三值权重综合成标准单元逻辑的稀疏感知 ROM（零值无面积开销）+ SRAM QLoRA 适配器保持可微调性 + 工作负载感知电源门控；BitNet-2B 达 3,306 TPS。
- **Ankhdjet（2026-08）**[97]：开源编译器把 HF 三值 checkpoint 降为固定 compute-in-ROM 宏的 via-mask 程序，跑在开源 SKY130 PDK 上，全开源工具链签核（DRC/LVS 零违规），已提交 TinyTapeout/ChipFoundry 流片（2027 年预期回片）——**模型专用硅首次可用完全开源基础设施复现**。商业侧 Taalas HC1 已在先进节点验证过硬连线权重，但工具链闭源。
- **RISC-V 三值扩展**[88]：Rocket 核单周期 SIMD 三值点积指令（前述），代表「通用 ISA 加一条指令」的轻量路线。

### 9.4 存内计算（PIM/AIMC）：在 DRAM 旁边算

- **BitAcc（2026-12）**[95]：DDR5 模组上的分层近存处理——关键观察是三值投影可拆成「激活相关（小、所有 bank 相同）」与「权重相关（大、无需乘法器）」两部分，后者在 bank 级 PE 就近执行，前者在 DIMM 级共享 PE 只算一次；125M–100B 配置下解码吞吐平均比 llama.cpp/T-MAC/Apple M2 Ultra 方案快 3.14×/3.18×/10.87×。
- **PALUTE**[96]：单片 3D DRAM 上的 LUT 存内处理，0.16 W 下端到端 1,264 TPS，能效比 CHIME 高 12.8×。
- **模拟存内计算的生存阈值**[99]：1,509 片仿真芯片 × 7 个模型 × 5 种存储技术的预注册研究发现：每个 ≥2B 模型都存在读噪声的**尖锐阈值**——阈值以下精度平稳，噪声增大 2–3 倍即崩溃；在各技术文档噪声区间中心，≥4B 模型在 SRAM/CMOS/FeFET/ReRAM 上 19/20 条件无需重训即保留 ≥90% 精度；PCM 因漂移导致终身失效。这给 AIMC 落地给出了可测量的器件门槛。
- **LoopSlice-CIM（2026-12）**[118]：针对循环模型的跨循环增量 CIM，利用跨循环状态演化复用 4-bit 低比特响应，32 循环 Huginn-3.5B 请求延迟降 35.7%、解码延迟降 40.1%。

### 9.5 硬件生成器与设计空间祛魅

《Hardware Generation and Exploration of LUT-based Accelerators》形式化三值 LUT 加速器设计空间，开源生成器 + 解析成本模型（TSMC 16nm 综合验证），并挑战了若干文献假设：**最优架构根本上由激活数据类型决定——LUT 复用对高成本算术（FP16）收益巨大，对小整数类型收益递减**；盲目增大核规模并非最优 [119]。这提醒：三值专用硅的红利依赖端到端低比特（权重+激活+KV），只三值权重而激活 FP16 会让 LUT 硬件的价值大打折扣。

---

## 10. 端侧外溢：VLA 机器人、语音、嵌入与 Agent

低比特化在 2026 年明显从「语言模型压缩」外溢为整个端侧智能栈的通用手段：

- **机器人 VLA**：LoopQ 发现在 ≤2 bit 下标准 PTQ 崩溃的两个错配——静态离线示范校准带来分布偏移（量化扰动把策略推进未见状态，误差复合）与「逐层权重重建误差是错误代理」（动作生成只依赖动作头消费的表征）；on-policy 校准 + readout 对齐微调后，全线性层 2 bit 在 LIBERO-Plus 达 60.4%（FP 61.8%），1 bit 的 π0.5 仍完成 80% LIBERO，Jetson AGX Thor 上权重小 4.1×、内存少 44% [120]。BitVLA FPGA 端到端见 9.2 节 [98]；ActQuant 做 VLA 动作引导的骨干仅权重量化 [121]；LiteVLA-Edge 给出 Jetson Orin 级 150.5 ms（6.6 Hz）全离线 ROS 2 管线 [122]。
- **语音/音频**：Fermion 的 Phonon Nano 把英语语音识别压到 8.4 MB（比它大九倍的模型 WER 更高），Phonon-2.5 以 156 MB 支持 25 语言【W8】；学术侧 BitECG 把 1.58-bit 三值网络用于实时边缘 ECG 生物识别 [123]，sub-1-bit Conformer 用可变秩二值分解 [124]。
- **文本嵌入与检索**：BitNet Text Embeddings（BITEMBED）把 LLM 骨干转成 BitNet 式三值编码器 + 量化激活 + 归一化修正，持续对比预训练+蒸馏，输出向量还可选多存储精度，MMTEB 上与 FP 教师大体可比 [125]——对大规模 RAG 索引的内存/带宽成本意义直接。
- **端侧 Agent 与多智能体**：边缘多智能体场景的持久化 Q4 KV 缓存研究 [126]、RAMP 式按设备能力自适应混合精度 [62]，与 Neutrino-2 配套的 Apache-2.0 本地 Agent Collider（零遥测、内置 MCP 工具、思考环路断路器）共同指向「**本地主力模型而非降级备选**」的产品定位【W2】。
- **边缘 RL 与适配**：BitRL 在 1-bit 量化 LM 上做 RL 智能体，10–16× 内存缩减、3–5× 能效，保留 85–98% 任务表现，并给出量化作为结构化参数扰动的收敛界 [127]；TerMeZO 让 BitNet 在边缘用零阶方法微调 [43]。

---

## 11. 祛魅与能力科学：什么在低比特下真正死去

2026 年下半年最重要的变化，是社区从「能压多小」转向「压完之后到底死了什么」。以下研究构成对营销数字的必要对冲。

### 11.1 聚合精度掩盖单点翻转

《How Many Bits Does Intelligence Need?》指出两个被混淆的障碍：非结合浮点累加在不同 batch/并行切分/硬件间漂移，而聚合精度即使 |ΔAcc|<1 pp 也掩盖 5%–15% 的逐样本决策翻转；用结合性定点整数累加（Q32，KL_compute=0）解耦后，6 个模型 × 完整 MMLU × 7 比特宽度的 126 万次评估显示翻转率按 KL$^{1/2}$ 衰减（8.77× = √76.9×）[52]。含义：**两个模型平均分相同，不代表它们在同一道题上给出相同答案**——用单一聚合分比较 sub-2-bit 构建可能严重误导。

### 11.2 知识容量崩塌：困惑度看不见的失败

《Linger and Lose》用已知信息量的合成传记测量「每参数存储的事实比特」：标准 cosine 调度下三值模型仅保留 FP16 模型 **6%** 的知识容量，缺口随模型变大而扩大，困惑度却只升 1.4–1.6×；模型先获得容量再失去它，机理是学习率驻留不稳定，崩塌定位在 output head（该处权重在模型永远无法预测的值上不受控增长）；warmup-stable-decay + 10% cooldown 可把容量提升 2.7×（25M）到 4.3×（50M），降低输出头学习率可防止失败 [112]。

### 11.3 词汇与语言能力的分层死亡

- 《Saying, Not Knowing》审计 13 个家族 27 个量化产物在 429 个验证罕见词上的表现：Q2（约 2.6 bit）下出现三档——完全崩坏、<2B 模型严重语义解离（定义正确率比基线低 20–67%，数倍于「会不会写出该词」的表面损失）、≥3B 基本稳健；损失随词频升高，词表大小不预测损伤（Spearman ρ=0.12），参数量主导（ρ=0.72）；**Q4_K_M 在 ≥1B 上词汇层面仍干净，且 WikiText 困惑度无法校准该损伤** [110]。
- 《Not All Linguistic Capabilities Degrade Equally》在 92 个条件下发现事实一致性比语法更稳健（4-bit 下 AlignScore 仅 −1.8%），而语法变化方向依赖架构（Qwen 退化 +19%，Llama 反而改善 −12.8%）[128]。
- Cloe 实验（Qwen3.5-0.8B 三值化，72.4M token QAT）：线性探针从教师表征能恢复 43.76% MMLU 答案，三值后仅 26.19%（接近随机），专家事实信息丢失；但十项任务平均保留教师 77.1%，微调后 SST-2 达教师 95.6%——**退化是非均匀的，且适配性仍在** [129]。

### 11.4 长链推理最脆弱，且会「循环」

LoopBit 的动机数字极具代表性：1.30 GB 三值 Qwen3.5-4B 保留 86% core 分却只剩 29% AIME 分 [51]。这与 HN 上大量「低于 8-bit 就容易重复循环」的用户反馈一致【W3】【W4】：推理模型的长自馈链把每步小误差复合，循环架构尤其如此（Neutrino-2 把「零循环」作为核心卖点正是对应该痛点）。RTAQ 进一步研究 MoE 推理终止感知量化 [130]，《Attend to Your Own Thoughts》则从思维 token 视角处理推理模型 PTQ 崩溃 [131]。

### 11.5 工程陷阱：bf16 导出、账目不诚与基准噪声

- **bf16 导出事故**：三值模型经「隐权重→bf16→重新量化」导出可使 GSM8K 从 58.79% 跌到 0.78%，且在三个新种子上方向一致；直接写 code 可修复 [111]。
- **有效比特不透明**：大量「1.58-bit」发布实际为 1.625/1.716/1.76 bit（打包与 scale），embedding/视觉塔/MTP 头常保持 16-bit；Qwen3-4B 端到端研究是诚实账本的范例（1.641 有效 bit、81.62% 覆盖、明确声明未测端到端任务精度）[46]。
- **基准口径不可比**：Majorana 用 14 项、Bonsai 用 16 项、Neutrino 用 9 项，「保留率」分母各异；Neutrino 表中 Bonsai 97.4% 明确标注「reported，厂商自有套件」【W2】。《Twice as Fast》发现许多 HumanEval 精度差落在采样噪声内、速度测量缺少同引擎同批次条件，并给出七条测量清单 [103]。
- **小模型架构比较的基线陷阱**：60K 参数复现显示「深度/宽度形状」效应（22.6%）远大于被宣传的架构效应，单种子比较不可信 [40]。

### 11.6 安全与隐私的新面

本地全量可检查权重意味着攻击者可直接观察内部激活、构造精确输入——HN 讨论中「广告将针对你的 AI 而非你」成为高票洞见【W3】；另一方面，本地推理带来数据不出端、无 API 依赖、不可被服务方单方面降级（本地模型的「棘轮效应」：不升级就不会变差）等结构性隐私与可靠性收益。低比特模型的安全评测（越狱、投毒）在语料中仍近乎空白，是明确的研究缺口。

---

## 12. 开放问题、选型建议与落地 Checklist

### 12.1 开放问题

1. **原生三值的规模天花板能否突破 3B？** 20B+ 当代模型全部依赖 PTQ；原生 QAT 的规模化（100B token 级）经济性仍存疑。
2. **PTQ 能否同时拿到「权重+激活+KV」端到端低比特且近无损？** W2A4KV2 已有进展 [36]，但产品发布普遍仍是 W1.58A16KV(fp16/压缩)，端到端低比特的系统红利尚未在 26B 级兑现。
3. **能力分层退化的可预测性**：事实记忆、罕见词、长链推理、工具调用的退化能否在压缩前由 Hessian/Fisher 敏感度（HeRo-Q [80]、Fisher 注水 [52]）精确预测并自动分配比特？
4. **循环/推理模型的可靠性**：重复循环的机理（量化误差 × 长链自馈）与运行时断路器、量化感知 RL（LoopBit [51]）能否成为标配？
5. **专用硅何时商用**：Ankhdjet 2027 回片、Taalas HC1 商业验证之后，三值 ROM/PIM 能否从论文进入手机 SoC？
6. **格式与内核标准化**：PTQ1_0 进 llama.cpp 上游、GGUF 对循环/MTP/三值 scale 的原生支持，决定生态是收敛还是继续「每家一个运行时」。
7. **评测科学**：逐样本翻转率、能力分层探针、同引擎同批次速度测量需要成为发布规范，而非营销表格。

### 12.2 选型建议（2027 年初视角）

- **要最新最强基座、能接受定制运行时**：选 Majorana-1（Apache-2.0、GGUF+vLLM 路径、透明度最高）或 Neutrino-2（速度/KV/可靠性最好但许可与闭源内核受限）；务必在自己的工作负载上复测循环与工具调用。
- **要智能体/工具调用与运行时中立**：Bonsai 2.5（上游 llama.cpp 可跑、工具调用近 FP16）。
- **要把任意开源模型压到自己硬件**：Unsloth Dynamic GGUF + llama.cpp IQ 家族，敏感层高精度、MoE 专家层 1-bit。
- **原生三值生态/自研**：BitNet b1.58 2B4T + bitnet.cpp（CPU）、Falcon-E 产品线；2–3B 以下、追求极致能效与单位成本时首选。
- **Apple 设备**：MLX/MLX-Swift 路线与支持 M5 Neural Accelerator 的内核；M1/M2 注意带宽利用尚不成熟。
- **手机 NPU/边缘 SoC**：优先整数原生管线（MixFold/BitLLM 类），避免运行时反量化；核对 SoC 矩阵单元原生支持的数据类型。
- **生产前**：用 ≥3B 模型规避词汇解离；Q4_K_M 是词汇安全档，sub-2-bit 必须做领域罕见词与长链任务的针对性评测；不要只看困惑度与平均分。

### 12.3 落地 Checklist（20 条）

**模型与格式**
1. 区分名义比特（1.585）、打包有效比特（1.625/1.716/1.76…）与磁盘/运行时字节三本账，要求发布方给全。
2. 确认 embedding/lm-head/视觉塔/MTP 头是否 16-bit——它们可能占小模型文件的大头。
3. 在目标运行时实测峰值内存，拒绝「磁盘 4.8 GB、运行时 17 GB」的构建。
4. 循环/MTP 模型确认运行时原生支持，否则大概率退回 4/8-bit 或膨胀。
5. 优先选择有上游运行时（llama.cpp/MLX/vLLM）路径与 Apache 类许可的构建。

**评测**
6. 同时报告聚合分与逐样本决策翻转率，警惕 <1 pp 平均分下 5–15% 翻转 [52]。
7. 单独测长链数学/推理（AIME 类）与重复循环率，不要用 core 平均分代替 [51]。
8. 测领域罕见词的「会写 vs 会定义」两层，<2B 模型尤其警惕 [110]。
9. 测工具调用/严格 JSON/多语言，保留率在不同能力上差异巨大。
10. 多 seed、同引擎、同 batch、同硬件测速度；区分 prefill/decode、投机开/关 [103]。
11. 厂商自报「reported」套件数据只作线索，以同 harness 复测为准。

**系统**
12. 确认权重在内核中全程打包直读，无反量化到 BF16 的热路径。
13. batch=1 看带宽利用率与 tok/s；高并发饱和服务优先 FP8/FP4，别为 sub-2-bit 而 sub-2-bit。
14. KV 压缩与权重压缩一起规划（131K 上下文场景 KV 可成主占用）。
15. 投机/MTP 头验证精度无损后再谈加速比；分开报告有无草稿头速度。
16. CPU 部署优先三值符号加减/LUT 专用内核（AVX-512/NEON），收益远大于 GPU。
17. 手机 NPU 先查矩阵单元原生类型，3-bit/2-bit 需对齐 tile 分配避免向量单元转换。

**训练/转换与运维**
18. 原生 QAT 用 warmup-stable-decay + cooldown，监控 output head 与知识容量而非只看 PPL [112]；导出直接写 code，避免 bf16 重量化 [111]。
19. PTQ 转换后做端到端任务复测再发布（「打包无损」≠「任务无损」）[46]。
20. 本地部署把模型文件纳入供应链审计（定制二进制内核是新攻击面），并评估权重白盒可访问性带来的提示注入/提取风险。

---

## 13. 参考文献

> 说明：[1]–[131] 为 arXiv 论文（编号均取自 197 篇逐一核实语料库，标题/日期以 arxiv.org 摘要页元数据为准）；[W1]–[W13] 为一手网源（快照于 2026-12-28 至 2027-01-01）。

### 13.1 arXiv 论文

1. Li, Fengfu, Liu, Bin, Wang, Xiaoxing et al.. Ternary Weight Networks. arXiv:1605.04711（2016/05/16）. https://arxiv.org/abs/1605.04711
2. Wang, Hongyu, Ma, Shuming, Dong, Li et al.. BitNet: Scaling 1-bit Transformers for Large Language Models. arXiv:2310.11453（2023/10/17）. https://arxiv.org/abs/2310.11453
3. Ma, Shuming, Wang, Hongyu, Ma, Lingxiao et al.. The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits. arXiv:2402.17764（2024/02/27）. https://arxiv.org/abs/2402.17764
4. Nielsen, Jacob, Schneider-Kamp, Peter. BitNet b1.58 Reloaded: State-of-the-art Performance Also on Smaller Networks. arXiv:2407.09527（2024/06/24）. https://arxiv.org/abs/2407.09527
5. Ma, Shuming, Wang, Hongyu, Huang, Shaohan et al.. BitNet b1.58 2B4T Technical Report. arXiv:2504.12285（2025/04/16）. https://arxiv.org/abs/2504.12285
6. Wang, Hongyu, Ma, Shuming, Wei, Furu. BitNet a4.8: 4-bit Activations for 1-bit LLMs. arXiv:2411.04965（2024/11/07）. https://arxiv.org/abs/2411.04965
7. Wang, Hongyu, Ma, Shuming, Wei, Furu. BitNet v2: Native 4-bit Activations with Hadamard Transformation for 1-bit LLMs. arXiv:2504.18415（2025/04/25）. https://arxiv.org/abs/2504.18415
8. Wang, Jinheng, Zhou, Hansong, Song, Ting et al.. 1-bit AI Infra: Part 1.1, Fast and Lossless BitNet b1.58 Inference on CPUs. arXiv:2410.16144（2024/10/21）. https://arxiv.org/abs/2410.16144
9. Wang, Jinheng, Zhou, Hansong, Song, Ting et al.. Bitnet.cpp: Efficient Edge Inference for Ternary LLMs. arXiv:2502.11880（2025/02/17）. https://arxiv.org/abs/2502.11880
10. Frantar, Elias, Ashkboos, Saleh, Hoefler, Torsten et al.. GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers. arXiv:2210.17323（2022/10/31）. https://arxiv.org/abs/2210.17323
11. Xiao, Guangxuan, Lin, Ji, Seznec, Mickael et al.. SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models. arXiv:2211.10438（2022/11/18）. https://arxiv.org/abs/2211.10438
12. Lin, Ji, Tang, Jiaming, Tang, Haotian et al.. AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration. arXiv:2306.00978（2023/06/01）. https://arxiv.org/abs/2306.00978
13. Shang, Yuzhang, Yuan, Zhihang, Wu, Qiang et al.. PB-LLM: Partially Binarized Large Language Models. arXiv:2310.00034（2023/09/29）. https://arxiv.org/abs/2310.00034
14. Huang, Wei, Liu, Yangdong, Qin, Haotong et al.. BiLLM: Pushing the Limit of Post-Training Quantization for LLMs. arXiv:2402.04291（2024/02/06）. https://arxiv.org/abs/2402.04291
15. Tseng, Albert, Chee, Jerry, Sun, Qingyao et al.. QuIP#: Even Better LLM Quantization with Hadamard Incoherence and Lattice Codebooks. arXiv:2402.04396（2024/02/06）. https://arxiv.org/abs/2402.04396
16. Du, Dayou, Zhang, Yijia, Cao, Shijie et al.. BitDistiller: Unleashing the Potential of Sub-4-Bit LLMs via Self-Distillation. arXiv:2402.10631（2024/02/16）. https://arxiv.org/abs/2402.10631
17. Ma, Liqun, Sun, Mingjie, Shen, Zhiqiang. FBI-LLM: Scaling Up Fully Binarized LLMs from Scratch via Autoregressive Distillation. arXiv:2407.07093（2024/07/09）. https://arxiv.org/abs/2407.07093
18. Zhao, Jiaqi, Zhang, Miao, Wang, Ming et al.. PTQ1.61: Push the Real Limit of Extremely Low-Bit Post-Training Quantization Methods for Large Language Models. arXiv:2502.13179（2025/02/18）. https://arxiv.org/abs/2502.13179
19. Chong, Hyochan, Kim, Dongkyu, Kim, Changdong et al.. NanoQuant: Efficient Sub-1-Bit Quantization of Large Language Models. arXiv:2602.06694（2026/02/06）. https://arxiv.org/abs/2602.06694
20. Lee, Banseok, Kim, Youngmin. LittleBit-2: Maximizing the Spectral Energy Gain in Sub-1-Bit LLMs via Latent Geometry Alignment. arXiv:2603.00042（2026/02/09）. https://arxiv.org/abs/2603.00042
21. Mei, Jonathan, Kim, Sang Hyub, Knitter, Oliver et al.. ShamAN-Q: Shampoo Augmented NanoQuant for Sub-1-bit LLM Weights. arXiv:2609.38521（2026/09/29）. https://arxiv.org/abs/2609.38521
22. Wang, Shigeng, Li, Chao, Kang, Yangyuxuan et al.. CAT-Q: Cost-efficient and Accurate Ternary Quantization for LLMs. arXiv:2606.26650（2026/06/25）. https://arxiv.org/abs/2606.26650
23. Xu, Guoxiang, Ji, Guozhen, Sun, Qi et al.. Ternix: Learning and Deploying Ternary Language Models with Shared Scaling. arXiv:2611.36480（2026/11/26）. https://arxiv.org/abs/2611.36480
24. Nielsen, Jacob, Schneider-Kamp, Peter, Galke, Lukas. Continual Quantization-Aware Pre-Training: When to transition from 16-bit to 1.58-bit pre-training for BitNet language models?. arXiv:2502.11895（2025/02/17）. https://arxiv.org/abs/2502.11895
25. Steinmetz, Cody, Childress, Gavin, Herbst, Aaron et al.. An Extra RMSNorm is All You Need for Fine Tuning to 1.58 Bits. arXiv:2505.08823（2025/05/12）. https://arxiv.org/abs/2505.08823
26. . OneBit: Towards Extremely Low-bit Large Language Models. arXiv:2402.11295（2024/02/19）. https://arxiv.org/abs/2402.11295
27. Chen, Hong, Lv, Chengtao, Ding, Liang et al.. DB-LLM: Accurate Dual-Binarization for Efficient LLMs. arXiv:2402.11960（2024/02/19）. https://arxiv.org/abs/2402.11960
28. Dong, Peijie, Li, Lujun, Zhong, Yuedong et al.. STBLLM: Breaking the 1-Bit Barrier with Structured Binary LLMs. arXiv:2408.01803（2024/08/03）. https://arxiv.org/abs/2408.01803
29. Georganas, Evangelos, Heinecke, Alexander, Dubey, Pradeep. Breaking the 1.58-bit Barrier for Ternary LLMs. arXiv:2609.16338（2026/09/14）. https://arxiv.org/abs/2609.16338
30. Huang, Hong, Wu, Decheng, Hu, Qiangqiang et al.. Sherry: Hardware-Efficient 1.25-Bit Ternary Quantization via Fine-grained Sparsification. arXiv:2601.07892（2026/01/12）. https://arxiv.org/abs/2601.07892
31. Guo, Yipin, George, Arun M, Fu, Jie et al.. QTEA: Ternary LLMs with Sparse Residual Salient Weight and By-Column Optimization. arXiv:2609.00224（2026/08/31）. https://arxiv.org/abs/2609.00224
32. P, Chethan Reddy G.. ExTernD: Expanded-Rank Ternary Decomposition Ternary LLM PTQ with Accuracy Approaching Any Quantization Level. arXiv:2607.13511（2026/07/15）. https://arxiv.org/abs/2607.13511
33. Wang, Guoan, Wang, Feiyu, Lv, Zongwei et al.. HESTIA: A Hessian-Guided Differentiable Quantization-Aware Training Framework for Extremely Low-Bit LLMs. arXiv:2601.20745（2026/01/28）. https://arxiv.org/abs/2601.20745
34. Xu, Binxing, Gu, Hao, Li, Lujun et al.. Bit-by-Bit: Progressive QAT Strategy with Outlier Channel Splitting for Stable Low-Bit LLMs. arXiv:2604.07888（2026/04/09）. https://arxiv.org/abs/2604.07888
35. Zhao, Kaiyan, Tabaru, Tsuguchika, Kobayashi, Kenichi et al.. Direct Quantized Training of Language Models with Stochastic Rounding. arXiv:2412.04787（2024/12/06）. https://arxiv.org/abs/2412.04787
36. Yi, Kai, Elgamal, Tarek, Surineni, Sruthikesh et al.. Few Bits, One Law: Toward W2A4KV2. arXiv:2610.09202（2026/10/06）. https://arxiv.org/abs/2610.09202
37. Zhao, Zhixiong, Xu, Zukang, Chen, Zhixuan et al.. TWLA: Achieving Ternary Weights and Low-Bit Activations for LLMs via Post-Training Quantization. arXiv:2606.13054（2026/06/11）. https://arxiv.org/abs/2606.13054
38. Zhang, Di, Wu, Xun, Huang, Shaohan et al.. Sparse-BitNet: 1.58-bit LLMs are Naturally Friendly to Semi-Structured Sparsity. arXiv:2603.05168（2026/03/05）. https://arxiv.org/abs/2603.05168
39. Wang, Hongyu, Ma, Shuming, Wang, Ruiping et al.. Q-Sparse: All Large Language Models can be Fully Sparsely-Activated. arXiv:2407.10969（2024/07/15）. https://arxiv.org/abs/2407.10969
40. Veldanda, Gautam. Baseline Shape Decides the Verdict: A Controlled Re-Examination of Ternary Language Models at 60K Parameters. arXiv:2609.29397（2026/09/24）. https://arxiv.org/abs/2609.29397
41. Zhou, Zikai, Zhang, Qizheng, Kumbong, Hermann et al.. LowRA: Accurate and Efficient LoRA Fine-Tuning of LLMs under 2 Bits. arXiv:2502.08141（2025/02/12）. https://arxiv.org/abs/2502.08141
42. Manolache, Alexandru-Dragos, Li, Yunqiang, van Gemert, Jan. Low-Rank Ternary Adaptation for Fine-Tuning Transformers. arXiv:2608.24469（2026/08/25）. https://arxiv.org/abs/2608.24469
43. Sifaou, Houssem, Katti, Prabodh, Rajendran, Bipin et al.. TerMeZO: Ternary Sparse Zeroth-Order Optimization for Fine-tuning BitNet Models at the Edge. arXiv:2609.33548（2026/09/27）. https://arxiv.org/abs/2609.33548
44. Jiang, Jichao, McGee, Cristian, Bergou, El Houcine et al.. TACO: Ternary Absolute-max Column-wise One-sparse Optimizer for LLM Fine-Tuning. arXiv:2610.02199（2026/10/01）. https://arxiv.org/abs/2610.02199
45. Ashkboos, Saleh, Mohtashami, Amirkeivan, Croci, Maximilian L. et al.. QuaRot: Outlier-Free 4-Bit Inference in Rotated LLMs. arXiv:2404.00456（2024/03/30）. https://arxiv.org/abs/2404.00456
46. Malik, Anirudh, Mehra, M Sparsh, Devan, Poojith. Post-Training Ternarization of Qwen3-4B Capability, Effective Bit Budget, Storage Compression, and Deployment. arXiv:2609.01962（2026/09/02）. https://arxiv.org/abs/2609.01962
47. Malik, Anirudh, Mehra, M Sparsh, Devan, Poojith. Scaling Post-Training Ternarisation to Qwen3-8B Capability Retention, Reproduction, Lossless Packing, and Packed Execution. arXiv:2609.09240（2026/09/08）. https://arxiv.org/abs/2609.09240
48. Yoon, Edward J.. ITQ3_S: High-Fidelity 3-bit LLM Inference via Interleaved Ternary Quantization with Rotation-Domain Smoothing. arXiv:2603.27914（2026/03/30）. https://arxiv.org/abs/2603.27914
49. Yan, Xianglong, Bao, ChengZhu, Li, Zhiteng et al.. D$^2$Quant: Accurate Low-bit Post-Training Weight Quantization for LLMs. arXiv:2602.02546（2026/01/30）. https://arxiv.org/abs/2602.02546
50. You, Youngcheon, Lee, Banseok, Choi, Minseop et al.. RaBiT: Residual-Aware Binarization Training for Accurate and Efficient LLMs. arXiv:2602.05367（2026/02/05）. https://arxiv.org/abs/2602.05367
51. Luo, Guanxiong, Zheng, Qianjun, Yu, Tianchi et al.. LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine. arXiv:2612.15928（2026/12/10）. https://arxiv.org/abs/2612.15928
52. Zhang, Keyao. How Many Bits Does Intelligence Need? A Three-Term First-Principles Law Connecting Bit-Plane Arithmetic, Fisher Water-Filling, and Decision Flips. arXiv:2612.40897（2026/12/24）. https://arxiv.org/abs/2612.40897
53. Boža, Vladimír, Macko, Vladimír. Addition is almost all you need: Compressing large language models with double binary factorization. arXiv:2505.11076（2025/05/16）. https://arxiv.org/abs/2505.11076
54. Li, Yuhang, Panda, Priyadarshini. TesseraQ: Ultra Low-Bit LLM Post-Training Quantization with Block Reconstruction. arXiv:2410.19103（2024/10/24）. https://arxiv.org/abs/2410.19103
55. Xu, Yuzhuang, Ji, Shiyu, Zhu, Qingfu et al.. CRVQ: Channel-Relaxed Vector Quantization for Extreme Compression of LLMs. arXiv:2412.09282（2024/12/12）. https://arxiv.org/abs/2412.09282
56. Liao, Baohao, Herold, Christian, Hashemi, Seyyed Hadi et al.. ClusComp: A Simple Paradigm for Model Compression and Efficient Finetuning. arXiv:2503.13089（2025/03/17）. https://arxiv.org/abs/2503.13089
57. Gao, Xuetian. CubicQuant: Parametric Non-Uniform Codebooks for High-Throughput LLM Inference with 1-8-Bit Weights. arXiv:2608.06763（2026/08/07）. https://arxiv.org/abs/2608.06763
58. Que, Xiaofan, Elkayam, Nir, Pyakurel, Spandan et al.. XOR-Trellis: Ultra-Low-Complexity Dequantization and Curvature-Aware Hadamard-Free LLM Quantization. arXiv:2610.00432（2026/09/30）. https://arxiv.org/abs/2610.00432
59. Balın, Muhammed Fatih. Computed Permutation Trellis Coding: Near-Optimal Quantization from Two Multiplications and a 64-Byte Table. arXiv:2611.22019（2026/11/17）. https://arxiv.org/abs/2611.22019
60. Huang, Kuang-Ting, Chang, Tian-Sheuan. TQIR: Trellis Quantization with Integer Reconstruction for Bandwidth-Efficient Edge LLM Acceleration. arXiv:2611.15231（2026/11/11）. https://arxiv.org/abs/2611.15231
61. Zheng, Xingyu, Li, Yuye, Chu, Haoran et al.. An Empirical Study of Qwen3 Quantization. arXiv:2505.02214（2025/05/04）. https://arxiv.org/abs/2505.02214
62. Gautam, Arpit Singh, Jha, Saurabh. RAMP: Reinforcement Adaptive Mixed Precision Quantization for Efficient On Device LLM Inference. arXiv:2603.17891（2026/03/18）. https://arxiv.org/abs/2603.17891
63. Li, Xinlin, Chou, Timothy, Fromm, Josh et al.. ScaleBITS: Scalable Bitwidth Search for Hardware-Aligned Mixed-Precision LLMs. arXiv:2602.17698（2026/02/06）. https://arxiv.org/abs/2602.17698
64. Wei, Jianyu, Cao, Shijie, Cao, Ting et al.. T-MAC: CPU Renaissance via Table Lookup for Low-Bit LLM Deployment on Edge. arXiv:2407.00088（2024/06/25）. https://arxiv.org/abs/2407.00088
65. Rouhani, Bita Darvish, Zhao, Ritchie, More, Ankit et al.. Microscaling Data Formats for Deep Learning. arXiv:2310.10537（2023/10/16）. https://arxiv.org/abs/2310.10537
66. Lo, Yun-Chen, Wei, Gu-Yeon, Brooks, David. Nanoscaling Floating-Point (NxFP): NanoMantissa, Adaptive Microexponents, and Code Recycling for Direct-Cast Compression of Large Language Models. arXiv:2412.19821（2024/12/15）. https://arxiv.org/abs/2412.19821
67. Li, Hanglin, Tian, Shuchang, Lin, Chen et al.. FAAR: Format-Aware Adaptive Rounding for NVFP4. arXiv:2603.22370（2026/03/23）. https://arxiv.org/abs/2603.22370
68. Zhang, Zhiyuan, Li, Yanzhao, Dong, Hui et al.. HiCal: Offline Calibration for Hierarchical Scale Encoding in Accurate HiF4 Quantization. arXiv:2611.32624（2026/11/24）. https://arxiv.org/abs/2611.32624
69. Kolhe, Gaurav, Demirkiran, Cansu, Tyagi, Shubhi et al.. MXCode: Vector Quantization for MX-Native Inference at Scale. arXiv:2611.00403（2026/10/30）. https://arxiv.org/abs/2611.00403
70. Tran, Bao Q., Do, Cuong D.. RegLUT: Register-Blocked Lookup for Batched Ternary LLM Inference on Edge CPUs. arXiv:2612.08817（2026/12/05）. https://arxiv.org/abs/2612.08817
71. Zuo, Fei, Xi, Xiaoyan, Zeng, Quanyi et al.. FairyFuse: Multiplication-Free LLM Inference on CPUs via Fused Ternary Kernels. arXiv:2604.20913（2026/04/22）. https://arxiv.org/abs/2604.20913
72. Dade, Nii Osae Osae, Morri, Tony, Rahat, Moinul Hossain et al.. Litespark Inference For CPUs: Ultra-Fast SIMD Framework for Ternary (1.58-bit) Language Models. arXiv:2605.06485（2026/05/07）. https://arxiv.org/abs/2605.06485
73. Zheng, Hangyu, Shu, Zhihao, Zhu, Kunxiong et al.. BitLLM: Efficient Low-Bit, Conversion-Hiding LLM Decoding on Mobile GPUs. arXiv:2611.00547（2026/10/31）. https://arxiv.org/abs/2611.00547
74. Kim, Vinnam, Seo, Seong Hoon, Kim, Junhan et al.. MixFold: Sub-4-Bit Mixed-Precision LLM Inference via Output-Channel Grouping on Mobile NPUs. arXiv:2611.26976（2026/11/20）. https://arxiv.org/abs/2611.26976
75. Pang, Wesley, Jun, Gregory Hyegang, Liu, Feiyang et al.. TileFuse: A Fused Mixed-Precision Kernel Library for Efficient Quantized LLM Inference on AMD NPUs. arXiv:2606.11357（2026/06/09）. https://arxiv.org/abs/2606.11357
76. Li, Runguo, Lu, Dezhen. Weight Placement Is Not Enough: Synchronization in Multi-Node CPU Decoding of Ternary LLMs. arXiv:2610.28620（2026/10/20）. https://arxiv.org/abs/2610.28620
77. Chen, Fang, Chen, Xuming, Kuppannagari, Sanmukh et al.. BitPrefill: W1.58A4 Tensor-Core Acceleration for Compute-Bound LLM Prefill. arXiv:2611.26657（2026/11/18）. https://arxiv.org/abs/2611.26657
78. Waschkowski, Fabian, Rathnayaka, Prabod, Wesemann, Lukas. BaseRT: Advancing Best-in-Class LLM Inference with Apple M5 Neural Accelerators. arXiv:2607.19438（2026/07/21）. https://arxiv.org/abs/2607.19438
79. A, Shahir M. How Weight Encoding Affects Language Model Placement and Performance on the Apple Neural Engine. arXiv:2608.22110（2026/08/22）. https://arxiv.org/abs/2608.22110
80. Zhang, Jinhao, Zhang, Yunquan, yan, Zicheng et al.. HeRo-Q: A General Framework for Stable Low Bit Quantization via Hessian Conditioning. arXiv:2601.21626（2026/01/29）. https://arxiv.org/abs/2601.21626
81. Liu, Zechun, Zhao, Changsheng, Fedorov, Igor et al.. SpinQuant: LLM quantization with learned rotations. arXiv:2405.16406（2024/05/26）. https://arxiv.org/abs/2405.16406
82. Bouzouad, Meriem, Chang, Yuan-Hao, Boukhobza, Jalil. APreQEL: Adaptive Mixed Precision Quantization For Edge LLMs. arXiv:2603.23575（2026/03/24）. https://arxiv.org/abs/2603.23575
83. Franco, Giuseppe, Colbert, Ian, Monteagudo-Lago, Pablo et al.. dMX: Differentiable Mixed-Precision Assignment for Low-Precision Floating-Point Formats. arXiv:2606.04115（2026/06/02）. https://arxiv.org/abs/2606.04115
84. Luo, Junyi, Jiang, Xinting, Wen, Tai-Hao et al.. AdaMX: Adaptive Heterogeneity-Aware Microscaling for Efficient Low-Bit LLM Inference. arXiv:2608.03867（2026/08/04）. https://arxiv.org/abs/2608.03867
85. Yetim, Yavuz, Su, Bor-Yiing, Wang, Zhe et al.. Advancing Quantization for R&R Models with Microscaling Formats. arXiv:2611.17501（2026/11/12）. https://arxiv.org/abs/2611.17501
86. Wang, Ruizhe, Gong, Yeyun, Liu, Xiao et al.. Optimizing Large Language Model Training Using FP4 Quantization. arXiv:2501.17116（2025/01/28）. https://arxiv.org/abs/2501.17116
87. Zhou, Jiecheng, Tang, Ding, Fu, Rong et al.. Towards Efficient Pre-training: Exploring FP4 Precision in Large Language Models. arXiv:2502.11458（2025/02/17）. https://arxiv.org/abs/2502.11458
88. Aledo, David, Martinez-Arribas, Sergio, Prieto, Pablo et al.. Exploring Hardware Support for Ternary LLMs in CPUs. arXiv:2612.25365（2026/12/15）. https://arxiv.org/abs/2612.25365
89. Yin, Chenyang, Bai, Zhenyu, Venkatram, Pranav et al.. TerEffic: Highly Efficient Ternary LLM Inference on FPGA. arXiv:2502.16473（2025/02/23）. https://arxiv.org/abs/2502.16473
90. Qiao, Ye, Chen, Zhiheng, Zhang, Yifan et al.. TeLLMe: An Energy-Efficient Ternary LLM Accelerator for Prefilling and Decoding on Edge FPGAs. arXiv:2504.16266（2025/04/22）. https://arxiv.org/abs/2504.16266
91. Lin, Zi-Wei, Chang, Tian-Sheuan. VitaLLM: A Versatile, Ultra-Compact Ternary LLM Accelerator with Dependency-Aware Scheduling. arXiv:2604.27396（2026/04/30）. https://arxiv.org/abs/2604.27396
92. Guan, Hongyi, Zhang, Yijia, Wang, Wenqiang et al.. TOM: A Ternary Read-only Memory Accelerator for LLM-powered Edge Intelligence. arXiv:2602.20662（2026/02/24）. https://arxiv.org/abs/2602.20662
93. Kalyanasundaram, Karthikeyan B., Maksymov, Ivan S., Leong, Philip H. W.. PENSA: A Spatial Accelerator for BitNet b1.58 Inference on an HBM-equipped AMD Alveo FPGA. arXiv:2611.10648（2026/11/07）. https://arxiv.org/abs/2611.10648
94. Zhou, Yanzhen, Han, Zhengyu, Liu, Qunyou et al.. SPARTA: A Sparse Ternary LLM Accelerator with Adaptive Attention and Unified Datapath for Long-Context Edge Inference. arXiv:2610.34824（2026/10/26）. https://arxiv.org/abs/2610.34824
95. Zhou, Zhihao, Lyu, Shengzhe, Luo, Haocong et al.. BitAcc: An End-to-End High-Performance Processing-Near-Memory BitNet Decoding Accelerator. arXiv:2612.09494（2026/12/06）. https://arxiv.org/abs/2612.09494
96. Tian, Runyang, Chen, Yanru, Xu, Weihong et al.. PALUTE: Processing-In-Memory Acceleration via Lookup Table for Edge LLM Inference. arXiv:2606.08891（2026/06/08）. https://arxiv.org/abs/2606.08891
97. Pai, Mohnish. Ankhdjet: An Open-Source Compiler for Mask-Programmed Ternary Compute-in-ROM on an Open PDK. arXiv:2608.26206（2026/08/26）. https://arxiv.org/abs/2608.26206
98. Rout, Sangram. BitVLA on an Edge FPGA: Ternary Vision-Language-Action Inference End to End. arXiv:2612.23092（2026/12/14）. https://arxiv.org/abs/2612.23092
99. Faria, Antonio, Morais, Pedro G., Murray, Patrick et al.. Can LLMs Survive Analog In-Memory Computing Without Retraining?. arXiv:2612.13774（2026/12/04）. https://arxiv.org/abs/2612.13774
100. Sanyal, Arnab, Datta, Gourav, Chinchali, Sandeep P.. LazyWeights: Decode-on-Demand Edge LLMs. arXiv:2611.17108（2026/11/12）. https://arxiv.org/abs/2611.17108
101. Cheong, Minsoo, Son, Donghyun, Yoo, Sungjoo. Tailoring the Quantization Space for 1-Bit KV Cache Compression. arXiv:2610.03027（2026/10/02）. https://arxiv.org/abs/2610.03027
102. Kim, Soosung, Park, Minjae, Chung, Eui-Young et al.. GSRQ: Gain-Shape Residual Quantization for Sub-1-bit KV Cache. arXiv:2607.01065（2026/07/01）. https://arxiv.org/abs/2607.01065
103. Kadvani, Smit, Faujdar, Kriti, Tallam, Spurthi. Twice as Fast, Until It Isn&#39;t: Quantized Serving of Mid-Size Open LLMs. arXiv:2611.04380（2026/11/03）. https://arxiv.org/abs/2611.04380
104. Han, Jiyun, Cho, Seongjoon, Choi, Seungkyu. MeltKV: Memory-Aligned KV Cache Compression via Variable-Bit Packed Vector Quantization for Long-Context LLMs. arXiv:2611.18652（2026/10/16）. https://arxiv.org/abs/2611.18652
105. Cheong, Minsoo, Yoo, Sungjoo. LoopVQ: Sub 1-bit KV Cache Quantization for Looped Transformers. arXiv:2611.05304（2026/11/03）. https://arxiv.org/abs/2611.05304
106. Bi, Zhen, Chen, Xueshu, Sun, Luoyang et al.. From Throughput to Deployment Decisions: Roofline-Based Diagnosis for On-Device LLM Inference. arXiv:2602.11506（2026/02/12）. https://arxiv.org/abs/2602.11506
107. Liu, Zirui, Yuan, Jiayi, Jin, Hongye et al.. KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache. arXiv:2402.02750（2024/02/05）. https://arxiv.org/abs/2402.02750
108. Hooper, Coleman, Kim, Sehoon, Mohammadzadeh, Hiva et al.. KVQuant: Towards 10 Million Context Length LLM Inference with KV Cache Quantization. arXiv:2401.18079（2024/01/31）. https://arxiv.org/abs/2401.18079
109. Boroujeni, Sayed Pedram Haeri, Mehrabi, Niloufar, Woods, Patrick et al.. Don&#39;t Waste Bits! Adaptive KV-Cache Quantization for Lightweight On-Device LLMs. arXiv:2604.04722（2026/04/06）. https://arxiv.org/abs/2604.04722
110. Singh, Saurabh Kumar, Dadwhal, Yogeshwar Singh, Vedak, Malhar. Saying, Not Knowing: Aggressively GGUF-Quantized Small Language Models Still Write Rare Words They Can No Longer Define. arXiv:2610.04403（2026/10/03）. https://arxiv.org/abs/2610.04403
111. Sahai, Avichal, Raj, Nishant, Srivastava, Animesh. Lost in the bf16 Cast: Exporting Ternary Language Models Can Revert Most Low-Learning-Rate Code Changes. arXiv:2610.07853（2026/10/06）. https://arxiv.org/abs/2610.07853
112. Paudel, Prashanna Mani, Sheshappanavar, Shivanand Venkanna. Linger and Lose: Knowledge Collapse in Low-Bit Language Models. arXiv:2609.32902（2026/09/26）. https://arxiv.org/abs/2609.32902
113. Bathula, Sai Kiran. Embeddings Are Overpriced? A Frozen 16 MB Vocabulary for Small and Ternary Language Models. arXiv:2610.22428（2026/10/15）. https://arxiv.org/abs/2610.22428
114. Zhou, Tianle, Zhang, Yang, Wu, Tianyu et al.. Downshift: Dynamic KV Cache Quantization to Avoid Preemption in LLM Serving. arXiv:2612.18060（2026/12/11）. https://arxiv.org/abs/2612.18060
115. Duan, Ziang, Wu, Jiajun, Chen, Zetian et al.. Unified Lookup-Table Inference with Signed-Digit K/V Caches for Ternary LLMs. arXiv:2608.03229（2026/08/04）. https://arxiv.org/abs/2608.03229
116. Zhang, Ning, Wang, Shihao, Zhang, Jinrui et al.. BitMTP: When Multi-Token Prediction Meets Low-Bit Large Language Models. arXiv:2610.28500（2026/10/20）. https://arxiv.org/abs/2610.28500
117. Jiang, Haoyun, He, Junqi, Hong, Feng et al.. TriSpec: Ternary Speculative Decoding via Lightweight Proxy Verification. arXiv:2601.23180（2026/01/30）. https://arxiv.org/abs/2601.23180
118. Chen, Junyi. LoopSlice-CIM: Cross-Loop Incremental Compute-in-Memory for Looped LLMs. arXiv:2612.38614（2026/12/23）. https://arxiv.org/abs/2612.38614
119. Geens, Robin, Heldens, Joran, Dumoulin, Joren et al.. Hardware Generation and Exploration of Lookup Table-Based Accelerators for 1.58-bit LLM Inference. arXiv:2604.25183（2026/04/28）. https://arxiv.org/abs/2604.25183
120. Chen, Yanlong, Chamadol, Thongthornpatch, Guo, Yichen et al.. Quantizing in the Loop: Drift-Aware Ultra-Low-Bit Vision-Language-Action Models. arXiv:2611.30178（2026/11/23）. https://arxiv.org/abs/2611.30178
121. Akbari, Arash, Akbari, Arman, Eskandar, Masih et al.. ActQuant: Sub-4-bit Action-Guided Backbone Weight-Only Quantization for Vision-Language-Action Models. arXiv:2605.24011（2026/05/19）. https://arxiv.org/abs/2605.24011
122. Williams, Justin, Gupta, Kishor Datta, George, Roy et al.. LiteVLA-Edge: Quantized On-Device Multimodal Control for Embedded Robotics. arXiv:2603.03380（2026/03/03）. https://arxiv.org/abs/2603.03380
123. Elmir, Youssef, Boubchir, Larbi. BitECG: Ultra-Compact 1.58-bit Ternary Neural Networks for Real-Time Edge ECG Biometrics. arXiv:2612.06337（2026/11/07）. https://arxiv.org/abs/2612.06337
124. Yeo, Jinsu, Lee, Banseok, Kim, Youngmin. Pushing the Limits of Compression: Sub-1-Bit Conformer via Variable-Rank Binary Decomposition. arXiv:2612.28813（2026/12/17）. https://arxiv.org/abs/2612.28813
125. Li, Zhen, Huang, Xin, Wang, Liang et al.. BitNet Text Embeddings. arXiv:2606.25674（2026/06/24）. https://arxiv.org/abs/2606.25674
126. Shkolnikov, Yakov Pyotr. Agent Memory Below the Prompt: Persistent Q4 KV Cache for Multi-Agent LLM Inference on Edge Devices. arXiv:2603.04428（2026/02/17）. https://arxiv.org/abs/2603.04428
127. Sajid, Md. Ashiq Ul Islam, Mahmood, Mohammad Sakib, Hasan, Md. Tareq et al.. BitRL: Reinforcement Learning with 1-bit Quantized Language Models for Resource-Constrained Edge Deployment. arXiv:2604.24273（2026/04/27）. https://arxiv.org/abs/2604.24273
128. Majumdar, Arunabh. Not All Linguistic Capabilities Degrade Equally Under Quantization. arXiv:2612.17349（2026/08/29）. https://arxiv.org/abs/2612.17349
129. Malik, Anirudh, Mehra, M Sparsh, Devan, Poojith. Capability-Stratified Degradation in Ternary Language Models. arXiv:2608.28809（2026/08/28）. https://arxiv.org/abs/2608.28809
130. Choi, Minjae, Kim, Seung-gyeom, Yun, Sukmin et al.. RTAQ: Reasoning Termination Aware Quantization for Mixture of Experts Architecture. arXiv:2611.37751（2026/11/27）. https://arxiv.org/abs/2611.37751
131. Wang, Shigeng, Li, Chao, Kang, Yangyuxuan et al.. Attend to Your Own Thoughts: Breaking the Barrier for Post-Training Quantization of Reasoning LLMs through the Lens of 1.58-Bit Quantization. arXiv:2608.01078（2026/08/02）. https://arxiv.org/abs/2608.01078
132. Ardakani, Mahsa, Malekar, Jinendra, Zand, Ramtin. LLMPi: Optimizing LLMs for High-Throughput on Raspberry Pi. arXiv:2504.02118（2025/04/02）. https://arxiv.org/abs/2504.02118



### 13.2 网页与一手模型卡（【W1】–【W12】）

1. **【W1】** Avery Yen, *Frontier AI performance arrives in laptop-sized open models approximately 11 months later*, Epoch AI Data Insight, 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap （本地快照 `sources/epoch_gap.txt`；HN 讨论 item 51062875）
2. **【W2】** Fermion Research, *Neutrino-2: Frontier 26B Reasoning in 4.8 GB*, 2026-12-23. https://www.fermionresearch.com/research/neutrino-2/ （本地快照 `sources/neutrino2.txt`；HN 讨论 item 51033885，758 分）；模型仓 huggingface.co/FermionResearch/Neutrino-2（HF API 核实 2027-01-01，下载量 2.1 万+）
3. **【W3】** Fermion Research 官网新闻室（Neutrino-1 2026-07-27、Phonon 系列、modded-nanogpt 纪录等）. https://www.fermionresearch.com/ （本地快照 `sources/home.txt`）
4. **【W4】** Syzygy Research, *Majorana 1* 模型卡（Inkling-2-Mini 26.07B 文本权重 18.89 GB → 5.59 GB @1.716 bpw / 4.89 GB @1.5 bpw，Apache-2.0，含 14 项基准保留率表）. https://huggingface.co/SyzygyResearch/Majorana-1 （经 hf-mirror API/README 核实 2027-01-01，lastModified 2026-12-16）
5. **【W5】** Prism ML, *Ternary Bonsai 2.5 27B — GGUF* 模型卡与白皮书（Qwen3.8-27B，ternary g128 blockwise Hadamard，1.76 bpw，5.93 GB，Apache-2.0）. https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF ；白皮书 https://github.com/PrismML-Eng/Bonsai-demo
6. **【W6】** shinmegamiboson, *LookAtMyQuant* 模型族（Qwen4-35B-A3B、Inkling-2-Mini 等多档 GGUF/MLX 量化，HF 下载量经 API 核实）. https://huggingface.co/shinmegamiboson
7. **【W7】** TII Falcon-E 系列模型卡（Falcon-E-1B/3B Base/Instruct/GGUF，bitnet.cpp 兼容原生 1.58-bit）. https://huggingface.co/tiiuae
8. **【W8】** 腾讯 Hy-MT 离线翻译模型 GGUF 仓（Hy-MT2-1.8B-GGUF，HF 下载量 42 万+）与 Hy-MT3 系列. https://huggingface.co/tencent
9. **【W9】** Unsloth, *Dynamic GGUFs* 官方文档与模型族（逐层动态 1-bit/混合精度，DeepSeek/GLM/Qwen 系列）. https://unsloth.ai/blog/dynamic-v2
10. **【W10】** Prism ML 官网 Bonsai 27B 发布公告（27B 级模型手机运行，1-bit 版约 3.9 GB）. https://prismml.com/news/bonsai-27b
11. **【W11】** Microsoft, *BitNet* 官方仓（bitnet.cpp 推理栈、b1.58 2B4T 权重与 TL/I2_S 内核）. https://github.com/microsoft/BitNet ；模型卡 https://huggingface.co/microsoft/bitnet-b1.58-2B-4T
12. **【W12】** Hacker News 双帖读者讨论（Neutrino-2 758 分 52 评、Epoch 差距报告 1171 分）：https://news.ycombinator.com/item?id=51033885 、item 51062875（本地快照 `sources/hn_51033885.txt`、`hn_51062875.txt`）；danslo/neutrino2-vulkan 社区移植见该讨论串。

> **二手信源说明**：中文社区长文《手机跑 27B 大模型？1-bit 量化落地指南与模型选型 2026》（peihuachen.github.io，2026-07-18）仅作为线索来源，其引用的 arXiv 编号（OneBit 2402.11295、SDQ-LLM 2510.03275）已逐一回 arXiv 核实，其转述的 Hy-MT 仓名等以 Hugging Face 实际仓库为准，未直接采信其聚合数字。
