# Gabarito — O Checklist do Arquiteto Investigador

> Esta atividade é de produção pessoal — o gabarito traz um exemplo preenchido e os critérios de avaliação comentados.

---

## Exemplo de checklist aprovado

```markdown
# Checklist do Arquiteto Investigador

## Identificação do Projeto
**Nome da aplicação ou microsserviço analisado:**
API de Pedidos — serviço responsável por receber e processar pedidos do e-commerce

## Mapeamento de Estado
**A aplicação é Stateless ou Stateful?**
[x] Stateless — não armazena estado entre requisições

**Se Stateful, onde os arquivos/sessões são persistidos?**
N/A — dados de pedido são persistidos no banco relacional (PostgreSQL), não na memória da aplicação

## Mapeamento de Dependências
**APIs externas, bancos ou serviços de terceiros que a aplicação consome:**
- PostgreSQL (banco transacional — pedidos e estoque)
- API do gateway de pagamento (Stripe)
- Serviço de e-mail transacional (SendGrid)
- API de logística (Correios / transportadora)

## Análise de Resiliência
**O que acontece com a aplicação se perder conexão com o banco de dados por 60 segundos?**
A aplicação retorna erro 500 para todos os pedidos novos. Pedidos já processados não são afetados.
Não existe cache ou fallback implementado. Uma queda de 60s no banco derruba 100% dos novos pedidos.

## Perfil de Tráfego
**O tráfego desta aplicação é:**
[x] Sazonal/com picos — há momentos de alta demanda

**Justificativa:**
Picos nas sextas-feiras à noite e durante datas comemorativas (Black Friday, Natal).
Fora desses períodos, tráfego é baixo e constante.
```

---

## O que torna este checklist bom

- **Estado** claramente declarado com o motivo
- **Dependências** nomeadas com tipo e função — não genéricas
- **Resiliência** honesta sobre o ponto de falha — "derruba 100% dos novos pedidos" é mais útil do que "pode causar problemas"
- **Perfil de tráfego** com justificativa baseada em comportamento real, não suposição

---

## Erros comuns

| ❌ Erro | ✅ Correção |
|---|---|
| "Dependências: banco de dados" | Nomear o banco, tipo e o que ele armazena |
| "Resiliência: fica lento" | Descrever o comportamento exato — o que quebra, o que não quebra |
| "Tráfego: variado" | Classificar com exemplo concreto de quando ocorrem picos |

---

## Por que este checklist importa

Este documento preenchido vai ser a entrada para o próximo vídeo (V02), onde você vai transformar esses requisitos em um diagrama de arquitetura. Um checklist vago gera uma arquitetura vaga. Um checklist preciso gera uma proposta de infraestrutura defensável.
