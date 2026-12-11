# Laboratório 04 — Gateway e Roteamento

## Objetivo

Compreender como dispositivos pertencentes a sub-redes diferentes conseguem se comunicar por meio de um roteador, explorando o gateway padrão, a tabela de roteamento e o encaminhamento de pacotes IPv4.

## Topologia

A rede foi construída utilizando um roteador Cisco 1941, dois switches Cisco 2960 e dois computadores distribuídos em sub-redes distintas.

![Topologia da rede](screenshots/topology.png)

| Dispositivo | Interface | Endereço IPv4 | Gateway |
|---|---|---|---|
| PC0 | Fa0 | 192.168.1.10/24 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.2.10/24 | 192.168.2.1 |
| Router0 | Gi0/0 | 192.168.1.1/24 | — |
| Router0 | Gi0/1 | 192.168.2.1/24 | — |

## Implementação

- Configuração do endereçamento IPv4 e do gateway padrão dos computadores.
- Configuração e habilitação das interfaces do roteador utilizando a CLI do Cisco IOS.
- Análise das rotas conectadas e locais.
- Testes de conectividade entre sub-redes.
- Verificação da tabela ARP do roteador.
- Análise do encaminhamento de pacotes no modo Simulation.
- Simulação, diagnóstico e correção de falhas de conectividade.

## Resultados

### Configuração do roteador

As interfaces GigabitEthernet0/0 e GigabitEthernet0/1 foram configuradas manualmente e habilitadas por meio da CLI.

![Interfaces do roteador](screenshots/router-interfaces.png)

Após a habilitação das interfaces, o roteador adicionou automaticamente as rotas conectadas (C) e locais (L) à sua tabela de roteamento.

![Tabela de roteamento](screenshots/routing-table.png)

### Comunicação entre sub-redes

A configuração dos gateways padrão permitiu estabelecer comunicação entre os computadores de sub-redes distintas.

![Teste de conectividade entre sub-redes](screenshots/inter-network-ping.png)

A tabela ARP do roteador demonstrou o aprendizado dos endereços MAC dos computadores conectados às respectivas redes.

![Tabela ARP do roteador](screenshots/router-arp-table.png)

### Análise do encaminhamento de pacotes

A utilização do modo Simulation permitiu comparar os cabeçalhos do ICMP Echo Request antes e depois de sua passagem pelo roteador.

**Entrada do roteador:**

![Inbound PDU](screenshots/router-inbound-pdu.png)

**Saída do roteador:**

![Outbound PDU](screenshots/router-outbound-pdu.png)

| Campo | Entrada | Saída |
|---|---|---|
| MAC de origem | 0001.961E.7201 | 000B.BE99.3502 |
| MAC de destino | 000B.BE99.3501 | 0002.1658.4AA8 |
| IPv4 de origem | 192.168.1.10 | 192.168.1.10 |
| IPv4 de destino | 192.168.2.10 | 192.168.2.10 |
| TTL | 128 | 127 |

Foi possível observar a alteração dos endereços MAC durante o reencapsulamento Ethernet, a preservação dos endereços IPv4 de origem e destino e o decremento do TTL.

### Troubleshooting

#### Ausência do gateway padrão

O gateway padrão do PC0 foi removido temporariamente para investigar seu impacto na conectividade.

A comunicação com a interface local do roteador permaneceu funcional, enquanto os testes destinados à outra sub-rede apresentaram falhas.

![Falha por ausência do gateway](screenshots/missing-gateway.png)

A conectividade foi restabelecida após a restauração do gateway padrão.

#### Interface do roteador desativada

A interface GigabitEthernet0/1 foi desativada administrativamente, provocando a remoção das rotas associadas à segunda sub-rede.

![Tabela de roteamento após desativação da interface](screenshots/routing-table-down.png)

Durante os testes, o roteador retornou mensagens ICMP de destino inalcançável.

![Destino inalcançável](screenshots/destination-unreachable.png)

Após a reabilitação da interface, as rotas foram adicionadas novamente e a comunicação foi restabelecida.

## Aprendizado

Este laboratório permitiu compreender o papel do gateway padrão na comunicação entre sub-redes, o funcionamento da tabela de roteamento e a utilização do protocolo ARP pelo roteador.

Também foi possível compreender como os endereços MAC são alterados durante o roteamento, enquanto os endereços IPv4 de origem e destino permanecem os mesmos neste cenário.

Os experimentos de troubleshooting demonstraram que falhas de conectividade podem estar relacionadas tanto à configuração do computador quanto às interfaces e à tabela de roteamento do roteador.

## Conceitos estudados

- Gateway padrão
- Roteamento IPv4
- Rotas conectadas e locais
- Próximo salto
- Configuração de interfaces via Cisco IOS
- ARP no roteador
- Reencapsulamento Ethernet
- TTL
- ICMP
- Troubleshooting de redes
