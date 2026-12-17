# Aula 05 — Finalizando o projeto com GitHub e Deploy

A busca passa a filtrar de verdade pelo que foi digitado, e o projeto vai para o GitHub e para a internet.

## O que foi feito

**Busca**

- `id="campo-pesquisa"` no campo de texto e `.value` para ler o que foi digitado. A variável segue o padrão **camelCase** (`campoPesquisa`), explicado pelo Gemini.
- `if` com `includes()` para mostrar só os atletas cujo título ou descrição têm o texto buscado.
- `toLowerCase()` no texto buscado e nos dados, para "rayssa" e "Rayssa" darem o mesmo resultado.
- Nova propriedade `tags` em cada atleta (por exemplo `"skate fada sk8"`), para achar pelo esporte ou por apelidos.
- Mensagens para busca vazia (*"Você precisa digitar o nome de um atleta ou esporte"*) e para busca sem resultado (*"Nada foi encontrado"*).
- O texto do campo mudou para *"Digite o nome do atleta ou esporte"*.

**GitHub e deploy**

- Criação do repositório no **GitHub** e envio dos arquivos pelo navegador (**Add file > Upload files**).
- README do projeto escrito com ajuda do Gemini.
- Publicação na **Vercel**, importando o repositório do GitHub.

## Código

| Arquivo | O que tem |
|---|---|
| [`app.js`](app.js) | Busca com `includes()`, `toLowerCase()` e as mensagens de "nada encontrado" |
| [`dados.js`](dados.js) | Lista dos atletas com `tags` |
| [`index.html`](index.html) | Campo com `id="campo-pesquisa"` e o novo texto de ajuda |
| [`style.css`](style.css) | Mesmo CSS das aulas anteriores |

Esses são os mesmos arquivos que estão na raiz do repositório, onde fica a versão publicada no GitHub Pages.

### Experimente

| Busca | Resultado |
|---|---|
| `rayssa` | Rayssa Leal |
| `judô` | Beatriz Souza (pela tag) |
| `ouro` | Beatriz Souza (pela descrição) e Rebeca Andrade (pela tag) |
| `tenis` | Nada foi encontrado |
