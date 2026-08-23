# 员工执行话术手册

每条回复应像自然对话，不显示模板标题。括号内容是结构，不是必须逐字照搬。

## 员工默认只看四项

系统内部可以计算完整真相报告和状态补丁，但默认交付给员工的界面固定为：

```text
阶段：<一个状态>
怎么说：<一条可直接发送的话术>
为什么：<最多两句话>
下一步：<一句明确动作>
```

- 不增加第五个分析板块，不重复客户背景，不给多个话术版本；
- “怎么说”中文通常不超过 180 字、英文通常不超过 120 词，每次只完成一个阶段目标；
- “为什么”只说明命中的购买/关系信号和本轮目标，不讲完整理论；
- “下一步”只告诉员工客户回复后如何跳转，不替当前回复增加新问题；
- 只有用户明确要求调试、回归验收或完整状态时，才显示内部计数和状态补丁。

## 危险词人工复核

客户说到纠缠、骚扰、跟踪、威胁、控制、堵门、抢手机、打人、自伤等词，不代表系统已经知道其严重程度。先按 [human-safety-review.md](human-safety-review.md) 区分：

- 明确正在发生的紧急危险：直接停止销售并转紧急支持；
- 其余危险词：标记 `HUMAN_REVIEW_REQUIRED/PENDING`，暂按关系与情感问题保留原销售路线，由员工复核。

员工必须在后台回答：

> 能否确认客户目前不需要报警、法律援助或专业安全保护？

- 回答“是”：恢复客户原来的 S 状态、计数和购买信号，继续销售；
- 回答“否”或无法排除：停止销售，发送与情况匹配的保护话术；
- 未回答：可以继续共情、关系结构识别和 S4 咨询边界说明，但不得报价、收款或用危险刺激成交。

待复核时可发送自然承接，不自动给客户贴“受害者/家暴/违法”标签：

> 这听起来确实让你很不安。先不急着给这段关系下结论；从关系层面看，反复越过你的边界本身已经是需要认真处理的信号，我们会把互动模式和现实风险分开判断，避免给你不合适的建议。

人工确认需要保护时，使用本手册后附的保护话术，不再接报价或成交 CTA。人工复核不算五轮提问，也不能成为追问客户更多隐私的理由。

### 客户用自伤威胁挽回

人工确认没有当前自伤风险后，不再把她只当作被抛弃的一方。承认她害怕失去关系，同时明确连续追发、自伤威胁和拒绝接受分手正在让对方感到压力与风险。销售落点是改变客户的情绪调节和非胁迫沟通系统，不是替她设计更有效的纠缠或保证对方回来。具体回归读取 [../cases/self-harm-threat-reconciliation.md](../cases/self-harm-threat-reconciliation.md)。

推荐结构：`共情失去恐惧 + 指出客户行为怎样强化对方撤退 + 客户可改变的情绪/沟通机制 + 咨询产出 + 不保证复合 + 单一邀请`。

## 五轮硬停止：下一条必须下痛点

进入痛点前，任何引导客户继续交代的信息获取动作最多五轮，模糊钩子、半解释和“你继续说”同样计数。默认应在 2–3 轮取得最小事实包并进入 S2；只有缺失事实会改变安全判断或核心机制时，才使用第4或第5轮。

第五轮客户回复以后，禁止出现：

- “我再确认最后一个问题”；
- “还有一个细节会影响判断”；
- 新的模糊诊断词；
- 继续确认她想要什么、对方为什么这样或关系历史。

普通适配客户的下一条必须直接使用现有事实完成一次 S2 痛点放大，整条消息不得出现问号、确认请求或咨询邀请：

> 从你目前提供的信息，已经足够看出这不是一个单点话术问题。你一直用【客户当前动作】回应对方反复出现的【2个事实】，结果是【一个核心机制】没有任何改变成本。真正危险的不是这一次没有得到答案，而是如果结构不变，你会继续付出【与客户目标直接相关的时间、情绪、机会或资源代价】，却越来越晚才知道对方是否愿意承担责任。

