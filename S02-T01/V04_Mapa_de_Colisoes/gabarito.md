# Gabarito — O Mapa de Colisões

---

## Resposta esperada

```markdown
# Mapa de Colisões — Pix Automático Mensal

## Dependências identificadas

### Time Pagamentos → Time Conta
- O Pix Automático precisa checar o saldo disponível antes de processar o débito.
  Isso significa que o Time Pagamentos depende de uma API do Time Conta que retorne
  saldo em tempo real. Se essa API mudar ou ficar indisponível, o Pix quebra.

### Time Pagamentos → Time Infraestrutura
- No dia 5 de cada mês (vencimento típico de boletos e assinaturas), haverá um pico
  massivo de Pix sendo processados ao mesmo tempo. A infraestrutura precisa estar
  preparada para escalar automaticamente antes desse dia.
  Sem comunicação, o Time de Infra pode não saber do lançamento e o banco pode cair.

## O que precisa acontecer antes do lançamento
1. Time Conta deve versionar e estabilizar a API de saldo antes da Sprint do Time Pagamentos.
2. Time de Infra deve receber o calendário de lançamento com antecedência para preparar auto-scaling.
3. Os três times precisam sincronizar Sprints para não liberarem mudanças conflitantes ao mesmo tempo.
```

---

## Critérios de avaliação comentados

| Critério | O que verificar |
|---|---|
| Dependência de saldo | Menciona que o Pix precisa consultar o saldo antes de debitar |
| Comunicação de Sprints | Percebe que times independentes que não se comunicam podem quebrar a feature em produção |
| Capacidade de infraestrutura | Menciona pico de processamento no dia 5 ou em datas comemorativas |

---

## Por que isso é SAFe na prática

No SAFe, esse alinhamento acontece durante a **PI Planning** (Program Increment Planning): todos os times se reúnem, mapeiam as dependências entre si e ajustam os planos de Sprint para que ninguém lance algo que quebre outro time.

O "Mapa de Colisões" é a versão simplificada desse exercício — identificar *antes* as colisões de dependência que, se ignoradas, viram incidentes em produção.
