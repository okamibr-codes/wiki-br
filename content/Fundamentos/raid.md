# 💾 RAID: Explicação Detalhada por Tipo

**RAID** (Redundant Array of Independent Disks) é uma tecnologia que junta **vários discos físicos para funcionar como um só**.  
O objetivo pode ser **aumentar a segurança dos dados**, **melhorar o desempenho**, ou ambos dependendo de como os discos são organizados no arranjo (nível de RAID). 

---

## 🧠 Como o RAID Funciona

Em vez de ter vários discos independentes, o RAID faz com que eles **trabalhem juntos**. Isso pode ser feito de diferentes maneiras:

- **Distribuir os dados entre os discos** para acelerar leitura/escrita.  
- **Criar redundância**, guardando informações de segurança (paridade) ou cópias dos dados.  
- **Misturar ambos**, para ter segurança *e* desempenho.

---

## 🔢 Tipos de RAID mais usados

### 🟦 **RAID 0 – Striping (Sem redundância)**

- **O que acontece:** os dados são **divididos em partes e espalhados entre os discos**.  
- **Pontos fortes:** capacidade elevada e rapidez para acessar informações.  
- **Ponto fraco:** **se um disco falhar, tudo é perdido** não há cópia nem proteção.    
- **Discos mínimos:** 2
- **Exemplo numérico:** 2 discos de 2 TB → **4 TB utilizáveis**.  

📌 *Resumo:* fácil, mas arriscado.

![RAID 0 IMAGEM](https://www.datastorage.com.br/assets/img/post/raid-0-post-tudo-sobre-raid-datastorage-2401.webp)

---

### 🟩 **RAID 1 – Mirroring (Espelhamento)**

- **O que acontece:** cada disco tem **uma cópia exata dos dados do outro**.  
- **Pontos fortes:** se um disco falhar, o outro mantém tudo funcionando.  
- **Ponto fraco:** você **perde metade do espaço total**, pois tudo é duplicado.  
- **Exemplo numérico:** 2 discos de 2 TB → **2 TB utilizáveis**.  
- **Observação:** o disco de espelhamento precisa ser do mesmo tamanho ou superior.
- **Discos mínimos:** 2 

📌 *Resumo:* seguro, simples e ideal pra proteção básica.

![RAID 1 IMAGEM](https://www.datastorage.com.br/assets/img/post/raid-1-post-tudo-sobre-raid-datastorage-1974.webp)

---

### 🟨 **RAID 5 – Striping com Paridade**

- **O que acontece:** os dados são divididos entre os discos, e um espaço extra é usado para **paridade**, informação que permite recuperar dados se um disco falhar.  
- **Pontos fortes:** equilíbrio entre desempenho, espaço e segurança.  
- **Ponto fraco:** gravação é mais lenta porque a paridade precisa ser calculada, e se o disco falhar a reconstrução demora. 
- **Exemplo numérico:** 5 discos de 4 TB → **16 TB utilizáveis** (1 disco usado para paridade).    
- **Discos mínimos:** 3 

📌 *Resumo:* bom para segurança com eficiência.

![RAID 5 IMAGEM](https://www.datastorage.com.br/assets/img/post/raid-5-strip-set-com-paridade-post-tudo-sobre-raid-datastorage-790.webp)

---

### 🟪 **RAID 6 – Paridade Dupla**

- **O que acontece:** semelhante ao RAID 5, mas com **duas paridades** espalhadas pelos discos, permitindo que **até dois discos falhem ao mesmo tempo** sem perda de dados.  
- **Pontos fortes:** tolerância maior a falhas.  
- **Ponto fraco:** menos espaço útil e desempenho um pouco menor que RAID 5.  
- **Exemplo numérico:** 4 discos de 4 TB → **8 TB utilizáveis** (2 discos usados para paridade).   
- **Discos mínimos:** 4 

📌 *Resumo:* mais seguro que RAID 5, ideal para grandes volumes.

![RAID 6 IMAGEM](https://www.datastorage.com.br/assets/img/post/raid-6-dupla-paridade-post-tudo-sobre-raid-datastorage-9286.webp)

---

### 🟫 **RAID 10 (1+0) – Espelhamento + Striping**

- **O que acontece:** combina **espelhamento** (como no RAID 1) com **distribuição de dados** (como no RAID 0).  
  - Primeiro os discos são **espelhados em pares**.  
  - Depois os pares são **“striped”** para performance.  
- **Pontos fortes:** muito rápido **e** resistente a falhas.  
- **Ponto fraco:** você usa **metade do espaço**, e precisa de **pelo menos 4 discos**.  
- **Exemplo numérico:** 4 discos de 2 TB → **4 TB utilizáveis** (metade do espaço espelhado).  
- **Discos mínimos:** 4 

📌 *Resumo:* ótimo equilíbrio entre segurança e desempenho.

![RAID 10 IMAGEM](https://www.datastorage.com.br/assets/img/post/raid-10-post-tudo-sobre-raid-datastorage-5725.webp)

---

## 🧠 Níveis RAID mais avançados

Além dos níveis acima, existem níveis híbridos que combinam RAID 0 com 5 ou 6:

- **RAID 50 (5+0):** combina vários grupos RAID 5 e os espalha como RAID 0, alta performance + tolerância moderada a falhas.  
- **RAID 60 (6+0):** combina grupos RAID 6 com RAID 0, mais tolerância a falhas ainda.

Esses níveis são usados em grandes servidores e data centers robustos. :contentReference[oaicite:7]{index=7}

---

## 💡 Visão prática

- 🔒 **RAID não é backup:** RAID protege contra falha de disco, *não contra exclusão acidental ou corrupção de arquivo*.  
- 💾 RAID 1 e 10 são ótimos para **segurança imediata**.  
- ⚙️ RAID 5 e 6 equilibram **segurança, desempenho e espaço**.  
- ⚡ RAID 0 é só para **velocidade**, sem segurança.

---

## 📌 Resumão

> RAID é uma forma de fazer vários discos “trabalharem juntos” para que seus dados fiquem **mais seguros e/ou mais rápidos**.  
> Cada tipo tem trade-offs diferentes — a escolha depende de **seu objetivo** (segurança, desempenho, espaço ou combinação). 

---

## 🔹 Considerações importantes

- RAID **não substitui backup**. Ainda é bom ter cópias externas dos seus arquivos.  
- Prefira **discos iguais** (mesma marca e modelo) para reduzir problemas.  
- RAID 0 é só pra desempenho; nunca use sem **backup**.  

---

💬 **Resumo rápido:**  
> RAID = combinar discos pra ganhar segurança, desempenho ou ambos.  
> Cada nível tem vantagens e custos diferentes, escolha de acordo com a prioridade do seu servidor.

