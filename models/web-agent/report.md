# 浏览器智能体（Web Agents）前沿技术报告：当大模型学会「自己上网」

> 从 WebGPT 到 Operator，从 DOM 与像素之争到多轮强化学习自我进化——一篇把「网页劳动力」讲透的报告。
>
> 报告日期：2026-12-03 ｜ 信源：**49 篇 arXiv 原始论文（编号经 arxiv.org 摘要页逐一核实，0 错号）+ 14 个厂商/机构一手信源（官网公告、官方仓库、安全白皮书原文）** ｜ 所有关键数字均标注出处，无法在一手域名闭环的流传说法一律进入第 9 节「信源审计与勘误」，不予采信。

## 目录

0. 执行摘要：为什么浏览器智能体值得单独成篇
1. 定义与边界：Web Agent 到底是什么，不是什么
2. 四年谱系：从 WebGPT 到「自我进化的网页劳动力」
3. 两条感知路线之争：DOM / 可访问性树 vs 纯视觉像素
4. 基准体系与评测祛魅：分数为什么会「骗人」
5. 能力从哪来：从提示工程到端到端多轮强化学习
6. 系统与开源栈：Agent 的「手」「眼」与云端浏览器
7. 安全：当浏览器被搬上服务器，提示注入与 RCE
8. 中国生态：模型不弱、产品分化、治理先行
9. 产业收敛与信源审计：独立产品为何只活了六个月
10. 开放问题与 18 条落地 Checklist
- 参考文献（arXiv 已核实 / 厂商一手 / 安全与治理）

---

## 0. 执行摘要：为什么浏览器智能体值得单独成篇

**浏览器智能体（Web Agent / Browser Agent）** 指能以自然语言指令为目标，自主在真实网页上完成「打开链接、阅读、检索、点击、填写、跨页比对、下单提交」等多步操作的大模型系统。它是 2024 年底以来商业化声量最大、论文增长最快的 Agent 形态之一，却长期被本知识库的桌面 GUI Agent 报告（`gui-agent`，OSWorld / UI-TARS 视角）顺带提及——浏览器只在基准名单里出现，从未作为独立主题。

本篇把它独立出来，给出五个判断：

1. **它有自成体系的一条研究主线。** 从 2021 年 OpenAI WebGPT（浏览器辅助问答）、2022 年 WebShop，到 2023 年 Mind2Web / WebArena / SeeAct / Set-of-Mark，再到 2024 年三巨头 90 天内连环入局（Anthropic computer use → Google Mariner → OpenAI Operator）和 2025 年的多轮强化学习浪潮（WebRL、WebAgent-R1、WebSailor、WebDancer），文献、基准、开源栈完全独立于桌面 GUI。
2. **核心矛盾是「grounding（接地定位）」而非「推理」。** SeeAct 的经典实验表明：GPT-4V 在 Mind2Web **实时网站**上，若由人工把它的文字计划接地到页面元素，成功率达 **51.1%**；让模型自己接地则大幅下滑 [2401.01614]。「想得对但点错位置」是这个领域区别于纯推理任务的根本难点。
3. **能力在 2024–2025 经历了一次真实的跃迁，但主要由训练范式驱动。** WebRL 用自进化在线课程 RL，把开源 Llama-3.1-8B 在 WebArena-Lite 上的成功率从 **4.8% 提到 42.4%**，超过 GPT-4-Turbo 的 17.6% [2411.02337]；WebAgent-R1 仅用二值结果奖励做端到端多轮 RL，把 Qwen-2.5-3B 从 6.1% 提到 33.9%、Llama-3.1-8B 从 8.5% 提到 44.8%，并超过 OpenAI o3 [2505.16421]。开源模型第一次在网页任务上系统性逼近乃至反超闭源 API。
4. **评测正在被「祛魅」。** 2026 年的人工审计发现：WebArena-Lite 上自动评分器普遍漏判，人工复核能找回 **5.45–8.49 个百分点**的成功率，失败轨迹里充斥「滚动循环、探索未完成」[2610.01491]；而把在线 RL 训出的手机 GUI 智能体放到与训练环境渐远的场景，增益沿「未见实例→未见模板→未见应用」阶梯**单调衰减到 0**[2603.07432]。「榜单分数」与「真实泛化」之间的鸿沟，是 2026 年最该警惕的事。
5. **产业形态在 6 个月内完成了一次收敛。** OpenAI 2025-01 发布的独立产品 Operator，到 **2025-07-17 即被并入 ChatGPT agent、独立站点关停**，前后约半年 [openai.com 一手]。浏览器智能体作为「独立浏览器/独立产品」的窗口正在关闭，作为「通用智能体的一项工具能力 + 云端执行基础设施」沉淀下来。与此同时，把浏览器搬上服务器带来了真实的远程代码执行风险——腾讯玄武实验室在累计服务超 10 亿用户的多款 AI 产品服务端浏览器中实测出 4 个 RCE [玄武白皮书 2026-02]。

> **与知识库既有话题的边界**：本篇专注**浏览器内、面向 Web 标准（DOM / URL / CDP）**的智能体；`gui-agent` 专注**操作系统级桌面/手机**（OSWorld、UI-TARS、像素控制任意应用）；`coding-agents` 专注代码仓库任务；`agent-harness` 讲通用脚手架；`test-time-scaling` 讲推理算力。浏览器智能体与它们在「感知接地」「在线环境」「服务端浏览器安全」三处有独特问题，这正是本篇的重心。

---

## 1. 定义与边界：Web Agent 到底是什么，不是什么

### 1.1 形式化：一个部分可观测的网页 MDP

把一次网页任务形式化为马尔可夫决策过程：在第 $t$ 步，智能体从浏览器拿到**观测** $o_t$（截图、可访问性树、DOM 或 URL），结合指令 $g$ 与历史，输出一个**动作** $a_t$（点击元素、键入、滚动、跳转、标签页管理，或调用程序合成出的脚本）；环境（真实浏览器 + 网站）执行后返回新观测 $o_{t+1}$，直到任务完成或耗尽步数预算，由一个**评判器**依据最终页面状态或答案判定成败。

$$
o_t = \text{Observe}(\text{Browser}),\qquad
a_t = \pi_\theta(g, o_1, \dots, o_t),\qquad
o_{t+1} = \text{Env}(a_t)
$$

它有四个区别于普通聊天机器人的本质特征：

- **部分可观测、状态在外部**：关键信息藏在需要点击/滚动/登录后才出现的页面里，模型必须主动改变世界才能获取信息；
- **动作不可逆且改变世界状态**：下单、发贴、提交表单是写操作，错误无法靠「重新生成」撤销；
- **环境非平稳、由第三方控制**：网站随时改版、有反爬、有验证码、会注入不可信内容；
- **长程、复合误差**：一个任务常需 10–50 步，每一步都是一个误差累积点，单步 95% 正确率经过 30 步后只剩约 21%。

### 1.2 与三个近邻概念的边界

| 维度 | 浏览器智能体 Web Agent | 桌面 GUI Agent | RPA（机器人流程自动化） |
|---|---|---|---|
| 作用对象 | 浏览器内网页（DOM/URL/CDP） | 整个 OS、任意应用 | 固定业务系统的 UI/API |
| 感知方式 | 可访问性树 / DOM / 截图混用 | 主要靠截图 + 坐标 grounding | 选择器/接口，确定性 |
| 任务性质 | 非结构化、判断型、页面常变 | 跨应用、开放式 | 高重复、流程稳定 |
| 适配成本 | 近乎零站点配置 | 零配置但易脆 | 需逐流程开发维护 |
| 代表 | Operator、browser-use、Mariner | Claude computer use、UI-TARS | UiPath、Power Automate |

