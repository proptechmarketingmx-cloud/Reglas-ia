# 📱 Proptech Marketing MX - Centro de Orquestación Multi-Agente para Desarrollo Mobile

Este repositorio actúa como la **Fuente Única de la Verdad (Single Source of Truth)** para la coordinación, gobernanza y auditoría de un enjambre de más de 100 agentes de IA especializados en **desarrollo de aplicaciones móviles** (Android, iOS, Flutter, React Native), operando sin colisiones de concurrencia mediante **GitHub Issues**.

---

## 🎯 Objetivo
Estandarizar cómo los agentes de IA diseñan, desarrollan, prueban y despliegan aplicaciones móviles cumpliendo reglas estrictas de hilo principal, permisos, conectividad offline, listas virtualizadas y seguridad móvil, mientras sincronizan su estado en tiempo real con la **APK Móvil de Control y Mando (C2)**.

---

## 🏗️ Arquitectura de Referencia (Escalable a 100+ Agentes)
- **Plano de Control (APK Móvil C2):** Interfaz segura para visualización de Issues/tareas, aprobación humana (Human-in-the-Loop) y monitoreo de salud del enjambre vía eventos de GitHub.
- **Patrón Maestro–Trabajador (`ORCHESTRATOR.md`) sobre GitHub Issues:** Un **Agente Orquestador (Manager)** divide los problemas en Issues atómicos con **Especialidad Requerida** y etiquetas (`status:available`, `specialty:*`), mientras **N Agentes Especialistas** reclaman tareas vía `gh api` (`assignees` + `holder:<agent-id>`) y registran su bitácora en comentarios del Issue (`list.md`/`task.md` y `logs.md` están **obsoletos**).
- **Enjambre de Agentes (>100):** Especialistas catalogados en `REGISTROS/AGENTS_REGISTRY.md` + Agentes de Revisión (QA y Seguridad).

---

## 📂 Estructura del Repositorio

- `AGENTS.md` — Contrato global y reglas innegociables de desarrollo móvil y concurrencia. **Léelo primero**.
- `ORCHESTRATOR.md` — Arquitectura Maestro–Trabajador, descomposición de problemas en Issues y protocolo de reclamación con `gh api`.
- `.github/ISSUE_TEMPLATE/tarea_agente.md` — Plantilla oficial de GitHub Issue para crear, reclamar y traspasar tareas sin colisiones.
- `REGISTROS/` — `AGENTS_REGISTRY.md` (catálogo de agentes) y `TOOLS_REGISTRY.md` (stack tecnológico mobile aprobado).
- `GOBERNANZA/` — `SECURITY_POLICY.md`, `APPROVAL_MATRIX.md` y `COST_GOVERNANCE.md`.
- `COMUNICACIÓN/` — `EVENTS_SCHEMA.md` y `ESCALATION_PROTOCOL.md`.
- `DESARROLLO MOBILE/` — `UI_UX_GUIDELINES.md`, `TESTING_STRATEGY.md`, `CI_CD_PIPELINE.md` y `STORE_PUBLISHING.md`.
- `APK MÓVIL/` — `APK_SPEC.md` y `NOTIFICATION_RULES.md`.
- `PLANTILLAS/templates/` — `PROJECT_TEMPLATE.md`, `TASK_TEMPLATE.md` y `FEATURE_TEMPLATE.md`.
- `ARQUITECTURA/` — `ARCHITECTURE.md` y `DEPLOYMENT.md`.
- `task.md` y `logs.md` — **Obsoletos (solo archivo histórico; prohibido editarlos para nuevas tareas).**

---

## 🚀 Flujo de Trabajo Obligatorio (Basado en GitHub Issues y `gh api`)
1. **Carga las reglas:** Lee `AGENTS.md`, `ORCHESTRATOR.md` y `REGISTROS/TOOLS_REGISTRY.md` al iniciar sesión.
2. **Busca una tarea libre de tu especialidad:** Consulta con `gh issue list --label "status:available" --label "specialty:<tu-especialidad>"` los Issues abiertos **sin `assignee`**.
3. **Reclama el Issue atómicamente (`gh api`):** Asígnate el Issue, cambia las etiquetas (`status:available` → `status:in-progress`, añade `holder:<agent-id>`) y publica `[CLAIM] <Nombre_Agente> / Session #<ID_Sesión>`.
4. **Desarrolla en rama aislada:** Crea `feature/<ID_TAREA>-<resumen>`, toca únicamente los archivos de tu alcance y cumple las reglas móviles (UI thread libre, estados `Cargando`/`Éxito`/`Error`/`Sin Conexión`, permisos, listas virtualizadas >20 ítems, cero secretos o `console.log`/`print` inseguros).
5. **Verifica localmente:** Ejecuta el linter, valida la compilación (`flutter analyze`, `npx expo run:ios --no-build`, `./gradlew assembleDebug`, `swiftlint`) y corre el **comando exacto de pruebas locales** definido en el Issue.
6. **Documenta en el Issue (sin editar `logs.md`):** Registra tu avance, errores o la **Nota de Traspaso** (estado del entorno, comandos exactos para continuar, archivos bloqueados) como **comentarios dentro del Issue**, enlaza tu PR (`Closes #<N>`) y actualiza las etiquetas (`status:in-review` / `status:blocked` / `status:done`).
