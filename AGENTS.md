# 🤖 Reglas Globales para Agentes IA (AGENTS.md)

Este archivo contiene las reglas innegociables que TODO agente debe leer y seguir antes de ejecutar cualquier tarea listada en `list.md`.

## 1. Principios Fundamentales
- **Verifica, no asumas**: Antes de modificar código, lee el archivo. Antes de declarar una tarea "Hecha", ejecuta la verificación definida en `list.md`.
- **Aislamiento**: Si trabajas en paralelo con otros agentes, asume que los archivos que no están en tu sección "Archivos a tocar" están bloqueados o fuera de tu alcance.
- **Transparencia**: Si no sabes algo, no alucines. Marca la tarea con una "Nota de Traspaso" y solicita intervención humana solo si cumple los 4 criterios del punto 7 de la plantilla.

## 2. Reglas de Código y PropTech
- **Seguridad de Datos**: NUNCA hardcodees credenciales, tokens de APIs (ej. MLS, CRM, Stripe) o datos PII de clientes. Usa variables de entorno (`.env`).
- **Idioma y Tono**: Todo el código, comentarios y documentación generada debe estar en **Español (México)**, a menos que se especifique lo contrario para APIs externas.
- **Rendimiento**: Cualquier consulta a base de datos o API externa debe incluir manejo de errores (try/catch) y timeouts configurados.

## 3. Protocolo de "Hecho" (Definition of Done)
Una tarea NO está terminada hasta que:
1. El código pasa las verificaciones locales (ej. linter, formatter o script de validación).
2. Se ha actualizado la "Nota de Traspaso" en `list.md` si la sesión termina.
3. Se ha liberado o actualizado el "Titular (Holder)" en `list.md`.

## 4. Qué hacer en caso de error
Si un comando falla o un test no pasa más de 2 veces:
1. DETÉN la ejecución.
2. Escribe en `logs.md` el error exacto y el contexto.
3. Actualiza la "Nota de Traspaso" en `list.md` con "Intentado y descartado" y la razón.
4. No intentes arreglarlo a ciegas más de 3 veces. Solicita intervención humana.

# 🤖 Reglas Globales para Agentes de IA (AGENTS.md)

## 1. Propósito del Proyecto
[Breve descripción de 1-2 líneas sobre qué hace este proyecto de Proptech Marketing MX].

## 2. Stack Tecnológico
- Lenguaje: [Ej: Python 3.11, Node.js 20]
- Frameworks: [Ej: FastAPI, React, CrewAI]
- Base de datos: [Ej: PostgreSQL, Redis]

## 3. Reglas Innegociables (Strict Rules)
1. **Idioma**: Todo el código, comentarios y mensajes de commit deben estar en **español** (o inglés si es estándar del framework, especificar).
2. **Pruebas primero**: Antes de marcar una tarea como "Hecha", debes ejecutar y pasar las pruebas automatizadas asociadas.
3. **No adivinar**: Si falta una dependencia, una variable de entorno o una regla de negocio, consulta la sección "Pregúntame SOLO si" en `list.md`. No inventes datos de prueba (mocks) en producción.
4. **Modularidad**: Cada función/clase debe tener una sola responsabilidad. Máximo 50 líneas por función.
5. **Seguridad**: Nunca hardcodees credenciales, API keys o datos sensibles. Usa variables de entorno (`.env`).

## 4. Cómo Ejecutar y Verificar
- Instalar dependencias: `comando de instalación`
- Ejecutar pruebas: `comando de tests` (Ej: `pytest` o `npm test`)
- Linter/Formato: `comando de lint` (Ej: `ruff check .` o `eslint .`)

## 5. Definición de "Hecho" (Global)
Una tarea solo está "Hecha" cuando:
- El código está escrito y formateado.
- Las pruebas locales pasan al 100%.
- No hay advertencias (warnings) del linter.
- Se ha actualizado la `Nota de Traspaso` en `list.md`.