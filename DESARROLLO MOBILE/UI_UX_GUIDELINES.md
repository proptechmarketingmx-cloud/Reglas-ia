# 🎨 Guías de Diseño UI/UX Mobile (`UI_UX_GUIDELINES.md`)

Estándares visuales, de interacción y de accesibilidad obligatorios para todas las aplicaciones móviles de **Proptech Marketing MX**, garantizando experiencias nativas de alta calidad en Android, iOS y Cross-platform.

---

## 1. Principios por Plataforma

### Android — Material Design 3 (Material You)
- Utilizar componentes oficiales de `androidx.compose.material3` o Material Components.
- Implementar sistema de color basado en tokens (`primary`, `secondary`, `surface`, `background`, `error`, `onSurface`) con soporte completo para **Tema Claro y Tema Oscuro (Dark Mode)**.
- Respetar **Edge-to-Edge** (`WindowInsets`) y gestos de navegación del sistema.
- Usar tipografía escalable con `sp` y espaciados en múltiplos de `4dp` / `8dp`.

### iOS — Apple Human Interface Guidelines (HIG)
- Respetar patrones nativos de navegación (`NavigationStack`, `TabView`, sheets modales con detents).
- Utilizar tipografía dinámica (**Dynamic Type**) y **SF Symbols** cuando corresponda.
- Respetar **Safe Areas**, Dynamic Island y gestos nativos (swipe back).
- Usar colores semánticos del sistema (`label`, `secondaryLabel`, `systemBackground`) con soporte automático de Dark Mode.

### Cross-Platform (Flutter / React Native)
- Adaptar patrones de navegación y retroalimentación háptica/visual a la plataforma anfitriona (ej. scroll physics, diálogos de confirmación, pickers de fecha).
- Evitar clones "uncanny" de una plataforma sobre la otra; priorizar consistencia de marca sin violar hábitos nativos del usuario.

---

## 2. Accesibilidad Obligatoria (A11y)

Ninguna pantalla pasa a "Hecho" si incumple alguno de estos criterios:

1. **Etiquetas para lectores de pantalla:**
   - Android: `contentDescription` en todo ícono, imagen informativa o botón gráfico (`null` solo en elementos puramente decorativos).
   - iOS: `accessibilityLabel` y `accessibilityHint` en controles interactivos.
   - Cross-platform: `Semantics` (Flutter) / `accessibilityLabel` y `accessibilityRole` (React Native).
2. **Área táctil mínima:** Mínimo **48×48 dp** en Android y **44×44 pt** en iOS para todo elemento clickeable.
3. **Contraste de color:** Mínimo **4.5:1** para texto normal y **3:1** para texto grande o iconografía funcional (WCAG AA).
4. **Escalado de fuente:** La UI no debe recortarse ni superponerse al aumentar el tamaño de fuente del sistema al **200%**.

---

## 3. Estados de Pantalla Obligatorios

Toda pantalla conectada a datos o red debe implementar explícitamente los 4 estados:
- **Loading:** Skeletons o indicadores de progreso no bloqueantes cuando sea posible.
- **Content:** Datos renderizados con lazy loading para listas e imágenes.
- **Empty:** Estado vacío claro con ilustración/ícono y acción sugerida (CTA).
- **Error:** Mensaje humano comprensible (sin stack traces) + botón de reintento.

---

## 4. Idioma y Microcopy

- Todos los textos visibles al usuario, mensajes de error y etiquetas de accesibilidad deben redactarse en **Español (México)** claro, conciso y consistente.
- Prohibido dejar textos hardcodeados en vistas: usar `strings.xml` (Android), `Localizable.xcstrings` (iOS) o archivos i18n centralizados.
