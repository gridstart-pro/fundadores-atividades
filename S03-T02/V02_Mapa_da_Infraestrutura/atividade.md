# 🏁 Atividade — O Mapa da Infraestrutura

> **"Saber escolher a ferramenta certa já é metade da solução."**

**Módulo:** S03 — First Gear (SO e Redes)  
**Tópico:** T02 — Virtualização  
**Vídeo:** V02 — Hypervisores: Tipo 1 vs. Tipo 2  
**Tipo:** Reflexão de cenário — caderno de estudos ou papel. **Não requer VM nem terminal.**  
**Tempo estimado:** 5 minutos  
**Entrega:** Respostas escritas no caderno ou documento pessoal

---

## O que fazer

Analise os dois cenários abaixo. Para cada um, identifique qual Hypervisor seria utilizado (**Tipo 1** ou **Tipo 2**) e escreva **em uma frase** o motivo.

---

**Cenário A:**  
O time de desenvolvimento precisa testar um novo script em Linux, mas todos os programadores usam MacBooks da empresa. Eles não podem alterar o sistema operacional principal do notebook.

---

**Cenário B:**  
A sua empresa acabou de adquirir dois servidores físicos de rack para o data center local. O objetivo é criar 50 máquinas virtuais para hospedar o banco de dados principal e a aplicação web, com máxima performance e isolamento.

---

## Critérios de avaliação

- [ ] Você identificou o **Tipo 2** para o Cenário A e justificou pela necessidade de manter o macOS intacto
- [ ] Você identificou o **Tipo 1** para o Cenário B e justificou pela performance e ausência de Host OS intermediário
- [ ] Você está com o computador disponível e pronto para o próximo vídeo (instalação do VirtualBox)

---

## Dica de pit stop

> "Regra rápida para entrevistas e certificações de Cloud: 'Desktop de trabalho = Tipo 2'. 'Servidor físico dedicado em data center = Tipo 1'. Essa associação simples resolve 80% das questões sobre virtualização que você vai encontrar."
