# Inelter - Portal Web de Suministros Eléctricos

* **Módulo:** 0373 LMSGI (Lenguajes de Marcas y Sistemas de Gestión de Información)
* **Curso:** 2026–2027 · Quincena 6
* **Entrega:** Publicación y Sincronización de Projectes Web amb GitHub i GitHub Pages
* **Web pública (GitHub Pages):** [https://antevi86.github.io/proyecto-inelter/](https://antevi86.github.io/proyecto-inelter/)

## 1. Descripción del Proyecto
El proyecto **Inelter** consiste en un portal web técnico orientado a la catalogación y consulta de especificaciones de aparamenta eléctrica y suministros de baja tensión, integrando las prácticas desarrolladas entre los Temas 2 y 4.

## 2. Estructura del Sitio (Temas 2 a 4)
El sitio web consta de páginas interconectadas mediante rutas relativas en minúsculas:

* `index.html`: Página de inicio y presentación corporativa con accesos al inventario general.
* `catalogo.html`: Listado de aparamenta y protecciones eléctricas en distribución y enlaces a fichas de detalle.
* `detalle.html`: Ficha técnica extendida del interruptor magnetotérmico estrecho (DPN) 16A Curva C.
* `tabla.html`: Tabla técnica comparativa de protecciones eléctricas según el REBT.
* `galeria/galeria.html`: Galería multimedia adaptativa (`srcset`, `sizes`, `<figure>`) y vídeo técnico.
* `formulario.html` y `contacto.html`: Formularios accesibles con `<fieldset>`, `<legend>` y validaciones nativas HTML5.

## 3. Decisiones Técnicas y Adaptación a GitHub Pages
* **HTML5 semántico y accesible:** Estructuración mediante etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<figure>`, `<footer>`) y asociación explícita `<label for="...">` con `id`.
* **Rutas relativas y nomenclatura Linux:** Todos los archivos y carpetas usan minúsculas sin espacios ni tildes, empleando rutas relativas (`/`) para evitar errores `404` en servidores Linux.
* **Adaptación de formularios (`POST` a `GET`):** GitHub Pages es un alojamiento exclusivamente estático y no ejecuta código de servidor (como PHP). Enviar un formulario con `method="post"` provoca un error `405 Method Not Allowed`, por lo que se ha adaptado a `method="get"` para permitir su funcionamiento en producción.