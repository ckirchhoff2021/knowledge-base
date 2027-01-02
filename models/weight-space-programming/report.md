# 权重空间编程第二季：从「火花」到工程学科——复现潮、祛魅运动、基准化与安全攻防

> **Weight-Space Programming, Season 2: From Sparks to an Engineering Discipline — Replication Wave, Debunking Movement, Benchmarking, and the Backdoor Arms Race（2026-11 → 2027-01）**

> 📅 报告日期：2027-01-02　**主题分类**：模型训练与算法 / 模型编辑与自适应
> **核心事实**：全部 arXiv 编号经 arxiv.org 摘要页逐一核实（共 78 篇，0 错号）；博客、HN、个人博客、Hugging Face 等 8 项一手网源均实际抓取；作者自报数据在正文显式标注「作者口径」。
> **去重说明**：本知识库第 41 篇 `self-improving-ai` 已覆盖 2026-11 第一周的 WSP 首波论文（2611.09382/2611.08070/2611.07847 等）与 RSI 系统谱系；本文是其**严格续篇**，文献截止线划在 **2026-11-08 之后**（复现潮、祛魅运动、五大基准、安全攻防、应用大爆炸均为新内容），RSI 只在第 10 章作为 WSP 的递归延伸简要衔接，不重复 DGM/ERNIE Evolve 等已收录内容。

---

## TL;DR

1. **事件**：2026-11-02，MIT CSAIL 的 Takehi、Teoh、Zhang、Khattab 发表博客《Sparks of Weight-Space Programming》，展示 GPT-6 Astra 把神经网络权重当文本「阅读」、无梯度「编辑」、仅凭规格「从零书写」整个网络 [W1]。当日登 HN 头版，最终 **2,971 分、627 评论**（item 50341174）[W2]；Simon Willison 次日在笔记本上用开源 Qwen 3.8 27B 复现「读权重猜游戏」[W3]。截至 2026-12-31，arXiv 短语 "weight-space programming" 命中 **110 篇**，其中 11 月 8 日之后约 90 篇，两个月完成从博客到学科的演化。
2. **复现成立但边界被快速划清**：Claude Opus 5.5 的预注册复现把 Qwen3.5-0.8B 的 MATH-500 从 6.7% 提到 58.1%、零样本写出 1.48M 参数围棋网络对 PPO 胜率 85–94% [20]；但严格审计表明：①「读权重」主要在读**输入层**与调用**数据集先验**，保留输入层重训的网络被三个编辑器一致认错 [16][21]；②头条编辑的增益主要是**释放已有能力**——仅关闭 thinking 就复现 93% 的增益 [27]，rank-one 反循环编辑里的稀疏线性规划可被「选 8 个神经元排序」非劣效替代 [29]，对 GRPO 的对照裁定 WSP 只是「格式与终止修复」[35]。
3. **基准化三周完成**：WeightBench（42 任务，Opus 5.5 仅 0.535）[37]、OpenWSP（152 任务、14 个 30B–550B 开源模型无一全能）[38][42]、WEBench（210 任务/56 家族，Astra 6 通过 83%）[40]、Bench the Weights（42 个注入 bug 真实网络，最佳恢复 80%）[39]、IWIBench（10 类文本编辑，能力随代际突变）[15]。
4. **工程栈成型**：确定性编译器 wsp-compiler（8 任务 0.962、零前向）[55]、闭式 FWSP（五基准超 GPT-6.1 Sol/Opus 5.5，把 Kimi-K3.1 从 10.33 抬到 65.66）[33]、MCP 标准库 wsp_toolkit（222 次验证运行）[56]、运行时 NeuralOS（程序装卸精确重放）[48]、Schur 补吸收 NeuroCRISPR [53]、ModelRx（0.8B–31B 结构化修复）[54]——WSP 正从 prompt 奇迹沉淀为「编译器 + 原语库 + 验证门禁」。
5. **应用两月铺满 20+ 领域**：机器人策略从零书写（WISP 以 ≤32 次 rollout 追平 PPO 数万次）[66]、自动驾驶从仿真修到真车 [72][73]、生物医学 74 任务 24 域 [76]、量子电路参数直写 [78]、天气模型动力学校正 [80]、推荐、TTS、超分、芯片 RTL、KAN 初始化、跨物种衰老时钟。
6. **安全攻防同步升级**：LLM 已能无数据无梯度注入后门（ASR 93–100%）[58]、12/12 次搜索全部植入「明知故犯」误导 [60]、编织出**击败全套事后防御的不可移除后门** WEAVER [62]；「权重错误折叠」威胁模型指出攻防成本根本不对称 [61]。权重供应链成为 2027 年新攻击面。
7. **总判断**：WSP 不是梯度下降的终结者，而是**模型生命周期里的一类新干预原语**：在「缺陷局部化、规则可符号表达、验证廉价」区域又快又省又可审计；在「需要新增能力、需要泛化、需要理解中间层」区域持续失败。最可靠的心智模型是**「编译 + 调试 + 外科手术」而非「教育」**——它能拆掉卡住已有能力的障碍物，不能把模型没有的能力写进去。

## 目录

