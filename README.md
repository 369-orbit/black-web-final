# 369 Black — Landing (blackapp.369holdings.world)

Sitio estático (HTML + CSS + JS sin dependencias). Archivos:

- `index.html` — página completa
- `assets/` — imágenes y logotipos
- `CNAME` — dominio personalizado para GitHub Pages
- `.nojekyll` — evita el procesamiento de Jekyll

## Publicar en GitHub Pages

```bash
git init
git add .
git commit -m "369 Black landing v2"
git branch -M main
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin main
```

1. En GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
2. En el DNS de `369holdings.world`, crear un registro **CNAME**: `blackapp` → `<usuario>.github.io`.
3. En **Settings → Pages → Custom domain** confirmar `blackapp.369holdings.world` y activar **Enforce HTTPS**.

## Editar contacto

En `index.html`, buscar `const CONTACT=` (correo, teléfono y enlace de WhatsApp).

## Notas de contenido

Las imágenes de las secciones de referencias son ilustrativas (producto y diseño) y no representan proyectos ejecutados por 369 Black. Las cifras de Realty ONE Group deben validarse con sus publicaciones oficiales antes de su distribución externa.
