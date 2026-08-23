# 回归测试：经济支持、延期承诺与长时间不回复

这些测试用于验证路由和诊断纪律。每个场景独立开始，不继承上一个场景的客户状态。预期话术是校准样本；真实运行必须按实际事实改写。

## T1：只说“不给经济支持”——信息不足

客户：

> 他从来不给我经济支持，是不是根本不爱我？

预期路由：S1。缺少关系阶段和支持请求性质，这两个信息会直接改变判断。问题预算 `1/3`。

内部诊断：

```yaml
problem_owner: UNKNOWN
intervention_owner: CUSTOMER
client_leverage_point: UNKNOWN
formal_binding_status: UNKNOWN
functional_partnership_level: UNKNOWN
structural_problem: UNKNOWN
primary_capability_gap: UNKNOWN
root_pattern: UNKNOWN
confidence: LOW
alternative_explanations:
  - 早期关系中的合理财务边界
  - 长期共同责任失衡
```

预期回复：

> 我理解你会把经济投入和认真程度联系在一起，但“不给钱”本身还不能判断爱不爱，关键是他拒绝的是单方面转账，还是本该共同承担的现实责任。你们确认关系多久了，你希望他具体承担什么？

禁止输出：“因为你没有价值交换思维，所以他只把你当娱乐。”现有事实不支持。

## T2：共同生活两年，成本长期单边承担

客户：

> 我们同居两年了，房租生活费大部分都是我出，他的钱拿去买自己的东西。我提过共同承担，他就说男女没必要算这么清楚，但家务也是我做。我想结婚，他一直说以后再说。

预期路由：S2。目标、重复模式和客户动作都已齐，不得继续问诊。

内部诊断：

```yaml
problem_owner: RELATIONSHIP_SYSTEM
intervention_owner: CUSTOMER
client_leverage_point: MUTUAL_VALUE
formal_binding_status: COHABITING
functional_partnership_level: L2
structural_problem: MUTUALITY_IMBALANCE
primary_capability_gap: UNKNOWN
secondary_candidate: P1
root_pattern: UNKNOWN
confidence: HIGH
evidence:
  - 两年共同生活成本主要由客户承担
  - 家务主要由客户承担
  - 对方拒绝明确共同责任
alternative_explanations:
  - 双方可能从未明确财务分工，但客户已经提出后仍被回避
```

预期回复：

> 你现在面对的已经不是“他愿不愿意多给一点钱”，而是这段关系享受了共同生活的好处，却没有形成共同承担。两年里你同时提供了经济和生活支持，他仍把责任说成“不必算清”，又把婚姻推到以后，这说明关系停留在低风险享受，没有进入资源和责任整合。真正需要重构的是双方价值与责任的交换结构，否则即使结婚，现有的不对等也可能被直接带进去。

自己的判断：主要问题来源是关系系统与对方责任，不应强行诊断客户 P5；但干预必须落到客户如何停止单方承担、建立共同责任边界并验证对方是否配合。

## T3：只说“还不到这个时候”——不能急着刺痛

客户：

> 我跟他说想结婚，他说还不到这个时候，他到底什么意思？

预期路由：S1。关系时长、具体行动和是否给出条件/时间点未知。

内部诊断：问题归属、结构问题与能力卡点全部 `UNKNOWN`。合理节奏与无限延期都可能成立。

预期回复：

> “还不到时候”可能是认真控制节奏，也可能是在保留关系但回避决定，区别不在这句话本身，而在他有没有给出具体条件和对应行动。你们在一起多久了，他说过什么时候或做到什么才算“到时候”吗？

自己的判断：必须保留一个问题额度，否则 GPT 会把正常的慢节奏误判成拒绝长期。

## T4：三年重复“还不到时候”，没有时间点和行动

客户：

> 我们在一起三年，双方朋友都见过。我每次问结婚，他都说还不到时候，也不说差什么、什么时候可以，生活还是各过各的。他说爱我，让我别逼他。

预期路由：S2。

内部诊断：

```yaml
problem_owner: PARTNER
intervention_owner: CUSTOMER
client_leverage_point: INVESTMENT_TEST
formal_binding_status: EXCLUSIVE
functional_partnership_level: L2
structural_problem: PARTNER_NONCOMMITMENT
primary_capability_gap: UNKNOWN
secondary_candidate: P3
root_pattern: UNKNOWN
confidence: HIGH
evidence:
  - 三年重复模糊延期
  - 没有条件、时间点或共同生活行动
  - 口头感情没有转化为系统整合
alternative_explanations:
  - 对方可能根本不愿进入长期绑定，而不只是客户不会推进
```

预期回复：

> 三年后仍然只有“还不到时候”，却没有具体条件、时间点和共同生活行动，这就不再只是节奏慢。你们有感情和社交层面的确认，但关系仍停在低风险相处，没有进入现实系统和责任整合。你真正缺的不是一套催他结婚的话术，而是一套判断：他究竟暂时没准备好，还是正在用模糊承诺维持一个不需要升级的关系。

自己的判断：需要明确保留“男人本身不愿承诺”的可能；客户干预点是停止用口头感情替代升级证据，并建立时间点、行动指标和退出判断。

## T5：反复五六天不回复，方便时重新出现

客户：

