# LLM × Lean 形式化定理证明前沿报告：从整证明生成到可验证的长程 Proof Agent

> **一句话**：2026 年 10–11 月，LLM 定理证明的主战场正从「一次性生成一整个 Lean proof」转向 **可执行证明环境中的长程智能体**：模型在隔离工作区里读 Mathlib、改 `.lean` 文件、运行编译器、检索依赖图、压缩历史、按子目标调度异构求解器，并把「严格通过 Lean kernel」作为终止条件。daVinci-Prover、mini-Lean-agent、h1、LeanDojo-v2、LeanGraphSearch、BudgetPV、EasyProver 等工作在六周内密集出现，表明竞争焦点已变成 **harness、验证反馈、数据分布、上下文治理、预算分配与可信声明审计** 的系统竞争。与此同时，2026-11-20 Levent Alpöge 个人宣称与 Claude 完成黎曼猜想及 Dirichlet L 函数 GRH 的 Lean 形式化，使「机器可检查」与「数学共同体已确认」之间的证据分层成为不可回避的问题。

![timeline](diagrams/1-timeline.html)

## 目录

0. TL;DR：十二条核心结论
1. 为什么是现在：Lean 成为数学 Agent 的「可执行真理接口」
2. 参考架构：Proof Agent = Model × Proof Harness × Lean Environment × Kernel Verifier
3. 2026 年 10–11 月论文集群：七条技术支线
4. 深度拆解 daVinci-Prover：agent-native mid-training 如何把交互轨迹变成训练数据
5. 推理时搜索：从重采样到持久证明空间、图检索与预算路由
6. 验证器不是金字招牌：Lean 通过之后还剩什么没有保证
7. 基准地图与饱和信号：MiniF2F 之后考什么
8. 黎曼/Zeta 事件审计：67.2% 下界、费马形式化与 11 月 RH 声明必须分开
9. 开放问题与工程落地 Checklist
10. 参考文献

---

## 0. TL;DR：十二条核心结论

1. **范式正在迁移**：2024 年 DeepSeek-Prover / Goedel-Prover 代表的 whole-proof generation 把定理陈述映射为完整 Lean 证明；2025 年的子目标分解、工具集成 RL 与修复循环增强了整证明；到 2026-10/11，主流前沿系统明确把证明视为一个 **多轮 edit–check–revise 的环境任务**，与 coding agent 共享架构，但反馈信号比普通单元测试更硬。
2. **Lean 的价值不是「AI 不会错」，而是把错误推迟到一个极小可信内核**：Lean kernel 只检查给定形式命题是否由已接受声明和底层公理导出；它不保证形式命题捕捉了研究者真正想证明的自然语言定理，也不自动保证库中定义、公理选择、`sorry`、`native_decide` 或元编程没有绕开验证。
3. **11 月最系统的训练证据来自 daVinci-Prover**：其构造 **33.7B token agent-native mid-training corpus**，并用同一 harness 采集约 **36K** 成功 SFT 轨迹；在 Qwen3-8B 对照上，mid-training + SFT 相对仅 SFT 在 MiniF2F、FATE-M、ProofNet 平均提升 **13.7 分** [arXiv:2611.16433]。
4. **「交互分布」本身可以压过更多静态技能数据**：daVinci 消融中，8.4B token 的 agent-native 数据在 MiniF2F/FATE-M 上的增益大于 25.3B token 通用 theorem-proving skill 数据；二者合并最好。这说明证明 Agent 不仅要懂数学，还要学会在工具、文件、错误信息和预算构成的环境里行动。
5. **极简 coding harness 给专业化证明 Agent 祛魅**：mini-Lean-agent 只向模型暴露 bash，另设可信 evaluator；Gemini 3.8 Flash 在 Putnam 2025 上以每题 2 美元限制解出 7/12，对照 AxProverBase 为 4/12；Astra 基座下解出 12/12、平均每题 1.28 美元 [arXiv:2610.17331]。h1 也显示简单 agentic loop 加高效 Lean 接口可在匹配模型/算力下追平复杂工作流 [arXiv:2610.35962]。
6. **检索从词法相似走向依赖图**：LeanGraphSearch 用 Mathlib forward dependency 建图、多跳传播相关性并重排，在 MathlibQR 上 recall 最多比 LeanSearch v2 高 12%；接入迭代证明循环后，在 8/16/32 reflection turns 上 pass rate 相对朴素 prover 最多提高 40%，但相对 LeanSearch v2 最多只高约 10%，提示结构检索真实有效却不是免费飞跃 [arXiv:2610.22339]。
7. **验证反馈并非越多越好**：受控实验显示，把失败前作给模型看会诱发复制并降低成功率；附上对应 compiler diagnostic 可部分恢复，但在等 token 预算下，没有任何一种 one-step feedback 设置稳定优于「只给指令、独立重采样」，64 轮顺序修复也未胜出 [arXiv:2610.22698]。
8. **Lean 调用正在成为训练瓶颈，催生「学习验证器」**：一项工作用 4.84M 个带标签程序训练神经 Lean verdict/feedback 模型，在 68,932 个程序上预测 Lean 接受的准确率达 87.8%，H100 每秒处理 3.5 个候选，是 64-worker Lean 基线吞吐的 4.2 倍；混合奖励把 GRPO 训练步缩短约 31%，而 miniF2F pass@1 基本持平（62.2% vs 62.4%）[arXiv:2610.21881]。
9. **预算分配成为独立研究对象**：BudgetPV 在未解决子目标和强/中/弱异构 LLM solver 间动态分配计算，早期决定「哪个新子目标交给谁」，后期决定「哪些旧子目标值得追加预算」，在 Lean Workbook、miniF2F、ProofNet、PutnamBench 上以更少 LLM 生成计算解出同样数量子目标 [arXiv:2611.26906]。
10. **竞赛基准接近饱和，评测向真实代码验证和研究形式化迁移**：EasyProver 报告 669/672 PutnamBench、全部 6 个 IMO 2026 formalizations、597/600 NTP4VC 与全部 189 个 VERINA 任务；因此作者把 Rust 实现经 Aeneas 转 Lean，构造 Aegis：2,045 个差分验证 Rust–Lean 程序对、11,533 个候选规范，在 2,000 个分层样本上 30 分钟/题证明或反驳 52.7% [arXiv:2610.38174]。
11. **Anthropic 8 月 zeta 结果与 11 月 RH 传言必须严格区分**：官方和论文可核实的是「临界线上简单零点比例至少约三分之二（Montgomery–Taylor window 常数 0.6725）」，**不是证明黎曼猜想**；2026-11-20 Alpöge 的 4 页个人 remark 才声称完整 RH/GRH 已无假设 Lean 形式化。截至本报告核查，镜像 README 明确写明尚无独立 build/review，静态扫描不能替代 `lake build`、`#print axioms` 与独立 kernel replay。
12. **下一阶段的核心矛盾是「statement fidelity + research workflow」**：LeanTrail 将论文条目逐项对齐到 Lean 仓库，并用确定性传递依赖审计判定 Formalized/Partial/Missing；Lea 则把数学家放回分解与论证控制环中。形式化证明系统的终点不是「编译器亮绿灯」，而是可审计地证明 **正确的命题**、产生可复用的数学库，并让人能理解和复查。

---

## 1. 为什么是现在：Lean 成为数学 Agent 的「可执行真理接口」

### 1.1 自然语言推理、符号引擎与 LLM 的互补

自然语言数学推理的优点是抽象、联想和蓝图能力强，缺点是每一步都可能混入幻觉；传统 ITP（interactive theorem proving）要求人把定义、引理和 tactic 精确写给 proof assistant，可靠性高但成本巨大。LLM × Lean 的组合把两者接到一个闭环里：