- **vs 桌面 Computer Use**：OpenAI CUA、Anthropic computer use 用同一套「截图+鼠标键盘」控制**整个屏幕**，浏览器只是其中一个应用；而 browser-use、Playwright MCP、早期 SeeAct 直接消费浏览器的结构化表示，更快更便宜。两者在 2025 年明显合流（一个智能体按需在「浏览器结构化动作」与「系统级像素动作」间切换）。
- **vs Deep Research / 测试时扩展**：Deep Research（以及 WebDancer、WebSailor 所对标的 DeepResearch）侧重**多步信息检索与综合**，可视为 Web Agent 在「只读研究」子任务上的特化；通用 Web Agent 还要处理写操作、表单、交易。
- **vs RPA**：行业现实是「Agent 思考 + RPA 执行」的混合，而非替代——RPA 在稳定遗留系统仍可靠，Agent 在频繁变更的非结构化页面占优。

> diagrams/1-loop.html

> 读图 1：浏览器智能体的「感知—规划—行动」闭环，以及结构化（DOM/可访问性树）与视觉（截图 grounding）两条感知路线如何汇入同一个执行层（CDP/Playwright）。闭环每转一圈的延迟、token 成本与接地误差，决定了系统的经济性与可靠性。


---

## 2. 四年谱系：从 WebGPT 到「自我进化的网页劳动力」

浏览器智能体不是 2025 年凭空出现的。把 2021–2026 的关键节点串起来，能看到一条「**问答 → 模拟环境 → 真实网站 grounding → 三巨头入局 → 原生模型与 RL 自我进化**」的清晰脉络。

### 2.1 萌芽期（2021–2022）：浏览器作为问答的外挂

- **WebGPT（OpenAI, 2021-12，arXiv:2112.09332）**：让模型用类搜索引擎的文本浏览器（搜索、点击链接、引用）辅助回答长问题，并用**人类反馈**微调。它第一次证明「模型可以自主浏览网页来完成认知任务」，但动作空间是简化文本命令，不操作真实图形页面。
- **WebShop（2022-07，arXiv:2207.01206）**：构建了一个含 118 万真实商品、可交互的电商模拟环境，要求智能体按自然语言指令完成「搜索—选择—配置—下单」全流程并以属性匹配打分。它把研究焦点从「读网页」推向「**在网页上采取改变状态的动作**」，成为后来 RL 方法（如 Agent Q）的标准试验场。

### 2.2 奠基期（2023）：数据集、环境与 grounding 概念成型

2023 年是这个领域的「基准元年」，三块基石同年出现：

- **Mind2Web（OSU，2023-06，arXiv:2306.06070）**：跨 137 个网站、10 种领域的 2,350 个开放式任务，首次用**真实世界网站的众包轨迹**做离线泛化评测，提出「候选元素 + 动作预测」的通用智能体范式。
- **WebArena（CMU，2023-07，arXiv:2307.13854，ICLR 2024）**：自托管四个**功能完整**的网站副本（电商、Reddit 式论坛、GitLab、CMS/Wiki），812 个长程任务，按**最终功能状态**自动判分。GPT-4 时代最佳智能体成功率仅约 14.4%，而人类约 78.2%——这个巨大鸿沟定义了此后两年的研究目标。
- **Set-of-Mark（SoM，2023-10，arXiv:2310.11441）**：给图像中每个可交互元素叠加视觉标记（编号/框/蒙版），把「在连续像素上定位」转化为「选择一个离散标记」，显著释放 GPT-4V 的视觉 grounding 能力，成为几乎所有视觉派智能体的标准前处理。
- **SeeAct（2024-01，arXiv:2401.01614）**：提出「理解—规划—接地」的 GPT-4V 通用网页智能体，并在 Mind2Web 上首次系统区分**离线（缓存页面）与在线（实时网站）**评测。其人工接地实验（51.1%）确立了本领域的核心命题：**瓶颈在 grounding，不在推理**。

### 2.3 爆发期（2024）：多模态 grounding、巨头入场、环境扩容

- **WebVoyager（2024-01，arXiv:2401.13919）**：基于 15 个真实网站、用 Set-of-Mark + GPT-4V 端到端完成任务，并用 GPT-4V 做自动评判（与人类 85.3% 一致）。**原始论文报告的端到端任务成功率为 59.1%**——注意这是 2024 年初的 GPT-4V 基线，并非网上流传的「97%」（后者是 2025–2026 更强模型在该基准趋于饱和的口径，见第 4 节审计）。
- **VisualWebArena（2024-01，arXiv:2401.13649）** 与 **WorkArena（2024-03，arXiv:2403.07718）**：前者加入视觉信息（图片/地图/图表）才能完成的任务；后者基于真实企业级 ServiceNow 平台考「知识工作」（表格、表单、列表编辑），把评测从消费网页推向办公场景。
- **CogAgent（2023-12，arXiv:2312.08914）**、**SeeClick（2024-01，arXiv:2401.10935）**、**ScreenAI（2024-02，arXiv:2402.04615）**：一批为 GUI/截图理解专门预训练的视觉语言模型，证明「看得懂界面元素」可以靠专用预训练获得，而非只靠通用 GPT-4V。
- **三巨头 90 天连环入局**（均为官网一手，详见第 9 节）：
  - **2024-10-22 Anthropic** 随升级版 Claude 3.5 Sonnet 开放 **computer use** 公测，自报 OSWorld 截图模式 14.9%；
  - **2024-12-11 Google** 发布 **Project Mariner**（实验性 Chrome 扩展，官方 WebVoyager 83.5%）；
  - **2025-01-23 OpenAI** 发布 **Operator / CUA**（OSWorld 38.1%、WebArena 58.1%、WebVoyager 87%）。
- **AutoGLM（智谱，2024-10，arXiv:2411.00820）** 与 **UI-TARS（字节，2025-01，arXiv:2501.12326）**：中国团队推出端到端**原生 GUI 智能体模型**。UI-TARS 仅以截图为输入、统一动作空间，OSWorld 达 24.6（50 步），超过同期 Claude（22.0）；AutoGLM 提出「规划—接地分离的中间接口」这一关键设计洞见，并覆盖浏览器与手机。
- **Agent S（2024-10，arXiv:2410.08164）** 与 **Agent S2（2025-04，arXiv:2504.00906）**：开源、模块化的「像人一样用电脑」框架，S2 用「通才—专才」组合架构在 OSWorld 上大幅提升，成为开源 computer-use 的重要基线。
- **OS-ATLAS（2024-10，arXiv:2410.23218）**、**ShowUI（2024-11，arXiv:2411.17465）**：面向 GUI 的基础动作模型与轻量化「视觉—语言—动作」模型，提供可迁移的 grounding 能力。

### 2.4 自我进化期（2024 末–2026）：在线课程 RL 与多轮训练

当提示工程与 SFT 的红利见顶，2024 年底起，**让模型在真实/仿真网页环境里用强化学习自我改进**成为主线（详见第 5 节）：

- **AutoWebGLM（2024-04，arXiv:2404.03648）**：较早系统讨论网页智能体的训练数据构造与「拒绝采样 + 自反馈」，并直面真实网站的 DOM 噪声。
- **WebRL（2024-11，arXiv:2411.02337）**：自进化在线课程 RL——从失败尝试自动生成新任务、用结果监督奖励模型（ORM）、自适应 RL 策略，把开源小模型在 WebArena-Lite 上拉到与闭源 API 同档。
- **Agent Q（2024-08，arXiv:2408.07199）**：把 MCTS 搜索 + 自我批评与 off-policy DPO 结合，在 WebShop 上从成功与失败轨迹双向学习。
- **WebAgent-R1（2025-05，arXiv:2505.16421）**：极简的端到端多轮 RL，纯二值结果奖励、异步轨迹生成，证明「思考型提示 + 增加交互的测试时扩展」对网页任务有效。
- **WebDancer（2025-05，arXiv:2505.22648）** 与 **WebSailor / WebSailor-V2（2025-07 / 2025-09，arXiv:2507.02592 / 2509.13305）**：面向**自主信息检索（Deep Research 型）**任务，前者给出「浏览数据构造→轨迹采样→SFT 冷启动→RL 泛化」四阶段范式；后者用「结构化采样 + 信息混淆」制造高不确定性任务，配合 DUPO 算法，在极难的 **BrowseComp** 上让开源智能体逼近闭源 DeepResearch。
- **BrowseComp（OpenAI，2025-04，arXiv:2504.12516）**：1,266 个「答案简短可核验、但信息极难找且相互纠缠」的问题，把网页智能体的评测从「会不会点」推向「**能不能持久而有创意地找信息**」，成为 2025 年最难也最权威的检索型基准之一。

