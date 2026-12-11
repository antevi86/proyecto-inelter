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