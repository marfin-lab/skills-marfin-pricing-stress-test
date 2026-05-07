# Pricing Stress Test — Marfin Skills SaaS

**Owner:** Ivan
**Data:** 2026-05-07
**Modo:** **Grounded** (funnel metrics dos últimos 90 dias disponíveis)

---

## Pricing atual

| Plano       | Preço                | Inclui                                          |
|-------------|----------------------|-------------------------------------------------|
| Free        | R$ 0                 | 1 user, 5 auditorias/mês, sem PDF export       |
| Pro         | R$ 49/user/mês       | até 5 users, 50 auditorias/mês, PDF export      |
| Team        | R$ 149/user/mês      | até 20 users, ilimitado, white-label, API       |
| Enterprise  | call us              | sob medida                                       |

**Trial:** 14d sem cartão (Pro e Team)
**Discounts:** 20% off pagando anual

---

## Funnel metrics (últimos 90 dias)

- **Conversion landing → trial:** 9%
- **Conversion trial → paid:** 8%
- **ARPU médio (paid):** R$ 87
- **LTV:** R$ 1.250
- **CAC:** R$ 380
- **Churn mensal:** 6,5%
- **Distribuição MRR:** Free 0% · **Pro 78%** · Team 21% · Enterprise 1%

**Sinais óbvios já no funnel:**
- LTV/CAC = 3,3 (saudável, mas estrava porque churn 6,5%/mês limita LTV)
- Churn 6,5%/mês implica tenure médio ~15 meses (apertado pra SaaS de retenção)
- Pro absorve 78% do MRR — mas ele tem o menor preço (R$ 49)
- Enterprise é praticamente inexistente (1% MRR, 1 cliente)

---

## Avaliação nas 6 lentes (1-5)

| Lente              | Free | Pro | Team | Enterprise |
|--------------------|------|-----|------|------------|
| Anchor             | n/a  | 2   | 2    | 1 — "fale conosco" esconde a referência alta, anchor não funciona |
| Decoy              | 2 — não tem decoy desenhado entre Pro e Team | 2 | 2 | 1 — Enterprise sem preço NÃO faz Team parecer barato |
| Frame              | 4 — per user é claro pro mental model B2B | 4 | 4 | 3 — "call us" é frame ruim pra prospect que quer auto-serve |
| Granularidade      | 4 — 4 planos é OK | 4 | 4 | 3 — Enterprise como 4° plano sem ser auto-explicativo confunde |
| Willingness-to-pay | 5 (Free correto) | 2 — R$ 49 é 38% abaixo do benchmark do nicho (R$ 79-129); ARPU R$ 87 indica que clientes vêm pra cima do preço base, sinalizando subprice | 3 — R$ 149 dentro do range superior do mercado | 2 — sem preço, willingness não pode ser medido |
| Churn risk         | 5 (Free não conta) | 2 — trial 14d sem cartão é a pior combinação pra reduzir tire-kicker churn; pode estar contribuindo pros 6,5%/mês | 3 — mesmo trial, mas custo mais alto auto-filtra | 3 — sales-gated |

---

## 2 fraquezas principais

### Anchor + Decoy combinados — score médio 1,7 / 5
**Por que está fraca:** Enterprise como "call us" tira o teto visível do pricing. Sem teto visível, R$ 149 (Team) parece o "caro absoluto" e R$ 49 (Pro) parece "padrão razoável". Em ARPU baixo + cluster de passives "não vejo motivo pra subir", isso se manifesta como ARR flat: ninguém upgrade porque Pro parece "o teto não-doloroso".

**Custo de NÃO atacar:** ARPU continua estagnado em R$ 87, MRR cresce só por aquisição (que custa CAC R$ 380), churn mantém pressão.

**Custo de atacar:** mexer em pricing visível pode dar ruído de comunicação por 2-4 semanas. Risco baixo (não toca produto), mas exige cuidado com clientes existentes (grandfather no preço atual).

### Willingness-to-pay no Pro — score 2/5
**Por que está fraca:** R$ 49/user/mês está 38% abaixo do benchmark do nicho (R$ 79-129). ARPU médio em R$ 87 indica que clientes adicionam usuários ou upgrade pra Team — eles ESTÃO dispostos a pagar mais que R$ 49 base. O preço atual deixa dinheiro na mesa.

