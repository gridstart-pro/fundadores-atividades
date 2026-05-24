# 🏁 Atividade — GPS da Aplicação: Kernel Space ou User Space?

> **"Entender onde o código roda é o primeiro passo para entender por que ele se comporta como se comporta."**

**Módulo:** S03 — First Gear (SO e Redes)  
**Tópico:** T01 — Sistema Operacional  
**Vídeo:** V04 — Kernel Space vs. User Space  
**Tipo:** Quiz de classificação — sem instalação, sem terminal, sem VM  
**Tempo estimado:** 5–10 minutos  
**Entrega:** Respostas no caderno ou plataforma — depois confira com o gabarito

---

## O Quiz

Para cada item abaixo, classifique: **Kernel Space** ou **User Space**

| # | Item |
|---|------|
| 1 | Nginx rodando na porta 80 |
| 2 | Driver de placa de rede |
| 3 | Seu script Python |
| 4 | O processo que aloca memória RAM para o Chrome |
| 5 | Um container Docker rodando uma API |
| 6 | O módulo que gerencia escalonamento de CPU |
| 7 | Sua aplicação Node.js |
| 8 | O código que acessa o disco fisicamente |

---

## Dica para resolver

> **Regra prática:** Se um bug naquele componente derruba o servidor inteiro → **Kernel Space**. Se o sistema sobrevive ao crash → **User Space**.

---

## Como conferir

O gabarito comentado está no arquivo `gabarito.md` desta pasta.  
**Faça antes de conferir.** O exercício é o raciocínio — não o acerto imediato.
