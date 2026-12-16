# 📡 Esquema de Eventos y Mensajería (`EVENTS_SCHEMA.md`)

Este documento define el contrato de eventos entre el enjambre de agentes, los comentarios de **GitHub Issues**, el Orquestador Central y la **APK Móvil de Control y Mando (C2)**.

---

## 1. Formato Canónico en Comentarios de GitHub Issues

Toda transición de estado en un Issue debe publicarse como comentario estructurado con este formato exacto (evitando editar archivos centralizados):

```text
- `[YYYY-MM-DD HH:MM:SS] | <ID_AGENTE> | <ACCIÓN> | <ID_TAREA> | <ESTADO_VALIDACIÓN> | <RESUMEN>`
```

### Valores Permitidos
- **`ACCIÓN`:** `INICIO`, `RECLAMÓ`, `AUDITORÍA`, `COMPLETÓ`, `ERROR`, `PAUSÓ`, `ESCALÓ`, `APROBÓ`, `RECHAZÓ`
- **`ESTADO_VALIDACIÓN`:** `VERIFICADO`, `PENDIENTE`, `FALLIDO`, `BLOQUEADO`

---

## 2. Esquema JSON de Eventos en Tiempo Real (Orquestador → APK C2)

Cuando el Orquestador procesa cambios o alertas, emite un payload JSON estructurado bajo el siguiente esquema:

```json
{
  "event_id": "evt_20261216_091530_001",
  "schema_version": "1.0.0",
  "timestamp_utc": "2026-12-16T09:15:30Z",
  "event_type": "TASK_BLOCKED",
  "severity": "HIGH",
  "source": {
    "agent_id": "Agente-Frontend-iOS-05",
    "role": "Frontend-iOS"
  },
  "task": {
    "task_id": "MOBILE-2026-043",
    "title": "Configurar módulo biométrico iOS",
    "holder": "Agente-Frontend-iOS-05",
    "status": "Bloqueado",
    "priority": "Alta"
  },
  "validation": {
    "status": "FALLIDO",
    "attempt": 2,
    "max_attempts": 3
  },
  "payload": {
    "summary": "Dependencia de CocoaPods no resuelta tras 2 intentos.",
    "requires_human_action": true,
    "approval_level": "C",
    "actions_available": ["RETRY", "REASSIGN", "OVERRIDE_APPROVE", "ABORT"]
  }
}
```

---

## 3. Catálogo de `event_type`

| `event_type` | Severidad | Origen | Efecto en APK Móvil C2 |
| :--- | :---: | :--- | :--- |
| `SWARM_HEARTBEAT` | `INFO` | Orquestador | Actualiza métricas de salud y agentes activos |
| `TASK_CLAIMED` | `INFO` | Agente ejecutor | Muestra candado 🔒 con el Holder en el tablero |
| `TASK_AUDIT_PASSED` | `INFO` | QA / Seguridad | Marca checklist de DoD en verde |
| `TASK_COMPLETED` | `INFO` | Agente ejecutor | Mueve tarea a `Completado` y libera Holder |
| `TASK_FAILED` | `HIGH` | Agente / CI | Registra intento fallido; alerta si alcanza umbral |
| `TASK_BLOCKED` | `CRITICAL` | Circuit Breaker | **Push notification inmediata** + botón de intervención |
| `APPROVAL_REQUIRED` | `CRITICAL` | Agente / Orquestador | **Push notification** con opciones A/B o Aprobar/Rechazar |
| `MERGE_CONFLICT` | `HIGH` | DevOps / Agente | Pausa rama y solicita coordinación en tablero |
| `SECURITY_ALERT` | `CRITICAL` | `Agente-Seguridad-Scanner` | Bloquea PR y exige revisión humana/seguridad |
| `COST_WARNING` | `MEDIUM` | Monitor de Costos | Advierte al supervisor al superar 80% de cuota |
| `COST_LIMIT_REACHED` | `CRITICAL` | Monitor de Costos | Detiene enjambre no crítico hasta autorización |

---

## 4. Reglas de Integridad de Eventos

- Todo evento debe incluir `event_id` único e idempotente para evitar notificaciones duplicadas en la APK.
- Prohibido incluir secretos, tokens o datos personales (PII) de usuarios finales dentro de `payload.summary` o en comentarios de Issues.
- Los eventos `CRITICAL` deben persistirse en cola duradera con reintento exponencial hasta confirmar entrega (`ACK`) por la APK o dashboard C2.