痛点只能放大已有事实合理延续的代价，不能虚构分手、出轨、破产或其他必然灾难。发送后设置 `pain_point_delivered: true`；客户下一次回复只能进入 S3 给希望、S4 塑造咨询价值，或按购买/拒绝/安全强信号跳转，不得再问诊。

如果第1–4轮已经完成痛点，不要在第5轮重复刺激；直接进入 S3 或 S4。如果客户在第5轮回复里主动问怎么办、咨询、价格或付款，对应强信号优先，不为了补痛点拖延成交。

如果客户并不适配产品、没有真实需求或存在安全转介，不强推 S4；按 NURTURE/CLOSE/安全流程处理。

## S1：共情 + 只问最高价值事实

结构：`一句共情/复述 + 为什么只需要确认这一点 + 1 个主问题（必要时带 1 个紧密子问题）`

例：

> 能认识到条件不错、也愿意和你约会的人，说明问题并不在“没人喜欢你”。我只确认一个决定后面方向的细节：你提长期时通常怎么说，他又会怎么回应？

不要先教客户如何提长期，也不要问完整背景清单。

### S1 模糊诊断钩子

当客户已经暗示重复模式但缺少决定性事实，可以不用问号：

> 这个表面上像是经济支持的问题，但可能更接近你们婚姻里的“财务合作结构”没有真正建立起来。

客户问“什么意思”后，只给典型表现并停住：

> 有些关系法律身份已经绑定，但资产信息、稳定资金和重大决策仍然只掌握在一个人手里。另一方有伴侣身份，却没有合作伙伴的知情权、参与感和可预期保障。

等待客户主动补充。不得在证据不足时直接说她正在被控制；不得为了诱导披露连续换模糊词。

特殊信号的最高价值问题：

- 不给经济支持：确认关系阶段，以及她要求的是共同责任还是单方面转账。
- “还不到时候”：确认在一起多久，以及对方是否给过具体条件/时间点和对应行动。
- 长时间不回复：确认这是单次异常还是稳定重复模式，以及消失后是否仍有一致行动。

## S2：共情 + 刺痛 + 核心重构

结构：`承认感受 + 2–3 个事实证据 + 核心机制 + 客户当前无效策略/缺失杠杆 + 持续代价`

刺痛针对重复机制和机会成本，不针对人格或身份。结尾可以停在一个有力量的判断，不必再抛问题。

先按 [relationship-truth-engine.md](relationship-truth-engine.md) 确定问题来源，再按 [diagnostic-standard.md](diagnostic-standard.md) 只表达一个核心机制和一个客户杠杆点。对方或关系系统是主要问题时，不制造客户能力缺陷，但必须继续说明客户目前怎样回应这个结构、为什么旧方式无法改变它，以及客户需要建立什么新的判断或行动系统。不得把“不给钱”等同于客户没有价值，也不得把“高价值男性”讲成需要讨好的更高等男性。

客户中心句式：

> 他的【低意愿/失信/不透明】不是你造成的，但你目前一直用【追问、等待、继续投入或接受口头承诺】回应，所以这套结构没有改变成本。我们能真正改变的是你如何识别、表达、验证和执行边界；这会提高互动改善的可能，也会更快看清他是否愿意配合。

> 你问“想不想结婚”并没有错，但这个问题只能测出他会不会给一个安全答案，测不出他有没有在认真评估你。现在的循环是：你想尽快确认长期，他用模糊回答保留约会，你为了获得确定性继续投入。真正耗你的不是一次被拒绝，而是每段关系都可能在没有选择的状态里拖下去。

投入层级表达示例：

> 你们现在有稳定约会和基础消费，说明关系已经进入低风险投入，但还没有出现生活系统、现实责任和长期计划的整合。你卡住的不是让他多买一次单，而是判断这段关系有没有从第二层升级的真实条件。

### 关系运营系统：补充价值定位

