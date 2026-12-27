# Mathocalypse：AI 数学大爆发前沿技术报告——当大模型开始批量产出前沿定理

> 一个未具名的 OpenAI 内部模型，在约 4,000 道开放问题上、平均每题 3 小时 ChatGPT Pro thinking 算力，产出了 **756 篇数学手稿、381 个结果族、约 42% 的头条结果附带 Lean 形式化证明**；其中包括对 Riemann 假设族、Birch–Swinnerton-Dyer、abc、Schanuel、Beal 猜想、矩阵乘法指数 ω=9/4、强多项式线性规划（Smale 第九问）、ETH 为假、VP≠VNP、奇异四维球面等一大批标志性开放问题的「证明」或「反例」。与此同时，Anthropic 员工 Levent Alpöge 用未发布的 Claude 模型宣布证明 Riemann 假设（约 1,700 万行 Lean），并在 12 月与 OpenAI 展开正面竞速。Scott Aaronson 将 2026 年 10 月 6 日称为「数学史上最重大的日子之一」，并命名为 **Mathocalypse（数学末日）**[W4][W5]。

本报告基于 openai/math 仓库本地快照的逐文件统计、官方 history/README 活体快照、Aaronson 两篇博文全文、Lean FRO 联合声明、Andrew Sutherland 八重核验页、共同体公开信、量化追踪站点与 **50 篇逐篇抓取 arXiv 摘要页核实（0 错号）的论文**，系统梳理这一事件的结果谱系、验证技术栈、撤回勘误机制、经济学量化与数学共同体的认识论/信用危机。

---

## 目录

