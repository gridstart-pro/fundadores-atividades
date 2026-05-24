# Gabarito — A Lista de Compras Arquitetural

---

## Traduções esperadas

### Item 1 — Recepção das 08h às 18h, plantão noturno esporádico

**Tradução técnica esperada:**

> Compute com capacidade variável. Durante o horário comercial (08h–18h), o sistema precisa de recursos suficientes para atender dezenas de usuários simultâneos. Fora desse horário, a carga cai para 1 usuário eventual — a instância pode ser redimensionada automaticamente (Auto Scaling) ou programada para operar em nível mínimo. Isso reduz custo sem sacrificar disponibilidade.

**Conceitos identificados:** Auto Scaling, escalonamento programado, compute elástico.

---

### Item 2 — Máximo de 15 minutos de parada

**Tradução técnica esperada:**

> Alta Disponibilidade com failover automático. 15 minutos de tolerância não permite restauração manual de backup — seria tarde demais. A solução precisa de redundância ativa: pelo menos duas instâncias da aplicação e replicação do banco de dados em tempo real, com failover automático caso a instância primária falhe. Backup por si só não resolve — backup é recuperação, não disponibilidade.

**Conceitos identificados:** Alta Disponibilidade (HA), replicação síncrona, failover automático, multi-instância.

---

### Item 3 — Arquivos de Raio-X, acesso mensal, retenção legal obrigatória

**Tradução técnica esperada:**

> Storage frio (Cold Storage). Arquivos consultados uma vez por mês não devem ocupar espaço em banco de dados transacional — isso elevaria custo desnecessariamente. A solução é armazenamento de objetos de baixo custo, com acesso eventual aceitando latência maior. Os arquivos ficam disponíveis quando necessário, mas o custo por GB é significativamente menor do que em storage quente.

**Conceitos identificados:** Storage frio / Cold Storage, Object Storage, tiering de armazenamento, separação de dados quentes e frios.

---

## Tabela resumida

| Resposta do cliente | Conceito arquitetural | Por que não é só backup? |
|---|---|---|
| Carga variável por horário | Auto Scaling / escalonamento programado | Backup não resolve dimensionamento |
| Máx. 15 min de parada | Alta Disponibilidade + failover | Backup leva horas para restaurar |
| Arquivos raramente acessados | Cold Storage / Object Storage | Banco transacional é caro para dados frios |

---

## Erros comuns

| ❌ Erro | ✅ Correção |
|---|---|
| Item 2: "coloco um backup diário" | Backup não garante 15 min de RTO — Alta Disponibilidade sim |
| Item 3: "coloco no banco de dados" | Banco transacional é caro e inadequado para dados frios e raramente acessados |
| Item 1: "deixo a instância ligada 24/7" | Custo desnecessário — escalonamento reduz gasto sem impactar disponibilidade |
| Nomes comerciais de serviços | Conceitos agnósticos são aceitos e preferidos aqui |
