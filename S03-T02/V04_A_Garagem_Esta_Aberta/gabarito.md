# Gabarito — "A Garagem Está Aberta"

> Esta é uma atividade de laboratório prático — o gabarito define os parâmetros corretos de configuração e os problemas mais comuns de troubleshooting.

---

## Configurações recomendadas da VM

| Parâmetro | Mínimo | Recomendado |
|---|---|---|
| RAM | 2 GB (2048 MB) | 4 GB (4096 MB) |
| CPUs | 1 | 2 |
| Disco (VDI dinâmico) | 20 GB | 30–50 GB |
| Aceleração 3D | Desabilitado | Desabilitado (evita bugs de display) |

---

## Versão de referência

- **VirtualBox:** 7.2.x (confirmar versão mais recente em virtualbox.org/wiki/Downloads)
- **Ubuntu:** 26.04 LTS (ou 24.04 LTS como fallback — ambas são suportadas)

---

## Checklist de conclusão

```
[x] Ubuntu instalado — chega até o desktop GNOME
[x] Guest Additions instaladas — VBoxGuestAdditions.iso montado + terminais executados
[x] Mouse integrado — não precisa pressionar tecla host para capturar/liberar o mouse
[x] Tela responsiva — a janela do VirtualBox redimensiona acompanhando a resolução
[x] Terminal funcional — Ctrl + Alt + T abre o terminal
```

---

## Troubleshooting comum

| Problema | Causa provável | Solução |
|---|---|---|
| Tela preta ao iniciar a VM | Aceleração 3D habilitada | Desabilitar em Configurações → Display → Desmarcar "Habilitar aceleração 3D" |
| Tela não redimensiona após Guest Additions | Guest Additions não instaladas corretamente | Reinstalar via Devices → Insert Guest Additions CD image e rodar o instalador novamente |
| Mouse "preso" dentro da VM | Guest Additions não instaladas | Pressionar a tecla Host (geralmente Right Ctrl) para liberar o mouse |
| Instalação travada em "Removing conflicting packages" | Conexão lenta com o instalador | Aguardar — pode levar vários minutos em conexões lentas |
| VirtualBox não inicia — erro VT-x | Hyper-V ou WSL ativo no Windows | Desativar Hyper-V: `bcdedit /set hypervisorlaunchtype off` e reiniciar |

---

## Próximo passo

Com a VM configurada e o Ubuntu rodando, você está pronto para o **Tópico 3 (T03)** — onde vai explorar a estrutura de diretórios do Linux e aprender a navegar pelo terminal pela primeira vez.

O atalho mais importante que você vai usar a partir de agora: `Ctrl + Alt + T` — abre o terminal no Ubuntu.
