# 🏢 Proptech Marketing MX - Centro de Orquestación Multi-Agente (Swarm OSINT)

Este repositorio actúa como la **Fuente Única de la Verdad (Single Source of Truth)** 

## 🎯 Objetivo
Estandarizar cómo los agentes de IA leen, planifican, ejecutan y reportan su trabajo, eliminando colisiones, alucinaciones y riesgos de seguridad, mientras proporcionan un estado claro y en tiempo real a la **APK Móvil de Control y Mando (C2)**.

## 🏗️ Arquitectura de Referencia
- **Plano de Control (APK Móvil):** Interfaz segura para visualización de tareas, aprobación humana (Human-in-the-Loop) y monitoreo de salud del enjambre.
- **Orquestador Central:** Gestiona la cola de tareas (`list.md` lógico), asigna "Holders" (bloqueos distribuidos) y enruta eventos.
- **Enjambre de Agentes (>100):** Agentes especializados (Recolección OSINT, Análisis de Amenazas, Redacción, Frontend) que operan en entornos aislados (sandbox) y se comunican mediante un bus de eventos.

## 📂 Estructura del Sistema
- `AGENTS.md`: El "contrato" y reglas globales de gobernanza y ciberseguridad. **Léelo primero**.
- `list.md`: La lista priorizada de tareas. Representa el estado lógico de la cola de trabajo donde los agentes reclaman tareas.
- `logs.md`: El historial de auditoría estructurado de quién hizo qué, cuándo y bajo qué validaciones de seguridad.

## 🚀 Flujo de Trabajo Obligatorio
1. Lee `AGENTS.md` completamente al iniciar la sesión para cargar las reglas de gobernanza.
2. Revisa `list.md` y busca una tarea que NO tenga un "Titular (Holder)" asignado.
3. Reclama la tarea asignando tu ID de Agente único (evitando colisiones).
4. Ejecuta la tarea siguiendo estrictamente los "Criterios de Hecho" y las reglas de saneamiento de datos OSINT.
5. Registra tu actividad en `logs.md` y actualiza el estado en `list.md` para que la APK móvil refleje el cambio en tiempo real.