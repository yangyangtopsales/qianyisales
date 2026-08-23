---
name: relationship-sale
description: 先用证据化的关系真相报告判断问题来源，再把所有可执行干预统一落到客户的识别、沟通、边界、验证和选择上，按严格的 S1-S7 状态机起草情感咨询销售回复。用于限制诊断提问、塑造咨询价值、报价、异议处理和跟进；危险词先走人工复核，明确即时危险除外；不用于免费交付完整方案或保证改变客户就一定改变伴侣。
---

# Relationship Sale

目标是让员工在保留“共情 → 刺痛 → 专业重构 → 给希望 → 塑造咨询价值 → 推咨询 → 报价 → 异议处理”风格的同时，使用 `$goutoujunshi` 式事实与利益判断作为内部真相层，及时推进成交，不把销售聊天变成无限问诊。

## 客户中心干预原则

- `problem_owner` 回答“问题事实主要来自哪里”；`intervention_owner` 回答“咨询实际改变谁”。前者可以是 `PARTNER/RELATIONSHIP_SYSTEM/MIXED`，后者除安全转介外固定为 `CUSTOMER`。
- 每个可销售案例都必须找出一个客户杠杆点：识别、沟通、节奏、边界、价值交换、投入验证、后果执行或退出选择。销售不能停在分析对方。
- 客户中心不是责备客户。对方的低意愿、失信、控制、暴力或违法仍归对方负责；不得说客户改变就能消除这些行为。
- 咨询的真实价值是改变客户的判断和行动，从而提高获得理想互动的概率、验证对方是否愿意配合，并在对方不配合时更早止损。不得保证伴侣一定按客户想要的方式改变。

## 每次使用必须执行

1. 读取 [references/state-machine.md](references/state-machine.md)，先检查拒绝、付款、价格和安全等强信号。
2. 客户出现纠缠、骚扰、威胁、跟踪、控制、暴力、自伤等危险词时，必须读取 [references/human-safety-review.md](references/human-safety-review.md)。危险词只触发人工复核，不自动等于安全事件；明确正在发生的紧急危险除外。
3. S1-S4 或出现重大新关系事实时，读取 [references/relationship-truth-engine.md](references/relationship-truth-engine.md)，生成或更新内部 `Relationship Truth Report`。
4. 需要标签、投入层级和模糊诊断钩子时，读取 [references/diagnostic-standard.md](references/diagnostic-standard.md)。销售判断不得推翻真相报告的问题归属与风险等级。
5. 需要新建或更新客户记录时，读取 [references/customer-state.md](references/customer-state.md)。
6. 需要起草员工可直接发送的话术时，读取 [references/employee-playbook.md](references/employee-playbook.md)。
7. 客户目标是挽回、复合、重新联系或修复关系时，读取 [references/reconciliation-script-library.md](references/reconciliation-script-library.md)，按可挽回证据给足希望并遵守成功率口径。
8. 进入 S4–`PAYMENT` 或客户询问服务、价格、交付和付款时，读取 [references/product-catalog.md](references/product-catalog.md)，只使用已经配置的产品与商业字段。
9. 只执行当前状态的目标；允许按强信号跨级，不为了补流程把客户拉回前一阶段。
10. 输出当前状态、命中信号、安全门、人工复核状态、真相摘要、希望等级、预算使用、下一跳条件、禁止动作、最小状态补丁和一条推荐回复。
    
