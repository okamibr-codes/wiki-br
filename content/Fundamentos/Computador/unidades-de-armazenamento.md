## 💾 Entendendo Bytes, GB, TB e cia

Quando você ouve que um pendrive tem _32 GB (GigaBytes ou Gigas)_  ou um HD tem _1 TB (Terabyte ou Tera)_, está ouvindo uma **medida de armazenamento de dados** ou seja, **quanto de informação aquele dispositivo consegue guardar**.

Tudo o que existe num computador, como texto, foto, música, vídeo, sistema, jogo, aplicativo, etc é feito de **dados**, e esses dados são medidos em **bytes**.

---

### 🧱 O que é um Byte?

Um **byte (B)** é a menor unidade prática de informação.  
Ele representa **um único caractere**, como uma letra, número ou símbolo.

Por exemplo:

- A letra **A** → ocupa **1 byte**

- A palavra **“Oi”** → ocupa **2 bytes**

- Um texto com **1.000 letras** → ocupa cerca de **1 KB**

Mas o computador não entende letras, ele entende **bits**.

---

### ⚙️ Bit vs Byte

| Unidade  | Símbolo | O que representa                | Observação                                  |
| -------- | ------- | ------------------------------- | ------------------------------------------- |
| **Bit**  | b       | Menor unidade possível (0 ou 1) | É como um “interruptor” ligado ou desligado |
| **Byte** | B       | 8 bits juntos                   | É a base de toda medida de armazenamento    |

> 💡 **Resumo fácil:**  
> 8 bits = 1 byte  
> Ou seja, o computador lê o mundo em blocos de 8 “sim/não”.

---

### 📏 Escala das Unidades de Armazenamento

À medida que juntamos mais bytes, formamos unidades maiores:

| Unidade      | Sigla | Equivalência (binário) | Equivalência (decimal) | Exemplo do dia a dia           |
| ------------ | ----- | ---------------------- | ---------------------- | ------------------------------ |
| **Byte**     | B     | 1                      | 1                      | 1 letra                        |
| **Kilobyte** | KB    | 1 024 bytes            | 1 000 bytes            | Um pequeno texto (.txt)        |
| **Megabyte** | MB    | 1 024 KB               | 1 000 KB               | Uma música MP3                 |
| **Gigabyte** | GB    | 1 024 MB               | 1 000 MB               | Um filme em boa qualidade      |
| **Terabyte** | TB    | 1 024 GB               | 1 000 GB               | Um HD comum                    |
| **Petabyte** | PB    | 1 024 TB               | 1 000 TB               | Servidores de grandes empresas |
| **Exabyte**  | EB    | 1 024 PB               | 1 000 PB               | Escala de datacenters globais  |

---

### 📊 Por que o “1 TB” nunca é 1 TB de verdade?

Quando você compra um HD ou SSD de **1 TB**, o sistema mostra **931 GB**.  
Isso acontece porque **os fabricantes usam o sistema decimal (1000)**, enquanto o **computador usa o sistema binário (1024)**.

Exemplo rápido:

- Fabricante diz: `1 TB = 1.000.000.000.000 bytes`

- Computador entende: `1 TB = 1.099.511.627.776 bytes`

Então o sistema mostra menos — mas o espaço real está ali.  
É só uma diferença de **conta**.

> 📚 Dica: o termo técnico para o sistema binário é **“Tebibyte (TiB)”**, mas quase ninguém usa fora de ambientes técnicos.

---

### 📦 Comparando o que cabe em cada unidade

| Unidade    | O que dá pra guardar                                          |
| ---------- | ------------------------------------------------------------- |
| **1 KB**   | Um pequeno texto (.txt)                                       |
| **1 MB**   | Uma música ou uma imagem HD                                   |
| **1 GB**   | Um episódio de série em boa qualidade                         |
| **10 GB**  | Uma temporada curta ou alguns jogos simples                   |
| **100 GB** | Vários filmes ou uma biblioteca de fotos                      |
| **1 TB**   | Centenas de filmes, milhares de músicas ou um backup completo |
| **10 TB**  | Um servidor doméstico com mídias, backups e máquinas virtuais |

---

### 🧠 Em resumo

- Tudo é feito de **bits (0 e 1)**.

- **8 bits = 1 byte**, e a partir daí você vai subindo na escala (KB → MB → GB → TB → PB…).
   
- **Fabricantes usam base 10 (1000)**, **sistemas usam base 2 (1024)** — por isso os números não batem.

- Saber isso evita confusão na hora de montar seu servidor, planejar backups ou escolher um disco.
   
## 📚 Leia também:

[Explicação sobre o que é RAID](raid.md)