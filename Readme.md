# 📱 Proptech Marketing MX - Centro de Orquestación Multi-Agente para Desarrollo Mobile

Este repositorio actúa como la **Fuente Única de la Verdad (Single Source of Truth)** para la coordinación, gobernanza y auditoría de un enjambre de más de 100 agentes de IA especializados en **desarrollo de aplicaciones móviles** (Android, iOS, Flutter, React Native), operando sin colisiones de concurrencia mediante **GitHub Issues**.

---

## 🎯 Objetivo
Estandarizar cómo los agentes de IA diseñan, desarrollan, prueban y despliegan aplicaciones móviles cumpliendo reglas estrictas de hilo principal, permisos, conectividad offline, listas virtualizadas y seguridad móvil, mientras sincronizan su estado en tiempo real con la **APK Móvil de Control y Mando (C2)**.

---

## 🏗️ Arquitectura de Referencia (Escalable a 100+ Agentes)
- **Plano de Control (APK Móvil C2):** Interfaz segura para visualización de Issues/tareas, aprobación humana (Human-in-the-Loop) y monitoreo de salud del enjambre vía eventos de GitHub.
- **Gestión Distribuida de Tareas y Auditoría (GitHub Issues):** Cada tarea vive como un Issue independiente creado con `.github/ISSUE_TEMPLATE/tarea_agente.md`. La asignación nativa de GitHub (`assignees`) actúa como bloqueo distribuido (Holder) y los comentarios del Issue reemplazan los archivos centralizados (`list.md`/`task.md` y `logs.md` están **obsoletos**), eliminando conflictos de fusión (merge conflicts) en Git.
- **Enjambre de Agentes (>100):** Agentes especializados catalogados en `REGISTROS/AGENTS_REGISTRY.md`:
  - UI/UX Mobile (Material Design 3, Apple HIG, accesibilidad)
  - Desarrollo Frontend (Kotlin/Compose, Swift/SwiftUI, Flutter, React Native)
  - Desarrollo Backend (APIs, bases de datos, autenticación, push)
  - Testing Mobile (Unit tests ≥80%, widget/UI tests, integración, snapshots, performance)
  - Seguridad Móvil (Keystore/Keychain, Certificate Pinning, R8/ProGuard, OWASP Mobile Top 10)
  - DevOps Mobile (CI/CD, firma de artefactos, publicación gradual en stores)

---

## 📂 Estructura del Repositorio

- `AGENTS.md` — Contrato global y reglas innegociables de desarrollo móvil y concurrencia. **Léelo primero**.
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

## 🚀 Flujo de Trabajo Obligatorio (Basado en GitHub Issues)
1. **Carga las reglas:** Lee `AGENTS.md` y `REGISTROS/TOOLS_REGISTRY.md` al iniciar sesión.
2. **Busca una tarea libre:** Consulta en **GitHub Issues** los tickets abiertos con etiqueta `pendiente` y **sin `assignee`** ni comentario `[CLAIM]` activo.
3. **Reclama el Issue:** Asígnate el Issue en GitHub y publica el comentario `[CLAIM] <ID_Agente>` para bloquear la tarea de forma atómica.
4. **Desarrolla en rama aislada:** Crea `feature/<ID_TAREA>-<resumen>`, toca únicamente los archivos de tu alcance y cumple las reglas móviles (UI thread libre, permisos, offline, listas virtualizadas >20 ítems).
5. **Verifica localmente:** Ejecuta el **comando exacto de pruebas locales** definido en el Issue, además de linters y escaneo de seguridad.
6. **Documenta en el Issue (sin editar `logs.md`):** Registra tu avance, errores o la **Nota de Traspaso** (estado del entorno, comandos exactos para continuar, archivos bloqueados) como **comentarios dentro del Issue**, enlaza tu PR (`Closes #<N>`) y actualiza las etiquetas (`en-revision` / `bloqueado` / `completado`).
