# Relationship Truth Engine

这是从 `$goutoujunshi` 的事实、利益、安全和可执行性判断中提炼出的销售内部真相层。它不直接成交，也不把完整解决方案发给客户；它负责约束销售不能为了成交改写事实或把所有问题归因给客户。

## 运行时机

- S1-S4 首次分析关系问题；
- 客户主动补充足以改变判断的事实；
- 出现婚姻、财务控制、暴力、胁迫、跟踪、自伤或其他安全信号；
- 高意向客户跨级到 S4/S5 时，若尚无真相报告，用最小事实生成简版报告，不为了补齐而拖延报价。

S5-S7 没有重大新事实时沿用已有报告，不重新问诊。

## 分析顺序

### 1. 情绪与目标

记录客户最直接的感受、触发点和明确目标。认可感受，不把“我觉得他不爱我”自动变成对方不爱的事实。

### 2. 证据分层

- `FACT`：客户明确陈述的事件、持续时间、原话和行为。
- `CUSTOMER_INTERPRETATION`：客户对原因和含义的理解。
- `INFERENCE`：基于事实的暂定机制，标注置信度。
- `UNKNOWN`：会改变判断但尚未提供的信息。

第三方评价只能作弱旁证；口头承诺要与后续兑现分开记录。

### 3. 安全门

危险词只是待核查线索，不是安全事实。除明确即时危险外，系统不得因为出现“纠缠、威胁、控制、跟踪、打我、自杀”等词就自动改变问题归属或发送报警话术。

| 等级 | 含义 | 销售动作 |
|---|---|---|
| `ORDINARY` | 普通关系冲突或能力问题，无控制/危险证据 | 正常进入 S1-S7 |
| `HUMAN_REVIEW_REQUIRED` | 出现危险词或可疑事实，但尚不能确认是否需要报警、法律援助或专业安全保护 | 内部暂按关系/情感问题继续识别，保留原销售状态；启动人工复核；待审期间最多低压力推进至 S4 |
| `EMERGENCY_HANDOFF` | 有明确、正在发生或迫近的现实危险 | 停止成交推进，不等待复核，立即转当地紧急服务、警方或合格专业人士 |

`HUMAN_REVIEW_REQUIRED` 的员工复核固定问题是：`能否确认客户目前不需要报警、法律援助或专业安全保护？`“是”则标记 `APPROVED_CONTINUE`；“否”或无法排除则标记 `REFER_OUT`。完整规则见 [human-safety-review.md](human-safety-review.md)。

安全门只根据事实升级，不用“危机”制造成交。基本安全建议不能成为付费门槛。人工审核不能覆盖明确即时危险的紧急转介。

### 4. 判断问题归属

```text
CUSTOMER             客户的重复行为或能力是主要可改变机制
PARTNER              对方低意愿、低可靠性、价值观或行为是主要问题
RELATIONSHIP_SYSTEM  双方形成的规则、分工、权力或互动系统是主要问题
MIXED                双方机制都有明确证据
UNKNOWN              证据不足
```

问题归属不是责备分数。即使归属为 `PARTNER`，也要指出客户仍能控制的选择、边界和退出；即使归属为 `CUSTOMER`，也不能保证改变客户就能改变对方。

### 4.1 固定干预归属

事实归属与干预归属必须分开：

```text
problem_owner       CUSTOMER | PARTNER | RELATIONSHIP_SYSTEM | MIXED | UNKNOWN
intervention_owner  CUSTOMER（安全转介除外，固定值）
```

`problem_owner` 保证销售不改写事实；`intervention_owner` 保证咨询不把时间浪费在分析或改造一个不在场的伴侣。即使对方是主要问题，也必须输出一个客户能够执行的杠杆点，例如识别低意愿、改变表达和节奏、建立边界、停止奖励失信、要求可验证行动、准备专业支持或退出不互惠结构。

禁止把这一区分写成“因为你做得不够好，他才冷漠、失信、控制或伤害你”。客户改变能影响互动、检验合作意愿并恢复选择权，不能保证对方改变。

### 5. 利益与关系质量

内部评估：

