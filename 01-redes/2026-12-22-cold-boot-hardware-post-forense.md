# Cold Boot — Hardware, POST e Recuperação Forense (Caso CB-0047)

> Documentação de estudo prático. Sem flags nem respostas de laboratórios — foco no raciocínio técnico e na mitigação.

## Fonte
- **Plataforma:** TryHackMe (Trilha *Pre Security*)
- **Laboratório ou módulo:** Cold Boot (`CB-0047`)
- **Data:** 2026-12-22

## Objetivo
Compreender os fundamentos de hardware de um computador, o processo de inicialização (*boot* e `POST`) e como esses conhecimentos apoiam o diagnóstico técnico e a preservação de evidências em um cenário de recuperação forense.

## Ambiente
- Ambiente de laboratório autorizado do TryHackMe (*Pre Security* — caso `CB-0047`).
- Inspeção guiada de componentes e sequência de inicialização do sistema.

## O que eu fiz
1. Analisei os componentes essenciais de hardware envolvidos na inicialização do sistema (placa-mãe, CPU, memória RAM, armazenamento e fonte de alimentação).
2. Acompanhei o fluxo de energia e o teste automático de inicialização (**POST** — *Power-On Self-Test*) executado pelo firmware (BIOS/UEFI).
3. Identifiquei a função de cada componente na retenção de dados (volátil vs. não volátil) para fins de diagnóstico e recuperação forense.
4. Organizei as anotações diferenciando falhas físicas/de inicialização de eventos relevantes para resposta a incidentes.

## O que eu aprendi
- **Fluxo de boot e POST:** antes de carregar o sistema operacional, o firmware testa os componentes críticos de hardware; falhas nessa etapa impedem a inicialização normal e ajudam a isolar rapidamente a origem do problema.
- **Memória volátil vs. não volátil:** dados na **RAM** são perdidos quando a energia é cortada (relevante para análise em memória e aquisição forense ao vivo), enquanto dispositivos de **armazenamento** preservam dados após o desligamento.
- **Importância em cibersegurança:** entender como o hardware inicia e armazena informações é a base para lidar com incidentes físicos, análise forense de discos e segurança de firmware (BIOS/UEFI).

## Como mitigar / defender
- **Ordem de volatilidade em incidentes:** ao investigar uma máquina comprometida, priorizar a coleta de dados mais voláteis (como RAM e conexões ativas) antes de desligar ou reiniciar o equipamento.
- **Hardening de firmware:** proteger o acesso à BIOS/UEFI com senha administrativa, desabilitar opções de boot desnecessárias (ex.: USB/rede não autorizados) e manter **Secure Boot** ativo.
- **Criptografia de disco:** usar criptografia completa de disco (ex.: BitLocker / LUKS) para proteger dados em repouso em caso de acesso físico indevido ou furto.
- **Segurança física:** restringir acesso físico a equipamentos críticos e registrar qualquer intervenção de hardware.

## Referências
- TryHackMe — *Pre Security* / *Cold Boot* (`CB-0047`)