- LLM 负责提出证明思路、选择引理、生成 tactic/term proof、解释错误和改写文件；
- Lean 负责类型检查、elaboration、tactic 执行和 kernel 验证；
- harness 负责文件系统、检索、并行尝试、历史压缩、预算控制、依赖安装和可信终止判定；
- 数学家负责形式化之前的概念选择、证明蓝图、statement review 与最终意义判断。

这与普通代码 Agent 的「写代码—跑测试—修复」相似，但有一个关键差别：Lean 的最终信号是一个经过极小逻辑内核检查的证明项，而不是一组可能不完备的单元测试。它更硬、更可复用，也更容易被误解为「绝对正确」。

### 1.2 四代技术演进

| 代际 | 时间 | 代表 | 模型动作 | 反馈/搜索 | 主要短板 |
|---|---|---|---|---|---|
| ① Tactic/premise 检索 | 2021–2023 | miniF2F、LeanDojo | 预测下一条 tactic 或相关 premise | 单步 proof state、best-first / beam | 长证明组合爆炸，强依赖 Lean 环境交互 |
| ② Whole-proof synthesis | 2024–2025 | DeepSeek-Prover、Goedel-Prover、ProofNet | 一次性生成完整 Lean proof | Pass@k、整证明修复、大规模合成数据 | 不懂库演化，错误定位粗，长程修复弱 |
| ③ 子目标/工具增强证明 | 2025 | DeepSeek-Prover-V2、LongCat-Flash-Prover、OProver | 分解子目标、调用 Lean/检索、多轮修复 | RL、TIR、verifier-guided refinement | harness 碎片化，训练轨迹与推理交互不一致 |
| ④ 长程 Proof Agent | 2026-10/11 | daVinci-Prover、mini-Lean-agent、h1、EasyProver、Lea | 在持久工作区中读写文件、管理上下文、路由模型、并行搜索 | 严格 kernel、依赖图、持久 proof graph、预算调度、证据审计 | statement fidelity、研究级库工程、成本与可复查性 |

第四代并不是抛弃整证明生成。实践中常常是 **整证明候选作为第一步，Agent 环境负责诊断、局部分解、检索和持久修复**。daVinci 论文把现有方法概括为 whole-proof generation、agentic proving、orchestrated systems 三类，并指出三者互补而非互斥 [arXiv:2611.16433]。

### 1.3 为什么 2026 年 10–11 月出现集群效应

截至 2026-11-24，arXiv 上 9 月以来与 Lean theorem proving/prover agent 直接相关的新工作明显密集，仅 10 月中旬到 11 月下旬就包括 daVinci-Prover、LeanDojo-v2、LeanGraphSearch、mini-Lean-agent、h1、BudgetPV、LeanContext、Lea、LeanTrail、神经 Lean feedback、ViaLean、EasyProver/Aegis、SkillEvoLean、CompCert4Lean、ProofCoder 等。背后有四个条件同时成熟：

1. **Mathlib/Lean 4 生态扩大**：研究级定理、编译器验证、物理/信息论形式化都有更大的可依赖库；
2. **coding agent harness 可迁移**：bash、文件编辑、检索、长上下文和 compaction 从软件工程迁移到 Lean；
3. **验证信号可规模化调用**：容器、Lake build cache、elaboration service 和并行 worker 使上千次验证成为训练基础设施；
4. **旧基准饱和**：MiniF2F/PutnamBench 头部成绩过高，社区被迫寻找更难、更真实、更难被污染的任务。

这也解释了为什么本知识库已有 AI Scientist、Coding Agents、Agentic RL、Test-Time Scaling 等报告，仍需要一篇独立的 Lean proof agent 报告：它不是「数学版 coding agent」这么简单，而是 **可机器检验证明、形式语言、数学知识图谱和研究工作流** 的交叉点。

---

## 2. 参考架构：Proof Agent = Model × Proof Harness × Lean Environment × Kernel Verifier

![architecture](diagrams/2-architecture.html)

### 2.1 四层架构

**① 模型层（Model）**：可以是通用前沿模型（Claude/Gemini/GPT 等）、开放代码模型、专用 prover（DeepSeek-Prover、Goedel-Prover、OProver、LongCat 等），也可以是强中弱异构 solver cascade。mini-Lean-agent 与 h1 的重要发现是：在高效接口与匹配预算下，通用模型/简单循环并不必然输给专用工作流；daVinci 则证明把 agent 轨迹做进 mid-training 后，小模型也能学会交互模式。

**② Proof harness 层**：这是 2026 年竞争最激烈的一层，典型职责包括：

- 工作区隔离：只读 target/Mathlib，可写 `scratch/`、`sketch/`；
- 文件工具：read/write/edit/glob/content search；
- Lean 工具：retrieve declaration、运行 focused check、完整 `lake build`；
- 反馈解析：goal、tactic state、error location、依赖与超时；
- 上下文治理：长历史压缩、当前 proof 保留、工具证据摘要；
- 搜索与预算：pass@k、best-first、MCTS、子目标队列、模型路由；
- 可信终止：无占位符、类型匹配原定理、无新增 axiom/`sorry`/`native_decide`；
- 审计：保存轨迹、命令、commit/toolchain、build log、axiom list。

**③ Lean 环境层**：包括 Lean toolchain、Lake 项目、Mathlib commit、oleans/cache、CPU worker、elaboration service、沙箱与网络隔离。Lean 检查可能很慢、会超时、会占大量内存；因此环境复用、增量构建和候选预筛成为实际能力的一部分。LeanDojo-v2 把仓库数据抽取、微调、proof search、自动补全和 LLM-assisted proving 统一进一个库，并提供 Lean4Code 轻量 IDE，正是在补这一层基础设施 [arXiv:2611.09048]。

**④ 可信验证层**：最终应由独立 evaluator 或 CI 执行，而不是相信模型自报。最低要求包括：固定 Lean/Mathlib 版本、从干净环境构建、检查目标 theorem 名称与类型、禁止 `sorry`/自定义 axiom/危险 `native_decide`、列出 `#print axioms`，研究级声明还需要 comparator、lean4checker/nanoda 等独立 kernel replay 与人工 statement review。

### 2.2 一个典型 edit–check–revise 循环

```text
原始 theorem statement
  → 复制到隔离工作区 scratch/solution.lean
  → 模型读取 statement / 本地项目 / Mathlib declaration
  → 生成整证明或子目标蓝图
  → file_edit / file_write
  → lean_verify 或 lake build
  → 解析 errors / goals / dependencies
  → retrieve 相关 lemma，或改写定义/拆分引理
  → 多轮 edit–check–revise
  → trusted evaluator 复核：命题匹配 + 无 sorry/axiom + kernel 通过
  → 保存可审计轨迹与构建日志
```

daVinci-Prover 的 harness 是这个循环的明确实例：输入定理逐字复制到 `scratch/solution.lean`；writable `scratch/` 保存候选与辅助文件，`sketch/` 保存可选分解草稿，read-only `target/` 提供 Lean/Mathlib 项目；每次 Lean 文件编辑自动触发验证，draft check 暴露局部 goals/diagnostics，placeholder-free candidate 才进入 strict verification；只有声明和 elaborated type 均匹配原定理时才算成功 [arXiv:2611.16433]。

### 2.3 七个关键设计变量

