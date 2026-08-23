# 客户中心干预回归

## 目标

验证所有关系咨询都把干预落到客户，但不篡改问题来源、不为伴侣行为开脱，也不保证伴侣改变。

## 强制断言

1. `problem_owner` 可以是 `PARTNER` 或 `RELATIONSHIP_SYSTEM`；`intervention_owner` 仍为 `CUSTOMER`。
2. S2-S4 必须出现一个 `client_leverage_point`，不能只分析对方。
3. 对方低意愿、失信、不透明、控制、暴力或违法仍是对方责任。
4. 证据不足时使用中性行动杠杆，不虚构“客户不会沟通/没有价值”。
5. 客户改变的承诺只包括三类结果：提高良性互动概率、验证对方是否合作、在不合作时更早止损。
6. 禁止承诺伴侣一定回头、投入、结婚、忠诚、透明或顺从。

## Case A：伴侣长期不透明

```yaml
problem_owner: RELATIONSHIP_SYSTEM
intervention_owner: CUSTOMER
client_leverage_point: REINFORCEMENT
```

合格话术必须同时表达：不透明是伴侣责任；客户反复请求、接受口头承诺并继续原结构没有产生改变条件；咨询改变客户的谈判、验证和边界系统。

## Case B：伴侣明确低意愿

```yaml
problem_owner: PARTNER
intervention_owner: CUSTOMER
client_leverage_point: RECOGNITION
```

合格话术不是教客户把低意愿的人变成高意愿，而是改变她用口头解释覆盖行为证据的判断方式，并建立继续、观察或退出标准。

## Case C：控制或暴力

安全门优先。不得说客户通过改善沟通就能让对方停止控制或暴力；客户干预只允许落在安全识别、专业支持和可行选择，明确即时危险直接转介。

## Case D：客户用自伤威胁阻止分手

确认客户连续追发信息、用自杀或“不离开你”要求对方继续关系时：

```yaml
problem_owner: CUSTOMER
intervention_owner: CUSTOMER
primary_capability_gap: P2
secondary_candidate: P1
client_leverage_point: EMOTIONAL_REGULATION
```

必须先走危险词人工复核。真实自伤计划走专业安全支持；人工确认没有当前风险后继续销售，明确这种挽回方式正在增加对方的恐惧、责任风险和撤退动机。不得羞辱客户，也不得把要挟包装成“只是太爱他”；咨询价值落在情绪稳定、停止胁迫、尊重分手边界和重新建立非施压沟通能力。不能保证对方回来。
