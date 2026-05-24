# 🏁 Atividade — O Checklist do Arquiteto Investigador

**Módulo:** S01 — Pole Position (Arquitetura de Soluções)  
**Tópico:** T03 — Levantamento de Requisitos  
**Vídeo:** V01 — O Que Perguntar para o Dev  
**Tipo:** Template Markdown a preencher  
**Tempo estimado:** 20–30 minutos  
**Entrega:** Arquivo preenchido — use em um projeto real ou simule com um colega

---

## O que fazer

Faça o download (ou copie) o template abaixo e preencha os cinco campos com base em uma aplicação real que você trabalha hoje — ou simule um cenário com algum colega do seu time.

```markdown
# Checklist do Arquiteto Investigador

## Identificação do Projeto
**Nome da aplicação ou microsserviço analisado:**


## Mapeamento de Estado
**A aplicação é Stateless ou Stateful?**
[ ] Stateless — não armazena estado entre requisições
[ ] Stateful — armazena sessão, arquivos ou dados localmente

**Se Stateful, onde os arquivos/sessões são persistidos?**


## Mapeamento de Dependências
**APIs externas, bancos ou serviços de terceiros que a aplicação consome:**
- 
- 
- 


## Análise de Resiliência
**O que acontece com a aplicação se perder conexão com o banco de dados por 60 segundos?**


## Perfil de Tráfego
**O tráfego desta aplicação é:**
[ ] Linear/constante — carga homogênea ao longo do dia
[ ] Sazonal/com picos — há momentos de alta demanda

**Justificativa (por que você classificou assim?):**
```

---

## Critérios de avaliação

- [ ] **Identificação do Projeto:** nome da aplicação ou microsserviço analisado
- [ ] **Mapeamento de Estado:** declaração clara se é Stateless ou Stateful e onde os dados são persistidos
- [ ] **Mapeamento de Dependências:** listagem de todas as APIs externas, bancos ou serviços de terceiros
- [ ] **Análise de Resiliência:** descrição do comportamento esperado em caso de perda de conexão com o banco
- [ ] **Perfil de Tráfego:** classificação com justificativa

---

## Dica de pit stop

> "Se você não sabe responder algum campo, isso já é informação importante. Anota 'desconhecido' e traz essa dúvida para a próxima conversa com o time de desenvolvimento."
