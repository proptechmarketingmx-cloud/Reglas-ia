# ✨ Plantilla de Feature Mobile (`FEATURE_TEMPLATE.md`)

Usa esta plantilla para especificar funcional y técnicamente una nueva funcionalidad antes de descomponerla en **GitHub Issues** atómicos usando `.github/ISSUE_TEMPLATE/tarea_agente.md`.

---

## 1. Resumen de la Feature

- **ID de Feature:** `[FEAT-YYYY-NNN]`
- **Nombre:** `[Nombre descriptivo de la funcionalidad]`
- **Proyecto:** `[Nombre del proyecto]`
- **Prioridad:** `[Alta / Media / Baja]`
- **Plataformas Objetivo:** `[Android / iOS / Cross-Platform]`

### Historia de Usuario
> **Como** `[tipo de usuario]`, **quiero** `[acción o capacidad]` **para** `[beneficio de negocio o experiencia]`.

---

## 2. Especificación UI/UX y Accesibilidad

- **Referencias de Diseño:** `[Enlace a Figma / Wireframes / Guía Material 3 o HIG]`
- **Flujo de Navegación:** `[Pantalla origen → Interacción → Pantalla destino]`
- **Estados Requeridos:**
  - Loading: `[Skeleton / Spinner]`
  - Empty: `[Mensaje + CTA]`
  - Error: `[Mensaje humano en Español (MX) + Reintentar]`
- **Accesibilidad:** `[contentDescription / accessibilityLabel, orden de foco, contraste AA]`

---

## 3. Contratos Técnicos y Datos

- **Endpoints / APIs involucradas:**
  - `METHOD /ruta` — Request/Response esperado y códigos de error.
- **Almacenamiento Local / Caché:**
  - `[¿Se guarda localmente? ¿Requiere Keystore/Keychain o SQLCipher?]`
- **Módulos Impactados:**
  - `[Lista de módulos o paquetes]`

---

## 4. Seguridad, Performance y Testing

- **Consideraciones de Seguridad (`SECURITY_POLICY.md`):**
  - `[Ej: Validación de sesión biométrica, Certificate Pinning, sin PII en logs]`
- **Presupuesto de Performance:**
  - `[Ej: Render < 16ms/frame, lazy loading de imágenes, soporte offline]`
- **Plan de Pruebas (`TESTING_STRATEGY.md`):**
  - Unit Tests: `[Casos clave]`
  - UI/E2E Tests: `[Flujo crítico a automatizar]`

---

## 5. Desglose en Tareas

| ID Tarea | Tipo | Título Corto | Dependencias |
| :--- | :--- | :--- | :--- |
| `[MOBILE-YYYY-NNN]` | `UI/UX` | `[...]` | `Ninguna` |
| `[MOBILE-YYYY-NNN]` | `Backend` | `[...]` | `Ninguna` |
| `[MOBILE-YYYY-NNN]` | `Frontend` | `[...]` | `[...]` |
| `[MOBILE-YYYY-NNN]` | `Testing` | `[...]` | `[...]` |
