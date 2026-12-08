
# 01 — Local Network

## Objetivo

Construir uma topologia de rede básica e compreender a relação entre conectividade física, endereçamento IPv4 e comunicação entre dispositivos de uma mesma sub-rede ou de sub-redes distintas.

## Topologia

![Topologia da rede](screenshots/topology.png)

### Equipamentos utilizados

- 1 switch Cisco 2960-24TT.
- 2 computadores.
- 2 cabos Ethernet.

## Endereçamento

| Dispositivo | IPv4 | Máscara de sub-rede |
|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.20 | 255.255.255.0 |

Rede: `192.168.1.0/24`

Não foram configurados gateway padrão ou servidor DNS.

## Implementação

1. Adição dos dispositivos no Cisco Packet Tracer.
2. Conexão dos computadores ao switch.
3. Configuração manual dos endereços IPv4.
4. Validação da comunicação utilizando o comando `ping`.

## Testes de conectividade

A comunicação foi testada nos dois sentidos, sem perda de pacotes.

![Teste de conectividade](screenshots/bidirectional-ping.png)

## Troubleshooting

### Problema simulado

O endereço IPv4 do PC1 foi alterado para `192.168.2.20/24`, mantendo a conexão física e a máscara de sub-rede.

### Diagnóstico

Os computadores passaram a pertencer a sub-redes distintas, sem um roteador configurado para permitir a comunicação entre elas.

### Solução

Restauração do endereço IPv4 original do PC1.

### Resultados

| Cenário | Enviados | Recebidos | Perda |
|---|---:|---:|---:|
| Comunicação inicial PC0 → PC1 | 4 | 4 | 0% |
| Comunicação inicial PC1 → PC0 | 4 | 4 | 0% |
| Alteração de sub-rede | 4 | 0 | 100% |
| Restauração do endereço | 4 | 4 | 0% |

## O que aprendi

- Estar conectado ao mesmo switch não garante comunicação IP.
- A máscara de sub-rede permite identificar a porção de rede de um endereço IPv4.
- A comunicação entre dispositivos da mesma sub-rede não exige um gateway padrão.
- Um switch de camada 2 não realiza roteamento entre sub-redes.
