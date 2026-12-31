# sec-labs-notes

Repositório público de estudos práticos em **Cibersegurança** e **Engenharia de Segurança**, focado em documentar laboratórios do TryHackMe, fundamentos de redes, Linux, análise de tráfego e automação com Python.

## Objetivo
Transformar cada laboratório em documentação técnica clara: o que foi testado, quais comandos foram usados, o que foi encontrado e **como mitigar/proteger** o ambiente.

Novo write-up? Use o [MODELO-WRITEUP.md](MODELO-WRITEUP.md).

## Estrutura de Pastas
- `01-redes/` — Fundamentos de TCP/IP, DNS, HTTP, portas e roteamento.
- `02-linux/` — CLI, permissões, processos, logs (`/var/log`), virtualização (VMs, hipervisores, contêineres) e comparativos com Windows.
- `03-recon-e-trafego/` — Reconhecimento passivo/ativo, Nmap, Wireshark e Burp Suite.
- `04-projetos/` — Scripts em Python, checklists de hardening e mini-relatórios.

## Progresso (4 Semanas)
- [ ] **Semana 1:** Fundamentos de Redes e Web (`Pre Security`) — em andamento: write-ups de 2026-12-21 (Intro to Cyber Security), 2026-12-22 (Cold Boot e Data Trail), 2026-12-23 (Noções básicas de cliente-servidor) e 2026-12-25 (Virtualização) publicados.
- [ ] **Semana 2:** Linux na Prática e CLI
- [ ] **Semana 3:** Reconhecimento e Análise de Tráfego
- [ ] **Semana 4:** Criptografia, Defesa e Projeto em Python

## Índice de Write-ups
| Data | Plataforma / Sala | Tema | Link |
| :--- | :--- | :--- | :--- |
| 2026-12-21 | TryHackMe — Intro to Cyber Security | Ofensiva vs. Defensiva e `dirb` | [Ver nota](./01-redes/2026-12-21-intro-cyber-e-dirb.md) |
| 2026-12-22 | TryHackMe — Cold Boot | Hardware, POST e recuperação forense (`CB-0047`) | [Ver nota](01-redes/2026-12-22-cold-boot-hardware-post-forense.md) |
| 2026-12-22 | TryHackMe — Data Trail | Tipos de hardware, forense e isolamento de IoT (`BR-2047`) | [Ver nota](pre-security/data-trail.md) |
| 2026-12-23 | TryHackMe — Noções básicas de cliente-servidor | Modelo cliente-servidor, DNS, portas, protocolos e DevTools (`Network`/`Response`) | [Ver nota](01-redes/2026-12-23-cliente-servidor-dns-http.md) |
| 2026-12-25 | TryHackMe — Virtualização | Hipervisores (Tipo 1 e 2), VMs, contêineres e gestão de hosts | [Ver nota](02-linux/2026-12-25-virtualizacao-fundamentos.md) |
| 2026-12-28 | TryHackMe — Cloud Computing | Fundamentos de computação em nuvem, IaaS/PaaS/SaaS e EC2 | [Ver nota](05-cloud/2026-12-28-computacao-em-nuvem-fundamentos.md) |
| 2026-12-30 | TryHackMe — Sistemas Operacionais: Introdução | Espaço do kernel vs. usuário, permissões, GUI/CLI e inventário (`ext4`) | [Ver nota](02-linux/2026-12-30-sistemas-operacionais-intro.md) |

## Aviso
Todo o conteúdo deste repositório foi produzido exclusivamente em ambientes de laboratório autorizados (TryHackMe / VMs locais) para fins educacionais.
