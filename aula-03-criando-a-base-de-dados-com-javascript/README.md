# Aula 03 — Criando a base de dados com JavaScript

Os textos dos atletas saem do HTML e vão para uma lista de objetos em JavaScript, que vai servir de "base de dados" para a busca.

## O que foi feito

- Variáveis com `let` e tipos de dados (texto, número e booleano), com explicações do Gemini.
- **Listas** (arrays) e acesso por posição: `dados[0]`, `dados[1]`...
- **Objetos** com as propriedades `titulo`, `descricao` e `link`, um para cada atleta.
- O Gemini gerou a lista com os três atletas. O link da Beatriz Souza veio como `[link da Beatriz Souza na Wikipédia ou outro site relevante]` e foi trocado pelo link de verdade.
- Criação do `dados.js`, carregado **antes** do `app.js` para a variável `dados` já existir quando o `app.js` rodar.
- Testes no console com `console.log(dados)`, `console.log(dados[0])` e `console.log(dados[0].titulo)`.

## Código

| Arquivo | O que tem |
|---|---|
| [`dados.js`](dados.js) | Lista `dados` com Rayssa Leal, Beatriz Souza e Rebeca Andrade |
| [`app.js`](app.js) | `console.log(dados)` |
| [`index.html`](index.html) | Mesmo HTML da aula 2, agora carregando o `dados.js` |
| [`style.css`](style.css) | Mesmo CSS das aulas anteriores |

Os cartões ainda estão escritos no HTML. Na aula 4 eles passam a ser gerados a partir do `dados.js`.
