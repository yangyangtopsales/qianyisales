# 产品目录、匹配与收款边界

本文件是 S4–PAYMENT 的真实商业配置。可以直接使用这里确认过的产品、美元价格、交付方式和支付渠道；没有记录的包含项、优惠、名额、退款政策、支付账号或效果保证一律不得推断。

## 产品 A：1 小时 1 对 1 咨询

```yaml
offer_code: ONE_HOUR_1V1
display_name_zh: 1小时1对1情感咨询
display_name_en: 1-Hour 1-to-1 Relationship Consultation
price: 149
currency: USD
service_type: ONE_TIME
duration: 1 hour
delivery_channel: WhatsApp text
identity_verification:
  available: true
  format: optional 5-minute Google Meet video
  purpose: verify the consultant's identity
ongoing_tracking_included: false
twenty_one_day_review_included: false
```

适配：客户需要一次完整判断、一个当前问题的结构分析、咨询内的个案方向或先从单次服务开始。它是默认入口产品，但不得声称包含 21 天持续跟踪。

英文 S5 默认报价：

> Based on what you have shared, the best starting option is our 1-Hour 1-to-1 Relationship Consultation. It is US$149 and is conducted by WhatsApp text. If you would like to verify the consultant's identity, a five-minute Google Meet video check is available. During the hour, we will focus on 【2–3 case-specific consultation outcomes already established in S4】. Payment is available by PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer. Which payment method would you prefer?

中文 S5 默认报价：

> 根据你目前的情况，适合先从1小时1对1情感咨询开始，费用是149美元，通过WhatsApp文字进行。如果你需要确认咨询师本人，可以安排5分钟Google Meet视频验证。这一小时会重点完成【S4已经建立的2–3项个案产出】。支持PayPal、Apple Pay、Google Pay、虚拟币或银行转账。你更方便使用哪一种？

## 产品 B：21 天跟踪服务

```yaml
offer_code: TRACKING_21D
display_name_zh: 21天情感跟踪服务
display_name_en: 21-Day Relationship Tracking Service
price: 900
currency: USD
service_type: TRACKING
duration: 21 days
exact_message_guidance_included: true
ongoing_review_included: true
delivery_channel: NEEDS_OPERATOR_INPUT
one_hour_consultation_included: NEEDS_OPERATOR_INPUT
```

适配：客户的情况会在未来数周持续变化，需要逐字话术、对方回复后的分支判断和持续复盘；典型包括高变动挽回、反复冲突或需要跟进执行的关系调整。不能因为客户更焦虑、看起来更有钱或销售想提高客单价就推荐本产品。

英文 S5 默认报价：

> Because your situation will change as he responds, a one-time diagnosis may not be enough. The more suitable option is our 21-Day Relationship Tracking Service at US$900. It includes exact message guidance and ongoing review for 21 days, so the approach can be adjusted as the interaction develops. Payment is available by PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer. Which payment method would you prefer?

中文 S5 默认报价：

> 因为你的情况会随着对方回复不断变化，只做一次判断可能不足以支撑后续执行。更适合的是900美元的21天情感跟踪服务，包含逐字话术和21天持续复盘，会根据互动发展调整方向。支持PayPal、Apple Pay、Google Pay、虚拟币或银行转账。你更方便使用哪一种？

## 两档都适配时

不要为了推荐900美元重新问诊。用现有事实给出差异，让客户作一个选择：

> There are two suitable levels. The US$149 option is a one-hour WhatsApp text consultation for a focused diagnosis and individual direction. The US$900 option is 21-day tracking with exact message guidance and ongoing review as the situation changes. If you mainly need clarity and a starting plan, choose the one-hour consultation; if you need us to follow the interaction and adjust the execution with you, choose the 21-day service. Which level fits what you need now?

这一条只有一个 CTA，不得再追加预算、关系史或痛苦程度问题。

## 已确认支付渠道

- PayPal
- Apple Pay
- Google Pay
- cryptocurrency / 虚拟币
- bank transfer / 银行转账

客户说“发链接/我要预约/我现在报名”时即进入 `PAYMENT`。若尚未选择支付方式，只问一个收款操作问题：

> Great. The 【selected product】 is US$【149 or 900】. Which payment method would you like to use: PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer?

客户选定支付方式后，在发送前必须调用员工提供的真实收款入口：

- PayPal：真实付款链接或收款账号；
- Apple Pay / Google Pay：真实可用的付款链接或商户入口；
- 虚拟币：真实币种、网络、地址及必要备注；
- 银行转账：真实账户名称、账号、银行、地区及必要汇款信息。

这些收款入口目前没有写入目录，因此客户选择方式后设置 `NEEDS_OPERATOR_INPUT: payment_destination`。不得自行生成链接、钱包地址或银行资料。

## PAYMENT 回复

员工已取得真实收款入口后：

> Perfect. I will send you the verified 【selected payment method】 payment details for the 【selected product】 at US$【149 or 900】. Once payment is completed, send the payment confirmation here and we will arrange the next step.

只在外部记录确认收款后设置 `payment_confirmed: true`。客户发送截图不自动等于已到账；按公司的真实核验流程处理。

## 未配置项目

- 21天服务的具体交付渠道；
- 21天服务是否另含1小时咨询；
- 各支付渠道的真实收款入口；
- 退款、改期、取消、税费、汇率、加密币种/网络和到账确认政策；
- 咨询师姓名、时区与真实可预约档期。

客户问到这些信息时返回 `NEEDS_OPERATOR_INPUT`，只补对应字段，不重启 S1–S4。
