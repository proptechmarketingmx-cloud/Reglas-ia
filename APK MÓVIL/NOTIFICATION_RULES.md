# 🔔 Reglas de Notificaciones Push (`NOTIFICATION_RULES.md`)

Especifica cuándo, cómo y con qué prioridad el Orquestador Central envía notificaciones push (FCM) hacia la **APK Móvil C2**, evitando fatiga de alertas mientras garantiza respuesta inmediata en incidentes críticos.

---

## 1. Matriz de Eventos y Canales de Notificación

| Canal Android | Prioridad | Eventos Disparadores (`EVENTS_SCHEMA.md`) | Comportamiento (Sonido / Vibración / Bypass DND) |
| :--- | :---: | :--- | :--- |
| **`c2_critical_alerts`** | **URGENTE (High)** | `TASK_BLOCKED`, `SECURITY_ALERT`, `COST_LIMIT_REACHED` | Sonido de alerta + vibración + notificación persistente con acción rápida |
| **`c2_approvals_hitl`** | **ALTA (High)** | `APPROVAL_REQUIRED` (decisiones A/B, release a `main`, SDKs con costo) | Sonido estándar + vibración + badge numérico en Centro de Aprobaciones |
| **`c2_ops_warnings`** | **MEDIA (Default)** | `TASK_FAILED` (intento 1), `MERGE_CONFLICT`, `COST_WARNING` (80%) | Notificación silenciosa agrupada |
| **`c2_activity_digest`** | **BAJA (Low)** | `TASK_COMPLETED`, `TASK_AUDIT_PASSED`, resúmenes periódicos | Sin sonido; solo historial / resumen programado (opt-in) |

---

## 2. Reglas Anti-Ruido y Agrupación

1. **Silencio en operaciones normales:** Las transiciones rutinarias (`TASK_CLAIMED`, `SWARM_HEARTBEAT`) **nunca** generan notificación push; solo actualizan el estado en pantalla cuando la APK está abierta.
2. **Deduplicación por `event_id` y `task_id`:** Si una misma tarea genera múltiples eventos en menos de 60 segundos, se colapsan en una sola notificación actualizada (usando `collapse_key = task_id`).
3. **Resúmenes horarios:** Los eventos de prioridad `BAJA` solo se notifican en un digest configurable (ej. cada 4 horas o al final de la jornada) salvo que el usuario active alertas en tiempo real.

---

## 3. Seguridad en el Payload Push

- **Cero datos sensibles en el cuerpo de la notificación FCM:** El push solo transporta `event_id`, `event_type`, `task_id`, `severity` y un título genérico (ej. `"Intervención requerida en MOBILE-2026-043"`).
- El detalle técnico, stack traces y opciones A/B se descargan únicamente tras abrir la APK y autenticarse por canal TLS con Certificate Pinning.

---

## 4. Recordatorios de Escalamiento (SLA)

De acuerdo con `APPROVAL_MATRIX.md` y `ESCALATION_PROTOCOL.md`:
- Si una notificación `c2_critical_alerts` o `c2_approvals_hitl` de **Prioridad Alta** permanece sin respuesta **4 horas**, el Orquestador emite un único recordatorio marcado `[RECORDATORIO]`.
- En **Prioridad Media/Baja**, el recordatorio se envía a las **24 horas**.
