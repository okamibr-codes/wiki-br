# 🧠 Termos e Conceitos Comuns

---

## 📚 Resumo Rápido

| Conceito                        | Explicação Curta                                                                             |
| ------------------------------- | -------------------------------------------------------------------------------------------- |
| 🖥️ **Servidor**                | Computador que oferece serviços ou conteúdo pela rede. Pode ser local ou empresarial.        |
| 👻 **Daemon**                   | Programa invisível que roda em segundo plano e mantém um serviço funcionando.                |
| 🌐 **Servidor Web**             | Entrega páginas e arquivos via HTTP.                                                         |
| 🔁 **Proxy Reverso**            | Recebe conexões e encaminha ao servidor certo (ex: pesquisa no google -> servidores google). |
| 🏷️ **Domínio**                 | Nome fácil de lembrar que representa um site (ex: `google.com`).                             |
| 🧾 **DNS**                      | “Agenda da Internet” que converte nomes em endereços IP.                                     |
| 🚪 **Port Forwarding**          | Redireciona o tráfego de uma porta para outro dispositivo.                                   |
| 📦 **Contêiner/Docker**         | “Caixinha isolada” com um app e suas dependências (ex: Docker).                              |
| 🖥️ **Virtualização**           | Cria máquinas virtuais completas dentro de um computador.                                    |
| 🔒 **VPN**                      | Conexão segura e privada entre redes distantes.                                              |
| 💻 **Sistema Operacional (SO)** | O cérebro do sistema, gerencia hardware e programas.                                         |

---

## 🖥️ Servidores

Um **servidor** é basicamente um computador dedicado a “servir” algo para outros dispositivos na rede — pode ser um site, um banco de dados, um jogo, ou um serviço interno.

Geralmente:
- Fica ligado o tempo todo (24 horas / 7 dias por semana).
- É acessado remotamente.
- Só precisa estar conectado à energia e à rede.

Esses serviços são mantidos por **daemons**, os programas que ficam rodando em segundo plano.

🧩 **Tipos de servidores:**
- **Bare metal:** físico, configurado direto no sistema principal.  
- **Virtual:** roda dentro de outro servidor, simulado por software (via hipervisor).

🏢 Servidores costumam morar em **data centers**, empilhados em **racks**.  
Mas também podem viver na sua casa, o famoso **HomeLab** ou “servidor caseiro” (que é o que o Auto Hospedagem significa).

---

## 👻 Demônios (Daemons)

Os **daemons** são como pequenos “funcionários invisíveis” do sistema.  
Eles ficam rodando o tempo todo, garantindo que os serviços funcionem — mesmo quando ninguém está olhando.

🔧 **Exemplos:**
- Servidor web (HTTP)  
- Servidor de e-mail (SMTP, IMAP)  
- Compartilhamento de arquivos (SMB, NFS)  
- Autenticação de usuários (LDAP, AD)  
- Banco de dados (MySQL, PostgreSQL)

Sem os daemons, o servidor é só um computador ocioso.

---

## 🌐 Servidores Web

São programas que recebem requisições **HTTP** (como quando você acessa um site) e devolvem o conteúdo — pode ser uma página HTML, um script PHP ou até um vídeo.

📦 **Exemplos:**
- Apache  
- Nginx  
- Lighttpd  
- LiteSpeed  
- IIS  

🏆 Apache e Nginx são os mais usados no mundo.

💡 Dica: um servidor web também pode funcionar como **proxy reverso**, repassando requisições para outros serviços.

---

## 🏷️ Nomes de Domínio

Um **domínio** é o nome amigável usado pra acessar um site (como `google.com`).  
Sem isso, você teria que lembrar de um IP tipo `111.222.333.44`, mais complicado que lembrar só o domínio.

📚 **Exemplos:**
- `reddit.com`
- `.com`, `.net`, `.org` → são os **TLDs** (domínios de topo, extensão de domínio)

---

## 🧾 Registro de Domínio no Brasil

No Brasil, os domínios terminados em **.br** são administrados pelo **Registro.br**, que faz parte do **NIC.br** (Núcleo de Informação e Coordenação do Ponto BR), sob coordenação do **CGI.br** (Comitê Gestor da Internet no Brasil).

Essas entidades seguem as diretrizes da **ICANN**, mas são responsáveis por todo o gerenciamento dos domínios nacionais.

