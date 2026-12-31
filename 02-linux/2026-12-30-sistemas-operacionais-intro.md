# TryHackMe — Sistemas Operacionais: Introdução

- **Trilha:** Pré Segurança (Noções básicas de sistemas operacionais)
- **Data:** 2026-12-30
- **Ambiente de Lab:** Ubuntu 24.04.1 LTS (Noble Numbat) 64-bit | MATE 1.26.2 | Kernel 6.8.0-1016-aws

---

## 1. Objetivo do Laboratório
Consolidar o papel do sistema operacional como camada central de controle e segurança entre usuário, aplicações e hardware, praticando o levantamento inicial (inventário) de um host desconhecido via interface gráfica.

---

## 2. Conceitos-Chave (Visão Defensiva / SOC)
- **Separação de privilégios:**
  - **Espaço do Kernel:** área privilegiada com acesso direto e irrestrito a CPU, memória, disco e hardware. Comprometimento aqui equivale a controle total da máquina.
  - **Espaço do Usuário:** onde rodam aplicações comuns com permissões limitadas; qualquer acesso a hardware precisa passar por chamadas do sistema (*syscalls*).
- **Pilares nativos de segurança do SO:**
  - **Autenticação:** validação de identidade (senhas, biometria).
  - **Permissões:** controle de leitura, escrita e execução por conta/aplicativo.
  - **Isolamento:** separação entre processos e entre kernel/usuário.
  - **Proteção do sistema:** defesa de arquivos e configurações críticas contra alterações não autorizadas.
- **GUI vs. CLI:**
  - **GUI:** útil para inspeção visual rápida (`System Monitor`, gerenciador de arquivos).
  - **CLI:** essencial para precisão, automação, análise de logs e investigação remota via SSH.

---

## 3. Evidências do Inventário (Host de Lab)
Levantamento realizado via *About This Computer* (`System Monitor`) e exploração de diretórios:

| Item | Valor Identificado |
| :--- | :--- |
| **Sistema Operacional** | Ubuntu 24.04.1 LTS (64-bit) / MATE 1.26.2 |
| **Kernel** | `Linux 6.8.0-1016-aws x86_64` |
| **Memória Alocada** | `1.9 GiB` |
| **Processador** | `AMD EPYC 7571 x 2` |
| **Espaço em Disco Livre** | `9.1 GB` |
| **Sistema de Arquivos (`/dev/root`)** | `ext4` |
| **Diretórios de Usuário (`/home`)** | `3` |
| **Artefato Verificado** | `/home/alex/Documents/note.txt` *(conteúdo omitido conforme política do repositório)* |

---

## 4. Mitigação e Boas Práticas Aplicáveis
Ao receber ou auditar uma máquina antiga/desconhecida:
1. **Inventário antes do uso:** verificar versão do SO, kernel, espaço em disco e contas locais existentes antes de conectar a redes sensíveis.
2. **Remoção de contas órfãs:** auditar diretórios em `/home` e desativar/remover usuários antigos sem necessidade de acesso (princípio do menor privilégio).
3. **Atualização e higiene:** aplicar patches de segurança do SO/kernel (ou realizar reinstalação limpa) antes de colocar o equipamento em produção.
