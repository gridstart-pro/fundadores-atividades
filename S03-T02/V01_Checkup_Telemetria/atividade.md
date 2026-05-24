# 🏁 Atividade — O Check-up da Telemetria

> **"A prática é o único lugar onde o aprendizado vira habilidade."**

**Módulo:** S03 — First Gear (SO e Redes)  
**Tópico:** T02 — Virtualização  
**Vídeo:** V01 — Entendendo a Virtualização  
**Tipo:** Checklist de verificação no sistema operacional host  
**Tempo estimado:** 5–10 minutos  
**Entrega:** Confirmação pessoal no caderno de estudos. Se precisar ajustar a BIOS, registre o que encontrou.

---

## O que fazer

Confirme que o seu hardware está pronto para criar Máquinas Virtuais:

### Windows
1. Abra o Gerenciador de Tarefas: `Ctrl + Shift + Esc`
2. Vá na aba **Desempenho** → clique em **CPU**
3. Confirme: *"Virtualização: Habilitado"*

### macOS
1. Menu Apple → **Sobre Este Mac**
2. Veja o campo **Chip** ou **Processador**
   - Intel → pronto para VirtualBox
   - Apple Silicon (M1/M2/M3) → usará UTM (alternativa ao VirtualBox)

### Linux
1. Abra o terminal
2. Rode: `lscpu`
3. Procure a linha **Virtualization** — deve aparecer `VT-x` (Intel) ou `AMD-V`

---

## Se a virtualização estiver desabilitada (Windows/Linux)

1. Reinicie a máquina
2. Acesse a BIOS/UEFI (teclas comuns: `F2`, `F10`, `F12` ou `DEL`)
3. Procure por menus como *Advanced*, *CPU Configuration* ou *Security*
4. Ative: *Intel Virtualization Technology*, *VT-x*, *SVM Mode* ou *AMD-V*
5. Salve (`F10`) e reinicie

---

## Critérios de avaliação

- [ ] Você identificou se seu processador é Intel, AMD ou Apple Silicon
- [ ] A virtualização foi confirmada como **habilitada** no seu sistema
- [ ] Você tem acesso administrativo na máquina
- [ ] Se estava desabilitada, você conseguiu ativar (ou identificou o bloqueio e anotou)

---

## Dica de pit stop

> "Se você usa Windows e o Gerenciador de Tarefas mostra 'Virtualização: Habilitado' na CPU, mas o VirtualBox der erro lá na frente, o culpado quase sempre é o Hyper-V ou o WSL monopolizando o VT-x. Anota esse nome: Hyper-V. Você vai precisar dele como referência no troubleshooting."

---

## Para quem não conseguir habilitar localmente

Acesse o console da **AWS (free tier)** ou do **MagaluCloud** e crie uma instância Linux. Você terá um terminal completo disponível para as próximas aulas. Nos módulos de Cloud, a gente vai fazer isso com detalhe — mas se precisar antes, a documentação de acesso está no portal do curso.
