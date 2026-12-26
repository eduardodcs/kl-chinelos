# K&L Havaianas Personalizadas

Site da K&L: catálogo de pins, simulação do chinelo e pedido pelo WhatsApp.

No ar em: https://kl-chinelos.eddcesilva.workers.dev

## Como está organizado

- `site/`: tudo o que vai para o ar (página, imagens, `_headers`, `404.html`).
- `site/index.html`: a página inteira, com o estilo e o código da simulação.
- `site/pins-1.webp` e `site/pins-2.webp`: as fotos dos 273 pins, em grade de 16 colunas × 9 linhas (blocos de 240 px). P1 a P144 ficam na primeira, P145 a P273 na segunda.
- `wrangler.jsonc`: diz à Cloudflare que o Worker `kl-chinelos` publica a pasta `site/`.

## Publicação

A Cloudflare (Workers Builds) publica sozinha a cada push na branch `main`.
Cada pull request ganha um endereço de prévia, para conferir antes de juntar.

Para testar ou publicar do seu computador, sem passar pelo GitHub (precisa do Node.js):

```
npm install
npm run dev      # abre o site em http://localhost:8787
npm run deploy   # publica no Worker kl-chinelos
```

A versão do Wrangler fica fixa no `package-lock.json`, então o computador e a Cloudflare usam a mesma.

## Ao trocar imagens

Os endereços das imagens têm `?v=6` no `index.html`. Se trocar `pins-1.webp`, `pins-2.webp`,
`logo.jpg` ou `exemplo.jpg`, aumente esse número para os celulares não mostrarem a versão antiga.
