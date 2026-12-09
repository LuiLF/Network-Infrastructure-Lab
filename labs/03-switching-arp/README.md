# Laboratório 03 — Switching e ARP

## Objetivo

Compreender o funcionamento da comunicação em uma rede local, explorando o endereçamento MAC, o protocolo ARP e o encaminhamento de quadros pelo switch.

## Topologia

A rede foi construída utilizando um switch Cisco 2960 e três computadores pertencentes à mesma sub-rede.

| Dispositivo | Endereço IPv4 | Prefixo | Interface do switch |
|---|---|---|---|
| PC0 | 192.168.1.1 | /24 | Fa0/1 |
| PC1 | 192.168.1.2 | /24 | Fa0/2 |
| PC2 | 192.168.1.3 | /24 | Fa0/3 |

## Implementação

- Configuração do endereçamento IPv4 dos computadores.
- Verificação da tabela MAC antes e após os testes de conectividade.
- Análise da tabela ARP dos computadores.
- Observação do ARP Request e ARP Reply no modo Simulation.
- Análise do encapsulamento Ethernet, IPv4 e ICMP.
- Limpeza da tabela MAC do switch, preservando a tabela ARP do computador.
- Observação do comportamento de Unknown Unicast.
- Validação do reaprendizado dinâmico dos endereços MAC.

## Resultados

### Aprendizado de endereços MAC

A tabela MAC do switch foi inicialmente consultada sem entradas dinâmicas.

![Tabela MAC inicial](screenshots/mac-table-before.png)

Após a comunicação entre os computadores, o switch aprendeu os endereços MAC de origem e os associou às respectivas interfaces.

![Tabela MAC após comunicação](screenshots/mac-table-after.png)

### Protocolo ARP

A tabela ARP permitiu verificar a associação entre endereços IPv4 e MAC.

![Tabela ARP](screenshots/arp-table.png)

Durante a simulação, foi possível observar o envio de uma solicitação ARP utilizando um endereço MAC de broadcast e a resposta utilizando um endereço MAC unicast.

![ARP Request](screenshots/arp-request.png)

![Distribuição do ARP Request](screenshots/arp-broadcast.png)

![ARP Reply](screenshots/arp-reply.png)

### Comunicação ICMP

A análise do ICMP Echo Request permitiu identificar o encapsulamento da mensagem ICMP em um pacote IPv4 e, posteriormente, em um quadro Ethernet.

![ICMP Echo Request](screenshots/icmp-request.png)

### Unknown Unicast

Após a limpeza da tabela MAC do switch, o computador ainda possuía o endereço MAC do destinatário em sua tabela ARP.

O switch realizou flooding do quadro unicast por desconhecer a interface associada ao MAC de destino.

![Unknown Unicast](screenshots/unknown-unicast.png)

Após a comunicação, o switch reaprendeu somente os endereços MAC dos computadores que transmitiram quadros durante o teste.

![Tabela MAC reaprendida](screenshots/mac-table-relearned.png)

> A topologia foi reconstruída durante o laboratório após uma interrupção de energia. Por esse motivo, alguns endereços MAC presentes nas capturas diferem daqueles registrados no arquivo `.pkt` final.

## Aprendizado

Este laboratório permitiu compreender como o protocolo ARP e o switch trabalham de maneira complementar, utilizando tabelas independentes para realizar a comunicação na rede local.

Também foi possível compreender a diferença entre broadcast e Unknown Unicast. Embora ambos possam resultar em flooding, o endereço MAC de destino permanece diferente em cada cenário.

## Conceitos estudados

- Endereçamento MAC
- Switching
- Aprendizado dinâmico de endereços MAC
- Protocolo ARP
- Broadcast e Unicast
- Flooding e Unknown Unicast
- Encapsulamento
- ICMP