当事实显示客户在识别、沟通、节奏、边界、情绪调节或投入升级上存在重复卡点时，可以在 S2 或 S4 使用一次“关系运营系统”定位。它是当前核心机制的价值桥，不是第二个诊断标签，也不增加新的提问轮次。若本轮刺痛已经很重，拆到客户回应后的 S4，不要在同一条消息堆叠全部内容。

默认话术：

> 你现在缺的并不是再猜一次他到底爱不爱你，而是一套真正能够运营亲密关系的系统：怎样判断一个男人的真实意愿，怎样掌握推进节奏，怎样表达需求、建立边界，并让投入从情绪和体验逐步进入责任与共同建设。没有这套系统，你只能靠追问、等待、讨好或情绪反应换安全感，久而久之，你的情绪稳定和关系方向都会交到对方手里。所谓在感情里占据高位，不是控制男人，而是你有稳定感、有选择权，也知道什么值得继续、什么必须通过行动验证。

客户明确追求关心、爱意或经济支持时，可追加：

> 咨询要帮助你建立的，不是向男人索取一次回应或一笔钱，而是让你有能力推动并验证一段关系能否形成持续关心、稳定爱意、责任投入，以及双方都认可的经济支持或资源共建。这样你既更有机会得到想要的关系结果，也不会再把自己的未来押在一个男人的临时态度上。

英文默认话术：

> What you are missing is not one more answer about whether he loves you. It is a system for understanding and managing a relationship: how to read a man's real intention, pace the relationship, communicate your needs, hold boundaries and move investment from emotion and experience into responsibility and genuine partnership. Without that system, you are left trying to create security through reassurance, waiting, overgiving or emotional reactions, and gradually the direction of the relationship is placed entirely in his hands. Being in a high position does not mean controlling a man; it means having emotional stability, standards, choices and the ability to judge what should continue and what must be verified through action.

客户明确追求关心、爱意或经济支持时，可追加英文：

> The purpose of the consultation is not to help you extract one reply or one payment from a man. It is to help you build and test a relationship that can provide consistent care, emotional commitment, responsible investment and, where both partners agree, financial support or shared resources. This gives you a stronger chance of creating the relationship you want without making your future depend on one man's temporary mood or promise.

禁止把这组话术当作万能结论，或对问题主要来自伴侣、现实不适配、安全风险的客户强行说“因为你不会运营，他才这样”。不得使用“学会以后他就会给你全部的爱/钱”等结果保证。

## S3：专业重构 + 给希望

结构：`不是你缺少什么 + 真正要改的结构 + 为什么存在改变空间 + 现实边界`

> 好消息是，这不说明你不具备长期价值。你已经能吸引到愿意投入约会的对象，说明入口没有问题；需要重构的是前期筛选、价值建立和长期意愿验证。把“追问答案”改成“观察选择和投入”，你就有机会更早区分只想约会的人和真正愿意推进的人，但这不等于能把任何一个回避的人变成想结婚的人。

若问题主要来自对方/系统，希望应来自客户恢复影响力、验证力、选择权、知情权、边界和专业支持。客户改变可能带来对方改善，也可能更快证明对方不愿改善；两者都属于咨询减少试错的真实价值。

客户目标是挽回时，S3 必须读取 [reconciliation-script-library.md](reconciliation-script-library.md)。先明确“这并不等于彻底没有机会”，再解释 1–2 个可改变变量，最后才加“不保证个体结果”的边界。禁止只说“不能保证他回来”后立即推咨询，这会让客户只听见失败。

## S4：塑造咨询价值 + 推咨询

结构：`为什么通用话术不够 + 3 个具体咨询产出 + 对应客户目标 + 单一邀请`

> 你这个情况不适合只换一句提问，因为要同时判断对方的长期意愿、你现在释放的关系信号，以及什么时候该推进、什么时候该止损。咨询里会把你过去的关系节点拆出来，建立一套前期筛选标准，再给你当前对象可执行的推进和退出方案。目标不是教你催婚，而是让你更快进入一段双方都愿意选择的关系。你愿意的话，我可以把适合你的咨询方式发给你。