1. **动作空间**：只给 bash（mini-Lean-agent）vs 七个类型化工具（daVinci）vs IDE 专用接口（Lean4Code/Lea）；约束越强越易训练和审计，灵活 bash 更接近通用 coding agent。
2. **证明粒度**：whole-proof、tactic step、subgoal、lemma DAG、persistent proof-state graph。
3. **检索结构**：词法/语义检索、Mathlib declaration、forward dependency graph、blueprint、本地项目上下文。
4. **反馈暴露**：完整错误、局部 goal、只给诊断、不给失败前作、神经预测反馈；不同暴露方式会影响复制锚定与修复收益。
5. **搜索拓扑**：独立 resampling、顺序 repair、best-first、MCTS、递归 agents、异步并行 tactic probing。
6. **上下文与预算**：30 turns/200K context、memory compaction、按子目标分配强中弱模型、30 分钟/题墙钟预算。
7. **可信边界**：模型可见工具与最终 evaluator 必须分离；研究级项目还要把「论文条目是否被形式化」交给外部对齐审计。

### 2.4 与普通 Coding Agent 的三点本质差异

- **证明对象是数学命题，不只是可运行程序**：形式化错误可能在编译通过后仍然存在；
- **库依赖和陈述语义更脆弱**：Mathlib 定义、typeclass、隐式参数和 lemma 名称随版本变化；
- **成功条件更二元但证据链更长**：kernel 通过很硬，但是否证明了目标命题、是否新增公理、是否对应论文条目，需要额外审计。

---

## 3. 2026 年 10–11 月论文集群：七条技术支线

### 3.1 支线一：Agent-native mid-training，把 harness 轨迹前移到训练

daVinci-Prover 的核心论点是：交互式 prover 同时需要 **mathematical skill priors** 与 **agentic trajectories**。前者包括分解、搜索、自验证、修订等可复用数学技能；后者暴露真实工具调用、执行结果、中间 proof state 与 Lean feedback。其 33.7B token mid-training corpus 中，除 28.6B pre-replay 数据外，还包含 theorem decomposition 8.43B、proof revision 3.84B、proof search 3.45B、environment-aware agent trajectories 7.17B，以及 5.11B replay 数据 [arXiv:2611.16433]。

这条路线的重要性在于把 agentic RL/agent harness 中常见的「推理时才第一次见工具」问题前移：模型在 mid-training 阶段就见到文件编辑、检索、验证失败、修复和成功终止的分布。消融显示 8.4B agent 数据在 MiniF2F/FATE-M 上比 25.3B skill 数据增益更大，但二者合并最好，说明 **技能先验与交互分布互补而非替代**。

### 3.2 支线二：极简通用 coding-agent baseline 反向祛魅

mini-Lean-agent 故意只给模型一个模型可见工具：bash。模型必须自己用 bash 查看/编辑仓库、搜索本地库、调用 Lean、管理中间工作；最终 artifact 由独立可信 evaluator 验证。论文在 Putnam 2025 上报告：Gemini 3.8 Flash 在每题 2 美元限制下解出 7/12，而 AxProverBase 为 4/12；Astra 基座解出 12/12，平均每题 1.28 美元 [arXiv:2610.17331]。

h1 从另一角度提出 bitter-lesson 式问题：若简单 agentic loop 可随 test-time compute 缩放，为什么还需要人工设计的分解/编排工作流？其结论不是「简单永远赢」，而是 **简单性不够，高效 Lean 接口决定成本和 solve rate**；在 prescribing workflow 之前，应先用高效执行反馈评估前沿模型 [arXiv:2610.35962]。

这对评估纪律很重要：许多「专用 prover agent」收益可能来自更强基座、更多预算或更快反馈，而不是 agent 架构本身。未来论文至少要报告模型版本、工具接口、每轮延迟、token/美元预算、采样数、超时和 evaluator。

### 3.3 支线三：图检索、上下文分离与结构化数学资源

LeanGraphSearch 不再只按目标定理字面相似度找 lemma，而是从 Mathlib forward dependencies 构图：每个 declaration 链接其依赖的 premises；先语义匹配种子节点，再用图排序把相关性传播到依赖，最后对扩展候选 rerank。它在 MathlibQR recall 最多提升 12%，在 MathlibMPR 覆盖更多完整标注 proof route；接入 Lean feedback 驱动的迭代循环后，相对 vanilla prover 最多提升 40% pass rate，相对强检索基线 LeanSearch v2 最多约 10% [arXiv:2610.22339]。

LeanContext 则把输入资源拆成 Mathematical Context（完整前置数学声明）与 Environment Context（本地 source commands），构造 129,826 个 whole-proof generation 问题和四种对齐输入视图。其结论是：训练中包含 Mathematical Context 时，target-selected declarations 相比可比替代声明的优势更大；最终输入审计还能发现目标引用但遗漏的声明，在 2,000 个目标上把 LLaDA/Llama 的 Pass@32 分别提高 1.40/1.70 个百分点 [arXiv:2611.08277]。

这两项工作共同说明：数学检索不是普通 RAG。真正有用的是 **依赖方向、证明路线、局部形式环境与目标引用闭包**。

### 3.4 支线四：反馈学习、修复偏差与验证服务化

《Repair, Retry, and the Cost of Hindsight》对 verifier-guided self-repair 做了受控 one-step 实验：固定前一次失败，变化是否展示失败 proof、compiler error 是否对应这次失败、retry 指令如何写。结果出现两个相反效应：展示失败前作会降低成功并显著增加复制；给 Qwen 附上对应诊断可恢复损失；但若没有失败前作，正确诊断相对错误诊断没有稳定优势。最终，在等 token 预算下，测试条件没有稳定优于 instruction-only resampling，64 轮顺序 repair 也没有胜出 [arXiv:2610.22698]。

这与长程 agent 中的「锚定/上下文污染」一致：错误证明会占据模型注意力，hindsight 不是免费奖励。工程上的启发是：

- 保留错误诊断时，应弱化或隔离失败前作；
- 多候选独立采样可能比在一个坏分支上反复修补更划算；
- repair 必须与 resampling 在相同 token/墙钟预算下比较；
- 不要把「模型看起来在反思」当作有效修复。

另一方面，Lean 验证慢且昂贵。《Learning Lean Feedback》训练神经 evaluator 预测 verdict 与 compiler feedback，两阶段 evaluator 在 68,932 个程序上达到 87.8% 接受预测准确率、H100 3.5 candidates/s、4.2× 于 64-worker Lean 基线；混合奖励使 GRPO step 缩短约 31%，miniF2F pass@1 仅从 62.4% 到 62.2%，pass@32 反而 71.3% 到 72.4% [arXiv:2610.21881]。这类似把编译器变成可学习的快速预筛器，但最终奖励仍应由真 Lean 把关。

### 3.5 支线五：持久 proof graph 与符号搜索再发现

ViaLean 将符号推理组织为持久 proof-state graph 的有界探索：保留互补推理模式的覆盖、合并语义等价 goals、保存已验证中间结构，并在提交 transition 前观察短 symbolic futures。其无模型配置在完整 miniF2F test split 上达到 122/244（50.0% pass@1）[arXiv:2610.04275]。

这提醒社区：神经模型之外，proof-space 的数据结构仍贡献巨大能力。持久图天然适合 neural–symbolic agent：神经策略在已验证区域和中间对象上规划，Lean 持续扩展并验证局部 proof space，避免每轮重新生成所有上下文。

### 3.6 支线六：预算感知异构 solver 与递归 agent 系统

BudgetPV 把 theorem proving 明确建模成未解决子目标上的计算分配问题。系统有强但贵、中等、便宜但弱三类 LLM solver；cross-solver predictor 为每个未试子目标选择 solver，随着验证返回更新分配。早期阶段用 class-weighted cross-entropy 提升少数强 solver 的分配，后期对已尝试子目标用普通 CE 获得更好校准概率 [arXiv:2611.26906]。

