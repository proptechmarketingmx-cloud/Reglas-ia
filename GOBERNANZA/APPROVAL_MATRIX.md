# ✅ Matriz de Aprobaciones (`APPROVAL_MATRIX.md`)

Define qué decisiones pueden ejecutar los agentes de forma autónoma y cuáles requieren revisión entre pares o aprobación explícita del supervisor humano mediante la **APK Móvil de Control y Mando (C2)**.

---

## 1. Niveles de Autoridad

- **Nivel A (Autónomo):** El agente ejecuta, valida con CI/DoD y comenta el resultado en el GitHub Issue.
- **Nivel B (Revisión Multi-Agente):** Requiere PR aprobado por al menos **1 `Agente-Seguridad-Scanner`** y **1 `Agente-Testing`**.
- **Nivel C (Human-in-the-Loop vía APK):** La ejecución se pausa en estado `Bloqueado` o `En Revisión` hasta recibir firma/aprobación humana en la APK móvil.

---

## 2. Matriz de Decisiones

| Acción / Cambio | Nivel | Aprobadores Requeridos | Evidencia Obligatoria |
| :--- | :---: | :--- | :--- |
| Implementación de UI/lógica dentro de alcance asignado | **A → B** | Agente QA + Agente Seguridad (en PR) | Tests ≥80%, linters, build limpio |
| Corrección de bugs menores sin cambio de contrato | **B** | Agente QA + Agente Seguridad | Test de regresión + comentario en Issue |
| Refactorización de documentación o comentarios | **A** | Revisión automática de formato | Comentario en Issue |
| Cambio de alcance (scope) de una tarea | **C** | **Supervisor Humano (APK)** | Justificación + impacto en tiempo/costo |
| Decisión arquitectónica A/B (ej. Room vs SQLite, CoreData vs Realm) | **C** | **Supervisor Humano (APK)** | Comparativa Opción A, Opción B y recomendación |
| Cambio en flujos de navegación críticos o pantallas de autenticación | **C** | **Supervisor Humano (APK)** | Mockup/flujo + impacto UX |
| Adición de SDKs de terceros (especialmente con costo o implicación legal) | **C** | **Supervisor Humano (APK)** | Licencia, costo estimado, análisis de privacidad |
| Excepción o decisión sobre vulnerabilidad de seguridad detectada | **C** | **Supervisor Humano (APK)** + Seguridad | Reporte OWASP y plan de mitigación |
| Merge a `develop` | **B** | Agente Seguridad + Agente QA + CI verde | Pipeline completo sin fallos |
| Merge a `main` / Release a Stores (Beta abierta o Producción) | **C** | **Supervisor Humano (APK)** + DevOps | Release notes, QA sign-off, artefacto firmado |
| Resolución de conflictos de merge complejos | **C** | Orquestador + **Supervisor Humano (APK)** | Diff conflictivo y propuesta |

---

## 3. Regla de Tiempo y Expiración de Aprobaciones

- Toda solicitud Nivel C genera un evento `APPROVAL_REQUIRED` hacia la APK móvil.
- Si una aprobación crítica no recibe respuesta en **4 horas** (tareas de prioridad Alta) o **24 horas** (Media/Baja), `ESCALATION_PROTOCOL.md` emite recordatorio push.
- Ningún agente puede auto-aprobarse ni delegar una aprobación Nivel C a otro agente.
