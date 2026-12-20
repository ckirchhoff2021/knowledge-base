# AI 前沿日报

每日一篇 AI 前沿方向技术博客（由定时任务自动调研、写作并发布）。

| 日期 | 方向 | 标题 | 一句话 |
|---|---|---|---|
| 2026-12-01 | RL后训练/抗遗忘 | [用随机 token 锚住能力：CFA 如何解决 RL 后训练的隐性遗忘](2026-12-01-cfa-content-free-anchors/report.md) | 单域 RL 后训练在平均分掩盖下静默崩塌尾部能力（最差 −67%），随机 token 锚点 + Fisher 加权 embedding-MMD 无需真实数据即可压到 −10% 以内 |
| 2026-12-02 | 新架构/能量模型推理 | [42 毫秒学会推理：CRAM 用 1985 年的能量模型把循环推理模型甩开 1000 倍](2026-12-02-cram-energy-reasoning/report.md) | 可学习 Hopfield–Tank 能量 + 松弛搜索，7.7K 参数、42ms 训练即在数独/迷宫满分，推理 FLOPs 最高省 282 倍，并警示循环模型基准平凡化 |
| 2026-12-11 | 极致压缩/循环Transformer/后训练 | [LoopBit：1.42 GB 三值循环 LLM，让循环学会"求精"而非"重复"](2026-12-11-loopbit-low-bit-looped-llm/report.md) | 稠密4B蒸馏为<2bit循环模型，递归rank-16修正+门控下界防"循环=重复"，冻结三值核心仅RL训练16-bit循环，AIME 22.7→33.5、文件体积不变 |
| 2026-12-12 | 后训练/自蒸馏/推理效率 | [自蒸馏为什么会把推理"练废"：OPSD 思维崩塌的自动化解释](2026-12-12-opsd-thinking-collapse/report.md) | 在策略自蒸馏是认知意义上的"自动化"：模型自己的rollout作特权上下文最毒，推理砍半、ZebraLogic XL准确率38%→5%，跨域随难度放大，并继承对恶意上下文的信任 |
| 2026-12-13 | 多模态生成/推理解释性/评测 | [生成器是用像素思考的吗？PixelProbe 拆解图像/视频生成模型的"推理"幻觉](2026-12-13-pixelprobe-generators-think-in-words/report.md) | 1800题三视图对照：开源生成器不在像素中推理，唯一解数学题的 HunyuanImage 是先在文字中算好再改写绘图指令（图文一致98.2%），BAGEL 轨迹27.5%答对却0%落图，迷宫高分多为贴边描线捷径 |
| 2026-12-14 | 世界模型评测/视频理解/捷径学习 | [时间之箭可以作弊：视频与世界模型靠压缩伪影"猜"出视频正放还是倒放](2026-12-14-aot-codec-shortcut/report.md) | codec 的 I/P/B 帧造成 99% 视频前半段 I 帧更多，质量梯度残留在像素与 V-JEPA2/Qwen3-VL 等嵌入中；无语义的 COCOCHAOS 上探针正/反向编码准确率 98%/2%，去掉 codec 的 AoT-CF 上视频模型仅 57%–58%，时间理解被系统性高估 |
| 2026-12-15 | 推理效率/长上下文/KV压缩 | [把天体物理搬进注意力：Treecode Attention 用多极展开把 256k 解码提速 7.37 倍](2026-12-15-treecode-attention/report.md) | 把 softmax 注意力当 N 体核，Stein 引理推出 rank-4 四极远场修正取代硬驱逐：仅读 8.4% KV 字节即 needle 3/3、带宽达 GDDR7 峰值 98.2%，多花 1% 字节即使 KL 比硬剪枝低 14–25 倍、消除《白鲸记》1.39 PPL 崩坏 |
| 2026-12-16 | 世界模型/智能体溯源/水印 | [DreamPrint：给世界模型埋一个"胎记"——如何证明一个智能体在我的世界模型里训练过？](2026-12-16-dreamprint-world-model-provenance/report.md) | 冻结世界模型权重、只对密钥选定的锚点状态-动作对加奖励 bonus 或把转移重定向到 beacon，客户普通 RL 训练即吸收黑盒可查的行为水印：五类架构（Mamba/Transformer/扩散/flow-matching）直接审计 150/150 检出、0 误报、性能保持 95.9%–110.9%，策略蒸馏后 29/30 仍可追踪 |
| 2026-12-17 | 智能体/上下文RL/权重空间生成/推理效率 | [让上下文模型直接"吐出"一个策略：Weight-Space ICRL 把控制延迟压低 47–60 倍](2026-12-17-weight-space-icrl/report.md) | 冻结经验编码器把交互历史编译成 5.7K 参数原生 MLP 策略、间隔 M 步零 Transformer 开销独立执行：135 个密封任务上回报反超 DPT/RAD 且串行控制快 47–60×，Meta-World Reach 53.0% vs RAD 37.7%；揭示刷新频率随稀疏/稠密体制反转、验证 NLL 选 checkpoint 会把范式对比选反，生成策略零蒸馏直连在线 PPO |
| 2026-12-18 | 推理机制/测试时扩展/权重空间探索 | [不靠掷骰子、靠换模型：权重空间采样把温度旋钮装进了 LLM 的参数里](2026-12-18-weight-space-sampling/report.md) | 抽取一批权重高斯扰动的"附近模型"各自贪心解码即等价于温度采样：Gumbel-max 一阶证明扰动强度=s 扮演温度 T，pass@16 在 MBPP+/LiveCodeBench/MathArena 与 token 采样全面打平（Qwen/MBPP+ 反超 3.54pp），只扰动占比<0.01% 的归一化层即可恢复绝大部分变异（JSD 0.000–0.047 nats），为 ES 后训练与 population serving 提供机制解释 |
| 2026-12-19 | 智能体服务/KV Cache/系统稳定性 | [一分钟流量洪峰，如何让 LLM 智能体服务瘫痪到运行结束：Prefix-Cache Thrashing 的稳定性阈值与准入控制](2026-12-19-prefix-cache-thrashing/report.md) | 多轮智能体的 prefix cache 存在与命中成本无关的稳定阈值 λ_c=μ_*λ_miss：60 秒 200 会话洪峰在 SGLang/vLLM 上 30/30 触发持续到 12 小时的缓存颠簸、延迟放大 20.8–35.4 倍、goodput 降至 0.03；实测恢复边界 1.0055λ_ref 吻合理论 1.019；池大小决定的会话上限 n* 可数学消除崩溃，而负载感知逃逸路由会把故障级联到全部副本 |
| 2026-12-20 | 多智能体RL/可微世界模型/具身智能 | [在想象中训练两千个机器人：MA-BPTT 用可微世界模型把多智能体信用分配变成求导题](2026-12-20-ma-bptt-differentiable-world-models/report.md) | 只学单智能体可微世界模型复制 N 份拼成团队、BPTT 直接求团队回报对各自动作的梯度（含队友未来项），绕开 model-free 信用 SNR 的 1/√N 衰减：2000 人形编队覆盖 93% vs MAPPO 1%，60 人接触窄门 93% 世界 45s 全通过 vs 0%、想象更新快 6.7×，13 个独立策略防守队员失码 2.68m vs 8.19m 且自发分工；切断跨智能体梯度则排队合作消失 |