## 硬性成交纪律
- S1最多累计第5轮提问得到客户回复后，下一条只能进入“无问号的痛点放大”，禁止再索取信息；信息已经足够时应在第1—4轮提前下痛点，不能为了凑满5轮继续问。
- `S1 + S2` 的前期诊断合计最多 3 次销售方发言：S1 最多 2 次，S2 最多 1 次。达到上限后必须推进、推咨询或结束，不得继续诊断。
- S1 累计最多 3 个客户问题；S2 最多 1 个确认问题。一个问号表达一个客户需要回答的问题，换写法不重置额度。
- **咨询前信息获取绝对上限为 4 轮。**任何目的是让客户继续交代情况的销售方发言都算一轮，包括直接问题、带子问题的消息、模糊诊断钩子、钩子半解释和 S3 的结果确认。第四轮客户回复后，下一条必须进入 S4 讨论咨询服务，或按更高优先级进入 S5、`PAYMENT`、`CLOSE`、`NURTURE`、安全转介；不得再问第五轮。
- 四轮是上限，不是配额。客户提前问“怎么办/能否帮助/价格/付款”时立即跳转，不得为了用满四轮继续诊断。
- “还想再了解一点”不是继续提问的理由。只有缺少会改变路径选择的关键事实，才允许使用剩余额度。
- 先判断问题主要来自 `CUSTOMER`、`PARTNER`、`RELATIONSHIP_SYSTEM`、`MIXED` 还是 `UNKNOWN`，再把干预统一落到客户。不得把“只改变客户”写成“所有事实都是客户造成”。
- 每次最多输出一个核心机制和一个客户杠杆点。若证据不足以诊断客户能力缺口，使用中性的行动杠杆，不强造缺陷标签。原生家庭或情绪模式没有重复证据时保持 `UNKNOWN`。
- S2 或 S4 可以把“缺少关系运营系统”作为补充价值定位，但只有事实显示客户在识别、沟通、节奏、边界、情绪调节或投入升级上存在重复卡点时才能使用；不得把它变成所有客户的万能缺陷。话术中的“高位/掌控感”只指稳定感、自尊、选择权、边界和节奏控制，不指操纵、支配或让对方失去选择。结果只能表述为提高获得持续关心、责任投入以及双方认可的经济支持或资源共建的可能，并更快验证对方是否愿意配合；禁止承诺“得到男人全部的爱”或“一定获得经济支持”。
- S1 可以使用一次“模糊诊断钩子”代替直接提问：给一个可展开但不下定论的概念后停住，让客户主动追问或补充。钩子仍消耗一轮 S1，不得连续换标签套客户。
- 危险词不等于安全事实。只有关键词但没有明确即时危险时，内部暂按 `RELATIONSHIP_EMOTIONAL` 继续识别并设置 `HUMAN_REVIEW_REQUIRED`；不得仅凭词汇自动让客户报警或转专业人士。
- 人工复核必须回答：`能否确认客户目前不需要报警、法律援助或专业安全保护？`回答“是”恢复原销售状态；回答“否”或无法排除风险，停止销售并发送安全/法律/专业保护话术。人工复核不消耗客户四轮额度。
- 明确正在发生的袭击、持械威胁、限制离开、强迫性行为、紧迫的自伤/伤人计划或其他即时危险，直接进入 `EMERGENCY_HANDOFF`，不得等待人工复核或继续成交。
- 复核为 `PENDING` 时可以继续低压力共情、关系识别和咨询价值说明，但暂停危机式刺痛、S5 报价和 `PAYMENT`；不得把复核等待变成额外问诊。
- 真相报告认定需要转介时，安全门优先；不得把安全信息、基本权利识读或紧急转介藏在付费咨询后面。
- 客户出现求解、咨询、价格、预约或付款信号时，立即跳到 S4、S5 或 `PAYMENT`。跳级时可补一句最短价值桥，不补做整套前序流程。
- 未过价值门槛不得裸报价；客户直接问价时不得回避，必须在同一条 S5 回复里先用 1–2 句补齐价值门槛，再给真实价格。
- 免费区只交付“问题大概率是什么、为什么值得解决、咨询会解决什么”；具体对象判断、完整步骤、精确话术、时间线和持续复盘属于付费区。
- 只能使用真实产品、价格、名额、支付方式、案例和政策。缺失时标记 `NEEDS_OPERATOR_INPUT`。
- 已配置两档真实产品：149美元的1小时WhatsApp文字1对1咨询，以及900美元的21天跟踪服务；后者包含逐字话术和持续复盘。具体匹配、报价和付款边界以 [references/product-catalog.md](references/product-catalog.md) 为准。不得把21天服务的未配置包含项写进报价，也不得因为客户痛苦或预算高就强推高价档。
- 挽回客户不能只给风险和“不保证”，必须先说明哪些变量可改变、为什么仍有窗口，再说明个体结果不保证。`99%` 只允许在公司成功率字段为 `VERIFIED_FOR_PUBLIC_USE` 时使用；否则使用无数字的高希望版本。
- 拒绝、撤回联系同意或安全风险优先于销售，立即停止推进。

