# Gabarito — Diagnóstico FinOps: o Caso da Startup Fantasma

---

## 1. Diagnóstico — Problemas identificados

| # | Problema identificado | Conceito do T04 |
|---|---|---|
| 1 | Recursos rodando 24/7 para um produto que só funciona em horário comercial | Taxímetro sempre ligado / desperdício de compute |
| 2 | Ninguém sabe o que é produção e o que é teste — recursos sem identificação | Ausência de tags de identificação (tagging) |
| 3 | Projetos cancelados potencialmente ainda com recursos ativos | Frota fantasma |
| 4 | Alerta só dispara quando R$ 5.000 já foi gasto — sem visibilidade preventiva | Alerta reativo (e não proativo) |
| 5 (bônus) | Ambiente de testes dos devs sem gestão de custo separada | Falta de separação de ambientes por budget |

---

## 2. As perguntas que o aluno faria

Exemplos de perguntas aprovadas:

1. **"Quais recursos estavam ativos nos projetos cancelados? Alguém fez um inventário deles?"**  
   *Por que importa: determina o tamanho da frota fantasma e o gasto eliminável imediatamente.*

2. **"Em que horário os desenvolvedores usam o ambiente de testes? Eles deixam máquinas ligadas à noite e nos fins de semana?"**  
   *Por que importa: ambientes de dev/test desligados fora do horário de trabalho cortam custos sem impacto.*

3. **"Os recursos de produção têm tags que os identificam? Conseguimos separar o custo de produção do custo de testes na fatura?"**  
   *Por que importa: sem tags, é impossível identificar o que está gerando o custo.*

4. **"Esse crescimento de 60% coincide com algum evento — novo dev contratado, sprint intenso, ambiente criado e esquecido?"**  
   *Por que importa: rastrear a origem do aumento direciona a investigação.*

5. **"Temos acesso ao console de billing? Alguém monitora a fatura semanalmente?"**  
   *Por que importa: alerta mensal é tarde demais — o custo já aconteceu.*

---

## 3. Proposta de ação imediata

Exemplos de ações aprovadas:

1. **Implementar tags em todos os recursos** (ambiente: produção/teste, responsável, projeto). Sem tags, não há visibilidade de custo por contexto.

2. **Criar um ritual semanal de revisão de fatura** — alguém do time revisa o billing toda segunda-feira e registra a variação. O alerta de R$ 5.000 não previne — só confirma o estrago.

3. **Auditar os projetos cancelados** — mapear quais recursos ainda estão ativos e desligar o que não tem uso ativo. Esta é a ação de maior impacto imediato em custo.

---

## 4. O que não é uma ação aceitável

- "Migrar para outro provedor" — não resolve o problema de gestão
- "Reescrever a aplicação para usar serverless" — complexidade desnecessária neste momento
- "Contratar um especialista de FinOps" — ação válida no futuro, não imediata

---

## Conexão com os conceitos do T04

| Conceito | Onde aparece no cenário |
|---|---|
| Taxímetro da nuvem | VM rodando 24/7 para produto que funciona 55h/semana |
| Frota fantasma | Projetos cancelados com recursos possivelmente ativos |
| Tagging | Recursos sem identificação de ambiente ou responsável |
| Alertas proativos | Alerta só dispara quando o orçamento já foi quase todo consumido |
| Filtro FinOps | As 5 perguntas antes de provisionar qualquer recurso |
