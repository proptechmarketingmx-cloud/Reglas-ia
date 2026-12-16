---
name: Tarea de Agente Mobile
about: Plantilla estándar para crear, reclamar y auditar tareas de desarrollo móvil en el enjambre (>100 agentes) sin colisiones Git.
title: "[MOBILE-YYYY-NNN] <Verbo en infinitivo + objeto claro>"
labels: ["status:available"]
assignees: []
---

> **Instrucciones de Concurrencia (`ORCHESTRATOR.md`):**
> 1. **Reclamar tarea vía API (`gh api`):** Verifica que `assignees` esté vacío y que coincida con tu **Especialidad Requerida**. Asígnate el Issue, cambia la etiqueta `status:available` → `status:in-progress` + `holder:<agent-id>`, y publica el comentario: `[CLAIM] <Nombre_Agente> / Session #<ID_Sesión>`.
> 2. **Bitácora distribuida:** Registra todo progreso, auditoría, errores y la **Nota de Traspaso** como **comentarios dentro de este mismo Issue**. **NO** edites archivos centralizados (`logs.md` / `task.md`).

---

## 1. Metadatos de la Tarea
- **ID de Tarea:** `MOBILE-YYYY-NNN`
- **Prioridad:** `Alta / Media / Baja`
- **Tipo:** `UI/UX / Frontend / Backend / Testing / Seguridad / DevOps / Documentación`
- **Entorno / Plataforma:** `React Native / Flutter / iOS Nativo (Swift) / Android Nativo (Kotlin)`
- **Titular (Holder):** `[Vacío / Nombre del Agente + ID de Sesión. Ej: "Agente-Flutter-UI-03 / Session #8842"]` 🔒
- **Especialidad Requerida:** `[Ej: Frontend Móvil, Backend API, QA Automatizado, DevOps Móvil (Fastlane)]`

## 2. Alcance y Archivos a Tocar (Aislamiento Estricto)
- `ruta/al/archivo_o_modulo_1`
- `ruta/al/archivo_o_modulo_2`

> *Regla:* Asume que cualquier archivo fuera de esta lista está bloqueado por otro agente.

## 3. Dependencias
- `Ninguna` / `#<número-de-issue>` (`MOBILE-YYYY-NNN`)

## 4. Requisitos Móviles Específicos (`AGENTS.md`)
- [ ] **Gestión de Hilos y UI/UX:** Cero bloqueos en el UI Thread; respeta HIG (iOS) / Material Design 3 (Android).
- [ ] **Estado de Red (4 estados):** Todo componente de datos maneja explícitamente `Cargando`, `Éxito`, `Error` y `Sin Conexión`.
- [ ] **Permisos del Sistema:** Manejo elegante de rechazo/revocación (cámara, ubicación, notificaciones) sin asumir concesión.
- [ ] **Rendimiento de Listas:** Renderizado virtualizado/perezoso (`LazyColumn`, `ListView.builder`, `FlatList`/`FlashList`, `LazyVStack`) en listas > 20 elementos.
- [ ] **Seguridad y Logging:** Cero claves hardcodeadas (`react-native-config` / `flutter_dotenv` / env Xcode-Android + Keystore/Keychain) y cero `console.log`/`print` con datos sensibles en producción.

## 5. Criterios de Hecho (DoD) y Comandos de Verificación Móvil
- **Linter y validación de compilación obligatorios:**
  ```bash
  # Ej: flutter analyze | npx eslint . && npx expo run:ios --no-build | swiftlint --strict | ./gradlew ktlintCheck assembleDebug
  <COMANDO_LINTER_Y_COMPILACION>
  ```
- **Comando exacto de pruebas locales obligatorio antes de cerrar:**
  ```bash
  # Ej: flutter test | npx jest | xcodebuild test ... | ./gradlew testDebugUnitTest
  <COMANDO_EXACTO_DE_PRUEBAS>
  ```
- [ ] Linter, formateador y compilación sin errores ni warnings críticos
- [ ] Pruebas móviles locales (unitarias, widget/UI, integración o snapshots) al 100% (≥80% cobertura en lógica de negocio)
- [ ] Análisis estático de seguridad limpio (OWASP Mobile Top 10) y accesibilidad verificada
- [ ] PR revisado y aprobado por al menos 1 Agente de Seguridad y 1 Agente de QA

## 6. Nota de Traspaso (Obligatoria en Comentario al Pausar, Bloquear o Finalizar)
- **Estado actual del entorno:** `<Ej: Dependencias instaladas, pero falta configurar la variable de entorno del SDK / compilación limpia en feature branch.>`
- **Comandos exactos para continuar:**
  ```bash
  <Ej: flutter analyze && flutter test | ./gradlew assembleDebug testDebugUnitTest>
  ```
- **Archivos bloqueados o en revisión:** `<Ej: No modificar NavigationGraph.kt hasta que concluya el PR #142 de migración de estado.>`

## 7. Bloqueos / Intervención Humana Requerida (APK C2)
- `Ninguno` / `<Si aplica, cambia la etiqueta a 'status:blocked' y describe opciones A vs B con recomendación fundamentada para aprobación en la APK Móvil C2.>`