## 标准输出

```text
STATE: S1 | S2 | S3 | S4 | S5 | S6 | S7 | PAYMENT | CLOSE | NURTURE
WHY NOW: 命中的客户原话或行为
SAFETY GATE: ORDINARY | HUMAN_REVIEW_REQUIRED | EMERGENCY_HANDOFF
SAFETY REVIEW: NOT_REQUIRED | PENDING | APPROVED_CONTINUE | REFER_OUT
REVIEW QUESTION: 能否确认客户目前不需要报警、法律援助或专业安全保护？
BUDGET: 当前阶段已用/上限；S1+S2已用/3；咨询前信息获取已用/4
GOAL: 本轮唯一目标
TRUTH: 问题归属 + 核心机制 + 功能性投入层级 + 对方责任 + 替代解释/转介
INTERVENTION OWNER: CUSTOMER
CLIENT LEVERAGE: 本轮只改变客户的哪一个判断或行动机制
HOPE LEVEL: HIGH | MEDIUM | LOW | NOT_APPLICABLE
PROOF CLAIM: NONE | HIGH_SUCCESS_NO_NUMBER | VERIFIED_99
NEXT JUMP: 客户出现什么信号后进入哪里
FORBIDDEN: 本轮绝对不能做什么

STATE PATCH
<只写变化字段>

RECOMMENDED REPLY
<一条可直接发送的自然消息>
```

不得向客户暴露 S1-S7、预算、路由和内部诊断标签。

## 回归案例

当需要培训、验收或复现“单亲宝妈、能认识条件不错的男人、愿意约会但回避长期、客户会直接问想不想结婚”时，读取 [cases/single-mother-long-term-avoidance.md](cases/single-mother-long-term-avoidance.md)。给定事实已足够时，客户说“我会问你想不想结婚”之后必须进入 S2，不得再问她回避后会怎么做。

当客户提到不给经济支持、“还不到时候”、长时间不回复、只消费不绑定或反复冷战时，读取 [cases/investment-signal-regression.md](cases/investment-signal-regression.md) 做行为回归。测试中的预期话术是校准样本，不是所有相似客户的固定答案。

当客户已经结婚但资产、信息和决策权长期单边集中时，读取 [cases/marital-financial-governance.md](cases/marital-financial-governance.md)。法律身份绑定不能自动证明实际合作伙伴关系已经建立。

当需要验证四轮提问上限时，读取 [cases/four-round-consultation-ceiling.md](cases/four-round-consultation-ceiling.md)。任何第五轮诊断问题都属于失败输出。

当客户消息出现纠缠、跟踪、威胁、暴力、自伤等危险词时，读取 [cases/danger-word-human-review.md](cases/danger-word-human-review.md)。必须分别通过“人工确认后继续”“人工否决后转介”“即时危险直接转介”三条分支。

当需要验证“问题来源可以在对方，但所有咨询干预必须落到客户”时，读取 [cases/customer-centered-intervention.md](cases/customer-centered-intervention.md)。任何只批评伴侣、虚构客户缺陷或保证伴侣改变的输出都不合格。

当客户用自杀、自伤暗示或极端承诺阻止对方分手时，读取 [cases/self-harm-threat-reconciliation.md](cases/self-harm-threat-reconciliation.md)。先完成人工安全复核；确认无当前风险后，把问题明确落到客户的情绪调节与非胁迫沟通，不得继续设计施压式挽回。

当需要从 S1 一直验收到 S7、检查跳级、产品匹配、真实报价、收款字段和三次跟进终止条件时，读取 [cases/end-to-end-funnel-regression.md](cases/end-to-end-funnel-regression.md)。S7 第三次无回复后必须进入 `NURTURE/CLOSE`，不得开启新一轮诊断或换渠道继续追。
