# Folheto Semanal - Blog Estático

## Descrição

Este é um blog estático, responsivo e otimizado para SEO, construído com HTML e CSS puros. O blog serve como um hub de conteúdo para o site principal, [cataloguethisweek.com](https://cataloguethisweek.com/), fornecendo análises descoladas, hacks de compras e guias detalhados sobre folhetos de supermercados de todo o mundo.

O projeto foi desenhado para ser leve, rápido e de fácil manutenção, sem depender de JavaScript ou frameworks externos. O tema atual é **"Bold & Colorful"** (Ousado e Colorido) com um tom de voz **"Trendy / Youthful"** (Moderno / Jovem), e o conteúdo está escrito em **Português do Brasil**.

## Características

-   **Totalmente Responsivo:** Design "mobile-first" que fica incrível em todos os dispositivos.
-   **Tema Ousado e Colorido:** Um design vibrante e energético com uma paleta de cores fortes (azul elétrico, magenta), a tipografia 'Poppins' e elementos de design modernos como gradientes e cartões arredondados.
-   **Otimizado para SEO:** Utiliza tags HTML semânticas (`<article>`, `<nav>`, `<aside>`), uma estrutura de cabeçalhos adequada e meta tags únicas para cada página para garantir alta visibilidade nos motores de busca.
-   **HTML e CSS Puros:** Sem JavaScript, garantindo tempos de carregamento super rápidos e manutenção simples.
-   **UI Consistente:** Um cabeçalho, layout e rodapé unificados em todas as páginas para uma experiência de usuário profissional e coesa.

## Estrutura de Arquivos

-   `index.html`: A página principal do blog.
-   `styles.css`: Um único arquivo CSS que contém todos os estilos para o site.
-   `offers.html`: Uma subpágina que oferece uma visão geral das categorias de ofertas disponíveis no site principal.
-   `about.html`: Uma subpágina que detalha a missão do Folheto Semanal.
-   `contact.html`: Uma subpágina com um formulário de contato.
-   `*.html` (ex., `ca-walmart-flyer.html`): Páginas de artigos individuais. Cada página é um arquivo HTML autocontido.

## Como Adicionar um Novo Artigo

1.  **Criar Novo Arquivo HTML:** Duplique um arquivo de artigo existente (ex., `us-costco-ad.html`) para usar como template. Nomeie-o descritivamente usando o formato `pais-marca-assunto.html`.
2.  **Atualizar Metadados:** Na seção `<head>`, altere o `<title>`, `<meta name="description">` e `<meta name="keywords">` em português para refletir o conteúdo do novo artigo.
3.  **Atualizar Cabeçalho do Artigo:** Altere o título `<h1>` e o parágrafo `.article-meta` (data de publicação, categoria).
4.  **Escrever o Conteúdo:** Substitua o conteúdo dentro do `div` `.article-content` com seu novo artigo em português. Use tags `<h2>`, `<h3>`, `<p>`, `<ul>` e `<ol>` para uma estrutura adequada.
5.  **Atualizar Chamada para Ação (CTA):** Altere o link e o texto na seção `.cta-section` para apontar para a página relevante em cataloguethisweek.com.
6.  **Atualizar Barras Laterais:** Para melhorar a linkagem interna, abra outras páginas de artigos e adicione um link para seu novo artigo no widget "Outros Guias Top" dentro da barra lateral `<aside>`.
7.  **Linkar da Página Principal:** Abra `index.html` e adicione um novo bloco `<article class="article-card">` na seção `.articles-grid`, linkando para seu novo arquivo HTML. Lembre-se de atualizar o título (em português) e o resumo.
