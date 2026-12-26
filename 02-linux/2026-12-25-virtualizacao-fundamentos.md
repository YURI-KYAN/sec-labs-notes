# Fundamentos de Virtualização (Virtualization)

> Documentação de estudo prático. Sem flags nem respostas de laboratórios — foco no raciocínio técnico e na mitigação.

## Fonte
- **Plataforma:** TryHackMe (Trilha *Pre Security*)
- **Laboratório ou módulo:** Virtualização (*Virtualization*)
- **Data:** 2026-12-25

## Objetivo
Compreender por que a virtualização substituiu o modelo antigo de servidores físicos dedicados, diferenciar hipervisores Tipo 1 e Tipo 2, entender o papel de contêineres e praticar o gerenciamento básico de máquinas virtuais (VMs) e hosts físicos.

## Ambiente
- Ambiente de laboratório autorizado do TryHackMe (*Pre Security*).
- Simulador **Virtualization Manager** (cenário *AutoGalo*).

## O que eu fiz
1. Analisei as limitações do modelo tradicional *"Um servidor = um aplicativo"* (alto custo, baixa utilização de 5–20%, implantação lenta e dificuldade de escalar).
2. Comparei hipervisores **Tipo 1** (*bare-metal*) e **Tipo 2** (*hosted*), além da diferença entre VMs e contêineres (como Docker).
3. No **Virtualization Manager**, investiguei a falha de e-mail na VM `Mail-SERVER` (que estava em estado de erro) e a reiniciei para restabelecer o serviço.
4. Provisionei uma nova VM (`Marketing-VM` com 4 cores, 8 GB de RAM e 100 GB de disco) e analisei a saúde e a capacidade dos hosts físicos (`HV-PROD-01`, `HV-PROD-02` e `HV-BACKUP-01`).

## O que eu aprendi
- **Analogia do edifício:** o servidor físico é o prédio, as VMs são os apartamentos independentes, os aplicativos/sistemas são os inquilinos, o hipervisor é o gerente do edifício e os contêineres são os quartos leves dentro do apartamento (compartilhando o *kernel* do host).
- **Hipervisor Tipo 1 vs. Tipo 2:**
  - **Tipo 1 (*bare-metal*):** roda direto no hardware — ideal para produção, bancos de dados e data centers.
  - **Tipo 2 (*hosted*):** roda sobre um SO existente (ex.: VirtualBox, VMware Workstation) — ideal para estudos, testes de software, Kali Linux e análise de arquivos suspeitos.
- **Gestão de capacidade:** no cenário prático, o host `HV-PROD-02` estava sobrecarregado (98% CPU, 90% RAM, 95% armazenamento com 8 VMs), enquanto o `HV-BACKUP-01` estava desconectado — mostrando a importância do monitoramento contínuo de infraestrutura.

## Como mitigar / defender
- **Isolamento em testes de malware:** ao analisar arquivos maliciosos em VMs, isolar a rede da máquina convidada e, se possível, usar sistemas operacionais diferentes entre *host* e *guest*.
- **Atualizações:** manter hipervisores, ferramentas de virtualização e o *kernel* do host sempre atualizados (prevenindo riscos como *VM escape* e *container escape*).
- **Monitoramento e alta disponibilidade:** acompanhar o uso de CPU, memória e disco dos hosts físicos para evitar gargalos e garantir redundância caso um host fique desconectado.
- **Menor privilégio:** restringir o acesso administrativo ao painel de gerenciamento das VMs e utilizar *snapshots* e backups regulares.

## Referências
- TryHackMe — *Pre Security* / *Virtualization*
