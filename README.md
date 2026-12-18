# Laboratório de segurança de redes — pfSense, DMZ, WAF e SIEM

> 🇬🇧 [English summary below](#english-summary)

Projeto prático de **segurança de perímetro** em máquinas virtuais: firewall **pfSense** segmentando a rede em zonas, servidor web numa **DMZ**, um **proxy reverso Nginx atuando como WAF** numa segunda DMZ voltada para a internet e todos os eventos centralizados no **Graylog** (SIEM) para auditoria.

![pfSense](https://img.shields.io/badge/pfSense-firewall-212121?logo=pfsense&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-reverse_proxy-009639?logo=nginx&logoColor=white)
![Graylog](https://img.shields.io/badge/Graylog-SIEM-FF3633?logo=graylog&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-VMs-183A61?logo=virtualbox&logoColor=white)
![Syslog](https://img.shields.io/badge/Syslog-remoto-lightgrey)

---

## Topologia

```mermaid
flowchart LR
    I((Internet)) -- NAT 1:1 + IP virtual --> FW{{pfSense}}
    FW --- DMZEXT[DMZEXT<br/>WAF / proxy reverso Nginx]
    FW --- DMZ[DMZ<br/>servidor web]
    FW --- INTRA[Intranet<br/>Graylog]
    DMZEXT -- só HTTP liberado --> DMZ
    FW -. syslog .-> INTRA
    DMZEXT -. syslog .-> INTRA
```

Toda requisição externa chega primeiro ao WAF na DMZEXT, que encaminha só o tráfego web para o servidor de origem na DMZ. O servidor nunca fica exposto diretamente.

---

## Parte 1 — Firewall, monitoramento e Graylog

- **Política padrão de bloqueio** e teste de conectividade ICMP: o ping do servidor para o firewall falha até existir uma regra explícita que o libere.
- **Regras de liberação** com log habilitado e análise dos logs dinâmicos do pfSense para achar o momento exato em que o tráfego passou a ser aceito.
- **Captura de pacotes** ICMP pelo próprio pfSense.
- **NAT 1:1 e IP virtual** para publicar o Graylog na intranet.
- **Syslog remoto** do pfSense para um *input* do Graylog, com conferência das mensagens recebidas.

| Regra para liberar ICMP | Captura de pacotes |
| --- | --- |
| ![Regra ICMP](docs/img/regra-icmp.jpg) | ![Packet capture](docs/img/packet-capture.jpg) |

## Parte 2 — Proxy reverso como WAF

| Requisito | O que foi feito |
| --- | --- |
| R1 | Nova interface **DMZEXT** com regra inicial de bloqueio total |
| R2 | Logs do WAF enviados por syslog para o Graylog |
| R3 | WAF publicado na internet com **NAT 1:1** e **IP virtual** |
| R4 / R5 | Liberação controlada de DNS e HTTP/HTTPS para a DMZ (o servidor precisava atualizar pacotes) |
| — | Nginx configurado como proxy reverso para o servidor de origem, com cabeçalhos `X-Real-IP` e `X-Forwarded-For`, e validação por nome de domínio |

| Regras da DMZ (bloqueio geral no fim) | Configuração do proxy reverso |
| --- | --- |
| ![Regras DMZ](docs/img/regras-dmz.jpg) | ![Nginx](docs/img/nginx-waf.jpg) |

| NAT 1:1 | Acesso pelo domínio, via WAF |
| --- | --- |
| ![NAT](docs/img/nat-1to1.jpg) | ![Teste](docs/img/teste-dominio.jpg) |

### Auditoria centralizada

![Graylog](docs/img/graylog-painel.jpg)

---

## O que aprendi

- Montar uma política de *deny by default* e abrir só o necessário, regra por regra, sem deixar portas sobrando.
- Por que separar a DMZ que recebe a internet da DMZ onde fica o servidor: o WAF absorve o tráfego externo e pode ser trocado ou reforçado sem tocar na aplicação.
- Usar logs centralizados para diagnosticar regras e reconstruir o que aconteceu na rede.

## Autores

- **Bruno Correa Borges Silva** — [@BrunoCorrea39](https://github.com/BrunoCorrea39)
- **Thomaz Maldonado Bonfim**

Disciplina de Segurança e Auditoria de Sistemas, Engenharia de Computação, UTFPR Apucarana (2026/1). Este repositório documenta o laboratório; as máquinas virtuais usadas foram fornecidas pela disciplina.

---

## English summary

A hands-on network perimeter security lab on VirtualBox: a **pfSense** firewall splits the network into Internet, Intranet, DMZ and an external DMZ (DMZEXT). A web server sits in the DMZ behind an **Nginx reverse proxy acting as a WAF** in DMZEXT, published through **1:1 NAT and a virtual IP**. Firewall and WAF events go by remote **syslog** to **Graylog** (SIEM) on the intranet. The work covers default-deny rules, ICMP tests and packet capture, log analysis, controlled DNS/HTTP egress for the DMZ, and domain-based validation through the proxy. By Bruno Correa Borges Silva and Thomaz Maldonado Bonfim (UTFPR).
