# Portfólio de Caio Ferreira

Site em Astro com meus laboratórios de AWS, vídeos e uma página sobre mim.

## Rodar localmente

Com Node.js 24 e npm:

```sh
npm ci
npm run dev
```

Use `npm run build` para gerar o site estático em `dist/` e `npm run preview` para conferir o resultado.

## Publicar no GitHub Pages

Em **Settings → Pages**, selecione **GitHub Actions** como fonte. O workflow roda após um push em `master` e também pode ser disparado manualmente.

O conteúdo da página inicial fica em `src/pages/index.astro`. A página Sobre mim fica em `src/pages/aboutme.md`.
