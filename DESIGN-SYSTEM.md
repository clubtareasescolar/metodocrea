# Design System — Método CREA
**Versión 1.0 · Sprint 1 · Julio 2026**

Este documento es la fuente de verdad visual del proyecto. Todo lo que se construya de aquí en adelante (landing, paneles, apps) debe derivarse de estos tokens, no reinventarlos por pantalla.

---

## 1. Principio rector

> "No debe parecer un conjunto de módulos independientes. Siempre debe sentirse como un camino."

Esta frase del brief es la regla de oro del sistema. Cada decisión de diseño —color, tipografía, layout— debe reforzar la idea de **progreso continuo**, nunca de piezas sueltas. Por eso el sistema está construido alrededor de un **degradado de 4 pasos** (verde → turquesa → azul → rosa) que es, literalmente, el propio logo CREA.

---

## 2. Color

### 2.1 Colores de fase (extraídos por muestreo de píxel directo del logo oficial)

Estos son los colores más importantes del sistema. Son la identidad de CREA — no son "colores de UI", son las 4 fases del método hechas color.

| Fase | Nombre de token | HEX | Uso |
|---|---|---|---|
| 🟢 Conoce | `--crea-green` | `#0E8B55` | Fase 1, iconos, badges, links de éxito |
| 🟡 Relaciona | `--crea-orange` | `#F5A623` | Fase 2, alertas suaves, destacados |
| 🔵 Ejercita | `--crea-blue` | `#0277B5` | Fase 3, elementos interactivos/actividad |
| 🩷 Avanza | `--crea-pink` | `#E4256E` | Fase 4, CTA principal, logros |
| — | `--crea-teal` | `#02836F` | Color puente verde→azul (usado en degradados, nunca solo) |

**Regla:** estos 4 colores casi nunca se usan como fondos sólidos grandes. Se usan como **acentos, iconos, bordes y texto**. El fondo casi siempre es cálido y neutro (ver 2.2). Esto evita que la plataforma se vea "infantil" (bloques de color saturado) y la mantiene "confiable" (mucho espacio neutro, color con propósito).

### 2.2 Neutros y fondos

| Token | HEX | Uso |
|---|---|---|
| `--cream` | `#FEF9EF` | Fondo base de toda la plataforma (no blanco puro — más cálido, menos clínico) |
| `--sage` | `#EEF4ED` | Fondo de secciones secundarias (ej. sección de padres) |
| `--white` | `#FFFFFF` | Tarjetas, superficies elevadas |
| `--ink` | `#0B1F27` | Texto principal — **no es negro puro**, es un petróleo oscuro tomado directamente del cuerpo de Toty. Esto amarra tipografía y mascota en un mismo lenguaje de color. |
| `--ink-soft` | `#4A5A61` | Texto secundario / descripciones |

### 2.3 Paleta de Toty (uso exclusivo del personaje e ilustraciones relacionadas)

| Token | HEX | Elemento |
|---|---|---|
| `--toty-body` | `#0B1F27` | Plumaje / cuerpo |
| `--toty-beak-yellow` | `#FCCF1C` | Base del pico |
| `--toty-beak-orange` | `#E64202` | Medio del pico |
| `--toty-beak-pink` | `#E4256E` | Punta del pico (coincide con `--crea-pink`, no es casualidad: ata a Toty visualmente con la fase "Avanza") |
| `--toty-backpack` | `#3E6318` | Mochila (verde oliva, distinto del verde CREA — evita confusión con "Conoce") |
| `--toty-feet` | `#FE9D01` | Patas |

**Regla crítica:** Toty **nunca se recolorea ni se reinterpreta**. Estos tokens son solo para que el resto de la UI (ilustraciones secundarias, iconos de "logros", empty states) pueda dialogar con él sin clonarlo.

### 2.4 Gradiente de marca

```css
--crea-gradient: linear-gradient(90deg,
  #0E8B55 0%,
  #02836F 33%,
  #0277B5 66%,
  #E4256E 100%);
```
Uso: barra de progreso maestra del estudiante, subrayados de headline, borde superior de las tarjetas de fase cuando están todas visibles juntas. **Nunca** como fondo de botón (demasiado dominante); se reserva para momentos de "recorrido completo".

---

## 3. Tipografía

Analizando el logotipo "CREA" y "Toty": ambos usan una geométrica **redondeada y gruesa**, de terminales curvos — no es un sans-serif genérico, tiene personalidad de rotulación hecha a mano pero controlada.

| Rol | Fuente | Por qué |
|---|---|---|
| **Display** (H1, wordmarks, números grandes de fase) | **Baloo 2** (Google Fonts) | Rounded, con el mismo peso visual y calidez que el logotipo CREA/Toty. Excelente soporte de tildes y ñ para español. |
| **Cuerpo / UI** (párrafos, botones, navegación) | **Nunito** (Google Fonts) | También redondeada en los remates, pero más neutra y legible en tamaños pequeños — evita que párrafos largos se sientan "de caricatura". Esta combinación es el mismo principio que usa Duolingo: display juguetón + cuerpo sobrio. |

