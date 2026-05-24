# Gabarito — Atividade "Lego de Ferramentas"
## S03_T01_V05 — A filosofia Unix: como pequenas ferramentas resolvem grandes problemas

---

## O Problema

> **Você precisa descobrir quantas vezes a palavra ERROR apareceu no log de ontem.**

---

## As peças disponíveis

| Peça | O que ela faz |
|------|--------------|
| `LEIA_ARQUIVO` | Lê o conteúdo de um arquivo do disco e envia para a saída |
| `FILTRE_ERROS` | Recebe linhas de texto e mantém apenas as que contêm a palavra-chave desejada |
| `CONTE_LINHAS` | Conta quantas linhas chegaram na entrada e exibe o número |
| `ORDENE` | Organiza as linhas recebidas em ordem alfabética |
| `EXIBA_TELA` | Exibe o resultado final formatado na tela |

---

## ✅ Resposta correta

```
LEIA_ARQUIVO → FILTRE_ERROS → CONTE_LINHAS
```

---

## Por que essa sequência?

**1. `LEIA_ARQUIVO`** — Você precisa começar de algum lugar. O log está no disco. Essa peça lê o arquivo e joga todo o conteúdo (todas as linhas) para a próxima ferramenta. No Unix real, isso seria o comando `cat log_de_ontem.txt`.

**2. `FILTRE_ERROS`** — Você não quer todas as linhas — só as que têm ERROR. Essa peça recebe as linhas, passa um filtro e descarta tudo que não interessa. No Unix real, isso seria o `grep "ERROR"`.

**3. `CONTE_LINHAS`** — Agora você tem apenas as linhas de erro. Precisa saber quantas são. Essa peça conta e exibe o número. No Unix real, isso seria o `wc -l`.

**Comando Unix equivalente:**
```bash
cat log_de_ontem.txt | grep "ERROR" | wc -l
```

---

## Por que as outras peças não eram necessárias?

- **`ORDENE`** — Ordenar as linhas não te ajuda a *contar* quantas são. Ela seria útil se você quisesse listar os erros em ordem para leitura humana, mas não é o que o problema pede.
- **`EXIBA_TELA`** — O `CONTE_LINHAS` já exibe o número na saída. Adicionar o `EXIBA_TELA` depois seria redundante — a resposta já chegou.

---

## A lição por trás do exercício

Perceba o que aconteceu aqui: **você não precisou de nenhum programa "que faz tudo"**.

Três ferramentas simples, cada uma fazendo uma coisa mínima, encadeadas via pipe — e você resolveu o problema de monitoramento de um log de produção.

Isso é exatamente o que acontece em automações reais no dia a dia de um engenheiro de infraestrutura:

```bash
# Exemplo real: quantos erros 500 ocorreram hoje no Nginx?
cat /var/log/nginx/access.log | grep " 500 " | wc -l

# Exemplo real: top 10 IPs que mais acessaram o servidor
cat /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head -10
```

Você não sabe ainda o que é `awk`, `sort`, `uniq` ou `head` — e tudo bem, isso é MÓDULO 04.
Mas o **modelo mental** de compor ferramentas pequenas? Você já tem.

---

## Pontuação de raciocínio (para o aluno avaliar o próprio desempenho)

| Resposta | Avaliação |
|----------|-----------|
| `LEIA_ARQUIVO → FILTRE_ERROS → CONTE_LINHAS` | ✅ Perfeito — raciocínio Unix correto |
| `LEIA_ARQUIVO → CONTE_LINHAS → FILTRE_ERROS` | ⚠️ Ordem errada — você contaria TODAS as linhas antes de filtrar |
| `FILTRE_ERROS → LEIA_ARQUIVO → CONTE_LINHAS` | ❌ Não funciona — não dá pra filtrar antes de ter o arquivo |
| `LEIA_ARQUIVO → FILTRE_ERROS → EXIBA_TELA` | ⚠️ Quase — mas você listaria os erros sem contar quantos são |
| `LEIA_ARQUIVO → FILTRE_ERROS → ORDENE → CONTE_LINHAS` | ✅ Funciona também! `ORDENE` é desnecessário aqui, mas não quebra o resultado |

---

> **Próximo vídeo:** S03_T01_V06 — Por que o Linux se tornou a espinha dorsal da nuvem e do DevOps