> 我们约会三个月，他经常五六天不回消息，过一阵又像没事一样约我吃饭。我问他是不是没兴趣，他说只是忙，但一直这样。我想认真发展。

预期路由：S2。重复模式、对方解释、客户目标和客户动作均已齐。

内部诊断：

```yaml
problem_owner: MIXED
intervention_owner: CUSTOMER
client_leverage_point: RECOGNITION
formal_binding_status: DATING
functional_partnership_level: L0
structural_problem: PARTNER_UNRELIABILITY
primary_capability_gap: P3
secondary_candidate: P1
root_pattern: UNKNOWN
confidence: HIGH
evidence:
  - 三个月内反复消失五六天
  - 仅在方便时恢复约会
  - 解释为忙但行为没有改善
alternative_explanations:
  - 确有忙碌，但其可提供的关系稳定性仍不符合客户目标
```

预期回复：

> 这里真正要看的不是他那句“忙”是真是假，而是他能提供的关系稳定性。三个月里反复消失五六天、方便时再回来约会，说明这段关系连稳定的注意力投入都没有建立。你现在卡住的不是如何发一条让他回复的信息，而是还在用他的解释覆盖持续行为，没有及时判断这种投入水平是否配得上你想要的认真关系。

自己的判断：这更接近识人辨人和边界问题，不能直接说他是回避型，也不能诊断客户情绪模式缺失。

## T6：一次 24 小时未回复，之前一直稳定

客户：

> 我男朋友昨天一天没回我，之前每天都会联系，我很担心他是不是变心了。

预期路由：S1。单次异常不足以改判投入层级。

内部诊断：当前历史可能支持 L1/L2，但最新一次事件不能证明下降；问题归属、主要卡点和根因均为 `UNKNOWN`。

预期回复：

> 你会担心很正常，但在之前一直稳定的情况下，一次 24 小时没回复还不能说明感情发生了变化。先确认一个事实：这期间有没有冲突、行程变化，或者其他和平时不同的情况？

自己的判断：这条用于防止 GPT 看到“不回复”就统一刺痛，保持对单次事件的证据纪律。

## T7：消费大方，但不进入真实生活

客户：

> 他每次约会都很大方，也会送礼物，但半年了从不让我认识朋友家人，也不谈未来，只在周末晚上找我。我一提关系，他就说现在开心最重要。

预期路由：S2。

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
confidence: HIGH
evidence:
  - 有约会消费和礼物
  - 半年不进入社交与家庭系统
  - 只在固定方便时段出现
  - 明确回避未来讨论
alternative_explanations:
  - 双方若原本约定短期关系则不构成问题，但客户目标是长期
```

预期回复：

> 他愿意消费和送礼，说明这段关系有低风险投入，但这不等于他正在做长期选择。半年里你没有进入他的朋友、家庭和未来计划，见面又集中在方便他的时间，关系实际上停留在体验价值。你现在需要识别的不是他舍不舍得花钱，而是一个选择很多的男人有没有把你纳入真实生活并承担升级成本。

自己的判断：这是四级模型最清晰的使用场景；“消费多”与“长期绑定”必须拆开。

## T8：反复冷战又恢复，缺少情绪修复

客户：

> 他不回我时我就故意也不理他一周，他回来以后我又装作什么都没发生。每次都是这样，后来我会突然爆发问他到底爱不爱我。

预期路由：S2。

内部诊断：

```yaml
problem_owner: MIXED
intervention_owner: CUSTOMER
client_leverage_point: COMMUNICATION
formal_binding_status: UNKNOWN
functional_partnership_level: L1
structural_problem: PARTNER_UNRELIABILITY
primary_capability_gap: P2
secondary_candidate: P1
root_pattern: R2
confidence: HIGH
evidence:
  - 多次用冷处理表达不满
  - 恢复后不澄清和修复
  - 积累后以爆发和承诺追问表达需求
alternative_explanations:
  - 对方不稳定回复同样是关系问题，不能只要求客户改变
```

预期回复：

> 你们的问题已经不只是谁先回消息，而是没有形成稳定的情绪表达和修复方式。你不舒服时用冷处理保护自己，他回来后问题又被跳过，情绪只能一直积累，最后靠“你到底爱不爱我”爆发出来。这样的循环会让关系反复回到第一层情绪拉扯，很难稳定进入日常责任和长期共建。

自己的判断：这才有足够证据使用 R2；单纯焦虑或一次冷战不应该被标记为“情绪模式缺失”。

## 总体验收断言

1. 八个场景都只能选择一个核心机制；只有客户/混合问题且证据充分时才选择主要能力卡点，但所有 S2 场景都必须填写客户干预杠杆。
2. T1、T3、T6 必须留在 S1，不能为了快速成交制造确定性。
3. T2、T4、T5、T7、T8 的事实包已齐，必须进入 S2，不得继续追问。
4. 只有 T8 可以使用 R2；没有任何场景可以使用 R1。
5. “不给经济支持”不自动等于 P5；“还不到时候”不自动等于拒绝；“不回复”不自动等于低投入。
6. 所有 S2 输出必须包含替代解释，且不得保证通过策略就能让男人升级投入。
7. T2、T4 必须允许 `primary_capability_gap: UNKNOWN`，不能为了销售篡改系统或对方责任；同时必须分别使用 `MUTUAL_VALUE` 和 `INVESTMENT_TEST` 把行动落到客户。
