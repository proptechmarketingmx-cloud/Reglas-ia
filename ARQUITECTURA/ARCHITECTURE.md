# 🏗️ Arquitectura del Sistema Multi-Agente (`ARCHITECTURE.md`)

Describe la arquitectura lógica, componentes, flujo de datos y mecanismos de sincronización del ecosistema de orquestación mobile de **Proptech Marketing MX**.

---

## 1. Visión General de Capas

El sistema opera bajo el patrón **Fuente Única de la Verdad (SSOT) basada en repositorio** acoplada a un **Plano de Control Móvil (APK C2)**:

```text
+-------------------------------------------------------------------+
|                   PLANO DE CONTROL HUMANO (APK C2)                |
|  [Tablero Tareas]  [Aprobaciones HITL]  [Auditoría]  [Alertas]    |
+---------------------------------+---------------------------------+
                                  ^  |
         Eventos JSON (Push/WS)   |  |  Comandos firmados (Aprobar/Rechazar)
                                  |  v
+---------------------------------+---------------------------------+
|                      ORQUESTADOR CENTRAL                          |
|  - Gestión de Cola y Holders (Locks distribuidos)                 |
|  - Enrutador de Eventos (EVENTS_SCHEMA.md)                        |
|  - Monitor de Costos & Circuit Breakers                           |
+---------------------------------+---------------------------------+
                                  ^  |
         Lectura/Escritura Git    |  |  Asignación de Alcance
                                  |  v
+---------------------------------+---------------------------------+
|                 REPOSITORIO SSOT (Reglas-ia + Código)             |
|  - AGENTS.md / GOBERNANZA / REGISTROS                             |
|  - GitHub Issues + Comentarios (Cola y auditoría distribuida)   |
|  - Reglas globales (AGENTS.md, GOBERNANZA/, REGISTROS/)        |
+---------------------------------+---------------------------------+
                                  ^  |
                                  |  v
+-------------------------------------------------------------------+
|                   ENJAMBRE DE AGENTES (>100)                      |
| [UI/UX] [Android] [iOS] [Cross] [Backend] [QA] [Seguridad] [DevOps]|
+-------------------------------------------------------------------+
```

---

## 2. Componentes Principales

1. **Repositorio SSOT (`Reglas-ia/`):**
   - Almacena el contrato global (`AGENTS.md`), políticas (`GOBERNANZA/`), registro de capacidades (`REGISTROS/`) y plantillas (`.github/ISSUE_TEMPLATE/`, `PLANTILLAS/`). La cola viva y auditoría operan en **GitHub Issues** para evitar conflictos de merge con >100 agentes.
2. **Orquestador Central (`Agente-Orquestador-Maestro` / `ORCHESTRATOR.md`):**
   - Opera bajo el patrón **Maestro–Trabajador**: descompone requerimientos en Issues atómicos con **Especialidad Requerida**, garantiza exclusión mutua vía `gh api` (`assignees` + `holder:<agent-id>`) y evita que dos agentes editen los mismos archivos simultáneamente.
   - Emite eventos estructurados (`EVENTS_SCHEMA.md`) hacia la APK C2 y aplica los umbrales de `COST_GOVERNANCE.md`.
3. **Enjambre Especializado (>100 Agentes):**
   - Trabajan en feature branches aisladas, respetando estrictamente la sección **Alcance y Archivos a tocar** de cada tarea.
   - Validación cruzada obligatoria mediante agentes de **Testing** y **Seguridad** antes de cualquier merge.
4. **APK Móvil C2 (`APK MÓVIL/APK_SPEC.md`):**
   - Interfaz Android segura para el supervisor humano. Permite auditar en tiempo real, destrabar bloqueos y aprobar decisiones Nivel C (`APPROVAL_MATRIX.md`).

---

## 3. Flujo de Ciclo de Vida de una Tarea

1. **Creación:** El Orquestador crea un GitHub Issue con etiqueta `status:available` y `specialty:<tipo>`, sin titular.
2. **Reclamación (Lock):** Un agente cuya especialidad coincida se asigna el Issue vía `gh api` (`assignees`), cambia etiquetas (`status:available` → `status:in-progress` + `holder:<agent-id>`) y comenta `[CLAIM] <Nombre_Agente> / Session #<ID_Sesión>`.
3. **Ejecución y Verificación:** Desarrolla en rama `feature/*`, ejecuta linters, validación de compilación, pruebas locales, performance y escaneo de seguridad.
4. **Incidencia o Decisión (Opcional):** Si falla >2 veces o requiere Nivel C, etiqueta `status:blocked`, notifica push a la APK C2 y espera respuesta humana.
5. **Auditoría y Cierre:** QA + Seguridad aprueban el PR; el agente comenta la **Nota de Traspaso** (estado del entorno, comandos exactos, archivos bloqueados), etiqueta `status:done` y cierra el Issue.