### Exemplos de domínios .br:
- 🏠 **Pessoais:** `nomedapessoa.id.br`  
- 💼 **Empresariais:** `nomedaempresa.com.br`  
- 🏫 **Institucionais:** `escola.edu.br`, `org.br`, `gov.br`, etc.

💡 **Dica:**  
Você pode registrar diretamente pelo site [registro.br](https://registro.br), porém, consulte mais informações antes de qualquer ação.

---

## 🧭 Sistema de Nomes de Domínio (DNS)

O **DNS** é tipo o “Google Maps da Internet”: ele descobre onde um domínio está hospedado.

Quando você digita um site, o DNS encontra o IP correspondente e te direciona pra lá.

---

### 🧱 Servidores de Nomes

São os servidores responsáveis por “guardar” e responder as informações do teu domínio.

---

### 🧩 Registros DNS

São as regras que definem o comportamento do domínio.  
Cada registro indica algo específico:

| Tipo         | Função                                                    |
| ------------ | --------------------------------------------------------- |
| 🅰️ **A**    | Aponta para um IP IPv4                                    |
| 🧱 **AAAA**  | Aponta para um IP IPv6                                    |
| 🔁 **CNAME** | Redireciona para outro domínio                            |
| 📮 **MX**    | Define o servidor de e-mail para o seu domínio            |
| 🗒️ **TXT**  | Armazena informações extras (SPF, DKIM, verificação etc.) |

---

## 🔁 Proxies Reversos

Um **proxy reverso** é como um “porteiro inteligente” na frente dos teus servidores.  
Ele recebe as conexões e as encaminha pro serviço certo e ainda pode fazer mágica como compressão, cache e HTTPS.

💡 **Usos:**
- Reunir vários serviços sob um único domínio  
- Balancear carga entre servidores  
- Aumentar a segurança e a estabilidade  

🔧 **Exemplos:**
- Nginx  
- HAProxy  
- Caddy  
- Apache  

---

## 🚪 Encaminhamento de Portas (Port Forwarding)

É o que faz um pedido da internet chegar até um computador específico da tua rede.  
EX: “quando alguém acessar a porta ip:8080, mande pro meu PC local”.

Usado pra:
- Servidores de jogos  
- Torrent  
- Acesso remoto  

⚙️ **Configuração:**
Feita geralmente no roteador ou firewall.

🧱 **Diferença importante:**
- **Proxy reverso:** cria uma nova conexão.  
- **Port forwarding:** só redireciona pacotes.

---

## 📦 Contêineres

Contêiner é tipo uma mini-caixa onde o aplicativo mora com tudo o que precisa pra funcionar.  
Assim ele roda igual em qualquer lugar, sem brigar com outras versões do sistema.

💡 **Exemplos:**
- Docker (o mais conhecido na opinião do escritor)
- LXC  
- Kubernetes  
- Jails (BSD)

---

## 🖥️ Virtualização

Virtualização é o truque que permite rodar um “computador inteiro” dentro de outro.  
Você cria máquinas virtuais com seus próprios sistemas, isoladas do host.

---

### 🧱 Virtualização Completa

Simula todo o hardware pra rodar sistemas sem modificações.  
Precisa de suporte do processador (Intel VT, AMD SVM).

🔧 **Exemplos:**
- Hyper-V  
- KVM/QEMU  
- Xen  
- VMware ESXi  
- VirtualBox (mais comum em ambientes domésticos)

---

### ⚙️ Paravirtualização

Nesse caso, o sistema convidado é adaptado pra se comunicar direto com o host.  
É mais leve, mas nem todo sistema (como Windows) suporta.

🔧 **Exemplos:**
- Xen  
- OpenVZ  
- Oracle VM  

---

## 🔒 Redes Privadas Virtuais (VPNs)

As **VPNs** criam uma ponte segura entre redes distantes pela internet.  
Tudo o que passa por ela é criptografado.

💡 **Usos comuns:**
- Conectar filiais de uma empresa  
- Acessar servidores internos  
- Fugir de bloqueios ou censura  

---

## 🧩 Sistemas Operacionais

O **sistema operacional (SO)** é o cérebro que faz tudo funcionar, ele gerencia o hardware, os programas e os usuários.

💻 **Exemplos populares:**
- Windows  
- macOS  
- Linux  
- BSD  
- Android (baseado em Linux)  
- iOS 

🌍 Linux domina o mundo dos servidores, porque é estável, seguro e livre.