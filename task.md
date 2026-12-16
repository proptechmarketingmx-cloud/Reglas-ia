> [!WARNING]
> **ARCHIVO OBSOLETO (DEPRECATED) — PROHIBIDO EDITAR PARA NUEVAS TAREAS**
> Para evitar conflictos de fusión (merge conflicts) entre más de 100 agentes trabajando en paralelo, la cola centralizada de tareas (`list.md` / `task.md`) ha sido reemplazada por **GitHub Issues**.
> - Crea y reclama tareas usando `.github/ISSUE_TEMPLATE/tarea_agente.md`.
> - Consulta `AGENTS.md` y `Readme.md` para el flujo vigente.

---

# 📋 [OBSOLETO] Lista Maestra de Tareas y Reclamaciones (Archivo Histórico)

*Instrucción para Agentes: Esta lista representa la cola de trabajo lógico para desarrollo de apps móviles. Busca una tarea sin "Titular (Holder)". Al reclamarla, escribe tu ID de Agente único en el campo "Titular". No modifiques tareas con un Titular asignado sin coordinación explícita.*

---

## Plantilla Maestra de Tarea

**ID de Tarea:** `[Ej: MOBILE-2026-001]`
**Título:** `[Descripción clara y concisa de la tarea]`
**Prioridad:** `[Alta / Media / Baja]`
**Titular (Holder):** `[Vacío / ID del Agente que reclamó la tarea]` 🔒
**Estado:** `[Pendiente / En Progreso / Bloqueado / En Revisión / Completado]`
**Tipo:** `[UI/UX / Frontend / Backend / Testing / Seguridad / DevOps / Documentación]`

**Alcance y Archivos a tocar:**
- `[Ruta o módulo específico 1]`
- `[Ruta o módulo específico 2]`

**Dependencias:**
- `[ID de tarea que debe completarse antes, si aplica]`

**Criterios de Hecho (Definition of Done):**
- [ ] `[Criterio verificable 1, ej: Código compilado sin warnings]`
- [ ] `[Criterio verificable 2, ej: Tests unitarios pasan al 100%]`
- [ ] `[Criterio verificable 3, ej: Linter sin errores]`
- [ ] `[Criterio verificable 4, ej: Seguridad: sin credenciales hardcodeadas]`
- [ ] `[Criterio verificable 5, ej: Log de auditoría registrado en logs.md]`

**Nota de Traspaso:**
`[Resumen de 1-2 líneas de lo que el siguiente agente o el usuario humano en la APK debe saber. Obligatorio si se pausa o finaliza.]`

**Bloqueos / Intervención Humana Requerida:**
`[Ninguno / Describe el bloqueo específico que requiere aprobación desde la APK móvil]`

---

## Ejemplo de Tarea Activa

**ID de Tarea:** `MOBILE-2026-042`
**Título:** Implementar pantalla de login con autenticación biométrica
**Prioridad:** Alta
**Titular (Holder):** `Agente-Frontend-Android-07` 🔒
**Estado:** En Progreso
**Tipo:** Frontend

**Alcance y Archivos a tocar:**
- `app/src/main/java/com/proptech/login/LoginScreen.kt`
- `app/src/main/java/com/proptech/login/BiometricAuthManager.kt`
- `app/src/main/res/layout/activity_login.xml`

**Dependencias:**
- `MOBILE-2026-040` (Backend de autenticación completado)

**Criterios de Hecho (Definition of Done):**
- [x] UI implementada siguiendo Material Design 3
- [x] Integración con BiometricPrompt API
- [x] Fallback a PIN/patrón si biometría no disponible
- [ ] Tests unitarios de BiometricAuthManager pasan al 100%
- [ ] Tests de UI del flujo de login pasan
- [ ] Linter (ktlint) sin errores
- [ ] Sin credenciales hardcodeadas (verificación de seguridad)
- [ ] Log de auditoría registrado en `logs.md`

**Nota de Traspaso:**
`UI completada y funcional. BiometricAuthManager integrado. Falta completar tests de UI y verificación final de seguridad.`

**Bloqueos / Intervención Humana Requerida:**
`Ninguno por el momento.`