# Laboratório 09 - Static Routing

## Objetivo

Compreender o funcionamento do roteamento estático, configurando rotas para redes remotas e analisando a importância dos caminhos de ida e retorno.

## Topologia

A topologia do laboratório 08 foi ampliada com a adição de um roteador Cisco 1941, um switch Cisco 2960 e um computador.

![Topologia da rede](screenshots/topology.png)

| Rede | Prefixo | Função |
|---|---|---|
| 192.168.10.0 | /24 | VLAN 10 |
| 192.168.20.0 | /24 | VLAN 20 |
| 192.168.30.0 | /24 | LAN remota |
| 10.0.0.0 | /30 | Rede de trânsito entre roteadores |

| Dispositivo | Interface | Endereço IPv4 |
|---|---|---|
| Router0 | Gi0/0.10 | 192.168.10.1/24 |
| Router0 | Gi0/0.20 | 192.168.20.1/24 |
| Router0 | Gi0/1 | 10.0.0.1/30 |
| Router1 | Gi0/0 | 10.0.0.2/30 |
| Router1 | Gi0/1 | 192.168.30.1/24 |

## Implementação

- Ampliação da topologia do laboratório anterior.
- Configuração de uma rede de trânsito utilizando uma sub-rede /30.
- Configuração do endereçamento IPv4 e do gateway do PC4.
- Análise das rotas diretamente conectadas.
- Configuração de rotas estáticas nos dois roteadores.
- Diagnóstico de falhas no caminho de retorno.
- Testes de conectividade entre redes remotas.
- Verificação do caminho dos pacotes utilizando `tracert`.

## Resultados

### Redes diretamente conectadas

Inicialmente, cada roteador conhecia apenas suas redes diretamente conectadas.

| Router0 | Router1 |
|---|---|
| 192.168.10.0/24 | 192.168.30.0/24 |
| 192.168.20.0/24 | 10.0.0.0/30 |
| 10.0.0.0/30 | |

A tentativa de comunicação entre PC0 e PC4 apresentou falhas antes da configuração das rotas estáticas.

![Conectividade antes do roteamento](screenshots/connectivity-before-routing.png)

### Configuração das rotas estáticas

Foram configuradas rotas estáticas indicando as redes de destino, suas máscaras e os respectivos próximos saltos.

| Roteador | Rede de destino | Next hop |
|---|---|---|
| Router0 | 192.168.30.0/24 | 10.0.0.2 |
| Router1 | 192.168.10.0/24 | 10.0.0.1 |
| Router1 | 192.168.20.0/24 | 10.0.0.1 |

**Tabela de roteamento do Router0**

![Tabela de roteamento do Router0](screenshots/router0-routing-table.png)

**Tabela de roteamento do Router1**

![Tabela de roteamento do Router1](screenshots/router1-routing-table.png)

As rotas estáticas foram identificadas pelo código `S` na tabela de roteamento.

### Troubleshooting do caminho de retorno

Inicialmente, apenas a rota estática do Router0 foi configurada, permitindo investigar separadamente os caminhos de ida e retorno.

Durante os testes, foi identificada a ausência do gateway padrão do PC4. O computador recebia o ICMP Echo Request, mas não conseguia encaminhar sua resposta para outra sub-rede.

Após a correção do gateway, foi possível observar que o Echo Reply chegava ao Router1, mas não podia ser encaminhado por ausência de uma rota de retorno.

![Ausência de rota de retorno](screenshots/missing-return-route.png)

O problema foi solucionado com a configuração das rotas estáticas no Router1.

### Testes de conectividade

Após a configuração completa, foram realizados novos testes.

| Origem | Destino | Perda de pacotes | TTL |
|---|---|---|---|
| PC4 | PC0 | 0% | 126 |
| PC4 | PC1 | 0% | 126 |

![Conectividade após o roteamento](screenshots/connectivity-after-routing.png)

O TTL de 126 confirmou a passagem dos pacotes por dois roteadores, considerando o valor inicial de 128.

### Análise do traceroute

O comando `tracert 192.168.10.10` foi executado no PC4 para identificar o caminho até o PC0.

| Salto | Endereço IPv4 | Dispositivo |
|---|---|---|
| 1 | 192.168.30.1 | Router1 |
| 2 | 10.0.0.1 | Router0 |
| 3 | 192.168.10.10 | PC0 |

![Análise do traceroute](screenshots/traceroute.png)

## Aprendizado

Este laboratório permitiu compreender a configuração de rotas estáticas e a diferença entre a rede de destino e o próximo salto.

Os experimentos demonstraram a importância da existência de rotas de ida e retorno para estabelecer uma comunicação bidirecional.

Também foi possível praticar o diagnóstico de falhas de gateway e roteamento, utilizando tabelas de roteamento, ping, traceroute e a análise de pacotes no modo Simulation.

## Conceitos estudados

- Roteamento estático
- Next hop
- Redes de trânsito
- Sub-redes /30
- Caminhos de ida e retorno
- Rota padrão
- Routing loops
- Traceroute
- ICMP Destination Unreachable
- Troubleshooting de roteamento
