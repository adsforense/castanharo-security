# Castanharo Security — Site

## O que tem aqui
- `index.html` — página inicial
- `servicos.html` — serviços + contato
- `sobre.html` — sobre a empresa e o fundador (**edite os campos marcados com [colchetes]**)
- `blog/index.html` — índice do blog
- `blog/cis-controls-v8-o-que-e.html` — primeiro artigo publicado
- `assets/style.css` — todo o visual do site (cores, tipografia, componentes)
- `sitemap.xml` e `robots.txt` — arquivos técnicos de SEO, não precisam de edição no dia a dia

## Como publicar no Cloudflare Pages
1. Crie um repositório no GitHub (gratuito) e suba todos estes arquivos e pastas nele, mantendo a mesma estrutura.
2. No painel do Cloudflare, vá em **Workers e Pages → Criar → Pages → Conectar ao Git**.
3. Selecione o repositório. Em "Build settings", deixe o **framework preset em "None"** e o **diretório de build em vazio** (não há build — são arquivos estáticos).
4. Depois do primeiro deploy, vá em **Domínios personalizados** dentro do projeto Pages e adicione `castanharosecurity.com.br` (e `www.castanharosecurity.com.br`, se quiser).

## Como publicar um novo post no blog
1. Copie o arquivo `blog/cis-controls-v8-o-que-e.html` e renomeie para o novo assunto (ex: `blog/pentest-vs-assessment.html`).
2. Troque: `<title>`, a tag `<meta name="description">`, o `<h1>`, e o conteúdo do artigo (as tags `<h2>` e `<p>` dentro de `<article class="post">`).
3. Adicione um card novo em `blog/index.html` e na seção "Do blog" da `index.html`, apontando para o novo arquivo.
4. Adicione a nova URL em `sitemap.xml`.
5. Suba (`git push`) — o Cloudflare Pages publica automaticamente em 1-2 minutos.

Se preferir, me chame para cada novo post: você me passa o tema e um rascunho ou os pontos principais, eu escrevo o artigo já otimizado (título, meta description, estrutura de H2) e devolvo o arquivo `.html` pronto pra você só subir.

## Antes de publicar de verdade
- Edite `sobre.html`: nome, trajetória e certificações do fundador.
- Confirme se `contato@castanharosecurity.com.br` já está ativo no Zoho Mail — os botões de contato do site usam esse endereço.
- Depois de publicado, cadastre o site no **Google Search Console** e envie a URL do `sitemap.xml` — isso acelera a indexação no Google.
