# 🏠 Perguntas Frequentes

Bem-vindo ao guia essencial para quem quer retomar o controle dos seus dados. Abaixo, você encontra as respostas para as dúvidas mais comuns sobre como montar e manter seu próprio servidor.

---

## 🖥️ Informática Básica & Fundamentos

### 1. O que é um endereço IP Local e um IP Público?

- **IP Local:** É o endereço do seu dispositivo dentro da sua casa (ex: `192.168.1.15`). Só quem está conectado no seu Wi-Fi consegue vê-lo.

- **IP Público:** É a sua identidade na internet inteira, fornecida pelo seu provedor (ISP). É o endereço que o mundo usa para encontrar sua rede.

### 2. O que é DNS e por que eu preciso de um domínio?

O **DNS** funciona como a "agenda de contatos" da internet. Como é difícil decorar IPs (ex: `192.168.1.1`), o DNS traduz nomes como `google.com` para o IP correto. Um domínio facilita o acesso remoto e é essencial para configurar certificados de segurança (SSL/HTTPS).

### 3. O que significa "Código Aberto" (Open Source)?

Significa que o código do software é público. Na auto-hospedagem, isso é vital porque garante que você (ou a comunidade) saiba exatamente o que o programa faz com seus dados, além de permitir correções e melhorias colaborativas sem depender de uma empresa.

### 4. Qual a diferença entre CPU, RAM e Armazenamento em um servidor?

- **CPU (Processador):** O "cérebro". Define a velocidade de execução das tarefas (ex: transcodificar um vídeo no Plex).
 
- **RAM (Memória):** O "espaço de trabalho". Quanto mais serviços rodando ao mesmo tempo, mais RAM você precisa.

- **Armazenamento (HD/SSD):** O "armário". Onde seus arquivos, fotos, bancos de dados e até mesmo SO ficam guardados até serem deletados.


---

## 🚀 Iniciando na Auto-Hospedagem

### 5. Eu preciso saber programar para ter meu próprio servidor?

**Não.** Embora ajude a entender lógica, a maioria dos serviços hoje é instalada via **Docker** com comandos simples de "copiar e colar" ou interfaces gráficas como o *UmbrelOS* ou _CasaOS_.

### 6. Posso usar meu computador antigo ou um notebook velho?

**Sim!** Essa é uma das melhores formas de começar. Notebooks são excelentes servidores iniciais porque já possuem uma "bateria interna" (do próprio notebook) caso a luz acabe, mas para acessar remotamente você ainda precisará de internet.

### 7. Qual a diferença entre serviços na nuvem (ex: Google Drive) e auto-hospedagem?

- **Nuvem:** Você aluga espaço no computador de outra pessoa. É conveniente, mas você paga com mensalidades e com sua privacidade.

- **Auto-hospedagem:** O computador é seu, na sua casa. Você tem controle total, privacidade máxima e zero mensalidades de armazenamento, apenas custo de energia e componentes.    

### 8. O que acontece se a luz acabar ou a internet cair?

Seu servidor ficará offline. Seus dados estarão seguros no disco, mas você não conseguirá acessá-los externamente até que a conexão/energia volte. Por isso, muitos usuários utilizam um **Nobreak** no servidor e no roteador. Se a internet cair você ainda pode acessar via LAN tranquilamente.

---

## ⚙️ Técnico & Performance

### 9. Minha internet residencial é suficiente?

Para a maioria dos serviços (arquivos, notas, domótica), **sim**. O ponto crítico é o seu **Upload**. Se você pretende assistir filmes do seu servidor enquanto está na rua, precisará de uma conexão estável (preferencialmente fibra ótica).

### 10. O que é Docker e por que todo mundo usa?

O Docker permite empacotar um serviço e todas as suas dependências em um "container" isolado. Isso significa que você pode instalar, atualizar ou deletar programas sem bagunçar o sistema operacional do seu servidor. É o padrão ouro da auto hospedagem moderna.

### 11. Raspberry Pi, Mini PC ou Computador Velho: Qual escolher?