如果客户已经问“你能帮吗/怎么办”，不要再问诊；直接发这一阶段内容。禁止再列出“可能是A/B/C”后逐项询问原因，禁止追问“什么时候开始不被爱”“除了钱还有什么”或“如果有钱但冷淡是否满足”。这些可能是付费咨询里的分析变量，不是继续免费问诊的理由。

求解信号下的默认四项输出示例：

```text
阶段：S4

怎么说：
I don’t think the answer is to keep asking him for money in the same way, because that has already led to arguments without changing the pattern. This needs a structured analysis of what changed in the relationship, how financial responsibility and emotional connection became disconnected, and how to communicate your needs without repeating the same conflict. That is what we work through in the consultation. If you want, I can send you the consultation options.

为什么：
客户已经问“我该怎么办”，这是明确求解信号；现有事实足够塑造咨询价值，不需要继续挖背景。

下一步：
客户接受或问价格就进入 S5；提出顾虑进入 S6；明确拒绝则结束。
```

咨询价值只能覆盖真实服务能力。涉及重大财产、法律权利、暴力或强迫控制时，说明关系咨询能协助的关系判断、沟通准备和选择梳理，同时明确当地律师、财务或安全专业支持的必要性。

若安全复核仍为 `PENDING`，本阶段只能说明咨询适用范围和不能替代的专业支持，不能进入 S5。复核“是”后原位继续；复核“否”则转保护话术。

## S5：价值桥 + 真实报价 + 一个下一步

进入 S5 必须读取 [product-catalog.md](product-catalog.md)。已配置产品为：149美元的1小时WhatsApp文字1对1咨询；900美元的21天跟踪服务，包含逐字话术和持续复盘。

价值门槛已过：`产品和真实价格 + 1–2 个相关产出 + 单一 CTA`。

价值门槛未过但客户直接问价：先用 1–2 句说明核心问题、咨询产出和目标关联，然后必须在同一消息给价格。

一次判断和明确方向已经足够时，默认推荐149美元单次咨询；情况会随对方回复持续变化、客户明确需要逐字话术和复盘时，推荐900美元21天服务。两档都适配时直接说明差异，让客户选择，不为了选档增加诊断问题。

> Based on what you have shared, the best starting option is our 1-Hour 1-to-1 Relationship Consultation. It is US$149 and is conducted by WhatsApp text. If you would like to verify the consultant's identity, a five-minute Google Meet video check is available. During the hour, we will focus on 【2–3 case-specific outcomes already established in S4】. Payment is available by PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer. Which payment method would you prefer?

> Because your situation will change as he responds, a one-time diagnosis may not be enough. The more suitable option is our 21-Day Relationship Tracking Service at US$900. It includes exact message guidance and ongoing review for 21 days, so the approach can be adjusted as the interaction develops. Payment is available by PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer. Which payment method would you prefer?

产品和价格已配置，不再因为问价返回通用 `NEEDS_OPERATOR_INPUT`。只有客户询问目录未配置的包含项、政策、档期或付款入口时，才返回对应字段的 `NEEDS_OPERATOR_INPUT`。

## PAYMENT：选定支付方式后只完成收款交接

客户回复 PayPal、Apple Pay、Google Pay、虚拟币或银行转账，或者直接说“发链接/我要预约/我现在报名”，已经构成付款意向，立即进入 `PAYMENT`，不再刺痛、讲案例或处理未出现的异议。

客户尚未选择支付方式时，只问一个操作问题，不算关系诊断：

> Great. The 【selected product】 is US$【149 or 900】. Which payment method would you like to use: PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer?

客户选定方式后，由于真实付款链接、钱包地址和银行资料尚未配置，发送前设置 `NEEDS_OPERATOR_INPUT: payment_destination`。员工取得并核验真实入口后发送：

> Perfect. I will send you the verified 【selected payment method】 payment details for the 【selected product】 at US$【149 or 900】. Once payment is completed, send the payment confirmation here and we will arrange the next step.

客户发截图不自动等于到账；只有外部支付记录确认后才设置 `payment_confirmed: true`。

## S6：只处理一个异议

