# 📱 Plantilla de Proyecto Mobile (`PROJECT_TEMPLATE.md`)

Usa esta plantilla al iniciar una nueva aplicación o iniciativa móvil coordinada por el enjambre multi-agente de **Proptech Marketing MX**.

---

## 1. Ficha General del Proyecto

- **Nombre del Proyecto:** `[Ej: Proptech CRM Mobile]`
- **Código / Prefijo de Tareas:** `[Ej: PROP-2026]`
- **Plataforma(s):** `[Android Nativo / iOS Nativo / Flutter / React Native]`
- **Repositorio Principal:** `[URL o ruta del repositorio de código]`
- **Líder / Supervisor Humano:** `[Nombre / ID en APK C2]`
- **Fecha de Inicio:** `[YYYY-MM-DD]`

---

## 2. Objetivo y Alcance

### Problema a Resolver
`[Describe en 2-3 líneas el objetivo de negocio y los usuarios finales.]`

### Alcance Incluido (In-Scope)
- `[Módulo / Capacidad 1]`
- `[Módulo / Capacidad 2]`

### Fuera de Alcance (Out-of-Scope)
- `[Exclusión explícita 1]`

---

## 3. Stack y Arquitectura Seleccionada

*(Debe estar validado contra `REGISTROS/TOOLS_REGISTRY.md`)*

- **Lenguaje & UI:** `[Ej: Kotlin + Jetpack Compose Material 3]`
- **Arquitectura:** `[Ej: MVVM + Clean Architecture + Multi-módulo]`
- **Persistencia Local:** `[Ej: Room + EncryptedSharedPreferences / Keystore]`
- **Red & APIs:** `[Ej: Retrofit + OkHttp con Certificate Pinning]`
- **CI/CD & Distribución:** `[Ej: GitHub Actions + Fastlane + Firebase App Distribution]`

---

## 4. Equipo de Agentes Asignado

*(Según nomenclatura de `REGISTROS/AGENTS_REGISTRY.md`)*

- **Orquestador:** `Agente-Orquestador-Maestro`
- **Arquitectura / UI:** `[IDs asignados]`
- **Frontend:** `[Cantidad y prefijos]`
- **Testing & Seguridad:** `[IDs de QA y Seguridad]`
- **DevOps:** `[IDs de DevOps]`

---

## 5. Presupuesto y Restricciones

- **Presupuesto diario de CI / Tokens:** `[Definir según COST_GOVERNANCE.md]`
- **SDKs de terceros aprobados (Nivel C):** `[Ninguno / Listar con aprobación APK]`
- **Criterios de Éxito (Release Gate):**
  - [ ] Cobertura unitaria ≥ 80% en lógica de negocio
  - [ ] 0 vulnerabilidades Críticas/Altas (OWASP Mobile Top 10)
  - [ ] Crash-Free Sessions objetivo ≥ 99.5%
  - [ ] Aprobación final en APK C2 para publicación en Stores