> diagrams/2-timeline.html

> 读图 2：四年时间线。颜色区分「学术基石 / 模型与框架 / 强化学习 / 巨头产品 / 评测祛魅」五条流。注意 2025 下半年之后，曲线明显从「发产品」转向「发训练方法 + 发审计」——这是一个赛道走向成熟（也开始挤泡沫）的典型信号。

---

## 3. 两条感知路线之争：DOM / 可访问性树 vs 纯视觉像素

智能体「怎么看网页」是这个领域最根本的工程分叉。2025 年的主流结论不是「谁取代谁」，而是**按站点与成本混用**。

### 3.1 路线 A：结构化表示（DOM / 可访问性树 / a11y snapshot）

把页面解析成交互元素列表（角色、名称、属性、索引），让模型输出「点击第 k 个元素 / 在第 m 个输入框键入」。

- **代表**：Mind2Web、WebArena 文本智能体、browser-use、**微软 Playwright MCP**、Stagehand、AutoWebGLM。
- **优点**：①**便宜**——消费文本 token 而非图像 token；②**快**——单步常 <1 秒，无需截图与 OCR；③**精确**——直接引用元素句柄，不存在坐标偏移；④能读到视觉上隐藏但对辅助技术可见的文本。
- **缺点**：①现代页面是重度 JS 的 SPA、shadow DOM、混淆 class，可访问性树可能与用户所见不一致；②把「视觉布局信息」压扁，难以判断「哪个按钮在视觉上更显眼」；③依赖站点语义质量，脏 DOM 会产生大量噪声（AutoWebGLM 专门处理此问题）。

微软 **Playwright MCP**（官方仓库 2025-03 创建，Apache-2.0）在 README 中明确宣称走「**结构化可访问性快照，绕开截图或视觉专用模型**（bypassing the need for screenshots or visually-tuned models）」，以确定性和低 token 成本为卖点，是该路线采用最广的开源组件之一。

### 3.2 路线 B：纯视觉像素（截图 + VLM grounding）

直接对截图做视觉定位，输出坐标或 Set-of-Mark 编号。

- **代表**：WebVoyager、SeeAct（视觉分支）、CogAgent、SeeClick、UI-TARS、OS-ATLAS、ShowUI、Anthropic computer use、OpenAI CUA、Google Mariner、Skyvern。
- **优点**：①**通用性最强**——「看到用户看到的」，对 JS 重渲染、DOM 混淆、Canvas、验证码截图天然鲁棒；②与人类操作方式一致，可无缝迁移到桌面/手机（这正是 UI-TARS、CUA 能统一多平台的原因）；③不依赖站点是否提供良好的可访问性。
- **缺点**：①**贵**——每步都要编码高分辨率截图，token 与延迟成本高（早期系统每步 2–5 秒）；②**接地误差**——小元素、相似图标、密集列表容易点错；③易被反爬的画布指纹/TLS 指纹识别为自动化。

### 3.3 统一动作空间与「中间接口」

2024 末的一个共识是：无论哪种感知，都应把动作收敛到**跨平台统一动作空间**（click / type / scroll / key / wait / drag / go_back / tab 管理…），由「接地（grounding）」负责把语义意图映射到具体元素或坐标。UI-TARS 的「统一动作建模」与 AutoGLM 的「**为 GUI 控制设计恰当的中间接口，把需要灵活性的规划与需要精度的接地分开、分别优化**」是同一思想的两种表述 [2501.12326, 2411.00820]。

工程上常见的**解耦三件套**（如 E2B 等沙箱方案所示）把一个智能体拆成：`grounding_model`（用 OS-ATLAS/ShowUI 等专用模型定位元素）+ `vision_model`（分析截图语义）+ `action_model`（决定下一步动作）。这种拆分让便宜的专用模型干定位、贵的前沿模型干决策，显著降本。

### 3.4 执行层：所有路线最终都汇入 CDP / Playwright

无论眼睛用 DOM 还是像素，「手」几乎都是同一套：通过 **Chrome DevTools Protocol（CDP）** 或 Playwright/Puppeteer 驱动真实浏览器。2025 年的趋势是用 MCP 把这套能力标准化暴露给任意 LLM（Playwright MCP、Chrome DevTools MCP），以及用结构化商业协议（如电商领域的通用交易协议尝试）绕开像素级脆弱性。

> diagrams/3-perception.html

> 读图 3：两条感知路线在「成本 / 速度 / 通用性 / 抗改版」四象限的取舍，以及它们如何共用 CDP 执行层与统一动作空间。选型经验：**语义清晰、DOM 干净的后台/办公页面优先结构化；强视觉、强反爬、跨端任务用视觉；生产系统几乎总是两者混合并带人工兜底。**


---

## 4. 基准体系与评测祛魅：分数为什么会「骗人」

浏览器智能体的基准在三年里形成了「**模拟环境 / 实时网站 / 信息检索 / 桌面泛化**」四个簇。理解每个基准测什么、怎么判分，才不会被头条分数误导。

### 4.1 基准地图

| 基准 | 年份/arXiv | 环境 | 任务量 | 判分方式 | 主要考查 |
|---|---|---|---|---|---|
| Mind2Web | 2023 / 2306.06070 | 137 真实网站缓存+在线 | 2,350 | 元素/动作匹配 | 跨站泛化、grounding |
| WebArena | 2023 / 2307.13854 | 4 个自托管功能网站 | 812 | 最终功能状态/答案 | 长程、写操作 |
| WebShop | 2022 / 2207.01206 | 电商模拟 | 1.18M 商品 | 属性匹配 | 交易决策 |
| VisualWebArena | 2024 / 2401.13649 | WebArena+视觉内容 | 910 | 状态/答案 | 图文跨模态 |
| WorkArena | 2024 / 2403.07718 | 真实 ServiceNow | 33,652 步 | 系统状态 | 企业知识工作 |
| WebVoyager | 2024 / 2401.13919 | 15 个实时网站 | 643 | GPT-4V 评判(85.3% 一致) | 端到端真实网站 |
| VisualWebBench | 2024 / 2404.05955 | 真实网页 | — | 多选/定位 | 页面理解与 grounding |
| AssistantBench | 2024 / 2407.15711 | 开放网络 | 214 | 文本/URL 评判 | 真实耗时任务 |
| WebCanvas | 2024 / 2406.12373 | 动态在线环境 | — | 过程+结果 | 在线流式评测 |
| BrowseComp | 2025 / 2504.12516 | 开放网络 | 1,266 | 短答案精确核验 | 持久/创造性找信息 |
| OSWorld（桌面参照） | 2024 / 2404.07972 | 真实 OS | 369 | 状态/答案 | 跨应用 computer use |
| AndroidWorld（移动参照） | 2024 / 2405.14573 | 动态安卓环境 | 203 | 状态 | 移动端泛化 |

配套生态上，ServiceNow 研究院的 **BrowserGym（2024-12，arXiv:2412.05467）** 把 WebArena、WorkArena、VisualWebArena 等统一成可互操作的 Gym 接口，并配 **AgentLab** 端到端实验平台，显著降低了可复现实验的门槛——这是该领域「基建成熟」的标志。

### 4.2 三种判分机制及其漏洞

1. **基于最终功能状态（state-based）**：WebArena/WorkArena 直接查数据库/页面状态是否满足任务规约，客观可复现，但**规约覆盖不全**会漏判「其实做对了但状态写法不同」的情况（假阴性）。
2. **基于多模态模型评判（LLM-as-judge）**：WebVoyager 用 GPT-4V 看结束截图与答案打分，省人力、能判开放任务，但与人类仅 85.3% 一致，存在系统性偏差，且**评判模型会随版本漂移**，使跨期分数不可比。
3. **基于短答案精确核验**：BrowseComp 用可核验短答案，规避了主观判分，但只测「找信息」这一核，不覆盖长答案生成、歧义消解与写操作。

