# 🔒 Política de Seguridad Móvil (`SECURITY_POLICY.md`)

Esta política establece los controles de seguridad obligatorios para todas las aplicaciones móviles desarrolladas o mantenidas por los agentes de **Proptech Marketing MX**, alineados con **OWASP Mobile Top 10 (2024)** y las reglas de `AGENTS.md`.

---

## 1. Reglas de Tolerancia Cero (Bloqueantes)

Cualquier violación de los siguientes puntos **bloquea inmediatamente** el Pull Request, añade la etiqueta `bloqueado` en el Issue y dispara una alerta hacia la APK C2:

1. **Cero secretos hardcodeados:** Prohibido incluir API keys, contraseñas, tokens JWT, secretos OAuth, URLs privadas o certificados privados en el código fuente, `strings.xml`, `Info.plist` o archivos `.env` versionados. Usar `react-native-config`, `flutter_dotenv` (no versionado), variables de entorno de Xcode/Android Studio y almacenamiento seguro en Keystore/Keychain.
2. **Cero almacenamiento sensible en texto plano:** Prohibido guardar tokens, PII o datos financieros en `SharedPreferences`, `UserDefaults`, SQLite sin cifrar o archivos temporales externos.
3. **Cero comunicaciones sin cifrar:** Prohibido el tráfico HTTP en texto plano (`usesCleartextTraffic=false` en Android y App Transport Security estricto en iOS).

---

## 2. Controles por Categoría OWASP Mobile

### M1: Uso Inapropiado de Credenciales
- Usar exclusivamente **Android Keystore** (con `EncryptedSharedPreferences` si aplica) e **iOS Keychain** (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`).
- Tokens de sesión de corta duración con rotación automática mediante refresh tokens almacenados en enclave seguro.

### M3: Autenticación y Autorización Inseguras
- La autenticación biométrica (`BiometricPrompt` / `LocalAuthentication`) debe validar criptográficamente un objeto del Keystore/Keychain cuando proteja operaciones sensibles, no solo devolver un booleano de UI.
- Expirar sesión tras inactividad configurable en operaciones críticas.

### M5: Comunicación Insegura
- TLS 1.2+ obligatorio (preferente TLS 1.3).
- **Certificate Pinning** obligatorio para todas las APIs propias mediante `network_security_config.xml` (Android) / `URLSessionDelegate` o TrustKit (iOS), incluyendo pines de respaldo (backup pins) para rotación sin caída.

### M7: Protecciones Binarias Insuficientes
- Habilitar **R8 / ProGuard** (`isMinifyEnabled = true`, `isShrinkResources = true`) en builds release de Android.
- Eliminar `console.log`, `print`, `Log.d` y cualquier traza con datos sensibles o PII en variantes de producción; usar librerías de logging seguras y sanitizadas por entorno (`os.Logger`, Timber con R8, `react-native-logs`).
- Detectar entornos comprometidos (root / jailbreak / debugger activo) en módulos financieros o de administración (incluyendo la APK C2).

### M9: Almacenamiento Inseguro de Datos
- Desactivar backups automáticos en la nube para datos sensibles (`android:allowBackup="false"` o reglas estrictas de exclusión).
- Limpiar cachés de imágenes/red y clipboard al cerrar sesión.
- Enmascarar vistas sensibles al pasar la app a segundo plano (`FLAG_SECURE` en Android / blur overlay en iOS).

---

## 3. Auditoría de Dependencias y Código

- Todo PR es auditado por un `Agente-Seguridad-Scanner-*`.
- Escaneo obligatorio de secretos (`gitleaks` / `trufflehog`) en cada commit y PR.
- Dependencias con vulnerabilidades **Críticas o Altas** conocidas (CVE) impiden el merge hasta su actualización o mitigación aprobada por un humano.
- Cualquier vulnerabilidad que implique compromiso de diseño (ej. cambiar esquema de cifrado local) debe escalarse al supervisor humano vía APK móvil.