- **Raspberry Pi:** Ótimo pelo baixo consumo de energia e tamanho, mas os preços subiram e o desempenho é limitado para tarefas pesadas.

- **Mini PC (Novo/Usados):** Geralmente oferecem muito mais poder de processamento e expansão de memória por um preço similar ao de um kit completo de Raspberry Pi.

- **Computador Velho:** A melhor forma de começar sem gastar nada. Permite reciclar hardware que iria para o lixo, mas pode ser barulhento e gastar muito mais energia na conta de luz no final do mês se ficar ligado 24h por dia (claro, o consumo depende do hardware).


---

## 🔒 Segurança & Manutenção

### 12. É seguro abrir portas no meu roteador?

Abrir portas (Port Forwarding) expõe seu servidor diretamente à internet. Se o serviço tiver uma falha de segurança, seu servidor pode ser invadido.
**Recomendação do escritor:** se possivel use [Tailscale](tailscale.md), eu acredito que seja a forma mais segurança de acessar seu servidor

### 13. O que é uma VPN (Tailscale) e por que usar?

Uma VPN cria um túnel seguro entre seu celular/notebook e seu servidor em casa. Com ela, você acessa seus arquivos como se estivesse no sofá da sua sala, sem precisar abrir portas no roteador para o mundo todo.

### 14. Como faço para não perder meus dados (Backups)?

Siga a regra **3-2-1**:

- **3** cópias dos dados.

- **2** mídias diferentes (ex: SSD do servidor e um HD externo).

- **1** cópia fora de casa (nuvem criptografada ou casa de um parente).


### 15. É verdade que hospedar o próprio e-mail é difícil?

**Sim.** Tecnicamente é possível, mas os grandes provedores (Gmail, Outlook) costumam bloquear e-mails vindos de IPs residenciais por suspeita de spam. Para iniciantes, recomenda-se focar em outros serviços antes de tentar e-mail.

### 16. O que é RAID e ele substitui o Backup?

**Não.** Existe um ditado fundamental: _"RAID não é backup"_. O [RAID](raid.md) (espelhamento de discos) serve para que o seu servidor não pare de funcionar se um HD pifar. Porém, se você deletar um arquivo por erro ou um vírus infectar o sistema, o RAID replicará o erro em todos os discos instantaneamente. Backup é uma cópia independente e externa.

### 17. Meu servidor vai deixar minha conta de luz muito cara?

Depende do hardware:

- **Raspberry Pi / Mini PC:** Consumo baixíssimo, equivalente a uma lâmpada LED (quase imperceptível na conta).

- **Notebook:** Consumo baixo a médio, geralmente bem otimizado.

- **Desktop antigo:** Pode custar entre R$ 30,00 e R$ 100,00 extras por mês (dependendo da sua região, preço por kWh e da idade das peças), pois foram feitos para performance, não para eficiência 24/7, porém, são sim possíveis iniciar com eles.


### 18. Como eu atualizo meus serviços sem quebrar tudo?

No Docker, atualizar é basicamente baixar uma "imagem" nova. A dica de ouro é: **leia as notas da versão (Release Notes)** antes de atualizar serviços grandes (como o Nextcloud). Às vezes, uma versão nova exige uma mudança manual na configuração. Para iniciantes, ferramentas podem automatizar isso, mas o ideal é fazer manualmente para ter controle, só cuidado para não quebrar as coisas viu.

### 19. Preciso de um IP Fixo para ter um servidor em casa?

**Não.** A maioria das conexões residenciais muda o IP de tempos em tempos. Para resolver isso, usamos o **DDNS (Dynamic DNS)** ou túneis (como Cloudflare). O DDNS é um serviço que atualiza seu domínio automaticamente toda vez que seu provedor muda seu IP, garantindo que seu endereço (ex: `meusite.com`) nunca pare de funcionar (ou só use o [Tailscale](tailscale.md) que para mim, usuário comum,  é mais fácil que tentar configurar um DDNS) .

### 20. O que é um servidor "Headless"?

