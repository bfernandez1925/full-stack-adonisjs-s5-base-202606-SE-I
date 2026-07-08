# Auditoría de documentación — FlowSync

> **Fecha:** 2026-07-08
> **Repo auditado:** `full-stack-adonisjs-s5-base-202606-SE-I` (fork personal, Módulo 5)
> **Alcance:** documentación existente contrastada contra código real en `main`
> **Formato:** informe estructurado por tipo de documentación

---

## Tabla de auditoría

| # | Tipo de documentación | Estado | Observación | Ubicación |
|---|---|---|---|---|
| 1 | README raíz | ✅ Presente y útil | Cubre arranque rápido backend y frontend, estructura del monorepo, tabla de endpoints y flujo OpenSpec. Permite arrancar el proyecto desde cero sin necesidad de buscar en otro sitio. | `README.md` |
| 2 | README backend | ✅ Presente y útil | Documenta stack, scripts disponibles, estructura de carpetas y convenciones internas. Coherente con el código real. | `backend/README.md` |
| 3 | README frontend | ⚠️ Ausente | No existe `frontend/README.md`. No hay instrucciones específicas para el frontend más allá de lo que recoge el README raíz. Para una sesión de onboarding real sería una carencia. | — |
| 4 | PRD | ✅ Presente y completo | Cubre resumen ejecutivo, usuario objetivo, requisitos funcionales por módulo, no funcionales, stack, criterios de éxito y riesgos conocidos. Es el documento de referencia del producto. | `docs/PRD.md` |
| 5 | Memoria de proyecto / contexto IA | ✅ Presente y útil | `CLAUDE.md` contiene stack, comandos, convenciones y restricciones en un formato consultable por copilotos. Coherente con el código real. | `CLAUDE.md` |
| 6 | Spec de autenticación (OpenSpec) | ✅ Presente y alineada | Describe los 4 endpoints de autenticación (`register`, `login`, `logout`, `profile`) con requirements y scenarios Given/When/Then. Contraste con `routes.ts` y controllers: todo lo que describe la spec existe en el código. | `openspec/specs/authentication/spec.md` |
| 7 | Spec de usuarios (OpenSpec) | ⛔ Divergencia spec↔código | La spec documenta 3 requirements: `GET /users`, `GET /users/:id` y **`GET /users/active`**. Los dos primeros están implementados. **El tercero (`GET /api/v1/users/active`) no existe ni en `routes.ts` ni en `users_controller.ts`**: el controller solo tiene los métodos `index` y `show`. El campo `last_seen_at` sí existe en el modelo y la migración (y el login lo actualiza), lo que hace la divergencia realista: el dato está, el endpoint no. | `openspec/specs/users/spec.md` vs `backend/app/controllers/users_controller.ts` + `backend/start/routes.ts` |
| 8 | Configuración de OpenSpec | ✅ Presente | `openspec/config.yaml` define el schema `spec-driven` y el contexto del proyecto. Coherente con el resto de la documentación. | `openspec/config.yaml` |
| 9 | Comandos y skills de IA | ✅ Presente (doble) | Los slash commands `opsx:propose`, `opsx:apply`, `opsx:archive`, `opsx:explore` y `opsx:sync` están instalados tanto para Claude Code (`.claude/`) como para Cursor (`.cursor/`). La documentación de uso está en el README raíz. | `.claude/commands/`, `.cursor/commands/` |
| 10 | ADRs (Architecture Decision Records) | ⚠️ No hay ninguno | El `docs/README.md` los menciona como "se añaden en sesiones posteriores". En este punto del proyecto no existe ningún ADR. Las decisiones de diseño relevantes (SQLite vs. otra BD, access tokens vs. JWT, scrypt para contraseñas) no están registradas en ningún documento. | — |
| 11 | Tests | ⚠️ Infraestructura presente, sin casos | Existe `backend/tests/bootstrap.ts` con la configuración de Japa (assert, apiClient, pluginAdonisJS) y los scripts `npm run test`. No hay ningún archivo de test con casos reales escritos. La estructura está lista para escribir tests, pero el coverage es 0. | `backend/tests/bootstrap.ts` |
| 12 | Documentación de modelos y esquema de BD | ⚠️ Solo en migraciones | El modelo de datos (tabla `users` con `id`, `full_name`, `email`, `password`, `last_seen_at`, `created_at`, `updated_at`) existe en las migraciones pero no hay ningún diagrama ER ni documento que describa el esquema de datos en lenguaje de producto. El PRD menciona los campos de las tareas pero no hay tabla de tareas aún. | `backend/database/migrations/` |
| 13 | Documentación del contrato de salida (API shape) | ⚠️ Solo en specs OpenSpec | El shape de las respuestas (`{ user, token }`, `{ users }`, `{ revoked: true }`) está documentado en las specs de OpenSpec pero no hay un OpenAPI/Swagger ni colección de Postman/Bruno exportable. No se puede hacer una llamada de prueba a la API sin leer el código o la spec. | `openspec/specs/*/spec.md` |
| 14 | `.env.example` | ✅ Presente | El backend incluye `.env.example` con las variables necesarias. El frontend incluye `.env.example` con `VITE_API_URL` apuntando al backend. El README explica el paso `cp .env.example .env`. | `backend/.env.example`, `frontend/.env.example` |

