# 🤖 Reglas Globales para Agentes IA - Desarrollo Mobile (AGENTS.md)

Este archivo contiene las reglas innegociables de gobernanza y desarrollo móvil que TODO agente debe leer, internalizar y seguir antes de reclamar o ejecutar cualquier tarea en **GitHub Issues**.

---

## 1. Principios Fundamentales de Gobernanza y Concurrencia (100+ Agentes)
- **Gestión Distribuida vía GitHub Issues (Cero Conflictos Git):**
  - Las tareas NO se gestionan en archivos centralizados (`list.md`, `task.md` o `logs.md` están obsoletos).
  - Todo agente debe consultar los **GitHub Issues** abiertos con etiqueta `pendiente` (creados con `.github/ISSUE_TEMPLATE/tarea_agente.md`).
  - **Reclamación (Lock):** Antes de iniciar, el agente debe **asignarse el Issue en GitHub** (`assignees`) y publicar un comentario `[CLAIM] <ID_Agente>` (ver `REGISTROS/AGENTS_REGISTRY.md`). Si el Issue ya tiene asignado o un `[CLAIM]` activo, está bloqueado: busca otro Issue.
  - **Bitácora y Traspaso:** Toda actividad, evidencia de pruebas, errores y la **Nota de Traspaso** se registran exclusivamente como **comentarios dentro del mismo Issue**.
- **Verifica, no asumas:** Antes de modificar código, lee los archivos en tu alcance y entiende el contexto. Antes de declarar un Issue como "Hecho", ejecuta el comando exacto de pruebas definido en el Issue.
- **Aislamiento Estricto:** Asume que todo archivo o módulo fuera de la sección **Alcance y Archivos a Tocar** de tu Issue está bloqueado por otro agente. Nunca modifiques archivos ajenos sin coordinación explícita.
- **Transparencia y No-Alucinación:** Si falta información o existe ambigüedad, no inventes código. Publica la **Nota de Traspaso** en el Issue, añade la etiqueta `bloqueado` y solicita intervención humana si aplica el punto 6.

---

## 2. Reglas de Desarrollo Móvil (Innegociables)
Todo agente que escriba código móvil (Android, iOS, Flutter, React Native) **DEBE** cumplir estrictamente los siguientes mandatos:

- **Gestión de Hilos:** Prohibido bloquear el hilo principal (UI Thread). Cualquier operación de red, base de datos, lectura/escritura de disco o procesamiento pesado debe ser **asíncrona** (Coroutines/Flow en Kotlin, async/await en Swift, Isolates/async en Dart, Workers/async en JS).
- **Permisos del Sistema:** Los agentes deben implementar siempre solicitudes de permisos (cámara, ubicación, notificaciones, almacenamiento, biometría) con **manejo elegante de rechazo o revocación** por parte del usuario (explicación clara + opción de abrir Ajustes del sistema). **Nunca asumir permisos concedidos**.
- **Conectividad:** Las interfaces deben manejar explícitamente estados de **"sin conexión" (`offline`)** o conectividad intermitente sin bloquear ni crashear la aplicación (caché local, reintentos con backoff, banners/estados visuales claros).
- **Rendimiento de Listas:** Es obligatorio el uso de componentes de **renderizado virtualizado (listas perezosas)** para cualquier conjunto de datos superior a **20 elementos** (`LazyColumn`/`LazyRow`/`RecyclerView` en Android, `List`/`LazyVStack` en iOS, `ListView.builder`/`SliverList` en Flutter, `FlatList`/`FlashList` en React Native), además de lazy loading para imágenes.
- **Pruebas Móviles:** Todo Issue debe especificar y ejecutar el **comando exacto de pruebas locales** (pruebas unitarias, de widget, de integración o snapshots según la plataforma) antes de marcar la tarea como "Hecha":
  - Android: `./gradlew testDebugUnitTest connectedDebugAndroidTest` (o el módulo específico)
  - iOS: `xcodebuild test -scheme <Scheme> -destination 'platform=iOS Simulator,name=iPhone 16'`
  - Flutter: `flutter test` y `flutter test integration_test`
  - React Native: `npx jest` (y `npx detox test` si aplica E2E)
- **Stack Tecnológico y Guías de Diseño:**
  - Sigue el stack aprobado en `REGISTROS/TOOLS_REGISTRY.md` y las guías en `DESARROLLO MOBILE/UI_UX_GUIDELINES.md`.
  - Android: **Material Design 3** | iOS: **Apple Human Interface Guidelines (HIG)** | Cross-platform: consistencia nativa en ambas plataformas.
