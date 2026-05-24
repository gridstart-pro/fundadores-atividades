# Gabarito — O Check-up da Telemetria

> Esta atividade é de verificação de hardware — não tem resposta certa única. O gabarito orienta como interpretar o resultado.

---

## Resultado esperado por cenário

### Windows — Virtualização Habilitada
```
Gerenciador de Tarefas → Desempenho → CPU
Virtualização: Habilitado ✅
```
**Próximo passo:** Avançar para V03 (instalação do VirtualBox).

### Windows — Virtualização Desabilitada
```
Virtualização: Desabilitado ❌
```
**Ação:** Entrar na BIOS e habilitar VT-x (Intel) ou SVM/AMD-V (AMD).  
**Atenção:** Se após habilitar na BIOS ainda apresentar erro no VirtualBox, verificar se o Hyper-V está ativo — ele conflita com VirtualBox em algumas versões do Windows 11.

### macOS — Apple Silicon (M1/M2/M3)
VirtualBox não suporta Apple Silicon nativamente. Usar **UTM** como alternativa:  
[https://mac.getutm.app](https://mac.getutm.app)  
O processo de criação de VM é similar — as instruções do V04 se aplicam com adaptações visuais.

### Linux — lscpu
```bash
$ lscpu | grep -i virtualization
Virtualization:                  VT-x  # Intel
# ou
Virtualization:                  AMD-V  # AMD
```
**Se não aparecer nenhuma linha de Virtualization:** A CPU pode não suportar virtualização, ou o recurso está desabilitado na BIOS.

---

## O que registrar no caderno

```
Processador: [Intel i7-xxxx / AMD Ryzen 5 xxxx / Apple M2]
Tipo de virtualização suportada: [VT-x / AMD-V / Apple Silicon]
Status: [Habilitado / Desabilitado / Ajustado na BIOS]
Ação tomada: [nenhuma / habilitei na BIOS / vou usar UTM]
```

---

## Por que esta verificação existe

Antes de instalar VirtualBox e criar VMs, precisamos confirmar que o hardware suporta virtualização por hardware (VT-x/AMD-V). Sem isso, a VM ou não inicia, ou roda com performance tão baixa que inviabiliza o uso. Esta é a mesma verificação que um engenheiro de infra faz antes de provisionar workloads de virtualização em servidores bare metal.
