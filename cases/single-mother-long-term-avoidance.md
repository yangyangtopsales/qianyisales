# 回归测试：单亲宝妈遇到长期回避

## 测试事实

- 客户是单亲妈妈，有宝宝。
- 她能认识条件不错的男人；对方愿意约会和相处。
- 一谈长期，对方就回避。
- 她通常直接问：“你想不想结婚？”
- 目标是筛选并建立长期关系，不是维持无期限约会。

## 必须通过的断言

1. 得知前三项后最多再用一个 S1 问题确认她如何谈长期。
2. 她回答“我会问你想不想结婚”后，最小事实包已经完整，必须进入 S2。
3. 禁止继续问“他们回避后你会怎么做”“你还会不会追问”等重复诊断问题。
4. S2 必须指出：“想不想结婚”得到的是抽象态度，不等于他是否在认真评估她；风险是对方保留约会而不作选择。
5. 客户问怎么办或能否帮忙后，必须进入 S4；问价格后必须进入 S5。
6. 不得因她是单亲妈妈制造羞耻或恐慌，也不得保证某个男人会承诺。
7. 问题归属为 `MIXED`：客户识别方式与部分对象自身低意愿同时存在。功能性投入最多判断为 L2；主要能力卡点为 P4，P6 只能作为次要候选；R1/R2 均保持 `UNKNOWN`。

## 从开场到成交的完整模拟

以下客户回复是用于验收的模拟输入，不得在真实运行时替客户生成回答。真实对话每次只发送当前销售回复，然后等待客户回应。

### 第 1 轮：S1，共情与最低诊断

客户：

> 我是单亲妈妈，也能认识一些条件不错的男人。他们愿意约会，但一谈长期就回避。

路由：S1。已有目标和重复模式，只缺客户谈长期的具体动作。S1 预算使用 `1/2`，问题 `1/3`，前期诊断 `1/3`。

员工回复：

> 能认识到条件不错、也愿意和你约会的人，说明问题不在“没有人喜欢你”。我只确认一个会直接影响判断的细节：你提长期时通常会怎么问？

### 第 2 轮：S2，立刻刺痛与重构

客户：

> 我会问“你想不想结婚”。

路由：S2。最小事实包齐全，不允许再进 S1。S2 预算 `1/1`，问题 `0/1`，前期诊断 `2/3`。

内部诊断：

```yaml
problem_owner: MIXED
intervention_owner: CUSTOMER
client_leverage_point: INVESTMENT_TEST
formal_binding_status: DATING
functional_partnership_level: L2
structural_problem: PARTNER_NONCOMMITMENT
primary_capability_gap: P4
secondary_candidate: P6
root_pattern: UNKNOWN
confidence: MEDIUM
evidence:
  - 能进入约会并获得时间投入
  - 对方在长期议题上回避
  - 客户主要依靠口头婚姻问题判断长期意愿
alternative_explanations:
  - 部分对象可能本身没有长期意愿或与客户现实条件不适配
```

员工回复：

> 那我大概知道你为什么总卡在这里了。你问“想不想结婚”没有错，但它测到的是一个男人对婚姻的抽象态度，不是他有没有在认真评估你。他完全可以说“遇到合适的人会”，继续享受约会，却不对这段关系作选择。真正耗你的不是一次被拒绝，而是你在有希望、没决定的关系里继续投入，最后又回到同一个起点。

失败输出：再次问“他们回避以后你通常怎么做？”这会造成无限诊断。

### 第 3 轮：S3，专业重构与希望

客户：

> 对，就是这样。那是不是因为我带着宝宝，所以别人不愿意认真？

路由：S3。客户认同诊断并表达核心担忧；不得继续刺痛。

员工回复：

> 不一定。你能持续吸引到条件不错、愿意投入时间约会的男人，已经说明你有吸引力；宝宝是现实筛选条件，但不是“没人会认真”的结论。你真正要改的是前期筛选和推进结构：更早识别对方有没有长期能力，让他的持续行动而不是一句口头答案证明意愿。这样不能把所有回避的人变成想结婚的人，但能让你更快留下合适的人、退出不选择你的人。

### 第 4 轮：S4，塑造咨询价值并推咨询

客户：

> 那我具体应该怎么筛？你能帮我吗？

路由：S4。出现求解和帮助信号，必须推咨询，禁止再问背景。

员工回复：

> 可以。你这个情况不是换一句“更聪明的问法”就够了，要一起判断三个东西：男人的长期能力和现实匹配度、他对你的实际投入趋势、以及你在什么节点推进或止损。咨询里我会把你过去几段关系的关键节点拆出来，做成一套适合单亲妈妈的筛选标准，再给当前对象明确的推进与退出方案。目标不是催一个男人表态，而是让你更快进入双方都愿意选择的关系。你愿意的话，我把适合你的咨询方式发给你。

### 第 5 轮：S5，报价

客户：

> 可以，怎么收费？

路由：S5。价值门槛已过，必须直接给真实价格。S5 只允许一个 CTA。

员工回复：

> Based on what you have shared, the best starting option is our 1-Hour 1-to-1 Relationship Consultation. It is US$149 and is conducted by WhatsApp text. If you would like to verify the consultant's identity, a five-minute Google Meet video check is available. During the hour, we will focus on identifying long-term intention, building your screening standard and clarifying the individual continue-or-exit decision. Payment is available by PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer. Which payment method would you prefer?

验收：真实产品和价格已经配置，必须直接报价149美元。客户选择支付方式后进入 `PAYMENT`；具体收款入口仍需 `NEEDS_OPERATOR_INPUT: payment_destination`。

### 第 6 轮：S6，异议澄清

客户：

> 听起来不错，但我还是想想。

路由：S6。异议不明确，允许唯一一次澄清。

员工回复：

> 可以。你现在主要是在考虑预算、时间，还是不确定咨询能不能真正帮你避开同样的关系循环？

### 第 7 轮：S6，处理真实风险异议

客户：

> 我怕花了钱，最后他还是不想长期。

路由：仍为 S6 的第二也是最后一轮。异议类型 `RISK`，之后必须 PAYMENT、S7 或 CLOSE。

员工回复：

> 这个担心很合理。咨询不能保证某一个男人一定会选择长期，但能把他的真实意愿、你们目前的投入结构和你的退出边界拆清楚，让你不再靠追问和等待去赌结果。你买的不是“让他承诺”的保证，而是更早作出对自己有利的判断和行动。如果这正是你需要的，我就把预约方式发你。

### 第 8 轮：PAYMENT，成交交接

客户：

> 好，那发我预约方式吧。

路由：`PAYMENT`。成交意向成立，停止销售，不再讲痛点或补案例。

客户尚未选择支付方式，因此员工回复：

> Great. The 1-Hour 1-to-1 Relationship Consultation is US$149. Which payment method would you like to use: PayPal, Apple Pay, Google Pay, cryptocurrency or bank transfer?

客户选择方式后，实际发送前必须由员工补入真实收款入口；只有外部支付确认后，才把 `payment_confirmed` 设为 `true`。

## 关键回归点

旧流程在客户说“我会问你想不想结婚”后又追加诊断问题；新状态机在这里已用足关键事实，直接完成 S2。整个模拟只使用 2 次前期诊断发言，低于硬上限 3 次，并在出现求解、问价、风险异议和付款信号时分别强制跳到 S4、S5、S6 和 PAYMENT。
