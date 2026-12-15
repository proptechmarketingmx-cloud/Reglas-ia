# ⚙️ Pipeline de Integración y Entrega Continua (`CI_CD_PIPELINE.md`)

Estándar de automatización CI/CD para todos los repositorios móviles gestionados por **Proptech Marketing MX**, optimizado para calidad, seguridad y control de costos (`COST_GOVERNANCE.md`).

---

## 1. Estrategia de Ramas (Git Flow Simplificado)

- `main`: Código en producción. Protegida; solo recibe merges desde `release/*` o `hotfix/*` con aprobación Nivel C.
- `develop`: Integración continua de features validados. Protegida; requiere PR verde + 1 QA + 1 Seguridad.
- `feature/<ID_TAREA>-<descripcion>`: Rama de trabajo por tarea (ej. `feature/MOBILE-2026-042-login-biometrico`).
- `fix/<ID_TAREA>-<descripcion>`: Corrección de bugs.

**Regla estricta:** Prohibido hacer commit o push directo a `main` o `develop`.

---

## 2. Etapas del Pipeline por Pull Request (PR)

Todo PR hacia `develop` o `feature` debe ejecutar secuencialmente (fallo rápido):

1. **Stage 1 — Higiene y Secretos (Runner Linux, ~1 min):**
   - Validación de formato de commit (**Conventional Commits**).
   - Escaneo de secretos (`gitleaks`).
2. **Stage 2 — Linter y Formato (Runner Linux, ~2 min):**
   - Android: `ktlintCheck` + `ktfmtCheck`
   - iOS: `swiftlint --strict` + `swiftformat --lint` (en macOS)
   - Flutter: `dart analyze --fatal-infos` + `dart format --set-exit-if-changed`
   - RN: `eslint` + `prettier --check` + `tsc --noEmit`
3. **Stage 3 — Build y Unit Tests (Con caché):**
   - Compilación sin warnings críticos.
   - Ejecución de 100% de unit tests + verificación de umbral **≥ 80% cobertura** en lógica de negocio.
4. **Stage 4 — Seguridad Estática (SAST):**
   - Análisis estático (Detekt / Semgrep / MobSF) y auditoría de dependencias (CVE check).
5. **Stage 5 — UI Tests & Performance Gate (Pre-merge a `develop` / `release`):**
   - Ejecución en emulador/simulador de flujos críticos.
   - Verificación de tamaño máximo del binario (APK/AAB/IPA).

---

## 3. Pipeline de Distribución (CD)

| Disparador | Destino | Firma | Aprobación Requerida |
| :--- | :--- | :--- | :--- |
| Merge a `develop` | Firebase App Distribution / TestFlight Interno | Certificado Debug/Ad-Hoc | Automática (CI verde) |
| Creación de rama `release/vX.Y.Z` | Track Beta Cerrada (Google Play / TestFlight Externo) | Keystore/Certificado Distribución (en Secrets CI) | QA + Seguridad |
| Tag `vX.Y.Z` en `main` | Producción (Stores con rollout gradual) | Keystore/Certificado Producción protegido | **Supervisor Humano vía APK C2** |

---

## 4. Gestión de Secretos en CI/CD

- Los keystores Android (`.jks`), contraseñas de firma, certificados Apple (`.p12`), provisioning profiles y API keys de App Store Connect / Google Play **jamás** residen en el repositorio.
- Se inyectan exclusivamente desde **Secrets cifrados del entorno CI** (GitHub Actions Secrets / Vault) en tiempo de compilación y se limpian al terminar el job.