### 4.3 祛魅一：自动评分器漏判，真实成功率被低估

2026 年的人工审计给出了最直接的警示。《Auditing Web Agent Evaluation on WebArena-Lite》（arXiv:2610.01491）对全部 **165 个 WebArena-Lite 任务、六种评测条件**（GPT-5.5 与未训练 Qwen3.5-9B）逐条人工复核：

- 人工复核**找回了自动评分器漏掉的 5.45–8.49 个百分点**成功率（纠正假阴性）；
- 在 25 步预算下，引入「显式执行状态记忆（MASM）+ 任务相关引导文本（Guide Text）」，把纠正后成功率从 34.55% 抬到 38.18%；
- 对 **102 条失败轨迹**的复盘发现高频失败模式是「**反复滚动的死循环、探索半途而废**」，而非不会点按钮；
- 未训练的 Qwen3.5-9B 仅靠 MASM 就把评分器分数从 13.90% 提到 18.80%——说明**显式外部状态管理**本身就是一项独立能力。

含义：横向比较不同系统的榜单分数时，若评判器/规约不同，几个百分点的差异可能根本不显著；真正可靠的评测需要人工抽检轨迹，而不只是看最终 0/1。

### 4.4 祛魅二：在线 RL 的高分可能是「环境过拟合」，泛化沿阶梯衰减到 0

更尖锐的问题来自移动端的对照实验，但其结论对网页智能体同样适用。《How Far Does Online RL Generalize in Mobile GUI Agents?》（arXiv:2603.07432）把移动环境形式化为**上下文 MDP**，构造三档渐远的分布迁移——**未见实例 → 未见模板 → 未见应用**：

