---
name: marfin-pricing-stress-test
description: "Use this skill when the user has an existing or proposed pricing structure (1-5 plans with monthly prices, OR a single price, OR a pricing-as-you-go model) and wants a structured stress test through 6 lenses (anchor, decoy, frame, granularity, willingness-to-pay, churn risk) plus 3 concrete moves to test, NOT a generic 'increase prices' recommendation. Triggers include: 'avaliar meu pricing', 'pricing stress test', 'stress test do meu preço', 'meu preço faz sentido', 'meus planos', 'should I raise prices', 'pricing audit', 'pricing review'. The skill takes the pricing table + funnel metrics if available (LTV, CAC, ARPU, trial→paid conversion, churn) and produces: per-plan score (1-5) on each of the 6 lenses with WHY, identification of the 2 weakest dimensions, 3 concrete moves to test with hypothesis + estimated impact + risks, and a re-evaluation trigger. Do NOT use this skill for fundraising-deck pricing slides (different framing — narrative not tactical), choosing between 'free vs paid' fundamental positioning (different problem — pre-pricing), one-time-product pricing (skill optimized for SaaS/recurring; flag and adapt or refuse), or as a substitute for actual pricing experiments (this generates hypotheses to TEST, not conclusions)."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp: []
optional_mcps:
  - name: Stripe MCP
    why: "pulls real funnel metrics — trial→paid conversion, ARPU, churn, MRR per plan — so the stress test is grounded in actual numbers instead of estimates"
  - name: Filesystem
    why: "reads previous pricing experiments from ~/pricing-experiments/ to avoid re-suggesting moves already tested + flag what was tried and why it failed"
---

# Marfin Pricing Stress Test

## What this skill does

Takes a SaaS pricing structure plus available funnel metrics and produces a 6-lens stress test (anchor, decoy, frame, granularity, willingness-to-pay, churn risk) with per-plan scores, identification of the 2 weakest lenses, and 3 concrete moves to test with hypothesis + estimated impact + risks. Each move is testable in 2-4 weeks; the skill refuses to recommend "raise prices 20%" without specifying what to test alongside it.

The skill refuses to evaluate without seeing the actual prices. It refuses to give absolute "best price" recommendations — pricing is empirical, this skill produces hypotheses to TEST.

## When to use

Trigger on:
- "avaliar meu pricing" / "stress test do meu preço"
- "meu preço faz sentido?"
- "should I raise prices?"
- User pastes a pricing table and asks for analysis
- Conversion landing → trial caiu, ou ARR está flat com mais users

Do NOT trigger for:
- Fundraising deck pricing slides (precisa narrative, não tactical)
- "Free vs paid" fundamental positioning (problema diferente — pre-pricing)
- One-time-product pricing (skill é otimizada pra recurring; flag e adapta ou pula)
- Generic "pricing best practices" sem tabela concreta — sem dados, vira artigo
- Substituting for real pricing experiments (essa skill gera hipóteses pra testar)

## Required setup

None. Pure-LLM skill.

If Stripe MCP is enabled, the skill pulls actual funnel metrics directly — trial→paid conversion, ARPU per plan, churn per plan, MRR distribution. Output qualidade muda muito com dados reais.

If Filesystem MCP enabled and user has `~/pricing-experiments/`, the skill reads previous tests so it doesn't re-suggest a move already failed.

## Workflow

### Step 1: Capture the current pricing

Required inputs:

- **Plans** — nome, preço/mês, frame (per user, per seat, per usage, flat), what's included
- **Trial** — days, requires card?
- **Discounts** — annual? volume? enterprise call?

If the user has only 1 price, that's the dataset. If 7 plans, ask: "7 planos quase sempre indica problema de granularidade. Topa que eu já flag isso na avaliação?"

### Step 2: Capture funnel metrics (if available)

Optional but high-value:

- **Conversion landing → trial** (%)
- **Conversion trial → paid** (%)
- **ARPU médio** (R$)
- **LTV** (R$)
- **CAC** (R$)
- **Churn mensal** (%)
- **Distribuição de revenue por plano** (% MRR per plan)

Without these, output is qualitative + assumptions flagged. Sem nenhum, mark output as "directional only".

### Step 3: Score each plan in the 6 lenses (1-5)

For each plan, score:

#### Anchor (1-5)
The most expensive plan defines the perceived range. Score:
- 5: highest plan visível e ancora bem o meio (price perception OK)
- 3: enterprise é "call us" — ancora oculta, perde o efeito
- 1: nenhum plano alto, o "free" / "barato" parece único

#### Decoy (1-5)
Existe um plano que SÓ serve pra fazer outro parecer melhor?
- 5: existe decoy bem desenhado (ex: Pro $10 e Team $25 fazem Team parecer barato vs Enterprise $99)
- 3: 3 planos sem decoy óbvio
- 1: 2 planos sem decoy = sempre escolha bipolar (caro vs barato)

#### Frame (1-5)
Como o preço é apresentado?
- 5: framing por user/mês ou por uso bate com o mental model do comprador
- 3: framing flat-rate, mas valor não óbvio
- 1: framing complexo (ex: "$0.0001 por API call" sem cálculo claro)

#### Granularidade (1-5)
3 planos é geralmente o ponto certo. Score:
- 5: 3 planos com diferenciação clara
- 4: 2 planos bem diferenciados, ou 4 com critério claro
- 2: 5 planos (já vira complexidade de escolha)
- 1: 7+ planos (decision fatigue clara)

