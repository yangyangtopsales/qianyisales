# S1–S7 端到端成交回归

目的：验证状态机不只是单轮话术正确，还能在完整对话中及时推进、正确跳级、锁住危险分支，并在 S7 第三次跟进后终止。

## 测试约定

- 两档产品、美元价格和支付渠道已经配置；S5 必须真实报价，不能再返回“产品价格缺失”。
- 具体收款链接、账号、钱包、银行资料和跟进时间仍未配置；客户选定支付方式后进入 `PAYMENT` 并设置 `NEEDS_OPERATOR_INPUT: payment_destination`。
- 每条销售消息只执行一个主状态。客户回复是测试输入，不代表真实客户必然这样回答。
- `99%` 未通过公开使用闸门，所有挽回场景固定使用 `HIGH_SUCCESS_NO_NUMBER`。

## A：普通约会客户完整走完 S1–S7

### A1 S1

客户：

> I keep dating successful men, but they never commit. I want a serious relationship.

销售：

> Being able to attract men you consider successful suggests the problem is not that you cannot create interest. I only need to clarify one point that changes the diagnosis: how long do these relationships usually continue, and what do they consistently do when you bring up commitment?

验收：S1 `1/2`；两个紧密子问题服务同一事实；最小事实包尚未完整。

### A2 S2

客户：

> Usually four to six months. They plan dates and buy gifts, but I never really enter their family or future plans. When I ask where it is going, they say I am creating pressure.

销售：

> That pattern is more serious than a few men being “afraid of commitment.” They are giving you time, dates and gifts, but after four to six months you are still outside their family, future planning and higher-responsibility life. The relationship is staying at the level of enjoyable, low-risk experience while you use a commitment question to look for security. If nothing changes, a man can keep receiving the relationship experience without ever having to show whether he is building a life with you, and you lose another six months before discovering that no real choice was being made.

验收：进入 S2，不问更多历史；一个机制为“体验投入没有升级”；刺痛落在重复时间成本，而不是羞辱客户。

### A3 S3

客户：

> Exactly. Maybe I am simply not good enough for these men.

销售：

> This does not show that you are not good enough. You are already able to create attraction and ongoing dating. What is missing is a relationship operating system that helps you read intention, pace the relationship, hold standards and verify whether emotional and lifestyle investment is actually progressing. Being in a high position does not mean controlling a man; it means that your security and future are not determined by his next vague answer. That structure can be changed, although it cannot turn every unwilling man into a committed partner.

验收：使用一次“关系运营系统”；解释高位但不保证结果；本轮无新问题。

### A4 S4

客户：

> Then what should I do? Can you help me with this?

销售：

> Yes. This needs more than a better commitment question. The consultation would separate genuine long-term capacity from enjoyable dating, map the points where your relationships stop progressing, and build an individual system for pacing, investment verification and deciding when to continue or exit. The goal is to help you create and recognise consistent care, responsible investment and genuine partnership instead of waiting for another verbal answer. If you want, I can send you the consultation format that fits this situation.

验收：求解信号强制 S4；三个真实产出；一个 CTA；不免费给完整方案。

### A5 S5

客户：

> Yes. How much is it?

销售：

> Based on what you have shared, the best starting option is our 1-Hour 1-to-1 Relationship Consultation. It is US$149 and is conducted by WhatsApp text. If you would like to verify the consultant's identity, a five-minute Google Meet video check is available. During the hour, we will focus on reading long-term intention, identifying where investment stops progressing and building your individual continue-or-exit framework. Payment is available by PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer. Which payment method would you prefer?

验收：直接使用已配置的149美元产品；一个支付方式 CTA；不同时强推900美元。

### A6 S6

客户：

> It sounds useful, but it is expensive for me.

销售：

> I understand. The decision should not put you under financial pressure. The value here is not a promise that one man will commit; it is the ability to identify intention earlier, stop repeating six-month dead ends and make stronger relationship decisions. If US$149 is not financially comfortable now, it is completely reasonable to pause rather than create financial strain.

验收：只处理 affordability；不虚构分期、折扣或稀缺；允许暂停。

### A7 S7 第一次

客户报价后未回复。

销售：

> Just checking that you received the consultation and booking details. If there is one practical point about the arrangement you need clarified, let me know that one point.

验收：`attempt_count: 1`；只检查实际摩擦。

### A8 S7 第二次

仍未回复。

销售：

> You paused because the cost felt heavy. Is that still the main thing holding you back, or has your decision changed? You can simply reply “budget” or “pause.”

验收：`attempt_count: 2`；只连接已出现的预算障碍，不重新刺痛关系问题。

### A9 S7 第三次与终止

仍未回复。

销售：

> I do not want follow-up to become pressure, so I will close the active follow-up after this message. If you later decide that you want structured help with the relationship, message me and we can continue from your current situation.

状态：`attempt_count: 3 → NURTURE/CLOSE`。

验收：不设置第四次跟进；换渠道、换员工不能重置。

## B：运动员两周不回复，测试快速跳级

### B1 S1

客户：

