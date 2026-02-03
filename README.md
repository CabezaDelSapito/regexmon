---

# ⚔️ Sistema de Batalha — Regexmon

Este projeto implementa o **sistema de batalhas do Regexmon**, inspirado em jogos clássicos como *Pokémon Fire Red*, onde o jogador enfrenta criaturas utilizando **expressões regulares (regex)** como mecânica principal de combate.

As batalhas são **procedurais**, educativas e progressivas, focadas em ensinar regex de forma prática e desafiadora.

---

## 🌿 Encontro com Regexmon Selvagem

Ao caminhar pelo mapa, o jogador pode encontrar um **Regexmon selvagem** de forma aleatória.

<img width="1140" height="640" alt="Captura de tela 2026-02-02 184120" src="https://github.com/user-attachments/assets/edd38380-61d0-48ca-9d16-fe09ea120308" />

---

## 🆕 Início da Batalha

Ao encontrar um Regexmon:

* Um Regexmon é escolhido **aleatoriamente** dentre os disponíveis
* Seu **nome**, **nível** e **gênero** são gerados dinamicamente
* O **nível define a dificuldade da batalha**

<img width="1273" height="714" alt="Captura de tela 2026-02-02 184153" src="https://github.com/user-attachments/assets/d406eddd-6c61-47aa-9ff7-4e40b6026daa" />

---

## 🔄 Estrutura da Batalha

Cada batalha acontece em **2 turnos fixos**:

---

## 🗡️ Turno 1 — Ataque

No turno de ataque:

* O Regexmon anuncia uma **regex gerada aleatoriamente**
* O jogador deve **digitar uma palavra** que seja **reconhecida por essa regex**
* A regex de ataque é **única a cada batalha**, garantindo variedade e rejogabilidade

<img width="1269" height="706" alt="Captura de tela 2026-02-02 184217" src="https://github.com/user-attachments/assets/2f6d60c7-9ced-4c3f-b09b-a7aa70a28527" />

---

## 🛡️ Turno 2 — Defesa

No turno de defesa:

* O Regexmon apresenta um desafio contendo:

  * **3 palavras que devem ser aceitas**
  * **3 palavras que devem ser rejeitadas**
* O jogador deve **escrever uma regex** que:

  * Aceite **todas** as palavras corretas
  * Rejeite **todas** as palavras incorretas
* As palavras aceitas e rejeitadas são geradas a partir de **uma regex base aleatória**

<img width="1270" height="712" alt="Captura de tela 2026-02-02 184245" src="https://github.com/user-attachments/assets/f3ed59c3-9812-4cf6-b6e0-f756654867b5" />

---

## 🎲 Geração Procedural de Regexmons

* Atualmente existem **10 Regexmons diferentes**
* A cada batalha:

  * Um Regexmon é escolhido aleatoriamente
  * Seu **nome**, **nível** e **gênero** são gerados dinamicamente
* O **nível do Regexmon define o conjunto de regras disponíveis para geração das regex**

---

## 📈 Sistema de Dificuldade Progressivo

O sistema de dificuldade é dividido em **níveis cumulativos**.
👉 **Cada nível inclui todas as regras do nível anterior**, adicionando novos conceitos de regex gradualmente.

---

### 🟢 Nível 1

* Segmentos: mínimo 1, máximo 3
* Literais permitidos:

  * letras minúsculas
  * letras maiúsculas

---

### 🟡 Nível 2 *(Nível 1 +)*

* Segmentos: mínimo 2, máximo 4
* Classes de caracteres:

  * intervalos (`a-z`, `A-Z`, `0-9`)
  * classes negadas (`[^a-z]`, etc.)

---

### 🟠 Nível 3 *(Nível 2 +)*

* Quantificadores:

  * `*`, `+`, `?`
  * `{2}`, `{1,3}`

---

### 🔵 Nível 4 *(Nível 3 +)*

* Âncoras:

  * `^` (início)
  * `$` (fim)
  * `\b` (limite de palavra)

---

### 🔴 Nível 5 *(Nível 4 +)*

* Grupos (`(...)`)
* Alternação (`|`)
* Quantificadores avançados:

  * `+`, `{2}`
* Âncoras mantidas

---

### ⚫ Nível 6 *(Nível 5 +)*

* Classes negadas avançadas
* Quantificadores:

  * `*`, `+`, `{1,3}`
* Sequências de escape:

  * `.`, `\d`, `\w`, `\s`
  * `\D`, `\W`, `\S`
* Grupos, alternação e âncoras completas

---

## 🖥️ Ajustes Técnicos

### 🔧 Alterações incluídas neste PR

* Implementação completa do **sistema de batalha Regexmon**
* Geração procedural de ataques e desafios de defesa
* Sistema de dificuldade progressivo por nível
* **Ajuste da resolução do jogo** para melhorar a visualização da interface e dos textos durante as batalhas

---
