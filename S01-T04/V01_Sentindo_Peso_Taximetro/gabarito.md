# Gabarito — Sentindo o Peso do Taxímetro

> Os valores de referência são aproximados e podem variar conforme a calculadora e região. O objetivo não é acertar o valor exato — é desenvolver intuição de custo.

---

## Valores de referência (maio/2026 — verifique a calculadora atual)

| Provedor | VM (4 vCPU, 8 GB, 24/7) | Object Storage (500 GB) | Total estimado |
|---|---|---|---|
| MagaluCloud | ~R$ 350–500/mês | ~R$ 50–80/mês | ~R$ 400–580/mês |
| AWS (us-east-1) | ~USD 70–90/mês (m5.xlarge) | ~USD 11–15/mês | ~USD 81–105/mês |

> **Importante:** Estes valores são estimativas para orientação. Sempre confira na calculadora oficial no momento da simulação — preços mudam.

---

## Estrutura esperada do arquivo

```markdown
# Estimativa FinOps — Calculadora Cloud

## Cenário simulado
- VM: 4 vCPUs, 8 GB RAM, 24/7, 30 dias
- Object Storage: 500 GB

## Resultado
- **Nuvem utilizada:** MagaluCloud
- **Custo estimado:** R$ 487,00 / mês
- **Link da simulação:** https://magalu.cloud/calculadora#resultado-xyz

## O que me surpreendeu
Não esperava que a VM rodando 24/7 custasse 10x mais do que o storage.
Me fez pensar que desligar fora do horário de trabalho cortaria muito o custo.
```

---

## Insights esperados no campo "O que me surpreendeu"

Não existe resposta certa — mas exemplos de respostas que mostram reflexão:
- "A VM custa muito mais do que o storage — faz sentido automatizar o desligamento à noite"
- "Em um mês, o custo já paga um servidor dedicado se a empresa usasse CapEx"
- "Se a equipe de dev tiver 3 ambientes assim, o custo triplicaria sem ninguém perceber"

---

## Conexão com o próximo conceito

Este exercício prepara para V03 (Armadilha do Desperdício) — onde você vai entender como uma VM rodando 24/7 sem necessidade é exatamente o tipo de desperdício que o FinOps existe para eliminar.
