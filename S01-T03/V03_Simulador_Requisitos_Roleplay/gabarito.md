# Gabarito — O Simulador de Requisitos (Roleplay)

---

## Respostas esperadas

### Pergunta 1 — Impacto da queda (SLA)

**Exemplo de resposta aprovada:**
> "Doutor, se o sistema de prontuários ficar fora do ar por 30 minutos numa segunda-feira de tarde, o que acontece com os médicos no consultório? Eles conseguem continuar o atendimento com papel, ou a consulta para completamente?"

*Esta pergunta me dá informação sobre: a tolerância real à indisponibilidade. Se o médico consegue continuar com papel, o SLA pode ser mais flexível (ex: 99%). Se a consulta para, precisamos de alta disponibilidade (ex: 99,9% ou mais).*

---

### Pergunta 2 — Tolerância à perda de dados (RPO)

**Exemplo de resposta aprovada:**
> "Se o sistema tiver um problema grave e precisarmos restaurar de um backup, o senhor aceita perder os registros das últimas 4 horas? Ou cada consulta registrada é crítica e não pode ser perdida sob nenhuma hipótese?"

*Esta pergunta me dá informação sobre: o RPO (Recovery Point Objective). Se pode perder 4h, um backup noturno resolve. Se não pode perder nenhum dado, precisamos de replicação em tempo real.*

---

### Pergunta 3 — Janela de manutenção (pit stop de infra)

**Exemplo de resposta aprovada:**
> "Vocês têm algum horário da semana em que o sistema fica sem uso — por exemplo, madrugada de domingo? Pergunto porque toda infraestrutura precisa de manutenções periódicas, e gostaríamos de fazê-las no momento que menos impacta o atendimento."

*Esta pergunta me dá informação sobre: a janela de manutenção disponível. Se não existe janela aceitável (sistema 24/7), isso eleva o custo e a complexidade da arquitetura.*

---

## Tabela de referência: conceito técnico × pergunta de negócio

| Conceito técnico | Tradução em linguagem de negócio |
|---|---|
| SLA / Uptime | "Por quanto tempo o sistema pode ficar fora do ar sem impacto crítico?" |
| RPO / Backup | "Quantos dados (em tempo) podemos perder sem comprometer a operação?" |
| Janela de manutenção | "Qual o horário de menor uso para realizarmos atualizações?" |
| Alta disponibilidade | "O sistema precisa funcionar 24 horas por dia, 7 dias por semana?" |
| Replicação | "Se o servidor principal falhar, em quanto tempo precisa voltar automaticamente?" |

---

## Erros comuns

| ❌ Erro | ✅ Correção |
|---|---|
| Usar "SLA" ou "RPO" na pergunta | Traduzir para impacto de negócio |
| Perguntas fechadas ("o sistema precisa de alta disponibilidade?") | Perguntas abertas que extraem contexto |
| Tom técnico de relatório | Tom consultivo de parceiro |
| Sem justificativa da informação extraída | Cada pergunta precisa da linha "esta pergunta me dá..." |
