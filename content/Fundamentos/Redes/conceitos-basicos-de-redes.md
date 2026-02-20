# 🌐 Conceitos Básicos de Redes

Esta página apresenta os **conceitos básicos de redes** para iniciantes.  
Se você quer montar seu próprio servidor, acessar serviços em rede ou apenas entender como a Internet funciona, este guia pode te ajudar.

---

## 🧩 O que é uma Rede?

Uma **rede** é um conjunto de dispositivos conectados que **compartilham informações e recursos**.  
Podem ser pequenas (uma rede doméstica) ou gigantes (como a Internet).

- 🔌 **Dispositivos típicos:** computadores, servidores, roteadores, switches, câmeras de segurança.  
- 📡 **Objetivo:** permitir comunicação, compartilhamento de arquivos, internet e serviços online.

---

## 🖧 Tipos de Redes

| Tipo de Rede                  | Descrição                                                         |
| ----------------------------- | ----------------------------------------------------------------- |
| LAN (Local Area Network)      | Rede local, normalmente dentro de uma casa, escritório ou prédio. |
| WAN (Wide Area Network)       | Rede de longa distância, conecta cidades, países ou continentes.  |
| WLAN (Wireless LAN)           | Rede local sem fio (Wi-Fi).                                       |
| MAN (Metropolitan Area)       | Rede que cobre uma cidade inteira ou campus universitário.        |
| VPN (Virtual Private Network) | Rede privada segura sobre a Internet.                             |

---

## 🧱 Endereçamento IP

Cada dispositivo em rede precisa de um **endereço IP**, que funciona como seu “número de casa” digital.  

- **IPv4:** 32 bits, ex: `192.0.2.146`  
- **IPv6:** 128 bits, ex: `2001:db8:3333:4444:CCCC:DDDD:EEEE:FFFF`  
  
[IPv4 ainda é o mais usado, mas o IPv6 vem crescendo por causa da escassez de endereços.](https://nrs.help/all/will-ipv4-ever-be-fully-replaced-by-ipv6/)

---

## 🚪 Portas de Rede

As **portas** identificam serviços em um dispositivo.  
Cada aplicação usa uma porta específica para se comunicar.

| Porta | Serviço comum        |
| ----- | ------------------ |
| 80    | HTTP (web)         |
| 443   | HTTPS (web seguro) |
| 22    | SSH (acesso remoto seguro) |
| 25    | SMTP (envio de e-mail) |
| 53    | DNS (resolução de nomes) |

---

## 🔁 Protocolos de Rede

Os **protocolos** são regras que definem como os dispositivos se comunicam.

📦 Exemplos comuns:
- **TCP (Transmission Control Protocol):** garante entrega confiável de dados.  
- **UDP (User Datagram Protocol):** rápido, mas sem garantia de entrega.  
- **HTTP / HTTPS:** comunicação web.  
- **FTP / SFTP:** transferência de arquivos.  
- **SMTP / IMAP / POP3:** e-mail.  
- **DNS:** traduz nomes de domínio em endereços IP.  

---

## 🖥️ Dispositivos de Rede

| Dispositivo  | Função                                                          |
| ------------ | --------------------------------------------------------------- |
| Roteador     | Direciona tráfego entre redes diferentes, como LAN → Internet.  |
| Switch       | Conecta dispositivos dentro da mesma rede local (LAN).          |
| Modem        | Conecta a rede local ao provedor de Internet (ISP).             |
| Access Point | Estende rede sem fio (Wi-Fi).                                   |
| Firewall     | Filtra tráfego e protege a rede contra acessos não autorizados. |

---

## 📡 Conceitos de Segurança de Rede

- **Firewall:** bloqueia tráfego suspeito e protege serviços internos.  
- **VPN:** conecta redes remotas de forma segura e criptografada.  
- **Proxy / Proxy Reverso:** intermediário que protege servidores e melhora desempenho.  
- **TLS/SSL:** criptografia de tráfego web (HTTPS).  

💡 **Dica:**  
Sempre isole serviços críticos e mantenha atualizações de software e certificados.