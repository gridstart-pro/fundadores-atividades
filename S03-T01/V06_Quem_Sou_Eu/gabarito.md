# Gabarito — Quem sou eu?

---

## Respostas

| # | Pista | Sistema Operacional |
|---|-------|---------------------|
| 1 | "Rodando em mais de 96% dos servidores web do mundo" | **Linux** |
| 2 | "Pode ser copiado, modificado e redistribuído — desde que continue livre" | **Linux** (licença GPL) |
| 3 | "Criado em 1991 por estudante finlandês como projeto de hobby" | **Linux** (Linus Torvalds) |
| 4 | "Cada container Docker roda sobre o meu Kernel" | **Linux** |
| 5 | "Domina desktops corporativos, quase não aparece em data centers" | **Windows** |

---

## Critérios de avaliação

- [ ] Pistas 1, 2, 3 e 4 identificadas como Linux
- [ ] Pista 5 identificada como Windows
- [ ] A justificativa final menciona ao menos um fator real: licença open source, leveza/modularidade, cultura de colaboração ou presença em servidores

---

## Por que o Linux domina nuvem e DevOps (resposta esperada)

Exemplos de respostas aprovadas:

> "O Linux domina nuvem e DevOps porque é open source — qualquer empresa pode adotá-lo, modificá-lo e distribuí-lo sem custo de licença. Isso permitiu que toda a infraestrutura de cloud providers (AWS, GCP, Azure) fosse construída sobre Linux, criando um ecossistema de ferramentas nativas para esse ambiente."

> "Porque o Linux nasceu da cultura Unix de ferramentas pequenas e composição — exatamente o modelo mental de containers, pipelines e automação que está no centro do DevOps. O Windows foi projetado para usuário final, o Linux para servidor e automação."

---

## Comentários por pista

**Pista 1 (96% dos servidores):**  
Dado da W3Techs (verificar versão atual em w3techs.com). Em cloud computing, a dominância é ainda maior — praticamente 100% dos workloads containerizados rodam Linux.

**Pista 2 (GPL — livre para copiar e modificar):**  
A licença GPL (General Public License) criada por Richard Stallman garante que o Linux sempre será livre. Quem distribui uma versão modificada deve manter o código aberto. Isso foi fundamental para a adoção massiva em servidores.

**Pista 3 (Linus Torvalds, 1991):**  
Em 25 de agosto de 1991, Linus Torvalds postou no grupo de newsgroup comp.os.minix: *"I'm doing a (free) operating system (just a hobby, won't be big and professional like gnu) for 386(486) AT clones."* O resto é história.

**Pista 4 (Kernel do Docker):**  
Containers Docker usam o Kernel do host Linux — não criam um Kernel separado como VMs. Namespaces e cgroups (recursos do Kernel Linux) são o que torna o isolamento possível.

**Pista 5 (Windows em desktops):**  
Windows domina o mercado de desktops corporativos por razões históricas (MS-DOS, Office, Active Directory), mas perdeu a batalha de servidores web e cloud para Linux por custo de licença e filosofia de design.
