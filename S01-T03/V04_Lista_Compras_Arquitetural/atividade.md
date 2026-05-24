# 🏁 Atividade — A Lista de Compras Arquitetural

> **"Entender o que construir é tão importante quanto saber como construir."**

**Módulo:** S01 — Pole Position (Arquitetura de Soluções)  
**Tópico:** T03 — Levantamento de Requisitos  
**Vídeo:** V04 — Traduzindo Requisitos em Infraestrutura  
**Tipo:** Exercício de Escrita / Associação conceitual  
**Tempo estimado:** 10–15 minutos  
**Entrega:** Campo de texto na plataforma com as três traduções e justificativa de cada escolha

---

## O Cenário (Continuação da Clínica Bem-Estar)

Você fez as perguntas certas ao diretor da clínica e ele respondeu o seguinte:

1. *"Nossa recepção funciona das 08h às 18h. Fora desse horário, apenas 1 médico faz plantão noturno e acessa o sistema esporadicamente."*

2. *"Se o sistema cair no meio da tarde, a recepção vira um caos. Podemos tolerar no máximo 15 minutos de parada."*

3. *"Temos um arquivo de exames de Raio-X antigos que são consultados no máximo uma vez por mês, mas não podemos apagá-los por lei."*

---

## O que fazer

Para cada uma das 3 respostas acima, escreva a **Tradução Técnica**, indicando qual conceito ou componente arquitetural você incluiria no desenho da infraestrutura.

**Você não precisa usar nomes comerciais** (EC2, S3, RDS). Pense no conceito: qual *tipo* de solução resolve o problema?

**Exemplo:**
- **Resposta do cliente:** *"Apenas 5 funcionários usam o sistema de segunda a sexta."*
- **Tradução Técnica:** *"Compute estático, sem Auto Scaling. Uma instância pequena é suficiente. Posso automatizar o desligamento nos fins de semana para reduzir custo."*

---

## Critérios de avaliação

- [ ] A tradução do item 1 identifica a variação de carga entre horário comercial e fora dele, e sugere ajuste de capacidade ou redução de recursos no período de baixo uso
- [ ] A tradução do item 2 identifica a necessidade de Alta Disponibilidade com failover rápido — e não apenas de um backup eventual
- [ ] A tradução do item 3 reconhece a necessidade de armazenamento de baixo custo para dados raramente acessados, diferenciando de banco de dados transacional

---

## Dica de pit stop

> "Não se prenda a nomes de serviço. Pense na mecânica do carro: preciso de motor mais potente agora, ou motor que se auto-regula? Preciso de um porta-malas acessível o tempo todo, ou de um depósito barato no fundo da garagem? O conceito correto é mais valioso que decorar o nome do produto."
