# Gabarito — O Board de Telemetria

---

## Cálculos corretos

### Lead Time

> Criação: Segunda-feira às 09:00  
> Conclusão: Quarta-feira às 15:00

**Lead Time = 2 dias e 6 horas** (ou 54 horas corridas)

---

### Cycle Time

> Início do trabalho: Quarta-feira às 10:00  
> Conclusão: Quarta-feira às 15:00

**Cycle Time = 5 horas**

---

## Interpretação esperada

A diferença entre Lead Time (54h) e Cycle Time (5h) revela que:

- **49 horas** foram de espera — o card ficou parado no Backlog esperando alguém começar
- **5 horas** foram de trabalho real
- A tarefa levou mais de 2 dias para ser concluída, mas o trabalho real durou menos de um turno

**Onde está o desperdício:**  
A fila. O card ficou 2 dias sem ser tocado — pode indicar falta de priorização, dependência não resolvida, ou WIP mal gerenciado. O Cycle Time curto (5h) mostra que quando o trabalho começou, foi executado com eficiência.

---

## Resposta modelo para a reflexão

> "O Lead Time foi de 54 horas, mas o Cycle Time foi de apenas 5 horas. Isso significa que 90% do tempo total foi espera — o card ficou parado no Backlog por 2 dias. O problema não foi a execução, foi a fila. Se eu quiser reduzir o Lead Time sem mudar o Cycle Time, preciso reduzir o tempo de espera: menos cards em paralelo (WIP limit) ou priorização mais rápida."

---

## Tabela de referência

| Métrica | Valor | O que mede |
|---|---|---|
| Lead Time | 54 horas | Tempo total da perspectiva do cliente/solicitante |
| Cycle Time | 5 horas | Tempo de trabalho real da perspectiva do time |
| Diferença | 49 horas | Tempo em fila — desperdício visível |
| Estimativa original | 4 horas | Próxima da realidade de execução (5h) |

---

## Conexão com DORA Metrics

No mundo de DevOps, Lead Time é uma das 4 métricas DORA (DevOps Research and Assessment):
- **Lead Time for Changes** — tempo do commit até produção
- **Deployment Frequency** — com que frequência se faz deploy
- **Change Failure Rate** — % de deploys que causam incidentes
- **Time to Restore** — tempo para recuperar de um incidente

Você verá essas métricas em detalhe no Módulo 09 (Final Lap — CI/CD).
