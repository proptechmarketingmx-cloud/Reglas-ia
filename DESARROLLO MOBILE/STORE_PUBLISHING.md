# 🚀 Guía de Publicación en Stores (`STORE_PUBLISHING.md`)

Procedimiento estandarizado para empaquetar, validar, someter a revisión y liberar aplicaciones móviles en **Google Play Store** y **Apple App Store** bajo supervisión humana desde la APK C2.

---

## 1. Versionado Semántico y Códigos de Compilación

Formato obligatorio: `MAJOR.MINOR.PATCH` (ej. `2.4.1`) + `buildNumber` monotónico creciente:
- **Android:** `versionName = "2.4.1"`, `versionCode` entero autoincremental (por CI).
- **iOS:** `CFBundleShortVersionString = "2.4.1"`, `CFBundleVersion` autoincremental.

---

## 2. Checklist Pre-Publicación (Gate Obligatorio)

Antes de solicitar la aprobación **Nivel C** en la APK móvil para publicar:

- [ ] Todos los tests unitarios, de integración, UI y performance pasan en la rama `release/*`.
- [ ] Escaneo de seguridad (`SECURITY_POLICY.md`) sin vulnerabilidades críticas/altas.
- [ ] **Android:** Formato **AAB (Android App Bundle)** generado con **R8/ProGuard activo** y mapping file (`mapping.txt`) subido a Crashlytics/Play Console.
- [ ] **iOS:** Archivo **IPA** firmado con perfil App Store Distribution y símbolos `dSYM` subidos a Crashlytics/Sentry.
- [ ] Declaraciones de privacidad actualizadas (**Data Safety** en Google Play / **App Privacy** en App Store Connect) reflejando exactamente los SDKs incluidos.
- [ ] Notas de la versión (**Release Notes**) redactadas en **Español (México)**.
- [ ] Capturas de pantalla y metadatos actualizados si hubo cambios de UI visibles.

---

## 3. Estrategia de Despliegue Gradual (Staged Rollout)

Nunca liberar una actualización al 100% de usuarios de golpe:

1. **Día 0 — Track Interno / TestFlight:** Validación de humo (smoke test) por equipo QA y producto (24h).
2. **Día 1 — 10% de usuarios (Google Play) / Phased Release (Apple):** Monitoreo de **Crash-Free Sessions ≥ 99.5%** y latencias de API.
3. **Día 2 — 50% de usuarios:** Si métricas estables y sin regresiones en Sentry/Crashlytics.
4. **Día 3+ — 100% de usuarios:** Liberación total tras confirmación de estabilidad.

---

## 4. Protocolo de Rollback y Hotfix

Si durante el rollout gradual ocurre cualquiera de estas condiciones:
- Crash-Free Sessions cae por debajo de **99.0%**,
- Fallo en flujo crítico (login, pagos, navegación principal),
- Incidente de seguridad reportado:

1. **Detener (Halt) inmediatamente el rollout** en Google Play Console / App Store Connect (`Agente-DevOps-Mobile` + notificación urgente a APK C2).
2. Si el impacto supera el 10% ya distribuido, iniciar rama `hotfix/<ID>-<resumen>` desde `main`, aplicar corrección mínima, ejecutar pipeline completo y lanzar nuevo `PATCH` con prioridad máxima.
