# 📋 Lista Maestra de Tareas y Reclamaciones (Task Queue)

*Instrucción para Agentes: Esta lista representa la cola de trabajo lógica. Busca una tarea sin "Titular (Holder)". Al reclamarla, escribe tu ID de Agente único en el campo "Titular". No modifiques tareas con un Titular asignado sin coordinación explícita.*

---

## Plantilla Maestra de Tarea

**ID de Tarea:** `[Ej: OSINT-2026-001]`
**Título:** `[Descripción clara y concisa de la tarea]`
**Prioridad:** `[Alta / Media / Baja]`
**Titular (Holder):** `[Vacío / ID del Agente que reclamó la tarea]` 🔒
**Estado:** `[Pendiente / En Progreso / Bloqueado / Completado]`

**Alcance y Archivos a tocar:**
- `[Ruta o recurso específico 1]`
- `[Ruta o recurso específico 2]`

**Criterios de Hecho (Definition of Done):**
- [ ] `[Criterio verificable 1, ej: Datos extraídos y saneados de PII]`
- [ ] `[Criterio verificable 2, ej: Pruebas de integración pasaron al 100%]`
- [ ] `[Criterio verificable 3, ej: Log de auditoría registrado en logs.md]`

**Nota de Traspaso:**
`[Resumen de 1-2 líneas de lo que el siguiente agente o el usuario humano en la APK debe saber. Obligatorio si se pausa o finaliza.]`

**Bloqueos / Intervención Humana Requerida:**
`[Ninguno / Describe el bloqueo específico que requiere aprobación desde la APK móvil]`

---

## Ejemplo de Tarea Activa

**ID de Tarea:** `OSINT-2026-042`
**Título:** Recolección y validación de subdominios para dominio objetivo "ejemplo-proptech.com"
**Prioridad:** Alta
**Titular (Holder):** `Agente-OSINT-Recolector-07` 🔒
**Estado:** En Progreso

**Alcance y Archivos a tocar:**
- Base de datos de grafos de amenazas (Nodo: Dominio)
- Herramienta de enumeración de subdominios (sandbox)

**Criterios de Hecho (Definition of Done):**
- [x] Enumeración completada sin exceder rate limits.
- [ ] Validación de subdominios activos realizada.
- [ ] Resultados saneados (sin PII) y enviados al bus de eventos.
- [ ] Log de auditoría registrado en `logs.md`.

**Nota de Traspaso:**
`Enumeración inicial completada. Se encontraron 150 subdominios. Pasando a fase de validación de puertos abiertos.`

**Bloqueos / Intervención Humana Requerida:**
`Ninguno por el momento.`