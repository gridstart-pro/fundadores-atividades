# Gabarito — Pitch Técnico para o CTO

> Esta atividade é de produção pessoal. O gabarito traz um exemplo completo e os critérios de avaliação comentados.

---

## Exemplo de pitch aprovado

```markdown
# Pitch: Terraform

## Problema de negócio
Toda vez que precisamos criar ou modificar servidores, um analista faz isso manualmente
pelo console da nuvem. O processo leva horas, é propenso a erro humano, e se algo der errado,
ninguém sabe exatamente o que foi configurado. Já tivemos dois incidentes no último trimestre
causados por configuração manual incorreta.

## Risco de não agir
A tendência é piorar: conforme crescemos, mais servidores serão criados manualmente,
mais erros vão ocorrer e mais tempo será gasto em recuperação de incidentes.
O custo de um incidente de produção é estimado em 4 a 8 horas de equipe + impacto em clientes.

## Proposta e retorno esperado
Implementar Terraform para que toda infraestrutura seja criada por código versionado.
Resultado esperado: eliminação de configurações inconsistentes, redução do tempo de provisionamento
de horas para minutos, e rastreabilidade completa de qualquer mudança.
Meta: zero incidentes causados por configuração manual em 90 dias após implantação.
```

---

## O que torna este pitch bom

- **Problema de negócio**: fala de horas perdidas, erros e incidentes — não de "falta de IaC"
- **Risco de não agir**: quantificou o custo de incidente e projetou a tendência futura
- **Retorno esperado**: tem métrica (zero incidentes em 90 dias) — não é vago
- **Nenhuma linha técnica**: não fala de HCL, state files, providers ou módulos

---

## Erros comuns

| ❌ Erro | ✅ Correção |
|---|---|
| "O Terraform usa HCL para descrever infraestrutura como código..." | O problema de negócio vem antes — não a descrição técnica |
| "Risco: pode ter problema no futuro" | Risco concreto com tendência (crescimento = mais erros manuais) |
| "Retorno: melhor organização" | Retorno mensurável: tempo, custo, número de incidentes |
| Mais de 5 linhas por seção | Concisão é intencional — o CTO não tem tempo para parágrafos longos |

---

## Framework das 3 perguntas (referência)

| Pergunta | O que responde |
|---|---|
| Qual problema real de negócio essa solução resolve? | Âncora no impacto — não na tecnologia |
| O que acontece se não fizermos nada? | Urgência — torna o custo da inação visível |
| Qual o retorno concreto e mensurável? | Justificativa de investimento |
