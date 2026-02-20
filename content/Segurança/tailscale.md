# 🔒 Tailscale - Rede Privada Simplificada

O **Tailscale** cria uma **VPN automática e segura** entre dispositivos, usando sua conta do Google (ou outra conta que fez login).  
No seu caso, o **servidor sempre ligado** atua como nó permanente, e qualquer outro dispositivo que você conectar poderá acessar os serviços do servidor usando o **IP Tailscale**.

---

## 🔹 Por que usar Tailscale?

- 🔒 **Segurança:** todo o tráfego é criptografado ponto a ponto.  
- 🌍 **Acesso remoto fácil:** acesse seu servidor ou PC de qualquer lugar, sem abrir portas no roteador.  
- ⚡ **Configuração simples:** não precisa mexer em firewall, NAT ou IP público.  
- 👨‍👩‍👧 **Família:** sua esposa/irmão/amigo consegue acessar só clicando no aplicativo tailscale (necessário ser a mesma conta que usou no servidor ou convidar para rede) e caso use algum serviço, só abrir o aplicativo, por exemplo, jellyfin.  

## Passo a passo resumido

1. Instale o Tailscale no **servidor** e faça login com sua conta Google ou de sua preferência.  
2. Instale o Tailscale nos outros dispositivos que deseja usar e faça login com a **mesma conta**.  
3. Use o **IP Tailscale** do servidor para acessar serviços internos que instalou.  
4. Tudo criptografado e seguro, sem abrir portas no roteador ou mexer no modem.

💡 **Benefícios:**
- Rede privada sem configuração complexa no roteador  
- Acesso remoto seguro de qualquer lugar  
- Sem precisar mexer em NAT ou firewall avançado

### 💬 Nota de segurança
Tailscale cria conexões **criptografadas de ponta a ponta** usando o protocolo **WireGuard**, garantindo que **só dispositivos autorizados vejam o tráfego**. ([tailscale.com/security](https://tailscale.com/security#tailscale-connections-are-end-to-end-encrypted-with-wireguardr))
