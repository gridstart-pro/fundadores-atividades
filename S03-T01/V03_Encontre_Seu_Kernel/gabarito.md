# Gabarito — Encontre o Seu Kernel

---

## Referências por sistema operacional

### Linux (Ubuntu 24.04 LTS)
- Kernel padrão: `6.8.x`
- Comando: `uname -r` retorna ex: `6.8.0-41-generic`
- Interpretação: `6` = major release, `8` = minor, `0-41` = patch + variante da distro

### Linux (Ubuntu 26.04 LTS)
- Kernel padrão: `6.14.x` (acredito — verifique em kernel.ubuntu.com)
- Mesmo formato

### macOS (Sonoma / Sequoia)
- Darwin versão ex: `23.6.0` (Sonoma) ou `24.x.x` (Sequoia)
- Darwin é o Kernel open source da Apple, baseado em XNU (X is Not Unix)
- Versões Darwin não correspondem diretamente à versão do macOS

### Windows (Gerenciador de Tarefas)
- O gráfico de CPU na aba Desempenho mostra utilização gerenciada pelo Kernel NT
- Versão do Kernel NT: `winver` no terminal → ex: `Windows 11 Build 26100`

---

## O que o número representa (resposta esperada)

> "O número da versão do Kernel representa a versão do motor do sistema operacional que está gerenciando o hardware agora — processamento, memória, drivers e comunicação entre aplicações e hardware. Toda aplicação que roda nesta máquina passa por este Kernel."

---

## Por que este exercício importa

Localizar o Kernel sem instalar nada desenvolve dois hábitos importantes:
1. **Curiosidade investigativa** — profissionais de infra sabem em qual versão de Kernel estão rodando
2. **Consciência de stack** — diferentes versões têm diferentes capacidades (ex: suporte a cgroups v2, eBPF, io_uring)

No Módulo 07 (Containerização), você vai ver que a versão do Kernel determina quais recursos o Docker pode usar.
