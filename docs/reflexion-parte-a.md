# Reflexión Parte A — Revisión del backlog de FlowSync

> Entregable de inicio de Módulo 5. Contraste del backlog generado en S4 con la perspectiva adquirida tras el directo de S4 y el contenido de S5.

---

## Ajustes que haría al backlog si lo rehiciese hoy

---

**Ajuste 1: Separar la lógica de sincronización de Calendar del módulo de CRUD**

Ajuste: Eliminar de las stories de "borrar tarea" y "cambiar estado" los criterios de aceptación que describen el comportamiento de Google Calendar, y centralizar esa cobertura únicamente en las stories del módulo de Sincronización.

Motivo: Al revisar el output, los criterios de sincronización aparecen duplicados en dos módulos distintos (CRUD y Sincronización). En un backlog real esto genera ambigüedad sobre en qué sprint se implementa, quién la testea y dónde se registra el bug si falla. Un criterio de aceptación solo debe vivir en una story.

---

**Ajuste 2: Convertir la story de ordenación en un spike antes de comprometerla**

Ajuste: Retirar la story de "ordenación por relevancia para hoy" del backlog ejecutable y sustituirla por una tarea de refinamiento (spike) cuyo output sea el criterio de ordenación acordado por el equipo, antes de redactar la story definitiva.

Motivo: El propio PRD delega el criterio exacto al equipo durante el refinamiento. Incluir una story sin ese criterio definido significa que no puede testearse: el criterio de aceptación dice "el sistema aplica algún criterio de ordenación consistente", lo cual no es verificable. Comprometer una story que no puede cerrarse con claridad es deuda de planificación desde el día 0.

---

**Ajuste 3: Añadir una story de validación de formato de email**

Ajuste: Incorporar una story explícita (o al menos criterios de aceptación en las stories de registro y login) que cubra qué ocurre cuando el usuario introduce un email con formato inválido.

Motivo: El PRD exige en los requisitos no funcionales que los errores de validación se muestren de forma comprensible. Sin embargo, ninguna story del output cubre el caso de un email malformado (por ejemplo, sin dominio o sin arroba). Es una funcionalidad concreta, verificable y que aparece en el primer flujo que cualquier usuario toca. Su ausencia en el backlog garantiza un gap en QA.

---

**Ajuste 4: Añadir una story o criterio para el comportamiento cuando el token de sesión expira en uso**

Ajuste: Incluir al menos un criterio de aceptación en la story de sesión/login que describa qué experimenta el usuario cuando su token expira mientras tiene la aplicación abierta y activa.

Motivo: El output generó la story de login con tres criterios centrados en el flujo feliz y el error de credenciales, pero ninguno cubre la expiración en uso. En producción, un token que expira sin manejo en el frontend produce un error 401 en crudo o una pérdida silenciosa de datos (por ejemplo, el usuario estaba editando una tarea). Este escenario afecta directamente a la calidad percibida del producto y su ausencia del backlog no es un olvido menor.

---

> Nota: estos ajustes se documentan como evidencia de que un plan es un documento vivo. No implican modificación del backlog generado en S4, que se conserva como entregable original de esa sesión.
