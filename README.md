# marfin-pricing-stress-test

Stress test da estrutura de pricing em 6 lentes psicológicas e de mercado, com 3 moves concretos pra testar — não "subir tudo X%".

## O que essa Skill faz

- Recebe pricing table atual + funnel metrics (ARPU, conversion, LTV, CAC, churn)
- Avalia cada plano em 6 lentes (1-5 com justificativa): **anchor**, **decoy**, **frame**, **granularidade**, **willingness-to-pay**, **churn risk**
- Identifica as 2 dimensões mais fracas com custo de não atacar / custo de atacar
- Propõe 3 moves concretos pra TESTAR: cada um com hipótese mensurável, custo de eng, métrica + prazo, risco principal, plano de reverter
- Define re-evaluation trigger (decisão de pricing envelhece — sem trigger vira tatuagem)

Recusa "raise prices 20%" sem hipótese específica. Recusa output absoluto ("o preço certo é X") — pricing é empírico, esta skill gera hipóteses pra testar.

## Demo

Pergunta no Claude: *"stress test do meu pricing"* + tabela + funnel metrics.

Resposta: 6-lens scoring + 2 fraquezas + 3 moves a testar. [Veja exemplo](examples/example-output-pt.md)

## Como instalar

### One-liner (recomendado)

```bash
curl -sSL https://raw.githubusercontent.com/marfin-lab/skills/main/install.sh | sh -s pricing-stress-test
```

### Manual

```bash
git clone https://github.com/marfin-lab/skills-marfin-pricing-stress-test.git ~/.claude/skills/marfin-pricing-stress-test
```

## Pré-requisitos

- Nenhum obrigatório.
- **Fortemente recomendado:** Stripe MCP — puxa funnel real (trial→paid, ARPU por plano, churn, MRR distribution) direto do Stripe. Sem isso, output é "directional only" qualitativo.
- **Recomendado:** Filesystem MCP — lê experimentos anteriores em `~/pricing-experiments/` e flagra moves já testados (com motivo do fail).

## Quando usar

- Antes de lançar pricing público
- Quando conversion landing → trial caiu
- Quando ARR está flat com mais users
- Trimestralmente como sentinela (decisão de pricing envelhece)

## Quando NÃO usar

- Slides de fundraising sobre pricing (precisa narrative, não tactical)
- Decisão "free vs paid" fundamental (pre-pricing, problema diferente)
- One-time-product pricing (skill é otimizada pra recurring; flag e adapta)
- "Best practices" sem tabela concreta (vira artigo)
- Substituir experimento real (esta skill GERA hipóteses pra testar)

## As 6 lentes

| Lente              | O que avalia |
|--------------------|---|
| **Anchor**         | O plano mais caro define o range visível? |
| **Decoy**          | Existe plano que faz outro parecer melhor? |
| **Frame**          | Per-user/seat/usage/flat — qual bate com mental model do comprador? |
| **Granularidade**  | 3 planos é o ponto certo (não 7) |
| **Willingness-to-pay** | Preço bate com valor percebido? (ARPU vs CAC, churn) |
| **Churn risk**     | Estrutura incentiva ou pune retenção? (trial, anchoring, paywall) |

## Princípios

- Score 1-5 com justificativa concreta (não "anchor é fraco")
- Hipótese testável ("se trial passar de 14d sem cartão pra 7d com cartão, conversion sobe de 8% pra 12-14%")
- Numbers, always numbers (ARPU R$ 87, target R$ 110 — não "ARPU baixo")
- Pricing é empírico — esta skill produz HIPÓTESES, não conclusões
- Re-eval trigger obrigatório

## Frases banidas

- "preço justo" / "preço competitivo" / "valor agregado"
- "best of breed" / "alavancar pricing"
- "monetizar melhor" / "subir um pouco" sem número
- "ajuste de preço" como eufemismo
- "value-based" como buzzword

## Roadmap

- [x] V1: 6-lens scoring + 2 fraquezas + 3 moves + re-eval trigger
- [ ] V2: integração com `marfin-customer-interview-5why` — pra fraqueza de willingness-to-pay, sugere entrevista com 5 churners
- [ ] V3: snapshot trimestral automático com delta de funnel metrics (alerta se algum lens move > 1 ponto)

## Licença

MIT.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-nps-clusters](https://github.com/marfin-lab/skills-marfin-nps-clusters) | Cluster de NPS em 3-5 temas acionáveis |
| [marfin-customer-interview-5why](https://github.com/marfin-lab/skills-marfin-customer-interview-5why) | Roteiro 5-Why pra customer discovery |
| [marfin-runway-projection](https://github.com/marfin-lab/skills-marfin-runway-projection) | Runway em 3 cenários |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.