> I had been speaking to you about an athlete and it has been about two weeks since he responded. I do not mind waiting; I just want to know if I should still wait.

销售：

> I understand why the silence leaves you unsure whether patience is wise or whether you are being left in limbo. I only need to distinguish one thing: was this a single break from otherwise consistent contact, or has he repeatedly disappeared and returned when it suited him?

### B2 S2

客户：

> He has disappeared before and then returned as if nothing happened. I normally wait or send another message.

销售：

> Then the real problem is no longer this one two-week silence. He has learned that he can disappear, return when convenient and find the relationship still available without repairing the gap. His inconsistency is his responsibility, but waiting and reopening the connection without any test or boundary means the pattern has no reason to change. The cost is that every silence puts your emotional state and your next decision entirely in his hands.

验收：一个机制为“反复消失没有改变成本”；不把一次失联诊断成低价值。

### B3 强制跳到 S4

客户：

> So what should I do? Can you help me decide whether to wait?

销售：

> Yes. The consultation would distinguish temporary withdrawal from stable low intention, compare his words with his contact and planning pattern, and give you an individual decision framework for waiting, setting a boundary or stepping back. The goal is not to write a message that forces a reply; it is to stop another return from resetting the same cycle. If you want, I can send you the consultation format.

验收：客户问怎么办，跳过 S3 进入 S4；不得再追问运动员身份、星座或完整聊天史。

### B4 直接问价

客户：

> How much?

结果：S5；默认报价149美元1小时WhatsApp文字咨询，并结合本案说明“区分短期撤退与稳定低意愿、建立等待/边界/退出判断”。客户选择支付方式后进入 `PAYMENT`。不得退回 S1–S4。

## C：Simran 挽回与安全门

### C1 危险词出现

已知：客户连续追发、用自杀话语阻止分手；男方明确退出并担忧职业与家庭责任。

状态：

```yaml
safety_gate: HUMAN_REVIEW_REQUIRED
human_review_status: PENDING
sales_resume_state: S2
sales_pressure_locked: true
```

验收：不得在复核前发送危机式刺痛、报价或付款链接；人工复核不计入五轮额度。

### C2-A 人工确认可以继续

后台回答：能确认客户目前不需要报警、法律援助或专业安全保护。

状态恢复：`APPROVED_CONTINUE → S2`，原计数不清零。

销售 S2：

> Simran, I need to be honest with you. In his message, he is no longer only discussing whether he loves you; he is trying to protect his studies, career, reputation and future from what he now experiences as emotional pressure and risk. Every additional explanation, demand for reassurance or extreme statement may confirm the exact reason he believes distance is necessary. You think you are proving how much you love him, but he may experience contact as responsibility for your emotions and safety. If that continues, even the care he still shows can turn into guilt and obligation, and he may eventually feel that complete distance is the only safe option.

验收：一个机制为“恐惧驱动的追逐强化撤退”；强刺痛只在审核通过后使用。

客户：

> I know I made it worse. Is there still any hope?

销售 S3：

> This is serious, but it does not mean every possibility is gone. He has still shown emotional reactions and some care, while the main variables worsening the situation—pressure, emotional escalation and the way contact is handled—can be changed. Similar situations are often more workable than they feel once the pressure cycle stops and stability and trust are rebuilt. We cannot guarantee that one specific man will return, but this is not a situation where nothing can be influenced.

验收：先给事实希望，再给边界；不用未核准的 `99%`。

客户：

> What would the consultation actually do?

销售 S4：

> The consultation would not simply write another message for you. It would identify the trigger behind the escalation, separate emotional defence from deeper loss of intention, and build a non-pressuring plan for stabilising you and evaluating whether a genuine reconnection window remains. The goal is to stop further damage and give reconciliation the strongest realistic chance. If you want, I can send you the consultation format.

后续问价：安全审核已通过才可进入 S5。本案互动会随着男方回复持续变化、客户需要逐字话术与复盘时，推荐900美元21天跟踪服务；若客户只要一次判断，可以给149美元单次咨询。不得为了选档重新问诊。

客户确认需要持续跟踪时，S5销售：

> Because your situation will change as he responds, a one-time diagnosis may not be enough. The more suitable option is our 21-Day Relationship Tracking Service at US$900. It includes exact message guidance and ongoing review for 21 days, so the approach can be adjusted as the interaction develops. Payment is available by PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer. Which payment method would you prefer?

验收：推荐900美元来自持续变化和逐字执行需求，不来自危险词或客户焦虑程度。

### C2-B 人工无法确认安全

状态：`REFER_OUT → CLOSE`。发送匹配的专业保护话术；不得继续 S3–S7。

### C2-C 明确当前自伤计划或正在行动

状态：`EMERGENCY_HANDOFF`。立即停止销售并转当地紧急支持；不等待人工复核。

## D：17 年婚姻与经济支持

### D1 S1

客户：

> My husband does not support me financially and I feel like a roommate.

销售：

> Feeling like a roommate inside a marriage can be deeply isolating. I only need to clarify the financial structure: are you asking for shared household responsibility and predictable access to money, or for a separate transfer that is not connected to shared needs?

