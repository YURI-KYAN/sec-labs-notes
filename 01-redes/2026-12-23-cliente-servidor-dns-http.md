# Noções Básicas de Cliente-Servidor (Client-Server Basics)

> Documentação de estudo prático. Sem flags nem respostas de laboratórios — foco no raciocínio técnico e na mitigação.

## Fonte
- **Plataforma:** TryHackMe (Trilha *Pre Security*)
- **Laboratório ou módulo:** Noções básicas de cliente-servidor (*Client-Server Basics*)
- **Data:** 2026-12-23

## Objetivo
Compreender como funciona a arquitetura cliente-servidor na prática — incluindo o papel de DNS, endereço IP, portas, protocolos e o ciclo de requisição/resposta HTTP — e como esses elementos se relacionam com a superfície de ataque de um ambiente web.

## Ambiente
- Máquina de laboratório autorizada do TryHackMe (`HTTP GET Request Demo`).
- Navegador Firefox com **DevTools** (aba `Network` / `Response` em modo `Raw`).

## O que eu fiz
1. Estudei os componentes do modelo cliente-servidor (cliente, servidor, protocolo, porta, IP e DNS) e o fluxo completo de uma comunicação em rede.
2. Iniciei a máquina do laboratório e acessei a página `HTTP GET Request Demo` com o **DevTools → Network** aberto.
3. Analisei a requisição `GET /` (que resolve para `index.html`) e os recursos carregados em sequência (`style.css` e `script.js`).
4. Inspecionei os campos de **Esquema (Scheme)**, **Anfitrião (Host)**, **Nome do arquivo (Filename)**, **Endereço (Address)** e **Status** (`200 OK` e `404 Not Found`).
5. Abri a aba **Response** em modo **Raw** para visualizar o corpo HTML bruto enviado pelo servidor separado dos cabeçalhos (*Response Headers*).

## O que eu aprendi
- **Fluxo real em rede:** o cliente consulta o **DNS** para descobrir o **endereço IP** do servidor, conecta-se à **porta** do serviço, envia uma requisição seguindo a sintaxe do **protocolo** (ex.: `GET`) e recebe uma resposta composta por cabeçalhos (metadados) e corpo (conteúdo).
- **Portas e multiplexação:** um único servidor consegue expor vários serviços simultaneamente porque cada serviço escuta em uma porta diferente.
- **Erros e leitura de status:** `200 OK` confirma entrega do recurso; `404 Not Found` indica recurso ausente (comum em arquivos como `favicon.ico`).
- **Erro que cometi e como resolvi:** confundi a nomenclatura em inglês do endereço de um servidor; o termo correto é **IP Address** (*Internet Protocol Address*).

## Como mitigar / defender
- **Redução de superfície de ataque:** manter apenas as portas e serviços estritamente necessários em estado `LISTEN` (*hardening* e princípio do menor privilégio).
- **Tratamento de erros:** evitar mensagens de erro detalhadas (*verbose errors*) que exponham versões de servidor, caminhos internos ou *stack traces*.
- **Criptografia em trânsito:** priorizar `HTTPS` em vez de `HTTP` puro para evitar interceptação (*sniffing*) de requisições e credenciais em texto claro.
- **Monitoramento de DNS e serviços internos:** acompanhar consultas DNS anômalas (prevenção a *spoofing* e *tunneling*) e validar se máquinas clientes não estão abrindo portas inesperadas em escuta.

## Referências
- TryHackMe — *Pre Security* / *Client-Server Basics*
- Documentação Firefox DevTools — *Network Monitor*
