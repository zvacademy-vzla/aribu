# ARIBU / CAMINO — Documentación Técnica Profundizada para Desarrolladores

**Producción:** <https://aribu-mu.vercel.app/>

**ARIBU / CAMINO** es una aplicación web enfocada en la lengua, cultura y narrativa de travesía Wayuu, construida bajo un paradigma *local-first* / *offline-resilient* y un lenguaje visual editorial oscuro de alto contraste tipográfico, capas atmosféricas y coreografías sincronizadas con el *scroll*.

Este documento está pensado como **manual técnico de referencia** para ingenieros *frontend*, desarrolladores creativos, diseñadores de interacción y colaboradores de contenido que mantienen o amplían la plataforma.

---

## Tabla de Contenidos

 1. \[Visión de Producto y Principios de Ingeniería\](#1-visión-de-producto-y-principios-de- Ingeniería)
 2. [Arquitectura del Frontend y Capas de Renderizado](#2-arquitectura-del-frontend-y-capas-de-renderizado)
 3. [Sistema de Diseño, Tipografía y Atmósfera Visual](#3-sistema-de-dise%C3%B1o-tipograf%C3%ADa-y-atm%C3%B3sfera-visual)
 4. [Motor de Movimiento, Scroll y Animación](#4-motor-de-movimiento-scroll-y-animaci%C3%B3n)
    * 4.1 [Revelado Escalonado por Palabra y por Letra](#41-revelado-escalonado-por-palabra-y-por-letra)
    * 4.2 [Marquesina Continua con Impulso de Scroll](#42-marquesina-continua-con-impulso-de-scroll)
    * 4.3 [Sección Horizontal Fijada al Scroll (07h, 12h, 18h, 22h)](#43-secci%C3%B3n-horizontal-fijada-al-scroll-07h-12h-18h-22h)
    * 4.4 [Cursor Personalizado, Etiquetas Contextuales y Magnetismo](#44-cursor-personalizado-etiquetas-contextuales-y-magnetismo)
 5. [Módulos Funcionales y Flujos de Interacción](#5-m%C3%B3dulos-funcionales-y-flujos-de-interacci%C3%B3n)
    * 5.1 [Camino de Aprendizaje y Evaluación con Retrotraducción](#51-camino-de-aprendizaje-y-evaluaci%C3%B3n-con-retrotraducci%C3%B3n)
    * 5.2 [Historias Bilingües, Traductor y Modo Campo / ONG](#52-historias-biling%C3%BCes-traductor-y-modo-campo--ong)
    * 5.3 [Simulación de Práctica Conversacional Offline](#53-simulaci%C3%B3n-de-pr%C3%A1ctica-conversacional-offline)
    * 5.4 [Fichas de Consulta Rápida, Guías de Puntos y Bitácora](#54-fichas-de-consulta-r%C3%A1pida-gu%C3%ADas-de-puntos-y-bit%C3%A1cora)
 6. [Modelo de Datos del Corpus y Esquemas](#6-modelo-de-datos-del-corpus-y-esquemas)
 7. [Gestión de Estado, `localStorage` y Resiliencia ante Errores](#7-gesti%C3%B3n-de-estado-localstorage-y-resiliencia-ante-errores)
 8. [Arquitectura Offline, Service Workers y Despliegue en Vercel](#8-arquitectura-offline-service-workers-y-despliegue-en-vercel)
 9. [Guía Práctica de Extensión para Desarrolladores](#9-gu%C3%ADa-pr%C3%A1ctica-de-extensi%C3%B3n-para-desarrolladores)
10. [Accesibilidad (a11y), Reducción de Movimiento y Rendimiento](#10-accesibilidad-a11y-reducci%C3%B3n-de-movimiento-y-rendimiento)
11. [Matriz de Depuración y Resolución de Problemas Comunes](#11-matriz-de-depuraci%C3%B3n-y-resoluci%C3%B3n-de-problemas-comunes)

---

## 1. Visión de Producto y Principios de Ingeniería

**ARIBU / CAMINO** articula dos dimensiones complementarias en una misma experiencia web:

1. **Dimensión pedagógica, lingüística y de campo:** Aprendizaje progresivo de Wayuunaiki, lectura bilingüe (ES / EN), retrotraducción para validar matices semánticos, notas culturales, práctica dialógica guiada sin conexión y fichas rápidas pensadas tanto para estudiantes como para equipos en terreno.
2. **Dimensión editorial y narrativa por *scroll* (CAMINO):** Una estructura rítmica que guía al usuario desde una portada tipográfica de alto impacto hacia un manifiesto, una marquesina continua, un recorrido horizontal fijado por franjas horarias (`07h`, `12h`, `18h`, `22h`), un índice con guías de puntos y sellos circulares en curva, una declaración de encuentro y un cierre tipográfico monumental.

### Principios Rectores

* **Local-First por defecto:** El progreso del usuario, el historial de práctica y el contenido base deben funcionar sin latencia de red ni dependencias críticas de APIs externas en tiempo de uso.
* **Claridad cultural y fidelidad semántica:** Toda traducción o ejercicio prioriza el contexto de uso y la retrotraducción antes que traducciones literales descontextualizadas.
* **Movimiento con propósito:** Las animaciones refuerzan la jerarquía lectora y el ritmo del recorrido; nunca deben obstaculizar el *scroll*, la selección de texto ni la navegación por teclado.
* **Aislamiento de fallos (*Graceful Degradation*):** Si WebGL no está disponible, si `localStorage` está bloqueado o si un observador no se dispara en entornos antiguos, la aplicación debe degradar sin lanzar excepciones no controladas.

---

## 2. Arquitectura del Frontend y Capas de Renderizado

El *frontend* se organiza en torno a una arquitectura de capas superpuestas sobre un lienzo oscuro unificado:

```text
+-------------------------------------------------------------------+
| z-91: .cursor-dot (puntero directo, solo punteros finos)         |
| z-90: .cursor-ring (anillo interpolado + etiqueta contextual)     |
+-------------------------------------------------------------------+
| z-50: .nav (cabecera fija, logo, indicador de hora/estado, enlaces)|
+-------------------------------------------------------------------+
| z-31: .grain (textura granulada animada, pointer-events: none)    |
| z-30: .vignette (viñeta radial oscura, pointer-events: none)      |
+-------------------------------------------------------------------+
| z-10: <main> & <footer> (secciones narrativas, módulos, diálogos)  |
+-------------------------------------------------------------------+
| z-1 : .hero__glow (resplandor radial cálido reactivo al puntero)   |
| z-0 : #three-backdrop (escena WebGL con Three.js, pointer-events) |
+-------------------------------------------------------------------+
```

### Reglas de Interacción entre Capas

* Las capas atmosféricas (`#three-backdrop`, `.hero__glow`, `.vignette`, `.grain`) y el cursor (`cursor-ring`, `cursor-dot`) **siempre** llevan `pointer-events: none` para garantizar que los clics, el *scroll* y la selección de texto lleguen limpiamente a `<main>`, `<header>`, `<footer>` y `<dialog>`.
* El desplazamiento horizontal del *body* se controla con `overflow-x: clip` en lugar de `overflow-x: hidden` cuando existen elementos con `position: sticky`, evitando que se rompa la fijación (*sticky pinning*) en navegadores modernos.

---

## 3. Sistema de Diseño, Tipografía y Atmósfera Visual

### Variables Semánticas y Paleta

| Token / Rol | Valor de Referencia | Uso Principal |
| :--- | :--- | :--- |
| Fondo base (`--bg-dark`) | `#0d0907` | Lienzo principal, evita blancos agresivos en lectura nocturna o ambiental |
| Superficie elevada (`--bg-elevated`) | `#15100d` | Tarjetas, cápsulas de estado, pestañas inactivas y diálogos (`<dialog>`) |
| Tinta primaria (`--fg-primary`) | `#f3ece4` | Titulares principales, texto activo, *lockups* tipográficos y *CTAs* |
| Tinta secundaria (`--fg-secondary`) | `#a89b8e` / `#9e9288` | Descripciones, etiquetas monoespaciadas, notas de contexto |
| Acento cálido (`--accent-rust`) | `#c2410c` / `#ea580c` | Indicador activo en vivo, estrellas de marquesina, barra de progreso y bordes de foco |
| Acento profundo (`--accent-crimson`) | `#991b1b` / `#b91c1c` | Gradientes de resplandor y énfasis secundario |
| Línea sutil (`--rule-hairline`) | `rgba(243, 236, 228, 0.14)` | Separadores estructurales entre secciones y filas de índice |

### Familias Tipográficas y Rol Editorial

1. **`Archivo` (Sans):** Aporta peso estructural, contundencia en titulares (`700`–`900`) y legibilidad en cuerpos interactivos.
2. **`Instrument Serif` (Serif itálica):** Se reserva para palabras ancla dentro de titulares o frases (`<em>`), creando un contraste cálido, humano y editorial frente a la geometría de `Archivo`.
3. **`JetBrains Mono` (Monoespaciada):** Se emplea en metadatos, numeración de capítulos (`(01)` a `(04)`), franjas horarias (`07h`, `12h`, `18h`, `22h`), coordenadas, reloj en vivo, contadores de pestañas y etiquetas de cursor.

---

## 4. Motor de Movimiento, Scroll y Animación

### 4.1 Revelado Escalonado por Palabra y por Letra

* **Por palabra (`[data-reveal-words]`):**
  1. Se recorren únicamente nodos de tipo `Node.TEXT_NODE` mediante `TreeWalker` para no destruir elementos hijos como `<em>` o `<strong>`.
  2. Cada token no vacío se encapsula en `<span class="reveal-word">` con un `transitionDelay` calculado como `Math.min(index * 28, 420)` ms. El tope (`420ms`) impide que oraciones largas tarden demasiado en completarse.
  3. Un `IntersectionObserver` (`threshold: 0.18`) añade `.is-visible` cuando el bloque entra en el *viewport*.
* **Por letra:**
  * En titulares de alto impacto, cada carácter visible se envuelve en un elemento de bloque en línea con retardo escalonado (`36ms` por carácter, acotado a `520ms`) y se revela mediante `IntersectionObserver`, preservando los espacios entre palabras.

### 4.2 Marquesina Continua con Impulso de Scroll

* La estructura duplica el contenido de una fila (`.marquee__row`) dentro de `.marquee__track` con estrellas (`✦`) como separadores rítmicos.
* En cada fotograma de `requestAnimationFrame`:
  * Se calcula `dt` (delta de tiempo en segundos, acotado a `0.05s` para evitar saltos tras cambiar de pestaña).
  * La velocidad efectiva combina una velocidad base constante con un `scrollBoost` acumulado en el evento `scroll` (`delta * 0.14`, acotado a `[-18, 18]`) y amortiguado en cada fotograma (`scrollBoost *= 0.92`).
  * Cuando `marqueeOffset` alcanza o supera el ancho de la primera fila (`rowWidth`), se ajusta mediante módulo/resta para lograr un bucle infinito sin parpadeos.

### 4.3 Sección Horizontal Fijada al Scroll (`07h`, `12h`, `18h`, `22h`)

La sección **El Camino** traduce el desplazamiento vertical en un recorrido horizontal de 4 tramos:

* **Tramo 01 (`07h` — Alborada):** Primer rumbo, frescura inicial y saludo.
* **Tramo 02 (`12h` — Cenit):** Pausa a la sombra y conversación pausada.
* **Tramo 03 (`18h` — Ocaso):** Voces de la tarde y relato compartido.
* **Tramo 04 (`22h` — Velada):** Camino bajo estrellas y síntesis nocturna.

#### Cálculo del Progreso y Transformación

Dado un contenedor exterior de altura `H_outer` (por ejemplo `360vh`) y una etapa *sticky* de alto `H_win = window.innerHeight`:

$$
s = \max(1,\; H_{\text{outer}} - H_{\text{win}})
$$

$$
\text{progress} = \operatorname{clamp}\!\left(\frac{-\text{rect.top}}{s},\; 0,\; 1\right)
$$

* El carril horizontal (de ancho `400%`, es decir, 4 paneles de `25%` cada uno) se desplaza desde `0%` hasta `-75%`:

  $$
  \text{translateX} = -(\text{progress} \times 75)\%
  $$
* La barra inferior escala en X con `transform: scaleX(progress)`.
* El índice de tramo activo (`0` a `3`) se deriva del progreso y sincroniza tanto la etiqueta superior como los marcadores clicables (`07h`, `12h`, `18h`, `22h`), que calculan el `scrollY` objetivo para llevar al usuario al tramo seleccionado.

### 4.4 Cursor Personalizado, Etiquetas Contextuales y Magnetismo

* **Anillo interpolado (`.cursor-ring`):** Sigue la coordenada del puntero mediante interpolación lineal (`lerp` con factor `0.16` por fotograma) para generar una estela suave.
* **Etiquetas contextuales (`data-cursor="Texto"`):** Al pasar sobre elementos con `data-cursor`, el anillo se expande, muestra el texto corto en su interior y oculta el punto central (`.cursor-dot`).
* **Botones magnéticos (`[data-magnetic]`):** Calculan el desplazamiento relativo del puntero respecto al centro del botón y aplican una traslación sutil (`0.24x`) en `pointermove`, restableciéndose a `(0, 0)` en `pointerleave`.

---

## 5. Módulos Funcionales y Flujos de Interacción

### 5.1 Camino de Aprendizaje y Evaluación con Retrotraducción

* **Estados de los nodos del camino:** `completed` (completado), `current` (activo/disponible) y `locked` (bloqueado hasta completar el anterior, salvo que se habilite exploración libre en desarrollo).
* **Tipos de ejercicios soportados:**
  * Selección múltiple y preguntas situacionales (`contexto`).
  * Completar espacios (`sentence` con huecos).
  * Construcción/ordenamiento de palabras (`words` seleccionables).
  * Emparejamiento de pares (`pairs` izquierda/derecha).
* **Retroalimentación pedagógica:** Cada comprobación evalúa la respuesta, actualiza el estado de sesión (vidas, racha, soles/recompensas) y expone **retrotraducción** y **nota cultural** para comprender cómo suena y qué implica realmente la expresión.

### 5.2 Historias Bilingües, Traductor y Modo Campo / ONG

* **Selector de idioma base (`ES` / `EN`):** Cambia los rótulos, traducciones y retrotraducciones visibles en historias y fichas.
* **Vista de segmentos:** Permite leer historia completa o revisar segmento por segmento con traducción, retrotraducción, nota contextual y distintivo de validación (`verificado`).
* **Modo Campo / ONG:** Optimiza el contraste y la legibilidad para lectura rápida en terreno, facilitando el acceso directo a frases y notas esenciales sin distracciones decorativas.

### 5.3 Simulación de Práctica Conversacional Offline

* Funciona mediante un grafo de turnos local (`turns`), sin necesidad de conexión a red ni latencia de API.
* Cada turno presenta la intervención del tutor, traducción/apoyo, nota de contexto y opciones de respuesta que avanzan al siguiente nodo (`next`) o cierran el diálogo con retroalimentación final.

### 5.4 Fichas de Consulta Rápida, Guías de Puntos y Bitácora

* **Guías de puntos (`leader-row__dots`):** Conectan visualmente el título y la nota breve de cada entrada con su etiqueta/hora (`07h · 01`, `GLOSA · 01`, etc.) mediante una línea punteada flexible (`flex: 1; border-bottom: 1px dotted ...`).
* **Sello circular SVG (`<textPath>`):** Rota suavemente alrededor de una estrella central (`✦`) reforzando el carácter editorial impreso.
* **Diálogo (`<dialog>`):** Al seleccionar una entrada del índice o abrir la bitácora, se rellenan los campos del modal y se abre con `dialog.showModal()`, soportando cierre nativo con `Escape` y clic en el *backdrop*.

---

## 6. Modelo de Datos del Corpus y Esquemas

Para mantener el código limpio y escalable, se recomienda separar los datos del corpus en módulos dedicados (por ejemplo `src/data/lessons.js`, `src/data/stories.js`, `src/data/dialogue.js`, `src/data/cards.js`) con la siguiente forma:

```js
/**
 * @typedef {Object} Exercise
 * @property {"mcq"|"context"|"fill"|"build"|"match"} type
 * @property {string} question
 * @property {string} [contexto]
 * @property {string} [sentence]
 * @property {string[]} [options]
 * @property {string[]} [words]
 * @property {Array<[string, string]>} [pairs]
 * @property {string|string[]} answer
 * @property {string} retrotraduccion
 * @property {string} nota_cultural
 */

/**
 * @typedef {Object} Lesson
 * @property {number} id
 * @property {string} title
 * @property {string} icon
 * @property {Exercise[]} exercises
 */

/**
 * @typedef {Object} StorySegment
 * @property {string} wayuunaiki
 * @property {string} es
 * @property {string} en
 * @property {string} retro_es
 * @property {string} retro_en
 * @property {string} nota
 * @property {boolean} verificado
 */
```

---

## 7. Gestión de Estado, `localStorage` y Resiliencia ante Errores

### Claves de Persistencia Local

| Clave `localStorage` | Tipo Esperado | Propósito | Valor por Defecto |
| :--- | :--- | :--- | :--- |
| `aribu_progress` | `number[]` | IDs de lecciones completadas | `[]` |
| `aribu_streak` | `number` | Racha de actividad/práctica | `0` |
| `aribu_gems` | `number` | Recompensas/soles acumulados | `0` |

### Patrón Seguro de Lectura y Escritura

```js
function safeReadJSON(key, fallback) {
  try {
    const raw = window.localStorage.getItem(key);
    if (!raw) return fallback;
    const parsed = JSON.parse(raw);
    return parsed ?? fallback;
  } catch (_err) {
    return fallback;
  }
}

function safeWriteJSON(key, value) {
  try {
    window.localStorage.setItem(key, JSON.stringify(value));
  } catch (_err) {
    // Ignorar en entornos sin cuota o con almacenamiento bloqueado
  }
}
```

---

## 8. Arquitectura Offline, Service Workers y Despliegue en Vercel

El sitio se sirve en <https://aribu-mu.vercel.app/>. Para garantizar un comportamiento robusto en despliegues y en contextos de conectividad limitada:

1. **Encabezados y reescrituras en Vercel (`vercel.json`):**
   * Asegurar que los archivos estáticos, fuentes y rutas no devuelvan `404` inesperados si se incorporan subrutas.
   * Configurar encabezados de caché apropiados para activos inmutables y revalidación controlada para el HTML principal.
2. **Estrategia Offline-First:**
   * Registrar un *Service Worker* (`sw.js`) que precachee el *shell* de la aplicación, hojas de estilo, scripts y el corpus JSON/JS.
   * Usar **Cache-First** para activos estáticos y el corpus local, y **Network-First con fallback a caché** para documentos HTML.
   * Escuchar `window.addEventListener('online')` y `window.addEventListener('offline')` para mostrar un indicador discreto de estado de conexión sin bloquear ninguna función local.

---

## 9. Guía Práctica de Extensión para Desarrolladores

### Agregar una Nueva Franja o Panel a "El Camino"

1. Añade un `<article class="camino-panel" data-stage="N">` dentro de `#camino-track` y ajusta el ancho de `#camino-track` (`100% * totalPaneles`) y el rango de desplazamiento (`(totalPaneles - 1) / totalPaneles * 100`).
2. Agrega el marcador correspondiente en `#camino-markers` y sincroniza el arreglo `stageLabels` y el divisor del índice activo.

### Agregar una Nueva Categoría al Índice con Guías de Puntos

1. Agrega la nueva clave en `INDEX_DATA` con objetos `{ name, note, tag, detail }`.
2. Añade el `<button role="tab" data-category="nueva_clave">Nombre<sup>0N</sup></button>` dentro de `.leader-tabs`.
3. Verifica que el texto de `name` y `note` sea conciso para que `.leader-row__dots` conserve visibilidad en pantallas medianas y estrechas.

### Convenciones de Código

* Evitar insertar cadenas no sanitizadas directamente en `innerHTML` cuando provengan de entradas de usuario o fuentes externas; escapar `<`, `>`, `&`, `"` y `'`.
* Mantener los selectores de animación y observadores desacoplados del contenido textual para poder actualizar copias o traducciones sin romper los *hooks* (`data-reveal-words`, `data-cursor`, `data-magnetic`).

---

## 10. Accesibilidad (a11y), Reducción de Movimiento y Rendimiento

* **Movimiento reducido (`prefers-reduced-motion: reduce`):** Cuando el usuario solicita reducir el movimiento en su sistema operativo, desactivar transiciones largas, rotaciones continuas (como el sello circular) y desplazamientos automáticos bruscos, manteniendo los estados visibles por defecto.
* **Navegación por teclado:** Todos los controles interactivos deben ser `<button>` o `<a>` nativos (o tener `role` y `tabindex` adecuados), con foco visible (`:focus-visible`) y soporte de `Escape` para cerrar diálogos.
* **Rendimiento gráfico:**
  * Limitar `renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))` en `Three.js`.
  * Animar exclusivamente `transform` y `opacity` en las rutinas de *scroll* y marquesina para mantener `60fps` estables.

---

## 11. Matriz de Depuración y Resolución de Problemas Comunes

| Síntoma | Causa Probable | Solución Recomendada |
| :--- | :--- | :--- |
| `position: sticky` en `#camino-stage` no se fija al hacer *scroll* | Algún ancestro tiene `overflow: hidden` en lugar de `overflow: clip` o `visible` | Cambiar `overflow-x: hidden` por `overflow-x: clip` en ancestros y revisar alturas de padres |
| Las palabras en `[data-reveal-words]` quedan con opacidad baja | El `IntersectionObserver` no ha alcanzado `threshold: 0.18` o el elemento está oculto | Revisar visibilidad del contenedor y ajustar `threshold` o `rootMargin` según el alto del elemento |
| El cursor personalizado no aparece o estorba | Dispositivo táctil (`pointer: coarse`) o falta de `pointer-events: none` | Verificar regla `@media (hover: none), (pointer: coarse)` y `pointer-events: none` en `.cursor-ring` / `.cursor-dot` |
| Se pierde el progreso tras recargar | `localStorage` bloqueado o JSON corrupto en una clave previa | Verificar `safeReadJSON` / `safeWriteJSON` y comprobar que las claves `aribu_progress`, `aribu_streak` y `aribu_gems` se serialicen correctamente |
| Fallos en entornos sin WebGL | GPU o contexto WebGL deshabilitado en el navegador | Asegurar que la inicialización de `Three.js` esté dentro de `try/catch` para que la app continúe sin errores |
