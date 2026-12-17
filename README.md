<h1 align="center">Imersão Dev com Gemini</h1>

<p align="center">
  Atletas do Brasil: um site de busca de atletas olímpicos feito com HTML, CSS e JavaScript, com o Gemini como ajudante.
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Imersao-Dev-Gemini/"><strong>🔗 Acesse o site</strong></a>
</p>

## 📌 Sobre

Fiz esse projeto acompanhando as aulas da **Imersão Dev com Gemini**, da **Alura** com o **Google**. Em cinco aulas, a imersão constrói do zero uma página de busca sobre atletas brasileiros das Olimpíadas de Paris 2024: começa com a estrutura em HTML, passa pelo CSS e termina com uma busca em JavaScript publicada na internet. O Gemini é usado o tempo todo para explicar código, gerar conteúdo e encontrar erros.

Cada pasta guarda o projeto do jeito que ele ficou no fim da aula, e a raiz do repositório tem a versão final.

| Aula | Tema | O que muda no projeto |
|---|---|---|
| 1 | [**Iniciando o projeto com HTML e CSS**](aula-01-iniciando-o-projeto-com-html-e-css/) | Estrutura da página, campo de busca, rodapé e o CSS |
| 2 | [**Estilizando o projeto com CSS**](aula-02-estilizando-o-projeto-com-css/) | Cartões de três atletas escritos no HTML e o primeiro `app.js` |
| 3 | [**Criando a base de dados com JavaScript**](aula-03-criando-a-base-de-dados-com-javascript/) | Lista de objetos com os atletas no `dados.js` |
| 4 | [**Implementando a funcionalidade de busca**](aula-04-implementando-a-funcionalidade-de-busca/) | Função `pesquisar()` que monta os cartões a partir dos dados |
| 5 | [**Finalizando o projeto com GitHub e Deploy**](aula-05-finalizando-o-projeto-com-github-e-deploy/) | Filtro pelo texto digitado, tags, GitHub e deploy |

## ✨ Funcionalidades

- Busca de atletas pelo **nome**, por palavras da **descrição** ou por **tags** (esporte e apelidos, como "fada" ou "judô").
- Busca sem diferença entre maiúsculas e minúsculas.
- Cartão para cada resultado, com descrição e link para a Wikipédia.
- Aviso quando a busca está vazia ou não encontra nenhum atleta.

## 📂 Onde está o código

```
index.html      página final
style.css       estilos
dados.js        lista de atletas
app.js          função de busca
aula-01-.../    index.html, style.css
aula-02-.../    index.html, style.css, app.js
aula-03-.../    index.html, style.css, app.js, dados.js
aula-04-.../    index.html, style.css, app.js, dados.js
aula-05-.../    mesmos arquivos da raiz
```

## ▶️ Como executar

Não precisa instalar nada. Abra o `index.html` (da raiz ou de qualquer aula) no navegador, ou use a extensão **Live Server** do VS Code, como nas aulas.

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript
- Gemini
- VS Code e Live Server
- GitHub e GitHub Pages

## 🧠 O que eu aprendi

- Montar uma página com `header`, `main`, `section` e `footer`
- Ligar CSS e JavaScript ao HTML e entender por que a ordem dos `<script>` importa
- Estilizar com **Flexbox**, Google Fonts, bordas arredondadas e sombras
- Usar **variáveis**, **listas** e **objetos** em JavaScript
- Pegar elementos com `getElementById` e trocar o conteúdo com `innerHTML`
- Gerar HTML com **template strings** e o laço `for...of`
- Filtrar dados com `if`, `includes()` e `toLowerCase()`
- Ler erros no **console** do navegador
- Usar o **Gemini** para explicar código, gerar dados e comentar funções
- Publicar um projeto no **GitHub**

## 🙏 Créditos

Esse é um projeto de estudo feito acompanhando as aulas da **Imersão Dev com Gemini**, da [**Alura**](https://www.alura.com.br/) em parceria com o [**Google**](https://gemini.google.com/). O layout, o CSS e o código vieram do material das aulas, e parte do conteúdo foi gerada pelo próprio Gemini durante as aulas. As descrições dos atletas foram escritas com o Gemini e os links levam à [**Wikipédia**](https://pt.wikipedia.org/).