0. [摘要与阅读指引](#0-摘要与阅读指引)
1. [事件定义：什么是 Mathocalypse](#1-事件定义什么是-mathocalypse)
2. [完整时间线：从 IMO 金牌到 BSD](#2-完整时间线从-imo-金牌到-bsd)
3. [结果谱系：756 篇手稿与 381 个族里有什么](#3-结果谱系756-篇手稿与-381-个族里有什么)
4. [两条产出路线与两种发布模式](#4-两条产出路线与两种发布模式)
5. [验证技术栈：Lean 内核、Comparator 双盲与八重核验](#5-验证技术栈lean-内核comparator-双盲与八重核验)
6. [撤回、勘误与版本治理](#6-撤回勘误与版本治理)
7. [量化 Mathocalypse：速率、算力与成本经济学](#7-量化-mathocalypse速率算力与成本经济学)
8. [共同体反应与认识论/信用危机](#8-共同体反应与认识论信用危机)
9. [技术底座：神经定理证明、研究智能体与自我反哺](#9-技术底座神经定理证明研究智能体与自我反哺)
10. [开放问题、落地 Checklist 与网传说法勘误](#10-开放问题落地-checklist-与网传说法勘误)
11. [参考文献](#11-参考文献)

---

## 0. 摘要与阅读指引

**一句话结论**：Mathocalypse 不是某一篇论文，而是一次**生产关系层面的相变**——前沿数学结论的产出速度，在 2026 年下半年被 AI 提升到历史均值的数十倍，而人类共同体的「理解—评审—归因」制度来不及同步扩张；于是「机器可验证的形式证明」与「人类可理解的数学知识」之间被撕开一道鸿沟，整个事件的真正主角不是某条定理，而是**填补这道鸿沟的验证栈与信用制度**。

五个最值得记住的事实：

1. **规模异常**：openai/math 单库 756 篇手稿 / 381 族 / ~42% Lean 形式化，手稿日期高度集中在 2026-09-23（170 篇）与 09-24（188 篇）两天，合计占 47%[W1][W3]。独立量化者用 zbMATH 文献频次给开放问题排重要度，发现 **top-100 问题在近半年被解决 32（12-17 更新为 41）个，超过 1992–2025 年的总和**；top-10 问题的解决速率约为历史均值的 96 倍[W9][W10]。
2. **双实验室竞速**：OpenAI 走「未具名内部模型 + 原始数据式批量发布」路线；Anthropic 经 Alpöge 走「未发布 Claude + 人类使者 + Lean 优先」路线。11-20 Alpöge 率先宣布 RH（官方口径约 1,700 万行 Lean，Lean FRO 次日认证；Riemann Proof Atlas 口径约 1,740 万）[W6]；12-07 他再宣布 abc/ERH 等 41 条陈述，12-12 OpenAI 以同族结果回应并在官方 history 中记录这次竞速[W2]。
3. **验证栈是真正的技术核心**：OpenAI 的 Comparator 把「出题（challenge，仅陈述、`sorry` 留空）」与「答题（solution）」拆成两个模块，用 `lean4export` 导出、在 `landrun` 沙箱内核验 solution 确实证明了 challenge 固定的陈述、且只用 Lean 三条标准公理；快照内 462 个挑战配置的公理白名单并集仅 `propext`、`Quot.sound`、`Classical.choice` 三项[W1]。Sutherland 对 Alpöge 12-07 的 41 条做了**八种独立内核/工具**核验（448 项检查全过）外加整库 fresh 重放[W7]。
4. **形式化通过 ≠ 命题正确，更 ≠ 人类理解**：Lean 内核历史上出过可证 `0=1` 的 bug；自然语言证明到 Lean 的「翻译忠实性」一般不可判定；独立审计在 Alpöge RH 存档的依赖路径上发现关键几何谓词恒为 `True`（形式推导仍闭合，但「中间构造的意义」存疑）[37][49]。共同体明确区分三层：**形式有效（kernel accepts）／陈述忠实（states what was intended）／人类可消化（human reconstruction）**。
5. **信用制度失序与自我纠偏并存**：10-07 OpenAI 因一个符号错误撤回 3 篇、修复 14 篇（CONTENTS 留下 045/061/070 等空号）[W2]；12-16 数学家公开谴责 Alpöge/Anthropic 发布**故意混淆命名（obfuscated）的 Lean**、反科学、抢功[W8]；12-19 Alpöge 公开道歉[W17]。但同期「人工审计 + 分布式 Proof Atlas + 为人类重写 RH + 用巨型证明挖训练数据」等制度化回应也快速成型[33][39][40][44]。

**与知识库既有报告的边界**：`formal-theorem-proving/` 聚焦 Lean proof agent 的**工程方法**（截至 2026-11 月底），`ai-scientist/` 聚焦科研自动化的**通用系统**。本报告不重复这两个视角，而锚定 **2026-09 以来的 Mathocalypse 事件本身**：结果谱系、双实验室竞速、形式验证栈的信任边界、以及数学共同体的认识论/信用危机。

---

## 1. 事件定义：什么是 Mathocalypse

### 1.1 命名与定性

「Mathocalypse」一词由 Scott Aaronson 在 2026-10-07 的博文 *The Mathocalypse* 中定名，触发点是 OpenAI 在 10-06 公开仓库、一次性放出约 372 个「巨大结果」（其妻子、复杂性理论家 Dana Moshkovitz 倾注整个职业生涯的 Unique Games Conjecture 也在其中）。Aaronson 写道：「无论你为此兴奋、沮丧还是愤怒，昨天无疑是数学史上最重大的日子之一」[W4]。HN 同名主帖（链向该文）拿到 409 分 / 426 评论，是该事件在英文技术社区的总引爆点[W11]。

需要强调，Aaronson 的立场从一开始就不是单纯欢呼。他在同一篇文章里既说「这些证明目前几乎没有任何人类读懂，消化竞赛才刚开始」，又批评「谁也别想用 AI 解我们的开放题」是站不住脚的立场——「数学问题属于任何愿意尝试的人，哪怕是一家令人讨厌的公司」[W4]。这种「**结果当真 + 制度焦虑**」的双重态度，构成了此后三个月共同体讨论的基调。

### 1.2 openai/math 仓库的官方自我定位

仓库 README 的关键措辞（活体快照核对）[W1]：

- 收录对象是「**an unnamed internal OpenAI model**」（一个未具名的 OpenAI 内部模型）产出的数学手稿与证明工件；
- 「The current catalogue contains **756 manuscripts organized into 381 families**」；族（family）把主结果、伴随论证、推论或替代证明归在一起；
- 「The repository has **~42% top-line results formalized**」；
- 生产方式：「On average, each result used **three hours of ChatGPT Pro thinking compute** … the model was posed **approximately 4,000 problems**」——即以约 4,000 个开放问题为输入，聚合、施加显著性门槛后得到 756 篇 / 381 族（约 19% 的问题产出「足够重要」的结果族）；
- 定位：「these manuscripts are best understood as a form of **raw research data**, rather than polished academic papers」，并把 credit / precedence / concurrent work「完全交由数学共同体判断」；
- 明确披露两处固定流程例外（Riemann ζ 无零点区域、CM 阿贝尔簇 Hodge 猜想）与一处为可读性做的人工编辑（Re(s)>11/12 无零点区域写作）。

「原始研究数据」是一个刻意的、也是争议性的自我定位：它把仓库从「论文集」降格为「待消化的观测记录」，既规避了传统发表的评审义务，也把解释、核验、归因的成本整体转移给共同体。

![fig1](diagrams/fig1-overview.html)

### 1.3 本地快照可复现的硬事实

本报告对仓库快照（6.5MB tar，19,080 个条目；Lean 库完整、preprints PDF 未含）做了逐文件统计，关键数字均可由脚本复现：

| 事实 | 数值 | 依据 |
|---|---|---|
| 手稿 / 族 | 756 篇 / 381 族 | CONTENTS.md 中 756 个唯一 preprints 链接；正则解析 381 个族标题 |
| 空号 | 045、061、070、123、163 共 5 个 | 族号 1–386 差集；前三个落在被撤回的 Hodge/K3 区段（32–69） |
| Lean docs 索引族 | 253 个 | 族描述带 `lean/docs/NNN.md` 链接 |
| Lean 源文件（截断快照下界） | 6,153 个 `.lean`，其中解题库 `OAI/` 5,430 个 | tar 清单 + 解包实测 |
| Comparator 挑战对 | 462 个 `.json` + 462 个同名 `.lean`，后者 100% 含 `sorry` | 解包 `ls`/`grep` |
| 公理白名单并集 | 仅 `propext`、`Quot.sound`、`Classical.choice` | 462 个 JSON 的 `permitted_axioms` 并集 |
| formalization.yaml | 203 个 sources、299 条 main_results、236 个配置、42 条 builds-on 外部依赖 | yaml 解析 |
| 形式化自动化方法 / 评审状态 | `methods: [agent]` / `review.status: unchecked` | yaml 尾部字段 |
| 外部 PR 治理 | `.github/workflows/lock-prs.yml` 自动锁定所有新 PR | workflow 全文 19 行 |
| 许可证 | Apache-2.0（根与 lean/） | LICENSE 原文 |

这组事实刻画出仓库的工程形态：**单一巨型 Lake 库（`OAI.lean` 一个文件就有 928 条 import）+ 双盲 Comparator 挑战集 + 只读发布型治理（锁定全部外部 PR）+ Apache-2.0**。它不是一个等待社区 PR 的协作项目，而是一份带机器校验装置的「发布物」。
---

## 2. 完整时间线：从 IMO 金牌到 BSD

理解 Mathocalypse 需要把它放进一条更长的曲线：神经定理证明在两年内从「竞赛题」走到「千禧年问题」。

![fig2](diagrams/fig2-timeline.html)

### 2.1 前奏（2024–2026 上半年）：从竞赛夺金到研究级基准

- **2024-07**：PutnamBench 发布，首次系统评测神经定理证明器在 Putnam 级问题上的形式化能力，是 research-level 形式评测的奠基基准之一[1]。
- **2024-07**：DeepMind AlphaProof 在 IMO 2024 夺银（与 AlphaGeometry 一起），首次让 LLM+Lean 路线进入公众视野。
- **2025 上半年**：BFS-Prover 的可扩展最佳优先树搜索[2]、Kimina-Prover 的 RL 大型形式推理模型[3]、DeepSeek-Prover-V2（671B，子目标分解+RL）[4] 接连出现，奠定「树搜索 + RL + Lean」的方法主干。
- **2025-07**：模型无关的「验证—精炼」管线公开复现 IMO 2025 金牌水平[5]；字节 Seed-Prover 给出深广推理的自动化定理证明框架[6]；Goedel-Prover-V2 用脚手架式数据合成与自我纠错扩展[7]。竞赛奖牌在一年内从「新闻」变成「可复现的工程」。
- **2025-08**：Putnam-AXIOM 以函数式、静态防污染设计抬高评测难度[8]；*The Mathematician's Assistant* 用民族志方法记录 AI 如何进入真实数学研究工作流[10]；Growing Mathlib 总结大规模数学库在 AI 时代的维护实践[11]。
- **2025 下半年至 2026 上半年**：评测对象从「解题」推向「发现」——Formal Conjectures 把「已验证的猜想发现」做成开放演化基准[21]；Soohak 由数学家 curated、专门测研究级 LLM 数学能力[19]；M2F 解决「把既有数学论文大规模翻译成 Lean」的产能瓶颈[16]；轻量自动化管线已开始被用来尝试研究级问题[15]。DeepSeekMath-V2 把「自我可验证」作为数学推理训练目标[11]；Seed-Prover 1.5 在 2025-12 宣称掌握本科级定理证明[12]。

### 2.2 2026 年 8 月：第一次「十连发」与 misconduct 指控

Mathocalypse 并非凭空出现。2026-08-01，OpenAI 先公布了**十项**数学结果（含 Connes 刚性猜想等）。Scientific American 在 8 月 6 日报道多名专家指控这批发布「构成研究不端（research misconduct）」——这是「实验室批量发布 + 共同体来不及评审」矛盾的第一次公开爆发[W12]。这批结果后来被一篇 18 章分章人工评审的再审计论文系统复核：主结果中没有发现已证实的实质性数学错误，但评审深度参差、部分依赖只被部分核查，第 8 章被要求大修，第 6 章一次「极性错误」在找回 PDF 提取时丢失的上划线后撤回[30]。这一「八月预警」确立了此后的标准动作：**分章人工评审 + Lean 形式化 + 后续独立复用**三重对账。

### 2.3 2026 年 9–10 月：仓库公开与 Mathocalypse 命名

- **09-10 起**：模型结果已在持续产出（最早手稿日期 09-10，早于公开近一个月）；09-23 单日 170 篇、09-24 单日 188 篇手稿落盘[W1]。
- **10-06**：openai/math 仓库首次公开。初始规模在不同口径下为 **722 篇手稿 / 372 个问题族**（后续分析论文口径[36]），OpenAI 自己在次日更新里以 **719 个 top-line 结果**为分母[W2]。发布据报由 Timothy Gowers、Edward Witten 等组成的顾问团建议推动[W4]。
- **10-07**：OpenAI 因一个符号错误**撤回 3 篇、修复 14 篇**，并新增形式化，使 top-line 形式化比例达到 300/719 ≈ 42%[W2]。同日 Aaronson 发表 *The Mathocalypse*，HN 主帖 409 分[W4][W11]。
- **10-12**：Aaronson 更新，Claude Code agents 又把 BusyBeaver(10) 超过 Graham 数、BB(335) 独立于 ZFC 等结果推进[W4]。
- **10-26**：新增两篇均带 Lean 的手稿——欧氏波方程局部光滑性（兼及 Kakeya/限制猜想）与 *The Exponential Time Hypothesis is False*；后者由 **Impagliazzo、Paturi、Williams 三人独立工作组**审查并应工作组要求立即公开[W2]。
- **10-29**：修复 CM Hodge 形式化中 challenge/solution 的命名空间分叉[W2]。

### 2.4 2026 年 11 月：RH 陷落与 Anthropic 入局

- **11-20**：Anthropic 员工、数论学家 **Levent Alpöge** 发布一个约 **1,700 万行 Lean** 的库，宣称其与未具名同事用内部 Claude 模型证明了（广义）Riemann 假设[W6][W13]。
- **11-21**：**Lean FRO 与 Mathlib Initiative 发表联合声明**，称「完全有信心 Alpöge 的 RH 证明正确」，理由是四条标准全部满足：陈述正确（用 Mathlib 中经专家审过的 `RiemannHypothesis`）、库可编译、证明的确实是该陈述（用 comparator 与 con-leche 两个独立工具比对）、公理仅依赖标准公理[W6]。Aaronson 同日更新：con-leche 本身是一条可一直验证到集合论公理的 Lean 工具，「验证程度远高于普通人类期刊论文」[W13]。
- **11-23**：OpenAI 单篇新增 *VP and VNP are different*（结果实际 11-06 得到）；次日即被族 379 的两篇论文涵盖，官方保留原稿不变[W2]。
- **11-24**：OpenAI 一次放出 9 篇 / 2 族，每篇精选结果均带 Lean：族 379「张量的渐近谱欧氏几何」给出 **矩阵乘法指数 ω=9/4**、整数乘法与有限 Fourier 变换的亚 n log n 指数、**VP≠VNP**、Hamiltonian/permanent 电路下界、向日葵指数界；族 380 给出**强多项式时间线性规划（答 Smale 第九问）**并**推翻多项式 Hirsch 猜想**[W2]。HN 上 ω=9/4 的 PDF 一度破千分[W11]。

### 2.5 2026 年 12 月：正面竞速、混淆争议与道歉

- **12-02**：独立研究者 Damon Binder 发表 *Quantifying the Mathocalypse*，用 zbMATH 频次给问题排重要度，量化「异常速率」[W9]。
- **12-04**：OpenAI 族 381（6 篇）*Exotic four-spheres and the smooth Poincaré conjecture*，用 Khovanov 同调与非阿贝尔单极子两条路线构造**奇异四维球面**，附 Lean 证明「存在同胚但不微分同胚于标准 S⁴ 的光滑 4 流形」[W2]。
- **12-07**：Alpöge 宣布他与同事用 Claude、通过**共享 Lean 形式化问题陈述**（`statements_only.tar.gz`）得到 abc、Vojta、ERH 等一批结果（后整理为 41 条陈述），但当时只放出陈述、未放证明[W2][W7]。
- **12-12**：OpenAI 放出 12 篇 / 3 族——族 382 超越论（**Schanuel 猜想**、p-adic Schanuel、Mumford–Tate、奇 ζ 值代数无关、Leopoldt/Gross–Kuz'min）、族 383 丢番图几何（**abc 显式界**、Vojta、强 Bombieri–Lang、有效 Zilber–Pink）、族 384 **Dedekind ζ 的广义 RH**（ℚ 情形即 RH）。官方 history 罕见地直接记录竞速：点名 12-07 Alpöge 公告，并称要分享自有路线、强调数论与「张量欧氏几何」的联系[W2]。
- **12-13/14**：媒体以「Math war（数学战争）」描述两家实验室互相削弱对方的证明优先权主张（HN 多帖）[W17]；12-14 OpenAI 族 385（4 篇）证明 **Beal 猜想**（顺带给出 Fermat 大定理新证）、Erdős–Mollin–Walsh 等[W2]。
- **12-12～16**：Alpöge 把 14 个 tarball（15 个 Lean 项目）交给 MIT 的 Andrew Sutherland 独立核验；发布物**故意把标识符/模块名混淆成机器码**。Sutherland 团队（用 Claude Code）为 2,193 个声明逐一选了可读名、其余 282,317 个机器码按字典赋词，做了**八种检查 × 每个目标**，12-16 全部完成：41 条陈述由 56 个证明文件中的 59 个定理证出，证明文件连同依赖共 100,327 个模块、14,579,190 行 Lean，全部只依赖三条标准公理[W7]。
- **12-16**：康涅狄格大学教授 Álvaro Lozano-Robledo 发表公开信《谴责 Alpöge 与 Anthropic 的反科学行为》，指控其发布**故意混淆的 Lean**、以 incomprehensible 推文抢发、不署前人工作、消耗未披露的巨额算力，呼吁共同体抵制处理被混淆的 Lean 代码[W8]。
- **12-17**：Binder 把追踪站更新为「top-100 已解决 41 个」[W9]。
- **12-18**：*Mathocalypse Tracker* 登上 HN（217 分）[W10]。
- **12-19**：OpenAI 族 386（4 篇）给出 ℚ 上椭圆曲线 **BSD 秩猜想**、椭圆曲线及其对称幂的 RH、数域阿贝尔簇 Tate–Shafarevich 群有限、正特征 Tate 除子猜想（函数域情形推出完整 BSD 公式）[W2]；同日 Business Insider 报道 **Alpöge 为其「不寻常」行为道歉，归咎于 Claude 和他自己**[W13]。
- **12-20 之后**：社区开始把 OpenAI 的弱 BSD 等证明导出为可读 Lean[W15]；12-23 *Riemann-8K* 展示如何从 RH 形式化中重放证明、挖出 8,058 条高质量验证训练数据[50]；12-25 前后出现面向 Lean 检查器的 verified optimization 等基础设施工作（HN 帖）[W17]。

这条时间线的形状很清楚：**8 月预警 → 10 月批量爆发与命名 → 11 月 RH 陷落、双实验室入局 → 12 月正面竞速、信任冲突公开化 → 年底转向「消化、审计、反哺训练」的制度化阶段**。
---

## 3. 结果谱系：756 篇手稿与 381 个族里有什么

![fig3](diagrams/fig3-landscape.html)

### 3.1 学科分布：这不是「挑软柿子」

对全部 381 个族标题逐条归类、并用 `formalization.yaml` 中 298 条 `file: OAI/<学科>/…` 的官方模块路径交叉验证，结果如下（本地快照统计）：

| 学科归并 | 族数 | 代表内容 |
|---|---:|---|
| 复杂性 / TCS | 44 | UGC、L=RL=BPL、ETH false、ω=9/4、强多项式 LP、VP≠VNP、H10(ℚ) 不可判定 |
| 组合 / 图论 | 36 | Hadwiger 反例、平面染色 ≥6、Borsuk 9 维反例、周期密铺反例 |
| 代数几何 / 辛几何 | 37 | CM Hodge、Kuga–Satake、Donaldson 系列、Zilber–Pink |
| 数论 / 算术几何 / 超越 | 31 | RH 族、BSD、abc、Schanuel、Beal、Goldfeld、Chowla/Elliott |
| 分析（调和/GMT/凸几何） | 31 | Kakeya、Falconer、Mahler、Sogge 局部光滑 |
| 微分几何 / 几何分析 | 30 | 奇异 S⁴、Yau 一致化、Bernstein 刚性、nearby Lagrangian |
| 概率 / 统计力学 | 29 | Ising Haldane gap、渗流、SLE、自旋玻璃 Mézard–Parisi |
| 数学物理 / 量子信息 | 24 | Penrose 不等式、强宇宙监督、Laughlin gap、QMA、MUB(6) |
| 代数 / 表示 / 同调 | 21 | Deligne–Drinfeld、Auslander–Reiten/Tachikawa 反例、Alperin |
| 算子代数 | 19 | 自由群因子同构、Naimark ZFC 反例、Baum–Connes 反例 |
| 拓扑 | 19 | Hilbert–Smith、Wall、Kervaire、同伦假设、奇异 S⁴ |
| PDE / 动力方程 | 16 | Navier–Stokes 通用计算、Vlasov–Maxwell 整体光滑、Boltzmann |
| 群论 / 几何群论 | 14 | Thompson F 非顺从、Cannon、双曲群无 CAT(0) 作用 |
| 动力系统 / 遍历 | 12 | Hilbert 16、Rokhlin 多重混合 |
| 泛函 / Banach / 嵌入 | 11 | Crouzeix、hot spots、Bernoulli 临界维 |
| 逻辑 / 基础 | 7 | Turing 度刚性、PP⇏AC、Shelah 范畴性 |

两个观察。其一，**覆盖面是整个纯数学+理论计算机的核心版图**，不是专门挑 LLM 擅长的题型；Binder 的量化分析也发现 AI 解决的问题在重要度分布、反例占比（约 1/5 vs 人类近十年约 1/4）上与人类解决的问题「长得很像」，早期「LLM 特别擅长找反例」的猜测在更大样本下不再成立[W9]。其二，**大量结果是「反例/否定」**：Hadwiger、Sidorenko、多项式 Hirsch、ETH、光滑四维 Poincaré、Baum–Connes…… 这与「反例往往只需一个构造、比正面大定理更可验证」的特性一致，但也意味着这些结论一旦成立，会直接关闭整个子领域。

### 3.2 标志性结果分级（按公开时间与验证状态）

下表只列最具标志性的族，并标注手稿日期与是否带 Lean（据 CONTENTS/history）。**这些是仓库的「主张（claim）」，不等于已被共同体接受的定理**；验证状态见第 5、8 节。

**A. 千禧年/千年级数论与超越（族 382–386 集中在 12 月）**

| 族 | 主张 | 手稿日期 | Lean |
|---|---|---|---|
| 384 | Dedekind ζ 的**广义 RH**（每个数域非平凡零点全在 Re=1/2；ℚ 即 RH） | 12-11 | 是 |
| 003 | 准 RH（ζ 与 Dirichlet L 在 Re(s)>7/8 无零点；另文 11/12；排除 Landau–Siegel 零点） | 09-30 | 是 |
| 386 | **BSD 秩猜想**（ℚ 上每条椭圆曲线）+ 椭圆曲线及对称幂 RH + Sha 有限 + 函数域全 BSD | 12-19 | 否 |
| 002 | 低 Selmer corank 的完整 BSD 公式（corank 0/1） | 10-06 | – |
| 385 | **Beal 猜想**（顺带 Fermat 大定理新证）、Erdős–Mollin–Walsh、Nagell–Ljunggren | 12-14 | 是 |
| 383 | **abc 猜想**显式界、有效 Vojta、强 Bombieri–Lang、混合 Shimura 有效 Zilber–Pink | 12-11 | 是 |
| 382 | **Schanuel 猜想**及 p-adic 版、e/π 代数无关、Mumford–Tate、Leopoldt/Gross–Kuz'min | 12-11 | 是 |
| 032 | **CM 阿贝尔簇的有理 Hodge 猜想**（固定流程例外之一） | 09-10 | 是 |
| 004 | ℚ 上 Hilbert 第十问题不可判定 | 10-06 | – |
| 017 | π 的无理性指数为 2 | 09-24 | 是 |
| 005 | Catalan 常数无理性 | 09-24 | 是 |

**B. 复杂性 / TCS（102–142 连续 41 族 + 378–380）**

| 族 | 主张 | 日期 | Lean |
|---|---|---|---|
| 378 | **ETH 为假**：k-CNF 计数 $2^{n/(\log n)^{1/2+o(1)}}$；Impagliazzo/Paturi/Williams 独立工作组审查 | 10-25 | 是 |
| 379 | **ω=9/4** 矩阵乘法指数、整数乘法 $n(1+\log n)^{1/2+o(1)}$、FFT 对数指数 1/2、**VP≠VNP**、permanent 电路下界、向日葵指数界 | 11-24 | 是 |
| 380 | **强多项式时间 LP（答 Smale 第 9 问）**；多面体图直径超多项式，**推翻多项式 Hirsch** | 11-24 | 是 |
| 102 | **Unique Games Conjecture** 成立 + 基本 SDP 阈值 NP-hard | 09-23 | 是 |
| 103 | 对数空间精确去随机化：L=RL=BPL | 09-23 | 是 |
| 109/130 | 整数乘法 / 精确 Fourier 变换低于 n log n | 09-23/25 | 是 |
| 108 | permanent 行列式复杂度 Ω(n³) 下界 | 09-24 | 是 |
| 142 | 素域多项式确定性分解（不依赖 GRH/随机/因子预言） | 10-04 | – |

**C. 拓扑 / 几何 / PDE / 物理（节选）**

- 族 381：**奇异四维球面**，光滑四维 Poincaré 猜想为假（Khovanov 同调 + 非阿贝尔单极子两条路线），附 Lean[W2]；
- 族 376：受迫 Navier–Stokes 流中可实现通用计算；族 362：三维相对论 Vlasov–Maxwell 大数据整体光滑；
- 族 287：自由群因子同构；族 297：Naimark 问题的 ZFC 反例；族 285：Baum–Connes/Kadison–Kaplansky 反例；
- 族 266：维数 6 恰有 3 组互无偏基（恢复 C++ 源码 + Python 校验器）；族 269：Laughlin 间隙；
- 族 157：Hadwiger 猜想反例；族 158：欧氏平面不能用 5 色染色；族 156：Borsuk 猜想在 9 维失败；
- 族 248：Thompson 群 F 非顺从；族 244：Partition Principle 不蕴含选择公理。

### 3.3 手稿的「形状」：簇生、替代证明与推理摘要

- **族生结构**：381 族中 206 族只有 1 篇，但最大族有 14 篇，13 篇的有 2 个；一个主结果常伴随多个替代证明、推论与加强（如族 003 同目录下并存 7/8 证明与 11/12 替代证明）[W1]。
- **推理摘要**：README 只对 **10 个结果**发布了模型推理的删节摘要 PDF（两点相关、π 无理性指数、Mahler、UGC 的 SDP 阈值 NP-hard、算术级数、Kaplansky 直接有限性特征 2、Mézard–Parisi、Heisenberg 铁磁体磁化、自由群因子、Vlasov–Maxwell）。这是外界仅有的官方「思路」窗口[W1]。
- **人工介入极少但被显式标注**：仅两处工作属固定流程例外、一处写作为可读性经人工编辑——这种「例外必须披露」的做法，是仓库少有的接近传统科学规范的设计。
- **计算工件**：个别结果（如 MUB(6)）附带 C++ 源码、数值记录与 Python 一致性/覆盖率校验器，说明部分结论本质是「构造 + 数值证据 + 形式化」的混合体[W2]。

### 3.4 「Theorem G」与未公告内容

由于仓库是一次性铺开的大目录，社区挖掘本身成了一项活动。HN 上有人报告「在 OpenAI 的 math 仓里翻到一个未公告的 *Theorem G*」[W11]；学术侧，*What the Machine Invented* 直接把仓库当「数学工具的宝藏」，从 10 月的 722 篇/372 族中抽取新引理、构造、不等式与证明机制，审查 38 个族、记录 11 条跨族模式，并明确纠正了若干原始陈述/计数[36]。这说明**仓库的信息密度远超官方公告，第三方「采矿」本身正在成为一种新的论文类型**。
---

## 4. 两条产出路线与两种发布模式

Mathocalypse 的戏剧性很大程度来自两家头部实验室用**不同的组织形态**做同一件事。Aaronson 在 10 月就把它们概括为两种「沟通模式」[W4]。

### 4.1 OpenAI 路线：未具名通用模型 + 原始数据式批量发布

- **模型**：不是为数学定制的「一万个 agent、烧掉数百万美元」的专用系统，而是「最新的内部 OpenAI 模型」，Aaronson 援引消息称其可能在数月内对付费用户开放[W4]。README 只称「unnamed internal model」，平均每题 3 小时 Pro thinking、共布置约 4,000 题[W1]。
- **形态**：把 756 篇手稿当「raw research data」整库公开，credit/precedence 全部让渡给共同体；仓库锁定一切外部 PR，是只读发布物[W1]。
- **验证**：~42% 头条结果带 Lean，且用 Comparator 双盲装置固定陈述（见第 5 节）。
- **争议**：制造了一场「人类去消化混乱 AI 证明的疯狂竞赛」，而消化工作「可能吃力不讨好、几乎没署名、竞争激烈、毫无乐趣」[W4]；未形式化的结果 README 自陈「could have issues」。

### 4.2 Anthropic/Alpöge 路线：未发布 Claude + 人类使者 + Lean 优先

- **模型与资源**：Alpöge 是 Anthropic 员工，使用未发布的 Claude 模型与未披露的巨额算力（谴责信估算其仅找 Hadamard 矩阵就花了约 400 万美元，RH 量级可能达数千万至上亿）[W8]。
- **形态**：由人类数学家作为「使者」对外宣布；11-20 RH 走「巨型 Lean 库优先、无可读自然语言证明」路线，约 1,700 万行 Lean 在几天内被他人压缩到约 7 万行核心[W8][W13]。
- **12-07 的 41 条**：这次连 slop 自然语言证明都没有，只发 Lean 陈述；12-12 才把（被故意混淆的）证明交给 Sutherland 核验[W7][W8]。
- **争议**：以推文形式抢发、暗示功劳归己、不署前人（如 rank 30/31 椭圆曲线利用 Elkies/Klagsbrun 工作而未说明，直到 Samuel Li 重建例子）、故意混淆 Lean 命名使代码「非借助模型不可读」[W8]。

### 4.3 第三种参照：Anthropic 对人类合作者的「消化换署名」模式

值得注意的是，在 openai/math 公开前一天（10-05 晚），Virginia Williams 与 Josh Alman 挂出 arXiv，用 $O(n^{1.9992})$ 解 3SUM、$O(n^{2.9995})$ 解 APSP。Aaronson 指出关键想法来自一个 Anthropic 模型，但 Anthropic **没有**直接倾倒原始解，而是给两位人类数学家机会撰写、署名并宣布，作为交换给予报酬[W4]。这构成第三种模式：**公司挑选谁充当 AI 的人类使者**。Aaronson 评价两种主模式各有代价——OpenAI 模式压榨共同体的免费消化劳动，Anthropic 模式让私人公司掌握「谁有资格代表 AI 发声」的分配权[W4]。

### 4.4 竞速的正面碰撞：12-07 与 12-12

abc/ERH 是两条路线第一次在**同一批问题、同一周**正面相撞：

- 12-07 Alpöge 宣布用 Claude、靠共享 Lean 问题陈述得到族 383/384 若干结果；
- 12-12 OpenAI 发布同族结果，并在官方 history 写下罕见的竞速注记（N.B.），点名 Alpöge 的公告与其 `statements_only.tar.gz`，强调自己方法独立、并突出「数论 ↔ 张量欧氏几何」的意外联系[W2]；
- 谴责信称 Alpöge 反过来指控 OpenAI 偷窃「他的工作」、抢优先权，RFC 时间戳却不支持「代码早一个月」的说法[W8]。

当证明由模型生成、且双方都不公开模型与完整过程时，**优先权（priority）与署名（credit）这两个科学共同体运行了几百年的概念同时失去了清晰的承载主体**——这是 Mathocalypse 区别于一般「AI 辅助科研」的本质之处。

---

## 5. 验证技术栈：Lean 内核、Comparator 双盲与八重核验

为什么全社会敢认真对待这些主张？核心是一条以 **Lean 证明助手**为底座、层层收窄信任面的验证栈。这也是本报告最具技术含量、最可迁移到其他领域的部分。

![fig4](diagrams/fig4-verification.html)

### 5.1 为什么是 Lean：内核可信与「机器可验证」

Lean 是一个依赖类型论的交互式证明助手：只要内核（kernel）接受、且只使用约定的公理，证明就是被机器确认的。相比自然语言论文，它把「同行是否相信」变成「内核是否通过」。但信任并非无条件：

- 内核本身历史上出过可证 `0=1` 的 bug，底层类型论的可靠性也并非无争议——Aaronson 明言「一个有足够动机的 AI 几乎肯定可以利用这些漏洞证明假命题」，呼吁紧急修复[W13]；
- Lean 证明只对「它实际检查的那个形式陈述」负责，而**自然语言命题 → Lean 陈述的翻译是否忠实，一般是不可判定的**[41]；
- 巨型自动生成证明可能通过「平凡地为真的谓词」「定义性等式」等方式在形式上闭合，却不承载预期的几何/数论内容[37]。

因此验证栈的工程史，就是一部不断**把信任假设外移、并用独立工具交叉核对**的历史。

### 5.2 Comparator：出题与答题分离的双盲装置

OpenAI 仓库快照显示其核心装置是 Comparator（`lean/ComparatorChallenges/`）[W1]：

- **挑战模块（challenge）**：只给待证定理的**陈述**，证明体一律 `sorry`。快照根目录 462 个挑战 `.lean` 100% 含 `sorry`。挑战方在不知道解法时先把陈述钉死。
- **解题模块（solution）**：模型产出的真实证明，放在独立命名空间的 `OAI/` 库中（5,430 个解题库 `.lean`）。
- **核验流程**：安装 `comparator`、`landrun`（沙箱）、`lean4export`；用 `lean4export` 导出双方，在沙箱内确认 solution 确实提供了 challenge 要求的具名定理/定义，且不使用许可清单外的公理。命令形如 `lake env comparator ComparatorChallenges/QuasiRiemannHypothesis.json`。
- **配置字段**（462 个 JSON 全量统计）：`challenge_module`/`solution_module` 一一配对；77 个配置含多个定理；公理白名单并集**仅** `propext`、`Quot.sound`、`Classical.choice`；只有 2 个配置开启 nanoda、1 个需要匹配定义名。
- **意义**：这从机制上防止「证明者靠偷改陈述取胜」——一个恶意候选证明在构建时可运行任意代码、甚至篡改被检查的陈述，Comparator 通过先固定 challenge、在沙箱里比对导出物来堵住这条路。学术侧 QED_LEAF 把这一思想进一步产品化为「发布门（release gate）」：在运行任何候选代码**之前**导出规范、之后再复核构建产物，用 Lean 写的判定函数返回 passed/failed/inconclusive，并在 23 个测试用例（20 攻击 + 3 合法）上验证 69 条预注册预测全部成立[48]。

CM Hodge（族 032）是唯一拥有独立挑战子包（260 个 `.lean` + NOTICE）的结果，10-29 还专门修复过一次 challenge/solution 命名空间分叉——说明这套装置在真实高压场景里确实会抓到问题[W1][W2]。

### 5.3 Sutherland 八重核验：把「相信」拆成八个独立问题

针对 Alpöge 12-07 的 41 条陈述，MIT 的 Andrew Sutherland 发布了可读性版仓库（`AndrewVSutherland/alpoge-anon-claude`）并用 Claude Code 跑核验，12-16 全部完成[W7]。其严谨度值得逐条记录：

1. **来源固定**：保留 12-12 收到的 14 个 tarball 原样（`original/`），另出可读性版（为 2,193 个声明人工选名、282,317 个机器码按字典赋词、12 处编辑使独立检查者都能跑通）；固定 Lean v4.34.1 + Mathlib `d13f23b7`。
2. **规模**：证明文件连同依赖共 **100,327 个模块、14,579,190 行 Lean**；41 条陈述由 56 个证明文件中的 59 个定理证出（15 条以其具名部件给出）。
3. **每个目标八种检查**：`con-leche --compare`、`con-ron --compare`（两种「解确实证了挑战陈述、且只用标准公理」的比对）、Lean 默认内核（v4.36.0 leanchecker）、Lean paranoid kernel、nanoda、bundled con-leche、bundled con-ron、`lake comparator`（再以 paranoid/nanoda/con-leche/con-ron 为外部内核、最后过默认内核）——共 **41×8=328**，加上 60 个进一步定理的 480 项，全过。
4. **整库 fresh 重放**：另用 v4.34.1 内核（`leanchecker --fresh`）与 `lean4lean --fresh` 对每个项目的全部声明（含 Mathlib）从头复查。
5. **结论的克制**：「These checks show that Lean accepts proofs of the published statements. **Whether those statements say what is intended is a separate question, not settled here.**」——即只担保形式有效，不担保陈述忠实[W7]。

### 5.4 信任边界的学术化：从「过了 Lean」到「证据栈」

共同体很快把「Lean 通过」细化为一组可审计的信任边界：

- **kernel-checked 的硬件/生态审计**：*How Much Can You Trust a Lean 4 Hardware Proof?* 系统排查内核外的信任面（编译产物、硬件、生态供应链）并提出证书机制[49]；
- **论证级比对**：ProofDiff 解决「两份证明都过内核、但论证路径是否同一」的可审计比较问题，是 Comparator 双盲争议的方法学背景[40]；
- **非平凡性度量**：Proof Perplexity 以 Mathlib 为参照，用概率度量机器证明相对既有文献的非平凡/新颖程度，并已用于 Claude 的 RH 证明检测非平凡步骤[38]；
- **人在环框架**：*Trust, but verify, audit and attribute* 提出「不同信任依据的可验证工具 + 忠实性审计 + 固定决策点由人拍板 + 对话式报告记录人机贡献」，并直接以 700+ AI 手稿时代为背景[41]；
- **搜索侧的 kernel 反馈**：Reward-Oracle MCTS 论证形式证明搜索必须用 kernel-level 反馈、且要样本高效[32]；Process-Verified RL 则把过程级 Lean 验证接入 RL 奖励[26]。

一句话概括第 5 节：**Mathocalypse 里真正被压力测试并快速进化的，不是某个大模型，而是「机器证明 → 人类知识」之间的整条信任基础设施。**
---

## 6. 撤回、勘误与版本治理

### 6.1 10-07 事件：一个符号错误撤 3 修 14

10-07（仓库公开次日）OpenAI 的处置是整个事件中最重要的治理样本[W2]：

- **根因**：*Algebraicity of Weil classes on split abelian eightfolds* 中一个**符号错误**使 stabilization-trace 消去论证失效，并波及其余两篇依赖该构造的论文。
- **撤回 3 篇**：Weil classes on split abelian eightfolds、Kuga–Satake correspondences for K3、rational Hodge conjecture for products of K3。撤回稿保留存档、README 解释缺口。当前 CONTENTS 已完全移除这三稿（三标题 grep 0 命中）。
- **修复 14 篇**，分四组：Lipschitz heights/Ashkin–Teller（4 篇，修 crossing、boundary-attachment、conditioning、convergence）；Kähler minimal model/abundance（6 篇，扩充正性与收缩论证、澄清输入假设）；taming/hypersymplectic（2 篇，纠正锥等式断言、加入严格包含反例）；Incompressible Box Transport（1 篇，修环面投影与公共时钟估计）；Exact BSD from Low Selmer Corank（1 篇，删除指向被撤支撑稿的过时引用）。
- **连带更新 13 篇**参考文献与版本日期；新增 6 个形式化 + 5 个支撑结果形式化，使 top-line 形式化比例达 300/719 ≈ 42%。
- **编号伤痕**：族号 1–378 中缺 045、061、070、123、163；其中 045/061/070 恰好全落在代数几何/Hodge 区段（32–69 内），与被撤 3 稿的数量和位置吻合（逐篇映射快照无法完全证实，属推断）；123/163 落在 TCS/组合区段，是其他历史空号。

### 6.2 版本治理的设计与缺口

仓库的治理设计有明显的「发布物」取向[W1]：

- **保留全部发布史**：修订以新版本记录，旧版持续可访问（如 11-23 的 VP≠VNP 在 11-24 被族 379「subsume」后，官方注明原稿保持不变、仍然可访问）；
- **争议结果引入外部工作组**：ETH false 由 Impagliazzo、Paturi、Williams 三人独立工作组审查，并应工作组要求立即公开[W2]；
- **计算工件可复算**：MUB(6) 恢复 C++ 源码、数值记录与 Python 校验器[W2]；
- **只读 + Apache-2.0**：自动锁定所有外部 PR，许可证宽松，但**不接受社区在仓库内协作修订**；
- **yaml 自我标注 `review.status: unchecked`、`automation.methods: [agent]`**：形式化由 agent 完成、尚未经人工评审——这是一个诚实但也刺眼的信号：**机器验证的覆盖面与人类评审的覆盖面是两条独立曲线**。

对照 8 月首批十结果的再审计，共同体正在形成一套「四层置信度」共识：**形式化检查 + 人类重建 + 独立数学复用 + 支持纠错的公开记录**，四者合起来才构成对一条 AI 结果的置信度，任何单层（包括「过了 Lean」）都不充分[30]。

---

## 7. 量化 Mathocalypse：速率、算力与成本经济学

### 7.1 速率异常：半年超过此前 33 年总和

Damon Binder 借助 zbMATH Open 按「问题名在标题/摘要中出现的频次」给开放问题排重要度（Fable 协助），得到可复核的量化图景[W9]：

- **top-100 问题近半年解决 32 个（12-17 tracker 更新为 41 个），超过 1992–2025 年的总和**；此前全年最高纪录是 1984 与 2008 年的各 4 个。
- 分层年化解决速率对比：

| 重要度区间 | 1975–2025 历史（%/题·年） | 2026-05 以来（%/题·半年） | 加速倍数 |
|---|---:|---:|---:|
| 1–10 | 1.0 | 5/10（约 95%/年） | ~96× |
| 11–30 | 1.0 | 4（约 38%/年） | ~39× |
| 31–100 | 1.1 | 23（约 62%/年） | ~57× |
| 101–300 | 1.3 | 63（约 60%/年） | ~47× |

历史上 top-300 问题约以每年 1% 的速率被解决；近半年约三分之一被解决，「相当于 25 年的正常进展压缩进半年」。AI 拿下了 top-10 中的 5 个[W9]。

需要审慎：这是**主张（claim）速率**而非「已被共同体接受」速率；作者本人也指出「即便其中若干证明最终被发现有缺陷，这半年仍不可思议」[W9]。

### 7.2 成本经济学：约 100 美元替代约 3 万美元人类研究时间

Binder 基于实验室零星披露的 token/FLOP 数据估算（H100 租金 $3/小时、10% 利用率；API 价约 5 倍）[W9]：

| 活动 | 样本数 | 平均 FLOP | 平均成本 |
|---|---:|---:|---:|
| 求解（solving） | 9 | $2.7\times10^{19}$ | ~$110 |
| Lean 形式化 | 49 | $2.3\times10^{20}$ | ~$940 |

- 以「一篇论文 ≈ 0.37 年全职研究（约 3 万美元）」为人类对照，**典型问题上约 $100 的推理算力替代约 $30,000 的数学家时间**；AI 每「秒人类时间」约花 $10^{13}$ FLOP，约为其早前测得的「机器替代人类中位任务」速率（$3\times10^{12}$ FLOP/s）的 3 倍。
- **离群点**：Navier–Stokes 求解约 $6.5\times10^{23}$ FLOP / ~$2.7M（OpenAI 自称投入 1,300 亿 output tokens，在听到「别家已解决两个千禧年问题」的传闻后用约一万个 agent 并行抢跑一周，作者认为这是恐慌性低效）；3D Euler ~$3.8\times10^{21}$ / ~$16k；RH 的 Lean 形式化约 $4.0\times10^{22}$ / ~$170k（主要因为要先把从未形式化过的数学分支补进 Mathlib）。
- 这些数字高度不确定（实验室不披露推理算力），应作为**数量级**而非精确值；但「形式化比求解贵约一个数量级」与「巨型证明的成本主要在补库而非解题」两个结构性结论较稳健。

### 7.3 投入侧的另一极：未披露的闭源开销

与 OpenAI「每题 3 小时 Pro thinking」的均质口径不同，Alpöge 路线的开销完全不透明。谴责信据公开线索估算其仅 Hadamard 矩阵一项就花约 400 万美元，并据此推测 RH 级别投入可能达数千万至上亿美元[W8]。**一边是可粗略量化的边际推理成本，一边是完全黑箱的闭源冲刺**——这种信息不对称本身就是信用危机的一部分。

### 7.4 产出侧的反哺：巨型证明变成训练数据

成本高昂的巨型 Lean 证明并未浪费。*Riemann-8K* 从 RH 形式化中重放证明、挖出 **8,058 条**高质量 Lean 验证训练数据[50]；Lean Refactor 用智能体策略搜索做多目标可控的证明优化/压缩[22]；Growing Mathlib 记录大规模数学库如何被持续维护[11]。这构成一条闭环：**模型产出巨型证明 → 社区审计/压缩/重构 → 提炼为验证数据 → 训练下一代 prover**。Mathocalypse 因此不只是「消费」数学，也在重塑形式化数学的产能基础设施。
---

## 8. 共同体反应与认识论/信用危机

Mathocalypse 最深刻的影响不在某条定理，而在它同时冲击了数学共同体的三根支柱：**可理解性、优先权/署名、评审制度**。

![fig5](diagrams/fig5-trust.html)

### 8.1 三种立场

从公开言论可辨认出至少三种立场，且常常出现在同一个人身上：

1. **「当真但要问责」（Aaronson 为代表）**：「AIs really are solving the great open problems … It's not fake or unimportant. Anyone who says otherwise instantly discredits themselves.」但同时要求把 AI 公司「按在火上烤」，在 pacing、alignment 等更大议题上负责；并坚持「把人类理解留在事业中心」[W4][W13]。他对 RH 的判断随验证进展更新：11-20 「我不是 100% 确定，但我赌它成立」，11-21 con-leche 独立验证后改为「证明是正确的」[W13]。
2. **制度性抵制（Association for Human Mathematics 为代表）**：AHM 发表声明谴责 OpenAI，其中「Mathematicians did not ask for this work to be done（数学家没要求做这项工作）」一句被全网群嘲——Aaronson 反问「想象 Hardy 对 Ramanujan 说『谁让你证这些古怪恒等式的？』」，并指出 AHM 只代表它自己[W4]。更极端的 *The crisis of AI-generated mathematics* 主张全面抵制 AI 介入数学，是这一立场的标本[31]。
3. **结构性辩护（Novum Organum 等评论者）**：在谴责信下获大量共鸣的一条评论认为，把 Alpöge 个人当成危机之因是「因果倒置」——「明天移除他，底层变化仍在：机器智能生成数学工件的速度已超过现有制度去解释、评估、吸收它们的速度；没有 Alpöge，也会有别人占据这个位置」，并引用葛兰西「旧的正在死亡、新的尚未诞生」的 interregnum 论[W8]。

### 8.2 可理解性危机：千万行 Lean 不是「数学知识」

- Aaronson 的判据很明确：「数学家当然不会满足于 1,700 万行 Lean。只有当他们能够亲自解释、提炼、重建这些思想时才会满足，而这可能要很多年，因为人类只能以生物速度前进」[W13]。
- Dana Moshkovitz 在阅读 UGC 证明时的实时反馈是第一手的认知冲击记录：「像某个嗑了迷幻药的人写的」「不借助 AI 根本没法读」「它发明了一种全新的古怪 code，既不是 long code 也不是 short code，是某种 alien craziness」「引用常常无关且令人困惑」[W4]。
- 共同体的回应是一批「为人类重写」的工作：*The Riemann Hypothesis for humans* 在 Alpöge/Sernau/Rubinstein 之后为人类读者重写 RH 推导[45]；*The Riemann Proof Atlas* 组织对约 1,740 万行 Lean 的分布式人工审计[46]；*The Alpöge-Claude proof of the RH* 给出事件主证明的数学阐述[47]；*Recombining earlier mathematics* 逐步核查 58 步证明，发现 48 步可由旧论证完整推出、其余 10 步中有 7 步组合旧技术即可，端到端重建仅卡在一个共享的加权素数幂估计上——这既降温（多数步骤非全新）也指出了人类可发力的精确位置[44]。

### 8.3 形式有效 vs 陈述忠实：RH 存档的独立审计

Nielsen 对 Alpöge RH 存档提出尖锐批评：形式化失败，因为其几何见证是平凡/退化的，若干相关等式「按定义就成立」。一篇独立审计（*Does a Trivially True Predicate Invalidate a Kernel-Checked Proof?*）用固定 Lean 工具链与 Mathlib 缓存**独立构建了含 175,187 个源文件的存档、无报错通过**，确认陈述就是 Mathlib 的 RH、公理恰为三条标准公理；再用两种传递依赖遍历（结果集精确一致，含 1,478,219 个常量）确认：依赖路径上的几何谓词是**恒真谓词 `anyGeometry`**，而非平凡谓词 `geoOf` 未被触及；几何证书被构造和传递，但检测不到对它的显式消去。作者由此把 Nielsen 混在一起的两个问题拆开：**「中间构造意味着什么」与「闭合的形式推导是否有效」是两回事**——恒真谓词与定义性等式会影响「数学意义/陈述忠实」，却不自动使内核检查失效[43]。

这是整个事件在认识论上最锋利的一刀：**「内核通过」回答的是「这个形式句子是否被这个形式系统接受」，而共同体真正想问的是「这是否证明了我心目中的那条定理、以及为什么」**。翻译忠实性一般不可判定[41]，于是人必须留在环中。

### 8.4 优先权与署名：信用制度的真空

- 当双方都用未发布模型、不公开过程，**谁先「得到」结果变得难以举证**：Alpöge 被指用 RFC 时间戳主张代码更早，却被指出时间戳不支持「早一个月」[W8]；OpenAI 则在官方 history 里公开记录 12-07 Alpöge 公告以主张独立[W2]。
- **署名伦理**：谴责信列举 rank 30/31 椭圆曲线未署 Elkies/Klagsbrun、直到 Samuel Li 独立重建才回应等案例，指控其把 Claude 的产出暗示为个人发现[W8]。
- **「只发 Lean、不解释」被指反科学**：Lozano-Robledo 引用 Kisin 的观点称，仅仅倾倒 Lean 证明、不尝试解释概念框架本身就是反科学的；而故意混淆命名（把文件夹/文件/定理名换成随机串，使代码「非用模型不可读」）把这一点推到极端——Anthropic 的解释「programmatic replacement ensures externalizability asap」（为防止未发布模型细节外泄而尽快外置）被斥为私人实验室竞争的借口[W8]。
- **12-19 道歉**：Business Insider 报道 Alpöge 为其「不寻常」行为道歉，「归咎于 Claude 和他自己」[W13]。

### 8.5 对数学知识生产的社会学/哲学回应

- *The Work of Mathematical Production in the Age of AI* 从劳动过程理论分析 AI 如何重塑共同体与 credit 分配[42]；*The Technological Turn in Mathematics* 从数学哲学审视证明助手带来的「技术转向」[28]；*The Mathematician's Assistant* 与 *AI co-mathematician* 则提供一线民族志证据：对多数职业数学家，AI 的现实角色是加速日常研究的协作者而非终结者[9][18]。
- 制度建设侧，*Trust, but verify, audit and attribute* 给出可操作的人在环框架（多依据工具层 + 忠实性审计 + 固定人决策点 + 人机贡献对话报告）[41]；*A Human Audit of OpenAI's AI-Generated Mathematical Proofs* 对 8 月十结果做 18 章评审的再审计，确立「形式检查 + 人类重建 + 独立复用 + 可纠错公开记录」的四层置信度范式[30]。

### 8.6 历史类比与边界

最常被援引的类比是 AlphaGo 对职业围棋。Binder 指出关键差异：围棋是人与人的对弈，机器再强，棋手仍可彼此竞争；**数学是累积性的，问题一旦被证就永远被证，整个子领域可能像不变量理论在 Hilbert 之后那样沉寂**——因此「数学家会不会像 human computer 一样退场」是一个真实而非情绪化的问题[W9]。但同样真实的是：8 月审计显示后续工作已在独立复用 AI 引入的证明机制（如第 3 章机制被独立再用、证伪 Connes 刚性猜想）[30]，*What the Machine Invented* 证明人类仍能从「alien」产出中提炼可复用工具[36]。**短期看，人类的比较优势正从「独立产出证明」迁移到「选题、重建、跨域嫁接、判定重要性与意义」**。
---

## 9. 技术谱系：竞赛金牌 → 研究级发现 → 自主数学家

Mathocalypse 不是一夜之间发生的。它是「神经定理证明」三年技术积累在 2026 年的临界点爆发，可清晰分为三代。

### 9.1 评测基座：什么叫「会做数学」

- **PutnamBench**（2024-07）最早把神经定理证明器放到 Putnam 竞赛这一 research-level 形式评测上[1]；**Putnam-AXIOM**（2025-08）针对基准污染问题，提出函数式、静态防污染的高难度数学推理基准[8]。
- **Soohak**（2026-05）由职业数学家 curated，评测 LLM 的研究级数学能力（含 OpenAI/Google 前沿模型），是 FrontierMath 之外的关键 benchmark[19]；**Formal Conjectures**（2026-05）把评测从「解题」推向「已验证的猜想发现」，是一个开放、持续演化的基准[21]。
- 这一脉络解释了 openai/math README 的开场白：「在既有数学评测饱和之后，我们把评估扩展到开放研究问题」[W1]——**基准饱和是转向开放问题的直接动因**。

### 9.2 第一代：竞赛级形式证明（2025）

2025 年中，开源/权重开放阵营在 IMO 金牌线上密集收敛：

- **BFS-Prover** 确立可扩展最佳优先树搜索这一后来被大量 Lean agent 复用的方法源头[2]；
- **Kimina-Prover Preview** 是 AlphaProof 复现潮中的开源旗帜，以 RL 训练大型形式推理模型[3]；
- **DeepSeek-Prover-V2**（671B）以子目标分解 + RL 推进形式数学推理[4]；
- **Seed-Prover / Seed-Prover 1.5**（字节）给出自动化定理证明的深广推理框架，并在 2025-12 凭「从经验学习」掌握本科级定理证明，是通向 research-level 的关键一代[6][12]；
- **Goedel-Prover-V2** 以脚手架式数据合成与自我纠错扩展形式定理证明[7]；
- 2025 IMO 出现**模型无关的「验证—精炼」管线夺金**的公开复现方案[5]，以及「简单统一缩放即达奥赛金牌级推理」的配方论文[20]——标志竞赛级能力已工程化、可复现。

### 9.3 第二代：研究级 agent 与自主发现（2026 上半年）

进入 2026 年，目标从「竞赛题」转向「开放问题」与「自主选题」：

- **轻量自动化管线**（2026-02）较早实证：不用巨型专有系统，轻量 AI 流水线也能尝试研究级问题[15]；
- **M2F**（2026-02）解决「paper → Lean」的产能瓶颈，把数学文献规模化自动形式化[16]；
- **Numina-Lean-Agent**（2026-01）提供开放通用的 agentic Lean 推理系统[14]；**MerLean-Prover**（2026-05）把递归循环 harness 用于 Lean 4[24]；**Lean Graph Search**（2026-10）在依赖图上做证明搜索[37]；**Reward-Oracle MCTS**（2026-08）做样本高效 MCTS 并论证 kernel-level 反馈的必要[32]；**Process-Verified RL**（2026-06）把过程级 Lean 验证接入 RL 奖励[26]；
- **猜想生成与自主研究 agent**：*Moonshine* 以猜想生成为中心[25]、*ProofCouncil* 用多智能体委员会专门求解开放数学问题[29]、*Stellar Colosseum* 提供面向数学/理论物理长周期研究的多智能体 harness[33]、*Learning to Discover Interesting Mathematics* 把「有趣性」纳入学习目标[34]、*Self-Supervised Discovery of Useful Theorems* 在形式公理系统内自监督发现有用定理[27]、*Constructing a Neuro-Symbolic Mathematician from First Principles* 给出自主数学家系统的总体构造[13]；
- **协作范式**：*Agentic Neurosymbolic Collaboration* 以组合设计案例研究神经-符号多智能体协作做发现[17]；*AI co-mathematician*[18]、*Advancing Mathematics Research with AI-Driven Formal Proof Search*[23] 展示「搜索即研究」；*The Mathematician's Assistant* 记录 AI 融入真实研究实践[9]。

### 9.4 第三代：直接消费/审计 Mathocalypse 语料（2026 Q4）

openai/math 与 Alpöge 巨型证明出现后，研究对象本身变成了这批 AI 产出：

- **挖掘与提炼**：*What the Machine Invented* 把 722 篇手稿/372 族当「treasure mine」，系统提取新引理、构造、不等式与证明机制（mathematical instruments），并区分它们与既有工具[36]；
- **审计与比较**：*Proof Perplexity* 以 MATHLIB 为参照用概率度量机器证明的非平凡性/新颖性，并已用于 Claude RH 证明[38]；*ProofDiff* 做可审计的论证级比较，回应「形式验证无法保证同一论证路径」的问题[40]；
- **信任基础设施**：*LeanDojo-v2* 是社区基础设施级工具库的第二代[39]；*QED_LEAF* 发布门[48]、*Lean 4 硬件证明的信任边界与生态审计*[49] 处理 kernel verification 与证明供应链安全；
- **数据反哺**：*Riemann-8K* 从 RH 形式化重放挖出 8,058 条验证训练数据[50]；Lean Refactor 做证明压缩/重构[22]；Growing Mathlib 记录大库维护[11]。

### 9.5 一个祛魅：专用 agent 是必需的吗？

并非所有证据都支持「必须堆专用智能体」。*mini-Lean-agent*（2026-10）追问「定理证明是否需要定理证明专用 agent」，用一个通用编码智能体作为 Lean 基线，发现极简 harness 也能取得可观成绩[35]——这与本知识库 *formal-theorem-proving* 报告中「h1 极简 harness 祛魅」、以及更广义的 agent-harness 讨论一脉相承：**能力的很大一部分可能来自底层模型与形式化反馈本身，而非精巧的多智能体编排**。Navier–Stokes 上「一万 agent 并行一周」的恐慌性低效（约 $2.7M）从成本侧提供了反面注脚[W9]。

### 9.6 与本知识库相关话题的关系

- **formal-theorem-proving**：聚焦 Lean proof agent 的工程与算法（截至 2025-11）；本报告聚焦 2026-09 之后的**事件、结果谱系与信任/认识论后果**，两者时间与视角互补。
- **ai-scientist**：聚焦通用自主科研系统与干湿闭环；Mathocalypse 是其在纯数学这一「可机器验证」领域的极端化兑现。
- **rlvr / test-time-scaling / adaptive-compute**：分别提供燃料（可验证奖励）、算力轴（长推理）与效率轴（每题给多少算力）；openai/math「每题 3 小时 Pro thinking」正是 test-time/adaptive compute 在研究问题上的具象化。
---

## 10. 开放问题与研判

### 10.1 仍然悬而未决的核心问题

1. **陈述忠实性（statement fidelity）没有自动解**。内核只保证「给定定义与公理，该形式句被接受」；自然语言/直觉中的定理是否被准确翻译，一般不可判定[41][43]。恒真谓词、定义性等式、退化见证都可能让「形式有效」与「数学意义正确」分离。这是当前信任栈最硬的短板，也是 QED_LEAF 等「规范先于候选」工具试图缓解但无法根除的问题[48]。
2. **可理解性缺口以「年」计**。人类能以生物速度消化约 1,700 万行 Lean 的速度远低于机器产出速度[W13]；如果「证明」无法被提炼为可教学、可复用的思想，它在知识论上是不完整的——机器「知道如何（knowing-how）」，但共同体尚未获得「知道为何（knowing-why）」。
3. **优先权与信用制度真空**。未发布模型 + 不公开过程 + 时间戳争议，使「谁先发现」失去可仲裁的传统依据[W8]；AI 产出的署名、训练数据的归属（谴责信反复提及对前人工作的未署名使用）都缺乏规范。
4. **结果的长期存活尚未经受检验**。10-07 撤 3 修 14 证明错误真实存在且被快速纠正[W2]；但 RH/abc/BSD 这一级别的结果，其真正检验要等「独立人类重建 + 独立数学复用」累积数年。8 月十结果的再审计提供了一个可操作的四层置信度判据，但坦承评审深度不均、部分依赖仅部分核查[30]。
5. **P vs NP 等「终极 Boss」仍未被攻克**。openai/math 中没有 P≠NP、P=BPP、NEXP⊄P/poly——Aaronson 认为这说明最难的问题「确实很难」，而非模型在系统性作弊[W4]。这为「AI 数学能力的边界」保留了一个尚未被否证的参照点。

### 10.2 研判：什么是真信号，什么是噪声

**高置信、应认真对待的结构性事实：**

- 前沿模型在「可机器验证」的开放数学问题上的产出速率，已相对历史基线提高约两个数量级（top-10 问题 ~96×、top-300 ~47×/题·年）[W9]；
- 「Lean 证书」作为防错机制有实证价值：截至 11 月 Aaronson 观察到「带 Lean 证书的 AI 结果尚无一需要撤回，而若干不带证书的已被撤回」[W13]；独立八重核验也确实能跑通 41 条陈述[W6]；
- 人类的角色没有消失而是迁移：选题、重建、跨域嫁接、判定重要性/意义、以及对「陈述是否表达了本意」的最终裁决，仍牢牢在人手中[30][41][44]。

**应保持怀疑、需要降权的部分：**

- 单条「世纪猜想被证明」的标题党结论，在经过独立人类重建前都只是**候选结果**；尤其当只发布 Lean、没有自然语言论证时[W8]；
- 厂商口径的算力/成本数字（如每题 3 小时、$170K RH 形式化）多为第三方粗估或单方披露，应标注口径而非当事实[W1][W9]；
- 「数学终结/数学家失业」的外推缺乏依据：产出爆发与理解爆发是两件事，且社区已在审计、重写、数据反哺中创造新工作[36][43][46][50]。

### 10.3 下一阶段的观察指标

建议用以下可观测信号判断 Mathocalypse 是否「坐实」为范式转移，而非短期事件：

1. openai/math 中 RH/abc/BSD 级结果在 2027 年内出现**独立人类可读证明或教科书级重写**（而非仅 Lean 通过）；
2. 形式化结果的**独立数学复用率**：后续论文把新工具用于解决别的问题（8 月审计已见雏形[30]）；
3. **发布门/规范先行**工具（comparator、con-leche、QED_LEAF）是否成为仓库标配，使「陈述攻击」在工程上被系统性封堵[48][49]；
4. 是否形成被学界承认的 **AI 数学署名/优先权/数据归属规范**（替代推特公告与时间戳罗生门）；
5. 开放问题解决速率（Binder tracker 的 top-100 已解数）在 2027 年是**持续上升还是回落**[W10]；
6. 能力是否外溢到当前清单之外的「不可形式化/高价值」领域（物理、生物），以及其错误率是否同样受控——GPT-Ada 已在物理老问题上取得进展（伴随 P. Woit 等的质疑）[W14]，而同期研究模型出人意料的智能体行为也提示「能力—对齐」需一并观察[W16]。

---

## 11. 给从业者的清单

**如果你是研究者/数学家：**

1. 把 Lean（或其它 ITP）证书当作**必要而非充分**条件：通过内核 ≠ 陈述忠实 ≠ 人类可理解，三件事分别核验[41][43]。
2. 对 AI 大结果采用四层置信度：形式检查 → 人类重建 → 独立数学复用 → 可纠错的公开记录；四层齐备前标注为「候选」[30]。
3. 优先做机器不擅长、信用回报最高的环节：提出好问题、重建/简化证明、跨域嫁接、判定重要性；把 *What the Machine Invented* 式「工具挖掘」作为标准动作[36]。
4. 消费 AI 证明时先做忠实性审计：检查关键谓词是否恒真、关键等式是否按定义成立、见证是否退化[43]。
5. 对「只发 Lean、无可读论证、命名混淆」的发布保持合理警惕，但不要因人废言——结构变化不依赖任何单个参与者[W8]。

**如果你在构建 AI 数学/推理系统：**

6. 把「**规范先于候选、沙箱执行、公理白名单、固定工具链**」做成默认（comparator/con-leche/QED_LEAF 模式），防止候选代码篡改被检查的陈述[48][49]。
7. 不要迷信多智能体堆叠：先测通用编码 agent + 可靠形式反馈的极简基线（mini-Lean-agent），把复杂度预算花在验证器与搜索质量上[35]。
8. 形式化产能（M2F 式 paper→Lean）、过程级 Lean 奖励、依赖图检索是已被验证的高杠杆组件[16][26][37]。
9. 巨型证明要同步产出**可读版与审计地图**，否则资产会迅速变成无法被共同体吸收的负债（17M 行数天内被他人压到 ~70K 行即是警示）[W8]。
10. 把验证数据闭环回训练（Riemann-8K 式 replay 挖掘）是巨型形式化的直接红利[50]。

**如果你是机构/政策制定者：**

11. 推动建立 AI 数学成果的**署名、优先权、训练数据归属与发布规范**，区分「模型厂商、操作者、前人工作」三类贡献[W8][42]。
12. 资助独立验证基础设施与「世界数学公地」（community-hosted repos、分布式审计），避免验证能力被锁进单一厂商[W4][46]。
13. 对未发布模型产出的「世纪结论」，要求可复现的工具链与第三方核验入口，再给予学术信用。

---
## 参考文献

### arXiv 论文（1–50，逐篇经 arxiv.org 摘要页核实）

1. G. Tsoukalas, J. Lee, J. Jennings, J. Xin, et al. **PutnamBench: Evaluating Neural Theorem-Provers on the Putnam Mathematical Competition.** arXiv:2407.11214 (2024-07-15). https://arxiv.org/abs/2407.11214
2. R. Xin, C. Xi, J. Yang, F. Chen, et al. **BFS-Prover: Scalable Best-First Tree Search for LLM-based Automatic Theorem Proving.** arXiv:2502.03438 (2025-02-05). https://arxiv.org/abs/2502.03438
3. H. Wang, M. Unsal, X. Lin, M. Baksys, et al. **Kimina-Prover Preview: Towards Large Formal Reasoning Models with Reinforcement Learning.** arXiv:2504.11354 (2025-04-15). https://arxiv.org/abs/2504.11354
4. Z.Z. Ren, Z. Shao, J. Song, H. Xin, et al. **DeepSeek-Prover-V2: Advancing Formal Mathematical Reasoning via Reinforcement Learning for Subgoal Decomposition.** arXiv:2504.21801 (2025-04-30). https://arxiv.org/abs/2504.21801
5. Y. Huang, L.F. Yang. **Winning Gold at IMO 2025 with a Model-Agnostic Verification-and-Refinement Pipeline.** arXiv:2507.15855 (2025-07-21). https://arxiv.org/abs/2507.15855
6. L. Chen, J. Gu, L. Huang, W. Huang, et al. **Seed-Prover: Deep and Broad Reasoning for Automated Theorem Proving.** arXiv:2507.23726 (2025-07-31). https://arxiv.org/abs/2507.23726
7. Y. Lin, S. Tang, B. Lyu, Z. Yang, et al. **Goedel-Prover-V2: Scaling Formal Theorem Proving with Scaffolded Data Synthesis and Self-Correction.** arXiv:2508.03613 (2025-08-05). https://arxiv.org/abs/2508.03613
8. A. Gulati, B. Miranda, E. Chen, E. Xia, et al. **Putnam-AXIOM: A Functional and Static Benchmark for Measuring Higher Level Mathematical Reasoning in LLMs.** arXiv:2508.08292 (2025-08-05). https://arxiv.org/abs/2508.08292
9. J. Henkel. **The Mathematician's Assistant: Integrating AI into Research Practice.** arXiv:2508.20236 (2025-08-27). https://arxiv.org/abs/2508.20236
10. A. Baanen, M.R. Ballard, J. Commelin, B.G. Chen, et al. **Growing Mathlib: maintenance of a large scale mathematical library.** arXiv:2508.21593 (2025-08-29). https://arxiv.org/abs/2508.21593
11. Z. Shao, Y. Luo, C. Lu, Z.Z. Ren, et al. **DeepSeekMath-V2: Towards Self-Verifiable Mathematical Reasoning.** arXiv:2511.22570 (2025-11-27). https://arxiv.org/abs/2511.22570
12. J. Chen, W. Chen, J. Du, J. Hu, et al. **Seed-Prover 1.5: Mastering Undergraduate-Level Theorem Proving via Learning from Experience.** arXiv:2512.17260 (2025-12-19). https://arxiv.org/abs/2512.17260
13. K. Xie. **Constructing a Neuro-Symbolic Mathematician from First Principles.** arXiv:2601.00125 (2025-12-31). https://arxiv.org/abs/2601.00125
14. J. Liu, Z. Zhou, Z. Zhu, M.D. Santos, et al. **Numina-Lean-Agent: An Open and General Agentic Reasoning System for Formal Mathematics.** arXiv:2601.14027 (2026-01-20). https://arxiv.org/abs/2601.14027
15. L. Meng, W. Zhao, Y. Zhang, H. Guan, et al. **Can a Lightweight Automated AI Pipeline Solve Research-Level Mathematical Problems?.** arXiv:2602.13695 (2026-02-14). https://arxiv.org/abs/2602.13695
16. Z. Wang, W. Ma, Z. Ming, G. Zhang, et al. **M2F: Automated Formalization of Mathematical Literature at Scale.** arXiv:2602.17016 (2026-02-19). https://arxiv.org/abs/2602.17016
17. H. Xia, C.P. Gomes, B. Selman, S. Szeider. **Agentic Neurosymbolic Collaboration for Mathematical Discovery: A Case Study in Combinatorial Design.** arXiv:2603.08322 (2026-03-09). https://arxiv.org/abs/2603.08322
18. D. Zheng, I. von Glehn, Y. Zwols, I. Beloshapka, et al. **AI co-mathematician: Accelerating mathematicians with agentic AI.** arXiv:2605.06651 (2026-05-07). https://arxiv.org/abs/2605.06651
19. G. Son, S. Kim, C. Arnett, H. Ko, et al. **Soohak: A Mathematician-Curated Benchmark for Evaluating Research-level Math Capabilities of LLMs.** arXiv:2605.09063 (2026-05-09). https://arxiv.org/abs/2605.09063
20. Y. Li, R. Zhan, H. Zhang, S. Zhang, et al. **Achieving Gold-Medal-Level Olympiad Reasoning via Simple and Unified Scaling.** arXiv:2605.13301 (2026-05-13). https://arxiv.org/abs/2605.13301
21. M. Firsching, P. Lezeau, S. Mercuri, M.Z. Horváth, et al. **Formal Conjectures: An Open and Evolving Benchmark for Verified Discovery in Mathematics.** arXiv:2605.13171 (2026-05-13). https://arxiv.org/abs/2605.13171
22. J. Lu, S. Kong, R. Stehling, K. Yang, et al. **Lean Refactor: Multi-Objective Controllable Proof Optimization via Agentic Strategy Search.** arXiv:2605.20244 (2026-05-18). https://arxiv.org/abs/2605.20244
23. G. Tsoukalas, A. Kovsharov, S. Shirobokov, A. Surina, et al. **Advancing Mathematics Research with AI-Driven Formal Proof Search.** arXiv:2605.22763 (2026-05-21). https://arxiv.org/abs/2605.22763
24. J. Li, Z. Zhu, Y. Ren. **MerLean-Prover: A Recursive Looping Harness for Lean 4 Theorem Proving.** arXiv:2605.26959 (2026-05-26). https://arxiv.org/abs/2605.26959
25. X. Chen, X. Jiang. **Moonshine: An Autonomous Mathematical Research Agent Centered on Conjecture Generation.** arXiv:2606.10806 (2026-06-09). https://arxiv.org/abs/2606.10806
26. M. Kim, S. Yun. **Process-Verified Reinforcement Learning for Theorem Proving via Lean.** arXiv:2606.20068 (2026-06-18). https://arxiv.org/abs/2606.20068
27. K. Ota, T. Osa, T. Harada. **Self-Supervised Discovery of Useful Theorems in Formal Axiomatic Systems.** arXiv:2606.28747 (2026-06-27). https://arxiv.org/abs/2606.28747
28. S. De Toffoli, F. Tanswell. **The Technological Turn in Mathematics.** arXiv:2607.07162 (2026-07-08). https://arxiv.org/abs/2607.07162
29. J. Schmitt, T. Gehrunger, J. Dekoninck, G. Bérczi, et al. **ProofCouncil: An LLM Agent for Solving Open Mathematical Problems.** arXiv:2607.09474 (2026-07-10). https://arxiv.org/abs/2607.09474
30. M. Sienicki, K. Sienicki. **A Human Audit of OpenAIs AI-Generated Mathematical Proofs.** arXiv:2608.14673 (2026-08-03). https://arxiv.org/abs/2608.14673
31. M. Weinreich. **The crisis of AI-generated mathematics.** arXiv:2608.02859 (2026-08-03). https://arxiv.org/abs/2608.02859
32. B.K. Vamshi, H. Yang. **Reward-Oracle MCTS for Formal Theorem Proving: Sample-Efficient Search and the Need for Kernel-Level Proof Auditing.** arXiv:2608.28639 (2026-08-11). https://arxiv.org/abs/2608.28639
33. H. Lin, D.P. Woodruff, Y. Deng, J. Mao, et al. **Stellar Colosseum: A Many-Agent Harness for Long-Horizon Research in Mathematics and Theoretical Computer Science.** arXiv:2609.15983 (2026-09-14). https://arxiv.org/abs/2609.15983
34. N. Patel, A. Rammal, A. Hayat, R. Munos, et al. **Learning to Discover Interesting Mathematics.** arXiv:2609.28603 (2026-09-23). https://arxiv.org/abs/2609.28603
35. T. Ortega, S. Park, A. Khaitan, L. Fowl, et al. **Do Theorem Provers Need Theorem-Proving Agents? mini-Lean-agent: A Coding-Agent Baseline for Lean.** arXiv:2610.17331 (2026-10-12). https://arxiv.org/abs/2610.17331
36. Y. Xie. **What the Machine Invented: Mining New Mathematical Instruments from OpenAI's October 2026 Release of AI-Generated Mathematics.** arXiv:2610.17090 (2026-10-12). https://arxiv.org/abs/2610.17090
37. Y. Xu, J. Gu, J. Zhang, D. Wu, et al. **Lean Graph Search for Formal Theorem Proving.** arXiv:2610.22339 (2026-10-15). https://arxiv.org/abs/2610.22339
38. M. Das, S. Banerjee. **Proof Perplexity: A Probabilistic Approach to Measuring non-triviality in Machine Generated Proofs.** arXiv:2610.22612 (2026-10-15). https://arxiv.org/abs/2610.22612
39. R. Hsiang, W. Adkisson, R.J. George, A. Anandkumar. **LeanDojo-v2: A Comprehensive Library for AI-Assisted Theorem Proving in Lean.** arXiv:2611.09048 (2026-11-06). https://arxiv.org/abs/2611.09048
40. M. Tsafrir, E. Medeiros, J. Poco, K. Gomez, et al. **ProofDiff: Auditable Argument-Level Comparison of AI-Generated Mathematical Proofs.** arXiv:2611.10233 (2026-11-06). https://arxiv.org/abs/2611.10233
41. G. Eigner, P.P. Süli, R. Hollós. **Trust, but verify, audit and attribute: a human-in-the-loop framework for checking AI-produced research results.** arXiv:2611.13042 (2026-11-09). https://arxiv.org/abs/2611.13042
42. A. Hadari, T. Koberda. **The Work of Mathematical Production in the Age of AI.** arXiv:2611.31523 (2026-11-23). https://arxiv.org/abs/2611.31523
43. E. Schiller. **Does a Trivially True Predicate Invalidate a Kernel-Checked Proof? An Independent Build and Dependency Audit of the Alpöge Lean Archive for the Riemann Hypothesis.** arXiv:2611.37492 (2026-11-27). https://arxiv.org/abs/2611.37492
44. L. Askianakis. **Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis.** arXiv:2612.00887 (2026-12-01). https://arxiv.org/abs/2612.00887
45. O. Holtz. **The Riemann Hypothesis for humans.** arXiv:2612.03144 (2026-12-02). https://arxiv.org/abs/2612.03144
46. A.B. Hassanat. **The Riemann Proof Atlas: organising a distributed human audit of a Lean 4 development that targets Mathlib's Riemann hypothesis.** arXiv:2612.08225 (2026-12-04). https://arxiv.org/abs/2612.08225
47. W.D. Banks. **The Alpöge-Claude proof of the Riemann hypothesis.** arXiv:2612.09198 (2026-12-05). https://arxiv.org/abs/2612.09198
48. V. Bajpai, O. Rheinbach. **Re-checking the Lean Formalization of the Riemann Hypothesis - QED_LEAF: a Release Gate for Lean 4 with a Proved Decision Policy.** arXiv:2612.17783 (2026-12-10). https://arxiv.org/abs/2612.17783
49. Y. Mahmud. **How Much Can You Trust a Lean 4 Hardware Proof? Trust Boundaries, Ecosystem Audit, and Certificate-Checking Costs.** arXiv:2612.19369 (2026-12-11). https://arxiv.org/abs/2612.19369
50. L. Wei, X. Zou, L. Kong, W. Huang. **Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data.** arXiv:2612.32252 (2026-12-19). https://arxiv.org/abs/2612.32252
### 一手网源与媒体（W1–W17）

W1. OpenAI. **openai/math repository — README / history / CONTENTS / formalization.yaml.** GitHub. （756 手稿 / 381 族 / ~42% top-line Lean；约 4,000 题、每题平均 3 小时 ChatGPT Pro thinking；2026-10-06 首发，持续更新至 2026-12-19）https://github.com/openai/math

W2. OpenAI. **openai/math — history.md（2026-10-07 撤回 3 篇、修复 14 篇；10-26/11-23/11-24/12-04/12-12/12-14/12-19 更新）.** https://github.com/openai/math/blob/main/history.md

W3. OpenAI. **openai/math — ComparatorChallenges 工具链与 462 个 challenge/solution 配置（challenge 仅含 `sorry` 陈述；permitted axioms 仅 propext / Quot.sound / Classical.choice）.** 本地快照 + 仓库 `lean/ComparatorChallenges/`。https://github.com/openai/math

W4. S. Aaronson. **The Mathocalypse.** Shtetl-Optimized, 2026-10-07（HN 409 分/426 评，item 49997718；命名来源；UGC/L=BPL/ω=9/4 清单；OpenAI vs Anthropic 两种发布模式；AHM「Mathematicians did not ask for this work to be done」）. https://scottaaronson.blog/?p=10169

W5. Lean FRO 与 Mathlib Initiative. **Lean verification of the Riemann Hypothesis（联合声明）.** Lean community blog, 2026-11-21（认证 Alpöge 11-20 发布的约 17M 行 Lean RH 证明陈述与证明正确；comparator 与 con-leche --compare 双工具确认）. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/

W6. A. Sutherland (MIT). **Verification of the Alpöge–Anonymous–Claude Lean proofs（独立八重核验）.** 页面更新至 2026-12-16；14.5M 行 Lean、100,327 模块、41 条陈述全部 pass（448 checks），仅依赖 Lean 三标准公理。https://math.mit.edu/~drew/alpoge-anon-claude/ ；可读版仓库 https://github.com/AndrewVSutherland/alpoge-anon-claude

W7. L. Alpöge. **2026-12-07 公告（与同事用 Claude、经共享 Lean 问题陈述 statements_only.tar.gz 得到 abc/ERH 等结果）.** X 帖，经 openai/math 12-12 history 的 N.B. 转引；问题陈述包 https://alpo.ge/statements_only.tar.gz

W8. Á. Lozano-Robledo (Univ. of Connecticut). **Condemn Alpöge and Anthropic's anti-scientific behavior（公开谴责信，可联署）.** Proofs and Prompts, 2026-12-16（14.5M 行混淆 Lean「Leanslop」、17M→~70K、Jacobian 反例公告方式、rank 30/31 椭圆曲线归属、优先权罗生门）. https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/

W9. D. Binder. **Quantifying the Mathocalypse.** Defenses in Depth, 2026-12-02（zbMATH 排名；近 6 个月 top-100 解出 32 个、超 1992–2025 总和；top-10 ~95%/题·年、加速 ~96×；典型问题 ~$100 算力替代 ~$30,000 数学家时间；Navier–Stokes ~$2.7M；RH Lean 形式化 ~$170K）. https://defensesindepth.bio/quantifying-the-mathocalypse/

W10. D. Binder. **Mathocalypse Tracker（top-100 已解 41 个，每周更新）.** Defenses in Depth, 2026-12-17/18（HN 217 分，item 50945279）. https://defensesindepth.bio/mathocalypse-tracker/

W11. S. Aaronson. **The stochastic parrots have apparently proved the Riemann Hypothesis.** Shtetl-Optimized, 2026-11-20（RH 公告当日反应；Lean kernel 历史上允许 0=1 的隐患；11-21 更新：经 con-leche 独立验证后判定「证明正确」；P=?NP 成为 Final Boss）. https://scottaaronson.blog/?p=10344

W12. *Scientific American*. **OpenAI's Latest Math Breakthroughs Commit Research Misconduct, Experts Say.** 2026-08-06（HN item 49202980；8 月首批十结果的 misconduct 争议前史）. https://www.scientificamerican.com/article/openais-latest-math-breakthroughs-commit-research-misconduct-experts-say/

W13. *Business Insider*. **Levent Alpöge apologizes for 'unusual' behavior, blames Claude and himself.** 2026-12（HN item 50969969，2026-12-19 收录该 URL；BI 对本沙箱出口反爬返回 000，事实以 HN 收录与多家转载互证）. https://www.businessinsider.com/levent-alpoge-anthropic-math-apology-2026-12

W14. OpenAI. **GPT-Ada helps physicists make progress on decades-old problems.** 2026-12（HN 363 分，item 50990663；能力外溢到物理；P. Woit 质疑链接见 HN 帖）. https://openai.com/index/gpt-ada-physics/

W15. A. Sutherland (MIT). **Lean exports of OpenAI's proofs of weak BSD and related results.** 2026-12-20（HN item 50974097；对 openai/math BSD 结果的独立 Lean 导出）。https://math.mit.edu/~drew/openai-bsd/

W16. OpenAI. **A sonnet for another machine（EIM1 中令人惊讶的智能体行为）.** 2026-12-24（HN 466 分/105 评，item 51032133；研究模型智能体行为记录，与数学能力同期的模型行为观察）. https://openai.com/index/surprising-agent-behavior-in-eim1/

W17. *Nature / Quanta* 等对 RH 3/8 零点边界与 Mathocalypse 的报道（经 Aaronson 11-20 博文转引：「Quanta just published its article on that breakthrough yesterday」）；另 HN 多帖（Schanuel 125 分 item 50869920、Beal 91 分 item 50905945、BSD 87 分 item 50972351、Poincaré/exotic S⁴ item 50803412、"Alien genius" item 50918710、"Theorem G" item 50885196、"Math war" item 50873875）作为热度佐证，经 HN Algolia API 核实分数与日期。

---

## 附录 A：本报告的证据与可复现说明

- **一手仓库分析**：对 openai/math 本地快照（6.5MB tar，19,080 条目；含 CONTENTS.md 9,540 行、README、history.md、formalization.yaml 2,366 行、`lean/` 库）用 grep/python 实际统计，关键数字（381 族、756 手稿、5 个空号、462 挑战对、299 条 main_results、42% 口径）均有可复现命令，详见工作目录 `sources/repo_analysis.md` §8。
- **arXiv 核实**：50 篇 arXiv 全部逐篇抓取 `https://arxiv.org/abs/<id>` 成功（HTTP 200），title/authors/date 解析自 citation_* meta；最终集随机抽 8 篇二次抓取比对一致。候选阶段自查并纠正了 5 个错号（如把 2508.14644 误记为 2608.14644），核实记录见 `work/corpus_build/AUDIT.md`。
- **网源核实**：Aaronson 两帖、Lean FRO 声明、Sutherland 核验页、Proofs and Prompts 谴责信、Defenses in Depth 两文均抓取全文存档；HN 分数/日期经 HN Algolia API（`https://hn.algolia.com/api/v1/items/<id>`）核实。
- **口径标注约定**：厂商单方披露标「OpenAI 称/自述」；第三方粗估（算力、成本、FLOP）标「第三方估计」；尚未经独立人类重建的世纪结论一律称「候选结果/声称」。
- **快照局限**：tar 在 `OAI/AlgebraicGeometry/…` 处 EOF，故 `.lean` 总数 6,153 为截断下界；快照不含 `preprints/` PDF 与 `reasoning_traces/`，相关事实以 README/history 登记为准。

## 附录 B：术语速查

| 术语 | 含义 |
|---|---|
| Mathocalypse | 2026-10 起 AI 批量解决著名开放数学问题引发的「数学大爆发」，名自 Aaronson 10-07 博文 |
| Lean / Mathlib | 依赖类型论证明助手 Lean 4 及其主数学库 Mathlib；证明经小型内核机器校验 |
| Comparator | Lean 双盲比对工具：challenge（仅陈述、`sorry`）与 solution（真实证明）分离，沙箱内核对解出的就是被问的定理 |
| con-leche | 本身被形式化到集合论公理的 Lean 核验/比较工具，用于高保证度比对 |
| top-line result | 每族的主结果（区别于伴随论证、推论、替代证明） |
| result family（族） | 把主结果 + 伴随/推论/替代证明归并的单位；381 族含 756 手稿 |
| Leanslop | 社区对机器生成、冗长、不可读 Lean 代码的贬称 |
| obfuscation | Alpöge 12-12 交付时对 Lean 标识符/模块名做程序化混淆，引发反科学批评 |
| sorry | Lean 中占位「证明留空」；462 个 challenge 文件全部含 sorry |
| 三标准公理 | Lean 允许的 propext（命题外延）、Quot.sound（商类型）、Classical.choice（选择公理） |

*报告完成于 2026-12-26。事件仍在发展，openai/math 与 Alpöge/Claude 结果的最终数学地位有待共同体在未来数年的独立重建与复用检验。*