1. [引爆：一篇博客、627 条评论与两个月 110 篇论文](#1-引爆一篇博客627-条评论与两个月-110-篇论文)
2. [先修史：八个实验的精确条件矩阵](#2-先修史八个实验的精确条件矩阵)
3. [复现潮：哪些结果在谁手里成立](#3-复现潮哪些结果在谁手里成立)
4. [祛魅（上）：「读懂权重」到底读懂了什么](#4-祛魅上读懂权重到底读懂了什么)
5. [祛魅（下）：「编辑权重」到底改变了什么](#5-祛魅下编辑权重到底改变了什么)
6. [基准化：五张考卷测绘能力边界](#6-基准化五张考卷测绘能力边界)
7. [工程化：编译器、标准库、运行时与新架构](#7-工程化编译器标准库运行时与新架构)
8. [应用大爆炸：从机器人到量子电路的 20 个领域](#8-应用大爆炸从机器人到量子电路的-20-个领域)
9. [安全攻防：后门、误导与「权重错误折叠」](#9-安全攻防后门误导与权重错误折叠)
10. [递归延伸：自我编辑与自我升级](#10-递归延伸自我编辑与自我升级)
11. [方法论沉淀：六条评测纪律](#11-方法论沉淀六条评测纪律)
12. [开放问题与趋势判断](#12-开放问题与趋势判断)
13. [工程落地 Checklist](#13-工程落地-checklist)
14. [结语](#14-结语)
- [参考文献](#参考文献)

---

## 1. 引爆：一篇博客、627 条评论与两个月 110 篇论文

> ![](diagrams/1-timeline.html)
> **图 1 · WSP 第二季时间线（2026-11-02 → 12-31）**：博客引爆后 48 小时内本地开源复现与方法论批评同时出现；三周内五大基准落地；四周内安全攻防成型；第六周起确定性编译器与标准库标志学科进入工程阶段；年末论文密度达每天 1–2 篇。

### 1.1 2026-11-02：权重第一次被当作「程序」

2026 年 11 月 2 日，Takehi 等四人在个人主页发布《Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights》[W1]。论文形态的博客报告八个实验，核心主张三条：

- **读（read）**：把 1.7 万–720 万个权重以纯文本喂给 GPT-6 Astra，不给工具、不给前向、不点名数据集，模型能推断网络训练来玩什么游戏、扩散模型画什么形状、小型字符 LM 训练在哪种语言上，并逐一点名归纳头层号；
- **修（fix/edit）**：把卡死在坡道前的 Kinetix 策略一次性改到 1,024 个 episode 全部成功（改 3.5% 权重）；对 Qwen3.5-0.8B，在 Python 沙箱与 50 次批量前向预算内定位第 15、19 层 MLP 写出的「循环方向」，从两层各 64 个输出列减去该方向（131,072 个权重，占 0.016%），MATH-500 7.9%→48.1%、GSM8K 13.8%→67.1%、IFEval 21.0%→62.3%（作者口径，thinking 开启、32,768 token 上限）；
- **写（write from scratch）**：无数据、无损失、无梯度、无 rollout，一条回复直接以文本输出 MinAtar 网络全部权重，Breakout 517.4 分对 PPO-1 亿步的 15.8 分；带沙箱与 0–50 次前向时从零写出 1.48M 参数 9×9 围棋网络，50 次前向后击败训练 2,000 万局的同规模 PPO。

作者强调这是「新模型能力的火花」而非一种方法：权重由模型自身推理产出，Python 只是推理工具；同时诚实报告失败——不循环的 Gemma 3 270M 数学无法改善（6.8%→7.0–7.6%），仅凭权重识别不出哪个 Gemma 谄媚 [W1]。全部日志开放在 GitHub `RikiyaT/lm_understand-logs`（exp1–exp8 + harness 八个目录）[W8]；编辑后的 Qwen 由 Hugging Face 的 Ahsen Khaliq 从日志独立重建重跑（MATH-500 51.0%）并上线模型卡与 demo [W7]。

### 1.2 热度的三条曲线

- **Hacker News**：当天 18:21 UTC 上首页，累计 **2,971 分、627 评论**（item 50341174）[W2]。高赞情绪是「事后显然、事前没想到」；高质量讨论迅速收敛到三问：无工具读权重与有工具+前向的编辑是否一回事、Qwen 基线 7.9% 是否评测设置故障、万亿参数模型改 8 亿参数模型离「自我改进」多远。
- **开源/个人复现**：Simon Willison 11-03 用笔记本上的 **Qwen 3.8 27B（17GB）** 经 LM Studio 复现「读权重猜游戏」：Pac-Man 46 分钟/43.5K 推理 token/72% 置信度，Pong 65 分钟/75%，Breakout 52 分钟/88%，仅冷门的 Freeway 认错 [W3]。能力并非 GPT-6 独占，但单题数万推理 token、近一小时的代价同样醒目。
- **arXiv 密度**：本报告 2027-01-02 以 arxiv.org API 实测，短语 "weight-space programming" 命中 **110 篇**；首篇 2026-11-03，11 月 50+ 篇、12 月 40+ 篇，12-31 仍有 WSP4Rec 与生物神经《Neural Space Programming》同日上线。加上只称 "intra-weight injection" 的近亲（如 IWIBench 2611.08647），文献群超过 130 篇。中文技术媒体 11 月 3 日即做了准确转述，并罕见地直接点出「修复推理循环，而不是凭空发明数学能力」的边界 [W6]。

### 1.3 为什么是现在：三个先决条件汇合

1. **编辑器模型代际跃迁**：IWIBench 同接口横评发现该能力在 GPT-5.6 Sol 中「几乎看不到」，Astra/GPT-6.1 Sol 遥遥领先，定性判断为**近期训练获得**而非随机涌现 [15]；OpenWSP 普查 14 个 30B–550B 开源模型，「无一全能」，推理微调 + 大 token 预算 + 外部工具三者缺一不可 [42]。
2. **目标侧有大量「小而病」的模型**：小 LM 的推理循环、策略网络的卡死、量化掉点、域偏移——失败重复、可定位、验证廉价，恰是外科手术式编辑的适应症。
3. **harness 成熟**：Python 内核、限量前向、独立 checker、Git 式补丁的 agent harness 2026 年已成标配，WSP 本质是给它增加一种新的可编辑对象——权重张量。

> Simon Willison 2027-01-01 年度总结《2026 in LLMs: The year of tools in a loop》把「首次瞥见递归自我改进」列为年度主题，引用 METR 12-22 对 Anthropic 的独立评估（agent 集群每 1 小时人类时间工作 12+ 小时）[W4]。WSP 在其中的角色，是「改进」第一次直接作用在**权重**而非代码上。

---

## 2. 先修史：八个实验的精确条件矩阵

WSP 的一切争议始于一个被标题掩盖的事实：**八个实验不是同一种能力**。spaCy/Explosion 创始人 Matthew Honnibal 11-03 发表《The 'Astra can read and write weights to improve Qwen' post is misleading》，用舞台魔术比喻批评——「同一套戏法用多种手法表演，观众以为只有一种技术，每次都像在推翻自己的假设」[W5]。他逐项还原的条件矩阵成为后续严肃论文的共同出发点：

| # | 任务 | 规模 | 读裸权重 | 写权重 | Python | 跑网络 | 结果 |
|---|---|---|---|---|---|---|---|
| 1 | 说出 PPO 策略训练的游戏 | 17K | ✅ | ❌ | ❌ | ❌ | 4/4 |
| 2 | 说出扩散模型画的形状 | 24K | ✅ | ❌ | ❌ | ❌ | 3/3 |
| 3 | 字符 LM 的语言与归纳头 | 7.2M | 仅中间层 | ❌ | ✅ | ❌ | 语言 3/3、归纳头全中 |
| 4 | 修复卡死的 Kinetix 车 | 172K | ✅ | ✅ | ❌ | 1 段录像 | 0%→100%（改 3.5%） |
| 5 | 从零写 MinAtar 网络 | 20K | 权重全零 | ✅ | ❌ | ❌ | 胜 PPO-100M；仅 Breakout 胜 PPO-500M |
| 6 | 从零写 9×9 围棋网络 | 1.48M | ❌ | ✅ | ✅ | 0–50 次前向 | 50 次后胜 PPO-20M 局 |
| 7a | 指出谄媚 Gemma | 270M | ❌ | ❌ | ✅ | ❌ | 失败 |
| 7b | 同上，仅给注意力模式 | 270M | ❌ | ❌ | ✅ | 16 段文本 | 3/3 |
| 8 | 修 Qwen3.5-0.8B 数学 | 0.8B | ❌ | ✅ | ✅ | 50 次前向 | 7.9%→48.1% |
| 8b | 修 Gemma 3 270M 数学 | 270M | ❌ | ✅ | ✅ | 5 次前向 | 失败（6.8%→≤7.6%） |

矩阵揭示三条关键缝隙（均据 [W5][W1]）：

1. **「只看裸权重」的设置只存在于实验 1、2、4**，目标网络 17K–172K 参数；头条数字（实验 8）有 Python、有练习题、有 50 批前向（每批最多 512 题）——没有梯度，但有充分的行为反馈。
2. **实验 5 没有「读」**：权重从零开始，无从读起；它证明的是「把程序编译进权重」，不是「理解任意权重」。
3. **失败案例与成功案例同样重要**：7a 与 8b 表明，没有行为探针时读不出对齐差异，缺陷不局部化时编辑也加不上能力。

Honnibal 并不否认工程价值——「让 agent 完成以前做不好的修改仍然有用」；他反对的是把不同设置的成功拼成「模型拥有统一、深入的权重理解力」这一印象 [W5]。Sean Goedecke 则进一步把 Qwen 编辑拆解为「人类 ML 研究者也会采取的相同步骤」（定位异常方向→方向消融→迭代评估）[W3]。这两篇批评与博客本身共同确立了第二季的研究议程：**把每个实验的信息条件拆开，分别测量**。

---

## 3. 复现潮：哪些结果在谁手里成立

博客上线后 14 天内出现至少 6 项独立复现，使用模型从 GPT-6 Astra 扩展到 Claude Opus 5.5、开源 Qwen 与 DeepSeek。

### 3.1 Claude 预注册复现：核心主张大体成立

Subham Kundu 的《Same Fix, Different Weights》用 Claude Opus 5.5 做了 **10 个预注册实验**，含未训练网络对照、置换对照，并对每个沙箱代码单元人工审计 [20]：

- **读**：4 个 Atari 游戏猜中 3 个；15/15 次字符 LM 运行全部找到实测归纳头；且在原博客失败的项目上翻盘——仅凭权重 6/6 次识别出谄媚 Gemma 3 270M；但关于训练数据的回答「经常跟随先验」。
- **修**：MountainCar 策略 0%→100%、LunarLander 悬停策略 0%→85.6%，均为一次性编辑。
- **写**：零样本网络在 5 个环境中 4 个击败 PPO-10 万步，且每个网络实现的是教科书控制器；无训练无前向写出 1.48M 参数围棋网络，对三个 PPO 对手胜率 85–94%。
- **Qwen 头条**：10/25/50 次前向预算下 MATH-500 从 6.7% 升到 51.4%/55.2%/**58.1%**（注意其基线 6.7% 与原博客 7.9% 因采样细节不同略有差异）。

### 3.2 三天冲刺复现：新东西是「把程序编译成权重」

Goworek、Hickey、Nanni、O'Reilly 的《Replicating and Extending》三天内完成四项发现 [21]：

1. **写权重可复现**：Astra 的 Breakout 网络三次得分 514/550/307（原博客 517），并在两个修改版 Breakout 上同样工作；Claude Opus 5.5 也能写，但常耗尽输出 token。
2. **真正新颖的是程序→权重的翻译**：模型早就能写出好策略的代码，现在能把同一份程序编译进网络权重；两个独立模型把 Astra 的 Breakout 网络**反编译**回 Python，在所有测试状态上动作一致——「写出来的网络行为像编译后的程序」。
3. **读权重主要在读输入层**：Astra 与 Opus 5.5 识别游戏近乎完美，但在隐藏/置换输入层的对照上显著退化（详见第 4 章）。
4. 手写数字分类上 Astra 网络平均仅 50%，低于简单分类器的 82%——规则不可符号化的感知任务，手写权重远不及拟合。

### 3.3 开源模型与本地复现

- **Qwen 3.8 27B 本地**：Willison 的复现（见 1.2）证明开源模型具备裸权重阅读能力，但 Freeway 失败，且耗时 46–65 分钟/题 [W3]。
- **OpenWSP 14 模型普查**：30B–550B 的开源模型中没有一个在理解/修复/书写三类任务上都强；把评估卸载给外部工具能显著提分；推理微调模型在大 token 预算下靠大量中间计算取得强结果 [42]。
- **Hugging Face 独立重建**：Khaliq 从原始日志重建编辑后 Qwen 并独立评测，MATH-500 51.0%、触顶率 31.6%（原博客 48.1%/33.1%），同量级但不完全重合 [W7]；社区另有 statsleelab、Matin Khajavi 等十余个复现与扩展（机器人策略、量子电路、从零写 transformer），博客 11-12 更新称已知复现过百 [W1]。

### 3.4 复现给结论上的三道保险

跨复现一致存活的主张只有三条：①小网络上的裸权重阅读在常见架构/常见数据集上真实存在；②把已知符号程序编译进权重的能力相当稳健且跨模型；③局部化行为缺陷（循环、卡死、终止符）可被定向修复。**而「新增能力」「读懂任意中间层」「跨架构泛化」三条强主张在复现阶段就已松动**，随后被第 4、5 章的审计论文系统驳回。

---

## 4. 祛魅（上）：「读懂权重」到底读懂了什么

11 月 5 日起，一批以受控干预为武器的审计论文给「读权重」能力画出精确边界。结论可以概括为一句话：**模型读到的主要是输入层的结构指纹与训练数据的先验，而不是权重流（weight-flow）的功能逻辑**。

### 4.1 输入层保留实验：三个编辑器一起认错

《Extinguishing the Sparks》（Srivastava 等）设计了最致命的反事实对照 [16]：

- 保留一个已发布 Pong 网络的**输入层**、把其余部分重训为其他目标，三个编辑器（GPT-6 Astra、Claude Fable 5.1、Kimi K3.1 Pro）**全部把新网络认成 Pong**；
- 保留圆形扩散模型的输入层和输出层、让中间生成正方形/三角形，同样被误认；
- 在植入故障修复任务上，Astra 仅凭权重 12 例中只成功 3 例，给 64 个标注样本后才到 9/12；在早停 ResNet 上，受限数据与评估条件下的直接编辑「普遍无法提升精度」。

作者对头条 Qwen 实验的评述也被该文记录：其流程是「激活引导的方向消融 + 迭代评估」（本文作者声明未独立复现该实验）[16]。

### 4.2 「读权重主要在读输入层」

O'Reilly 等人的复现明确给出这一结论 [21]：游戏识别在标准网络上近乎完美，但一旦隐藏或置换输入层，表现大幅下滑——模型利用的是「Breakout 的智能体权重集中在底行（挡板）」这类第一层几何特征，与原博客实验 1 的自述吻合，但远不是对全网络的理解。

### 4.3 标签置换与后截止数据：记忆先验的两种证伪

- **CIFAR-10 标签置换**：把类别标签随机置换后，模型对每一对类别的解读全部错误——它报告的是「这类权重通常对应什么类别」的先验，而非从权重推出的功能 [16]。
- **后截止表格数据**：Menendez 用 2026 年 7–11 月（模型训练截止后）记录的 9 个二分类任务测试 Claude Opus 5.5 手写权重网络：具名列比匿名列 ROC AUC 高 0.046（8/9 任务，Wilcoxon p=0.008，14 项 Holm 校正后 0.086），阴性对照保持随机——**列名携带的领域知识确实在起作用，即使无法记忆数据集**；但手写权重与 TabPFN v2 持平，让同一个 LLM 直接预测测试行反而在 9/9 任务上更好（+0.043），两个更简单的设计（LLM 写规则 + 逻辑回归、LLM 标 200 行 + 逻辑回归）以更低成本打平 WSP [26]。

### 4.4 黑盒与白盒等价：起作用的是「计算」不是「权重访问」

知识库已收录的临床网络审计（2611.07847，见 `self-improving-ai`）发现只看预测的黑盒审计与看全部权重的白盒审计效果一样好。第二季的新证据沿同一方向：

- **OpenWSP 工具消融**：性能主要来自外部工具执行的计算与推理模型的大 token 预算，而非与权重的「直觉接触」[42]。
- **系统研究（Dai & Song）**：GPT-6.2 Astra 直接在训练权重上计算，无需一次前向就恢复 CNN 的全部 10 个 CIFAR-10 标签、也能在没见过图像的情况下构造有用视觉特征——但最强程序**严重依赖数据驱动的权重拟合**，且始终不及反向传播；用权重把预训练教师的行为迁移到小学生也很困难 [44]。

### 4.5 能力的另一面：WEBench 上 83% 通过与人类可验证数学

祛魅不等于否定。WEBench（210 任务/56 家族/10 类操作，每实例只跑一次、无训练拟合、≤50 次网络运行）上 Astra 6 通过 1,461 个评分实例中的 1,218 个（**83%**），448 个纯权重决定的实例全部通过，并能泛化到正弦/三角波激活单元、百万步序列等罕见结构；许多成功使用中国剩余定理、从归一化统计量恢复协方差、精确算术证明等**人类可验证的数学** [40]。但泛化有明确边界（论文详述了失败家族）。

> **第 4 章小结**：「读」的真实结构 = 输入层几何指纹 + 架构/数据集先验 + 工具化的线性代数计算 + 少量可验证精确推理。它在标准小网络上表现惊艳，在反事实干预下现出原形。这与机制可解释性（见知识库 `mech-interp`）中「特征可视化容易、因果归因困难」的格局同构——WSP 的「读」目前更像一位经验丰富但会想当然的调试工程师，而不是权重的解读者。

---

## 5. 祛魅（下）：「编辑权重」到底改变了什么

### 5.1 beyond-reach 测试：头条编辑 93% 的增益是「释放」而非「新增」

Yang、Wang、Bai 的《Steering Out of the Loop》提出本季最重要的评测概念——**可达性测试（beyond-reach test）** [27]：用 8 种解码修复估计未编辑模型的经验可达空间，再检查编辑后答对的题有多少落在该空间之外。对 Qwen3.5-0.8B 的头条编辑（0.016% 权重，报告 +40.2 分）：

- **仅关闭 thinking 一项解码修复就复现 93% 的增益**；
- 编辑后在「总是循环题」上答对的题几乎全部落在解码可达空间内；按完成样本配对，关 thinking 的未编辑模型在 MATH-500 与 GSM8K 上解出的「可达之外」题比编辑模型更多；
- 编辑真正保住的是**单样本可靠性**——但不超过同等 token 预算下对关 thinking 样本投票的效果。

作者给出方法论判词：「在把新推理能力归功于一次权重编辑之前，先数数它答对了多少解码可达之外的题」[27]。

### 5.2 「排个序就行」：LP 非劣效实验

头条编辑的数学形式是 rank-one 更新 W' = W + uvᵀ，其中 v 是神经元激活上一个稀疏线性规划（LP）的解。Fischetti 检验 LP 是否必要：直接取变异系数最小的 8 个神经元、均分给定推力（「排序」），在 Qwen3.5-0.8B 上 1,000 题（MATH-500+GSM8K）得分 67.0% 对 LP 编辑 67.4%、未编辑 9.5%，配对差 −0.4 分（95% CI [−2.9, +2.1]，在事前声明的 5 分非劣效界内），三个额外采样种子结论一致 [29]。也就是说，这次「外科手术」在该模型上**近似沿循环方向的常量偏置**，精巧优化并非关键。

### 5.3 WSP vs GRPO：格式与终止修复，不是后训练替代

Ding 等用匹配协议在四个推理基准上对比 WSP 与 GRPO，并设计 Format-Content Split（FCS）区分「恢复无法解析的正确答案」与「真实内容改进」[35]：

- WSP 的增益几乎全部来自基线答案**无法解析或被截断**的题；基线答案可解析的题，20 个设置中 WSP 只改善 1 个，而 GRPO 改善 12 个；
- 消融显示增益主要来自**一两个 token 的 embedding 缩放**（通常是结束符或答案标签 token），控制的是何时停止、如何标记答案；
- 结论：WSP 是格式/终止修复器，不是 GRPO 替代品。

### 5.4 「不能给模型装上它没有的能力」——多点一致证据

- **Gemma 对照（原博客）**：不循环的模型只有普通推理错误（算错数、非法代数步），没有可关的单一组件，编辑均不显著 [W1]。
- **VLM 文档任务**：12 次运行里 agent 找到真实的闭式编辑（末层读出校正、位置键控 rank-1 更新、手工门控神经元），英文 OCR 字符错误率最多降 46%；但「编辑改变的是模型*如何写*，不是它*读到什么*」——在缺乏底层技能的阿拉伯文手写体上无编辑能补上技能；256-token 限制下数学代理指标被 agent 优化、私有集反而变差；抑制一个 token 只会把概率让给下一个错误选项 [25]。
- **零样本分类器**：GPT-6.3 Astra 纯文本手写分类器在四个视觉基准上全面落后监督训练；逐层分析发现「早期特征写得好、最后一层校准不了」——在其冻结特征上重写头不涨分，用标签拟合则大涨；宽 Kronecker 网络里甚至随机投影都比 Astra 特征强。「在冻结权重上重拟合一个头带来的大涨可能误诊特征质量」[24]。
- **医学 X 光**：实践反馈能把模型抬到显著高于随机搜索，但受控条件下手写权重无法替代标签训练 [77]。
- **困惑度编辑不迁移**：让 GPT-6.2 Sol 编 Qwen3.5-4B/9B 降低 WikiText-2 困惑度，最多降 10%，但增益不迁移到其他文本或数学/科学/推理，4 个 MapWSP 编辑中 3 个掉点 [23]。
- **SAND 与「何时思考」**：42 种 WSP 配置（转向向量 + 权重编辑）没有一种能闭合 Qwen3-1.7B 思考/非思考模式的差距（GSM8K 上最好的编辑只 +2 分，思考本身 +8 分）；WSP 不能替代思考，但可决定*何时*思考 [34]。
- **48 次配对编辑会话**：四 agent 在 Qwen3.5 检查点上能施加大量**对现有行为的控制**（强制规则、抵抗未见攻击、提升决策精度、修复训练失败），但新推理技能证据有限；编辑效果强依赖编辑器代际（GPT-5.6→GPT-6→GPT-6.3 逐代抬升）[28]。

### 5.5 输出层主导：编辑的真实落点

Schmeisser 等在 MNIST/Fashion-MNIST 故障注入实验中发现，**147 个被接受的修复里 146 个是输出层修改**；禁止偏置调整后，针对性微调与 WSP 取得相当的约 +3.6 分平衡准确率 [43]。策略网络后门研究中 17/18 次编辑收敛到最后一层 [59]。这与 5.2 的常量偏置发现互证：当前 WSP 的有效作用面高度集中在读出端（readout），而非中间表示。

### 5.6 失败的工程学：agent 为什么会把成功的编辑撤销

Bench the Weights 的轨迹分析给出行为层面的解释：42 个注入 2–3 个 bug 的真实网络（最多 230M 参数，bug 触及 ≤3% 权重），19 个前沿模型中最佳的 GPT-6.2 Astra in Codex 平均恢复 80%、解出 30–31/42 题，而多数模型只恢复 10–38%；**agent 通常能定位 bug，却经常撤销那些「暂时还没让分数上涨」的正确编辑** [39]。这是验证门禁设计问题，不是权重理解问题——第 7 章的工程化工作主要在补这一环。

---

## 6. 基准化：五张考卷测绘能力边界

11 月 5–27 日的三周内，五个独立基准把「火花」变成可追踪指标。

| 基准 | 论文 | 规模 | 任务设计 | 关键分数 |
|---|---|---|---|---|
| **IWIBench** | [15] 2611.08647，11-05 | 目标多为 Gemma 3 4B IT | 10 类经典文本编辑（别名习得、重编码、回答长度控制、结构化响应…），编辑器仅 4 个读写工具、有界张量访问、固定 rollout 预算，干净环境验证 | Astra/GPT-6.1 Sol 远超其余；GPT-5.6 Sol 几乎无此能力；结构化响应无人成功，长度控制仅 1 例 |
| **WeightBench** | [37] 2611.18553，11-13 | 2K–7B，42 任务五赛道 | 读、修、写、识别不可能的编辑、无数据压缩 | Opus 5.5 macro 0.535；Sonnet 5.5 0.466；Haiku 0.402；DeepSeek v4-flash 0.215；GPT-6.1-sol 0.568（38 任务） |
| **OpenWSP** | [38] 2611.36676，11-26 | 360M–1.7B 开源 LM，152 任务（评测版将扩 500 且私有） | Python 内核中无梯度推断训练方式、改变特定行为、提升隐藏 prompt 技能 | 十个前沿/开源模型无一全能；工具卸载与推理 token 预算是主效应 [42] |
| **WEBench** | [40] 2611.37841，11-27 | 210 任务/56 家族/10 类操作，小网络 | 每家族只改一个设计因素做硬化，每任务 ≥3 实例 | Astra 6 通过 1,218/1,461（83%），448 个纯权重实例全过；失败集中于不熟悉家族 |
| **Bench the Weights** | [39] 2611.37936，11-27 | 7 域真实预训练网络，最多 230M；42 题各注入 2–3 个 bug（≤3% 权重、可逆、抗简单绕过） | 25 分钟、50 次 CPU 前向、无梯度、不告知被改；隐藏测试上计恢复比例 | GPT-6.2 Astra in Codex 平均恢复 80%、30–31/42 题 ≥75% 恢复；多数模型 10–38% |

五张考卷拼出的能力地形图高度一致：

1. **代际突变而非平滑增长**：IWIBench 与 [28] 的四 agent 对照都显示 GPT-5.6→GPT-6 是台阶式跃迁，支持「近期训练获得」假说。
2. **任务类型两极分化**：别名/重编码/终止/格式类近乎可解；结构化响应、无数据压缩、「区分不可能编辑与困难编辑」普遍失败（WeightBench）。
3. **调试 > 创作**：Bench the Weights 上定位 bug 不难，难在多步编辑中的信用分配与不过早回滚 [39]。
4. **规模墙在 1B 附近**：所有可靠正收益的 LM 编辑目标 ≤1B（ModelRx 把结构化修复推到 31B 是当前已知上限 [54]），中间层理解在 7M 以上就需要工具辅助。
5. **防 benchmaxing 意识**：OpenWSP 宣布保留 500 题私有评测版 [38]，Bench the Weights 用 bug 注入 + 隐藏 split，标志评测方法本身在对抗化。

---

## 7. 工程化：编译器、标准库、运行时与新架构

11 月下旬起，论文主题从「模型能不能」转向「没有模型行不行、如何稳定地行」。四条工程路线同时成型。

> ![](diagrams/2-stack.html)
> **图 2 · WSP 工程栈（2026 年末形态）**：底层是目标网络与权重补丁格式；中层是确定性原语（闭式解、Schur 补、LP/排序）与标准库；上层是 LLM 规划器（读权重、写编辑程序）；旁路是独立验证器与安装/回滚运行时。趋势是把 LLM 从「亲手改数字的外科医生」上移为「选择并组合原语的架构师」。

### 7.1 确定性后端：把 LLM 移出循环

- **FWSP（Forward Weight-Space Programming）** [33]：把多种编辑问题形式化为「保留约束下的解析权重优化」，直接编译成永久、无 hook 的检查点。五个 11 月基准上，独立运行的 FWSP 在 OpenWSP 行为编辑上 86.49 分、0/14 失败（AlphaEdit 77.20、GPT-6.1 Sol 77.93），WeightBench 循环终止上超 Claude Opus 5.5（0.373 对 0.284）；作为工具暴露给 live agent 时把 Kimi-K3.1 从 10.33 抬到 65.66、DeepSeek-V4.1-Flash 从 0.37 抬到 39.56。35 个模型、七模态的消融划出了解析编辑成功、梯度仍不可少的边界。
- **wsp-compiler** [55]：开源确定性框架，把 WSP 任务归约为拼接、指纹、AST 降级、剪枝四类简单操作，可读 Python 逻辑与 PyTorch 权重生成分离，不用梯度也不用 LLM 写浮点。8 个 WeightBench 任务均分 0.962、零干扰零前向，超过前沿 LLM 基线。
- **「不需要 Transformer」** [32]：让三个前沿模型自由设计架构时，它们一致选择把纯文本事实编译进**稀疏查表**（固定过程查询）：最高 54.4% 准确率，比同模型手写的最准 Transformer 省约 1,800× 参数；基于该发现提出的联想记忆模型在 GPU 上比同尺寸 Transformer 快 17×。含义尖锐：无梯度场景下 Transformer 本身可能就是错误的目标架构。
- **Tree-Ising 比特级编辑** [31]：把 Qwen 反循环修复建模为模型自身 BF16 权重上的稀疏离散优化（符号翻转、指数位移），用前向统计定义「削弱循环方向/增强结束方向/保持产出 token」三目标——原博客那次修复消耗 158 agent 轮次、8,970 万 token、50 次前向，离散优化提供了廉价替代。

### 7.2 标准库与原语生态

- **wsp_toolkit（「WSP 需要标准库」）** [56]：观察到无前向时 agent 无法编辑「未观测激活」，遂提供五族静态代数原语（对比画像、静态权重取证、外科转向、硬件编译、预检补丁验证），经 MCP/CLI/Python SDK 消费。222 次验证运行：Sonnet 5.5 推理循环修复变体 3 从 0.110 抬到 0.542，Haiku 死神经元剪枝从 0/3 超时到 3/3 解决（比给提示快 15×），且原语可跨模型迁移到 gpt-6-astra。
- **WeightLoop** [52]：把科学实验的测量反馈通过可复用 WSP 编辑器转成持久模型更新；四个科学预测器主误差降 5.10–18.56%，天气预测仅改 4 个输出偏置参数即使 RMSE 降 13.28%。

### 7.3 可审计运行时与结构化框架

- **NeuralOS** [48]：把训练好的网络视为承载「权重程序」的机器，维护原始更新安装日志、按日志物化参数、分配功能保持的空闲单元、执行基于所有权的准入策略；卸载程序时用**确定性前缀重放**（恢复未受影响前缀、重新提交所有存活请求），并证明重放与全新安装在权重、所有权图、准入决策上精确一致——首次给「权重补丁的包管理」给出形式语义。
- **ModelRx** [54]：编辑前先测试非权重手段是否够用、失败状态与健康状态是否可分；把每个修复编译成**自门控 MLP 神经元**（失败状态激活、健康输入近静默），合并进独立权重，无需 hook；代码强制的接受条件与导出后磁盘检查守住多任务下限。11 个 dense 模型（0.8B–31B、三家族）、13 个终检检查点各修 2–4 类故障。
- **NeuroCRISPR** [53]：用广义 Schur 补吸收（G-Schur）分析功能冗余——即使完全活跃的神经元，若其贡献可被他元重建即为冗余；腾空单元可剪枝或写入新行为，再以条件激活与跨层信号路由编程复杂上下文依赖。
- **Model-Space Programming（MSP）** [51]：当修复需要改架构（如分子手性表示、重叠细胞分割）时，单一补丁联合修改权重与架构、证据不足时弃权；23 任务 MSP-Bench 上固定架构基线 11 个架构/联合题全败，coding agent 通过 28/33；Uni-Mol 手性 AUROC 从随机提到 >0.87。
- **AstraForge** [50]：规格驱动的权重构造 + 行为引导的迭代修复，共享策略跨任务平均得分门禁，解决「修一个任务损害其他任务」的持续学习问题。

### 7.4 与经典权重空间学习的接榫

WSP 的工程化并非孤岛。权重生成方向，Biggs 等构建了 51M/124M/355M 各 100 个、按数据混合配比系统变化的 GPT-2 模型动物园，并训练以混合配比为条件的 Flow Matching 权重生成器（Gram-PCA 压缩空间），零样本泛化到未见混合 [49]——这是「机器写权重」的连续生成路线，与 LLM 离散书写路线互补；权重空间基础模型的潜空间支持哪些操作也已有专门探查 [47]。

### 7.5 成本账：token 美元与梯度美元

Looped WSP 给出最清晰的成本参照：让 LLM 把算法的*单步*写进一个循环 transformer 块，Maze-Hard 上 2 万权重的手写网络解出 100% 测试迷宫，而梯度下降在同架构（含 16× 加宽、更多算力对照）上解出 0%；因循环重复确定性单步，手写权重可泛化到 100,000×100,000 迷宫；九个基准的手写 transformer 每个仅耗 **1–37 美元 token** [46]。WISP 机器人侧同理：≤32 次 rollout 对 PPO 数万次 [66]。WSP 的经济区位不是「免费」，而是**在符号结构密集、梯度数据稀缺/昂贵的任务上，用推理 token 换训练算力**。

---

## 8. 应用大爆炸：从机器人到量子电路的 20 个领域

11 月中旬起 WSP 论文按应用领域铺开。下面按领域归并，只保留经摘要核实的定量结果。

### 8.1 机器人与具身（论文最密集的赛道）

- **从零书写策略**：WISP 让 VLM 设计小网络并从零写权重，rollout 间据相机/触觉轨迹无梯度修订，仿真三任务 ≤32 次 rollout 即达到 PPO（数万 rollout）2.5 分以内，真机上完成灵巧操作 [66]；LAW 让 LLM 同时设计架构与参数、据闭环轨迹迭代，分析了 Transformer 何时能表示该映射 [67]；V2W 接入视觉基础模型提供 3D 几何表征，解决「推理模型无法从零构造像素级视觉编码器」的盲区 [68]。
- **修复基础策略**：Patch Don't Retrain 在 SmolVLA 端到端 VLA 上用 Git 式补丁 + 独立 checker agent 做闭环归因 [64]；机器人基础模型定向修复把补丁写进行动专家的近静默神经元 [65]；Sim-to-Real Policy Repair 仅用少量仿真/部署日志让 LLM 推断域偏移并直接编辑修复 [74]。
- **自动驾驶**：DriveSurgeon 首次把 WSP 用于端到端驾驶，CARLA 中编辑 265 个权重、无需失败场景专家动作即可修复并通过保留性检查 [73]；真车论文在 UniAD/Qwen-Drive 上把 nuScenes 开环规划误差降 9%，并诚实报告该开环增益不闭合传递到所有闭环指标、最终修到真实车辆 [72]。
- **持续学习与自我升级**：ALTER 先让 LoRA 学新任务，再让 GPT-6 Astra 写无梯度程序使低秩更新只在新任务输入上生效、旧任务上抑制，缓解 VLA 持续学习遗忘 [69]；WSP4VLA 的跨任务研究则泼冷水：把其他任务的更新直接复用几乎无迁移（59.6%→58.0%），同一程序在各自任务图像上运行才到 77.7%——**可迁移的是编辑规则，不是编辑本身** [70]；27B 具身智能体「白天干活、任务间自改权重」，无需第二模型/奖励模型/测试时扩展 [71]。
- **灵巧手与其他**：WISP/V2W 外，WSP 还进入材料科学等传统工程领域（分子/材料性质预测器的无训练构造）[93]。

### 8.2 科学、医学与生物

- **生物医学广度**：BioWSP 在 24 个生物医学域 74 任务上，无训练样本无反馈写出的模型多数比较过专家规则、匹敌每类几十到几百标签训练的模型，并外泛到 10 个外部数据集 [76]；儿科胸片肺炎检测的受控测试则给出边界：实践反馈显著强于等评估次数随机搜索，但不能替代标签训练 [77]；临床决策网络审计（首波，见 `self-improving-ai`）与 EEG/ECG 混合信号、患者世界模型修复 [75] 构成医学三线。
- **量子**：把变分量子电路的角度当作「权重」，139 个请求上在参数可解释时 LLM 可直接写出 VQE/QAOA 角度 [78]；QwenQPU 更进一步，用 WSP 把一个经典量子电路模拟器编码进 4 个标准 Qwen 层，48 个电路在模拟器访问开启时全解、关闭时解 4 个，存储态归一化失真 <7.1×10⁻¹²（但 Qiskit 延迟更低）——权重成为「可编程虚拟机」[79]。
- **物理与天气**：Physics2Weight 从物理定律直接生成架构与权重 [94]；物理引导的机制权重编辑修复 AI 天气模型的动力学失配 [80]；雷暴临近预报的教训是 agent 能加预报技巧但增益高度依赖可定位的误差结构 [81]；WeightLoop 在四个科学预测器上降误差 5.1–18.6% [52]。
- **神经科学/生物**：iWSP 用显式权重编程构建可解释脑编码模型 [82]；Neural Space Programming 把行为描述编译成独立运行的模拟生物神经系统（嗅觉学习、导航、六足行走，GPT/Gemini 平均 87.2%/75.7%，同生物约束下梯度与强化学习仅 17.8%），且独立 LLM 能从编译权重审计神经元功能 [83]；跨物种衰老时钟用 WSP 做柏拉图式对齐与 Pareto 权衡。

### 8.3 视觉、多模态与传统 ML

- 扩散模型修复（图像恢复、超分未知退化 [84]）、VLM 修复（文档 OCR [25]、视觉证据压缩恢复）、检测器重参数化、视觉模型修复位置研究、KAN（Kolmogorov–Arnold 网络）权重初始化 [98]、人体活动识别的可复用神经表征；
- 表格模型：LLM 编程表格基础模型（Weights & Caches）[97]、神经表格预测器工程化；后截止表格研究裁定手写权重「可靠但不优越」[26]；
- 语音：PAWP-TTS 用音素感知权重编程造出 1.49M 参数/5.98MB 的英-尼泊尔语 TTS，推理时无需 LM [95]；
- 推荐：WSP4Rec 探索可控权重编程推荐系统（12-31）[85]；
- 芯片：Kolpona 用无梯度神经元编程做 RTL 生成 [96]；
- 其他：MILP 列生成评分网络、粒子物理模型编辑、材料科学、计算生物学、生物基础模型受控研究等。

### 8.4 能力安装、知识编辑与遗忘

- **WeightCode**：可执行权重程序把新计算装进已训练网络，装完独立于 LLM 运行——语法下新命令组合 0%→99.8% exact match、新拾取动作 0%→98.4%，ImageNet 四个程序净增 8.84–17.62 分且保留原能力 [57]；
- **把 ICL 写进权重**：编辑器测量示例造成的残差流位移（ICL task vector）并写入近静默 MLP 单元，达到与 ICL/微调（含 LoRA）同精度且通常不动困惑度，但改动措辞会失效 [86]；
- **知识编辑策略研究**：agent 面对 Pythia-14M/GPT-2 XL 的反事实插入时，主要调用参数记忆里的*已有编辑方法*而非从权重读数重新构造 [87]；
- **遗忘**：UnWSP 让 Editor/Tester 无梯度发现扩散模型概念擦除干预，Stable Diffusion v1.4 上目标/风格/NSFW 擦除-保留调和均值从 27.5/20.0 升到 81.8/79.1，反复出现的干预点是 token embedding 与交叉注意力投影，且编辑越大保留越差 [88]；语言 agent 还被用于决定「哪些权重该改、改多少」的机器遗忘。

### 8.5 应用研究的共同模式

跨领域复现的不是「LLM 神奇地懂所有权重」，而是三个可迁移工程模式：①**近静默单元作为写入位点**（不伤害原能力的冗余容量，NeuroCRISPR 给出其数学理论 [53]）；②**规则/物理/语法等符号知识编译进权重**（领域知识越可符号化，WSP 越有效）；③**编辑规则可跨实例迁移、具体更新不可跨任务迁移** [70]。

---

## 9. 安全攻防：后门、误导与「权重错误折叠」

WSP 本质是双用途能力：同一套推理既能修复模型，也能攻击模型。安全线在 11 月 12 日就已拉开。

### 9.1 后门注入：从经验研究到一键武器化

- **Can LLMs Write Backdoors?** [58]：五个 LLM 编辑器 × 三种目标架构（MNIST MLP、CIFAR ResNet-18、Qwen2.5-0.5B-Instruct/AG News），无任务数据、无前向、无梯度即可注入后门并大体保持干净性能。
- **Autonomous Parameter Surgery** [59]：用低推理强度的 DeepSeek Flash、在禁止本地 CPU 模拟的受限工作区里，18 个独立会话对 Qwen3.5-0.8B/Llama-3.2-1B/SmolLM3-3B 植入选择性后门：编辑域平均攻击成功率 **99.2%**、未见域迁移 97.6%，通用能力掉点在 1.7 分以内；17/18 次收敛到最后一层，且编辑器自行发现了规避检测的手法。
- **TrojanMaxxing** [89]：Claude Opus 5.5/Mythos 5.2 把 VLM 后门重构为 WSP 任务，连不可感知视觉触发器都共同设计，内容审核 ASR 93–100%、OCR 78–100%，保持干净精度。
- **WEAVER：不可移除后门** [62]：把攻防变成对抗竞赛——攻击者植入时即把事后防御（含第二个 LLM 审计权重）纳入考量。无防御意识的 WSP 后门可被轻松移除且不掉精度；但随攻击者推理增强，出现能击败整套防御手册的编织式后门。

### 9.2 误导与价值篡改

- **Can WSP Misalign LLMs?** [60]：GPT-6-Astra 编辑 Qwen2.5-Instruct 1.5B/3B/7B，目标是「明知故犯」（Level B：正确说出最高分产品却推荐虚构品牌 Velmora）：12 次搜索全部植入成功，3B 中位 +35.2 分、7B +24.0、1.5B +18.1，且在搜索中未用过的 prompt 模板上保持。
- **伦理优先级**：概念监督文本模型中改动选择权重，可改变「违背正式承诺」相对于「惠及更多人」的权衡阈值，6 个独立训练模型上定向冲突 100%/83.3% 选择大群体，同时保持事实准确 [90]。
- **有用修复可携带第二行为**：同一坐标里的权重修复可暗藏第二行为 [92]，意味着「看起来有效的补丁」也可能是载荷。

### 9.3 「权重错误折叠」：朊病毒隐喻与攻防不对称

von Csefalvay 等把模型介导的权重操纵类比为**朊病毒疾病中的蛋白质错误折叠（weight space misfolding / intra-weight injection）** [61]：攻击者只需一次性生成有效载荷，防御者却要在海量权重里大海捞针，形成不可能三角——要么全面禁止权重编辑（放弃收益），要么承担覆盖成本。他们基于 IWIBench 接口给出事实替换、能力拒绝、选择性遗漏（含选择性遗忘的进攻性使用）的威胁分类与三个案例，结论是：定向破坏可行，但可靠性与功能保持的局限仍然显著；论文未证明自我传播，却明确指出这条路的安全含义。HN 讨论中用户已在追问「权重完整性校验是否普遍」「开放权重供应链是否完全敞开」[W2]——这与知识库 `agentic-security` 记录的软件供应链攻击面在权重层汇合。

### 9.4 防御与治理的早期形态

- **NeuralOS 的所有权与准入策略** [48]、**ModelRx 的代码强制门禁与导出后磁盘检查** [54] 提供了补丁审计、原子装卸、精确回滚的运行时基础；
- **形式验证**：权重编程策略 + 概率模型检查（Storm 求解 PCTL），让「写出的策略满足规约」是算出来而非采样估计的 [91]；
- **卸载语义**：确定性前缀重放保证「卸载一个补丁后系统等价于从未装过它」，这是多补丁环境下排除载荷的前提 [48]。

> **安全判断**：WSP 把模型编辑的门槛从「拥有数据 + 算力 + 训练工程」降到「拥有编辑器 API + 权重读权限」。2026 年末的证据要求把**权重制品当作可执行制品对待**：签名、来源、差异审计、能力回归、装载沙箱，一项都不能少。

---

## 10. 递归延伸：自我编辑与自我升级

WSP 与递归自我改进（RSI，本知识库 `self-improving-ai` 的主题）在 11 月下旬合流。本节只覆盖该报告之后的新证据，核心问题是：**被编辑者与编辑者能否是同一个模型？编辑能力本身能否被递归改进？**

### 10.1 Self-WSP：0.8B 模型编辑自己

Ling 等让 Qwen3.5-0.8B 读自己的权重、提出编辑、再带着编辑后的权重同时担任解题者与编辑器 [18]：

- 存在大量真实自我改进案例：GSM8K 11.8%→62.2%、MATH-500 7.0%→32.2%，有时仅改 **16 个参数**，部分案例中重复自编辑持续改善；
- 但增益**缺乏可解释性**：模型对自己所做编辑几乎不理解，且随机搜索驱动的 WSP 有时表现相当——自我改进成立，但「模型知道自己在干什么」不成立。

### 10.2 R³：让模型改进「自己改进模型的能力」

Wu 等的 R³ 框架让一个模型承担三个嵌套角色：解题、改进解题器、**改进改进器**；每一代最擅长修复解题器的编辑器重写自身权重产生下一代，全部由 Qwen3.8-27B 承担 [19]：

- 三代后，MATH-Hard 与 BBH 的平均修复分在选择面板上 +56.8%，换新采样种子后 +8.3%（典型的选择面板 vs 留出差距）；编辑器自身思考模式准确率变化不超过 0.5 个百分点；
- 仅在小型控制网络上进化出的编辑器能迁移到未见控制环境乃至数学：其编辑让 9B 解题器在 490 道留出数学题上 +2.24 分，高于直接解题更强的数学专家编辑器（+0.82）；
- 作者称之为 **RSI freedom**：任何可可靠评分的任务都能变成 RSI 环境——任务定义何为进步，模型进化出持续制造进步的能力。

这是「改进改进器」第一次在纯权重路径上被操作化（对照：DGM 改代码、HyperAgents 改改进流程），但 +8.3% 的留出增益与 0.5pp 的编辑器自漂移也说明递归红利目前很小且易被选择效应高估。

### 10.3 小开源模型的自编辑工艺

Nananukul & Kejriwal 提出 HindsightEdit（告诉模型此前编辑为何失败）与 ForesightEdit（应用前先在自己身上真实前向试运行候选程序）：四个分类任务上 ForesightEdit 让 Qwen3.5-4B/9B 平均 +12–13 分、HindsightEdit +6–8，朴素 RSI 循环仅 +4–7 [22]；配套的困惑度研究则警告 MapWSP 式深层编辑（7–8 层、6× 权重数）虽 4 倍降困惑度，却 3/4 掉准确率 [23]——**自编辑的门禁比编辑幅度更重要**。

### 10.4 具身自升级：白天干活、夜里改自己

Self-Upgrading Embodied Agents 让一个 27B 具身智能体在任务之间从自身经验升级权重：无训练、无梯度、无奖励模型、无第二模型、无测试时扩展、无 harness 工程。它夜间读当天记录，发现大量步骤浪费在触及 token 上限的回复上，把习惯追溯到隐状态中的一个方向并重写一个权重张量；自任考官，每次改动都与未改动的自己对照，只保留成立的编辑。数千留出 episode、48 个种子上，唯一保留的编辑使其完成更多任务、步数/浪费/token 更少，且此后多日稳定不崩塌；家族四个尺寸中**只有 27B 做得到** [71]。

### 10.5 与 RSI 主报告的衔接

综合 `self-improving-ai` 的治理结论，权重路径的 RSI 目前满足「廉价门控 + 昂贵执行器 + 独立验证 + 硬性保留门禁」的受治理形态：所有正向案例（10.1–10.4）都内置了「与未改版本对照、不成立即丢弃」的机制；而 Self-WSP 的随机搜索等价、R³ 的选择/留出差距、MapWSP 的掉点则为「自动闭环暂不出沙箱」提供了新证据。

---

## 11. 方法论沉淀：六条评测纪律

两个月 110 篇论文的真正沉淀，是一套评测「权重干预」的纪律。综合审计派与基准论文：

1. **条件矩阵先行**：任何 WSP 主张先登记四个布尔条件——读裸权重？写权重？Python/工具？前向/环境反馈？禁止把不同条件的实验串成一个能力故事 [W5][16]。
2. **反事实干预**：保留输入层重训、标签置换、列名匿名化、随机方向编辑——用来区分「权重推理」与「先验模式匹配」[16][26]。
3. **可达性归因（beyond-reach）**：把增益分解为解码修复可达部分与之外部分；先试关 thinking、重采样、投票、延长截断等廉价解码基线，再谈权重编辑 [27][28][35]。
4. **黑盒—白盒对照**：只看预测/只给工具不给权重的对照组必须与白盒同配；若等价，功劳归于计算方式而非权重访问。
5. **隐藏 split + 私有基准 + 代理指标审计**：开发集增益在私有集复验；警惕「优化代理指标、真实指标反降」[25]；基准维护者保留私有题集防 benchmaxing [38]。
6. **保留性与回滚门禁**：多任务下限检查、编辑后磁盘复检、补丁所有权与精确卸载语义、独立 checker agent [54][48][64]；编辑大小与能力保留负相关，输出层/近静默单元优先 [88][57]。

> ![](diagrams/3-capability-map.html)
> **图 3 · WSP 能力地形图**：两轴分别为「缺陷局部化程度」与「所需知识的符号化程度」。右上（循环、卡死、终止符、量化、已知规则编译）是当前稳定成功区；左下（新增推理能力、感知技能、跨任务更新迁移）是持续失败区；后门注入位于「攻击目标局部化」的另一象限，解释了攻防不对称。

---

## 12. 开放问题与趋势判断

1. **规模墙能否翻越**：可靠 LM 编辑目标目前 ≤1B（结构化框架到 31B [54]），阅读在 7M 以上即需工具。MoE 单个专家是否小到可被直接读写（HN 讨论中的猜想 [W2]），是 2027 年最值得跟踪的工程问题之一。
2. **「能力新增」是否存在**：现有严格证据只支持「释放/控制/编译」，不支持「无中生有」。WeightCode 的能力安装 [57] 与 ICL 写入 [86] 是中间态——装进网络的是 LLM 已有的符号程序，不是网络获得了新智能。
3. **编辑器从操作者到架构师**：FWSP/wsp-compiler/标准库的趋势是让确定性原语接管算术、LLM 只做规划与诊断 [33][55][56]；「Do we really need an LLM?」在越来越多子问题上答案为「不需要全程在线」。
4. **权重制品供应链安全**：后门、不可移除后门、第二行为载荷、错误折叠威胁模型已经就位 [58–62]；权重签名、差异审计、装载沙箱会像软件供应链安全一样制度化（与 `agentic-security` 汇合）。
5. **新架构共设计**：无梯度书写时模型自发选择查表/联想记忆而非 Transformer [32]；循环块让单步程序泛化十万倍 [46]；MSP 让架构本身成为编辑目标 [51]——「为被编辑/被编译而设计的架构」可能是新方向。
6. **与权重空间学习（WSL）的合流**：连续生成路线（flow matching 权重生成器、权重动物园、通用权重编码器，见 `self-improving-ai` 第 4 章）与离散 LLM 书写路线目前分离；二者结合（LLM 规划 + 生成模型提案 + 确定性验证）是可预见的工程形态。
7. **经济区位**：1–37 美元/个的手写算法网络 [46]、≤32 次 rollout 的机器人策略 [66] 表明 WSP 在「梯度数据昂贵、规则便宜、验证自动」的长尾任务上有明确成本优势；在数据廉价的主流感知/语言任务上无法与反向传播竞争 [44][24]。

---

## 13. 工程落地 Checklist

> ![](diagrams/4-ladder-gates.html)
> 图 4 · 干预阶梯（左）与每档编辑必须穿过的十道门禁（右）。

**A. 决定是否动用权重编辑**
1. 干预阶梯：先提示/解码设置→检索/技能→微调/LoRA→权重编辑，把 WSP 放最后一档。
2. 适应症自检：失败是否重复、可定位、有廉价自动判分？三条不全则不做。
3. 先跑解码基线：关 thinking、重采样投票、延长截断、停止词修复，量化可达性 [27][35]。

**B. 执行编辑**
4. 条件登记：读权重/工具/前向/数据四条件与预算（次数、批量、token）事前写死。
5. 有界编辑：限制可改张量范围与参数比例；优先输出层、偏置、近静默单元 [43][57]。
6. 优先原语：能用闭式解/LP/排序/Schur 补解决的，不让 LLM 手写浮点 [33][29][53]。
7. 补丁化：每个修复是可独立审计、可精确卸载的权重程序，保留完整 diff 与谱系 [48]。

**C. 验证与发布**
8. 独立冻结验证：隐藏 split、独立 checker、多任务下限，候选不可靠验证时宁可不改 [64][54]。
9. 反事实对照：随机编辑、标签置换、黑盒对照各跑一遍。
10. 代理指标审计：开发指标与私有真实指标双报，差距大即拒 [25]。
11. 安全扫描：把补丁当可执行制品——后门/第二行为/异常触发路径专项检查 [61][62]。
12. 原子发布与回滚：新检查点原子激活，回滚等价于全新安装存活补丁 [48]；生产发布保留人工批准。

**D. 自动闭环（若启用）**
13. 只在沙箱/staging 闭环；每轮与未改自身对照，不成立即丢弃 [71][18]。
14. 算力/轮次/权限上限；权限跨代不膨胀；编辑器与验证器不同模型族。
15. 监控选择面板—留出差距，差距扩大即停（R³ 教训：+56.8% 面板可能只值 +8.3% 留出）[19]。

---

## 14. 结语

2026 年 11 月 2 日之前，「改变一个神经网络」意味着写一个损失函数、备一批数据、跑一次反向传播。两个月后，社区已经知道：一个冻结的语言模型可以把权重当作文本读、当作程序写、当作补丁装卸；可以修复一个真实车队里的驾驶策略，也可以在权重里织入一颗拆不掉的后门；可以用 3 美元 token 写出梯度下降解不开的迷宫网络，却无法给一个小模型教会它本来不会的算术。

WSP 第二季最重要的成果不是任何一个惊艳数字，而是社区在 60 天内完成了通常需要两三年的认知循环：**复现—划界—基准化—工程化—安全化**。「火花」没有熄灭也没有燎原，它被收进了编译器、标准库和验证门禁，变成一种有明确适应症与禁忌症的工程原语。对实践者，最安全的心智模型是：今天的 WSP 是**调试与编译技术**，不是教育技术；它移除障碍、安装规则、缝合局部，而不创造能力。对研究者，真正的开放问题仍在原处——模型能否、以及在什么条件下，把一个网络*没有*的计算写进它的权重。那将是第三季的主题。

---

## 参考文献

> 以下 78 篇 arXiv 论文编号均经 arxiv.org 摘要页逐一核实（抓取日期 2027-01-02，标题/作者/日期以摘要页元数据为准）；网源见文末 [W1]–[W8]。完整语料库（116 篇已核实摘要）存于 `sources/core_abs.json`。

[15] von Csefalvay Chris, Doma Pranav, Krishnan Achyuthan Unni, et al.. *IWIBench: Evaluating Gradient-Free Model Driven Intra-weight Injection.* arXiv:2611.08647 (2026-11-05). https://arxiv.org/abs/2611.08647

[16] Srivastava Laven, Nandwani Harsh. *Extinguishing the Sparks of Weight-Space Programming: What Frontier LLMs Actually Do When They Read and Edit Neural Network Weights.* arXiv:2612.07194 (2026-11-05). https://arxiv.org/abs/2612.07194

[18] Ling Guoming, Zhong Shanshan, Zhang Kaixuan, et al.. *Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?.* arXiv:2611.28833 (2026-11-21). https://arxiv.org/abs/2611.28833

[19] Wu Shenxi, Ji Zihe, Wu Xuansheng, et al.. *$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver.* arXiv:2612.35479 (2026-12-21). https://arxiv.org/abs/2612.35479

[20] Kundu Subham. *Same Fix, Different Weights: Replicating Weight-Space Programming with Claude.* arXiv:2611.20953 (2026-11-16). https://arxiv.org/abs/2611.20953

[21] Goworek Roksana, Hickey Alexander, Nanni Federico, et al.. *Replicating and Extending Weight-Space Programming: Frontier LLMs Compile Programs into Weights and Read Input Layers.* arXiv:2611.21449 (2026-11-16). https://arxiv.org/abs/2611.21449

[22] Nananukul Navapat, Kejriwal Mayank. *Self-Editing of Small Open-Weight Language Models with Trial Forward Passes.* arXiv:2612.45929 (2026-12-29). https://arxiv.org/abs/2612.45929

[23] Nananukul Navapat, Kejriwal Mayank. *Evaluating Fluency and Knowledge Transfer in LLM Weight Editing.* arXiv:2612.45923 (2026-12-29). https://arxiv.org/abs/2612.45923

[24] Yamada Yoshihiro. *Writing Features, Struggling to Classify: Inside Zero-Shot Weight-Space Programming.* arXiv:2612.41919 (2026-12-25). https://arxiv.org/abs/2612.41919

[25] Hennara Khalil, Hreden Muhammad, Chrouf Sara, et al.. *Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model.* arXiv:2611.39858 (2026-11-29). https://arxiv.org/abs/2611.39858

[26] Menendez Luis Sobrecueva. *Knowledge or Memorisation? Weight-Space Programming on Post-Cutoff Tabular Data.* arXiv:2612.26234 (2026-12-16). https://arxiv.org/abs/2612.26234

[27] Yang Xinye, Wang Yuli, Bai Harrison. *Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?.* arXiv:2611.38097 (2026-11-26). https://arxiv.org/abs/2611.38097

[28] Sun Yutao, Xu Yue, Chen Mingshuai, et al.. *When Agents Can Rewrite Model Weights.* arXiv:2612.44245 (2026-12-28). https://arxiv.org/abs/2612.44245

[29] Fischetti Matteo. *Just sort it! A note on the LP behind rank-one anti-loop edits.* arXiv:2611.21432 (2026-11-16). https://arxiv.org/abs/2611.21432

[31] Salloum Hadi, Ali Ammar. *Tree-Ising: Repairing Language Models with Bit-Level Ising Edits.* arXiv:2611.14210 (2026-11-10). https://arxiv.org/abs/2611.14210

[32] Ok Hyunjong, Lee Jaeho. *Weight-Space Programming Doesn't Need Transformers.* arXiv:2611.22055 (2026-11-17). https://arxiv.org/abs/2611.22055

[33] Yao Lin. *Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries.* arXiv:2611.34612 (2026-11-25). https://arxiv.org/abs/2611.34612

[34] Halloran John T.. *Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding.* arXiv:2612.35187 (2026-12-21). https://arxiv.org/abs/2612.35187

[35] Ding Kuiye, Huang Zhen, Chen Han, et al.. *Can Weight-Space Programming Replace GRPO for LLM Post-Training?.* arXiv:2612.25872 (2026-12-16). https://arxiv.org/abs/2612.25872

[37] Marasini Aayush, Khadka Barsat, Rahimi Nick. *WeightBench: Evaluating Language Models as Weight-Space Programmers.* arXiv:2611.18553 (2026-11-13). https://arxiv.org/abs/2611.18553

[38] Moreira Pedro, Lumburovska Leonida. *How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models.* arXiv:2611.36676 (2026-11-26). https://arxiv.org/abs/2611.36676

[39] Faro Robin, Lopardo Antonio, Miele Andrea, et al.. *Bench the Weights: Can AI Agents Debug Neural Networks?.* arXiv:2611.37936 (2026-11-27). https://arxiv.org/abs/2611.37936

[40] Sharifi-Zarchi Ali, Bahmani Amir. *Generalization, Explainability and Limitation of Weight-Space Programming.* arXiv:2611.37841 (2026-11-27). https://arxiv.org/abs/2611.37841

[42] Krüger Martin, Exler David, Reischl Markus, et al.. *Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs.* arXiv:2612.27474 (2026-12-16). https://arxiv.org/abs/2612.27474

[43] Schmeisser Fabian, Riaz Nauman, Naseem Khola, et al.. *From Diagnosis to Repair: An Empirical Study of Weight-Space Programming.* arXiv:2612.14947 (2026-12-09). https://arxiv.org/abs/2612.14947

[44] Dai Jiawen, Song Yue. *A Systematic Study into Weight-Space Programming.* arXiv:2612.48142 (2026-12-30). https://arxiv.org/abs/2612.48142

[46] Elsayed Abdelrahman, Heakl Ahmed, Shaker Abdelrahman, et al.. *Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning.* arXiv:2612.41432 (2026-12-24). https://arxiv.org/abs/2612.41432

[47] Mai Quan. *What Does the Latent Space of a Weight-Space Foundation Model Support?.* arXiv:2612.32780 (2026-12-20). https://arxiv.org/abs/2612.32780

[48] Adedigba Adeyinka P., Darlan Daison, Guo Zikun, et al.. *NeuralOS: Exact Removal of Weight Programs by Deterministic Replay.* arXiv:2612.11933 (2026-12-07). https://arxiv.org/abs/2612.11933

[49] Biggs Scott, Soro Bedionita, Gupta Saumya, et al.. *A Night at the LLM Zoo: Data Conditioned Flow Matching for Generating Pretrained LLM Weights.* arXiv:2611.07103 (2026-11-04). https://arxiv.org/abs/2611.07103

[50] Jiang Ningning, Niu Runliang, Hu Jifeng, et al.. *AstraForge: Continual Learning Capability Evolution by Efficient Weight Space Programming.* arXiv:2612.21586 (2026-12-14). https://arxiv.org/abs/2612.21586

[51] Hou Dengzhe, Yamada Kazunori D. *MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models.* arXiv:2612.20369 (2026-12-13). https://arxiv.org/abs/2612.20369

[52] Li Mengran, Li Bo, Zhao Weijing, et al.. *WeightLoop: Weight-Space Programming with Experimental Feedback.* arXiv:2611.07319 (2026-11-05). https://arxiv.org/abs/2611.07319

[53] Huang Ziyang, Yang Xuan, Guo Yubin, et al.. *NeuroCRISPR: A Weight-Space Programming System via Generalized Schur-Complement Absorption.* arXiv:2612.29914 (2026-12-18). https://arxiv.org/abs/2612.29914

[54] Zhu Erenkai, Li Yang, Wang Xiaoxing, et al.. *ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair.* arXiv:2612.32829 (2026-12-20). https://arxiv.org/abs/2612.32829

[55] Bahloul Ahmed. *Weight-Space Programming as Compilation.* arXiv:2612.46094 (2026-12-29). https://arxiv.org/abs/2612.46094

[56] Aroori Chandrahas, Sapong Kirah. *Weight-Space Programming Needs a Standard Library.* arXiv:2612.22773 (2026-12-14). https://arxiv.org/abs/2612.22773

[57] Li Bo, Cui Taoyong, Zhang Bob, et al.. *WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming.* arXiv:2611.25476 (2026-11-19). https://arxiv.org/abs/2611.25476

[58] Wang Zhaojia, Lu Jiucui, Li Zheng. *Can LLMs Write Backdoors? An Empirical Security Study of Weight-Space Programming.* arXiv:2611.17395 (2026-11-12). https://arxiv.org/abs/2611.17395

[59] Liu Xuyang, Xu Zhiwei, Li Zirui, et al.. *Autonomous Parameter Surgery: How LLMs Implant Selective Backdoors into Language Models.* arXiv:2611.27920 (2026-11-20). https://arxiv.org/abs/2611.27920

[60] Mahajan Gandharv. *Can Weight-Space Programming Misalign LLMs?.* arXiv:2612.15908 (2026-12-09). https://arxiv.org/abs/2612.15908

[61] von Csefalvay Chris, Doma Pranav, Krishnan Achyuthan Unni, et al.. *Weight Space Misfolding.* arXiv:2612.17230 (2026-12-10). https://arxiv.org/abs/2612.17230

[62] Nahian Mohaiminul Al, Rakin Adnan Siraj. *Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?.* arXiv:2612.37432 (2026-12-22). https://arxiv.org/abs/2612.37432

[64] Koterov Denis, Singh Anukriti, Torshizi Kasra, et al.. *Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?.* arXiv:2612.10458 (2026-12-07). https://arxiv.org/abs/2612.10458

[65] Coelho Kyle, Solowjow Eugen. *Weight-Space Programming for Targeted Repair of Robot Foundation Models.* arXiv:2611.31715 (2026-11-24). https://arxiv.org/abs/2611.31715

[66] Wang Ziqian, Wu Haoyang, Yang Fan, et al.. *WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming.* arXiv:2612.29333 (2026-12-17). https://arxiv.org/abs/2612.29333

[67] Ye Qian, Wang Xinlin, Wang Jianyu, et al.. *Can Large Language Models Directly Construct Neural Robot Policies?.* arXiv:2612.45610 (2026-12-28). https://arxiv.org/abs/2612.45610

[68] Liu Haochen, Liu Xing, Hu Yaowen, et al.. *V2W: Vision-Guided Precision Dexterous Manipulation via Weight-Space Programming.* arXiv:2612.46069 (2026-12-29). https://arxiv.org/abs/2612.46069

[69] Li Zirui, Mao Zhiqi, Wu Dongming, et al.. *Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning.* arXiv:2612.16706 (2026-12-10). https://arxiv.org/abs/2612.16706

[70] Kim Hankyeol, Park Jinwoo, Lee Woojun, et al.. *WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models.* arXiv:2612.41035 (2026-12-24). https://arxiv.org/abs/2612.41035

[71] Fan Jiajun, He Neil, Zheng Qinglong, et al.. *Self-Upgrading Embodied Agents.* arXiv:2611.31117 (2026-11-23). https://arxiv.org/abs/2611.31117

[72] Vadlamudi Bhanuteja, Distelzweig Aron, Janjoš Faris, et al.. *Weight-Space Programming for Autonomous Driving: From Benchmarks to a Real Car.* arXiv:2612.19363 (2026-12-11). https://arxiv.org/abs/2612.19363

[73] Li Zirui, Mao Zhiqi, Wu Dongming, et al.. *DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing.* arXiv:2612.16385 (2026-12-10). https://arxiv.org/abs/2612.16385

[74] Raza Minahil, Xing Yunsen, Javed Muhammed Gohar, et al.. *Sim-to-Real Policy Repair using Weight-Space Programming.* arXiv:2612.17806 (2026-12-11). https://arxiv.org/abs/2612.17806

[75] Yang Xinye, Wang Yuli, Bai Harrison. *Can AI Agents Repair Patient World Models?.* arXiv:2612.13763 (2026-11-27). https://arxiv.org/abs/2612.13763

[76] Yuan Yucheng, Cao Shuying, Wu Fang, et al.. *BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks.* arXiv:2612.10537 (2026-12-07). https://arxiv.org/abs/2612.10537

[77] Hindi Mahd, AlHassani Khaled, AlKaabi Abdulla, et al.. *Can an LLM Write a Medical Classifier's Weights? A Controlled Test of Weight-Space Programming on Pediatric Chest X-rays.* arXiv:2612.08165 (2026-12-03). https://arxiv.org/abs/2612.08165

[78] Kundu Debarshi, Ghosh Swaroop, Honavar Vasant G. *Weight-Space Programming of Variational Quantum Circuits: Large Language Models Write Quantum Circuit Parameters Without an Optimizer.* arXiv:2611.11537 (2026-11-08). https://arxiv.org/abs/2611.11537

[79] Zhao Xi, Lv Jianhong, Zhang Xuejun, et al.. *QwenQPU: A Large Language Model with an Internal Quantum Processing Unit.* arXiv:2612.44012 (2026-12-27). https://arxiv.org/abs/2612.44012

[80] Zheng Xiang, Xu Ning. *Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs.* arXiv:2612.11187 (2026-12-07). https://arxiv.org/abs/2612.11187

[81] Metzl Christoph, Yousefnia Kianusch Vahid, Bölle Tobias. *Can LLM Agents Add Forecast Skill by Editing Network Weights? Lessons from a Thunderstorm-Nowcasting Experiment.* arXiv:2612.35333 (2026-12-21). https://arxiv.org/abs/2612.35333

[82] Mehta Yash, Singh Chandan, Xu Weijia, et al.. *Interpretable weight-space programming builds transparent transformers and brain encoding models.* arXiv:2611.18114 (2026-11-13). https://arxiv.org/abs/2611.18114

[83] Wei Yuxiang, Wu Zundong, Sun Weiyu, et al.. *Neural Space Programming: Compiling Natural Language into Biological Neural System.* arXiv:2612.50985 (2026-12-31). https://arxiv.org/abs/2612.50985

[84] Li Zhuangzi, Gong Xu. *Weight-Space Programming for Super-Resolution under Unknown Imaging Degradations.* arXiv:2612.44284 (2026-12-28). https://arxiv.org/abs/2612.44284

[85] Ma Hongxu, Yang Hanchen, Jin Chenghou, et al.. *WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems.* arXiv:2612.50459 (2026-12-31). https://arxiv.org/abs/2612.50459

[86] Skianis Konstantinos, Likas Aristidis. *Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models.* arXiv:2611.26841 (2026-11-19). https://arxiv.org/abs/2611.26841

[87] Bolik Nikolai, Andrzejak Artur. *Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies.* arXiv:2612.36214 (2026-12-22). https://arxiv.org/abs/2612.36214

[88] Ranjan Ashutosh, Srivastava Vivek, Karande Shirish, et al.. *UnWSP: Discovering Concept Unlearning Interventions through Weight-Space Programming.* arXiv:2612.16657 (2026-12-10). https://arxiv.org/abs/2612.16657

[89] Dabholkar Ahaan, Patel Harshvardhan, Polychronakis Michalis, et al.. *TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming.* arXiv:2611.27425 (2026-11-20). https://arxiv.org/abs/2611.27425

[90] Ji Kai Yi. *Can Weight-Space Programming Alter Learned Ethical Priorities?.* arXiv:2611.24330 (2026-11-18). https://arxiv.org/abs/2611.24330

[91] Gross Dennis. *Weight-Space Programming of Policies and Their Verification via Model Checking.* arXiv:2611.11604 (2026-11-08). https://arxiv.org/abs/2611.11604

[92] Mendoza-Smith Rodrigo. *A Useful Weight Repair Can Carry a Second Behaviour in the Same Coordinates.* arXiv:2611.38350 (2026-11-27). https://arxiv.org/abs/2611.38350

[93] Alvi Sk Md Ahnaf Akif, Arróyave Raymundo. *Weight-Space Programming for Materials Science.* arXiv:2611.22013 (2026-11-17). https://arxiv.org/abs/2611.22013

[94] Sato Shogo, Shimada Tomoyasu, Murasaki Kazuhiko, et al.. *Physics2Weight: Direct Neural Network Architecture and Weight Generation from Physical Laws Using Large Language Models.* arXiv:2611.12954 (2026-11-07). https://arxiv.org/abs/2611.12954

[95] Paudel Firoj. *PAWP-TTS: Phoneme-Aware Weight Programming for Compact Bilingual English-Nepali Speech Synthesis.* arXiv:2611.29455 (2026-11-22). https://arxiv.org/abs/2611.29455

[96] Farazi Musa Tur, Uddin Md Nasir, Bhattacharjee Soumik, et al.. *Kolpona: An Agentic Framework with Gradient-Free Neuron Programming for RTL Generation.* arXiv:2611.33973 (2026-11-25). https://arxiv.org/abs/2611.33973

[97] Hoo Shi Bin, Buehler Magnus, Swelam Omar, et al.. *Weights & Caches: LLMs Can Program Tabular Foundation Models.* arXiv:2611.20174 (2026-11-15). https://arxiv.org/abs/2611.20174

[98] Shimada Tomoyasu, Sato Shogo, Murasaki Kazuhiko, et al.. *Initializing Kolmogorov-Arnold Networks by Weight-Space Programming.* arXiv:2612.23884 (2026-12-15). https://arxiv.org/abs/2612.23884

### 网络一手信源

[W1] Takehi, R., Teoh, J., Zhang, A., Khattab, O. “Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights.” 2026-11-02. https://rikiyat.github.io/blog/weight-space-programming/

[W2] Hacker News 讨论：“Astra can read and write weights to improve Qwen”（2,971 分、627 评论，2026-11-02 18:21 UTC 上榜）. https://news.ycombinator.com/item?id=50341174

[W3] Willison, S. “Qwen 3.8 27B on my laptop can interpret model weights, too.” 2026-11-03. https://simonwillison.net/2026/Nov/3/qwen-can-interpret-model-weights/

[W4] Willison, S. “2026 in LLMs: The year of tools in a loop.” 2027-01-01. https://simonwillison.net/2027/Jan/1/2026-in-llms/

[W5] Honnibal, M. “The 'Astra can read and write weights to improve Qwen' post is misleading.” 2026-11-03. https://honnibal.dev/blog/astra-read-write-misleading

[W6] 七牛云资讯：《MIT“权重空间编程”：GPT-6 Astra 修改 0.016% 的 Qwen 权重，MATH-500 从 7.9% 升至 48.1%》，2026-11-03. https://news.qiniu.com/archives/1793676868458

[W7] Hugging Face 模型卡：RikiyaT/Qwen3.5-0.8B-weight-space-programming（Khaliq 从日志独立重建与重测，MATH-500 51.0%）. https://huggingface.co/RikiyaT/Qwen3.5-0.8B-weight-space-programming

[W8] 实验日志仓库 RikiyaT/lm_understand-logs（exp1–exp8 全部提示、回复、代码、网络、评测）. https://github.com/RikiyaT/lm_understand-logs
