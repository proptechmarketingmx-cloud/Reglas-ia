# 📱 Especificaciones de la APK Móvil de Control y Mando C2 (`APK_SPEC.md`)

Define los requisitos funcionales, técnicos y de seguridad de la aplicación Android de supervisión (**APK Móvil C2**) utilizada por el supervisor humano para monitorear y aprobar acciones del enjambre multi-agente en tiempo real.

---

## 1. Propósito de la APK C2

La APK Móvil es el **Plano de Control (Human-in-the-Loop)** del ecosistema **Proptech Marketing MX**. No ejecuta código de desarrollo directamente; consume el estado sincronizado del Orquestador (**GitHub Issues**, comentarios/webhooks y eventos de `EVENTS_SCHEMA.md`) para dar visibilidad total y control de aprobaciones desde cualquier dispositivo Android autorizado.

---

## 2. Módulos y Pantallas Principales

| Pantalla | Función Principal | Fuente de Datos |
| :--- | :--- | :--- |
| **1. Dashboard de Salud del Enjambre** | Agentes activos vs en espera, tareas por estado, alertas críticas, consumo de presupuesto (`COST_GOVERNANCE.md`) | `SWARM_HEARTBEAT`, métricas del Orquestador |
| **2. Tablero de Cola de Tareas** | Lista filtrable por etiqueta (`pendiente`, `en-progreso`, `bloqueado`, `en-revision`, `completado`), prioridad y Titular (Assignee 🔒) | GitHub Issues vía API/Webhooks |
| **3. Centro de Aprobaciones (HITL)** | Bandeja de solicitudes Nivel C (decisiones A/B, cambios de alcance, SDKs de pago, releases a producción) con botones **Aprobar / Rechazar / Comentar** | `APPROVAL_REQUIRED`, `TASK_BLOCKED` |
| **4. Línea de Tiempo de Auditoría** | Feed cronológico en vivo con filtros por Agente, Issue o Estado (`VERIFICADO`, `FALLIDO`) | Comentarios de Issues / stream de eventos |
| **5. Detalle de Tarea y Traspaso** | Checklist de DoD, archivos en alcance, Nota de Traspaso, stack trace de bloqueos y botón de Reasignar/Reintentar | Orquestador + Git metadata |

---

## 3. Requisitos Técnicos y de Seguridad (App Crítica)

Por ser una aplicación de comando y control administrativo, aplica el nivel máximo de `SECURITY_POLICY.md`:
- **Stack:** Kotlin + Jetpack Compose (Material Design 3) + MVVM + Clean Architecture.
- **Autenticación Fuerte:** Login OAuth2/OIDC + **BiometricPrompt obligatorio** al abrir la app y para confirmar cualquier aprobación Nivel C (firma de acción).
- **Red:** TLS 1.3 + **Certificate Pinning estricto** contra el backend del Orquestador.
- **Protección de Pantalla y Dispositivo:** `FLAG_SECURE` activado (sin capturas ni vista previa en multitarea), detección de dispositivo rooteado/emulador en build producción, y R8/ProGuard completo.
- **Offline Resilient:** Caché local encriptado (Room + SQLCipher) de las últimas tareas y logs para consulta sin conexión; las aprobaciones Nivel C solo se envían con conectividad verificada.
