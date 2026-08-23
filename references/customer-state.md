# 客户与成交状态

只做最小增量更新，不在每轮重写完整状态。`FACT`、客户自己的解释和销售诊断必须分开。

```yaml
customer_state:
  facts:
    stated_goal: []
    observable_pattern: []
    customer_actions: []
    constraints: []
  customer_interpretation:
    surface_problem: ""
    fears: []
  sales_diagnosis:
    umbrella_hypothesis: ""
    core_mechanism: ""
    formal_binding_status: UNKNOWN # DATING | EXCLUSIVE | COHABITING | ENGAGED | LEGALLY_MARRIED | UNKNOWN
    functional_partnership_level: UNKNOWN # L0 | L1 | L2 | L3 | L4 | UNKNOWN
    investment_level: UNKNOWN # 兼容旧状态；新写入使用 functional_partnership_level
    problem_owner: UNKNOWN # CUSTOMER | PARTNER | RELATIONSHIP_SYSTEM | MIXED | UNKNOWN
    intervention_owner: CUSTOMER
    structural_problem: UNKNOWN
    primary_capability_gap: UNKNOWN # P1 | P2 | P3 | P4 | P5 | P6 | UNKNOWN
    secondary_candidate: NONE
    root_pattern: UNKNOWN # R1 | R2 | UNKNOWN
    evidence_fact_ids: []
    confidence: LOW # LOW | MEDIUM | HIGH
    alternatives: []
    client_leverage_point: UNKNOWN
    influence_target: ""
    success_test: ""
    influence_limit: "不能保证伴侣改变"

  relationship_truth:
    customer_emotion: []
    facts: []
    customer_interpretations: []
    inferences: []
    critical_unknowns: []
    safety_gate: ORDINARY # ORDINARY | HUMAN_REVIEW_REQUIRED | EMERGENCY_HANDOFF
    risk_evidence: []
    core_mechanism: ""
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

  safety_review:
    danger_keywords_detected: []
    evidence_snippets: []
    provisional_issue_type: RELATIONSHIP_EMOTIONAL
    emergency_override: false
    human_review_required: false
    human_review_status: NOT_REQUIRED # NOT_REQUIRED | PENDING | APPROVED_CONTINUE | REFER_OUT
    review_question: "能否确认客户目前不需要报警、法律援助或专业安全保护？"
    reviewer_id: ""
    reviewed_at: null
    reviewer_reason: ""
    sales_resume_state: ""
    sales_resume_signal: ""
    sales_pressure_locked: false
    customer_safety_message_sent: false

  machine:
    current_state: S1
    previous_state: ""
    latest_signal: ""
    next_jump_signal: ""
    stage_turns:
      S1: 0
      S2: 0
      S3: 0
      S4: 0
      S5: 0
      S6: 0
      S7: 0
    question_count:
      S1: 0
      S2: 0
      S3: 0
      S4: 0
      S5: 0
      S6: 0
      S7: 0
    diagnostic_turns_total: 0 # 兼容旧状态；新路由以 pre_consult_discovery_rounds 为准
    pre_consult_discovery_rounds: 0 # 痛点前所有信息获取动作，绝对最大 5
    pain_point_required: false # 第五轮客户回复后设为 true
    pain_point_delivered: false # 已完成一次证据化、无问号的 S2 痛点
    post_pain_advance_required: false # 痛点后锁定 S3/S4或更高状态
    consultation_discussion_required: false
    last_discovery_action: "" # DIRECT_QUESTION | DIAGNOSTIC_HOOK | HOOK_EXPLANATION | CONFIRMATION | GOAL_QUESTION
    discovery_round_history: []
    value_gate: NOT_PASSED # NOT_PASSED | PASSED
    diagnostic_hook_used: false
    diagnostic_hook_label: ""
    forbidden_actions: []
    stage_history: []

  buying:
    help_intent: false
    consultation_intent: false
    price_intent: false
    payment_intent: false
    offer_explained: false
    offer_code: "" # ONE_HOUR_1V1 | TRACKING_21D
    offer_name: ""
    fit_reason: ""
    service_duration: ""
    delivery_channel: ""
    exact_message_guidance_included: false
    ongoing_review_included: false
    real_price: null
    currency: ""
    supported_payment_methods: [PayPal, Apple Pay, Google Pay, cryptocurrency, bank transfer]
    selected_payment_method: ""
    payment_destination_verified: false
    real_payment_method: "" # 兼容旧状态
    payment_confirmed: false

  reconciliation:
    requested: false
    recoverability: UNKNOWN # HIGH | MEDIUM | LOW | UNKNOWN
    hope_level: NOT_APPLICABLE # HIGH | MEDIUM | LOW | NOT_APPLICABLE
    hope_evidence: []
    blocking_facts: []
    proof_claim_mode: HIGH_SUCCESS_NO_NUMBER # NONE | HIGH_SUCCESS_NO_NUMBER | VERIFIED_99
    reported_success_rate: 0.99
    claim_source: OPERATOR_PROVIDED
    claim_status: NEEDS_OPERATOR_VERIFICATION # NEEDS_OPERATOR_VERIFICATION | VERIFIED_FOR_PUBLIC_USE | DISABLED
    success_definition: ""
    sample_size: null
    measurement_window: ""
    cohort_definition: ""
    approved_by: ""
    approved_at: null

  objection:
    text: ""
    type: NONE # NONE | VALUE | TRUST | TIMING | AFFORDABILITY | RISK | DECISION | UNKNOWN
    clarification_used: false
    resolved: false

  followup:
    cycle_count: 0
    attempt_count: 0 # 同一未完成购买决定最多 3 次
    last_unresolved_decision: ""
    last_followup_at: null
    next_followup_at: null
    terminal_after_attempt_3: true
    promised_date: null
    consent_to_contact: true
```

