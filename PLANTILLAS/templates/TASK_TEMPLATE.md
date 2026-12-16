# 📋 Plantilla de Tarea (`TASK_TEMPLATE.md`)

> *Nota: Para crear tareas operativas en el repositorio, utiliza directamente la plantilla de GitHub Issue en `.github/ISSUE_TEMPLATE/tarea_agente.md`. Esta plantilla de referencia refleja exactamente los mismos campos obligatorios.*

---

**ID de Tarea:** `[PREFIJO-YYYY-NNN, ej: MOBILE-2026-044]`
**Título:** `[Verbo en infinitivo + objeto claro y conciso]`
**Prioridad:** `[Alta / Media / Baja]`
**Titular (Holder / GitHub Assignee):** `[Vacío / @usuario + ID del Agente en comentario [CLAIM]]` 🔒
**Estado (Etiqueta GitHub):** `[pendiente / en-progreso / bloqueado / en-revision / completado]`
**Tipo:** `[UI/UX / Frontend / Backend / Testing / Seguridad / DevOps / Documentación]`
**Plataforma:** `[Android / iOS / Flutter / React Native]`

**Alcance y Archivos a tocar (Aislamiento Estricto):**
- `[Ruta o módulo específico 1]`
- `[Ruta o módulo específico 2]`

**Dependencias:**
- `[Ninguna / #Issue previo requerido]`

**Reglas Móviles Aplicables:**
- [ ] Gestión de hilos: Cero bloqueos en el UI Thread (operaciones de red/DB asíncronas)
- [ ] Permisos del sistema: Manejo elegante de rechazo/revocación (sin asumir concesión)
- [ ] Conectividad: Estado `offline` o red intermitente manejado sin congelar la app
- [ ] Rendimiento de listas: Renderizado virtualizado/perezoso para > 20 elementos

**Criterios de Hecho (Definition of Done) y Comando de Pruebas:**
- **Comando exacto de pruebas locales obligatorio:**
  ```bash
  [Ej: ./gradlew testDebugUnitTest | flutter test | xcodebuild test ... | npx jest]
  ```
- [ ] Compilación exitosa sin warnings críticos
- [ ] Linter y formateador sin errores (`ktlint`/`swiftlint`/`dart analyze`/`eslint`)
- [ ] Comando exacto de pruebas móviles ejecutado y al 100% (≥ 80% cobertura en lógica de negocio)
- [ ] Seguridad verificada: sin secretos hardcodeados, Keystore/Keychain y Certificate Pinning intactos
- [ ] Accesibilidad verificada (`contentDescription` / `accessibilityLabel`)
- [ ] Comentario de cierre y Nota de Traspaso publicados en el **GitHub Issue** (NO editar `logs.md`)

**Nota de Traspaso (Publicar como comentario en el GitHub Issue):**
- **Estado actual del entorno:** `[Ej: Dependencias instaladas, pero falta configurar la variable de entorno del SDK / compilación limpia en rama feature.]`
- **Comandos exactos para continuar:**
  ```bash
  [Ej: ./gradlew assembleDebug && ./gradlew testDebugUnitTest]
  ```
- **Archivos bloqueados o en revisión:** `[Ej: No modificar el archivo de enrutamiento hasta que se complete la migración de estado en PR #142.]`

**Bloqueos / Intervención Humana Requerida (APK C2):**
`[Ninguno / Etiquetar el Issue como 'bloqueado' y describir opciones A vs B con recomendación fundamentada]`