### Escala tipográfica

| Token | Tamaño | Peso | Uso |
|---|---|---|---|
| `--text-display` | 56px / 1.05 | Baloo 2, 700 | H1 hero |
| `--text-h2` | 36px / 1.15 | Baloo 2, 700 | Títulos de sección |
| `--text-h3` | 22px / 1.2 | Baloo 2, 600 | Títulos de tarjeta |
| `--text-body-lg` | 19px / 1.6 | Nunito, 500 | Descripción hero |
| `--text-body` | 16px / 1.6 | Nunito, 400 | Párrafos generales |
| `--text-label` | 14px / 1.4 | Nunito, 700, uppercase, tracking +0.04em | Badges, eyebrows |

Mobile: escala se reduce ~30–35% en `--text-display` y `--text-h2`; el resto se mantiene (la legibilidad en móvil es prioridad sobre el impacto visual).

---

## 4. Forma, espaciado y elevación

| Token | Valor | Uso |
|---|---|---|
| `--radius-sm` | 12px | Inputs, chips pequeños |
| `--radius-md` | 20px | Tarjetas |
| `--radius-lg` | 28px | Contenedores grandes, hero cards |
| `--radius-pill` | 999px | Botones, badges (igual que el badge "MÉTODO CREA · 5 A 12 AÑOS" del logo) |
| `--space-*` | Escala base 4px: 4/8/12/16/24/32/48/64/96/128 | Todo el espaciado del sistema |
| `--shadow-soft` | `0 8px 24px rgba(11,31,39,0.08)` | Tarjetas en reposo |
| `--shadow-hover` | `0 12px 32px rgba(11,31,39,0.14)` | Tarjetas / botones en hover |

**Por qué sombras tintadas de `--ink` y no gris puro:** una sombra gris fría rompe la calidez de la paleta cream. Tintar la sombra con el mismo tono oscuro que el texto mantiene coherencia cromática incluso en la profundidad.

---

## 5. El "camino" — patrón estructural central

Este es el elemento de firma del sistema (no decorativo, es la traducción literal del brief).

Las 4 fases **nunca se presentan como 4 tarjetas sueltas en una grilla neutra**. Se presentan como **estaciones de un mismo camino**:

- Conectadas por una línea/trazo continuo (punteado o curvo), no por flechas sueltas entre cajas.
- Cada estación hereda el color de su fase únicamente en el número, el ícono y el borde superior — nunca en el fondo completo de la tarjeta (mantiene orden visual).
- El trazo del camino usa el `--crea-gradient` completo, reforzando que las 4 fases son **un solo recorrido**, no 4 productos distintos.
- Toty se posiciona como quien "abre camino" — al inicio del trazo, nunca flotando sin relación con la estructura.

Este patrón se reutiliza en el futuro dashboard del estudiante (será su propio "mapa de progreso"), así que se documenta aquí como componente base, no solo como sección de landing.

---

## 6. Componentes base (Sprint 1)

- **Botón primario** (`--crea-pink`, pill, sombra suave, texto blanco) — acción principal ("Soy nuevo").
- **Botón secundario** (outline `--ink`, fondo transparente, pill) — acción alterna ("Ya tengo código").
- **Badge/eyebrow** (pill, fondo `--sage`, texto `--crea-green`, ícono) — contexto breve ("MÉTODO CREA · 5 A 12 AÑOS").
- **Tarjeta de fase** (`--white`, `--radius-md`, `--shadow-soft`, borde superior de 4px en el color de fase).
- **Tarjeta de beneficio** (ícono circular tintado + texto corto) — usada en sección de padres.

---

## 7. Voz y microcopy

- Español neutro, cercano pero no infantilizado ("tu hijo/a", no "tu peque").
- Verbos en modo activo e imperativo suave: *"Inscribe a tu hijo/a"*, no *"Registro de estudiante"*.
- Toty **habla en primera persona** solo en momentos de acompañamiento directo (bienvenida, logros). En la landing institucional, Toty acompaña visualmente pero el copy principal lo lleva la marca, no el personaje — para mantener el tono "confiable" que pide el brief.

---

## 8. Accesibilidad (no negociable)

- Contraste mínimo AA: `--ink` (#0B1F27) sobre `--cream` (#FEF9EF) = 15.8:1 ✅
- `--crea-pink` sobre blanco para texto de botón = usar siempre texto blanco sobre pink, nunca pink como texto sobre cream (falla AA en tamaños pequeños).
- Todo elemento interactivo con estado `:focus-visible` marcado (outline de 3px en `--crea-blue`).
- Toty siempre lleva `alt` descriptivo funcional, nunca decorativo vacío, porque cumple rol pedagógico.
- Tamaño mínimo de zona táctil: 44×44px (crítico dado que padres y niños usarán la plataforma desde móvil).

---

## 9. Assets procesados en este sprint

- `toty-web.png` — Toty con fondo transparente, recortado y optimizado.
- `logo-web.png` — Logo CREA con fondo transparente, recortado y optimizado.

Ambos derivados de los archivos originales sin alterar el arte, solo removiendo fondo y recortando márgenes.
