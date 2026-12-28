# Fundamentos de Computação em Nuvem (Cloud Computing)

> Documentação de estudo prático. Sem flags nem respostas de laboratórios — foco em arquitetura, responsabilidade compartilhada, custos e mitigação.

## Fonte
- **Plataforma:** TryHackMe (Módulo *Cloud Computing*)
- **Laboratório ou módulo:** Conceitos básicos, modelos de serviço/implantação e provisionamento simulado de instâncias EC2
- **Data:** 2026-12-28

## Objetivo
Compreender a evolução da infraestrutura física para a nuvem, diferenciar modelos de implantação (pública, privada e híbrida) e de serviço (IaaS, PaaS e SaaS), e praticar o provisionamento e controle de custos de máquinas virtuais (EC2) em console simulado.

## Ambiente
- Console simulado *TryHackMe Cloud Console* (interface baseada em AWS EC2).
- Região selecionada no laboratório e tabela de referência de créditos por instância (`t3.micro`, `t3.small`, `m5.large`).

## O que eu fiz
1. Estudei os fundamentos de computação em nuvem e os modelos de implantação (**Pública**, **Privada** e **Híbrida**) e de serviço (**IaaS**, **PaaS** e **SaaS**).
2. Provisionei instâncias EC2 simuladas no modelo **IaaS** (`application-interface` do tipo `t3.micro`, além de `study-machine-1` e `study-machine-2` do tipo `m5.large`).
3. Analisei o impacto operacional e financeiro no painel de **Billing**, testando a parada (`Stop`) de máquinas ociosas para reduzir o consumo estimado de créditos mensais.

## O que eu aprendi
- **Evolução:** a nuvem não substituiu a virtualização — ela se apoia em virtualização, contêineres e automação para entregar infraestrutura sob demanda e em escala global.
- **Modelos de serviço (Responsabilidade Compartilhada):**
  - **IaaS** (*apartamento vazio*): provedor gerencia o hardware físico; usuário controla e protege SO, configurações, rede lógica e aplicação.
  - **PaaS** (*apartamento semimobiliado*): provedor gerencia infraestrutura e SO; usuário foca no código e na aplicação.
  - **SaaS** (*hotel*): provedor gerencia toda a pilha; usuário apenas consome o software (ex.: Gmail, Zoom).
- **Benefícios centrais:** escalabilidade, autoatendimento sob demanda, pagamento por uso (*pay-as-you-go*), alta disponibilidade, acesso global e segurança da infraestrutura pelo provedor.
- **Gestão de instâncias (EC2):** tipos de instância maiores oferecem mais capacidade computacional, mas elevam o custo operacional; instâncias paradas deixam de gerar cobrança de computação no cenário simulado.

## Como mitigar / defender
- **Governança e FinOps:** desligar ou encerrar instâncias de laboratório e desenvolvimento fora do horário de uso para evitar desperdício financeiro e reduzir a superfície de ataque exposta.
- **Responsabilidade compartilhada:** em modelos **IaaS**, aplicar *hardening* no SO, manter patches atualizados e revisar regras de acesso/firewall — a segurança da infraestrutura física do provedor não substitui a proteção do que roda dentro da VM.
- **Menor privilégio e dimensionamento adequado (*right-sizing*):** provisionar o menor tipo de instância necessário para a carga de trabalho e restringir quem pode criar/gerenciar recursos na console.
- **Classificação de dados na escolha da nuvem:** avaliar requisitos de conformidade e sigilo antes de decidir entre nuvem pública, privada ou híbrida.

## Referências
- TryHackMe — *Cloud Computing*
