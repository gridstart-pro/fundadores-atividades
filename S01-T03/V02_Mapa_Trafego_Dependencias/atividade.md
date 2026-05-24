# 🏁 Atividade — Mapa de Tráfego e Dependências

> **"Você não monitora o que não mapeou. E você não dimensiona o que não entendeu."**

**Módulo:** S01 — Pole Position (Arquitetura de Soluções)  
**Tópico:** T03 — Levantamento de Requisitos  
**Vídeo:** V02 — Mapeamento de Carga e Dependências  
**Tipo:** Diagrama (papel, Miro, draw.io ou qualquer ferramenta de desenho)  
**Tempo estimado:** 20–30 minutos  
**Entrega:** Print ou export do diagrama + campo de texto indicando qual dependência foi circulada como crítica e por quê

---

## O que fazer

1. Escolha uma aplicação real em que você trabalha hoje — ou simule um e-commerce simples
2. Desenhe uma caixa no centro representando a aplicação
3. Do lado dos usuários, represente se o acesso é:
   - **Linear** → linha constante (carga homogênea)
   - **Com picos** → gráfico de ondas (alta demanda em determinados momentos)
   - Se tiver dados históricos, anote-os
4. Puxe setas saindo da aplicação para cada dependência externa que você identificar:
   - banco de dados
   - APIs de terceiro
   - serviço de e-mail
   - gateway de pagamento
   - CDN
   - sistema legado
   - etc.
5. Para cada dependência, anote ao lado: **o que acontece com a aplicação se ela ficar indisponível por 60 segundos**
6. Circule em **vermelho** a dependência que, se cair agora, derrubaria a experiência do usuário imediatamente

---

## Critérios de avaliação

- [ ] O perfil de tráfego está representado visualmente (linear ou com picos)
- [ ] Pelo menos três dependências externas foram identificadas e nomeadas
- [ ] Cada dependência tem uma nota de impacto (o que quebra se ela cair)
- [ ] A dependência crítica está destacada e tem uma justificativa escrita

---

## Dica de pit stop

> "Se você não sabe quais são as dependências externas de um sistema que você trabalha hoje, isso em si já é uma informação importante. Anota isso no mapa e traz na próxima sessão ao vivo."
