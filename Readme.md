# 📱 Proptech Marketing MX - Centro de Orquestación Multi-Agente para Desarrollo Mobile

Este repositorio actúa como la **Fuente Única de la Verdad (Single Source of Truth)** para la coordinación, gobernanza y auditoría de un enjambre de más de 100 agentes de IA especializados en **desarrollo de aplicaciones móviles** (Android, iOS, Cross-platform).

## 🎯 Objetivo
Estandarizar cómo los agentes de IA diseñan, desarrollan, prueban y despliegan aplicaciones móviles, eliminando colisiones, inconsistencias de código y vulnerabilidades de seguridad móvil, mientras proporcionan un estado claro y en tiempo real a la **APK Móvil de Control y Mando (C2)**.

## 🏗️ Arquitectura de Referencia
- **Plano de Control (APK Móvil):** Interfaz segura para visualización de tareas, aprobación humana (Human-in-the-Loop) y monitoreo de salud del enjambre.
- **Orquestador Central:** Gestiona la cola de tareas (`list.md` lógico), asigna "Holders" (bloqueos distribuidos) y enruta eventos entre agentes.
- **Enjambre de Agentes (>100):** Agentes especializados en:
  - UI/UX Mobile (Material Design, Human Interface Guidelines)
  - Desarrollo Frontend (Kotlin, Swift, Flutter, React Native)
  - Desarrollo Backend (APIs, bases de datos, autenticación)
  - Testing (Unit tests, UI tests, performance tests)
  - Seguridad Móvil (ofuscación, almacenamiento seguro, análisis de vulnerabilidades)
  - DevOps Mobile (CI/CD, publicación en stores)

## 📂 Estructura del Sistema
- `AGENTS.md`: El "contrato" y reglas globales de gobernanza y desarrollo móvil. **Léelo primero**.
- `list.md`: La lista priorizada de tareas. Representa el estado lógico de la cola de trabajo donde los agentes reclaman tareas.
- `logs.md`: El historial de auditoría estructurado de quién hizo qué, cuándo y bajo qué validaciones.

## 🚀 Flujo de Trabajo Obligatorio
1. Lee `AGENTS.md` completamente al iniciar la sesión para cargar las reglas de gobernanza y stack tecnológico.
2. Revisa `list.md` y busca una tarea que NO tenga un "Titular (Holder)" asignado.
3. Reclama la tarea asignando tu ID de Agente único (evitando colisiones).
4. Ejecuta la tarea siguiendo estrictamente los "Criterios de Hecho" y las reglas de calidad de código móvil.
5. Registra tu actividad en `logs.md` y actualiza el estado en `list.md` para que la APK móvil refleje el cambio en tiempo real.