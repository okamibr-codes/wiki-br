# 💻 Computador: O Guia Completo de Fundamentos

Um **computador** é uma máquina que recebe informações, processa e gera resultados.  
Pode ser **desktop, notebook, servidor ou celular**, mas todos têm os mesmos componentes básicos.

---

## 🔹 Componentes Principais

### 🧠 CPU (Processador)
- O **cérebro** do computador. Executa cálculos e programas.  
- Características importantes:
  - **Clock:** velocidade de processamento (ex: 3.6 GHz)  
  - **Cores:** múltiplos núcleos para multitarefas  
  - **Threads:** "subprocessos" que cada núcleo pode rodar
  - **Nota:** processadores **ARM** também existem, usados em celulares, tablets, alguns mini-PCs e alguns servidores modernos (Apple M1/M2, Raspberry Pi, Zima Board).  
- Exemplos: Intel Core i5, AMD Ryzen 7
	- 💡 Compatibilidade: cada CPU exige socket específico; gerações diferentes podem mudar suporte a RAM, recursos e performance.  
- Alguns processadores terão vídeo integrado, com isso sendo não necessário uso de GPU (Placa de Vídeo Dedicada)

---

### 📝 Memória RAM
- Memória **temporária** usada para **processar dados rapidamente**.  
- Tudo que está na RAM some quando o PC desliga (não cometa crimes mesmo assim).   
- Tipos comuns de DDR:
  - **DDR3:** mais antiga, menos rápida  
  - **DDR4:** padrão atual em muitos PCs  
  - **DDR5:** nova geração, mais rápida e eficiente
- Exemplo prático: 16GB DDR4 → 16GB de memória para programas em execução

💡 **Resumo da RAM:** serve para rodar programas sem travar, quanto mais rápida e maior, mais suave fica o PC, mas as outras peças também são importantes tanto quanto a ram.

---

### 💾 Armazenamento

#### HD (Hard Disk)
- Armazena dados permanentemente até serem apagados.  
- Costuma ser mais barato, só que mais lento que um ssd.  
- Bom para arquivos grandes e backups.

#### SSD (Solid State Drive)
- Mais rápido que HD, sem partes móveis.  
- Ideal para sistema operacional e aplicativos.  
- Tipos:
  - **SATA SSD:** compatível com portas sata, rápido  
  - **NVMe SSD:** usa PCIe, super rápido
  - **M.2 NVMe SSD:** formato M.2 + protocolo NVMe, muito mais rápido

#### Armazenamento removível
- **Pendrive:** pequeno, portátil, fácil de usar, ideal para transportar arquivos.  
	- também podem ser usados para fazer instalação de sistemas, o famoso **pendrive bootavel**
- **Cartão SD:** usado em câmeras, celulares e alguns notebooks.  
	- ⚠️ Geralmente são mais lento e menos confiável para uso contínuo que HD/SSD.

📊 **Exemplo de espaço:**  
- 1 HD de 2TB + 1 SSD de 500GB → sistema e programas no SSD, arquivos grandes no HD  
- Pendrive de 32GB → ideal para transportar documentos e backups pequenos

---

### 🖥️ Placa-mãe
- É a **base do computador**, conectando CPU, RAM, GPU, armazenamento e periféricos.

#### 🔹 Características importantes
- **Socket:** determina qual CPU pode ser instalada.
- Exemplos:
	- **Intel LGA 1155**
		- Só Intel, **não suporta AMD**  
		- Usado em processadores da Intel de 2ª e 3ª geração 
		- Processadores compatíveis: Intel Core i3, i5, i7, Pentium e Celeron dessas gerações  
		- ⚠️ Não funciona com CPUs mais novas (Haswell/Skylake em diante)
	- **AMD**
		- Sockets diferentes, nunca usam LGA 1155  
		- AM3 / AM3+ → FX e Phenom II  
		- AM4 → Ryzen 1000, 2000, 3000, 5000  
		- AM5 → Ryzen 7000 (atual geração)
- ⚠️ **Por que placas Intel não funcionam com processadores AMD (e vice-versa):**
	 - **Socket físico diferente:**  
		- Intel usa LGA → os **pinos ficam na placa-mãe**, e o processador tem contatos planos.  
	    - AMD usa PGA → os **pinos ficam no processador**, e a placa-mãe tem furos para encaixar.  
	    - Ou seja, tentar colocar um AMD numa placa Intel é como tentar encaixar uma chave quadrada em uma fechadura redonda.  
		- **Resultado:** não encaixa, não liga, não funciona.


- **Slots de RAM:** define quantidade máxima e tipo suportado (DDR3, DDR4, DDR5)  
- **Slots de expansão:** PCIe para GPU, placas de som, NVMe M.2 SSD, etc.  
- **Conectores de armazenamento:** SATA e NVMe M.2  
- **Portas externas:** USB, HDMI, Ethernet, áudio

#### 🔹 Tipos de placa-mãe
- **ATX:** padrão completo, mais slots e recursos  
- **Micro-ATX:** compacto, menos slots  
- **Mini-ITX:** muito compacto, ideal para PCs pequenos

#### 💡 Compatibilidade
Sempre verificar:
- CPU (socket)  
- Memória (tipo e quantidade)  
- GPU e outros dispositivos que deseja usar

---

### 🎨 Placa de vídeo (GPU)
- Processa gráficos, jogos e edição de vídeo.  
- Pode ser integrada (na CPU) ou dedicada (placa separada).  
- Exemplos:
  - Integrada: Intel UHD Graphics  
  - Dedicada: NVIDIA RTX 3060, AMD Radeon RX 6600 

💡 **GPU também ajuda em AI e cálculos pesados**, não só gráfico em jogo 3d.

---

### 🔌 Fonte de alimentação
- Converte energia da tomada para o computador.  
- Importante escolher **potência adequada** e certificação boa.
	- se possível, evite usar fontes genéricas, não adianta gastar 20 mil nas outras peças e escolher uma fonte de baixa confiabilidade

---

### 🖱️ Periféricos
- Dispositivos externos que permitem interação:
  - Monitor, teclado, mouse, impressora, webcam
- Alguns periféricos já são essenciais: monitor + teclado + mouse.

---

## 🔹 Como eles trabalham juntos

1. CPU lê dados da **RAM** e do **HD/SSD**  
2. GPU, tanto dedicada quanto integrada processa gráficos quando necessário e fornece vídeo para tu enxerga no monitor (ou televisão caso use)  
3. Placa-mãe conecta tudo, garantindo comunicação  
4. Fonte envia energia que o computador precisa   
5. Periféricos permitem interação com o computador  

---

## 🔹 Conceitos extras

### Sistema Operacional (SO)
- Software que gerencia hardware e programas.  
- Exemplos: Windows, Linux, macOS  

### Programas e aplicativos
- Instruções que o computador executa.  
- Exemplo: navegador, editor de vídeo, servidor web  

### Rede
- Conecta computadores para **compartilhar dados e serviços**  
- Exemplos: internet, LAN, VPN, etc  

---

## 🔹 Resumo prático

- Computador = CPU + RAM + armazenamento + GPU + placa-mãe + fonte + periféricos  
- RAM e CPU definem **velocidade e multitarefa**  
- SSD melhora **tempo de resposta e carregamento**  
- GPU define **desempenho gráfico**  
- Sistema operacional + aplicativos = tudo que você vê na tela e usa

---

💬 **Resumo fácil:**  
> Um computador pega dados, processa com CPU/GPU e mostra resultados via monitor e periféricos.  
> Memória, armazenamento e placa-mãe trabalham juntos pra tudo funcionar de forma fluida.
