# 🤖 Reglas Globales para Agentes IA - Desarrollo Mobile (AGENTS.md)

Este archivo contiene las reglas innegociables de gobernanza y desarrollo móvil que TODO agente debe leer, internalizar y seguir antes de reclamar o ejecutar cualquier tarea en **GitHub Issues**.

---

## 1. Principios Fundamentales de Gobernanza y Concurrencia (100+ Agentes)
- **Jerarquía Maestro–Trabajador (`ORCHESTRATOR.md`):**
  - **1 Agente Orquestador (Manager):** Descompone el problema en GitHub Issues atómicos con alcance disjunto y define la **Especialidad Requerida**.
  - **N Agentes Especialistas:** Solo reclaman y ejecutan Issues abiertos que coincidan con su especialidad (`status:available`).
  - **Agentes de Revisión (QA + Seguridad):** Validan cada Pull Request antes de marcar `status:done`.
- **Gestión Distribuida vía GitHub Issues y `gh api` (Cero Conflictos Git):**
  - Las tareas NO se gestionan en archivos centralizados (`list.md`, `task.md` o `logs.md` están obsoletos).
  - **Reclamación Atómica:** Antes de iniciar, el agente debe asignarse el Issue vía API (`gh api` / `assignees`), cambiar etiquetas (`status:available` → `status:in-progress` + `holder:<agent-id>`) y publicar un comentario `[CLAIM] Titular: <ID_Agente> / Session #<ID_Sesión>`. Si ya existe otro `assignee` o `[CLAIM]` previo, suelta el Issue y toma otro.
  - **Bitácora y Traspaso:** Toda actividad, evidencia de pruebas, errores y la **Nota de Traspaso** se publican exclusivamente como **comentarios dentro del mismo Issue**.
- **Verifica, no asumas:** Antes de modificar código, lee los archivos de tu alcance. Antes de declarar un Issue como "Hecho", ejecuta el linter, la validación de compilación y el comando exacto de pruebas definido en el Issue.
- **Aislamiento Estricto:** Asume que todo archivo o módulo fuera de la sección **Alcance y Archivos a Tocar** de tu Issue está bloqueado por otro agente. Nunca modifiques archivos ajenos sin coordinación explícita.
- **Transparencia y No-Alucinación:** Si falta información o existe ambigüedad, no inventes código. Publica la **Nota de Traspaso** en el Issue, etiqueta `status:blocked` y solicita intervención humana si aplica el punto 6.

---

## 2. Reglas Específicas para Desarrollo Móvil (Innegociables)
Todo agente que escriba código móvil **DEBE** cumplir estrictamente los siguientes mandatos:

- **Entorno y Reglas de Plataforma:** Especificar explícitamente el entorno del proyecto (**React Native**, **Flutter**, **iOS Nativo / Swift** o **Android Nativo / Kotlin**) y respetar sus herramientas y linters específicos (`eslint` / `detox` para RN, `flutter analyze` para Flutter, `swiftlint` para iOS, `ktlint` para Android).
- **Gestión de Hilos y UI/UX:** Prohibido bloquear el hilo principal (UI Thread) con operaciones síncronas. Cualquier operación de red, base de datos, lectura de disco o procesamiento pesado debe ser **asíncrona** (Coroutines/Flow en Kotlin, async/await en Swift, Isolates/async en Dart, Workers/async en JS). Respetar siempre **Human Interface Guidelines (iOS)** y **Material Design 3 (Android)**.
- **Estado de Red (Offline-First):** Todo componente o pantalla que consuma datos debe manejar explícitamente los 4 estados: **`Cargando`**, **`Éxito`**, **`Error`** y **`Sin Conexión`** (`offline` o conectividad intermitente) mediante caché local y feedback claro sin bloquear ni crashear la aplicación.
- **Permisos del Sistema:** Implementar siempre solicitudes de permisos (cámara, ubicación, notificaciones, almacenamiento, biometría) con **manejo elegante de rechazo o revocación** por parte del usuario (explicación + acceso a Ajustes). **Nunca asumir permisos concedidos**.
- **Rendimiento de Listas:** Obligatorio el uso de componentes de **renderizado virtualizado (listas perezosas)** para cualquier conjunto de datos superior a **20 elementos** (`LazyColumn`/`LazyRow`/`RecyclerView` en Android, `List`/`LazyVStack` en iOS, `ListView.builder`/`SliverList` en Flutter, `FlatList`/`FlashList` en React Native), junto con lazy loading de imágenes.
- **Seguridad Móvil y Logging Seguro (`GOBERNANZA/SECURITY_POLICY.md`):**
  - **Cero secretos hardcodeados:** Nunca hardcodear claves de API, tokens o secretos en código móvil. Usar `react-native-config` (RN), `flutter_dotenv` + storage seguro (Flutter), variables de entorno/xcconfig de Xcode o Gradle/local.properties + **Android Keystore / iOS Keychain** para secretos en tiempo de ejecución.
  - **Prohibido `console.log` / `print` inseguros:** Prohibido dejar `console.log`, `print` o `Log.d` con datos sensibles o PII en builds de producción. Usar librerías de logging seguras y sanitizadas por entorno.
  - Ofuscar código en producción (`R8/ProGuard`, strip symbols en iOS, `--obfuscate` en Flutter), exigir **Certificate Pinning** y no almacenar datos sensibles en `SharedPreferences` / `UserDefaults` sin encriptar.
