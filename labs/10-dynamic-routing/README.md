# Laboratório 10 - Dynamic Routing (OSPF)

## Objetivo

Compreender o funcionamento do roteamento dinâmico utilizando OSPF, analisando o aprendizado automático de rotas, a formação de vizinhança, a redundância de enlaces e a convergência após falhas.

## Topologia

A topologia do laboratório 09 foi ampliada com a adição de um terceiro roteador Cisco 1941 e módulos HWIC-2T, permitindo a criação de um caminho alternativo por meio de interfaces seriais.

![Topologia da rede](screenshots/topology.png)

| Rede | Prefixo | Função |
|---|---|---|
| 192.168.10.0 | /24 | VLAN 10 |
| 192.168.20.0 | /24 | VLAN 20 |
| 192.168.30.0 | /24 | LAN remota |
| 10.0.0.0 | /30 | Trânsito entre Router0 e Router1 |
| 10.0.0.4 | /30 | Trânsito entre Router0 e Router2 |
| 10.0.0.8 | /30 | Trânsito entre Router2 e Router1 |

## Implementação

- Remoção das rotas estáticas do laboratório anterior.
- Configuração do protocolo OSPF.
- Análise das tabelas de roteamento e das adjacências.
- Instalação de módulos HWIC-2T nos roteadores.
- Configuração de interfaces seriais e novas redes de trânsito.
- Implementação de um caminho redundante.
- Simulação de falhas e análise da convergência.
- Validação da conectividade utilizando ping e traceroute.

## Resultados

### Configuração do OSPF

O OSPF foi configurado nos três roteadores utilizando o Process ID 1 e a Area 0.

As interfaces participantes foram selecionadas utilizando endereços de rede e wildcard masks.

| Roteador | Redes incluídas no OSPF |
|---|---|
| Router0 | 192.168.10.0/24, 192.168.20.0/24, 10.0.0.0/30, 10.0.0.4/30 |
| Router1 | 192.168.30.0/24, 10.0.0.0/30, 10.0.0.8/30 |
| Router2 | 10.0.0.4/30, 10.0.0.8/30 |

### Formação de vizinhança

O comando `show ip ospf neighbor` permitiu verificar a formação das adjacências entre os roteadores.

Os três roteadores estabeleceram adjacências em estado FULL.

Também foram observadas as diferenças entre os enlaces Ethernet, com eleição de DR e BDR, e os enlaces seriais ponto a ponto, nos quais essa eleição não é necessária.

![Vizinhança OSPF](screenshots/ospf-neighbors.png)

### Aprendizado dinâmico de rotas

Após a remoção das rotas estáticas, os roteadores passaram a aprender automaticamente as redes remotas por meio do OSPF.

As rotas aprendidas foram identificadas pelo código `O` e apresentaram distância administrativa de 110.

![Tabela de roteamento OSPF](screenshots/ospf-routing-table.png)

### Expansão da topologia e interfaces seriais

Foram instalados módulos HWIC-2T para disponibilizar interfaces seriais e estabelecer um caminho alternativo entre os roteadores.

| Dispositivo | Interface | Endereço IPv4 |
|---|---|---|
| Router0 | Se0/1/0 | 10.0.0.5/30 |
| Router2 | Se0/1/0 | 10.0.0.6/30 |
| Router2 | Se0/1/1 | 10.0.0.9/30 |
| Router1 | Se0/1/0 | 10.0.0.10/30 |

Os lados DCE e DTE foram identificados utilizando o comando `show controllers serial`.

Os lados DCE apresentaram clock rate de 2.000.000 bps.

![Interfaces seriais](screenshots/serial-interfaces.png)

### Redundância e convergência

Inicialmente, foi simulada uma falha no enlace entre os dois roteadores, antes da implementação do caminho redundante.

A perda da adjacência resultou na remoção das rotas OSPF para as redes remotas.

![Falha sem redundância](screenshots/ospf-link-failure.png)

Após a adição do Router2, o OSPF passou a possuir um caminho alternativo.

O enlace principal foi desativado novamente para analisar a capacidade de recuperação da conectividade.

![Tabela de roteamento após a falha](screenshots/ospf-routing-after-failure.png)

| Indicador | Caminho principal | Caminho alternativo |
|---|---|---|
| Caminho | Router1 → Router0 | Router1 → Router2 → Router0 |
| Next hop | 10.0.0.1 | 10.0.0.9 |
| Custo OSPF | 2 | 129 |
| TTL esperado da resposta ICMP | 126 | 125 |

**Traceroute antes da falha:**

![Traceroute antes da falha](screenshots/traceroute-before-failure.png)

**Traceroute após a convergência:**

![Traceroute após a falha](screenshots/traceroute-after-failure.png)

Após a convergência, a comunicação entre PC4 e PC0 ocorreu com sucesso, apresentando 0% de perda de pacotes e TTL de 125.

![Conectividade após a falha](screenshots/connectivity-after-failure.png)

### Troubleshooting

Durante a implementação, foram identificados dois problemas adicionais:

- Perda das configurações do Router0 após o desligamento para instalação do módulo de hardware. A topologia anterior foi recuperada e as configurações foram restauradas, adotando posteriormente o salvamento em NVRAM.
- Perda da adjacência entre Router0 e Router2 após uma configuração duplicada de áreas OSPF. O problema foi solucionado removendo a configuração incorreta e reaplicando a participação da interface serial na Area 0.

Os problemas permitiram praticar procedimentos de recuperação, verificação de configurações e diagnóstico de adjacências.

## Aprendizado

O laboratório permitiu compreender como o roteamento dinâmico automatiza o aprendizado de rotas e possibilita a utilização de caminhos alternativos após falhas.

Também foi possível compreender que a escolha entre roteamento estático e dinâmico depende das características da infraestrutura, considerando escalabilidade, redundância, complexidade e consumo de recursos.

Além disso, foi demonstrada a importância de preservar as configurações dos equipamentos antes de realizar intervenções de hardware.

## Conceitos estudados

- Roteamento dinâmico e OSPF
- Hello, LSA, LSDB e algoritmo SPF
- Wildcard masks
- Router ID, Process ID e áreas OSPF
- Adjacências, DR e BDR
- Interfaces seriais, DCE e DTE
- Distância administrativa e custo OSPF
- Redundância e convergência
- Running-config e startup-config
- RAM e NVRAM
- Troubleshooting de roteamento
