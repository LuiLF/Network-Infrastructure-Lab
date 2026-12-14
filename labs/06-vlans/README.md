# Laboratório 06 - VLANs

## Objetivo

Compreender o funcionamento das VLANs, explorando a configuração da segmentação lógica de redes, o isolamento dos domínios de broadcast e o diagnóstico de falhas de conectividade relacionadas à associação de interfaces.

## Topologia

A rede foi construída utilizando um switch Cisco 2960 e quatro computadores, distribuídos entre duas VLANs.

![Topologia da rede](screenshots/topology.png)

| Dispositivo | Endereçamento | Interface do switch | VLAN |
|---|---|---|---|
| PC0 | 192.168.1.10/24 | Fa0/1 | 10 |
| PC1 | 192.168.1.20/24 | Fa0/2 | 10 |
| PC2 | 192.168.1.30/24 | Fa0/3 | 20 |
| PC3 | 192.168.1.40/24 | Fa0/4 | 20 |

O mesmo prefixo IPv4 foi utilizado intencionalmente nas duas VLANs para analisar o isolamento na camada 2 independentemente do endereçamento IPv4.

## Implementação

- Configuração estática dos endereços IPv4 dos computadores.
- Criação e identificação das VLANs via CLI.
- Configuração das interfaces do switch no modo access.
- Associação das interfaces às respectivas VLANs.
- Testes de conectividade dentro da mesma VLAN e entre VLANs distintas.
- Análise da tabela MAC do switch.
- Análise do encaminhamento de broadcasts Ethernet.
- Testes com sub-redes distintas dentro da mesma VLAN.
- Simulação, diagnóstico e correção de falhas na associação de interfaces.

## Resultados

### Configuração das VLANs

Foram criadas duas VLANs no switch para representar departamentos distintos.

| VLAN | Nome | Interfaces |
|---|---|---|
| 10 | FINANCEIRO | Fa0/1, Fa0/2 |
| 20 | ADMINISTRATIVO | Fa0/3, Fa0/4 |

O comando `show vlan brief` permitiu verificar a criação das VLANs e a associação das interfaces.

![Configuração das VLANs](screenshots/vlan-configuration.png)

### Testes de conectividade

Foram realizados testes ICMP para verificar os efeitos da segmentação na comunicação entre os computadores.

| Origem | Destino | Perda de pacotes | Resultado |
|---|---|---|---|
| PC0 | PC1 | 0% | Sucesso |
| PC0 | PC2 | 100% | Falha |
| PC2 | PC3 | 0% | Sucesso |
| PC2 | PC1 | 100% | Falha |

**VLAN 10**

![Testes de conectividade da VLAN 10](screenshots/vlan10-connectivity.png)

**VLAN 20**

![Testes de conectividade da VLAN 20](screenshots/vlan20-connectivity.png)

Os resultados demonstraram que dispositivos com endereços pertencentes ao mesmo prefixo IPv4 não conseguem se comunicar diretamente quando estão em VLANs distintas.

### Análise da tabela MAC

O comando `show mac address-table` permitiu observar os endereços MAC aprendidos dinamicamente pelo switch, suas respectivas interfaces e as VLANs às quais estavam associados.

![Tabela MAC do switch](screenshots/vlan-mac-table.png)

### Análise dos domínios de broadcast

Após a limpeza da tabela ARP do PC0, foi realizada uma tentativa de comunicação com o PC2.

A análise no modo Simulation permitiu observar que o ARP Request foi encaminhado somente dentro da VLAN 10, mantendo o endereço MAC de destino `FFFF.FFFF.FFFF`.

![Broadcast Ethernet dentro da VLAN](screenshots/vlan-broadcast.png)

Também foi alterado temporariamente o endereço IPv4 do PC1 para `192.168.2.20/24`, mantendo sua associação à VLAN 10.

O experimento demonstrou que dispositivos pertencentes a sub-redes distintas podem receber broadcasts Ethernet dentro da mesma VLAN, mesmo sem conseguir estabelecer comunicação direta via IPv4.

### Troubleshooting de VLANs

A interface Fa0/2 foi temporariamente associada à VLAN 20 para simular uma falha de configuração.

![Associação incorreta da interface](screenshots/vlan-misconfiguration.png)

A alteração produziu os seguintes resultados:

| Comunicação | Antes da alteração | Após a alteração |
|---|---|---|
| PC0 → PC1 | Sucesso | Falha |
| PC2 → PC1 | Falha | Sucesso |

A falha foi identificada por meio do comando `show vlan brief` e corrigida retornando a interface Fa0/2 à VLAN 10.

## Aprendizado

Este laboratório permitiu compreender como as VLANs realizam a segmentação lógica de uma rede na camada 2 e como o switch gerencia o encaminhamento de quadros dentro desses segmentos.

Os experimentos demonstraram que VLANs e sub-redes são mecanismos distintos e complementares. Enquanto as VLANs delimitam os domínios de broadcast Ethernet, as sub-redes organizam o endereçamento IP e influenciam as decisões de encaminhamento na camada 3.

Também foi possível compreender a diferença entre broadcasts Ethernet e IPv4, assim como a distinção entre receber um quadro e responder à solicitação nele contida.

O experimento de troubleshooting demonstrou que falhas de conectividade podem estar relacionadas à configuração lógica do switch, mesmo quando o endereçamento IP e as conexões físicas estão corretos.

## Conceitos estudados

- VLANs
- Segmentação lógica de redes
- Access Ports
- Domínios de broadcast
- Broadcast Ethernet e IPv4
- Flooding
- Tabela MAC
- ARP
- Relação entre VLANs e sub-redes
- Troubleshooting de redes
