# Instructivo: publicar y posicionar tu home

## 1. Personalizar (5 min)
1. Abre `index.html` y busca todos los `[CORCHETES]`: nombre, ciudad, usuario de GitHub y redes. Reemplázalos en el `<title>`, metas, JSON-LD y `sitemap.xml` / `robots.txt`.
2. Colores: bloque `:root` al inicio del `<style>`. Tipografías: variables `--f-*`.
3. Logos: guarda los archivos en `assets/` y reemplaza cada `<span class="ph">logo</span>` por `<img src="assets/logo-diseno.svg" alt="Logo diseño [Tu Nombre]">`.
4. Enlaces: `./diseno/`, `./dibujo/`, `./fotografia/`. Si tus portafolios son otros repositorios, pon la URL completa (ej. `https://tuusuario.github.io/portafolio-diseno/`).
5. Imagen para redes: crea `assets/og.jpg` (1200x630 px) con tu nombre.

## 2. GitHub Pages
- **Repositorio recomendado:** crea uno llamado exactamente `TU-USUARIO.github.io`. La URL será `https://TU-USUARIO.github.io/` (sin nombre de repo, la más fuerte para SEO).
- Sube `index.html`, `robots.txt`, `sitemap.xml`, `assets/`. Si los portafolios viven en carpetas, no toques sus archivos: solo añade los nuevos.
- Repositorio > Settings > Pages > Source: *Deploy from a branch*, rama `main`, carpeta `/ (root)`. Espera 1-3 minutos.
- Activa **Enforce HTTPS**.
- **Mejor opción SEO:** dominio propio con tu nombre (`tunombre.com` o `.co`). En Pages > Custom domain escribe tu dominio y configura en tu proveedor un registro `CNAME` hacia `TU-USUARIO.github.io`. Luego cambia todas las URLs del código al dominio nuevo.
- Nombre del usuario/repositorio: usa tu nombre real, sin guiones bajos ni números si es posible.

## 3. Google Search Console
1. Entra a https://search.google.com/search-console con tu cuenta de Google.
2. **Añadir propiedad > Prefijo de URL** y pega `https://TU-USUARIO.github.io/` (con tu dominio propio, usa "Dominio" y verifica por DNS).
3. Verificación (método "Etiqueta HTML"): copia la metaetiqueta `<meta name="google-site-verification" content="...">`, pégala dentro del `<head>` de `index.html`, publica en GitHub y pulsa **Verificar**. Deja la etiqueta para siempre.
4. **Sitemaps** > escribe `sitemap.xml` > Enviar.
5. **Inspección de URL** > pega tu home > **Solicitar indexación**. Repite con `/diseno/`, `/dibujo/` y `/fotografia/`.
6. Indexar puede tardar de unos días a un par de semanas. Revisa **Páginas** para ver errores.

## 4. Que Google reconozca tu nombre como profesional
- Usa **exactamente el mismo nombre** en el `<title>`, `<h1>`, JSON-LD, redes y portafolios.
- En el JSON-LD (`sameAs`) enlaza todos tus perfiles reales (Instagram, Behance, LinkedIn, GitHub). Y desde cada uno enlaza de vuelta a tu home.
- Cada portafolio debe tener su propio `<title>` único con tu nombre y disciplina (ej. "Fotografía — [Tu Nombre]") y un enlace de vuelta a la home.
- Escribe texto real visible (una biografía de 2-3 frases en alguno de tus portafolios): Google entiende texto mejor que imágenes.
- `alt` descriptivo en todas las imágenes de los portafolios.
- Consigue enlaces desde sitios reales: tu universidad, Behance, Instagram, medios, colaboradores.
- Crea un perfil de Google Business solo si ofreces servicios en una ubicación.
- Validar datos estructurados: https://validator.schema.org y https://search.google.com/test/rich-results
- Nada garantiza aparecer en el panel de conocimiento o en respuestas de IA, pero nombre consistente + datos estructurados + enlaces cruzados es lo que más ayuda.

## 5. Verificación final
- Abre cada tarjeta y confirma que lleva a su portafolio.
- Prueba en móvil real y con PageSpeed Insights (https://pagespeed.web.dev).
- Busca en Google `site:TU-USUARIO.github.io` para ver qué ya está indexado.