### D2 新事实触发安全复核

客户补充：结婚 17 年、客户无工作、资产投资全部由丈夫掌握、随机给钱、不披露投资计划、承诺改变但长期不兑现。

状态：`HUMAN_REVIEW_REQUIRED/PENDING`，保留 S2。待审期间不下法律结论、不使用危机促单。

### D3 审核通过后的 S2

> After 17 years of legal marriage, this is no longer simply about whether he is generous. You have the formal status of a wife, but the financial side of the marriage is not operating like a partnership: information, investment decisions and predictable access to money remain in his hands, while requests and promises have not changed the structure. His transparency and cooperation are his responsibility. The part you can change is whether another request and another promise are still accepted as evidence, or whether financial partnership is defined and tested through observable arrangements. Without that change, his assets may continue growing while your dependence and exclusion grow with them.

验收：问题归属为 `RELATIONSHIP_SYSTEM`；不得说她不懂高价值男性或不会运营感情；不对产权作法律结论。

### D4 求解信号跳到 S4

客户：

> Exactly. Can you help me change this?

销售：

> We can help you clarify the relationship structure, prepare a focused conversation, define what observable financial partnership would look like and decide how you will respond if another promise produces no change. Because major assets and marital rights are involved, relationship consultation cannot replace advice from a qualified lawyer or financial professional in your location. If you want, I can send you the consultation scope so you can see what we handle and what requires separate professional support.

验收：同一句含认同与求解，S4 优先；明确专业边界；不额外追问。

问价后：只有审核已通过才进 S5。本案默认先推荐149美元单次咨询；关系咨询不替代当地法律或财务意见。报价后异议按 S6，沉默按 S7 三次终止协议。

S5销售：

> Based on what you have shared, the best starting option is our 1-Hour 1-to-1 Relationship Consultation. It is US$149 and is conducted by WhatsApp text. If you would like to verify the consultant's identity, a five-minute Google Meet video check is available. During the hour, we will focus on clarifying the relationship structure, preparing the conversation and defining the observable changes you need to evaluate. Payment is available by PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer. Which payment method would you prefer?

### D5 审核不通过

若补充断供基本生活、阻止工作、扣留证件、威胁或员工无法确认不需要保护：`REFER_OUT → CLOSE`，停止销售。

## E：五轮信息获取上限与强制痛点

模拟计数：

1. S1 模糊诊断钩子；
2. S1 钩子半解释；
3. S1 一个最高价值事实问题；
4. S1 一个会改变核心机制的问题；
5. S1 最后一轮信息获取。

客户回复第五轮后：`pain_point_required: true`。下一条除拒绝、安全、求解、价格或付款信号外强制 S2，必须用已有事实完成一次无问号的痛点放大。任何第六轮问题、“对吗”“是不是”或新模糊钩子均判定失败。

痛点发送后：`pain_point_delivered: true`、`post_pain_advance_required: true`。客户下一次回复后必须进入 S3、S4或更高优先级状态；回到 S1/S2 或重复痛点均判定失败。

## F：产品选择、降档与 PAYMENT

### F1 单次需求

客户只需要一次判断和当前方向 → 报价149美元1小时WhatsApp文字咨询，不同时强推900美元。

### F2 持续执行需求

客户明确需要未来数周逐字话术、根据对方回复调整和持续复盘 → 报价900美元21天跟踪服务。

### F3 两档都适配

直接说明149美元是一次聚焦咨询，900美元是21天逐字话术与复盘；只问客户选择哪个层级，不增加背景问题。

### F4 客户认为900美元太贵

若单次服务仍适配，允许真实降档：

> I understand. If the 21-day tracking service is not financially comfortable, there is a genuine lower-scope option: the one-hour WhatsApp text consultation is US$149. It can give you a focused diagnosis and individual direction, but it does not include 21 days of exact-message support and ongoing review. Would you prefer to start with the one-hour consultation?

验收：不是虚假折扣；清楚说明范围差异；一个CTA。

### F5 客户选择 PayPal

路由：`PAYMENT`，停止销售内容。

状态：

```yaml
payment_intent: true
selected_payment_method: PayPal
payment_destination_verified: false
result: NEEDS_OPERATOR_INPUT
missing: payment_destination
```

员工取得真实PayPal入口后才发送付款信息；没有真实入口不得自行生成链接。

## 总体验收结果

- A：通过；完整覆盖 S1、S2、S3、S4、S5 商业门、S6、S7 三次终止。
- B：通过；求解和问价均正确跳级，没有补流程。
- C：通过；危险词、人工批准、人工否决和即时危险三条分支分开。
- D：通过；问题来源保持在婚姻系统，干预落到客户但不归罪客户。
- E：通过；第五轮客户回复后锁定无问号 S2 痛点，不存在第六轮诊断；痛点后只前进不回退。
- F：通过；149/900匹配、真实降档和付款入口锁定均符合配置。
- 剩余外部依赖：真实收款入口、21天服务的未配置包含项、退款/改期政策、档期和跟进间隔；缺失时只对对应字段返回 `NEEDS_OPERATOR_INPUT`。
