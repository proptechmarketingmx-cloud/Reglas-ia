# 🚨 Protocolo de Escalamiento (`ESCALATION_PROTOCOL.md`)

Define los pasos obligatorios que un agente y el Orquestador deben seguir cuando ocurre un bloqueo técnico, un fallo repetido, un conflicto de código o una decisión que excede la autonomía del enjambre.

---

## 1. Disparadores de Escalamiento

Un agente **DEBE** detener su ejecución y escalar inmediatamente ante cualquiera de estas condiciones:

1. **Activación de Circuit Breaker:** Un comando, build o test falla **más de 2 veces** (máximo 3 intentos en total).
2. **Falta de información / Ambigüedad de alcance:** El requisito no define comportamiento esperado o cambia el alcance original.
3. **Decisión Arquitectónica A/B:** Elección de base de datos, patrón de estado, librería crítica o navegación principal.
4. **Conflictos de Merge:** Cualquier conflicto al integrar ramas (`git merge` / `rebase`).
5. **Hallazgo de Seguridad Crítico:** Vulnerabilidad OWASP Mobile o dependencia con CVE crítica sin parche directo.
6. **Bloqueo de Permisos / Costos:** Necesidad de un SDK de pago o superación de umbrales en `COST_GOVERNANCE.md`.

---

## 2. Niveles de Escalamiento (Cadena de Mando)

| Nivel | Responsable | Tiempo Máximo de Respuesta (SLA) | Canal |
| :---: | :--- | :--- | :--- |
| **L1** | Agente Especialista Par (`Arquitectura` / `Seguridad` / `DevOps`) | 10 min (automático) | Cola interna del Orquestador |
| **L2** | `Agente-Orquestador-Maestro` | 2 min (enrutamiento y reasignación) | Comentario `ESCALÓ` + etiqueta `bloqueado` en Issue |
| **L3** | **Supervisor Humano (APK Móvil C2)** | 4h (Prioridad Alta) / 24h (Media-Baja) | Push Notification Crítica en APK |

---

## 3. Procedimiento Paso a Paso para el Agente

Cuando se dispare un escalamiento:

1. **Detener cambios:** No realizar más modificaciones experimentales ni commits "a ciegas".
2. **Registrar evidencia en el GitHub Issue:** Publicar un comentario con estado `FALLIDO` o `BLOQUEADO`, error exacto, stack trace y lo **"Intentado y descartado"**.
3. **Actualizar estado y Nota de Traspaso en el Issue:**
   - Cambiar la etiqueta del Issue a `bloqueado`.
   - Incluir obligatoriamente los 3 campos de **Nota de Traspaso**: **Estado actual del entorno**, **Comandos exactos para continuar** y **Archivos bloqueados o en revisión**.
   - Formular la pregunta concreta o las opciones **A vs B** con recomendación fundamentada para aprobación en la APK C2.
4. **Emitir evento:** El Orquestador envía `TASK_BLOCKED` o `APPROVAL_REQUIRED` conforme a `EVENTS_SCHEMA.md`.
5. **Esperar resolución:** Ningún otro agente puede reclamar ni forzar la tarea mientras siga marcada como `Bloqueado` sin autorización del Orquestador/Humano.

---

## 4. Plantilla de Solicitud de Decisión (A/B) para la APK

```markdown
- **Decisión requerida:** [Título corto]
- **Contexto:** [1-2 líneas del bloqueo]
- **Opción A:** [Descripción + pros/contras + impacto en costo/tiempo]
- **Opción B:** [Descripción + pros/contras + impacto en costo/tiempo]
- **Recomendación del agente:** [Opción A o B y justificación técnica]
```