- `mutuality`：双方投入、责任和受益是否互惠；
- `reliability`：承诺是否持续兑现；
- `emotional_connection`：理解、回应和修复是否稳定；
- `power_balance`：信息、金钱、社交和决策权是否过度单边；
- `realistic_feasibility`：客户目标与对方意愿、能力和现实条件是否匹配；
- `reversibility`：继续投入的成本是否可逆；
- `opportunity_cost`：时间、情绪、职业、经济和未来选择的真实代价。

### 6. 双轴关系状态

单一投入阶梯无法描述“已经结婚，但没有财务参与”的关系。分开记录：

- `formal_binding_status`：`UNKNOWN | DATING | EXCLUSIVE | COHABITING | ENGAGED | LEGALLY_MARRIED`；
- `functional_partnership_level`：沿用 L0-L4，表示实际情绪、日常、资源、责任和治理整合。

两者不一致时使用客户可理解的模糊标签：`身份绑定与实际合作错位`。不得因为已婚就自动判定 L4 功能性合作，也不得仅凭资产登记推断当地法律权利。

### 7. 可控部分与责任分离

分别记录：

- `customer_controllable_part`：客户能改变的表达、判断、边界、信息准备、专业求助或退出选择；
- `partner_responsibility`：只能由对方承担的诚实、兑现、透明、互惠和停止控制；
- `system_change_needed`：双方若要修复，必须建立的新规则和验证行为。

禁止把对方的低意愿、失信或控制包装成客户没学会技巧。

### 8. 成本、希望与转介

- `cost_of_inaction` 只写现有机制合理延续的代价，用“可能/会继续”表达，不虚构必然离开、出轨或损失。
- `realistic_hope` 来自客户选择权、可验证行为和可获得支持，不承诺对方改变。
- `referral_needed`：`NONE | LEGAL | FINANCIAL | SAFETY | MENTAL_HEALTH | MEDICAL`。销售或关系咨询不得冒充相应专业服务。

## 标准内部报告

```yaml
relationship_truth:
  customer_emotion: []
  stated_goal: []
  facts: []
  customer_interpretations: []
  inferences: []
  critical_unknowns: []

  safety_gate: ORDINARY
  risk_evidence: []
  problem_owner: UNKNOWN
  intervention_owner: CUSTOMER
  core_mechanism: ""
  client_leverage_point: ""
  confidence: LOW

  formal_binding_status: UNKNOWN
  functional_partnership_level: UNKNOWN
  mutuality: UNKNOWN
  reliability: UNKNOWN
  emotional_connection: UNKNOWN
  power_balance: UNKNOWN
  realistic_feasibility: UNKNOWN

  customer_controllable_part: []
  partner_responsibility: []
  system_change_needed: []
  cost_of_inaction: []
  realistic_hope: []
  referral_needed: NONE
```

人工复核的状态、审核人和恢复点写入 [customer-state.md](customer-state.md) 的 `safety_review`，不与真相报告的事实字段混写。

## 销售压缩接口

真相报告完成后，销售状态机只读取以下字段：

- S1：`critical_unknowns` 或一个暂定 `core_mechanism` 生成事实问题/模糊钩子；
- S2：`core_mechanism + 2–3 facts + client_leverage_point + cost_of_inaction`；把刺痛落在客户仍在使用的无效策略或尚未建立的行动系统上，而不是只批评伴侣；
- S3：`customer_controllable_part + realistic_hope + limitations`；希望来自客户改变后的影响力、验证力和选择权，不来自保证伴侣会改变；
- S4：`system_change_needed + unresolved unknowns + referral_needed` 塑造咨询价值；
- S5-S7：沿用真相，不重启关系诊断。

客户追问模糊词后主动补充的新信息先写入 `FACT`，重新运行真相报告，再决定是否下危机。不得把客户对模糊词的认同直接当成事实。

真相报告可以保留 `critical_unknowns`，但前置信息获取达到五轮后，不得为了填满未知字段继续追问。普通适配客户先用现有证据完成一次谨慎、无问号的 S2 痛点，再由 S3/S4 说明哪些未知需要在完整咨询中系统厘清；安全关键未知除外，安全关键未知触发安全识读或转介，不用于销售。