**Custo de NÃO atacar:** cada novo cliente entra abaixo do payback period ideal (LTV/CAC saudável mas churn 6,5% limita). Subir preço = sobe LTV proporcionalmente.

**Custo de atacar:** queda esperada de signups em 10-25% (sensibilidade de preço sempre existe). Trial→paid pode subir (filtro melhor) compensando volume.

---

## 3 moves a testar

### Move 1 — Publicar preço de Enterprise (R$ 999/mês ou R$ 1.499/mês)
**O que muda:** trocar "fale conosco" por preço fixo (sugestão: R$ 999 com X benefícios, ou R$ 1.499 com mais).
**Hipótese a testar:** publicar Enterprise em R$ 999 sobe Team→Enterprise upgrade de 0,5% pra 1,5% E faz Team parecer "deal" relativo, subindo Pro→Team de 8% pra 12-14%.
**Custo de implementar:** 4 horas (landing copy + webflow update).
**Métrica pra avaliar:** conversion Pro→Team em 30 dias + Team→Enterprise em 60 dias. Sucesso: +3pp em Pro→Team.
**Risco principal:** prospects que pretendiam negociar Enterprise por R$ 1.500+ vão tentar segurar no Team. Mitigação: publicar Enterprise com SLA/dedicated CSM que Team não tem.
**Como reverter:** trocar de volta pra "fale conosco" em 4 horas se conversion Pro→Team cair.

### Move 2 — Subir Pro de R$ 49 pra R$ 79/user/mês (grandfather clientes existentes)
**O que muda:** Pro novo: R$ 79/user/mês a partir de 2026-06-01. Clientes ativos antes dessa data mantêm R$ 49 por 12 meses (grandfather).
**Hipótese a testar:** se Pro sobe 60% (de R$ 49 pra R$ 79, ainda no benchmark inferior do nicho), trial→paid cai de 8% pra 6-7% mas ARPU sobe de R$ 87 pra R$ 110-120. Net positive em revenue novo.
**Custo de implementar:** 6 horas (Stripe setup + email pros existentes + landing update).
**Métrica pra avaliar:** revenue de novos clientes no Q após mudança. Sucesso: revenue novo ≥ revenue novo do Q anterior.
**Risco principal:** signup volume cai >25%. Mitigação: rodar A/B com 50/50 split por 4 semanas antes de cutover total.
**Como reverter:** voltar pra R$ 49 em qualquer momento; grandfather garante que ninguém perde nada.

### Move 3 — Trocar trial 14d sem cartão por 7d com cartão
**O que muda:** trial passa pra 7 dias requerendo cartão, com cobrança automática no dia 8 (cancelar a qualquer momento sem fee).
**Hipótese a testar:** trial→paid sobe de 8% pra 14-18% (filtro de tire-kicker), churn mensal cai de 6,5% pra 5% no primeiro mês de tenure (clientes mais qualificados).
**Custo de implementar:** 8 horas (Stripe checkout flow + email comms).
**Métrica pra avaliar:** trial→paid em 30 dias + churn de cohort dos primeiros 60 dias. Sucesso: +4pp em trial→paid.
**Risco principal:** signup→trial conversion cai 30-40% (atrito de cartão). Net pode ser zero ou negativo em volume bruto.
**Como reverter:** voltar pra 14d sem cartão em 4 horas; nenhum cliente é prejudicado.

---

## Re-avaliar pricing quando:

- ARPU passar de R$ 130 (sinal de upgrade orgânico — pode subir base price de novo)
- Churn cair pra <4%/mês (sinal de que pricing está OK pra retenção, foco vira aquisição)
- 3+ competidores diretos mudarem pricing no mesmo trimestre (pressão competitiva)

---

**Recomendação tactical:** rodar Move 1 (publicar Enterprise) e Move 3 (trial 7d com cartão) em paralelo nas próximas 2 semanas — são reversíveis em horas. Move 2 (subir Pro) só depois de medir o efeito dos dois primeiros — se eles sozinhos resolverem o ARR flat, Move 2 vira otimização e não emergência.

---

*Stress test gerado via Marfin Skills + Pricing Stress Test*
*marfin.co/skills/pricing-stress-test*
