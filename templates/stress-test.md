# Pricing Stress Test — {{product_name}}

**Owner:** {{owner}}
**Data:** {{snapshot_date}}
**Modo:** {{mode_directional_or_grounded}}

---

## Pricing atual

{{current_pricing_table}}

**Trial:** {{trial_terms}}
**Discounts:** {{discounts}}

---

## Funnel metrics (se disponíveis)

- **Conversion landing → trial:** {{conv_landing_trial}}
- **Conversion trial → paid:** {{conv_trial_paid}}
- **ARPU:** {{arpu}}
- **LTV:** {{ltv}}
- **CAC:** {{cac}}
- **Churn mensal:** {{churn_monthly}}
- **Distribuição MRR por plano:** {{mrr_distribution}}

{{metrics_assumed_flag}}

---

## Avaliação nas 6 lentes (1-5)

| Lente              | {{plan_1_name}} | {{plan_2_name}} | {{plan_3_name}} | {{plan_4_name}} |
|--------------------|------------------|------------------|------------------|------------------|
| Anchor             | {{anchor_p1}} — {{anchor_p1_reason}} | {{anchor_p2}} | {{anchor_p3}} | {{anchor_p4}} |
| Decoy              | {{decoy_p1}} | {{decoy_p2}} | {{decoy_p3}} | {{decoy_p4}} |
| Frame              | {{frame_p1}} | {{frame_p2}} | {{frame_p3}} | {{frame_p4}} |
| Granularidade      | {{gran_p1}} | {{gran_p2}} | {{gran_p3}} | {{gran_p4}} |
| Willingness-to-pay | {{wtp_p1}} | {{wtp_p2}} | {{wtp_p3}} | {{wtp_p4}} |
| Churn risk         | {{churn_p1}} | {{churn_p2}} | {{churn_p3}} | {{churn_p4}} |

---

## 2 fraquezas principais

### {{weakness_1_lens}} — score médio {{weakness_1_score}}
**Por que está fraca:** {{weakness_1_reason}}
**Custo de NÃO atacar:** {{weakness_1_cost_inaction}}
**Custo de atacar:** {{weakness_1_cost_action}}

### {{weakness_2_lens}} — score médio {{weakness_2_score}}
**Por que está fraca:** {{weakness_2_reason}}
**Custo de NÃO atacar:** {{weakness_2_cost_inaction}}
**Custo de atacar:** {{weakness_2_cost_action}}

---

## 3 moves a testar

### Move 1 — {{move_1_title}}
**O que muda:** {{move_1_change}}
**Hipótese a testar:** {{move_1_hypothesis}}
**Custo de implementar:** {{move_1_implementation_cost}}
**Métrica pra avaliar:** {{move_1_metric}}
**Risco principal:** {{move_1_risk}}
**Como reverter:** {{move_1_rollback}}

### Move 2 — {{move_2_title}}
**O que muda:** {{move_2_change}}
**Hipótese:** {{move_2_hypothesis}}
**Custo:** {{move_2_implementation_cost}}
**Métrica:** {{move_2_metric}}
**Risco:** {{move_2_risk}}
**Reverter:** {{move_2_rollback}}

### Move 3 — {{move_3_title}}
**O que muda:** {{move_3_change}}
**Hipótese:** {{move_3_hypothesis}}
**Custo:** {{move_3_implementation_cost}}
**Métrica:** {{move_3_metric}}
**Risco:** {{move_3_risk}}
**Reverter:** {{move_3_rollback}}

---

## Re-avaliar pricing quando:

- {{reeval_trigger_1}}
- {{reeval_trigger_2}}
- {{reeval_trigger_3}}

---

*Stress test gerado via Marfin Skills + Pricing Stress Test*
*marfin.co/skills/pricing-stress-test*
