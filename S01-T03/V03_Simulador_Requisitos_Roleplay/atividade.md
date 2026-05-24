# 🏁 Atividade — O Simulador de Requisitos (Roleplay)

> **"A resposta que você recebe depende inteiramente da qualidade da pergunta que você faz."**

**Módulo:** S01 — Pole Position (Arquitetura de Soluções)  
**Tópico:** T03 — Levantamento de Requisitos  
**Vídeo:** V03 — SLA, RPO e a Arte de Perguntar  
**Tipo:** Exercício de Escrita / Simulação de Reunião  
**Tempo estimado:** 15 minutos  
**Entrega:** Campo de texto com as 3 perguntas redigidas + justificativa de qual informação cada pergunta extrai

---

## O Cenário

Você foi chamado para projetar a infraestrutura de um novo sistema para a **Clínica Bem-Estar**.  
O sistema vai armazenar o prontuário eletrônico de todos os pacientes e gerenciar a agenda dos médicos.  
O diretor da clínica disse: *"Quero o sistema na nuvem, rápido e que nunca saia do ar, e não podemos perder nenhum dado"*.

---

## O que fazer

No campo de respostas da plataforma, redija **3 perguntas diretas em linguagem de negócio** para fazer ao diretor da clínica.

**Regra:** Não use as palavras SLA, RPO, Cloud, Uptime ou Alta Disponibilidade.

As perguntas devem extrair:

1. O **impacto real de uma queda** — para dimensionar o SLA
2. A **tolerância à perda de dados recentes** — para definir o RPO
3. A **janela ideal para manutenções programadas** — para planejar os "pit stops" de infra

Para cada pergunta, adicione uma linha:  
*"Esta pergunta me dá informação sobre..."*

---

## Exemplo para se orientar

**Exemplo ruim:**
> "Qual o SLA do sistema de agendamento?"

**Exemplo bom:**
> "Doutor, se o sistema ficar fora do ar por 2 horas numa segunda-feira de manhã, qual é o impacto no atendimento da recepção? Alguém consegue trabalhar de forma alternativa, ou a clínica para completamente?"
>
> *Esta pergunta me dá informação sobre: a tolerância à indisponibilidade (SLA) e se existem processos alternativos.*

---

## Critérios de avaliação

- [ ] As perguntas não contêm jargões técnicos
- [ ] As perguntas ancoram o problema na rotina da clínica (pacientes, médicos, recepção)
- [ ] O tom é de parceria estratégica — não de interrogatório
- [ ] Cada pergunta tem a justificativa de qual informação extrai

---

## Dica de pit stop

> "Se você ficou em dúvida sobre como formular, releia o Checklist do Arquiteto Investigador e o eixo de resiliência. A pergunta de negócio é a tradução humana desse eixo."
