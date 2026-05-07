# Input fictício — Pricing stress test (SaaS B2B)

> Cenário fictício usado pra calibrar o output da skill.

**Solicitação do usuário**

> "Tô olhando meu pricing e me preocupa: ARR está flat 3 meses mesmo com signups subindo. Sinto que o preço está errado, mas não sei se é alto, baixo, ou estrutura. Stress test."

**Pricing atual**

| Plano       | Preço                | Inclui                                         |
|-------------|----------------------|------------------------------------------------|
| Free        | R$ 0                 | 1 usuário, 5 auditorias/mês, sem export PDF   |
| Pro         | R$ 49/usuário/mês    | até 5 usuários, 50 auditorias/mês, export PDF  |
| Team        | R$ 149/usuário/mês   | até 20 usuários, ilimitado, white-label, API   |
| Enterprise  | "fale conosco"       | sob medida                                     |

- **Trial:** 14 dias sem cartão pra Pro e Team
- **Discount anual:** 20% de desconto pagando ano à vista
- **Frame:** todos os planos cobrados por usuário/mês exceto Free

**Funnel metrics (últimos 90 dias)**

- **Conversion landing → trial:** 9%
- **Conversion trial → paid:** 8%
- **ARPU médio (paid):** R$ 87
- **LTV:** R$ 1.250
- **CAC:** R$ 380
- **Churn mensal:** 6,5%
- **Distribuição MRR:**
  - Free: 0% (claro)
  - Pro: 78% do MRR
  - Team: 21% do MRR
  - Enterprise: 1% do MRR (1 cliente)

**Contexto adicional**

- Mercado: SaaS B2B pra agências digitais 5-15 pessoas no Brasil
- Benchmark de nicho (3 concorrentes): R$ 79-129/usuário/mês no plano de entrada (você tá em R$ 49)
- NPS atual: 42 (caiu de 51 — performance mobile + onboarding)
- Cluster de passives mais forte: "não vejo motivo pra subir o plano" (16 respostas)

**Mês corrente:** 2026-05
**Owner:** Ivan
