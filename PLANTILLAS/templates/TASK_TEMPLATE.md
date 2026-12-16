# 📋 Plantilla de Tarea (`TASK_TEMPLATE.md`)

> *Nota: Para crear tareas operativas en el repositorio, utiliza directamente la plantilla de GitHub Issue en `.github/ISSUE_TEMPLATE/tarea_agente.md` y sigue el protocolo de `ORCHESTRATOR.md`.*

---

**ID de Tarea:** `[PREFIJO-YYYY-NNN, ej: MOBILE-2026-044]`
**Título:** `[Verbo en infinitivo + objeto claro y conciso]`
**Prioridad:** `[Alta / Media / Baja]`
**Estado (Etiqueta GitHub):** `[status:available / status:in-progress / status:blocked / status:in-review / status:done]`
**Tipo:** `[UI/UX / Frontend / Backend / Testing / Seguridad / DevOps / Documentación]`
**Entorno / Plataforma:** `[React Native / Flutter / iOS Nativo (Swift) / Android Nativo (Kotlin)]`

**Titular (Holder):** `[Nombre del Agente + ID de Sesión. Ej: "Agente-Flutter-UI-03 / Session #8842"]` 🔒
**Especialidad Requerida:** `[Ej: Frontend Móvil, Backend API, QA Automatizado, DevOps Móvil (Fastlane)]`

**Alcance y Archivos a tocar (Aislamiento Estricto):**
- `[Ruta o módulo específico 1]`
- `[Ruta o módulo específico 2]`

**Dependencias:**
- `[Ninguna / #Issue previo requerido]`

**Reglas Móviles Aplicables (`AGENTS.md`):**
- [ ] Gestión de hilos y UI/UX: Cero bloqueos en el UI Thread; respeta HIG / Material Design 3
- [ ] Estado de Red: Maneja explícitamente `Cargando`, `Éxito`, `Error` y `Sin Conexión`
- [ ] Permisos del sistema: Manejo elegante de rechazo/revocación (sin asumir concesión)
- [ ] Rendimiento de listas: Renderizado virtualizado/perezoso para > 20 elementos
- [ ] Seguridad y logging: Cero claves hardcodeadas (`react-native-config` / `flutter_dotenv` / env Xcode-Android) y cero `console.log`/`print` sensibles en producción

**Criterios de Hecho (DoD) y Comandos de Verificación:**
- **Linter y validación de compilación obligatorios:**
  ```bash
  [Ej: flutter analyze | npx eslint . && npx expo run:ios --no-build | swiftlint --strict | ./gradlew ktlintCheck assembleDebug]
  ```
- **Comando exacto de pruebas locales obligatorio:**
  ```bash
  [Ej: ./gradlew testDebugUnitTest | flutter test | xcodebuild test ... | npx jest]
  ```
- [ ] Compilación, linter y formateador sin errores ni warnings críticos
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
`[Ninguno / Etiquetar el Issue como 'status:blocked' y describir opciones A vs B con recomendación fundamentada]`
