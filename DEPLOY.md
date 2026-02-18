# Marea Negra Ink — Deploy rápido

## Live
- **URL:** https://marea-negra-ink.pages.dev
- **Plataforma:** Cloudflare Pages

## Deploy manual (Wrangler)

```bash
cd marea-negra-ink

CLOUDFLARE_API_TOKEN="<token>" npx wrangler pages deploy . \
  --project-name marea-negra-ink \
  --commit-dirty=true
```

**Token guardado en:**
```
C:\Users\Gonza\AppData\Roaming\xdg.config\.wrangler\config\default.toml
```

> El token expira. Si falla autenticá de nuevo con `npx wrangler login` en Windows y el token se actualiza en ese archivo.

## Deploy desde GitHub (automático)

El repo está conectado a Cloudflare Pages. Cada push a `master` hace deploy automático.

```bash
git add .
git commit -m "descripción del cambio"
git push origin master
```

## Estructura

```
marea-negra-ink/
├── index.html   ← todo el sitio (HTML + CSS + JS en un solo archivo)
└── img/         ← vacía, imágenes vienen de Unsplash via CDN
```

## Cloudflare

- **Account ID:** `4e42713a5767e69771e3581904f06a8b`
- **Project name:** `marea-negra-ink`
- **Dashboard:** https://dash.cloudflare.com/pages
