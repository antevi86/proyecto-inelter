# Casos de prueba - Formulario Inelter

## CP-01: Envío con todos los campos válidos
- **Descripción:** Comprobar que el formulario se envía correctamente cuando todos los datos cumplen los requisitos.
- **Datos de entrada:**
    - Email: inelter@gmail.com
    - Teléfono: +34 654 698 632
    - Fecha de nacimiento: 09-06-93
    - Contraseña: Inelter2026*
- **Resultados esperados:** Se envíe correctamente todo el formulario.
- **Resultado obtenido:** Se envía correctamente el formulario.
- **Estado:** Superado

## CP-02: Envío sin el @ del email
- **Descripción:** Comprobar que el formulario no se envía correctamente cuando falta un @ en el mail
- **Datos de entrada:**
    - Email: ineltergmail.com
    - Teléfono: +34 654 698 632
    - Fecha de nacimiento: 09-06-93
    - Contraseña: Inelter2026*
- **Resultados esperados:** Nos de fallo por faltar una @ en el email.
- **Resultado obtenido:** Nos da fallo y nos sale un aviso que falta una @ en el email
- **Estado:** Superado

## CP-03: Envío sin el +34 del teléfono
- **Descripción:** Comprobar que el formulario no se envía correctamente cuando falta el +34 del teléfono
- **Datos de entrada:**
    - Email: inelter@gmail.com
    - Teléfono:  654 698 632
    - Fecha de nacimiento: 09-06-93
    - Contraseña: Inelter2026*
- **Resultados esperados:** Nos de fallo por faltar del +34 para saber que es español.
- **Resultado obtenido:** Nos da fallo y nos sale un aviso "busque la coincidencia en el formato solicitado".
- **Estado:** Superado

## CP-04: Envío con la contraseña demasiado corta
- **Descripción:** Comprobar que el formulario no se envía correctamente cuando la contraseña es demasiado corta
- **Datos de entrada:**
    - Email: inelter@gmail.com
    - Teléfono: +34 654 698 632
    - Fecha de nacimiento: 09-06-93
    - Contraseña: Inel
- **Resultados esperados:** Nos de fallo por no tener un mínimo de 8 caracteres la contraseña
- **Resultado obtenido:** Nos da fallo y nos sale un aviso "Prolonga este texto a 8 caracteres o más (en este momento tiene 4 caracteres)".
- **Estado:** Superado

## CP-05: Envío con la fecha posterior al limite permitido por el atributo
- **Descripción:** Comprobar que el formulario no se envía correctamente cuando la fecha es posterior al limite permitido
- **Datos de entrada:**
    - Email: inelter@gmail.com
    - Teléfono: +34 654 698 632
    - Fecha de nacimiento: 09-06-23
    - Contraseña: Inelter2026*
- **Resultados esperados:** No debe dejar seleccionar una fecha posterior
- **Resultado obtenido:** No deja seleccionar una fecha posterior al limite permitido que le hemos puesto
- **Estado:** Superado



## Tabla requisito → atributo

| Requisito | Atributo HTML5 | Validación cliente | Validación servidor |
| --- | --- | --- | --- |
| Email obligatorio | required type="email" | Navegador rechaza | SQL NOT NULL + regex |
| Teléfono patrón | pattern="^\+34 [0-9]{3} [0-9]{3} [0-9]{3}$" | Navegador rechaza | Backend regex |
| Fecha no futura | max="2008-11-23" | Navegador rechaza | Backend comparación |
| Contraseña 8+ chars | minlength="8" | Navegador rechaza | Backend length check |


# Decisiones de formulario

## Email
- **Requisito:** Formato válido, obligatorio
- **Decisión:** `type="email"` en lugar de `type="text"` + `pattern`
- **Razón:** Nativo, accesible, mejor UX (móvil abre teclado de email)

## Teléfono
- **Requisito:** Formato español
- **Decisión:** `type="tel"` + patrón regex específico
- **Razón:** Semanticidad (`tel`) + restricción clara

## Fecha de nacimiento
- **Requisito:** Mayor de 18, no futura
- **Decisión:** `type="date"` + atributo `max`
- **Razón:** Navegador maneja validación automáticamente