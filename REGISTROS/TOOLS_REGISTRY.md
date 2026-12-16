# 🛠️ Registro de Stack Tecnológico Mobile (`TOOLS_REGISTRY.md`)

Este documento define las herramientas, lenguajes, frameworks, linters y servicios aprobados para todo desarrollo móvil en **Proptech Marketing MX**. Ningún agente puede introducir librerías o SDKs fuera de este catálogo sin aprobación previa conforme a `APPROVAL_MATRIX.md`.

---

## 1. Plataformas y Lenguajes Oficiales

| Plataforma | Lenguaje Principal | UI Toolkit | Arquitectura Recomendada | Versión Mínima Objetivo |
| :--- | :--- | :--- | :--- | :--- |
| **Android Nativo** | Kotlin (100% preferido) | Jetpack Compose (Material 3) | MVVM + Clean Architecture + Coroutines/Flow | Android 8.0 (API 26) / Target API 35+ |
| **iOS Nativo** | Swift (Concurrency async/await) | SwiftUI (con puente UIKit si aplica) | MVVM + Clean Architecture + Combine/Observation | iOS 16.0+ |
| **Cross-Platform (Opción A)** | Dart | Flutter (Material 3 / Cupertino) | BLoC / Riverpod + Clean Architecture | Flutter Stable LTS |
| **Cross-Platform (Opción B)** | TypeScript (strict) | React Native (New Architecture) | Redux Toolkit / Zustand + React Query | RN LTS |

---

## 2. Almacenamiento, Red y Seguridad

| Capacidad | Android | iOS | Cross-Platform | Regla de Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Secretos / Tokens / Env** | Android Keystore + EncryptedSharedPreferences + `local.properties` | iOS Keychain + `.xcconfig` / env Xcode | `flutter_dotenv` + `flutter_secure_storage` / `react-native-config` + `react-native-keychain` | **Obligatorio**; nunca hardcodear API keys |
| **Logging Seguro** | Timber (solo debug, stripped en R8) | `os.Logger` (con `privacy: .private`) | `logger` (nivel controlado) / `react-native-logs` | Prohibido `console.log`/`print` con PII/tokens en prod |
| **Base de Datos Local** | Room (con SQLCipher si hay PII) | SwiftData / CoreData (FileProtection) | Drift / WatermelonDB encriptado | Requiere decisión arquitectónica en tareas nuevas |
| **Cliente HTTP** | Retrofit + OkHttp | URLSession + Alamofire (si aplica) | Dio / Axios + Fetch wrapper | **Certificate Pinning obligatorio** |
| **Autenticación Biométrica** | `androidx.biometric.BiometricPrompt` | `LocalAuthentication` (`LAContext`) | Wrapper nativo auditado | Siempre con fallback a PIN/patrón |
| **Ofuscación** | R8 / ProGuard (habilitado en release) | Símbolos ocultos / strip debug symbols | `--obfuscate --split-debug-info` / Hermes | Obligatorio en builds de producción |

---

## 3. Calidad de Código, Linters y Formateadores

Todo código debe pasar sin errores ni warnings antes de marcarse como hecho:

- **Android / Kotlin:** `ktlint` (linter), `ktfmt` (formateo), Android Lint y `./gradlew assembleDebug` (compilación).
- **iOS / Swift:** `swiftlint` (linter), `swiftformat` (formateo) y `xcodebuild build-for-testing` (compilación).
- **Flutter / Dart:** `flutter analyze` (`dart analyze`), `dart format --set-exit-if-changed` y `flutter build` / `flutter test`.
- **React Native / TS:** `eslint` + `prettier` + `tsc --noEmit`, `npx expo run:ios --no-build` / compilación nativa, y `detox` para E2E.

---

## 4. Testing y Análisis de Seguridad

| Tipo de Prueba | Android | iOS | Cross-Platform |
| :--- | :--- | :--- | :--- |
| **Unit Testing** | JUnit 5, MockK, Turbine | XCTest / Swift Testing | `flutter_test` / Jest |
| **UI / E2E Testing** | Compose UI Test, Espresso | XCUITest | Integration Test / Detox / Maestro |
| **Performance** | Android Profiler, Macrobenchmark | Xcode Instruments | Flutter DevTools / Flipper / Perf Monitor |
| **Seguridad (SAST/Secretos)** | Detekt Security, MobSF, Gitleaks | SwiftLint Security, MobSF, Gitleaks | Semgrep, MobSF, Gitleaks, `npm audit` / `dart pub` |

---

## 5. DevOps, CI/CD y Distribución

- **Control de versiones:** Git con Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).
- **Automatización CI/CD:** GitHub Actions + Fastlane (para compilación, firma y carga a stores).
- **Distribución Interna / QA:** Firebase App Distribution / TestFlight.
- **Notificaciones Push y Telemetría:** Firebase Cloud Messaging (FCM) / APNs, Crashlytics / Sentry (sin registrar PII).