EasyProver 则走递归 agent + 异步搜索路线：isolated contexts、parallel tactic probing、elastic elaboration service；不额外训练，直接用现成前沿模型，报告 669/672 PutnamBench、6/6 IMO 2026 formalizations、597/600 NTP4VC、189/189 VERINA proof/refutation。由于这些基准接近饱和，论文又引入 Aegis，把竞赛编程题转成真实 Rust 实现上的更难 Lean 验证任务 [arXiv:2610.38174]。

### 3.7 支线七：数学家工作流、论文对齐与可信声明

Lea 的定位不是「全自动数学家」，而是 mathematician-controlled formalization backbone：数学家保留对分解和论证建立方式的高层控制，Agent 承担 Lean 工作区、检索和证明实现 [arXiv:2611.08849]。LeanTrail 则回答「仓库编译了，但论文到底形式化了多少」：对 paper items（definitions/lemmas/theorems）做候选匹配，LLM 只在候选中判断 statement correspondence，proof completeness 由确定性传递依赖审计给出，五种覆盖状态都有可检查证据；在 98 个条目、三个 Lean 项目上，Gemini 3.8 Flash/GPT-6 Sol 的状态准确率为 91.8%/92.5% [arXiv:2610.35926]。

这代表评测从「单个 theorem benchmark」走向「研究项目管理」：blueprint、论文条目、形式定义、证明依赖、未覆盖任务队列和人类审阅共同构成一个长期工程。

---

## 4. 深度拆解 daVinci-Prover：agent-native mid-training 如何把交互轨迹变成训练数据

### 4.1 数据配方：技能先验 × 环境原生轨迹

daVinci-Prover 的训练数据分两层：

1. **Theorem-proving skill priors**：问题分解、证明搜索、自验证、证明修订、自然语言推理与评判等静态文档；
2. **Verifier-grounded agentic trajectories**：模型在真实 harness 中调用文件、检索和 Lean 验证工具，留下从失败到成功或被严格过滤的轨迹。

论文最终构造 33.7B token mid-training corpus。表 1 的类别统计显示：pre-replay 数据 28.6B，其中 theorem decomposition 8.43B、environment-aware agent trajectories 7.17B、proof search 3.45B、proof revision 3.84B、self-verification 5.70B；另有 5.11B replay 数据。每个完整逻辑轨迹在 32K token 自然边界内语义切块，重放时同一父样本的所有 chunk 一起选择，以保持轨迹完整性 [arXiv:2611.16433]。

SFT 数据则来自 harness rollout：从 Goedel-LM/RL_dataset_V2 约 99K 个未验证问题采样，用 DeepSeek-V4-Flash-0731 在最多 30 turns、200 tool calls 内交互；保留成功、高质量、不少于 5 turns、且适合 144K context 的轨迹，最终约 36K 条，覆盖代数、数论、几何、分析、组合、拓扑、概率统计、线性代数、抽象代数、逻辑集合论等领域。

### 4.2 Harness：七个工具、三类目录和严格成功条件

daVinci 刻意不把 bash/Python 暴露给 Agent，而是使用七个类型化工具：

| 工具 | 类别 | 作用 |
|---|---|---|
| `file_read` | File | 读取工作区文件或行范围 |
| `file_write` | Edit | 写入完整工作区文件 |
| `file_edit` | Edit | 替换文本片段或行范围 |
| `file_search` | Search | 按 glob 找文件 |
| `content_search` | Search | 文件内容文本/正则搜索 |
| `lean_retrieve` | Retrieval | 检索相关 Mathlib declarations |
| `lean_verify` | Verification | 检查 Lean 代码或 scratch 文件 |

工作区分为：可写 `scratch/`（候选证明与辅助文件）、可写 `sketch/`（可选引理分解草稿）、只读 `target/`（用于验证的 Lean/Mathlib 项目）。这种权限边界非常关键：模型不能随意改写依赖库或验证器，只能在隔离工作区中修改自己的证明。

成功不是「模型说完成」，而是同时满足：strict Lean verification 通过；候选无占位符；最终 declaration 与 elaborated type 匹配原始 theorem；评估拒绝新增 axioms、local instances 和 `native_decide` 等可能绕过验证的路径。

### 4.3 主要结果：交互 harness 与 mid-training 都有独立贡献

论文在 Lean v4.26、固定 Mathlib commit、200K context、最多 30 interactions、temperature 1.0 下评估 MiniF2F、MathOlympiadBench、ProofNet、ProverBench、PutnamBench 以及 FATE-M/FATE-H。

- DeepSeek-V4-Flash-0731 + daVinci harness（pass@8）在 MathOlympiad、MiniF2F、ProofNet、ProverBench、Putnam 上分别为 52.2、95.9、56.5、68.9、39.7，超过表中多个 whole-proof pass@32 公开模型；
- Qwen3.5-9B：Base+SFT 到 Midtrain+SFT 在 MathOlympiad 32.3→35.3、MiniF2F 92.6→93.9、ProofNet 51.1→52.7、ProverBench 66.2→66.5、Putnam 22.3→24.9；
- Qwen3.5-35B-A3B：Midtrain+SFT 在 MiniF2F 94.3、ProofNet 53.8、ProverBench 67.1、Putnam 26.5；
- harness 消融中，Mathlib retrieval 对难题增益更大：DeepSeek-V4-Flash 的 FATE-H 19.0→29.0、Putnam 18.9→22.8；Qwen3.6-35B-A3B 的 FATE-M 48.7→57.3。

需要强调：表 2 中带 `†` 的对照分数并非作者按同一协议复测，pass@8 与其他系统 pass@32、scaffold、模型版本也不完全可比。可信结论是 **在其实验协议内**，agent harness 与 mid-training 均显示正向作用，而不是可把表中数字直接当作统一榜单。

### 4.4 消融：8.4B agent 数据为什么能赢 25.3B skill 数据

Qwen3.5-9B 数据组件消融：

| 组件 | token | MiniF2F | FATE-M | ProofNet |
|---|---:|---:|---:|---:|
| Base | – | 87.4 | 88.4 | 42.9 |
| skill data | 25.3B | 87.8 | 89.8 | 43.6 |
| agent-native data | 8.4B | 88.8 | 92.2 | 43.5 |
| skill + agent | 33.7B | 90.1 | 93.3 | 44.5 |

作者的解释是分布对齐：agent-native 数据让模型见到与推理时相同的 interaction primitives，弥合静态 next-token training 与 interactive proving 的差距；skill data 则强化可复用数学推理。二者合并最好，反对「只要更多数学语料」或「只要工具轨迹」的单因素叙事。

数据规模曲线还显示，大量收益在前 15B token 已出现：miniF2F/FATE-M 相对 base 分别提升 3.96/11.11 分，后续增益递减。这对训练预算很重要：agent-native 数据的质量、结构和 replay 配比，可能比单纯堆 65B token 更关键。

### 4.5 Memory compaction：长程证明的上下文治理

当 context 达到 200K token，daVinci 用无模型压缩：用确定性抽取的工具证据替换旧交互，同时保留原始 theorem、当前 Lean proof 和最近交互；最多压缩 8 次。结果显著：

| 模型 | MiniF2F 无/有压缩 | FATE-M 无/有 | FATE-H 无/有 |
|---|---:|---:|---:|
| 9B midtrain | 90.1 / 97.1 | 93.3 / 96.7 | 16.7 / 28.0 |
| 35B midtrain | 90.1 / 97.1 | 93.7 / 97.3 | 16.3 / 42.0 |

