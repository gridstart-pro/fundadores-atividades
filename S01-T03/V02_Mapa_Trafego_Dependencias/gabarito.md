# Gabarito — Mapa de Tráfego e Dependências

> Esta atividade é visual — não existe resposta única. O gabarito descreve o que um mapa aprovado deve conter e traz um exemplo textual comentado.

---

## Exemplo de mapa aprovado (descrição textual)

**Aplicação:** E-commerce de roupas

**Perfil de tráfego:**  
Sazonal — pico às 12h (horário de almoço) e às 19h (pós-trabalho). Pico maior em Black Friday. Fora disso, tráfego linear baixo.

**Dependências identificadas:**

| Dependência | Impacto se cair por 60s |
|---|---|
| PostgreSQL (banco de pedidos) | 100% dos novos pedidos falham — checkout quebrado |
| API Stripe (pagamentos) | Impossível finalizar compra — receita zero |
| CDN (imagens de produtos) | Página carrega sem imagens — conversão cai, mas funciona |
| SendGrid (e-mail transacional) | Confirmação de pedido não chega — usuário não sabe se comprou |
| API Correios (frete) | Não calcula frete — usuário abandona o carrinho |

**Dependência crítica circulada:** PostgreSQL + API Stripe  
**Justificativa:** Sem banco, pedidos não são gravados. Sem pagamento, receita para. As duas juntas derrubam completamente a operação.

---

## O que torna o mapa bom

- Perfil de tráfego com **padrão concreto** (horário de pico, eventos sazonais)
- Dependências **nomeadas com tipo** — não só "banco de dados"
- Impacto descrito como **consequência para o usuário** — não como "erro técnico"
- **Apenas uma** dependência circulada como crítica (a que derruba tudo imediatamente)

---

## Erros comuns

| ❌ Erro | ✅ Correção |
|---|---|
| "Dependência: banco de dados (impacto: pode dar erro)" | Descrever exatamente o que quebra para o usuário |
| Circular várias dependências como críticas | Identificar a UMA que derruba o sistema imediatamente |
| Tráfego descrito como "variado" | Especificar padrão com exemplo (hora, evento, dia da semana) |
| Menos de 3 dependências | Mínimo de 3 — aplicações reais têm muito mais |

---

## Conexão com próximas aulas

Este mapa é a entrada para V03 (SLA/RPO) — você vai usar o impacto das dependências para definir qual nível de disponibilidade cada componente precisa ter.
