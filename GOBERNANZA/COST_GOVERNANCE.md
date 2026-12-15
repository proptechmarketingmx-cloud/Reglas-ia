# 💰 Gobernanza y Control de Costos (`COST_GOVERNANCE.md`)

Este documento regula el consumo de recursos computacionales, llamadas a modelos de IA, minutos de CI/CD y costos de SDKs o servicios en la nube generados por el enjambre multi-agente.

---

## 1. Presupuestos y Umbrales Operativos

| Recurso | Límite por Tarea | Límite Diario Global | Acción al Alcanzar 80% | Acción al Alcanzar 100% |
| :--- | :--- | :--- | :--- | :--- |
| **Tokens / Llamadas LLM** | Según complejidad (máx. 3 ciclos de reparación) | Definido por proyecto en `PROJECT_TEMPLATE.md` | Notificación informativa en APK (`COST_WARNING`) | Pausa automática de agentes no críticos (`COST_LIMIT_REACHED`) |
| **Runners CI/CD (macOS/Linux)** | Máx. 3 ejecuciones completas por PR | Cuota mensual del repositorio | Optimizar caché y evitar re-runs manuales | Bloqueo de builds no prioritarios; requiere aprobación APK |
| **Servicios Cloud / APIs Externas** | Solo mocks en unit/UI tests | Presupuesto sandbox asignado | Alerta a Orquestador | Deshabilitar pruebas contra entorno pago |

---

## 2. Circuit Breaker Económico

De acuerdo con la sección 4 de `AGENTS.md`:
- Un agente **no puede iterar a ciegas más de 3 intentos** (o más de 2 fallos repetidos del mismo comando/test).
- Esto evita bucles infinitos que queman tokens y minutos de CI (especialmente runners macOS para builds iOS, cuyo costo por minuto es ~10x superior al de Linux).
- Al activarse el Circuit Breaker, el costo acumulado de la tarea se registra en la Nota de Traspaso y se escala vía `ESCALATION_PROTOCOL.md`.

---

## 3. Reglas de Eficiencia para Agentes

1. **Lectura económica de contexto:** Buscar primero con herramientas de búsqueda antes de leer archivos completos; evitar cargar binarios o carpetas `build/`, `DerivedData/`, `node_modules/`.
2. **Pruebas locales antes de CI:** Ejecutar linter y tests unitarios del módulo afectado antes de disparar un pipeline completo de UI/E2E en macOS/emuladores.
3. **Mocks obligatorios:** Todas las pruebas unitarias y de integración automatizadas deben usar stubs/mocks para APIs de pago (mapas, pasarelas de pago, SMS/OTP, LLMs externos).
4. **Caché obligatorio en CI:** Reutilizar cachés de Gradle, CocoaPods/SPM, Pub y npm/Yarn en todos los workflows.

---

## 4. SDKs y Servicios de Terceros con Costo

Cualquier integración nueva que implique:
- Licencias comerciales o modelos por usuario activo mensual (MAU),
- Cobros por request/evento (ej. Google Maps Platform, Stripe, Twilio, servicios de biometría externos),
- Compromisos de SLA o contratos legales/privacidad (GDPR/LFPDPPP),

requiere **aprobación Nivel C** en `APPROVAL_MATRIX.md` con estimación de costo mensual para 1K, 10K y 100K usuarios activos antes de escribir código de integración.
