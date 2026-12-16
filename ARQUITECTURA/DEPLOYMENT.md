# 🚢 Guía de Despliegue del Ecosistema (`DEPLOYMENT.md`)

Documenta cómo desplegar, configurar y mantener operativos los componentes del centro de orquestación: repositorio de gobernanza, Orquestador Central, servicio de eventos/push y distribución de la **APK Móvil C2**.

---

## 1. Entornos Oficiales

| Entorno | Propósito | Datos y Credenciales | Acceso APK C2 |
| :--- | :--- | :--- | :--- |
| **`dev`** | Pruebas de flujos entre agentes y simulación de eventos | Mocks y tokens sandbox | Build Debug / QA |
| **`staging`** | Validación pre-productiva del Orquestador y pipelines móviles | Secretos de staging aislados | Firebase App Distribution (Interno) |
| **`production`** | Orquestación real de proyectos y aprobaciones HITL | Secretos en Vault/KMS + Keystore prod | Distribución privada firmada |

---

## 2. Despliegue del Orquestador y Bus de Eventos

### Requisitos Previos
- Acceso autenticado (SSH/Deploy Key con permisos mínimos) al repositorio SSOT y repositorios móviles.
- Proveedor de credenciales seguro (Vault / Secret Manager) para llaves de FCM, OAuth2/OIDC y tokens Git.
- Base de datos o cola duradera para persistir eventos `CRITICAL` pendientes de `ACK` por la APK.

### Pasos de Despliegue
1. Verificar variables de entorno obligatorias (nunca en código ni `.env` versionado):
   - `GIT_SYNC_REPO`, `EVENT_BUS_URL`, `FCM_SERVICE_ACCOUNT_REF`, `OIDC_ISSUER_URL`, `PINNED_CERT_SHA256`.
2. Ejecutar suite de pruebas de contrato de `EVENTS_SCHEMA.md` y validación de reglas de `NOTIFICATION_RULES.md`.
3. Desplegar el servicio del Orquestador con estrategia **Rolling Update / Blue-Green** sin pérdida de locks activos (`Titular (Holder)`).
4. Comprobar el endpoint de salud (`SWARM_HEARTBEAT`) y confirmar recepción de evento de prueba en la APK C2 de staging.

---

## 3. Construcción y Distribución de la APK Móvil C2

1. Compilar variante `release` desde `CI_CD_PIPELINE.md` con:
   - R8/ProGuard habilitado (`isMinifyEnabled = true`).
   - Pines TLS de producción verificados (`network_security_config.xml`).
   - Firma con Keystore de producción inyectado desde Secrets del CI.
2. Distribuir exclusivamente por canal privado autenticado (Google Play Managed / Firebase App Distribution restringido por lista blanca de supervisores).
3. Resguardar `mapping.txt` en el sistema de telemetría para desofuscar stack traces.

---

## 4. Monitoreo, Respaldos y Rollback

- **Observabilidad:** Alertar si el Orquestador deja de emitir `SWARM_HEARTBEAT` por > 2 minutos o si la cola de notificaciones `CRITICAL` acumula fallos de entrega.
- **Respaldos:** El historial del repositorio Git (`AGENTS.md`, `GOBERNANZA/`) junto con el respaldo exportado de **GitHub Issues** y sus eventos actúan como respaldo versionado; mantener réplica espejo (mirror) diaria.
- **Rollback:** En caso de regresión tras desplegar el Orquestador, revertir inmediatamente a la imagen/tag anterior estable preservando los locks (`assignees`) y comentarios activos en GitHub Issues, y notificar a los supervisores en la APK C2.
