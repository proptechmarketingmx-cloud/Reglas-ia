# 📋 Plantilla de Tarea (`TASK_TEMPLATE.md`)

*Copia este bloque al crear una nueva tarea en `task.md` / `list.md`. Todo agente debe respetar estrictamente los campos de Titular (Holder), Alcance y Criterios de Hecho.*

---

**ID de Tarea:** `[PREFIJO-YYYY-NNN, ej: MOBILE-2026-044]`
**Título:** `[Verbo en infinitivo + objeto claro y conciso]`
**Prioridad:** `[Alta / Media / Baja]`
**Titular (Holder):** `[Vacío / ID del Agente que reclamó la tarea]` 🔒
**Estado:** `[Pendiente / En Progreso / Bloqueado / En Revisión / Completado]`
**Tipo:** `[UI/UX / Frontend / Backend / Testing / Seguridad / DevOps / Documentación]`

**Alcance y Archivos a tocar:**
- `[Ruta o módulo específico 1]`
- `[Ruta o módulo específico 2]`

**Dependencias:**
- `[Ninguna / ID de tarea previa requerida]`

**Criterios de Hecho (Definition of Done):**
- [ ] Compilación exitosa sin warnings críticos
- [ ] Linter y formateador sin errores (`ktlint`/`swiftlint`/`eslint`/`dart analyze`)
- [ ] Tests unitarios pasan al 100% (cobertura ≥ 80% en lógica de negocio)
- [ ] Tests de UI / integración pasan (si aplica)
- [ ] Verificación de seguridad: sin secretos hardcodeados ni fallos OWASP críticos
- [ ] Pruebas de accesibilidad y performance verificadas
- [ ] Log de auditoría registrado en `logs.md`

**Nota de Traspaso:**
`[Resumen ejecutivo de 1-2 líneas para el siguiente agente o el supervisor humano en la APK C2.]`

**Bloqueos / Intervención Humana Requerida:**
`[Ninguno / Describe el bloqueo, opciones A/B y recomendación según ESCALATION_PROTOCOL.md]`
