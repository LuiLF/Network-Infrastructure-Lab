# Laboratório 05 — DHCP e DNS

## Objetivo

Compreender o funcionamento dos protocolos DHCP e DNS, explorando a atribuição automática de configurações de rede, a resolução de nomes e o diagnóstico de falhas nesses serviços.

## Topologia

A rede foi construída utilizando um roteador Cisco 1941, um switch Cisco 2960, dois computadores e um servidor responsável pelos serviços DHCP, DNS e HTTP.

![Topologia da rede](screenshots/topology.png)

| Dispositivo | Endereçamento | Função |
|---|---|---|
| Router0 | 192.168.1.1/24 | Gateway padrão |
| Server0 | 192.168.1.2/24 | DHCP, DNS e HTTP |
| PC0 | DHCP | Cliente |
| PC1 | DHCP | Cliente |

## Implementação

- Configuração da interface do roteador via CLI.
- Configuração estática do endereço IPv4 do servidor.
- Configuração do serviço DHCP e do intervalo de concessões.
- Análise das mensagens do processo DORA.
- Testes de liberação e renovação de concessões DHCP.
- Configuração do serviço DNS e de um registro do tipo A.
- Análise das consultas e respostas DNS.
- Testes de acesso HTTP.
- Simulação, diagnóstico e correção de falhas nos serviços DHCP e DNS.

## Resultados

### Configuração do DHCP

O servidor foi configurado para distribuir automaticamente os seguintes parâmetros:

| Parâmetro | Configuração |
|---|---|
| Pool | serverPool |
| Intervalo IPv4 | 192.168.1.10 – 192.168.1.100 |
| Máscara | 255.255.255.0 |
| Gateway padrão | 192.168.1.1 |
| Servidor DNS | 192.168.1.2 |
| Endereços disponíveis | 91 |

### Análise do processo DORA

O modo Simulation permitiu observar as quatro etapas da negociação DHCP.

| Mensagem | Função | Portas UDP |
|---|---|---|
| Discover | Descoberta de servidores DHCP | 68 → 67 |
| Offer | Oferta de configuração | 67 → 68 |
| Request | Solicitação da concessão | 68 → 67 |
| ACK | Confirmação da concessão | 67 → 68 |

**DHCP Discover**

![DHCP Discover](screenshots/dhcp-discover.png)

**DHCP Offer**

![DHCP Offer](screenshots/dhcp-offer.png)

**DHCP Request**

![DHCP Request](screenshots/dhcp-request.png)

**DHCP ACK**

![DHCP ACK](screenshots/dhcp-ack.png)

Durante a configuração inicial, foi identificado que o pool padrão do Packet Tracer estava fornecendo parâmetros diferentes daqueles planejados. O problema foi corrigido por meio da configuração do `serverPool`.

Por esse motivo, o endereço apresentado na captura do DHCP ACK pertence ao intervalo utilizado antes da correção.

Após o ajuste, os computadores receberam corretamente suas configurações de rede.

![Configuração recebida pelo cliente DHCP](screenshots/dhcp-client-config.png)

### Indisponibilidade do DHCP

O serviço DHCP foi temporariamente desativado para investigar seu impacto nos computadores.

O PC0, após liberar sua concessão utilizando `ipconfig /release`, não conseguiu obter uma nova configuração e recebeu um endereço APIPA (`169.254.27.91/16`).

O PC1, que ainda possuía uma concessão válida, permaneceu capaz de se comunicar com o servidor.

Após a reativação do serviço, o comando `ipconfig /renew` permitiu restabelecer a configuração do PC0.

### Resolução de nomes

O servidor DNS foi configurado com o seguinte registro:

| Nome | Tipo | Endereço IPv4 |
|---|---|---|
| lab.test | A | 192.168.1.2 |

A análise no modo Simulation permitiu identificar as portas UDP, o identificador da transação, o nome consultado e o endereço IPv4 retornado.

![Consulta DNS](screenshots/dns-query.png)

![Resposta DNS](screenshots/dns-response.png)

Após a resolução do nome, foi possível acessar a página hospedada no servidor HTTP.

![Acesso HTTP pelo domínio](screenshots/http-access.png)

### Troubleshooting de DNS

O serviço DNS foi temporariamente desativado, mantendo os serviços DHCP e HTTP operacionais.

A conectividade IP permaneceu funcional, mas a resolução de nomes apresentou falhas.

![Falha na consulta DNS](screenshots/dns-lookup-failure.png)

O acesso à página web utilizando diretamente o endereço IP continuou funcionando.

![Acesso HTTP pelo endereço IP](screenshots/http-access-by-ip.png)

Entretanto, o acesso utilizando o nome de domínio falhou.

![Falha de acesso pelo domínio](screenshots/http-access-by-name-failure.png)

Após a reativação do serviço DNS, a resolução de nomes e o acesso pelo domínio foram restabelecidos.

## Aprendizado

Este laboratório permitiu compreender como o DHCP automatiza a configuração dos dispositivos e como o DNS realiza a resolução de nomes.

A análise das mensagens dos protocolos também possibilitou compreender a utilização das portas de transporte, incluindo portas efêmeras, e a comunicação entre diferentes serviços hospedados no mesmo servidor.

Os experimentos de troubleshooting demonstraram que a indisponibilidade do DHCP não interrompe necessariamente a comunicação de dispositivos com concessões válidas, assim como uma falha de DNS não representa necessariamente uma falha de conectividade IP.

Também foram praticados comandos de diagnóstico e recuperação de configurações de rede.

## Conceitos estudados

- DHCP e DHCP Pool
- Processo DORA
- Concessões DHCP
- APIPA
- DNS e registros do tipo A
- Portas TCP e UDP
- Portas efêmeras
- Resolução de nomes
- HTTP
- Troubleshooting de redes