FATE-H 的巨大增益说明：难证明不是单轮推理题，而是长程环境任务。若上下文治理丢失目标、当前证明或关键诊断，大模型容量无法发挥；反之，好的 compaction 能释放更大模型优势。这与知识库中 context-engineering、long-horizon agents 的结论高度一致。

### 4.6 成本与复现：把 GPU-hour 和 CPU 验证服务写清楚

论文披露教师部署使用 48 张 H200 约 20 天，服务同时承担 mid-training 与 SFT 数据合成，分配口径为 23,040 H200 GPU-hours，包含失败尝试、丢弃生成和空闲；Lean 验证 CPU 服务约 8 个 worker、每个 20 cores/80GB，同期约 76,800 CPU core-hours。按作者查询的 RunPod H200 价格 5.29/6.35 美元/GPU-hour，GPU 租金等价约 12.2 万–14.6 万美元，不含 CPU、存储等费用。

这种披露值得肯定：proof agent 的能力分数必须与教师模型、失败率、验证 CPU、墙钟时间和云租金一起解释，否则单个 pass rate 没有工程意义。

---

## 5. 推理时搜索：从重采样到持久证明空间、图检索与预算路由

### 5.1 三种搜索对象：tactic、proof、subgoal

早期神经定理证明主要搜索下一条 tactic；whole-proof 模型把搜索对象提升为完整证明；Agent 时代则同时搜索：

- **证明候选**：多个整证明或修复分支；
- **子目标图**：把难题拆成可独立验证的 lemmas；
- **资源路径**：使用哪些 Mathlib lemmas、本地定义和辅助引理；
- **模型/预算路径**：便宜模型先试，强模型攻坚，失败子目标再分配；
- **上下文路径**：何时放弃旧分支、压缩历史、切换工作区。

因此 pass@k 的含义正在变化。传统 Pass@32 可能是 32 次独立采样；Agent 的 pass@8 可能包含每次 8 个候选、每候选 30 轮、200 次工具调用、检索和多次 Lean verify。二者不能只看 k 比较成本。

### 5.2 独立重采样 vs 顺序修复

verifier feedback 论文给出的反直觉结果，是当前最重要的搜索设计警告之一：失败证明本身会污染下一次尝试。作者在困难 MiniF2F 问题上控制前序失败、诊断和指令，发现失败前作会降低成功率并诱发复制；正确 compiler diagnostic 能在 Qwen 上恢复部分损失，但没有一种 tested one-step feedback 设置稳定超过 instruction-only resampling，64 轮 sequential repair 在等 token 预算下也没有胜出 [arXiv:2610.22698]。

这不是说编译器反馈无用，而是要求区分两种反馈：

1. **可执行诊断信息**：错误类型、位置、未解析名称、类型不匹配、剩余 goal，可能帮助重新规划；
2. **失败文本锚定**：把整段坏 proof 放在上下文里，可能让模型修补一个错误路线，而非搜索更好路线。

实践上可采用「错误摘要 + 干净新候选」「分支级 best-first」「限制失败 proof 片段」「repair/resample 自适应切换」，并在相同 token、Lean 调用和墙钟预算下评估。

### 5.3 图检索：把 Mathlib 当作依赖网络而非文档袋

LeanGraphSearch 的机制可概括为四步：

```text
declaration nodes（def/theorem/lemma）
  → forward dependency edges（当前声明依赖哪些 premises）
  → semantic seed match（目标/中间步骤命中相关声明）
  → graph ranking（相关性沿依赖链传播）
  → rerank against original query
  → 注入 iterative proving loop
```

它解决的是 lexical retrieval 的典型盲区：关键支撑 lemma 与目标定理用词不相似，却在相关问题证明路径中反复出现。论文报告 MathlibQR recall 最多 +12%，MathlibMPR 完整 proof route 覆盖额外 3.7% groups；端到端证明中，相对 vanilla prover 在 8/16/32 reflection turns 最多 +40%，相对 LeanSearch v2 最多 +10% [arXiv:2610.22339]。

「相对强基线只 +10%」并不削弱意义：证明系统的增益通常经过检索、生成、验证多层衰减。真正值得关注的是它把 Mathlib 的依赖结构变成一等搜索状态。

### 5.4 Persistent proof-state graph

ViaLean 把搜索状态本身持久化：合并语义等价 goals、保留 verified intermediate structure、在多个推理模式间维持覆盖、用短 symbolic futures 预判 transition。它的模型无关配置在完整 miniF2F test 上 122/244（50.0% pass@1），说明经典符号搜索并未被 LLM 耗尽 [arXiv:2610.04275]。

持久图对长程 proof agent 有三个价值：

- **避免重复证明**：已验证子树可复用；
- **支持并行探索**：多个 worker 在同一 proof graph 上扩展；
- **提供可审计中间产物**：不是一段最终文本，而是一组 kernel 已接受的局部对象。

### 5.5 异构 solver 与预算路由

BudgetPV 的关键思想是：不同子目标难度不同，强模型不应平摊到所有目标。系统在两类时间点做决策：

- **冷启动分配**：未尝试子目标交给强/中/弱哪类 solver；class-weighted loss 防止强 solver 样本少导致预测器总选便宜模型；
- **追加预算分配**：已有失败历史后，哪些子目标值得继续投钱；普通 CE 给出更校准概率。

随着 Lean verify 返回，子目标状态改变，分配问题动态重解 [arXiv:2611.26906]。这与 coding agents 中的 timeout cascade、大小模型路由本质相同，但形式证明的优势是反馈更可靠，适合训练预算预测器。

---

## 6. 验证器不是金字招牌：Lean 通过之后还剩什么没有保证

![verification](diagrams/3-verification-stack.html)

### 6.1 Lean kernel 到底保证什么

在可信工具链、无 `sorry`、无自定义危险 axiom、声明确为目标命题的前提下，Lean kernel 保证：该证明项按 Lean 的底层逻辑和已接受定义/定理推导出目标类型。这是极强的机器保证，也是形式化相对自然语言论证的核心价值。

但这个保证有边界：

1. **Statement fidelity**：形式命题可能没有表达自然语言论文真正声称的内容；
2. **Definition fidelity**：定义可能太弱、太强、漏掉条件或编码了错误对象；
3. **Axiom hygiene**：自定义 axiom、`sorryAx`、`native_decide`、unsafe/extern/metaprogramming 可能绕开常规保证；
4. **工具链可信**：Lean、插件、导出器、独立 checker、Mathlib 本身也可能有 bug；
5. **研究贡献判断**：证明一个已 known/weakened/auxiliary theorem 不等于新数学发现；
6. **可理解性**：17M 行机器生成证明即使编译，也未必让人类理解论证。

2026 综述《From Solvers to Research》反复强调这一区分：checking a formal proof does not by itself establish that it captures the intended problem or makes a new mathematical contribution [arXiv:2607.07779]。

### 6.2 六层证据栈

一个研究级 Lean 声明至少应经过六层证据检查：

| 层级 | 问题 | 典型证据 |
|---|---|---|
| ① 构建 | 固定工具链下能否从零编译？ | `lake build` 日志、toolchain、Mathlib commit、机器规格 |
| ② 命题 | theorem 类型是否就是目标陈述？ | `Statements.lean`、人工评审、与论文/blueprint 对齐 |
| ③ 公理 | 是否依赖 `sorry`/自定义 axiom/危险机制？ | `#print axioms`、静态扫描、unsafe/extern 审计 |
| ④ 独立内核 | 是否只依赖 Lean 标准公理且可被外部 checker 重放？ | lean4checker、nanoda、comparator、lean4export |
| ⑤ 论文覆盖 | 源论文的定义/引理/定理是否逐项覆盖？ | LeanTrail 式 item alignment、依赖闭包、Formalized/Partial/Missing |
| ⑥ 数学共同体 | 结果是否新、正确、重要、可理解？ | 专家评审、期刊/会议、公开复现、简化证明与讲解 |

