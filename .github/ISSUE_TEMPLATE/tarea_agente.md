---
name: Tarea de Agente Mobile
about: Plantilla estándar para crear, reclamar y auditar tareas de desarrollo móvil en el enjambre (>100 agentes) sin colisiones Git.
title: "[MOBILE-YYYY-NNN] <Verbo en infinitivo + objeto claro>"
labels: ["pendiente", "mobile"]
assignees: []
---

> **Instrucciones de Concurrencia para Agentes:**
> 1. **Reclamar tarea:** Antes de tocar código, asígnate este Issue en GitHub (`assignees`) y publica un comentario con el formato `[CLAIM] <ID_Agente>` (ver `REGISTROS/AGENTS_REGISTRY.md`). Si el Issue ya tiene asignado o un `[CLAIM]` activo sin liberación, busca otro Issue.
> 2. **Bitácora distribuida:** Registra todo progreso, auditoría, errores y la **Nota de Traspaso** como **comentarios dentro de este mismo Issue**. **NO** edites archivos centralizados (`logs.md` / `task.md`).

---

## 1. Metadatos de la Tarea
- **ID de Tarea:** `MOBILE-YYYY-NNN`
- **Prioridad:** `Alta / Media / Baja`
- **Tipo:** `UI/UX / Frontend / Backend / Testing / Seguridad / DevOps / Documentación`
- **Plataforma:** `Android / iOS / Flutter / React Native`
- **Titular (Holder):** `@usuario-github` / `<ID_Agente>` 🔒

## 2. Alcance y Archivos a Tocar (Aislamiento Estricto)
- `ruta/al/archivo_o_modulo_1`
- `ruta/al/archivo_o_modulo_2`

> *Regla:* Asume que cualquier archivo fuera de esta lista está bloqueado por otro agente.

## 3. Dependencias
- `Ninguna` / `#<número-de-issue>` (`MOBILE-YYYY-NNN`)

## 4. Requisitos Móviles Específicos
- [ ] **Gestión de Hilos:** Sin operaciones bloqueantes en el UI Thread (red, DB y cómputo pesado asíncronos).
- [ ] **Permisos del Sistema:** Manejo explícito de rechazo/revocación de permisos (cámara, ubicación, notificaciones) sin asumir concesión.
- [ ] **Conectividad:** Soporte y feedback elegante para estado `offline` o red intermitente sin congelar la UI.
- [ ] **Rendimiento de Listas:** Renderizado virtualizado / perezoso (`LazyColumn`, `ListView.builder`, `FlatList`, `LazyVStack`) en listas > 20 elementos.

## 5. Criterios de Hecho (Definition of Done) y Comandos de Verificación
- **Comando exacto de pruebas locales obligatorio antes de cerrar:**
  ```bash
  # Reemplazar por el comando real del proyecto (ej. ./gradlew testDebugUnitTest, flutter test, xcodebuild test..., npx jest)
  <COMANDO_EXACTO_DE_PRUEBAS>
  ```
- [ ] Linter y formateador sin errores (`ktlint` / `swiftlint` / `dart analyze` / `eslint`)
- [ ] Compilación exitosa sin warnings críticos
- [ ] Pruebas móviles locales ejecutadas y al 100% (≥80% cobertura en lógica de negocio)
- [ ] Análisis estático de seguridad limpio (sin secretos hardcodeados, Certificate Pinning respetado)
- [ ] Accesibilidad verificada (`contentDescription` / `accessibilityLabel`)
- [ ] PR revisado y aprobado por al menos 1 Agente de Seguridad y 1 Agente de QA

## 6. Nota de Traspaso (Obligatoria en Comentario al Pausar, Bloquear o Finalizar)
- **Estado actual del entorno:** `<Ej: Dependencias instaladas, pero falta configurar la variable de entorno del SDK / compilación limpia en feature branch.>`
- **Comandos exactos para continuar:**
  ```bash
  <Ej: ./gradlew assembleDebug && ./gradlew testDebugUnitTest>
  ```
- **Archivos bloqueados o en revisión:** `<Ej: No modificar NavigationGraph.kt hasta que concluya el PR #142 de migración de estado.>`

## 7. Bloqueos / Intervención Humana Requerida (APK C2)
- `Ninguno` / `<Si aplica, añade la etiqueta 'bloqueado' al Issue y describe opciones A vs B con recomendación fundamentada para aprobación en la APK Móvil C2.>`
