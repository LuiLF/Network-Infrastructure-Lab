# Laboratório 07 - VLAN Trunking

## Objetivo

Compreender o funcionamento do trunking e do padrão 802.1Q, permitindo a comunicação entre dispositivos de uma mesma VLAN distribuídos entre diferentes switches.

## Topologia

A rede foi construída utilizando dois switches Cisco 2960 e quatro computadores, distribuídos entre duas VLANs.

![Topologia da rede](screenshots/topology.png)

| Dispositivo | Endereço IPv4 | VLAN |
|---|---|---|
| PC0 | 192.168.10.10/24 | 10 - FINANCEIRO |
| PC1 | 192.168.20.10/24 | 20 - ADMINISTRATIVO |
| PC2 | 192.168.10.20/24 | 10 - FINANCEIRO |
| PC3 | 192.168.20.20/24 | 20 - ADMINISTRATIVO |

## Implementação

- Configuração estática dos endereços IPv4.
- Criação das VLANs 10 e 20 nos dois switches.
- Associação das interfaces FastEthernet às respectivas VLANs em modo access.
- Configuração das interfaces GigabitEthernet0/1 em modo trunk.
- Testes de conectividade entre os computadores.
- Análise da tabela de endereços MAC.
- Análise de quadros 802.1Q no modo Simulation.
- Simulação, diagnóstico e correção de uma falha de VLAN.

## Resultados

### Configuração do trunk

As interfaces GigabitEthernet0/1 dos dois switches foram configuradas em modo trunk, permitindo o transporte de tráfego de múltiplas VLANs pelo mesmo enlace físico.

![Configuração do trunk](screenshots/trunk-configuration.png)

O comando `show interfaces trunk` permitiu verificar o estado do enlace, a utilização do padrão 802.1Q e as VLANs permitidas e ativas.

### Testes de conectividade

| Origem | Destino | Resultado |
|---|---|---|
| PC0 | PC2 | Sucesso |
| PC1 | PC3 | Sucesso |
| PC0 | PC3 | Falha |

![Conectividade da VLAN 10](screenshots/vlan10-connectivity.png)

![Conectividade da VLAN 20](screenshots/vlan20-connectivity.png)

Os computadores pertencentes à mesma VLAN e sub-rede conseguiram se comunicar mesmo estando conectados a switches diferentes.

A comunicação entre PC0 e PC3 não ocorreu, pois pertenciam a VLANs e sub-redes distintas, sem roteamento configurado.

### Aprendizado de endereços MAC

A consulta à tabela MAC demonstrou que uma mesma interface física em modo trunk pode possuir entradas associadas a diferentes VLANs.

![Tabela de endereços MAC](screenshots/mac-address-table.png)

O switch utiliza o endereço MAC e a VLAN para determinar o encaminhamento dos quadros.

### Análise de quadros 802.1Q

O modo Simulation permitiu acompanhar um ARP Request enviado pelo PC0 ao PC2 através do trunk.

Na entrada do Switch1, o quadro apresentava o cabeçalho Ethernet 802.1Q.

![ARP Request no trunk](screenshots/trunk-arp-request.png)

Na saída pela porta access, a tag foi removida e o quadro foi encaminhado ao PC2.

![ARP Request na porta access](screenshots/access-arp-request.png)

O endereço MAC de broadcast permaneceu inalterado durante o encaminhamento, mas sua distribuição ficou restrita à VLAN 10.

### Troubleshooting de VLAN

Os switches foram configurados em modo VTP transparent para evitar a sincronização automática das VLANs durante o experimento.

A VLAN 20 foi temporariamente removida do Switch1 para verificar seu impacto na comunicação.

![VLAN ausente no trunk](screenshots/trunk-missing-vlan.png)

O trunk permaneceu operacional e a VLAN 10 continuou funcionando. Entretanto, a VLAN 20 deixou de aparecer entre as VLANs permitidas e ativas no Switch1.

![Falha de conectividade](screenshots/vlan20-connectivity-failure.png)

Após recriar a VLAN 20, a comunicação entre PC1 e PC3 foi restabelecida.

![Conectividade restabelecida](screenshots/vlan20-connectivity-restored.png)

## Aprendizado

Este laboratório permitiu compreender como o trunk transporta tráfego de diferentes VLANs pelo mesmo enlace físico, preservando a segmentação da rede.

Também foi possível observar a identificação das VLANs por meio do padrão 802.1Q e compreender como os switches associam endereços MAC às respectivas VLANs.

O experimento de troubleshooting demonstrou que um trunk operacional não garante a disponibilidade de todas as VLANs, sendo necessário verificar suas configurações nos switches envolvidos.

## Conceitos estudados

- Portas access e trunk
- Padrão IEEE 802.1Q
- VLAN nativa
- VLANs permitidas e ativas
- Tagging e untagging
- Tabela de endereços MAC
- Domínios de broadcast
- Troubleshooting de VLANs