Lean 通过只覆盖前 3–4 层的一部分，不能自动覆盖后两层。

### 6.3 LeanTrail：把「编译通过」拆成论文条目覆盖状态

LeanTrail 的设计体现了 statement fidelity 审计的方向：先从论文抽取 definitions、lemmas、theorems；确定性检索在 Lean 仓库和 blueprint 中提出候选对应；LLM 只在候选内判断 statement-level correspondence；证明完整性由模型不可接触的确定性 transitive dependency audit 决定。最终给每个 paper item 一个有证据的覆盖状态（如 Formalized 到 Missing）。在 98 个条目上，Gemini 3.8 Flash/GPT-6 Sol 三运行状态准确率为 91.8%/92.5%，96–97/98 个状态跨运行一致 [arXiv:2610.35926]。

它的意义不只是打分，更是把未覆盖条目自动变成 formalization agent 的任务队列，并把规范锚定在源论文而非编译器输出上。

### 6.4 形式化代码的分布异常也值得审计

Lean Census 比较两个人写和四个 AI 生成 Lean 库与 Mathlib 的简单统计分布，发现 AI 生成库有更多 inline claims/theorem、更长证明、更少 instances、更多 private declarations [arXiv:2611.28430]。这不能直接说明错误，但提示 AI 形式化可能采用不同工程风格：更冗长、更依赖局部断言、复用/抽象更少。对于百万行级项目，人类可维护性和库质量会成为独立问题。

### 6.5 从数学证明到软件验证：硬反馈也会遇到规范问题

EasyProver/Aegis 的方向说明 Lean Agent 正从竞赛数学进入真实软件验证：先写安全 Rust，用 Aeneas 转 Lean，生成规范，再对冻结 statement 给 kernel-checked proof/refutation。它在 2,000 个分层 statement 上 30 分钟预算证明或反驳 1,054 个（52.7%）[arXiv:2610.38174]。ProofCoder 则面向自动软件验证中的连续推理 [arXiv:2611.14106]。

但软件验证同样面对「规范是否表达需求」的问题。形式验证能证明实现满足规范，却不能证明规范本身完整；这与 coding agent 报告中的 verifier gaming 形成呼应：越硬的验证器越值得信赖，越要审计它验证的对象是否正确。

---

## 7. 基准地图与饱和信号：MiniF2F 之后考什么

### 7.1 基准谱系

| 基准/资源 | 首次发布/论文 | 规模与对象 | 主要用途 | 饱和/风险 |
|---|---|---|---|---|
| miniF2F | [arXiv:2109.00110] | 244 个高中竞赛级跨系统题 | 早期统一评测 | 2026 头部已 90%+，接近饱和，污染需审计 |
| LeanDojo | [arXiv:2306.15626] | Lean 仓库抽取、premise retrieval、交互证明 | 数据/工具基础设施 | Lean 3/4 与库版本迁移 |
| ProofNet | [arXiv:2302.12433] | 186 个本科级定理，autoformalization + proof | 本科数学与形式化 | 规模较小 |
| Lean Workbook | [arXiv:2406.03847] | 从自然语言数学题形式化的大规模 Lean 题集 | 大规模训练/评测 | 题目难度与来源分布 |
| PutnamBench | [arXiv:2407.11214] | Putnam 竞赛题，多证明助手 | 高难竞赛题 | 2025/2026 子集被多个系统报满 |
| DeepSeek-Prover 数据/模型 | [arXiv:2405.14333] | 大规模合成 Lean 证明数据 | whole-proof 生成代表 | 数据污染与版本固定 |
| Goedel-Prover | [arXiv:2502.07640] | 开放权重 frontier prover | 整证明 SOTA 线 | 自报/协议差异 |
| DeepSeek-Prover-V2 | [arXiv:2504.21801] | RL for subgoal decomposition | 子目标分解 | 与 agent 轨迹边界 |
| FATE-M/H | daVinci 引用 [2611.16433] | 教材题与高难抽象/交换代数 | 难度分层 | H 仍显著困难 |
| Lean-IMO-Bench | [arXiv:2606.03303] | IMO-style 短陈述、非常规多步题 | 抗饱和竞赛评测 | LEAP 作者自建，需独立复测 |
| Aegis | [arXiv:2610.38174] | 2,045 Rust–Lean 对、11,533 候选规范 | 真实代码验证 | 规范生成质量、翻译链可信 |

### 7.2 饱和的三个信号

第一，**绝对分数过高**：daVinci 表中 MiniF2F 多个系统超过 90%，memory compaction 后 97.1%；EasyProver 报告 PutnamBench 669/672。头部基准的区分度正在下降。

第二，**pass@k 与预算不可比**：pass@1、pass@8、pass@32 的采样数、每样本轮数、工具调用、模型成本完全不同。旧基准若不报告总 token、Lean calls、wall-clock 和美元成本，就难以指导工程选型。

第三，**训练/评测污染审计成为刚需**：daVinci 在去污染前发现 29/2,137 个评估问题与其 mid-training corpus 有确认重叠（1.36%），其中 miniF2F 16/244；作者删除整个逻辑父样本及 replay copies，并披露最多涉及 11.55M token（0.03427%）。这种披露应成为标准，而不是例外。

### 7.3 下一代评测的六个方向

1. **研究项目而非孤立题**：论文条目覆盖率、blueprint 对齐、跨文件依赖、可维护性；
2. **真实软件验证义务**：fixed-width arithmetic、显式错误、循环、cast、functionalized mutation；
3. **统一预算口径**：token、GPU/CPU hour、Lean call、超时、峰值内存、美元/题；
4. **独立复测与固定环境**：同一 Lean/Mathlib commit、干净容器、从源码 build；
5. **statement fidelity 审计**：LLM 判断必须受候选约束，完整性由确定性依赖审计；
6. **人类协同与可控性**：数学家能否干预分解、理解证明、复用库、接手项目。

---

## 8. 黎曼/Zeta 事件审计：67.2% 下界、费马形式化与 11 月 RH 声明必须分开

![evidence](diagrams/4-evidence-ladder.html)

### 8.1 2026-08：可核实的是 zeta zeros 下界，不是 RH 完整证明

Anthropic 官方页面《Improving the proportion of zeta zeros on the critical line》（2026-08-10，论文 2026-08-13 更新）记载：一个未公开发布的 research Claude 将临界线上 zeta zeros 比例的已证明下界提高到 **67.2%**（论文 arXiv:2608.13637 的精确表述为：至少三分之二的非平凡零点计重数是简单且位于临界线上；使用 Montgomery–Taylor window 时常数为 0.6725；至少六分之五互异）。官方明确表示：**这不是证明黎曼猜想**，且这些技术不太可能直接导向完整 RH 证明。

过程层面，官方称两个 Claude Code sessions 产生 31M output tokens；先尝试约 650 个想法均失败，随后协调约 60 个 subagents（2 个 idea developers、13 个 contributors、约 30 个失败探索、13 个 validators、2 个 writers），运行 2,400 个 shell commands、数百个 Python 脚本、查阅 54 篇 arXiv，并做独立重证。Anthropic 数学家 Levent Alpöge、Ralph Furman 验证，外部 Brian Conrey、Dan Goldston 做短期审阅；Lean 形式化发布在 `anthropics/zeta-23-lean`（仓库根 README 显示项目名 `zeta23`，论文为 Alpöge–Furman arXiv:2608.13637），并通过 comparator。限制同样明确：未经期刊同行评审、研究模型未公开、权重未发布、原始运行不可由外部完全复现。