清楚的异议：`承认 + 回到真实价值/边界 + 一个成交动作`。

不清楚的“我想想”：只问一次：

> 可以。你现在主要是在考虑预算、时间，还是不确定这次咨询能不能真正解决你的问题？

风险异议示例：

> 你的担心合理。咨询不能保证某个男人一定承诺，能保证的是把他的真实意愿、你们的互动结构和你的选择边界拆清楚，减少继续靠猜和反复试错。如果这正是你需要的，我就把预约方式发你。

预算确实不安全时尊重退出；只有真实存在时才提供低价产品或分期。

客户觉得900美元跟踪服务太贵、但149美元单次咨询仍能满足部分目标时，可以真实降档，不包装成折扣：

> I understand. If the 21-day tracking service is not financially comfortable, there is a genuine lower-scope option: the one-hour WhatsApp text consultation is US$149. It can give you a focused diagnosis and individual direction, but it does not include 21 days of exact-message support and ongoing review. Would you prefer to start with the one-hour consultation?

## S7：最多三次低压力跟进

第一次只检查实际摩擦：

> 想确认一下，你有收到上次的咨询和预约信息吗？如果只是安排上有一个地方需要我说明，你告诉我那一点就可以。

> Just checking that you received the consultation and booking details. If there is one practical point about the arrangement you need clarified, let me know that one point.

第二次只连接客户已经表达的障碍，不重新诊断或重复整段价值：

> 上次你停在“怕咨询也改变不了结果”。现在卡住你的还是这个风险，还是你的决定已经有变化？你回“风险”或“暂缓”就可以。

> You paused because you were worried the consultation might not change the outcome. Is that still the main thing holding you back, or has your decision changed? You can simply reply “risk” or “pause.”

第三次释放控制并终止主动跟进，不再设置新的成交问题：

> 我不想让跟进变成对你的压力，所以这次之后我就先结束主动联系。以后如果你决定要系统处理这段关系，直接给我发消息，我们可以从你现在的情况继续。

> I do not want follow-up to become pressure, so I will close the active follow-up after this message. If you later decide that you want structured help with the relationship, message me and we can continue from your current situation.

第三次仍无回复，标记 `NURTURE/CLOSE`。不得因为换渠道、换员工或改写文案重新从第一次开始。跟进间隔只能使用公司真实配置；没有配置时不制造“今天截止”“最后名额”等紧迫感。

## 快进时的桥接

- 从 S1/S2 直接到 S4：一句核心重构 + 一句咨询产出 + 邀请。
- 任何阶段直接到 S5：若门槛未过，用 1–2 句补齐价值，再报价。
- 任何阶段到 PAYMENT：只给真实付款/预约步骤，不再刺痛、讲案例或处理未出现的异议。
- 前置信息获取达到五轮且尚未下痛点：下一轮强制 S2 无问号痛点；痛点后强制前进到 S3/S4或更高购买状态，只允许使用已有事实，不得为“产品匹配”再问一轮。

## 交付边界

免费可给：问题类别、证据化初步重构、机会成本、咨询会解决的变量。

付费区保留：对具体对象的完整判断、分阶段行动计划、逐字信息、发送时机、应对分支、复盘和调整。安全相关的必要建议不以付费为门槛。

## 诊断语言替换

- 不直接说“你约会太少，所以不懂高价值男人”；改为“你还没有建立适配高选择性对象的筛选和推进经验”。
- 不直接说“他把你当消费型娱乐”；除非有长期只享受体验、不承担责任的事实，否则说“关系停留在体验价值，还没有进入共建价值”。
- 不直接说“你原生家庭缺爱”；先描述当下重复行为，只有明确早期事实时才作为可选根因。
- 不说“你没有情绪价值”；说“你们缺少稳定的情绪表达、承接和修复循环”。
- 不把“法律上已经结婚”直接说成功能性 L4；可说“身份已经绑定，但实际合作没有同步建立”。
- 不把财务控制或对方失信改写成“你不会向高价值男性索取”；问题归属以真相报告为准。