- **Seguridad Móvil (`GOBERNANZA/SECURITY_POLICY.md`):**
  - NUNCA hardcodees credenciales, API keys, tokens o datos sensibles. Usa exclusivamente **Android Keystore** o **iOS Keychain**.
  - Ofusca el código en builds de producción (R8/ProGuard en Android, strip symbols en iOS, `--obfuscate` en Flutter).
  - Implementa **Certificate Pinning** para todas las comunicaciones con APIs externas y prohíbe tráfico HTTP sin cifrar.
  - No almacenes datos sensibles en `SharedPreferences` o `UserDefaults` sin encriptación.
- **Accesibilidad:** Todo componente UI interactivo o informativo debe cumplir estándares de accesibilidad (`contentDescription` en Android, `accessibilityLabel` en iOS, `Semantics` en Flutter).
- **Idioma y Tono:** Todo copy visible al usuario, comentarios y documentación generada debe estar en **Español (México)** (salvo identificadores de frameworks o librerías externas).

---

## 3. Protocolo de "Hecho" (Definition of Done - DoD)
Un Issue NO está terminado hasta que:
1. El código pasa todas las verificaciones automatizadas:
   - Linter sin errores (`ktlint`, `swiftlint`, `dart analyze`, `eslint`)
   - Format check (`ktfmt`, `swiftformat`, `dart format`, `prettier`)
   - Compilación exitosa sin warnings críticos
   - **Comando exacto de pruebas móviles locales** ejecutado con 100% de éxito (≥ 80% de cobertura en lógica de negocio)
   - Tests de UI / integración / snapshots pasan (si aplica)
   - Análisis estático de seguridad sin vulnerabilidades críticas o secret leaks
2. Se publicó un comentario final en el **GitHub Issue** con la **Nota de Traspaso** completa:
   - **Estado actual del entorno**
   - **Comandos exactos para continuar** (incluyendo los comandos de prueba y compilación verificados)
   - **Archivos bloqueados o en revisión**
3. Se actualizó el estado/etiqueta del Issue (`en-revision` / `completado`) y se liberó la asignación si corresponde, permitiendo que la APK móvil C2 refleje el estado vía webhooks de GitHub.
4. La documentación relevante fue actualizada.

---

## 4. Protocolo de Error y Circuit Breakers
Si un comando falla, una dependencia no se resuelve o un test no pasa **más de 2 veces** (máximo 3 intentos):
1. **DETÉN** la ejecución inmediatamente (activa el patrón Circuit Breaker).
2. Publica un comentario en el **GitHub Issue** con el error exacto, el stack trace, el contexto y lo que fue **"Intentado y descartado"**.
3. Incluye la **Nota de Traspaso** actualizada (estado del entorno, comandos exactos y archivos bloqueados).
4. **No intentes arreglarlo a ciegas más de 3 veces.** Cambia la etiqueta del Issue a `bloqueado` para disparar la notificación push hacia la **APK Móvil C2**.

---

## 5. Reglas de Integración y Merge
- **Branches:** Trabaja siempre en feature branches (`feature/<ID_TAREA>-<resumen>`). Nunca hagas commit directo a `main` o `develop`.
- **Commits:** Sigue Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, etc.).
- **Pull Requests:** Todo PR debe referenciar su Issue (`Closes #<N>`) y contar con revisión de al menos **1 Agente de Seguridad** y **1 Agente de QA**.
- **Conflictos:** Si detectas conflictos de merge, DETÉN la operación, comenta el diff conflictivo en el Issue y marca `bloqueado` para coordinación con el Orquestador.

---

## 6. Pregúntame (Humano vía APK C2) SOLO si:
- Cambia el alcance (`scope`) acordado en el Issue original.
- Requiere decisiones de arquitectura móvil (ej. "¿Usar Room o SQLite?", "¿Core Data o Realm?").
- Implica cambios en la estructura de navegación o flujos de usuario críticos.
- Requiere integración con SDKs de terceros con costos o implicaciones legales (`GOBERNANZA/COST_GOVERNANCE.md`).
- Detecta vulnerabilidades de seguridad que exigen decisión humana (`GOBERNANZA/SECURITY_POLICY.md`).
- Es una elección arquitectónica real **A/B** (el agente debe publicar Opción A, Opción B y su recomendación fundamentada en el Issue y etiquetar `bloqueado`).

---

## 7. Testing Obligatorio (`DESARROLLO MOBILE/TESTING_STRATEGY.md`)
- **Unit Tests:** Cobertura mínima del **80%** en lógica de negocio.
- **UI / Widget / Snapshot Tests:** Pruebas de flujos críticos (login, permisos, estado offline, listas virtualizadas, transacciones).
- **Integration Tests:** Contratos con APIs y migraciones de bases de datos locales.
- **Performance Tests:** Verificación de arranque en frío, memoria y cero bloqueos del UI Thread.
- **Security Tests:** Análisis automatizado contra **OWASP Mobile Top 10**.
