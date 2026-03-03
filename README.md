# Agência Criativa Web – Refatoração CSS

## 📌 Objetivo

Refatorar o CSS do projeto “Agência Criativa Web”, aplicando boas práticas de organização, modularização e padronização utilizando a metodologia BEM (Block, Element, Modifier).

---

## 🔧 Melhorias Implementadas

### ✔ Aplicação da metodologia BEM
As classes foram reorganizadas seguindo o padrão:

.bloco__elemento--modificador

Isso garante:
- Maior legibilidade
- Melhor manutenção
- Escalabilidade do projeto

---

### ✔ Organização do CSS em camadas

O arquivo foi estruturado da seguinte forma:

1. Variáveis
2. Reset e Base
3. Layout
4. Componentes
5. Responsividade

---

### ✔ Redução de especificidade

- Removidos seletores profundos como `.secao h2`
- Eliminados seletores dependentes de estrutura
- Substituição por classes específicas

---

### ✔ Criação de componentes reutilizáveis

Foram criados componentes genéricos reutilizáveis:

- `.card`
- `.button`
- `.form`
- `.section`
- `.layout-container`

Isso reduz repetição de código e melhora a escalabilidade.

---

### ✔ Responsividade mantida

O layout continua totalmente responsivo, utilizando:
- Flexbox
- CSS Grid
- Media Queries
- Unidades relativas

---

## 🚀 Tecnologias Utilizadas

- HTML5
- CSS3
- Flexbox
- Grid Layout
- Metodologia BEM

---

## 🎯 Resultado

O projeto agora possui:

- Código mais organizado
- Baixa especificidade
- Alta reutilização
- Melhor manutenção futura
- Estrutura escalável

---

Projeto desenvolvido para fins educacionais.