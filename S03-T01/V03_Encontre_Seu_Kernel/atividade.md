# 🏁 Atividade — Encontre o Seu Kernel

**Módulo:** S03 — First Gear (SO e Redes)  
**Tópico:** T01 — Sistema Operacional  
**Vídeo:** V03 — O Kernel do SO  
**Tipo:** Exploração no próprio sistema operacional — sem VM, sem terminal obrigatório  
**Tempo estimado:** 5–10 minutos  
**Entrega:** Anotação no caderno de estudos

---

## O que fazer

Localize a versão do Kernel no seu sistema operacional:

### Se você usa **Linux** (Ubuntu, Debian, qualquer distro)
Acesse a página oficial de release notes da sua versão. No Ubuntu, está na página de especificações de cada release LTS em [ubuntu.com](https://ubuntu.com). Procure pela versão do Kernel documentada.  
*(Opcional — se já tiver terminal:* `uname -r`*)*

### Se você usa **macOS**
Menu Apple → **Sobre este Mac** → **Relatório do Sistema** → procure por **Versão do Kernel**.  
Você vai ver algo como `Darwin 23.x.x` — Darwin é o Kernel do macOS, baseado em BSD.

### Se você usa **Windows com WSL**
Abra o **Gerenciador de Tarefas** → aba **Desempenho** → clique em **CPU** → observe o gráfico de processamento em tempo real. O que você está vendo é o Kernel trabalhando.  
*(No próximo tópico, quando instalarmos a VM, você rodará* `uname -r` *direto no terminal Linux.)*

---

## O que registrar

Anote no seu caderno:
1. Qual sistema operacional você usa
2. Qual a versão do Kernel (ou a versão do Darwin, no caso do macOS)
3. Uma frase: *"O que esse número representa?"*

---

## Critérios de avaliação

- [ ] Identificou o sistema operacional em uso
- [ ] Localizou a versão do Kernel (ou equivalente)
- [ ] Conseguiu explicar em uma frase o que aquele número representa

---

## Dica de pit stop

> "O objetivo é simples: olhar para o número da versão do Kernel do seu sistema e entender que aquele número representa o motor que está controlando tudo no seu hardware agora mesmo. Sem aquele número ativo, nenhuma aplicação roda."
