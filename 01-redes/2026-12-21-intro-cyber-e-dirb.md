# Introdução à Cibersegurança (Intro to Cyber Security)

> Documentação de estudo prático. Sem flags nem respostas de laboratórios — foco no raciocínio técnico e na mitigação.

## Fonte
- **Plataforma:** TryHackMe (Trilha *Intro to Cyber Security*)
- **Laboratório ou módulo:** Segurança Ofensiva vs. Defensiva (*Offensive / Defensive Security*)
- **Data:** 2026-12-21

## Objetivo
Compreender a diferença entre atuação ofensiva (*Red Team*) e defensiva (*Blue Team*), e praticar o conceito básico de enumeração de diretórios em aplicações web utilizando a ferramenta `dirb`.

## Ambiente
- Ambiente de laboratório autorizado do TryHackMe (*AttackBox* / VPN).
- Ferramenta de linha de comando: `dirb`.

## O que eu fiz
1. Estudei os fundamentos de **Segurança Ofensiva** (simulação de ataques para encontrar falhas antes de criminosos) e **Segurança Defensiva** (monitoramento, detecção, resposta a incidentes e proteção de ativos).
2. Utilize o `dirb` contra uma aplicação web de laboratório para identificar diretórios e rotas ocultas a partir de uma *wordlist*.
3. Analisei os códigos de resposta HTTP retornados durante a enumeração para diferenciar recursos acessíveis de caminhos inexistentes.

## O que eu aprendi
- **Segurança Ofensiva (*Red Team*):** foca em pensar como um invasor para mapear a superfície de ataque, descobrir vulnerabilidades e testar a eficácia das defesas.
- **Segurança Defensiva (*Blue Team*):** foca em visibilidade (logs, alertas, SIEM), hardening, controle de acesso e resposta rápida a incidentes.
- **Enumeração com `dirb`:** a descoberta de diretórios funciona enviando requisições baseadas em uma lista de palavras (*wordlist*) e observando o comportamento do servidor — mostrando por que "segurança por obscuridade" (apenas esconder uma URL sem autenticação) não funciona.

## Como mitigar / defender
- **Autenticação e autorização:** nunca confiar em URLs "secretas" ou painéis administrativos ocultos sem controle de acesso adequado.
- **Menor privilégio e exposição mínima:** remover arquivos, diretórios de teste e páginas desnecessárias do ambiente de produção.
- **Monitoramento e *rate limiting*:** configurar WAF/logs para detectar varreduras automatizadas (múltiplas requisições `404` em sequência vindas do mesmo IP) e limitar a taxa de requisições.
- **Cabeçalhos e mensagens genéricas:** evitar expor informações internas de servidor ou listagem automática de diretórios (*directory listing*)..

## Referências
- TryHackMe — *Intro to Cyber Security*
