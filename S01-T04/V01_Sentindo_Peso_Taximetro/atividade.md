# 🏁 Atividade — Sentindo o Peso do Taxímetro

> **"Você não conhece o custo de algo até tentar pagar por ele."**

**Módulo:** S01 — Pole Position (FinOps)  
**Tópico:** T04 — FinOps: Cultura de Custo na Nuvem  
**Vídeo:** V01 — O Que É FinOps  
**Tipo:** Exploração guiada — calculadora online + arquivo `.md` no GitHub  
**Tempo estimado:** 15–20 minutos  
**Entrega:** Commit no repositório GitHub criado no T03/V01

---

## Cenário hipotético

> Uma startup quer subir a primeira infraestrutura na nuvem:
> - **1 VM:** 4 vCPUs, 8 GB RAM, rodando 24/7
> - **Object Storage:** 500 GB
> - **Período:** 30 dias corridos

---

## O que fazer

1. Acesse a calculadora de preços da **MagaluCloud**:  
   [https://magalu.cloud/calculadora](https://magalu.cloud/calculadora)  
   *(ou, se quiser comparar, a da **AWS**: [https://calculator.aws/pricing/2/calculator](https://calculator.aws/pricing/2/calculator))*

2. Simule o cenário acima com os recursos descritos

3. Anote o custo estimado mensal

4. Crie o arquivo `finops-calculadora.md` dentro da pasta `docs/finops/` do seu repositório

5. Commita com a mensagem: `docs: estimativa finops calculadora cloud`

---

## O que colocar no arquivo

```markdown
# Estimativa FinOps — Calculadora Cloud

## Cenário simulado
- VM: 4 vCPUs, 8 GB RAM, 24/7, 30 dias
- Object Storage: 500 GB

## Resultado
- **Nuvem utilizada:** [MagaluCloud / AWS / Azure]
- **Custo estimado:** R$ X,XX / mês (ou USD X,XX)
- **Link da simulação:** [cole aqui o link se a calculadora gerar]

## O que me surpreendeu
[Escreva uma linha — sem resposta certa]
```

---

## Critérios de avaliação

- [ ] Arquivo `finops-calculadora.md` existe na pasta `docs/finops/`
- [ ] Cenário simulado corresponde ao descrito (VM + Object Storage)
- [ ] Nuvem utilizada e custo preenchidos
- [ ] Campo "O que me surpreendeu" preenchido — qualquer resposta vale
- [ ] Commit com mensagem correta

---

## Dica de pit stop

> "Não existe estimativa errada aqui. O objetivo é você olhar para um número e sentir: 'isso está caro ou barato para o que entrega?' Essa pergunta vai te acompanhar por toda a carreira."