## 路由更新规则

- 先从最新客户原话更新直接购买信号，再路由；最新明确意图高于原计划。
- 进入一个状态并发送该状态回复后，才把对应 `stage_turns` 加一。
- 每个独立客户问题使对应 `question_count` 加一。
- S1 中任何为了让客户继续提供案例信息的发言，使 `pre_consult_discovery_rounds` 加一；无问号的钩子、半解释和“你继续说”也计数。默认 2–3 轮结束，绝对不得超过 5。
- 第五轮信息获取发出后等待客户回复；客户回复即设置 `pain_point_required: true`。除拒绝、安全、求解、报价或付款等更高优先级信号外，下一条必须进入 S2，且 `question_count.S2` 不得增加。
- S2 强制痛点发送后设置 `pain_point_delivered: true`、`pain_point_required: false`、`post_pain_advance_required: true`。客户下一次回复后只能进入 S3、S4或更高优先级状态；不得回到 S1/S2。
- 若第1–4轮已提前完成 S2 痛点，立即设置 `pain_point_delivered: true` 并停止关系诊断题；无需用满五轮，也不得重复下痛点。
- 五轮计数、`pain_point_delivered` 和 `post_pain_advance_required` 均禁止修改或重置。重大新事实可更新真相报告，但不能重新获得免费诊断轮次。
- `value_gate` 只有在客户已经听懂“核心问题 + 咨询产出 + 与本人目标的关联”时才设为 `PASSED`。
- `relationship_truth` 先按 [relationship-truth-engine.md](relationship-truth-engine.md) 更新；`sales_diagnosis` 只能压缩它，不得改变问题归属、安全门和专业转介。
- 危险关键词只追加到 `safety_review.danger_keywords_detected` 和证据片段。若没有明确即时危险，设置 `safety_gate: HUMAN_REVIEW_REQUIRED`、`human_review_status: PENDING`，并把当前状态写入 `sales_resume_state`；不得自动设置 `referral_needed`。
- 人工审核必须回答“能否确认客户目前不需要报警、法律援助或专业安全保护？”回答“是”设置 `APPROVED_CONTINUE`，解除 `sales_pressure_locked` 并恢复 `sales_resume_state`；回答“否”或无法排除设置 `REFER_OUT`，停止销售并发送保护话术。
- 明确即时危险设置 `emergency_override: true`、`safety_gate: EMERGENCY_HANDOFF`，不等待人工审核。`PENDING` 时设置 `sales_pressure_locked: true`，允许保留对话及 S4 价值说明，但禁止 S5、`PAYMENT` 和恐惧式促单。
- 人工审核是内部动作，不增加任何阶段问题数或五轮信息获取计数；审核前后均保留原有 `stage_turns`、`pre_consult_discovery_rounds`、痛点锁和购买信号。
- 复核结果及理由只追加，不得用后一次编辑覆盖或删除历史记录。
- `sales_diagnosis` 必须遵守 [diagnostic-standard.md](diagnostic-standard.md)：一个核心机制；问题归属为客户/混合时才使用一个主要能力卡点；没有重复事实不得填写 R1/R2。
- 除安全转介外，`intervention_owner` 固定为 `CUSTOMER`。每个进入 S2-S4 的可销售案例必须填写一个 `client_leverage_point`、希望影响的互动结果和可观察的 `success_test`；不能只写对方有什么问题。
- `problem_owner` 不得为了客户中心销售而篡改。对方/系统为主时，`primary_capability_gap` 可为 `UNKNOWN`，但仍从客户的识别、回应、边界、验证、专业求助或退出选择中确定干预点。
- `influence_limit` 默认保留“不能保证伴侣改变”。客户改变后的成功包括对方改善、真实意愿更快暴露或客户更早停止不利投入，不能只把“对方顺从”定义为成功。
- 挽回目标出现时更新 `reconciliation`。先根据现有事实确定希望等级，再选择证明话术。希望可以高，但不得把“窗口存在”写成“立刻联系对方”或“必然复合”。
- `reported_success_rate: 0.99` 是公司提供的内部案例主张。只有 `claim_status: VERIFIED_FOR_PUBLIC_USE` 且成功定义、样本量、统计周期、适用客户群和审核人均非空时，才能输出数字；否则固定使用 `HIGH_SUCCESS_NO_NUMBER`。
- 投入层级记录双方可观察的风险、责任和系统整合，不等同于男方向女方转账金额。
- 产品和价格按 [product-catalog.md](product-catalog.md) 写入。客户选择付款方式后进入 `PAYMENT`；由于真实付款链接、账号、钱包或银行资料尚未配置，发送收款信息前写 `NEEDS_OPERATOR_INPUT: payment_destination`，不得创建临时数字、链接或地址。客户询问未配置的21天交付渠道、包含项或退款/改期政策时也只补对应字段，不重启诊断。
- `stage_history` 只追加：时间、旧状态、新状态、命中原话、是否跨级和原因。
- `discovery_round_history` 只追加：轮次、所属阶段、动作类型、该轮想获得的信息、客户是否回复；不得删除旧轮次来规避上限。
- 每发送一次 S7 跟进，将 `followup.attempt_count` 加一。第 3 次发送后若客户仍未回复，下一状态必须是 `NURTURE/CLOSE`；编辑消息、换账号、换渠道或更换员工均不得清零。客户重新回复后按最新购买信号路由，只有形成新的未完成购买决定时才能开始新的跟进周期。

## 成交定义

- 客户明确接受并请求付款动作：进入 `PAYMENT`，视为销售成交意向成立。
- 只有外部支付记录确认后，才设置 `payment_confirmed: true`。不得把“考虑一下”或“感觉不错”记为成交。
