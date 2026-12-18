# Instrucciones para Agentes de IA

## Convenciones
- **Arquitectura**: Seguir Clean Architecture o MVVM según el stack móvil definido.
- **Nomenclatura**: `camelCase` para variables/funciones, `PascalCase` para clases/componentes.
- **Tipado**: Usar tipado estricto. Evitar `any` o tipos dinámicos sin justificación.

## Comandos de Referencia
- Linting: `npm run lint` / `flutter analyze`
- Pruebas: `npm run test` / `flutter test`
- Build: `npm run build:ios` / `flutter build apk`

## Límites y Prohibiciones
- ❌ NO hardcodear secrets, API keys o tokens (usar variables de entorno).
- ❌ NO modificar archivos de CI/CD o configuración de build sin aprobación explícita.
- ❌ NO ignorar warnings del compilador o linter.
- ❌ NO generar código deprecado o de versiones anteriores del framework.
- ✅ SIEMPRE incluir manejo de errores y estados de carga en la UI.