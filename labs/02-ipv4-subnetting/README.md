
# 02 — IPv4 Subnetting

## Objetivo

Compreender o endereçamento IPv4, a divisão de redes em sub-redes, o cálculo de máscaras e a influência do endereçamento na comunicação entre dispositivos.

## Topologia

![Topologia da rede](screenshots/topology.png)

### Equipamentos utilizados

- 1 switch Cisco 2960-24TT.
- 4 computadores.
- 4 cabos Ethernet.

## Planejamento do endereçamento

A rede `192.168.10.0/24` foi dividida em duas sub-redes `/25`, cada uma contendo 128 endereços, dos quais 126 são utilizáveis.

| Informação | Sub-rede A | Sub-rede B |
|---|---|---|
| Rede | 192.168.10.0/25 | 192.168.10.128/25 |
| Máscara | 255.255.255.128 | 255.255.255.128 |
| Primeiro host | 192.168.10.1 | 192.168.10.129 |
| Último host | 192.168.10.126 | 192.168.10.254 |
| Broadcast | 192.168.10.127 | 192.168.10.255 |
| Hosts utilizáveis | 126 | 126 |

### Endereçamento dos dispositivos

| Dispositivo | IPv4 | CIDR | Sub-rede |
|---|---|---|---|
| PC0 | 192.168.10.1 | /25 | A |
| PC1 | 192.168.10.2 | /25 | A |
| PC2 | 192.168.10.129 | /25 | B |
| PC3 | 192.168.10.130 | /25 | B |

Não foram configurados gateway padrão, servidor DNS ou VLANs.

## Implementação

1. Cálculo e planejamento das sub-redes.
2. Construção da topologia no Cisco Packet Tracer.
3. Conexão dos quatro computadores ao switch.
4. Configuração manual dos endereços IPv4 e máscaras.
5. Validação da conectividade utilizando o comando `ping`.

## Testes de conectividade

| Origem | Destino | Resultado |
|---|---|---|
| PC0 | PC1 | Sucesso |
| PC1 | PC0 | Sucesso |
| PC2 | PC3 | Sucesso |
| PC3 | PC2 | Sucesso |
| PC0 | PC2 | Falha |
| PC2 | PC0 | Falha |

![Testes de conectividade](screenshots/connectivity-tests.png)

Os dispositivos de uma mesma sub-rede conseguiram se comunicar. A comunicação entre sub-redes distintas falhou devido à ausência de roteamento.

## Troubleshooting

### Problema simulado

As máscaras de sub-rede do PC0 e do PC2 foram alteradas de `/25` para `/24`, mantendo os endereços IPv4 e as conexões físicas originais.

| Dispositivo | Máscara original | Máscara alterada |
|---|---|---|
| PC0 | /25 | /24 |
| PC1 | /25 | /25 |
| PC2 | /25 | /24 |
| PC3 | /25 | /25 |

### Resultados

| Origem | Destino | Resultado |
|---|---|---|
| PC0 | PC2 | Sucesso |
| PC1 | PC3 | Falha |
| PC0 | PC1 | Sucesso |
| PC2 | PC3 | Sucesso |
| PC0 | PC3 | Falha |
| PC3 | PC0 | Falha |

### Diagnóstico

Cada dispositivo utiliza sua própria máscara de sub-rede para determinar se um endereço de destino é local ou remoto.

O PC0 e o PC2 passaram a considerar todo o intervalo da rede `/24` como local, enquanto o PC1 e o PC3 continuaram limitados aos respectivos intervalos `/25`.

No teste entre PC0 e PC3, o PC0 considera o endereço do PC3 local. Entretanto, o PC3 considera o endereço do PC0 remoto e não possui uma rota para responder.

Dessa forma, máscaras diferentes podem provocar falhas de comunicação, mas não impedem necessariamente a conectividade entre todos os dispositivos.

### Solução

Restauração das máscaras originais do PC0 e do PC2 para `/25`, seguida de novos testes para confirmar o restabelecimento do comportamento esperado.

## O que aprendi

- Converter valores binários em decimais.
- Converter prefixos CIDR em máscaras de sub-rede.
- Calcular a quantidade total de endereços e hosts utilizáveis.
- Dimensionar sub-redes conforme a quantidade de hosts necessários.
- Dividir uma rede em sub-redes menores.
- Identificar endereços de rede, broadcast e intervalos de hosts.
- Identificar a sub-rede à qual um endereço IPv4 pertence.
- Compreender como máscaras diferentes influenciam a comunicação entre dispositivos.
- Diagnosticar problemas de conectividade relacionados à configuração da máscara de sub-rede.
