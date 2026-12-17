# Aula 04 — Implementando a funcionalidade de busca

Os cartões deixam de ser escritos à mão: o JavaScript monta o HTML a partir da lista `dados` quando o botão **Pesquisar** é clicado.

## O que foi feito

- `id="resultados-pesquisa"` na seção de resultados e `document.getElementById` para pegar ela no JavaScript.
- `innerHTML` para colocar HTML dentro da seção.
- **Template string** (crase) com `${dado.titulo}`, `${dado.descricao}` e `${dado.link}`.
- Laço `for...of` para criar um cartão para cada atleta, juntando tudo na variável `resultados` com `+=`.
- Função `pesquisar()` ligada ao botão com `onclick="pesquisar()"`.
- Os cartões fixos foram apagados do HTML. Agora a página abre vazia e mostra os atletas ao clicar.
- No fim, o Gemini comentou o código, linha a linha.

## Código

| Arquivo | O que tem |
|---|---|
| [`app.js`](app.js) | Função `pesquisar()` que gera os cartões com `for...of` e `innerHTML` |
| [`index.html`](index.html) | Seção de resultados vazia e botão com `onclick` |
| [`dados.js`](dados.js) | Mesma lista da aula 3 |
| [`style.css`](style.css) | Mesmo CSS das aulas anteriores |

> Nessa versão o botão ainda não filtra: ele mostra todos os atletas, independente do que foi digitado. O filtro entra na aula 5.
