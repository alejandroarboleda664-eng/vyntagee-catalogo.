# VYNTAGEE — Catálogo web

Sitio estático responsive para publicar en Cloudflare Pages. El contenido se separa en archivos JSON para que Pages CMS pueda editar precios, textos, paquetes y portafolio desde un panel visual.

## Archivos
- `index.html`, `styles.css`, `script.js`: sitio.
- `data/site.json`: datos de marca y contacto.
- `data/services.json`: servicios y tarifas.
- `data/packages.json`: paquetes.
- `data/portfolio.json`: proyectos.
- `.pages.yml`: configuración de Pages CMS.
- `assets/`: subir aquí las imágenes del portafolio.

## Publicar
1. Descomprime este ZIP.
2. Sube todos los archivos a un repositorio nuevo de GitHub.
3. En Cloudflare, Workers & Pages → Create → Pages → Connect to Git.
4. Selecciona el repositorio. Para HTML estático usa comando de build `exit 0` y directorio de salida `/` (o el directorio raíz indicado por Cloudflare).
5. Publica. Cloudflare te dará una URL `pages.dev`.

## Editar visualmente
1. Entra a https://app.pagescms.org/ e inicia sesión con GitHub.
2. Selecciona el repositorio de VYNTAGEE.
3. Pages CMS leerá `.pages.yml`.
4. Edita Datos generales, Servicios y tarifas, Paquetes integrales o Portafolio.
5. Guarda. El cambio se registra en GitHub y Cloudflare Pages vuelve a publicar el sitio al detectar el commit.

## Importante
- No subas secretos, contraseñas ni tokens al repositorio.
- El contenido inicial de portafolio tiene espacios pendientes: reemplázalos con fotos/videos reales de VYNTAGEE.
- Los precios son la propuesta aprobada en la conversación; confirmar alcance y condiciones antes de contratar.
- Cloudflare Pages ofrece plan gratuito con límites. El dominio propio se compra aparte.
