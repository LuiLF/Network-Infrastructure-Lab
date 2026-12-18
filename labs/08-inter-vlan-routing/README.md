# Laboratório 08 - Inter-VLAN Routing

## Objetivo

Compreender o funcionamento das subinterfaces e do roteamento entre VLANs utilizando a técnica Router-on-a-Stick.

## Topologia

A topologia do laboratório 07 foi reutilizada, acrescentando um roteador Cisco 1941 conectado ao Switch0 por meio de um enlace trunk 802.1Q.

![Topologia da rede](screenshots/topology.png)

| Dispositivo | Endereço IPv4 | VLAN | Gateway |
|---|---|---|---|
| PC0 | 192.168.10.10/24 | 10 | 192.168.10.1 |
| PC1 | 192.168.20.10/24 | 20 | 192.168.20.1 |
| PC2 | 192.168.10.20/24 | 10 | 192.168.10.1 |
| PC3 | 192.168.20.20/24 | 20 | 192.168.20.1 |

## Implementação

- Adição do roteador à topologia do laboratório anterior.
- Configuração da interface GigabitEthernet0/2 do Switch0 em modo trunk.
- Ativação da interface física GigabitEthernet0/0 do roteador.
- Criação e configuração de duas subinterfaces.
- Associação das subinterfaces às respectivas VLANs utilizando 802.1Q.
- Configuração dos gateways padrão nos computadores.
- Análise da tabela de roteamento.
- Testes de conectividade entre VLANs.
- Simulação, diagnóstico e correção de uma falha de roteamento.

## Resultados

### Configuração das subinterfaces

Foram criadas duas subinterfaces lógicas na interface física GigabitEthernet0/0 do roteador.

| Subinterface | Encapsulamento | Endereço IPv4 |
|---|---|---|
| Gi0/0.10 | dot1Q 10 | 192.168.10.1/24 |
| Gi0/0.20 | dot1Q 20 | 192.168.20.1/24 |

![Subinterfaces do roteador](screenshots/router-subinterfaces.png)

Cada subinterface foi associada a uma VLAN e configurada com o endereço IPv4 utilizado como gateway padrão daquela rede.

### Tabela de roteamento

A configuração das subinterfaces permitiu ao roteador reconhecer automaticamente as duas redes.

![Tabela de roteamento](screenshots/routing-table.png)

Foram identificados dois tipos de rota:

- **C (Connected):** redes diretamente conectadas ao roteador.
- **L (Local):** endereços IPv4 pertencentes ao próprio roteador.

Não foi necessário configurar rotas estáticas, pois ambas as redes estavam diretamente conectadas.

### Testes de conectividade

| Origem | Destino | Resultado | TTL |
|---|---|---|---|
| PC0 | Gateway | Sucesso | 255 |
| PC0 | PC2 | Sucesso | 128 |
| PC0 | PC3 | Sucesso | 127 |

![Testes de conectividade](screenshots/connectivity-tests.png)

A comunicação entre computadores de VLANs distintas foi estabelecida após a configuração do roteamento.

A diferença no TTL das respostas permitiu identificar a participação do roteador na comunicação entre as sub-redes.

### Análise do encaminhamento de pacotes

O modo Simulation permitiu acompanhar um pacote ICMP enviado pelo PC0 ao PC3.

![PDU de entrada no roteador](screenshots/router-inbound-pdu.png)

![PDU de saída do roteador](screenshots/router-outbound-pdu.png)

Durante o roteamento, os endereços MAC foram alterados, os endereços IPv4 de origem e destino permaneceram iguais e o TTL foi decrementado de 128 para 127.

O encapsulamento 802.1Q permite identificar as VLANs de entrada e saída pelo mesmo enlace físico.

### Troubleshooting de subinterfaces

A subinterface GigabitEthernet0/0.20 foi temporariamente desativada para investigar seu impacto na comunicação.

![Tabela de roteamento durante a falha](screenshots/routing-table-failure.png)

As rotas locais e conectadas associadas à VLAN 20 foram removidas da tabela de roteamento.

![Falha de roteamento](screenshots/routing-failure.png)

A comunicação dentro das VLANs permaneceu funcional, mas o roteamento entre elas foi interrompido.

Após a reativação da subinterface, as rotas e a conectividade foram restabelecidas.

![Conectividade restabelecida](screenshots/routing-restored.png)

## Aprendizado

Este laboratório permitiu compreender como múltiplas subinterfaces podem compartilhar uma única interface física, possibilitando o roteamento entre VLANs por meio do padrão 802.1Q.

Também foi possível compreender a dependência das subinterfaces em relação à interface física e distinguir falhas de switching de falhas de roteamento.

A reutilização da topologia anterior demonstrou como uma infraestrutura de rede segmentada pode evoluir para permitir a comunicação entre diferentes sub-redes.

## Conceitos estudados

- Inter-VLAN Routing
- Router-on-a-Stick
- Subinterfaces
- VLAN ID (VID)
- IEEE 802.1Q
- Gateway padrão
- Rotas locais e conectadas
- TTL
- Troubleshooting de roteamento