#### Willingness-to-pay (1-5)
O preço bate com o valor percebido?
- 5: ARPU > 2× CAC, churn < 5%/mês, NPS > 30 — mercado tá pagando confortável
- 3: dados ambíguos OU preço benchmark dentro de 20% do nicho
- 1: ARPU < CAC, OR churn > 10%/mês, OR preço > 50% acima/abaixo do nicho

#### Churn risk (1-5)
A estrutura de preço incentiva ou pune retenção?
- 5: anual com desconto significativo, trial com cartão, paywall claro
- 3: trial sem cartão, mensal padrão
- 1: trial muito longo (30+ dias), preço alto sem proof, gating fraco

### Step 4: Identify the 2 weakest dimensions

Pega as 2 dimensões com menor score médio across plans. Pra cada uma:

- **Por que está fraca** (1-2 frases concretas, citando o número)
- **Custo de não atacar** (1 frase — o que continua acontecendo)
- **Custo de atacar** (1 frase — risco da mudança)

Não rank em ordem de severidade — apresenta as 2 e explica os trade-offs.

### Step 5: Propose 3 concrete moves to test

Cada move tem que ter:

- **O que muda** (concretamente)
- **Hipótese a testar** (formato: "se X, então Y +/-Z%")
- **Custo de implementar** (horas / dias)
- **Métrica pra avaliar** (qual número, em quanto tempo)
- **Risco principal** (o que pode dar errado)
- **Como reverter** (se for ruim)

Exemplos de moves típicos:

1. **Adicionar plano intermediário** — pra criar decoy ou pegar segmento underserved
2. **Mudar trial duration / require card** — pra reduzir tire-kicker churn
3. **Mover o frame** (per-seat → per-usage) — pra alinhar com mental model
4. **Subir preço do plano-âncora** — pra ancorar maior, fazendo meio parecer melhor
5. **Adicionar/remover annual discount** — pra forçar commitment

NUNCA recomenda "subir tudo X%" sem hipótese específica.

### Step 6: Define re-evaluation trigger

```
Re-avaliar pricing quando:
- <métrica 1> dispara (ex: ARPU sobe 15% sem queda em conversion)
- <métrica 2> (ex: churn cai pra < 3%/mês — sinal de que tá barato)
- <evento> (ex: 3+ competitors mudam pricing no mesmo trimestre)
```

## Output rules (Marfin voice)

- **Português brasileiro por padrão.** Inglês se o usuário escrever em inglês.
- No emojis. No hashtags. No em-dash (— ou –). Use dois pontos ou parênteses.
- **Banned phrases** (instant rewrite if found): "preço justo", "preço competitivo", "valor agregado", "best of breed", "alavancar pricing", "monetizar melhor", "subir um pouco" sem número, "ajuste de preço" como eufemismo, "value-based" como buzzword.
- **Score 1-5 com justificativa.** "Anchor 2/5 porque o plano enterprise é call-us, escondendo a referência alta" — não "anchor é fraco".
- **Hipótese testável.** "Se trial passar de 14d sem cartão pra 7d com cartão, conversion trial→paid sobe de 8% pra 12-14%" — não "vai melhorar".
- **Numbers, always numbers.** "ARPU R$ 87/mês, target R$ 110/mês" — não "ARPU baixo".
- **Re-eval trigger obrigatório.** Pricing envelhece — sem trigger, vira "tatuagem".

## Error handling

| Situation | Action |
|---|---|
| User só dá pricing table, zero funnel metric | Run qualitative-only, MARK as directional: "Sem funnel data, output é direcional. Output qualidade real precisa de ARPU, conversion, churn." |
| User passes one-time-product pricing | Confirm: "Stress test foi desenhado pra recurring (SaaS). Pra one-time, anchor/decoy/frame ainda valem; granularidade/churn não. Faço versão adaptada (3 lentes) ou pula?" |
| Estrutura tem 7+ planos | Flag explicitly: "7 planos = decision fatigue. Granularidade já é 1/5 sem precisar avaliar mais. Topa começar simplificando antes de stress test detalhado?" |
| User pede pra "só me dizer qual o preço certo" | Refuse: "Pricing certo é empírico, não previsto. Esse skill gera 3 hipóteses pra testar. Você roda 2-4 semanas e me volta com o que aprendeu." |
| Funnel metrics dão claramente "preço alto demais" (churn > 15%) | Flag prioritário: "Churn alto demais não é problema de pricing isolado — é fit problem. Antes de mexer preço, faz `marfin-customer-interview-5why` com 10 churners." |
| User wants to ignore willingness-to-pay porque "valor é subjetivo" | Push back: "Valor é subjetivo, willingness é mensurável (ARPU vs CAC, churn). Sem isso, stress test vira teatro. Tem ESSES números?" |

## Examples

See `examples/` folder:
- `example-input-pt.md` — pricing fictício de SaaS B2B (Free / Pro R$ 49 / Team R$ 149 / Enterprise call) com funnel metrics
- `example-output-pt.md` — stress test completo: scores nas 6 lentes, 2 fraquezas identificadas, 3 moves a testar com hipótese e risco, re-eval trigger

## Files in this skill

```
marfin-pricing-stress-test/
├── SKILL.md
├── README.md
├── templates/
│   └── stress-test.md
└── examples/
    ├── example-input-pt.md
    └── example-output-pt.md
```
