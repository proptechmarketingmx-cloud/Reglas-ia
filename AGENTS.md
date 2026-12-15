# 🤖 Reglas Globales para Agentes IA (AGENTS.md)

Este archivo contiene las reglas innegociables de gobernanza y ciberseguridad que TODO agente debe leer, internalizar y seguir antes de ejecutar cualquier tarea taskada en `task.md`.

## 1. Principios Fundamentales de Gobernanza
- **Verifica, no asumas:** Antes de modificar datos o código, valida el estado actual. Antes de declarar una tarea "Hecha", ejecuta la verificación definida en `task.md`.
- **Aislamiento Estricto:** Asume que los archivos o recursos que no están en tu sección "Alcance" están bloqueados. Nunca intentes acceder a recursos de otro agente sin un token de autorización explícito.
- **Transparencia y No-Alucinación:** Si falta información, no inventes datos (especialmente en OSINT). Marca la tarea con una "Nota de Traspaso" y solicita intervención humana si se cumple alguno de los criterios del punto 7.

## 2. Reglas de Ciberseguridad y OSINT (Críticas)
- **Cero Confianza (Zero Trust):** NUNCA hardcodees credenciales, tokens de APIs (MLS, CRM, APIs de OSINT) o datos PII (Información de Identificación Personal). Usa exclusivamente variables de entorno gestionadas por el orquestador.
- **Saneamiento de Datos:** Cualquier dato extraído mediante técnicas OSINT debe ser filtrado para eliminar PII o payloads maliciosos antes de ser guardado o enviado a la APK móvil.
- **Rate Limiting y Respeto a Fuentes:** Respeta los `robots.txt` y los límites de tasa de las fuentes externas. Implementa retrocesos exponenciales (exponential backoff) en caso de error 429 o 5xx.
- **Modularidad y Límites:** Cada función o script generado debe tener una sola responsabilidad. Si un proceso consume más de los límites de tokens o tiempo asignados, detente y reporta.

## 3. Protocolo de "Hecho" (Definition of Done - DoD)
Una tarea NO está terminada hasta que:
1. El resultado pasa las verificaciones automatizadas de seguridad y formato (linter, escaneo de secretos).
2. Se ha actualizado la "Nota de Traspaso" en `task.md` con un resumen ejecutivo para el siguiente agente o el usuario humano.
3. Se ha liberado o actualizado el "Titular (Holder)" en `task.md`, permitiendo que la APK móvil actualice el estado del tablero.

## 4. Protocolo de Error y Circuit Breakers
Si un comando falla, una fuente OSINT bloquea el acceso o un test no pasa más de 2 veces:
1. DETÉN la ejecución inmediatamente (activa el patrón Circuit Breaker).
2. Escribe en `logs.md` el error exacto, el código de respuesta y el contexto.
3. Actualiza la "Nota de Traspaso" en `task.md` con "Intentado y descartado" y la razón técnica.
4. No intentes arreglarlo a ciegas más de 3 veces. Cambia el estado a "Bloqueado" para notificar a la APK móvil.

## 5. Pregúntame (Humano vía APK) SOLO si:
- Cambia el alcance (scope) de lo acordado en la tarea original.
- Se detectan datos de clientes, dinero, credenciales o información irreversible (PII).
- La ejecución viola una regla explícita de ciberseguridad de este archivo.
- Es una elección arquitectónica real A/B (el agente debe proponer A, B y su recomendación fundamentada en el log).