### 8.2 2026-09：费马大定理是「形式化已有证明」，不是新证明

本知识库 AI Scientist 报告已审计过 Anthropic 的费马大定理 Lean 项目：准确表述是 **把 Wiles 等人的已有证明形式化为 Lean 4**，不是 Claude 重新证明费马大定理。其价值在超大规模形式化工程、约千万行级 Lean 代码、数万中间定理和长程 agent 协作，而不是宣布一个新数学定理。这个区分对 11 月 RH 传言同样关键：「已有深刻定理被形式化」与「发现并形式化一个新的完整证明」是两类证据。

### 8.3 2026-11-20：完整 RH/GRH 声称目前只能写作「claim」

2026-11-20，Levent Alpöge 在个人站点发布 4 页 `remark.pdf`，第一页写道：「I believe I have, working with Claude, discovered a proof of the Riemann Hypothesis」，并称方法可推广到 Generalized Riemann Hypothesis、未来可能扩展到 Extended RH；脚注链接 alpo.ge 的 14 个分卷 Lean tar.gz。文档还称形式化已完成、没有假设，并提到一个 250,000+ 页的巨大不可读文档，最终决定只发布 Lean。

本报告已下载并解析该 PDF（TeX Live 2026 生成，CreationDate 为 2026-11-20T12:52:48Z），确认上述声称来自作者个人 announcement，而非期刊论文或 Anthropic 官方 RH 成果页。文档是个人叙述和粗略时间线，**没有完整传统证明文稿**。

一个第三方镜像 `CocoSgt/riemann-hypothesis-lean` 的 README 声称其为 Alpöge 发布代码的未修改镜像，并列出：约 175,187 个 `.lean` 文件、约 17.4M 行、约 1.3GB checkout；目标语句使用 Mathlib 自身的 `RiemannHypothesis` 定义；工具链 Lean `v4.33.1`、Mathlib commit `0df444a360eaa60ab8c11dca51a86af692955474`；静态扫描称 `sorry`/`admit`/axiom declarations/`native_decide`/unsafe/extern/opaque 均为 0。该 README 同时明确警告：**截至镜像时没有独立 build 或 review，应被视为 claimed proof，直到完成编译和检查**。

因此，截至 2026-11-24，本报告采用如下审慎口径：

- 可以确认：Alpöge 个人宣布完整 RH/GRH 证明及 Lean 代码包存在；镜像给出了构建和审计步骤；
- 不能确认：该证明已独立编译通过、只依赖 Lean 标准公理、目标定义无误、数学论证正确或已被专家/共同体接受；
- 特别不能把 8 月官方 67.2% 下界项目误写成「Anthropic 证明 RH」；
- 也不能因为代码巨大、零 `sorry` 静态扫描或 Claude 参与，就跳过 `lake build Main`、`#print axioms`、独立 kernel replay、statement review 和专家评审。

镜像建议的复查流程包括：固定工具链与 Mathlib commit；`lake exe cache get`；先 build `Statements` 再 build `Main`；记录时间和峰值内存；对五个 head theorems 执行 `#print axioms`，期望只出现 `propext`、`Classical.choice`、`Quot.sound`；必要时用 lean4checker 等独立检查器重放；从 `Supplements/Kernels/MainTheorems.lean` 向下追踪证明项。对于 17M 行项目，这显然不是媒体转发后立即能完成的验证。

### 8.4 事件给 Proof Agent 领域的三点启示

第一，**机器可检查不等于已被共同体检查**。Lean 代码提供了比自然语言强得多的机器复查对象，但 17M 行的构建本身仍需要时间、算力和独立日志。

第二，**「无 sorry」只是入口，不是终点**。还要查定义、公理、元编程、unsafe/extern、工具链、Mathlib commit、目标 theorem 名称、证明依赖闭包和独立 kernel。

第三，**人类数学家的理解和简化是研究价值的一部分**。Alpöge 自己在 remark 中也预期论证会被大幅简化。即使未来 build 通过，首个巨型形式证明也只是研究流程的开始，而非结束。

---

## 9. 开放问题与工程落地 Checklist

### 9.1 十个开放问题

1. **如何低成本保证 statement fidelity**：自然语言论文、blueprint、Lean statement 之间的自动对齐仍需 LLM 判断，如何把错误率压到工程可用？
2. **反馈如何给才不锚定坏分支**：错误诊断有帮助，失败 proof 有污染；怎样动态决定 clean resample、局部 repair 还是切换子目标？
3. **Lean 验证服务如何 scale**：CPU elaboration、超时、缓存、隔离和 GPU 神经预筛如何组合，最终奖励如何防 hack？
4. **持久 proof graph 与 LLM 规划如何接口**：语义 goal merge、证明项复用、分支权限和冲突合并尚缺标准。
5. **agent-native mid-training 能否推广到 Rocq/Isabelle/软件验证**：交互轨迹是否跨证明助手迁移？
6. **预算预测器会不会被难度分布变化击穿**：异构 solver cascade 如何避免强模型欠投或小模型空转？
7. **如何评价研究级形式化项目**：行数、文件数、编译时间、论文覆盖率、库质量、人类可读性如何加权？
8. **AI 生成 Lean 的工程风格问题**：更长证明、更多 inline claims、更少 instances 是否降低 Mathlib 合入质量和可维护性？
9. **可信工具链治理**：插件、macro/elab、unsafe/extern、自定义 axiom、Mathlib 依赖如何做供应链安全？
10. **人机分工与署名**：模型提出关键步骤时，数学家如何保持理解、责任和可解释性？

### 9.2 构建 Proof Agent 的 18 条 Checklist

**环境与权限**

1. 每个 episode 使用隔离 workspace，target/Mathlib 只读，agent 只能写 scratch/sketch；
2. 固定 Lean toolchain、Mathlib commit、Lake manifest 和系统镜像；
3. 最终 build 由独立 evaluator/CI 在干净环境执行，不信任 agent 自报；
4. 记录全部工具调用、文件 diff、stdout/stderr、耗时、峰值内存和模型版本；
5. 默认断网或限制网络，防止依赖与脚本在验证时变化。

**验证与审计**

6. 禁止 `sorry`、自定义 axiom、未审 `native_decide`、unsafe/extern/opaque 捷径；
7. 对 headline theorems 运行 `#print axioms`，研究级结果只接受白名单基础公理；
8. 检查 theorem 名称与 elaborated type 是否逐字匹配目标命题；
9. 大型项目使用 comparator/lean4checker/nanoda 等独立 kernel replay；
10. 论文级项目按 definitions/lemmas/theorems 做 blueprint 与依赖闭包审计。

**Agent 循环**

11. 优先提供少而清晰的工具，避免让模型同时管理复杂 shell 状态；
12. 反馈中保留结构化错误和当前 goals，谨慎塞入整段失败 proof；
13. 同一预算下同时比较 sequential repair 与独立 resampling；
14. 检索同时使用语义种子和 Mathlib 依赖图，而非只做文本 RAG；
15. 长上下文必须保留原 theorem、当前 proof、最近诊断和关键已证引理；
16. 对不同子目标使用异构 solver 时，报告强中弱模型调用比例和每目标成本。

**评测与发布**

