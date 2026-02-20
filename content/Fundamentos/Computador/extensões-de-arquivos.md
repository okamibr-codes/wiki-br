## 📄 Entendendo as Extensões de Arquivo (`.ext`)

Se o **Byte** é o átomo do dado, a **Extensão** é o "RG" do arquivo. Ela diz ao sistema operacional o que tem ali dentro e qual programa deve abrir aquele conteúdo.

Uma extensão são as letras que vêm após o ponto final no nome de um arquivo (ex: `foto.jpg`).

---

### 📂 Tipos de Extensão que Existem

#### 1. Configuração e Automação

| **Extensão**         | **Nome**     | **O que é**                                                                                                                |
| -------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **.yaml** / **.yml** | YAML         | Linguagem de configuração legível e estruturada por recuo, usada em ferramentas como Docker Compose, Ansible e Kubernetes. |
| **.conf** / **.cfg** | Config       | Arquivo de configuração que define parâmetros de serviços ou aplicações.                                                   |
| **.sh**              | Shell Script | Arquivo de texto contendo comandos que o Linux executa em sequência.                                                       |
| **.env**             | Environment  | Arquivo de texto que guarda variáveis de ambiente, como senhas, portas e usuários.                                         |
| **.json**            | JSON         | Formato de texto estruturado usado para troca de dados entre aplicativos e APIs.                                           |

#### 2. Mídias

| **Tipo**   | **Extensões Comuns**    | **O que é**                                                                |
| ---------- | ----------------------- | -------------------------------------------------------------------------- |
| **Vídeo**  | `.mkv`, `.mp4`, `.avi`  | Arquivos de vídeo; `.mkv` suporta múltiplos áudios e legendas.             |
| **Áudio**  | `.mp3`, `.flac`, `.wav` | Arquivos de áudio; `.flac` é "lossless" (sem perda de qualidade).          |
| **Imagem** | `.jpg`, `.png`, `.webp` | Arquivos de imagem; `.webp` é otimizado para web: leve e de boa qualidade. |

#### 3. Arquivos Compactados

| **Extensão** | **Nome** | **O que é**                                                                                                        |
| ------------ | -------- | ------------------------------------------------------------------------------------------------------------------ |
| **.zip**     | ZIP      | Arquivo compactado que agrupa vários arquivos em um só, reduzindo espaço; muito comum em backups e transferências. |
| **.rar**     | RAR      | Arquivo compactado avançado, com maior compressão que o ZIP; menos compatível nativamente no Linux (mas funciona). |

---

#### 4. Executáveis e Instaladores

| **Extensão**           | **O que é**                                                                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **.iso**               | Imagem completa de um sistema ou disco; usada para instalar ou testar sistemas operacionais (Ubuntu, Windows, Proxmox, etc.).            |
| **.deb**               | Pacote instalável para sistemas baseados em Debian/Ubuntu; contém software pré-compilado com dependências.                               |
| **.rpm**               | Pacote instalável para sistemas baseados em Red Hat/Fedora; semelhante ao `.deb`, mas para outra família de Linux.                       |
| **.tar.gz / .tar.bz2** | Arquivos compactados que agrupam vários arquivos e pastas; no Linux, `.tar.gz` é padrão para backups e distribuição de software.         |
| **.sh**                | Script de shell que pode instalar software ou executar comandos sequenciais; precisa de permissão de execução.                           |
| **.AppImage**          | Executável portátil para Linux; não precisa instalar nem depender de pacote do sistema, basta tornar o arquivo executável e rodar.       |
| **.run**               | Instalador autônomo para Linux; funciona parecido com `.exe`, normalmente para drivers ou softwares que não vêm em pacote `.deb`/`.rpm`. |
| **.flatpak**           | Formato de pacote universal e sandboxed; funciona em várias distribuições Linux.                                                         |
| **.snap**              | Pacote universal gerenciado pelo Snap Store; contém todas as dependências do app para rodar isoladamente.                                |


---

### ⚠️ O Perigo das Extensões Ocultas

Por padrão, muitos sistemas escondem a extensão. No seu servidor, **sempre ative a visualização de extensões**.

> **Por que?** Um arquivo chamado `script.sh.txt` não vai rodar como um script, ele vai abrir como um bloco de notas. O sistema sempre olha o que vem por **último**.

---

### 💡 Dica de Ouro: "Tudo é Texto"

No Linux, quase todos os arquivos de configuração (as extensões da primeira tabela) são, no fundo, **arquivos de texto simples**.

Você pode abrir um `.yaml`, `.conf` ou `.sh` com qualquer editor de texto não precisa de programa especial, só o terminal.”

---

### 🧠 Resumo rápido

- A extensão define **quem abre o quê**.

- Na auto hospedagem, você vai morar dentro de arquivos **.yml** e **.conf**.

- Cuidado com extensões duplas; o que vale é o que vem depois do **último ponto**.
