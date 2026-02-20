## 📂 Entendendo a Estrutura de Pastas do Linux

Se o Windows é uma casa com vários cômodos (C:, D:, E:), o Linux é uma **árvore** — tudo nasce da **raiz**, representada pela barra `/`.  
Essa raiz é o ponto de partida de **tudo**: arquivos, programas, dispositivos e até outras unidades.

No Linux, **não existem letras de disco**, mas sim **pastas montadas** dentro dessa árvore.  
Cada parte do sistema é organizada por função e essa lógica vem dos sistemas **Unix**, criados nos anos 60, que ainda servem de base para o Linux e até para o macOS.

### 🧠 Resumo Rápido

- O Linux usa **uma única árvore** de pastas partindo de `/`.

- Cada diretório tem **uma função específica** (configuração, programas, usuários, logs, etc).

- A estrutura é **inspirada no Unix**, usada em praticamente todos os sistemas modernos.

- Mesmo que pareça complexa no início, ela **é mais lógica e organizada** do que o sistema de unidades do Windows.


---

### 💻 A Raiz (`/`)

A **raiz** é o “disco C” do Linux.  
Dentro dela vivem todas as outras pastas do sistema, formando uma estrutura hierárquica:

```bash
/
├── bin/
├── boot/
├── dev/
├── etc/
├── home/
├── lib/
├── media/
├── mnt/
├── opt/
├── proc/
├── root/
├── run/
├── sbin/
├── srv/
├── sys/
├── tmp/
├── usr/
└── var/
```

---

### 📘 Tabela de Pastas do Linux

| **Pasta**                               | **Nome**                         | **Função principal**                                                              |
| --------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------- |
| **`/`**                                 | **Raiz (Root)**                  | O ponto de partida de todo o sistema. Nada existe fora dela.                      |
| **`/bin`**                              | **Binaries**                     | Contém programas essenciais e comandos do sistema (`ls`, `cp`, `mv`, etc).        |
| **`/boot`**                             | **Inicialização**                | Guarda os arquivos necessários para o Linux iniciar, incluindo o kernel.          |
| **`/cdrom`**                            | **CD/DVD**                       | Ponto de montagem para mídias ópticas (mantida por compatibilidade).              |
| **`/dev`**                              | **Devices (Dispositivos)**       | Representa o hardware em forma de arquivos (HDs, teclado, USB, etc).              |
| **`/etc`**                              | **Configurações**                | Contém arquivos de configuração de todo o sistema e dos serviços.                 |
| **`/home`**                             | **Usuários**                     | Onde ficam os arquivos pessoais e pastas dos usuários comuns.                     |
| **`/lib`, `/lib32`, `/lib64`,`libx32`** | **Bibliotecas**                  | Contêm bibliotecas de software necessárias para o sistema e programas.            |
| **`/lost+found`**                       | **Achados e Perdidos**           | Guarda arquivos recuperados após erros de disco. Geralmente fica oculta.          |
| **`/media`**                            | **Mídias**                       | Onde pendrives, HDs e cartões de memória são montados automaticamente.            |
| **`/mnt`**                              | **Mount**                        | Local usado para montar manualmente unidades e partições.                         |
| **`/opt`**                              | **Optional**                     | Usada para programas opcionais (ex: Chrome, DaVinci Resolve).                     |
| **`/proc`**                             | **Processos**                    | Diretório virtual que mostra informações dos processos ativos.                    |
| **`/root`**                             | **Administrador**                | Pasta pessoal do usuário **root** (superusuário).                                 |
| **`/run`**                              | **Runtime**                      | Armazena dados temporários desde o último boot (usuários logados, serviços, etc). |
| **`/sbin`**                             | **System Binaries**              | Programas do sistema que exigem privilégios administrativos.                      |
| **`/snap`**                             | **Snaps**                        | Contém os softwares instalados no formato Snap (usado no Ubuntu e derivados).     |
| **`/srv`**                              | **Serviços**                     | Pasta usada por servidores (como FTP ou Web) para armazenar dados públicos.       |
| **`/sys`**                              | **Sistema**                      | Diretório virtual com informações e controle do kernel Linux.                     |
| **`/tmp`**                              | **Temporário**                   | Arquivos temporários do sistema e de programas (limpa a cada reinicialização).    |
| **`/usr`**                              | **User / Unix System Resources** | Contém programas e bibliotecas não essenciais (instalados pelo usuário).          |
| **`/var`**                              | **Variável**                     | Armazena dados que mudam com o tempo, como logs, cache e backups.                 |
| **`swapfile`**                          | **Swap**                         | Arquivo especial usado como “memória extra” quando a RAM está cheia.              |

---

### 🧩 Links Simbólicos (Atalhos)

Algumas pastas da raiz, como `/bin`, na verdade são **atalhos (links simbólicos)** que apontam para outras, como `/usr/bin`.  
Isso mantém compatibilidade com sistemas antigos e evita duplicação de arquivos.

> 💡 **Dica:**  
> No Linux, esses atalhos aparecem com uma **seta** no ícone da pasta, e você pode ver o destino nas propriedades.

---

### 🔒 Permissões e Usuário Root

Pastas com um **"X" vermelho** (ou cadeado) são áreas protegidas.  
Somente o **usuário root** (administrador) pode modificá-las.  
Usuários comuns podem ler algumas delas, mas não alterar.

> 🧠 **Comparação rápida:**  
> `root` (Linux) = `Administrador` (Windows)

---

### 💡 Curiosidades Importantes

- **Tudo é arquivo:** no Linux, até o teclado e o HD são representados como arquivos em `/dev`.

- **Arquivos ocultos** começam com ponto (`.`), como `.bashrc` ou `.local`.

- **Pontos de montagem:** pastas como `/media` e `/mnt` mostram o conteúdo de outros dispositivos.

- **`lost+found`** é como uma “pasta de recuperação” automática de arquivos após falhas.
