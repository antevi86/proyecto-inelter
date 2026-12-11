# Registro de Procedencia, Autoría y Licencias de Recursos Multimedia

Este documento recoge la relación detallada de todos los recursos gráficos y audiovisuales integrados en el sitio web de **Inelter S.L.** (especialmente en `galeria.html`), justificando su procedencia, derechos de explotación y conformidad legal para la entrega académica de LMSGI.

---

## 1. Tabla de Control de Recursos

| Recurso (Archivo) | Tipo / Formato | Resolución / Tamaño | Autor / Origen | Licencia de uso | Enlace a términos / Fuente |
| :--- | :---: | :---: | :--- | :--- | :--- |
| `fachada-480.png` | Imagen (PNG) | 480 × 270 px | Elaboración propia (Inelter S.L.) | Creative Commons BY-SA 4.0 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es) |
| `fachada-768.png` | Imagen (PNG) | 768 × 432 px | Elaboración propia (Inelter S.L.) | Creative Commons BY-SA 4.0 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es) |
| `fachada-1920.png` | Imagen (PNG) | 1920 × 1080 px | Elaboración propia (Inelter S.L.) | Creative Commons BY-SA 4.0 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es) |
| `video_magnetotermico.mp4` | Vídeo (MP4 H.264) | 480 × 270 px (16:9) | Material demostrativo de taller | Uso educativo / Formativo | Archivo local del proyecto |

---

## 2. Fichas Descriptivas Individuales

### Recurso 1: Conjunto de Imágenes Responsivas (Fachada Inelter)
* **Archivos implicados:** `fachada-480.png`, `fachada-768.png`, `fachada-1920.png`.
* **Descripción del contenido:** Fotografía de la fachada principal y sede de la empresa Inelter S.L.
* **Propósito técnico:** Demostración de adaptación responsiva mediante descriptores de ancho (`srcset` con valores `480w`, `768w`, `1920w`) y selección por media queries con `sizes`.
* **Declaración de derechos:** Obra fotográfica propia asignada bajo licencia **Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)**. Se permite su distribución, remezcla y uso citando la autoría original.

### Recurso 2: Vídeo Demostrativo de Instalación
* **Archivo implicado:** `video_magnetotermico.mp4`.
* **Descripción del contenido:** Demostración de montaje técnico y conexionado de un interruptor magnetotérmico sobre carril DIN.
* **Propósito técnico:** Verificación de inserción multimedia mediante la etiqueta semántica `<video>` con atributos de control (`controls`), precarga eficiente (`preload="metadata"`) y dimensiones fijas para evitar cambios de diseño acumulados (CLS).
* **Declaración de derechos:** Recurso multimedia de taller cedido con fines estrictamente didácticos y de evaluación formativa dentro del ciclo DAW.

---

## 3. Coherencia con Metadatos Semánticos (JSON-LD)

Los derechos de autor y las licencias declaradas en este documento han sido integrados a nivel de código fuente en `galeria.html` mediante un bloque estructurado en formato **JSON-LD** (`Schema.org`), bajo los tipos `ImageGallery` e `ImageObject`:

* **Atributo `publisher`:** Identifica a la empresa titular (*Inelter S.L.*).
* **Atributo `license`:** Vincula formalmente la URL canónica de la licencia Creative Commons aplicada a la imagen de cabecera.