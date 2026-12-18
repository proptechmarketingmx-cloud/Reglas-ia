# Plantilla Base para Proyectos Móviles con IA

Repositorio base estandarizado para el desarrollo de aplicaciones móviles (iOS, Android o Cross-platform como Flutter/React Native), integrado con reglas de orquestación para agentes de IA.

## Instalación
1. Clonar el repositorio: `git clone <url>`
2. Copiar variables de entorno: `cp .env.example .env`
3. Instalar dependencias del proyecto móvil (ej. `npm install`, `flutter pub get` o `pod install`).

## Uso
- Este repositorio actúa como plantilla inicial. Copia su estructura y archivos de reglas (`AGENTS.md`, `Orchestrator.md`, etc.) a tu nuevo proyecto móvil.
- Los agentes de IA deben leer `AGENTS.md` antes de generar código.

## Estructura Base Esperada
- `/src` o `/lib`: Código fuente (componentes, servicios, modelos).
- `/tests`: Pruebas unitarias y de integración.
- `/.github/workflows`: Pipelines de CI/CD.