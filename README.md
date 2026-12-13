# Revela

Editor rápido de fotos: recorta, gira, ajusta luz, claridad y nitidez, filtros, quita o reemplaza el fondo con IA (en tu dispositivo), edita por lote y por carpeta, y exporta a JPG o PNG. Todo ocurre en el navegador; las fotos no se suben a ningún servidor.

## Publicar gratis con GitHub Pages
1. En github.com crea un repositorio nuevo (por ejemplo `revela`), público.
2. Sube **todo el contenido de esta carpeta** (arrastra los archivos a la página del repositorio → *Add file → Upload files*). Incluye `.nojekyll` si tu sistema lo muestra; si no, no pasa nada.
3. Ve a *Settings → Pages*. En *Build and deployment* elige *Deploy from a branch*, rama `main`, carpeta `/ (root)`, y guarda.
4. Espera 1–2 minutos. Tu app quedará en `https://TU-USUARIO.github.io/revela/`.

Los archivos pesados (`ort-wasm-simd.wasm` ≈ 10 MB y `u2netp.json` ≈ 6 MB) están por debajo del límite de 25 MB que acepta la subida web de GitHub.

## Instalarla como app
Abre la dirección en el teléfono: en Android, menú ⋮ → *Instalar app*; en iPhone, Compartir → *Añadir a pantalla de inicio*. Después de la primera visita funciona también sin internet (la IA se guarda tras usarla una vez).

## Notas
- Si cambias archivos y publicas de nuevo, sube el número de `VERSION` en `sw.js` para que los usuarios reciban la actualización.
- Alternativas igual de gratis: arrastra esta carpeta a https://app.netlify.com/drop, o conéctala a Cloudflare Pages.
