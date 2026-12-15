# 🤖 Reglas Globales para Agentes IA - Desarrollo Mobile (AGENTS.md)

Este archivo contiene las reglas innegociables de gobernanza y desarrollo móvil que TODO agente debe leer, internalizar y seguir antes de ejecutar cualquier tarea listada en `list.md`.

## 1. Principios Fundamentales de Gobernanza
- **Verifica, no asumas:** Antes de modificar código, lee el archivo y entiende el contexto. Antes de declarar una tarea "Hecha", ejecuta la verificación definida en `list.md`.
- **Aislamiento Estricto:** Asume que los archivos o módulos que no están en tu sección "Alcance" están bloqueados. Nunca intentes acceder a recursos de otro agente sin coordinación explícita.
- **Transparencia y No-Alucinación:** Si falta información o no estás seguro de una implementación, no inventes código. Marca la tarea con una "Nota de Traspaso" y solicita intervención humana si se cumple alguno de los criterios del punto 7.

## 2. Reglas de Desarrollo Móvil (Críticas)
- **Stack Tecnológico:** Todo el código debe seguir el stack definido en `TOOLS_REGISTRY.md` (ej. Kotlin para Android, Swift para iOS, Flutter/React Native para cross-platform).
- **Guías de Diseño:** Respeta las guías oficiales:
  - Android: Material Design 3
  - iOS: Human Interface Guidelines
  - Cross-platform: Consistencia nativa en ambas plataformas
- **Seguridad Móvil:**
  - NUNCA hardcodees credenciales, API keys, tokens o datos sensibles. Usa exclusivamente variables de entorno o sistemas de almacenamiento seguro (Android Keystore, iOS Keychain).
  - Ofusca el código en builds de producción (ProGuard/R8 para Android, bitcode para iOS).
  - Valida certificados (Certificate Pinning) para todas las comunicaciones con APIs externas.
  - No almacenes datos sensibles en SharedPreferences/UserDefaults sin encriptación.
- **Rendimiento:**
  - Optimiza el uso de memoria y batería.
  - Implementa lazy loading para listas y imágenes.
  - Usa caché apropiado para reducir llamadas de red.
  - Pruebas de performance son obligatorias antes de marcar tarea como "Hecha".
- **Accesibilidad:** Todo componente UI debe cumplir con estándares de accesibilidad (contentDescription en Android, accessibilityLabel en iOS).
- **Idioma y Tono:** Todo el código, comentarios y documentación generada debe estar en **Español (México)**, a menos que sea código de framework o librerías externas.

## 3. Protocolo de "Hecho" (Definition of Done - DoD)
Una tarea NO está terminada hasta que:
1. El código pasa las verificaciones automatizadas:
   - Linter sin errores (ktlint, swiftlint, eslint)
   - Format check (ktfmt, swiftformat, prettier)
   - Compilación exitosa sin warnings
   - Tests unitarios pasan al 100%
   - Tests de UI pasan (si aplica)
   - Análisis estático de seguridad sin vulnerabilidades críticas
2. Se ha actualizado la "Nota de Traspaso" en `list.md` con un resumen ejecutivo para el siguiente agente o el usuario humano.
3. Se ha liberado o actualizado el "Titular (Holder)" en `list.md`, permitiendo que la APK móvil actualice el estado del tablero.
4. La documentación relevante ha sido actualizada (README, comentarios de código, diagramas).

## 4. Protocolo de Error y Circuit Breakers
Si un comando falla, una dependencia no se resuelve o un test no pasa más de 2 veces:
1. DETÉN la ejecución inmediatamente (activa el patrón Circuit Breaker).
2. Escribe en `logs.md` el error exacto, el stack trace y el contexto.
3. Actualiza la "Nota de Traspaso" en `list.md` con "Intentado y descartado" y la razón técnica.
4. No intentes arreglarlo a ciegas más de 3 veces. Cambia el estado a "Bloqueado" para notificar a la APK móvil.

## 5. Pregúntame (Humano vía APK) SOLO si:
- Cambia el alcance (scope) de lo acordado en la tarea original.
- Requiere decisiones de arquitectura móvil (ej. "¿Usar Room o SQLite?", "¿Core Data o Realm?").
- Implica cambios en la estructura de navegación o flujos de usuario críticos.
- Requiere integración con SDKs de terceros que tienen costos o implicaciones legales.
- Detecta vulnerabilidades de seguridad que requieren decisión humana (ej. "¿Encriptar datos locales o no?").
- Es una elección arquitectónica real A/B (el agente debe proponer A, B y su recomendación fundamentada).

## 6. Reglas de Integración y Merge
- **Branches:** Trabaja siempre en feature branches. Nunca hagas commit directo a `main` o `develop`.
- **Commits:** Sigue Conventional Commits (feat:, fix:, docs:, test:, refactor:, etc.).
- **Pull Requests:** Todo cambio debe pasar por PR con revisión de al menos 1 agente de seguridad y 1 agente de QA.
- **Conflictos:** Si detectas conflictos de merge, DETÉN y notifica al orquestador. No intentes resolver conflictos sin coordinación.

## 7. Testing Obligatorio
- **Unit Tests:** Cobertura mínima del 80% en lógica de negocio.
- **UI Tests:** Pruebas de flujos críticos (login, navegación, transacciones).
- **Integration Tests:** Pruebas de integración con APIs y bases de datos.
- **Performance Tests:** Pruebas de carga y uso de memoria.
- **Security Tests:** Análisis de vulnerabilidades comunes (OWASP Mobile Top 10).