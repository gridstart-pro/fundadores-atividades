# Gabarito — O Mapa da Infraestrutura

---

## Cenário A — Desenvolvedores com MacBook

**Resposta esperada:** Hypervisor **Tipo 2**

**Justificativa:**  
O Tipo 2 (hosted hypervisor) roda como aplicação sobre o sistema operacional host — no caso, o macOS. Isso permite criar uma VM Linux sem alterar ou substituir o macOS. Exemplos: VirtualBox, VMware Fusion, Parallels Desktop.

Se usassem Tipo 1, precisariam apagar o macOS e instalar o hypervisor diretamente no hardware — inviável para notebooks corporativos.

---

## Cenário B — Servidores físicos em data center

**Resposta esperada:** Hypervisor **Tipo 1**

**Justificativa:**  
O Tipo 1 (bare-metal hypervisor) roda diretamente sobre o hardware sem Host OS intermediário. Para 50 VMs com banco de dados e aplicação web exigindo máxima performance e isolamento, o Tipo 1 elimina a camada de overhead do Host OS. Exemplos: VMware ESXi, Proxmox, Microsoft Hyper-V Server, KVM.

Com Tipo 2, cada VM competiria com o Host OS pelos recursos — inaceitável em produção.

---

## Tabela resumida

| Cenário | Hypervisor | Exemplos | Por quê |
|---|---|---|---|
| Desktop / Notebook de dev | Tipo 2 | VirtualBox, Parallels, VMware Workstation | Roda sobre o SO existente, sem substituí-lo |
| Servidor físico dedicado | Tipo 1 | ESXi, Proxmox, KVM, Hyper-V Server | Direto no hardware, máxima performance e isolamento |

---

## Regra rápida para provas e entrevistas

> **Desktop de trabalho = Tipo 2**  
> **Servidor físico dedicado em data center = Tipo 1**

Esta associação resolve a maioria das questões sobre virtualização em certificações AWS, Azure e certificações de infraestrutura em geral.

---

## Conexão com próximos vídeos

- **V03** — Instalação do VirtualBox (Tipo 2) na sua máquina
- **V04** — Criação da primeira VM Linux dentro do VirtualBox
- **Módulo 06 (Cloud)** — Na nuvem, você vai usar instâncias que rodam sobre Tipo 1 (KVM na AWS, Hyper-V no Azure) — mas você acessa como se fosse uma VM isolada
