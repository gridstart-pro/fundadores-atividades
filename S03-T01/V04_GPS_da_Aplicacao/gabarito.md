# Gabarito — GPS da Aplicação: Kernel Space ou User Space?

| # | Item | Espaço |
|---|------|--------|
| 1 | Nginx rodando na porta 80 | **User Space** |
| 2 | Driver de placa de rede | **Kernel Space** |
| 3 | Seu script Python | **User Space** |
| 4 | Processo que aloca RAM para o Chrome | **User Space** |
| 5 | Container Docker rodando uma API | **User Space** |
| 6 | Módulo de escalonamento de CPU | **Kernel Space** |
| 7 | Sua aplicação Node.js | **User Space** |
| 8 | O código que acessa o disco fisicamente | **Kernel Space** |

**Regra geral:** se um bug naquele componente derruba o servidor inteiro → Kernel Space. Se o sistema sobrevive ao crash → User Space.

---

## Comentários por item

**Item 1 — Nginx (User Space)**  
Nginx é um processo de aplicação. Se ele travar, o servidor web para, mas o sistema operacional continua funcionando. Você pode reiniciar o Nginx sem reiniciar o servidor.

**Item 2 — Driver de placa de rede (Kernel Space)**  
Drivers de dispositivo rodam no Kernel Space pois precisam de acesso direto ao hardware. Um driver mal escrito pode causar kernel panic.

**Item 3 — Script Python (User Space)**  
Todo código de aplicação roda em User Space por design. Python adiciona uma camada de interpretação, mas ainda opera em User Space.

**Item 4 — Processo que aloca RAM para o Chrome (User Space)**  
O processo do Chrome roda em User Space. A *gestão* da memória física é feita pelo Kernel, mas o processo em si não tem acesso direto ao hardware.

**Item 5 — Container Docker (User Space)**  
Containers são processos isolados que rodam em User Space — eles usam o Kernel do host através de namespaces e cgroups, mas não têm acesso a Kernel Space. Por isso um container bugado não derruba o host.

**Item 6 — Módulo de escalonamento de CPU (Kernel Space)**  
O escalonador (scheduler) é uma das quatro engrenagens do Kernel — decide qual processo usa a CPU em cada ciclo. Roda com privilégio máximo.

**Item 7 — Aplicação Node.js (User Space)**  
Mesma lógica do Python. Código de aplicação é User Space independente da linguagem ou runtime.

**Item 8 — Código que acessa disco fisicamente (Kernel Space)**  
Acesso físico ao hardware (disco, rede, memória) é exclusivo do Kernel Space. Aplicações fazem *System Calls* pedindo ao Kernel que realize o acesso por elas.