---

## Top 3 de carencias

**1. Divergencia spec↔código en `GET /api/v1/users/active` (crítico)**
La spec de usuarios documenta un endpoint que no existe en el código. Cualquier consumidor de la API que lea la spec esperará poder llamar a ese endpoint y recibirá un 404. En un equipo real, esta divergencia generaría bugs de integración y desconfianza en la documentación. Es la carencia más grave porque afecta a la fiabilidad de la documentación como fuente de verdad.

**2. Ausencia total de tests con casos reales**
La infraestructura de Japa está configurada, pero no hay ni un solo test escrito. Los scenarios documentados en las specs de OpenSpec (12 scenarios en total entre autenticación y usuarios) no tienen cobertura automatizada. Esto convierte la documentación de comportamiento en especificación no verificable: un cambio en el código puede romper un behavior documentado sin que ningún sistema lo detecte.

**3. Sin ADRs para las decisiones de diseño relevantes**
Decisiones como el uso de SQLite (vs. PostgreSQL), access tokens opacos (vs. JWT), scrypt para contraseñas, o el patrón transformer para serialización no están registradas en ningún documento. Si alguien se incorpora al equipo o el proyecto evoluciona, no hay forma de saber por qué se tomaron esas decisiones, qué alternativas se descartaron y bajo qué razonamiento.

---

## Top 3 de fortalezas

**1. PRD completo y usable como fuente de verdad de producto**
El `docs/PRD.md` es uno de los documentos más trabajados del proyecto. Cubre todos los módulos del MVP con un nivel de detalle suficiente para derivar historias de usuario, incluye out-of-scope explícito, riesgos conocidos, criterios de éxito y glosario. En proyectos reales, tener un PRD de esta calidad en el repositorio (y no en una Confluence abandonada) es una ventaja operativa clara.

**2. Memoria de proyecto (`CLAUDE.md`) coherente con el código real**
El `CLAUDE.md` como contexto para copilotos de IA es una práctica que pocas organizaciones formalizan. En este repo está bien mantenida y alineada: los comandos documentados funcionan, las convenciones descritas se cumplen en el código (lógica en controllers, validación con VineJS, salida vía transformer). Esto reduce el riesgo de que la IA genere código que rompa las convenciones del proyecto.

**3. Arranque reproducible desde cero en menos de 5 comandos**
El README raíz tiene un "Arranque rápido" claro, sin ambigüedad, con los comandos exactos para levantar backend y frontend. El par `backend/.env.example` + `frontend/.env.example` hace que no haya secretos bloqueantes. Cualquier persona que clone el repo puede tener el proyecto corriendo en minutos sin necesitar preguntar a nadie.

---

> *Este artefacto forma parte de los entregables del Módulo 5. La auditoría se basa en inspección directa del código y la documentación en `main` a fecha 2026-07-08.*
