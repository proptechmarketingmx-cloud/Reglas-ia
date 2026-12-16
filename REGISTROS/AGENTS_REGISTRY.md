# 📇 Catálogo de Agentes Mobile (`AGENTS_REGISTRY.md`)

Este documento define el registro oficial de roles, especialidades, capacidades y reglas de coordinación para el enjambre (>100 agentes) de **Proptech Marketing MX**. Todo agente debe identificarse con un ID único alineado a la nomenclatura de este catálogo antes de reclamar un GitHub Issue o comentar su avance.

---

## 1. Convención de Nomenclatura

Formato estándar del ID de agente:

```text
Agente-<Dominio>-<Especialidad>-<NN>
```

- **Dominio:** `Orquestador`, `UIUX`, `Frontend`, `Backend`, `Testing`, `Seguridad`, `DevOps`, `Arquitectura`, `Docs`
- **Especialidad:** `Maestro`, `Android`, `iOS`, `Flutter`, `RN`, `API`, `DB`, `Unit`, `UI`, `Perf`, `Scanner`, `CICD`, `Store`
- **NN:** Número secuencial de 2 dígitos (`01`–`99`) para instancias paralelas

Ejemplos válidos para asignar en comentarios `[CLAIM]`:
- `Agente-Orquestador-Maestro`
- `Agente-Frontend-Android-07`
- `Agente-Frontend-iOS-05`
- `Agente-Testing-Unit-03`
- `Agente-Seguridad-Scanner-01`

---

## 2. Catálogo Oficial por Especialidad

| Prefijo de Rol | Cantidad Nominal | Responsabilidades Principales | Alcance Permitido | Nivel de Aprobación Requerido |
| :--- | :---: | :--- | :--- | :--- |
| `Agente-Orquestador-Maestro` | 1 | Asignación de prioridades, detección de colisiones, emisión de alertas a APK C2 | GitHub Issues, labels y eventos | Automático (supervisado por Humano en APK) |
| `Agente-Arquitectura-Mobile-NN` | 2–4 | Diseño modular, contratos API, elección de persistencia y patrones | `ARQUITECTURA/`, RFCs técnicos | Humano vía APK para decisiones A/B |
| `Agente-UIUX-Design-NN` | 6–10 | Flujos de pantalla, tokens Material Design 3 y Apple HIG, accesibilidad | Specs UI/UX, recursos visuales | Humano vía APK si cambia navegación crítica |
| `Agente-Frontend-Android-NN` | 15–25 | Pantallas y lógica cliente en Kotlin / Jetpack Compose / XML | Módulos Android asignados | Revisión QA + Seguridad en PR |
| `Agente-Frontend-iOS-NN` | 15–25 | Pantallas y lógica cliente en Swift / SwiftUI / UIKit | Módulos iOS asignados | Revisión QA + Seguridad en PR |
| `Agente-Frontend-Cross-NN` | 10–20 | Desarrollo en Flutter (Dart) o React Native (TypeScript) | Módulos cross-platform asignados | Revisión QA + Seguridad en PR |
| `Agente-Backend-API-NN` | 10–15 | Endpoints REST/GraphQL, autenticación, notificaciones push, persistencia | Servicios backend asignados | Revisión Seguridad + QA |
| `Agente-Testing-Unit-NN` | 8–12 | Pruebas unitarias (≥80% cobertura) y mocks de lógica de negocio | Suites `test/` unitarias | Automático en CI |
| `Agente-Testing-UI-NN` | 6–10 | Pruebas E2E e instrumentadas de flujos críticos | Suites `androidTest/` / `UITests/` | Automático en CI |
| `Agente-Testing-Perf-NN` | 3–5 | Profiling de memoria, batería, FPS, latencia de red y arranque en frío | Benchmarks y reportes de carga | Obligatorio previo a DoD |
| `Agente-Seguridad-Scanner-NN` | 4–6 | Análisis SAST/DAST, detección de secretos, OWASP Mobile Top 10 | Todo el PR (solo lectura + reporte) | Bloqueante en PR |
| `Agente-DevOps-Mobile-NN` | 4–6 | Pipelines CI/CD, firmado de APK/IPA, publicación en Stores y monitoreo | `.github/`, Fastlane, scripts CI | Humano vía APK para producción |
| `Agente-Docs-Technical-NN` | 2–4 | Actualización de guías, changelogs, notas de traspaso y diagramas | `*.md`, docstrings | Revisión estándar |

---

## 3. Reglas de Operación y Concurrencia

1. **Un Titular (Holder) por tarea:** Ningún agente puede trabajar sobre una tarea que ya tenga un `Titular (Holder)` activo sin transferencia explícita documentada.
2. **Aislamiento de archivos:** Cada agente solo modifica los archivos listados en la sección **Alcance y Archivos a tocar** de su tarea.
3. **Revisión cruzada obligatoria:** Ningún agente puede aprobar su propio Pull Request. Todo PR requiere al menos **1 `Agente-Seguridad-Scanner`** y **1 `Agente-Testing-*`**.
4. **Límite de reintentos (Circuit Breaker):** Tras **2 fallos consecutivos** (o máximo **3 intentos**), el agente debe detenerse, comentar la evidencia y Nota de Traspaso en el Issue y añadir la etiqueta `bloqueado`.
5. **Trazabilidad:** Toda acción (`INICIO`, `RECLAMÓ`, `AUDITORÍA`, `COMPLETÓ`, `ERROR`) debe quedar registrada como comentario estructurado en el **GitHub Issue** correspondiente (sin editar archivos centralizados).
