# 🏁 Atividade — O Mapa de Colisões

> **"A prática é o único lugar onde o aprendizado vira habilidade."**

**Módulo:** S02 — Warm-Up Lap (Métodos Ágeis)  
**Tópico:** T01 — Manifesto Ágil e Frameworks  
**Vídeo:** V04 — Ágil em Escala: SAFe  
**Tipo:** Reflexão documentada em Markdown  
**Tempo estimado:** 10 minutos  
**Entrega:** Arquivo `mapa-colisoes.md` com o mapeamento das dependências

---

## O que fazer

1. Imagine que você trabalha em um banco digital. Existem 3 times:
   - **Time Conta:** Cuida do saldo e extrato
   - **Time Pagamentos:** Cuida da função de fazer Pix
   - **Time Infraestrutura (você):** Cuida dos bancos de dados e servidores na nuvem

2. O Time Pagamentos quer lançar a feature **"Pix Automático Mensal"**

3. Descreva em 3 ou 4 linhas: quais são as dependências que o Time Pagamentos vai ter com o Time Conta e com o Time de Infraestrutura? O que precisa ser feito *antes* para que a ideia deles vá para produção?

---

## Critérios de avaliação

- [ ] Identificou pelo menos uma dependência técnica clara de banco de dados ou acesso a saldo
- [ ] Percebeu que a feature exige que os times comuniquem suas Sprints para não quebrarem o app do banco
- [ ] Mencionou algum aspecto de capacidade de infraestrutura (ex: escala de servidores no dia 5 do mês)

---

## Dica de pit stop

> "Pense no caminho do dinheiro: para o Pix automático sair, ele precisa checar algo no saldo? E para aguentar milhares de Pix no dia 5 do mês, a nuvem precisa de mais capacidade?"
