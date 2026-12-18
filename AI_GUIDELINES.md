# Estándares de Calidad para Código Móvil

## 1. Arquitectura
- Separa claramente la UI de la lógica de negocio (MVVM, Clean Architecture o similar).
- Los componentes de UI deben ser lo más "tontos" (dumb components) posible, recibiendo datos vía props/estado.

## 2. Rendimiento
- Evita renders innecesarios o reconstrucciones de listas completas. Usa virtualización (`ListView.builder`, `FlatList`).
- Libera suscripciones y controladores en el ciclo de vida de destrucción del componente.

## 3. Pruebas
- Todo servicio o función de lógica de negocio debe tener al menos una prueba unitaria.
- Usa mocks para las llamadas a red en las pruebas.

## 4. Convenciones de Commit
- `feat:` nueva funcionalidad móvil.
- `fix:` corrección de bug (especialmente crashes o UI).
- `refactor:` mejora de código sin cambiar comportamiento.
- `chore:` actualización de dependencias o configuración de build.