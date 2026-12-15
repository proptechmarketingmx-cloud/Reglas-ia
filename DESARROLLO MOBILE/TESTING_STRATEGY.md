# 🧪 Estrategia de Testing Mobile (`TESTING_STRATEGY.md`)

Define la estrategia integral de calidad y verificación obligatoria antes de declarar cualquier tarea como "Completada" conforme al Protocolo de Hecho (DoD) de `AGENTS.md`.

---

## 1. Pirámide de Pruebas y Metas de Cobertura

| Nivel | Proporción Objetivo | Cobertura Mínima | Herramientas | Ejecución |
| :--- | :---: | :---: | :--- | :--- |
| **Unit Tests** | 70% | **≥ 80% en lógica de negocio** | JUnit5/MockK, XCTest, `flutter_test`, Jest | Cada commit y PR |
| **Integration Tests** | 20% | 100% contratos API/DB críticos | MockWebServer, Room in-memory, SQLite test | Cada PR |
| **UI / E2E Tests** | 10% | 100% flujos críticos | Compose Test/Espresso, XCUITest, Maestro/Detox | Pre-merge a `develop` / `main` |

---

## 2. Pruebas Obligatorias por Categoría

### A. Unit Tests
- Casos de uso / Interactors, ViewModels / BLoCs / Stores, mappers, validadores y utilidades de encriptación/autenticación.
- Deben ejecutarse **100% deterministas y sin red real** (usando fakes/mocks).
- Tiempo objetivo de ejecución de toda la suite unitaria: **< 2 minutos**.

### B. Integration Tests
- Serialización/deserialización JSON frente a respuestas reales anonimizadas y casos de error HTTP (`400`, `401`, `403`, `404`, `500`, timeouts).
- Migraciones de base de datos local (Room / CoreData / Drift) verificando que no haya pérdida de datos entre versiones.

### C. UI Tests (Flujos Críticos)
Todo flujo crítico debe contar con prueba automatizada antes de release:
1. Registro, Login y Autenticación Biométrica (incluyendo fallback a PIN/patrón).
2. Navegación principal (tabs, deep links).
3. Flujos transaccionales o de captura principal (formularios, validaciones, confirmaciones).
4. Manejo de estado offline y recuperación de red.

### D. Performance Tests (Obligatorio antes de DoD)
- **Tiempo de arranque en frío (Cold Start):** < 2.0 s en gama media.
- **Fluidez UI:** < 1% de frames perdidos (jank) en scroll de listas largas (60/120 fps).
- **Memoria:** Sin memory leaks detectados (LeakCanary en Android debug / Instruments Leaks en iOS).
- **Red y Batería:** Caché de imágenes y respuestas HTTP verificado; sin polling agresivo en segundo plano.

### E. Security Tests
- Validación automatizada contra **OWASP Mobile Top 10** por `Agente-Seguridad-Scanner-*`.
- Verificación de ausencia de secretos hardcodeados y comprobación de Certificate Pinning.

---

## 3. Criterio de Bloqueo

- **0% de tolerancia** a tests flaky ignorados o comentados (`@Ignore`, `skip`) sin ticket justificado y fecha de expiración.
- Si una suite falla más de 2 veces consecutivas tras ajustes, activar el **Circuit Breaker** (`ESCALATION_PROTOCOL.md`).