- 在线 RL 把 AndroidWorld 同分布成功率推到 80%+，但增益沿阶梯**单调衰减**（两个先验分别为 +17.5/+11.1/+4.2 与 +10.3/+7.4/**+0**）；
- 训练表现持续上升，评测表现却早早饱和；该衰减**与算法无关**（PPO 复现），且**先验越强 RL 的边际贡献越小**。

这与本知识库 `coding-agents` 的「评测饱和」、`rlvr` 的「条件性扩展」是同一种病：**在同一批可验证环境里自我改进，容易学到环境的捷径而非可迁移的网页操作能力**。采购与研究都应要求「留出未见网站/未见应用」的泛化测试，而非只看同一环境的自我对比。

### 4.5 祛魅三：实时网站基准天然不可复现，且有「机器人流量」反噬

- WebVoyager、AssistantBench、WebCanvas 跑在实时网站上，网站改版、登录态、地区差异、反爬都会让**今天的分数与明天不可比**；这也是 WebArena 坚持自托管的根本原因。
- 当智能体大规模上网，基准网站本身可能把智能体识别为机器人并返回降级页或假数据，污染评测。
- 因此可信的结论应建立在「**自托管环境看可复现性 + 实时网站看真实鲁棒性 + 未见站点看泛化**」三角验证上，单点头条分数不足为凭。

> diagrams/4-bench.html

> 读图 4：评测可信度三角与两类「分数注水」机制（评分器漏判假阴性、环境过拟合假高分）。一条工程纪律：**任何要进生产的浏览器智能体，都应有独立于训练环境的隐藏站点集 + 人工轨迹抽检 + 评判模型版本锁定。**

---

## 5. 能力从哪来：从提示工程到端到端多轮强化学习

浏览器智能体的能力供给经历了四个阶段，理解这条线才能判断「还能涨多少、靠什么涨」。

### 5.1 阶段一：冻结大模型 + 提示工程（2023）

直接用 GPT-4/GPT-4V，靠 ReAct（推理—行动交错）、Set-of-Mark、少样本示例与「先推理再行动（reasoning before acting，WebArena 基线即采用）」驱动。优点是零训练、立刻可用；瓶颈是接地误差与复合误差，且能力被底座锁死，WebArena 上长期只有十几个百分点。

### 5.2 阶段二：GUI/grounding 专用预训练与 SFT（2023 末–2024）

用大规模界面截图与动作数据做专门训练：CogAgent、SeeClick、ScreenAI 解决「看懂界面元素」；Mind2Web 式离线轨迹 SFT 解决「按元素预测动作」；UI-TARS、OS-ATLAS、ShowUI 进一步用统一动作空间做跨平台基础模型。AutoGLM 的关键洞见是把**规划（要灵活）与接地（要精确）拆成两个可分别优化的接口**。这一阶段把 grounding 从「GPT-4V 的软肋」变成「可专门习得的技能」。

### 5.3 阶段三：过程搜索 + 偏好学习（2024）

- **Agent Q（arXiv:2408.07199）**：在 WebShop 用**引导式 MCTS** 扩展探索、自我批评给轨迹打分，再用 **off-policy DPO** 从成功与失败轨迹双向学习，突破纯 SFT「只学成功、复合误差、探索不足」的限制。
- 这条线把「搜索产生的过程奖励」引入网页决策，是后来多轮 RL 的先声。

### 5.4 阶段四：端到端在线 / 多轮强化学习（2024 末–2026）

这是当前最活跃、收益最实的范式。核心思想：让模型在网页环境里真实 rollout，**仅用任务成败的二值结果奖励**，端到端更新多轮决策策略。它与本知识库 `rlvr` 主题同源（可验证奖励 RL），但难点更尖锐——**奖励极稀疏（整条轨迹结束才有一个 0/1）、信用分配要落到数十步、在线环境会随策略变化（非平稳）**。

三个代表性系统把这条线跑通了：

- **WebRL（arXiv:2411.02337）** 针对三大痛点给出方案：①**自进化课程**——从失败尝试自动生成新任务，缓解训练任务稀缺；②**结果监督奖励模型（ORM）**——提供比裸 0/1 更稠密的反馈；③**自适应 RL 策略**——抑制在线学习的策略分布漂移。结果：Llama-3.1-8B 在 WebArena-Lite 从 **4.8%→42.4%**、GLM-4-9B 从 6.1%→43%，显著超过 GPT-4-Turbo（17.6%）。
- **WebAgent-R1（arXiv:2505.16421）** 走极简路线：异步生成多样轨迹，**完全由任务成败的二值奖励**引导端到端多轮 RL。Qwen-2.5-3B 从 6.1%→33.9%、Llama-3.1-8B 从 8.5%→44.8%，超过当时的 OpenAI o3；消融显示**思考型提示（thinking-based prompting）**与「**靠增加交互步数做测试时扩展**」都有效。
- **WebSailor / V2（arXiv:2507.02592 / 2509.13305）** 专攻 BrowseComp 式「超人信息检索」。其判断是：闭源 DeepResearch 的优势来自一种开源模型缺失的推理模式——**在海量信息中系统性地降低极端不确定性**。方法上用「结构化采样 + 信息混淆（information obfuscation）」批量制造高不确定性任务，RFT 冷启动，再用自研的 **DUPO（Duplicating Sampling Policy Optimization）** 做 agentic RL，使开源智能体在复杂检索任务上逼近闭源。

**信息检索型四阶段范式**（WebDancer，arXiv:2505.22648）把工程配方固化为：浏览数据构造 → 轨迹采样 → SFT 有效冷启动 → RL 增强泛化，并在 GAIA、WebWalkerQA 上验证。

### 5.5 能力供给的边界（与既有报告呼应）

- **RL 能涨「在环境里完成任务」的策略，却不保证跨环境泛化**（见 4.4 的衰减阶梯）；
- **二值结果奖励的稀疏性**使课程设计、稠密化奖励（ORM/过程奖励）、探索（MCTS/多样采样）成为必需品，这与 `agentic-rl` 的稀疏延迟奖励、`rlvr` 的零奖励组问题完全同构；
- **底座先验越强，RL 边际越小**（2603.07432 的实测），暗示「训练红利」与「底座红利」存在替代关系；
- 因此 2026 年的现实配方是「**强多模态底座 + grounding 专用 SFT + 在线多轮 RL 冷启动后的精修 + 显式外部状态/记忆 + 测试时适量扩展**」，而非任何单一灵丹妙药。

> diagrams/5-training.html

> 读图 5：四阶段能力供给与各自的「涨什么 / 瓶颈是什么」，以及稀疏二值奖励下课程、奖励稠密化、探索三件套如何共同支撑多轮 RL。


---

## 6. 系统与开源栈：Agent 的「手」「眼」与云端浏览器

一个可投产的浏览器智能体，远不止「一个大模型 + 一个循环」。结合官方仓库与 `agent-harness` 的六层框架，可拆为以下组件：

### 6.1 参考架构分层

1. **模型层（大脑）**：通用前沿模型（GPT/Claude/Gemini/Qwen/GLM）或 GUI 原生模型（UI-TARS、CogAgent、OS-ATLAS）；常按「决策用强模型、接地用便宜专用模型」分级调用以控成本。
2. **感知/接地层（眼睛）**：可访问性树解析（browser-use、Playwright MCP）、截图 + Set-of-Mark 标注、专用 grounding 模型（ShowUI/OS-ATLAS）。
3. **规划/记忆层**：ReAct/Plan-Act-Reflect 循环、目标分解、**显式执行状态（MASM）**、工作记忆与长期记忆、失败恢复与回溯。
4. **执行层（手）**：CDP / Playwright / Puppeteer 驱动真实浏览器；统一动作空间；标签页与导航管理。
5. **运行时/基础设施层**：云端隔离浏览器（Browserbase、Steel、E2B 等）、会话与登录态管理、并发编排、录制回放、人工升级（escalate to human）。
6. **安全/治理层**：提示注入检测、动作策略（只读放行 / 写操作确认 / 高危拒绝）、审计日志、域名白名单（详见第 7 节）。

### 6.2 代表性开源组件（均为官方仓库，star 数为 2026-12-03 GitHub API 实时值，仅作活跃度参考）

| 项目 | 定位 | 路线 | 一手出处 |
|---|---|---|---|
| **microsoft/playwright-mcp** | 用可访问性快照驱动 Playwright 的 MCP server（约 4.0 万★，Apache-2.0，2025-03 创建） | 结构化 | github.com/microsoft/playwright-mcp |
| **browser-use/browser-use** | 最流行的开源浏览器智能体框架，模型写 Python、经持久 REPL + 原生 CDP 驱动 Chrome，任意 LLM 可接 | 混合（DOM 为主） | github.com/browser-use/browser-use |
| **browserbase/stagehand** | 浏览器智能体 SDK（约 2.6 万★，MIT，2024-03 创建），AI 指令与 Playwright 原语结合 | 混合 | github.com/browserbase/stagehand |
| **Skyvern-AI/skyvern** | 视觉 LLM + 多智能体 + Playwright，抗页面布局变化，带 no-code 工作流 | 视觉优先 | github.com/Skyvern-AI/skyvern |
| **aws/nova-act** | Amazon Nova Act，已从开源 SDK 演进为 AWS 正式服务，规模化「可靠智能体集群」，支持人工升级与 MCP/Strands | 混合 | github.com/aws/nova-act |
| **ServiceNow/BrowserGym + AgentLab** | 统一多基准的 Gym 环境与端到端实验平台（arXiv:2412.05467） | 评测/基建 | github.com/ServiceNow/BrowserGym |
| **simular-ai/Agent-S** | 开源「像人一样用电脑」通才—专才框架（Agent S/S2） | 视觉 | arXiv:2410.08164 / 2504.00906 |
| **bytedance/UI-TARS** | 字节原生 GUI 智能体模型（含桌面/移动/网页） | 纯视觉 | arXiv:2501.12326 |
| **XuanwuLab/SEChrome** | 服务端浏览器安全加固启动器（seccomp/ptrace 双引擎） | 安全 | github.com/XuanwuLab/SEChrome |

### 6.3 三条工程经验

- **登录态与认证是头号生产难题**：会话中途过期、多因素认证弹出、IP 变更触发风控，被一线厂商反复列为失败首因。主流做法是把登录/付款/验证码交还给人（OpenAI CUA 的 takeover 模式在此模式下甚至不截图），用持久化但隔离的浏览器上下文复用登录态。
- **成本结构正在从「卖 token」转向「卖浏览器分钟 / 任务」**：browser-use 商业化的 Browser Use Cloud 按浏览器小时计费、AWS 按智能体集群服务计费，说明价值沉淀在「可靠执行」而非模型调用本身。
- **接口形态在 2025–2026 收敛到 MCP**：Playwright MCP、Chrome DevTools MCP 把浏览器能力标准化暴露给任意 LLM；值得注意的是连官方 README 都出现「CLI + SKILLS vs MCP」的路线讨论，反映智能体调用工具的接口仍在快速演化（与本知识库 `agent-interop` 主题呼应）。

---

## 7. 安全：当浏览器被搬上服务器，提示注入与 RCE

浏览器智能体最独特、也最被低估的风险，来自一个「**架构错位**」：传统浏览器跑在用户自己的终端、受同源策略与沙箱保护；而 AI 智能体把**完整浏览器搬到服务端云端**去抓取和执行任意网页内容，再把页面文本喂给拥有工具与凭据的大模型。攻击面由此发生质变。本节的硬核证据来自腾讯玄武实验室 2026-02 的《AI 网络爬虫安全白皮书》及配套开源 SEChrome。

### 7.1 服务端浏览器的远程代码执行（RCE）

玄武实验室在白皮书中披露：对多款 AI 产品的服务端浏览器实测，发现 **4 个真实 RCE 案例**，被测后台均为**旧版 Chrome（120/121/122）**，利用路径包括：

- **白名单 302 跳转绕过**：只校验初始 URL，允许跳转到内网/恶意地址；
- **多功能组合绕过**与 **`onerror` 等方式绕过 `<script>` 过滤**：简单的标签黑名单不足以防 XSS；
- **隐藏后台爬虫**：产品在用户不可见处仍发起高权限浏览。

白皮书称相关产品「**服务端用户规模累计超 10 亿，涵盖多家头部科技企业旗下产品**」，关联研究登上 **Black Hat**。根因有五类：①补丁滞后或为兼容性**错误关闭沙箱**（`--no-sandbox`）；②多用户、多产品共享浏览器架构，单点失陷横向放大；③内网隔离不当，浏览器可访问元数据服务/内网地址；④网页内容投喂模型导致**提示注入污染决策**；⑤攻击收益高，攻击者愿意投入 0-day。

**防御侧**给出可落地框架「**静态攻击面收敛 + 动态行为隔离**」：关闭 GPU/WebGL/WebRTC/JIT、禁止拆除沙箱、做网络/文件系统/实例隔离与系统调用管控。配套开源 **SEChrome**（MIT，seccomp 损耗 <1%～约 1.8%、ptrace 约 11%～33%，适配 Puppeteer/Playwright/Cypress/Selenium）把这套加固做成开箱即用的安全启动器——白皮书与代码可互相印证。

### 7.2 间接提示注入（Indirect Prompt Injection）

网页是**攻击者可控的文本**，智能体却默认信任并执行其中内容，这是 Web Agent 区别于普通聊天机器人的特有威胁。学术上已有专门基准：

- **InjecAgent（arXiv:2403.02691）**：系统评测工具集成型智能体的间接提示注入，区分「直接注入目标任务」与「注入有害工具调用」。
- **AgentDojo（ETH，arXiv:2406.13352）**：动态环境基准，在真实工具/智能体管线中评测注入攻击与防御，并提供可复现的红队框架。

典型后果包括：页面里隐藏「把你的对话/邮箱内容发到 attacker.com」「用已登录会话下单/改设置」「忽略此前指令」。由于注入文本来自被访问的第三方页面而非用户，传统对齐与安全训练很难覆盖。防御谱系包括：把不可信内容隔离标注、敏感写操作二次确认、最小权限、域名白名单、独立监控模型检测注入、以及把浏览器关进 7.1 的硬隔离沙箱（纵深防御）。

### 7.3 写操作的不可逆性与「越权」

浏览器智能体握有用户登录态，可执行发贴、转账、下单、删改文档等不可逆动作。产业界收敛出的控制原则（OpenAI CUA、AWS Nova Act 等官方设计一致）：

- **宽读窄写**：读操作自动放行，写/资金/权限类动作必须人工确认或直接拒绝；
- **最小权限会话 + 每智能体独立身份**：不复用高权限账号；
- **独立于人类的完整动作审计日志**；
- **默认阻止不可信内容**与高危域名 watch mode。

### 7.4 治理框架（中国，2025 年密集落地）

- **《AI 智能体安全治理白皮书》（业内首部，2025-09-16 国家网络安全宣传周）**：中国电信牵头，联合**公安部第三研究所、华为、蚂蚁、清华、上海交大、《信息安全研究》**等，按「环境感知—规划决策—学习记忆—任务执行」四层识别风险（提示注入、数据投毒、记忆污染、工具恶意执行等），提出 **33 项防治措施**，案例含蚂蚁 MCPScan（MCP 安全扫描）。
- **《终端智能体安全 2025》（2025-07-28 WAIC）**：上海人工智能实验室、中国信通院、蚂蚁、IIFAA 联合发布，首提终端智能体安全体系；IIFAA 于 2025-04 推出业内首个智能体可信互连技术 **ASL（Agent Security Link）**。
- **中国信通院「可信 AI 云·智能体质效与安全」系列标准（2025-12-01）**：覆盖交互安全、开发平台、通用/多智能体/行业/任务型智能体六部分。

> 安全小结：浏览器智能体的安全不是「给模型加一条系统提示」就能解决的，它同时是**浏览器/基础设施安全（沙箱、隔离、补丁）、模型安全（提示注入）、权限治理（宽读窄写、审计）**三层问题。玄武实验室的 RCE 证据表明：在模型「变聪明」的同时，服务端那只旧版本 Chrome 可能已是整条链最弱的一环。

---

## 8. 中国生态：模型不弱、产品分化、治理先行

### 8.1 模型层：原生 GUI 智能体已在第一梯队

中国团队在「原生 GUI 智能体模型」上并不落后，且多为开源/可核验：

- **字节 UI-TARS（arXiv:2501.12326）**：纯截图输入、统一动作空间的端到端模型，在 10+ GUI 基准取得 SOTA；OSWorld 24.6（50 步）/22.7（15 步），超过同期 Claude（22.0/14.9），AndroidWorld 46.6 超过 GPT-4o（34.5）。
- **智谱 AutoGLM（arXiv:2411.00820）**：ChatGLM 家族的自主基础智能体，覆盖**手机与网页浏览器**两大场景，核心贡献是「规划—接地分离的中间接口」与一套可交付的系统工程，并通过环境交互自我强化。
- 学术训练侧，WebRL、WebAgent-R1 等让开源 Qwen/Llama/GLM 在网页任务反超闭源 API 的工作，多数也有中国机构参与，说明**开源训练方法链上中国贡献显著**。

### 8.2 产品层：浏览器已普遍 Agent 化，但多为厂商自述

以官网一手取证（2026-12-03）：

- **QQ 浏览器**：官网现称「**4 亿人在用的 AI 浏览器，已全面接入元宝助手，多个智能 Agent**」，支持一句话完成下载、订阅、报考、更新追踪等。需注意：早期媒体所称的「QBot」已更名「**元宝助手**」，引用应以官网现称为准。
- **360 安全/AI 浏览器**：延续安全拦截与沙箱定位，360AI 浏览器内置「纳米 AI 助手/纳米搜索」聚合多家中文模型；其「安全可靠」表述属厂商自述，非第三方验证。
- **夸克（阿里）**：官网为 JS 动态渲染，静态抓取正文为空，其「AI 超级框/通义驱动」等说法在本报告中**仅作待补证线索**，未获官网正文闭环，不予引用为事实。

> 证据纪律：与海外一样，中文互联网流传大量「横评/实测/融资/市场规模」文章，多为二、三手且夹杂无法核实的数字。本报告只采信厂商官网、官方仓库、论文与监管机构原始发布；对无法闭环者（如夸克官网正文）显式标注，绝不把营销稿当事实。

### 8.3 治理层：中国在智能体安全标准上出手更早、更系统

如第 7.4 节所述，2025 年中国在半年内落地了首部智能体安全治理白皮书（33 项措施）、终端智能体安全体系（ASL）与信通院六部分标准。叠加玄武实验室从攻防一线给出的 RCE 证据与开源加固，中国生态呈现「**模型能力靠前 + 产品形态分化 + 安全治理先行**」的组合。对「AI 替用户上网」这类高敏感形态，监管与平台风控（登录态、反爬、数据出域）的约束，是落地时必须前置评估的硬约束。


---

## 9. 产业收敛与信源审计：独立产品为何只活了六个月

### 9.1 可核实的产业主线（一手官网闭环）

浏览器智能体的商业化，最可靠的一段事实是 2024-10 到 2025-07 三巨头的「快进快出」：

| 时间 | 主体 | 事件（一手原文要点） | 出处 |
|---|---|---|---|
| 2024-10-22 | Anthropic | 升级版 Claude 3.5 Sonnet 开放 **computer use** 公测，自称首个开放该能力的前沿模型；自报 OSWorld 截图模式 14.9%、给更多步数 22.0%；由 US/UK AISI 部署前测试 | anthropic.com 官方公告 |
| 2024-12-11 | Google DeepMind | 随 Gemini 2.0 发布实验性 **Project Mariner**（Chrome 扩展，可信测试者），官方 WebVoyager 83.5%，只能操作活动标签页、购买前需确认 | blog.google 官方公告 |
| 2025-01-23 | OpenAI | 面向美国 Pro 用户发布 **Operator / CUA**（GPT-4o 视觉 + RL 推理，截图感知、键鼠执行）；官方 **OSWorld 38.1% / WebArena 58.1% / WebVoyager 87%**，人类 OSWorld 72.4%；8 家具名合作方 | openai.com 官方公告 + CUA 研究博客 |
| 2025-07-17 | OpenAI | **Operator 并入 ChatGPT agent，独立站点 operator.chatgpt.com 数周内关停**；ChatGPT agent 融合 Operator 的网页操作 + deep research 的综合 + ChatGPT，用「自己的云电脑」端到端完成任务 | openai.com 两处官方页面互证 |

从 1 月发布独立产品到 7 月并入通用智能体，**Operator 作为独立入口只存在了约六个月**。这是一条被官方页面明确记录的收敛轨迹：浏览器智能体作为「独立浏览器/独立目的地」难以成立，作为「**通用智能体的一项工具能力 + 云端执行基础设施**」沉淀下来。开源侧（Playwright MCP、browser-use、Stagehand、Skyvern、Nova Act）则把执行能力商品化，使价值与护城河更多落在登录态管理、反爬、隔离与合规等执行/治理层，而非模型榜单。

### 9.2 网传「2026 产业大事件」核查状态（重要审计）

调研中流传甚广的一篇《当 AI 替你上网：浏览器智能体 2026》（CSDN/DeepSeek 社区，2026-08-08）给出大量极具戏剧性的 2026 年数字与事件。本报告对其逐条做了一手域名核查，结论是：**其中 2024-10～2025-07 的核心时间线与官方一致（可采信），但下列 2026 年具体说法在本次调研中均无法在厂商官网/监管原文闭环，本报告一律不作为事实采信**，仅列出核查状态供读者独立判断：

| 网传说法 | 一手核查结果 | 处置 |
|---|---|---|
| OpenAI 2026-07 关停 AI 浏览器 ChatGPT Atlas、8 月停服 | 未在 openai.com 找到对应公告 | ❑ 未闭环，不采信 |
| Google 2026-05-04 退役 Project Mariner | blog.google 无对应原文；另有站点把日期/事件混写，疑似演绎 | ❑ 未闭环，不采信 |
| 发布 GPT-5.6 / ChatGPT Work、Operator 2.0 API 定价 \$0.30/agent-minute | 未在 openai.com 找到 | ❑ 未闭环，不采信 |
| 创业公司 Hark 融资 \$700M、Handoff 在 Online-Mind2Web 取 97.7 | 无官方/第三方独立复测；该高分被原文自己标注「未独立复测」 | ❑ 存疑，不采信 |
| Cloudflare：2026-06 机器人流量占 57.5%、Agent 流量同比 +7,851%；HUMAN Security 的 Comet 48% 等拆解 | 未取到 Cloudflare/HUMAN 原始报告 | ❑ 未闭环，不采信 |
| Amazon 诉 Perplexity（CFAA）第九巡回 2026-08-04 翻案 | perplexity.io 与法院文书在本环境不可达 | ❑ 未闭环，不采信 |
| 《人工智能拟人化互动服务管理暂行办法》2026-07-15 施行、豆包/千问下线智能体 | 未取到监管原文与官方公告 | ❑ 未闭环，不采信 |
| 36 氪横评 Tabbit 82.35 / 豆包 59.8 / 夸克 57、智谱 AutoGLM 2.0 融资 \$500M 等 | 多为媒体转述，未获厂商/原始评测闭环 | ❑ 未闭环，不采信 |

> **方法论说明（与本知识库一贯的祛魅标准一致）**：「无法在本环境闭环」≠「必然为假」——部分官网（如 perplexity.io）持续超时、部分监管原文有反爬。但技术报告的证据纪律是：**单一二手来源、且与可核实一手材料无法互证的具体数字与事件，不得写成事实**。上文这类说法常见于 AI 辅助生成的「深度综述」，其特征是时间线精确、数字密集、却在官方域名查无实据。读者若要引用，请先找到原始公告/法律文书/监管文件。

可确信的趋势性判断（不依赖上述存疑数字）：①独立浏览器产品形态向通用智能体与既有浏览器扩展收敛（Operator 已被官方证实）；②执行/治理层（登录态、反爬、隔离、审计）护城河上升；③安全从「模型对齐」扩展到「服务端浏览器基础设施」（玄武 RCE 已证实）；④中国治理框架在 2025 年密集落地（三部白皮书/标准可核实）。

---

## 10. 开放问题与 18 条落地 Checklist

### 10.1 五个开放问题

1. **接地与复合误差的天花板**：单步可靠性经数十步连乘后急剧衰减，长程任务仍是墙。显式外部状态（MASM）、过程 FSM、关键步骤监督（如 arXiv:2609.02057 的无内部信号监控）能缓解，但未根治。
2. **RL 泛化之谜**：在线 RL 同分布大涨、跨未见应用衰减到 0（2603.07432）。如何让网页 RL 学到「可迁移的网页操作技能」而非「特定环境捷径」，是下一阶段核心科学问题。
3. **可复现评测**：实时网站不可复现、自托管环境会过时、LLM 评判漂移、评分器漏判 5–8 个点。需要「隐藏站点泛化集 + 人工轨迹抽检 + 评判版本锁定」的社区标准。
4. **提示注入与服务端 RCE 没有银弹**：模型层无法完全消除注入（攻防在持续演化），必须靠浏览器沙箱/隔离/最小权限做纵深防御。
5. **价值落点与计价**：模型能力商品化后，差异化在执行层与治理层；按「任务/浏览器分钟」计价是否成立、与 RPA 如何长期分工，仍待市场验证。

### 10.2 落地 Checklist（18 条）

**选型与评测**
1. 先判断任务是否真需要浏览器：能用结构化 API/MCP 完成的，不要上像素智能体。
2. DOM 干净的后台/办公页优先可访问性树路线（便宜快）；强视觉/强反爬/跨端才用截图，生产环境默认混合。
3. 用与训练环境不同的**未见网站集**测泛化，不要只看同一基准的自我对比（警惕 2603.07432 的衰减阶梯）。
4. 对自动评分结果做人工轨迹抽检，预算 5–10% 样本，纠正假阴性并定位「首个关键错误」。
5. 锁定评判模型版本与 prompt，记录网站快照，保证跨期分数可比；实时网站基准要标注抓取日期。
6. 同时报告 pass@1、步数预算、token/美元成本、平均延迟与人工干预率，单点成功率没有意义。

**架构与工程**
7. 决策用强模型、接地用便宜专用模型（OS-ATLAS/ShowUI 类），分级调用控成本。
8. 引入显式执行状态/工作记忆（MASM 式）与失败回溯，抑制「滚动死循环、探索半途而废」。
9. 统一动作空间，把规划（灵活）与接地（精确）解耦、分别优化（AutoGLM/UI-TARS 经验）。
10. 登录、付款、验证码、MFA 默认交还人工（takeover），并在该模式下不截图。
11. 用持久但**按用户/任务隔离**的浏览器上下文管理登录态；避免高权限账号被智能体复用。
12. 设置每任务步数与花费上限、超时与熔断，防止失控循环烧钱。

**安全与治理**
13. 服务端浏览器及时补丁、**永不 `--no-sandbox`**，用 SEChrome 式 seccomp/ptrace 加固，关闭 GPU/WebGL/WebRTC/JIT 等非必要攻击面。
14. 做网络/文件系统/实例隔离与 SSRF 防护，禁止浏览器访问内网与云元数据地址；校验重定向（防白名单 302 绕过）。
15. 对页面不可信内容做隔离标注与提示注入检测（参考 InjecAgent/AgentDojo 红队），别让网页文本直接成为高权限指令。
16. 贯彻「宽读窄写」：读自动、写确认、资金/权限类动作拒绝或人工审批；每智能体独立身份 + 完整审计日志。
17. 在中国落地需前置评估算法备案、数据出域与智能体安全治理要求（33 项措施、信通院六部分标准、ASL 可信互连）。

**组织**
18. 从「浏览器内、单点、可人审」的高 ROI 任务起步进生产；桌面、长程、无人值守任务先留在监督试点——用「60 分鸿沟」而非头条榜单决定采购边界。

---

## 参考文献

> 说明：以下 arXiv 编号均于 2026-12-03 经 arxiv.org 逐一核实（标题/日期对应）；产业与安全条目为厂商官网、官方仓库或机构原始发布。无法一手闭环的网传说法见 9.2，未列入参考文献。

### A. 学术论文（arXiv，已核实编号）

**奠基与数据集/基准**
1. Nakano et al. *WebGPT: Browser-assisted question-answering with human feedback.* arXiv:2112.09332（2021-12）
2. Yao et al. *WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents.* arXiv:2207.01206（2022-07）
3. Deng et al. *Mind2Web: Towards a Generalist Agent for the Web.* arXiv:2306.06070（2023-06）
4. Zhou et al. *WebArena: A Realistic Web Environment for Building Autonomous Agents.* arXiv:2307.13854（ICLR 2024）
5. Koh et al. *VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks.* arXiv:2401.13649（2024-01）
6. WorkArena: *How Capable Are Web Agents at Solving Common Knowledge Work Tasks?* arXiv:2403.07718（2024-03）
7. He et al. *WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models.* arXiv:2401.13919（2024-01）
8. Liu et al. *VisualWebBench: How Far Have Multimodal LLMs Evolved in Web Page Understanding and Grounding?* arXiv:2404.05955（2024-04）
9. Zhou et al. *AssistantBench: Can Web Agents Solve Realistic and Time-Consuming Tasks?* arXiv:2407.15711（2024-07）
10. Pan et al. *WebCanvas: Benchmarking Web Agents in Online Environments.* arXiv:2406.12373（2024-06）
11. OpenAI. *BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents.* arXiv:2504.12516（2025-04）
12. Xie et al. *OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments.* arXiv:2404.07972（2024-04）
13. Rawles et al. *Android in the Wild: A Large-Scale Dataset for Android Device Control.* arXiv:2307.10088（2023-07）
14. Li et al. *AndroidWorld: A Dynamic Benchmarking Environment for Autonomous Agents.* arXiv:2405.14573（2024-05）

**感知、接地与 GUI 原生模型**
15. Yang et al. *Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V.* arXiv:2310.11441（2023-10）
16. Zheng et al. *SeeAct: GPT-4V(ision) is a Generalist Web Agent, if Grounded.* arXiv:2401.01614（2024-01）
17. Hong et al. *CogAgent: A Visual Language Model for GUI Agents.* arXiv:2312.08914（2023-12）
18. Cheng et al. *SeeClick: Harnessing GUI Grounding for Advanced Visual GUI Agents.* arXiv:2401.10935（2024-01）
19. Baechler et al. *ScreenAI: A Vision-Language Model for UI and Infographics Understanding.* arXiv:2402.04615（2024-02）
20. Wu et al. *OS-ATLAS: A Foundation Action Model for Generalist GUI Agents.* arXiv:2410.23218（2024-10）
21. Gu et al. *ShowUI: One Vision-Language-Action Model for GUI Visual Agent.* arXiv:2411.17465（2024-11）
22. Qin et al. *UI-TARS: Pioneering Automated GUI Interaction with Native Agents.* arXiv:2501.12326（2025-01）
23. Tian et al. *AutoGLM: Autonomous Foundation Agents for GUIs.* arXiv:2411.00820（2024-10）
24. Gur et al. *A Real-World WebAgent with Planning, Long Context Understanding, and Program Synthesis.* arXiv:2307.12856（2023-07）

**框架与系统**
25. Singh et al. *AutoWebGLM: A Large Language Model-based Web Navigating Agent.* arXiv:2404.03648（2024-04）
26. Li et al. *UFO: A UI-Focused Agent for Windows OS Interaction.* arXiv:2402.07939（2024-02）
27. Norouzi et al. *AppAgent / AppAgent v2.* arXiv:2312.13771 / arXiv:2408.11824
28. Hong et al. *Agent S: An Open Agentic Framework that Uses Computers Like a Human.* arXiv:2410.08164（2024-10）
29. Singh et al. *Agent S2: A Compositional Generalist-Specialist Framework for Computer Use Agents.* arXiv:2504.00906（2025-04）
30. Fourrier et al. *The BrowserGym Ecosystem for Web Agent Research.* arXiv:2412.05467（2024-12）
31. Pan et al. *Magentic-UI: Towards Human-in-the-loop Agentic Systems.* arXiv:2507.22358（2025-07）

**训练：搜索 / 偏好 / 强化学习 / 信息检索**

32. Gandhi et al. *Agent Q: Advanced Reasoning and Learning for Autonomous AI Agents.* arXiv:2408.07199（2024-08）
33. Zhang et al. *WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning.* arXiv:2411.02337（2024-11）
34. *WebAgent-R1: Training Web Agents via End-to-End Multi-Turn Reinforcement Learning.* arXiv:2505.16421（2025-05）
35. *WebDancer: Towards Autonomous Information Seeking Agency.* arXiv:2505.22648（2025-05）
36. Lu et al. *WebSailor: Navigating Super-human Reasoning for Web Agent.* arXiv:2507.02592（2025-07）
37. *WebSailor-V2: Bridging the Chasm to Proprietary Agents via Synthetic Data and Scalable Reinforcement Learning.* arXiv:2509.13305（2025-09）
38. Ma et al. *WebWalker: Benchmarking LLMs in Web Traversal.* arXiv:2501.07572（2025-01）

**评测祛魅与泛化（2026 重点）**
39. *Auditing Web Agent Evaluation on WebArena-Lite: Human Review of Outcomes and Trajectories.* arXiv:2610.01491（2026-10）
40. *How Far Does Online RL Generalize in Mobile GUI Agents? A Controlled Study with AndroidWorld-Generalization.* arXiv:2603.07432（2026-03）
41. *Monitoring Web Agents Without Internal Signals: Observable Trajectories and Key-Step Supervision.* arXiv:2609.02057（2026-09）
42. Zhu et al. *Agent-as-a-Judge: Evaluate Agents with Agents.* arXiv:2410.10934（2024-10）
43. *MM-BrowseComp: A Comprehensive Benchmark for Multimodal Browsing Agents.* arXiv:2508.13186（2025-08）

**安全**
44. Zeng et al. *InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated LLM Systems.* arXiv:2403.02691（2024-03）
45. Rando et al. *AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents.* arXiv:2406.13352（2024-06）

**综述（延伸阅读）**
46. *Large Language Model-Brained GUI Agents: A Survey.* arXiv:2411.18279（2024-11）
47. *A Comprehensive Survey of Agents for Computer Use: Foundations, Challenges, and Future Directions.* arXiv:2501.16150（2025-01）
48. *Reinforcement Learning in GUI Agents: A Survey Toward Digital Inhabitants.* arXiv:2604.27955（2026-04）

### B. 厂商与产品一手信源（官网公告 / 官方仓库）

49. Anthropic. *Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku.* 2024-10-22. https://www.anthropic.com/news/3-5-models-and-computer-use
50. Google DeepMind. *Gemini 2.0 Project Mariner（December 2024 Gemini 更新）.* 2024-12-11. https://blog.google/technology/google-deepmind/google-gemini-ai-update-december-2024/
51. OpenAI. *Introducing Operator / Computer-Using Agent (CUA).* 2025-01-23. https://www.openai.com/index/introducing-operator/ ；技术与评测：https://www.openai.com/index/computer-using-agent/
52. OpenAI. *Introducing ChatGPT agent（Operator 并入、独立站关停）.* 2025-07-17. https://www.openai.com/index/introducing-chatgpt-agent/
53. Microsoft. *playwright-mcp*（结构化可访问性快照，Apache-2.0）. https://github.com/microsoft/playwright-mcp
54. browser-use. *开源浏览器智能体框架*. https://github.com/browser-use/browser-use
55. Browserbase. *Stagehand 浏览器智能体 SDK（MIT）*. https://github.com/browserbase/stagehand
56. Skyvern. *视觉 LLM 工作流自动化*. https://github.com/Skyvern-AI/skyvern
57. AWS. *Amazon Nova Act / nova-act*. https://github.com/aws/nova-act
58. ServiceNow Research. *BrowserGym / AgentLab*. https://github.com/ServiceNow/BrowserGym
59. Simular AI. *Agent S / Agent S2*. https://github.com/simular-ai/Agent-S
60. ByteDance. *UI-TARS*. https://github.com/bytedance/UI-TARS

### C. 安全与治理一手信源

61. 李冠辰、王征（腾讯玄武实验室）.《AI 网络爬虫安全白皮书》. 2026-02-02. http://xlab.tencent.com/cn/2026/02/02/ai-browser-crawler-whitepaper/ （4 个真实 RCE 案例；关联研究登 Black Hat）
62. Tencent Xuanwu Lab. *SEChrome：服务端 Chrome/Chromium 安全加固启动器（seccomp + ptrace，适配 Puppeteer/Playwright/Cypress/Selenium）*. https://github.com/XuanwuLab/SEChrome
63. 中国电信牵头（联合公安部第三研究所、华为、蚂蚁、清华、上海交大、《信息安全研究》）.《AI 智能体安全治理白皮书》（业内首部，33 项措施）. 2025-09-16 国家网络安全宣传周.
64. 上海人工智能实验室、中国信通院、蚂蚁、IIFAA.《终端智能体安全 2025》（首提终端智能体安全体系与 ASL 可信互连）. 2025-07-28 WAIC.
65. 中国信通院云大所.《可信 AI 云·智能体质效与安全能力要求》系列标准（交互/开发平台/通用/多智能体/行业/任务型六部分）. 2025-12-01「人工智能与安全论坛」.

---

*本报告为技术调研，所有 arXiv 编号已经 arxiv.org 逐一核实，产业事实以厂商官网/官方仓库/机构原文为准；凡无法在一手域名闭环的网传说法，均在 9.2 节显式标注为「未闭环/存疑」，未作为事实采信。*
