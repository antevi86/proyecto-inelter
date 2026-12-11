## Justificación de la estructura semántica y el uso de scope
Para garantizar que la tabla comparativa de calibres de magnetotérmicos sea plenamente accesible y cumpla con los estándares de diseño web semántico, se han tomado las siguientes decisiones de estructuración:

Uso de <caption>: Se ha incorporado al inicio de la tabla para describir de forma clara el propósito de los datos mostrados ("Tabla comparativa de calibres de magnetotérmicos y sección de cable"), permitiendo que los lectores de pantalla anuncien el contexto general antes de iniciar la lectura de celdas.

Encabezados de columna (scope="col"): Se han aplicado en los elementos <th> de la sección <thead> (Calibre nominal, Poder de corte, Sección de cable, Curva, Uso de vivienda). Esto indica de forma unívoca que cada cabecera rige toda su columna vertical.

Encabezados de fila (scope="row"): Se han implementado en la primera celda de cada fila del cuerpo (<tbody>) para identificar el modelo de magnetotérmico (ej. "Magnetotérmico 10A"). De este modo, cualquier tecnología de asistencia vincula el dato numérico o descriptivo horizontal con su componente eléctrico correspondiente.

2. Decisiones sobre la fusión de celdas (rowspan y celdas comunes)
Dado que el poder de corte (6 kA) y la curva de disparo (C) son comunes para las cuatro gamas de magnetotérmicos expuestas en la tabla, se ha utilizado el atributo rowspan="4" para evitar redundancias de datos en el código HTML.

Los atributos de accesibilidad por teclado (tabindex="0") se han distribuido exclusivamente en las celdas de datos (<td>) para permitir una navegación secuencial fluida y estructurada mediante la tecla Tab sin alterar el orden lógico de lectura.


## Reflexión sobre el Uso de Inteligencia Artificial

Durante el desarrollo de esta práctica se ha utilizado un asistente de Inteligencia Artificial como herramienta de apoyo pedagógico y tutoría técnica, siguiendo una metodología de trabajo guiada:

* **Ámbito de uso:**
  * Consulta de dudas conceptuales sobre la jerarquía semántica en tablas complejas y atributos de accesibilidad (`scope`, `tabindex`).
  * Asistencia en la resolución y depuración de errores sintácticos detectados en el validador oficial del W3C.
  * Planteamiento estructurado del protocolo de pruebas de navegación accesible.

* **Criterio propio y validación manual:**
  * En ningún momento se ha realizado una copia pasiva de código; cada bloque ha sido analizado, redactado y verificado manualmente en el editor VS Code.
  * Todas las pruebas de navegación con teclado y las comprobaciones en los validadores oficiales (Nu Html Checker y Schema.org) han sido ejecutadas de forma independiente para asegurar el cumplimiento estricto de la rúbrica.

* **Conclusión:**
  El uso de la IA ha funcionado como un soporte formativo que ha reforzado la asimilación práctica de los estándares HTML5 y las pautas WCAG de accesibilidad web.


## Reflexión crítica

  Durante la práctica asumí íntegramente la redacción de la estructura HTML5 y la decisión técnica de emplear encabezados semánticos con scope="col" y scope="row" para garantizar la accesibilidad. La IA sugirió una sobrecarga de atributos id y headers individuales en cada celda de datos; sin embargo, rechacé esa propuesta por resultar innecesaria y redundante dada la jerarquía clara de la tabla. El correcto funcionamiento y criterio propio quedan demostrados mediante la navegación secuencial por teclado con tabindex="0" y la superación limpia del validador W3C sin errores. En un escenario futuro con un volumen mayor de datos técnicos, implementaría la etiqueta colgroup para optimizar la agrupación estructural de columnas.