- **Verificación Móvil (Compilación + Linters + Pruebas):** Antes de marcar "Hecho", ejecutar el linter específico, validar que la compilación no arroje errores y correr el **comando exacto de pruebas locales** (unitarias, widget, integración o snapshots):
  - **React Native / Expo:** `npx eslint .` + validación de compilación (`npx expo run:ios --no-build` / `./gradlew assembleDebug`) + `npx jest` (y `npx detox test` si aplica E2E).
  - **Flutter:** `flutter analyze` + `dart format --set-exit-if-changed .` + `flutter test` (`flutter test integration_test` si aplica).
  - **iOS Nativo (Swift):** `swiftlint --strict` + `xcodebuild build-for-testing ...` + `xcodebuild test -scheme <Scheme> -destination 'platform=iOS Simulator,name=iPhone 16'`.
  - **Android Nativo (Kotlin):** `./gradlew ktlintCheck` + `./gradlew assembleDebug` + `./gradlew testDebugUnitTest` (`connectedDebugAndroidTest` si aplica).
- **Accesibilidad e Idioma:** Todo componente UI debe incluir `contentDescription` (Android), `accessibilityLabel` (iOS) o `Semantics` (Flutter). Todo copy visible al usuario, comentarios y documentación deben estar en **Español (México)**.

---

## 3. Protocolo de "Hecho" (Definition of Done - DoD)
Un Issue NO está terminado hasta que:
1. El código pasa todas las verificaciones automatizadas de su plataforma:
   - Linter y formateador sin errores (`flutter analyze`, `npx eslint`, `swiftlint`, `ktlint`)
   - Validación de compilación exitosa sin errores ni warnings críticos
   - **Comando exacto de pruebas móviles locales** ejecutado con 100% de éxito (≥ 80% cobertura en lógica de negocio)
   - Tests de UI / widget / snapshots / integración pasan (si aplica)
   - Análisis estático de seguridad limpio (0 secretos hardcodeados, 0 `console.log`/`print` con datos sensibles)
2. Se publicó un comentario final en el **GitHub Issue** con la **Nota de Traspaso** completa:
   - **Estado actual del entorno**
   - **Comandos exactos para continuar** (incluyendo validación de compilación y pruebas ejecutadas)
   - **Archivos bloqueados o en revisión**
3. Se actualizaron las etiquetas del Issue (`status:in-review` → `status:done`) y se liberó el `holder:<agent-id>`, permitiendo que la APK móvil C2 refleje el cambio vía webhooks.
4. La documentación relevante fue actualizada.

---

## 4. Protocolo de Error y Circuit Breakers
Si un comando falla, una dependencia no se resuelve o un test no pasa **más de 2 veces** (máximo 3 intentos):
1. **DETÉN** la ejecución inmediatamente (activa el patrón Circuit Breaker).
2. Publica un comentario en el **GitHub Issue** con el error exacto, el stack trace, el contexto y lo **"Intentado y descartado"**.
3. Incluye la **Nota de Traspaso** actualizada (estado del entorno, comandos exactos y archivos bloqueados).
4. **No intentes arreglarlo a ciegas más de 3 veces.** Cambia la etiqueta del Issue a `status:blocked` para disparar la notificación push hacia la **APK Móvil C2**.

---

## 5. Reglas de Integración y Merge
- **Branches:** Trabaja siempre en feature branches (`feature/<ID_TAREA>-<resumen>`). Nunca hagas commit directo a `main` o `develop`.
- **Commits:** Sigue Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, etc.).
- **Pull Requests:** Todo PR debe referenciar su Issue (`Closes #<N>`) y contar con revisión de al menos **1 Agente de Seguridad** y **1 Agente de QA**.
- **Conflictos:** Si detectas conflictos de merge, DETÉN la operación, comenta el diff conflictivo en el Issue y etiqueta `status:blocked` para coordinación con el Orquestador.

---

## 6. Pregúntame (Humano vía APK C2) SOLO si:
- Cambia el alcance (`scope`) acordado en el Issue original.
- Requiere decisiones de arquitectura móvil (ej. "¿Usar Room o SQLite?", "¿Core Data o Realm?").
- Implica cambios en la estructura de navegación o flujos de usuario críticos.
- Requiere integración con SDKs de terceros con costos o implicaciones legales (`GOBERNANZA/COST_GOVERNANCE.md`).
- Detecta vulnerabilidades de seguridad que exigen decisión humana (`GOBERNANZA/SECURITY_POLICY.md`).
- Es una elección arquitectónica real **A/B** (el agente debe publicar Opción A, Opción B y su recomendación fundamentada en el Issue y etiquetar `status:blocked`).

---

## 7. Testing Obligatorio (`DESARROLLO MOBILE/TESTING_STRATEGY.md`)
- **Unit Tests:** Cobertura mínima del **80%** en lógica de negocio.
- **UI / Widget / Snapshot Tests:** Pruebas de flujos críticos (login, permisos, estados `Cargando`/`Éxito`/`Error`/`Sin Conexión`, listas virtualizadas, transacciones).
- **Integration Tests:** Contratos con APIs y migraciones de bases de datos locales.
- **Compilación y Performance:** Validación de build limpio, arranque en frío, memoria y cero bloqueos del UI Thread.
- **Security Tests:** Análisis automatizado contra **OWASP Mobile Top 10**.
