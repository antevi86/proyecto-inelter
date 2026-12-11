# Justificación Técnica y Decisiones de Diseño - Galería Inelter S.L.

## 1. Selección de Formatos y Resoluciones
- **Formato:** Se optó por formato estándar JPEG/PNG optimizado para compatibilidad universal con navegadores de escritorio y móviles.
- **Resoluciones implementadas:**
  - `photo-1-480w.jpg` (480 px): Orientada a dispositivos móviles en orientación vertical para reducir consumo de datos.
  - `photo-1-768w.jpg` (768 px): Diseñada para tablets y pantallas medianas.
  - `photo-1-1920w.jpg` (1920 px): Resolución de alta definición para pantallas de escritorio y monitores de alta densidad (HiDPI).

## 2. Estrategia Responsive (srcset y sizes)
- Se utiliza el atributo `srcset` junto con descriptores de ancho (`w`) para delegar en el navegador la elección del archivo óptimo en función del ancho del viewport y la densidad de píxeles del dispositivo.
- La directiva `sizes` define los puntos de ruptura (breakpoints):
  - `(max-width: 600px) 480px`
  - `(max-width: 1024px) 768px`
  - Valor por defecto: `1920px`

## 3. Rendimiento y Accesibilidad
- **Atributo loading="lazy":** Difiere la carga de recursos fuera del área visible inicial para optimizar el tiempo de carga (LCP).
- **Dimensiones explícitas (width y height):** Reservan el espacio correspondiente en el layout antes de la descarga para mitigar el desplazamiento de contenido acumulativo (CLS).
- **Texto alternativo:** Descripción contextual completa orientada a usuarios con lectores de pantalla o conexiones lentas.