Você vai ouvir muito esse termo. Significa rodar o servidor **sem monitor, teclado ou mouse**. Depois de configurado, você gerencia tudo de outro computador através da rede (usando SSH ou interfaces web). Isso economiza energia, espaço e evita que alguém mexa fisicamente no servidor sem querer.

---

## ⚖️ Ética, Família & Boas Práticas

### 21. Como convencer as pessoas que moram comigo a usar o servidor?

O segredo é a **confiabilidade**. Ninguém vai querer usar seu "Streaming próprio" (Plex ou Jellyfin) ou seu "Google Photos" (Immich) se o servidor cair toda hora. Comece rodando o serviço em paralelo aos oficiais e só desative o pago quando o seu sistema estiver estável e provar que é fácil de usar. 

### 22. O que é o "Fator de Aceitação" (WAF/HAF)?

É um termo da comunidade (_Wife/Husband Acceptance Factor_). Refere-se ao quanto sua solução é simples para quem **não** é técnico. Se para ver uma foto a pessoa precisar abrir um terminal ou decorar um IP, o projeto falhou. O objetivo é que a auto-hospedagem seja invisível e intuitiva.

### 23. Devo liberar acesso para amigos e familiares?

Cuidado com o **suporte técnico**. No momento em que você dá um login para alguém, você se torna o "TI 24h" dessa pessoa. Se o servidor cair durante sua viagem, eles vão te ligar reclamando. Comece liberando acesso apenas para quem mora com você e entende os riscos.

---

## 🎬 Mídia & Entretenimento

### 24. O que são os "Arrs" (Radarr, Sonarr, Prowlarr)?

É uma suíte de aplicativos que automatiza a organização da sua biblioteca de mídia. O **Sonarr** cuida de séries, o **Radarr** de mídias e o **Prowlarr** gerencia os sites de busca. Eles trabalham juntos para baixar, renomear e organizar seus arquivos assim que são lançados.

### 25. Plex, Emby ou Jellyfin: Qual escolher?

- **Plex:** O mais fácil de configurar e com os apps mais bonitos, mas exige assinatura (Plex Pass) para funções avançadas e usa login externo.

- **Emby:** Algumas funções são pagas (Emby Premiere), mas ele permite uma personalização maior que o Plex, pelo o que vi.
 
- **Jellyfin:** 100% gratuito e de código aberto. Você tem controle total, mas os apps para TV podem ser um pouco menos polidos. É o favorito de quem preza por open source. Totalmente personalizável e com vários plugins (o que eu pessoalmente, recomendo)

---

## 🌡️ Saúde do Hardware & Manutenção

### 26. Como monitorar se o servidor está "sofrendo"?

É importante instalar ferramentas de monitoramento. Elas mostram em tempo real a temperatura da CPU e o uso da RAM. Servidores que rodam muito quentes (acima de 80°C constantemente) duram menos tempo.

### 27. SSD ou HD: O que usar no servidor?

- **SSD:** Eu diria que é o melhor para o Sistema Operacional e para os programas dos containers pois faz o servidor responder rapidamente.

- **HD:** Ideal para "armazenamento bruto" (filmes, séries, backups antigos), onde o preço por Gigabyte é mais barato e a velocidade não é crítica, além de ser mais confiável que ssd, porém sempre faça backup dos seus arquivos.
 
### 28. O que é um servidor "Headless"?

Você vai ouvir muito esse termo. Significa rodar o servidor **sem monitor, teclado ou mouse**. Depois de configurado, você gerencia tudo de outro computador através da rede (usando SSH ou interfaces web). Isso economiza energia, espaço e evita que alguém mexa fisicamente no servidor sem querer.
  

---

> **Dica final:** A auto-hospedagem é uma jornada, não um destino. Documente suas senhas e configurações (em um caderno ou gerenciador de senhas (BitWarden o mais apreciado pela comunidade)), porque provavelmente daqui a 6 meses você não vai lembrar como configurou aquele serviço específico!
> 
> **Dica de mestre:** Comece pequeno. Instale um serviço por vez, aprenda como ele funciona e só depois passe para o próximo!