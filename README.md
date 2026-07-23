# Portfolio — Daniel Toro Oñate

Sitio estático hecho con [Astro](https://astro.build). Página única, español, tema oscuro.

## Desarrollo

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # genera dist/
npm run preview  # sirve dist/
```

## Deploy a GitHub Pages (user page)

1. Crea un repo llamado **`TU_USUARIO.github.io`**.
2. Reemplaza `USERNAME` en [`astro.config.mjs`](astro.config.mjs) por tu usuario:
   `site: 'https://TU_USUARIO.github.io'`.
3. Push a la rama `main`.
4. En el repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

El workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) compila y
publica automáticamente en cada push a `main`.

> Repo de **proyecto** (no user page): en `astro.config.mjs` agrega `base: '/NOMBRE_REPO/'`
> y usa `site: 'https://TU_USUARIO.github.io'`.

## Editar contenido

Todo el contenido vive en [`src/pages/index.astro`](src/pages/index.astro) (arrays al
inicio del archivo). Colores en [`src/styles/global.css`](src/styles/global.css).
Actualiza también la URL de LinkedIn (`linkedin`) en `index.astro`.
