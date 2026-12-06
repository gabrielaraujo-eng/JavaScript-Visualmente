# JavaScript Visualmente

![Banner do JavaScript Visualmente](public/assets/javascript-visualmente-og-v2.png)

![Top Language](https://img.shields.io/github/languages/top/gabrielaraujo-eng/JavaScript-Visualmente)
![Languages Count](https://img.shields.io/github/languages/count/gabrielaraujo-eng/JavaScript-Visualmente)
![Code Size](https://img.shields.io/github/languages/code-size/gabrielaraujo-eng/JavaScript-Visualmente)
![Repository Size](https://img.shields.io/github/repo-size/gabrielaraujo-eng/JavaScript-Visualmente)
![Link Checker](https://github.com/gabrielaraujo-eng/JavaScript-Visualmente/actions/workflows/link-checker.yml/badge.svg)
![Deploy Status](https://github.com/gabrielaraujo-eng/JavaScript-Visualmente/actions/workflows/pages.yml/badge.svg)

## Sobre o projeto

O **JavaScript Visualmente** é um site gratuito para aprender JavaScript praticando. Ele foi feito para quem está começando e quer entender o que o código faz sem precisar instalar programas.

No site, cada aula explica uma ideia de JavaScript e mostra um exemplo. Você pode alterar o código, clicar em **Rodar código** e ver o resultado na hora.

## O que dá para aprender

O site possui aulas sobre:

- `console.log`, variáveis e tipos de dados;
- contas, comparações e decisões com `if` e `else`;
- repetições com `for`;
- funções;
- arrays e objetos;
- JSON e dados estruturados;
- mudanças em páginas com DOM;
- tratamento de erros;
- `async`, `await` e promessas;
- ideias básicas de HTTP e APIs.

Os exemplos usam situações simples, como estoque, entregas, rotas, formulários e dados do navegador. A referência de dados e dos exemplos de backend é o diretório [Curso_senai/2_termo/BACKEND](https://github.com/gabrielaraujo-eng/Curso_senai/tree/main/2_termo/BACKEND), que reúne atividades de JavaScript e Node.js, módulos, JSON, leitura e gravação de arquivos, dependências, manutenção, estoque, produção, logística e orientação a objetos. O JavaScript Visualmente apenas consulta essa referência; o repositório do Curso SENAI não é alterado por este projeto e o site não é um material oficial do SENAI.

Além da trilha guiada, o site mantém um catálogo de referência com 50 experimentos organizados em três grupos recolhíveis: JavaScript essencial, JavaScript no navegador e JavaScript para backend. Cada item combina uma explicação curta, código editável e um desafio para continuar testando.

A barra lateral também traz a seção **Tags mais usadas**, com atalhos para `console`, `const`, `function`, `array`, `object`, `class`, `DOM`, `eventos`, `fetch`, `async`, `await`, `Promise`, `JSON`, `import`, `Node.js` e `Error`. No celular, use o botão **☰ Recursos** no cabeçalho para abrir essa barra.

## O que é o playground?

O playground é a área em que você testa o código.

1. Escolha uma aula.
2. Leia a explicação.
3. Altere o código no editor.
4. Clique em **Rodar código**.
5. Observe a saída e tente o desafio proposto.

O código é executado dentro de uma área separada do site. Isso evita que o exemplo altere a página principal. O código digitado não é enviado para um servidor.

### Navegação e filtros

Use a busca e os filtros por trilha para encontrar uma aula. Os cabeçalhos dos três grupos podem ser recolhidos individualmente, e o botão **Recolher** minimiza o catálogo inteiro para liberar espaço ao laboratório. No celular, **☰ Recursos** abre a barra lateral sem sair da página.

## Como usar o site

Você pode usar o site diretamente pelo navegador:

- [Abrir o JavaScript Visualmente no GitHub Pages](https://gabrielaraujo-eng.github.io/JavaScript-Visualmente/);
- [Baixar o projeto completo em formato ZIP](https://github.com/gabrielaraujo-eng/JavaScript-Visualmente/archive/refs/heads/main.zip).

O arquivo ZIP contém o site completo. Depois de baixar, extraia a pasta e abra o `index.html`. Para usar todas as aulas corretamente, prefira o link do GitHub Pages, porque ele já abre o projeto em um endereço web.
Ao abrir o site pelo GitHub Pages, o navegador pode oferecer a opção **Instalar app**. Use essa opção para adicionar o JavaScript Visualmente como aplicativo ao computador ou celular. Dependendo do navegador e do dispositivo, ela também pode aparecer como **Adicionar à tela inicial** no menu do navegador.

## Arquivos principais

- `index.html`: página principal do site.
- `public/style.css`: cores, tamanhos, layout e versão para celular.
- `public/script.js`: busca, filtros, tema, progresso e execução do código.
- `public/data/lessons.json`: textos e exemplos das aulas.
- `public/assets/`: favicon e banner usado nas redes sociais e prévias de compartilhamento.
- `robots.txt` e `sitemap.xml`: arquivos que ajudam os buscadores a encontrar o site.
- `.github/workflows/pages.yml`: verificação automática dos arquivos do projeto.

O projeto usa apenas **HTML, CSS e JavaScript**. Não usa TypeScript, framework, banco de dados ou servidor próprio.

## Compartilhamento e SEO

O site possui título, descrição, canonical, dados estruturados `LearningResource`, Open Graph e Twitter Card em `index.html`. A arte fonte do banner está em `public/assets/javascript-visualmente-og-v2.png`, e a versão JPEG leve usada nas miniaturas de compartilhamento está em `public/assets/javascript-visualmente-og-v2.jpg`. `robots.txt` aponta para o `sitemap.xml`, e o manifesto mantém os dados necessários para a opção **Instalar app** do GitHub Pages.

## GitHub Pages

O projeto já possui `index.html` na raiz, que é o formato esperado pelo GitHub Pages. A versão online está disponível em [gabrielaraujo-eng.github.io/JavaScript-Visualmente](https://gabrielaraujo-eng.github.io/JavaScript-Visualmente/). O workflow do projeto verifica os arquivos e não exige Python ou outra instalação para quem só quer usar o site.

## Referências visuais

A organização e a apresentação foram inspiradas por projetos do próprio autor:

- [Matemática Blitz](https://github.com/gabrielaraujo-eng/matematica-blitz);
- [Provão Paulista 2027](https://github.com/gabrielaraujo-eng/provao-paulista-2027);
- [Laboratório Visual de HTML & CSS](https://loboratorio-html.vercel.app/).

Projeto acadêmico e autoral de Gabriel Araújo.

## Criador

Criado por [Gabriel Araújo](https://github.com/gabrielaraujo-eng).
