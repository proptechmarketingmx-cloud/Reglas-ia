# 🎼 Protocolo del Agente Orquestador (`ORCHESTRATOR.md`)

Este documento define la arquitectura **Maestro–Trabajador (Manager–Worker)** y los comandos exactos de la API de GitHub (`gh api` / `gh issue`) para coordinar más de **100 agentes de IA en paralelo** sin conflictos de Git en archivos Markdown.

---

## 1. Jerarquía de Agentes (Patrón Maestro–Trabajador)

En lugar de que 100+ agentes lean y compitan sobre un archivo centralizado (`list.md` / `logs.md`), el enjambre opera en tres niveles estrictos:

1. **1 Agente Orquestador / Manager (`Agente-Orquestador-Maestro`):**
   - Recibe el requerimiento de negocio o problema de alto nivel.
   - Lo descompone en **subtareas atómicas con alcance disjunto** (sin archivos compartidos entre Issues simultáneos).
   - Crea los **GitHub Issues** usando `.github/ISSUE_TEMPLATE/tarea_agente.md`, define la **Especialidad Requerida** y las dependencias, y etiqueta cada Issue con `status:available`.
   - Enruta eventos críticos hacia la **APK Móvil C2** (`COMUNICACIÓN/EVENTS_SCHEMA.md`).
2. **N Agentes Especialistas (Trabajadores):**
   - Solo consultan y ejecutan Issues que coincidan con su **Especialidad Requerida** (ej. `Frontend Móvil`, `Backend API`, `QA Automatizado`, `DevOps Móvil (Fastlane)`).
   - Nunca editan archivos fuera de la sección **Alcance y Archivos a Tocar** de su Issue.
3. **Agentes de Revisión (QA + Seguridad):**
   - Validan Pull Requests, linters, cobertura (≥ 80%), compilación móvil y OWASP Mobile Top 10 antes de mover el Issue a `status:done`.

---

## 2. Cómo el Orquestador Divide un Problema en GitHub Issues

Ante un requerimiento complejo (ej. *"Implementar módulo de pagos con biometría"*), el Orquestador sigue este algoritmo:

1. **Partición por dominio y archivos:** Separa el trabajo por capas/plataformas con rutas exclusivas:
   - Issue A (`Backend API`): Endpoints y webhooks (`backend/payments/*`).
   - Issue B (`UI/UX Mobile`): Especificación Material 3 / HIG y tokens (`docs/ui/payments.md`).
   - Issue C (`Frontend Móvil` — depende de A y B): Pantallas, manejo de estados (`Cargando`, `Éxito`, `Error`, `Sin Conexión`), hilos y biometría (`mobile/features/payments/*`).
   - Issue D (`QA Automatizado` — depende de C): Tests E2E/Detox/Maestro (`tests/e2e/payments/*`).
2. **Creación programática vía `gh`:**
   ```bash
   gh issue create \
     --title "[MOBILE-2026-101] Implementar flujo de pagos biométrico en React Native" \
     --body-file .github/ISSUE_TEMPLATE/tarea_agente.md \
     --label "status:available,specialty:frontend-mobile,platform:react-native"
   ```
3. **Publicación de grafo de dependencias:** En cada Issue dependiente se referencia `#<N>` y se mantiene bloqueado hasta que el Issue padre tenga `status:done`.

---

## 3. Reclamación Atómica de Tareas con GitHub API (`gh api`)

Para evitar condiciones de carrera (race conditions) cuando múltiples agentes intentan tomar el mismo Issue, la reclamación se realiza mediante la API de GitHub:

### Paso 1: Listar Issues disponibles para tu especialidad
```bash
gh issue list \
  --state open \
  --label "status:available" \
  --label "specialty:frontend-mobile" \
  --json number,title,assignees,labels
```

### Paso 2: Verificar que `assignees` esté vacío y reclamar atómicamente
```bash
# 1) Asignar el Issue al agente / cuenta bot mediante gh api
gh api \
  --method POST \
  -H "Accept: application/vnd.github+json" \
  /repos/{owner}/{repo}/issues/<ISSUE_NUMBER>/assignees \
  -f "assignees[]=<GITHUB_BOT_OR_USER>"

# 2) Actualizar etiquetas de estado y titular (holder)
gh issue edit <ISSUE_NUMBER> \
  --remove-label "status:available" \
  --add-label "status:in-progress,holder:<AGENT_ID>"

# 3) Registrar el bloqueo con ID de Sesión en comentarios
gh issue comment <ISSUE_NUMBER> \
  --body "[CLAIM] Titular: <AGENT_ID> / Session #<SESSION_ID> | Especialidad confirmada."
```

> **Regla anti-colisión:** Si al re-consultar `gh api /repos/{owner}/{repo}/issues/<ISSUE_NUMBER>` aparecen múltiples `assignees` o un comentario `[CLAIM]` previo con timestamp anterior, el agente con timestamp posterior **debe soltar el Issue inmediatamente** (`--remove-assignee`), quitar su etiqueta `holder:*` y buscar otro Issue con `status:available`.

---

## 4. Ciclo de Etiquetas Oficiales en GitHub

| Etiqueta | Significado | Quién la aplica |
| :--- | :--- | :--- |
| `status:available` | Tarea lista para ser reclamada, sin titular | `Agente-Orquestador-Maestro` |
| `status:in-progress` | En ejecución activa por un especialista | Agente trabajador al hacer `[CLAIM]` |
| `status:blocked` | Circuit Breaker activado o requiere decisión humana (APK C2) | Agente trabajador / Orquestador |
| `status:in-review` | PR abierto; esperando validación de QA + Seguridad | Agente trabajador |
| `status:done` | Criterios DoD, compilación y pruebas móviles verificadas | Agente QA / Orquestador |
| `holder:<agent-id>` | Identificador del agente titular actual | Agente trabajador |
| `specialty:<tipo>` | Especialidad requerida (`frontend-mobile`, `backend-api`, `qa-auto`, `devops-mobile`) | `Agente-Orquestador-Maestro` |

---

## 5. Registro de Bitácora y Traspaso sin Conflictos

Todo progreso, error o **Nota de Traspaso** (con *Estado actual del entorno*, *Comandos exactos para continuar* y *Archivos bloqueados o en revisión*) se publica vía API como comentario en el Issue:

```bash
gh issue comment <ISSUE_NUMBER> --body-file handoff_comment.md
```

Con este modelo:
- **0 ediciones concurrentes** a archivos `list.md` o `logs.md`.
- **Trazabilidad completa** por Issue y por `Session #<ID>`, sincronizable vía webhooks de GitHub hacia la **APK Móvil C2**.
