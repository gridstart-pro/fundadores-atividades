# Gabarito — O Desafio do Fatiamento

---

## Exemplo de fatiamento aprovado — App de delivery

**Lote 1: MVP de Cardápio e Pedido**
> Login de usuário + listagem de cardápio + carrinho + botão de confirmar pedido (sem pagamento online por enquanto). O restaurante recebe o pedido por WhatsApp ou painel simples. Objetivo: testar se o servidor aguenta o tráfego e se os usuários conseguem navegar.

**Lote 2: Pagamento e Gestão de Pedidos**
> Integração com gateway de pagamento + painel do restaurante para aceitar/rejeitar pedidos + status do pedido para o usuário. Objetivo: testar a camada financeira separada, com menor volume de usuários.

**Lote 3: Entrega e Avaliação**
> Integração com entregador (rastreamento em tempo real) + sistema de avaliação (estrelas e comentários) + notificações push. Objetivo: completar o ciclo só após validar que as camadas anteriores estão estáveis.

---

## Por que essa sequência funciona

- **Lote 1** entrega valor imediato (o usuário já pode pedir) sem a complexidade de pagamento e entrega
- **Lote 2** adiciona a camada de receita só depois de validar que o fluxo básico funciona
- **Lote 3** adiciona features de retenção depois que o núcleo do negócio está operacional

Se algo der errado no Lote 1, você descobre antes de investir no Lote 2 e 3.

---

## Erros comuns de fatiamento

| ❌ Fatiamento problemático | Por quê não funciona |
|---|---|
| Lote 1: Backend / Lote 2: Frontend / Lote 3: Integração | Nenhum lote gera valor isolado — backend sem frontend não é utilizável |
| Lote 1: todas as features, versão básica | Não é fatiamento — é Big Bang com qualidade reduzida |
| Lote 1: avaliação por estrelas | Recursos de baixo impacto não deveriam vir antes do núcleo do negócio |

---

## Conexão com CI/CD

Nos módulos de CI/CD (Módulo 9 e 12), você vai ver que essas "fatias" têm nome técnico:
- **Feature Flags** — liga e desliga features sem novo deploy
- **Canary Release** — libera o lote para 5% dos usuários antes de liberar para todos
- **Blue/Green Deployment** — mantém a versão antiga ativa enquanto a nova é validada

A mentalidade de lotes pequenos que você está aprendendo aqui é o fundamento de todas essas técnicas.