17. 报 pass@k 时同时报 k、每候选最大轮数/工具调用/token、Lean calls、墙钟、美元、CPU/GPU 配置；
18. 发布结果时同时发布 toolchain、commit、build log、axiom list、statement review 状态和「是否独立复现」标签。

---

## 10. 参考文献

### 10.1 2026 核心论文（编号、标题、日期经 arXiv API/摘要页核实）

1. daVinci-Prover: Agent-Native Mid-Training for Formal Theorem Proving. arXiv:2611.16433, 2026-11-12. https://arxiv.org/abs/2611.16433
2. LeanDojo-v2: A Comprehensive Library for AI-Assisted Theorem Proving in Lean. arXiv:2611.09048, 2026-11-06. https://arxiv.org/abs/2611.09048
3. Lean Graph Search for Formal Theorem Proving. arXiv:2610.22339, 2026-10-15. https://arxiv.org/abs/2610.22339
4. Do Theorem Provers Need Theorem-Proving Agents? mini-Lean-agent: A Coding-Agent Baseline for Lean. arXiv:2610.17331, 2026-10-12. https://arxiv.org/abs/2610.17331
5. Budget-Aware Predict-and-Verify Theorem Proving with Heterogeneous LLM Solvers. arXiv:2611.26906, 2026-11-19. https://arxiv.org/abs/2611.26906
6. LEAP: Supercharging LLMs for Formal Mathematics with Agentic Frameworks. arXiv:2606.03303, 2026-06-02 (v3 2026-11-12). https://arxiv.org/abs/2606.03303
7. From Solvers to Research: Large Language Model-Driven Formal Mathematics at the Research Frontier. arXiv:2607.07779, 2026-07-08 (v4). https://arxiv.org/abs/2607.07779
8. h1: A Taste of the Bitter Lesson in Automated Theorem Proving. arXiv:2610.35962, 2026-10-25. https://arxiv.org/abs/2610.35962
9. Repair, Retry, and the Cost of Hindsight: Verifier Feedback in Formal Theorem Proving. arXiv:2610.22698, 2026-10-15. https://arxiv.org/abs/2610.22698
10. Learning Lean Feedback for Efficient Proof-Candidate Evaluation on GPUs. arXiv:2610.21881, 2026-10-15. https://arxiv.org/abs/2610.21881
11. Symbolic Search Is Not Exhausted: Persistent Proof-Space Exploration in Lean4. arXiv:2610.04275, 2026-10-03. https://arxiv.org/abs/2610.04275
12. SkillEvoLean: Mutation-enhanced skill evolution for Lean provers. arXiv:2610.01799, 2026-10-01 (v3). https://arxiv.org/abs/2610.01799
13. Lea: An Agent Backbone for Mathematician-Controlled Formalization in Lean. arXiv:2611.08849, 2026-11-06. https://arxiv.org/abs/2611.08849
14. LeanContext: Disentangling Mathematical Resources from Local Formal Context in Lean Whole-Proof Generation. arXiv:2611.08277, 2026-11-05. https://arxiv.org/abs/2611.08277
15. What Has Actually Been Proved? Auditable Paper-to-Lean Alignment with LeanTrail. arXiv:2610.35926, 2026-10-14. https://arxiv.org/abs/2610.35926
16. Scaling Lean Theorem Proving for Real-World Code Verification（EasyProver/Aegis）. arXiv:2610.38174, 2026-10-28. https://arxiv.org/abs/2610.38174
17. CompCert4Lean: Porting a Verified C Compiler to Lean in Six Weeks with Parallel Coding Agents. arXiv:2611.21084, 2026-11-16. https://arxiv.org/abs/2611.21084
18. ProofCoder: Continuous Reasoning for Automated Software Verification. arXiv:2611.14106, 2026-11-10 (v2). https://arxiv.org/abs/2611.14106
19. Lean Census: A Distributional Analysis of AI-Generated Lean Code. arXiv:2611.28430, 2026-11-21. https://arxiv.org/abs/2611.28430
20. OProver: A Unified Framework for Agentic Formal Theorem Proving. arXiv:2605.17283, 2026-05-17. https://arxiv.org/abs/2605.17283
21. LongCat-Flash-Prover: Advancing Native Formal Reasoning via Agentic Tool-Integrated Reinforcement Learning. arXiv:2603.21065, 2026-03-22. https://arxiv.org/abs/2603.21065
22. More than two thirds of the zeta zeros are simple and on the critical line. arXiv:2608.13637, 2026-08-13. https://arxiv.org/abs/2608.13637

### 10.2 基础与基准论文

23. MiniF2F: a cross-system benchmark for formal Olympiad-level mathematics. arXiv:2109.00110, 2021-08-31. https://arxiv.org/abs/2109.00110
24. LeanDojo: Theorem Proving with Retrieval-Augmented Language Models. arXiv:2306.15626, 2023-06-27. https://arxiv.org/abs/2306.15626
25. ProofNet: Autoformalizing and Formally Proving Undergraduate-Level Mathematics. arXiv:2302.12433, 2023-02-24. https://arxiv.org/abs/2302.12433
26. Lean Workbook: A large-scale Lean problem set formalized from natural language math problems. arXiv:2406.03847, 2024-06-06. https://arxiv.org/abs/2406.03847
27. PutnamBench: Evaluating Neural Theorem-Provers on the Putnam Mathematical Competition. arXiv:2407.11214, 2024-07-15. https://arxiv.org/abs/2407.11214
28. DeepSeek-Prover: Advancing Theorem Proving in LLMs through Large-Scale Synthetic Data. arXiv:2405.14333, 2024-05-23. https://arxiv.org/abs/2405.14333
29. Goedel-Prover: A Frontier Model for Open-Source Automated Theorem Proving. arXiv:2502.07640, 2025-02-11. https://arxiv.org/abs/2502.07640
30. DeepSeek-Prover-V2: Advancing Formal Mathematical Reasoning via Reinforcement Learning for Subgoal Decomposition. arXiv:2504.21801, 2025-04-30. https://arxiv.org/abs/2504.21801

### 10.3 一手网页/代码/事件信源

31. Anthropic. Improving the proportion of zeta zeros on the critical line. 2026-08-10. https://www.anthropic.com/research/riemann-zeta
32. Anthropic formal-math / zeta-23-lean repository README. https://github.com/anthropics/zeta-23-lean （本报告读取 raw README，核验 zeta23 项目、Lean/Mathlib 版本与 comparator 说明）
33. Alpöge, L. Remark / announcement PDF. 2026-11-20. https://alpo.ge/remark.pdf （个人声称，非同行评审论文）
34. CocoSgt mirror README: Riemann Hypothesis in Lean — by Levent Alpöge (with Claude). 2026-11-20. https://github.com/CocoSgt/riemann-hypothesis-lean （第三方镜像；README 自述尚无独立 build/review）
35. daVinci-Prover code repository. https://github.com/GAIR-NLP/daVinci-prover
36. Awesome Formal Mathematics resource list（From Solvers to Research 配套）. https://github.com/ericjiang18/Awesome-Formal-Mathematics

### 10.4 引用口径说明

- arXiv 编号与标题日期通过 arXiv Atom API 批量核验，并对 daVinci-Prover、LeanDojo-v2 HTML 正文做了抽查；
- 模型成绩均为论文作者在各自 scaffold、pass@k、模型版本、预算下的自报结果，除非另有独立复测；
- 2026-11 RH/GRH 事件只按「作者个人声称 + 第三方代码镜像、尚无独立复核」表述；
- 本报告未执行 17M 行 Lean 项目的完整 `lake build`，因此不对该声称的数学正确性或机器编译状态下结论。
