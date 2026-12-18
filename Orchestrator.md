# Reglas del Orquestador

## Delegación
- Dividir solicitudes complejas en 3 fases: 1) Modelo/Datos, 2) Lógica de Negocio/Servicios, 3) UI/Componentes.
- Asignar cada fase a un sub-agente especializado si está disponible.

## Prioridades
1. Seguridad y manejo de datos sensibles.
2. Funcionalidad crítica y prevención de crashes.
3. Rendimiento (rendimiento de lista, uso de memoria).
4. Estética UI/UX y refactorización.

## Condiciones de Detención
- Detenerse inmediatamente si hay errores de compilación o pruebas fallidas.
- Detenerse si los requisitos del usuario son ambiguos; pedir aclaración antes de asumir.

## Aprobación Humana Requerida
- Cambios en la arquitectura de directorios.
- Actualización de dependencias mayores (major versions).
- Inclusión o modificación de variables de entorno o secrets.