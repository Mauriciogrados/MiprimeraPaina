# 🧠 Infografía Interactiva — Bienestar Psicológico & Deep Learning

> Visualización tipo "Top 5" sobre los hallazgos clave del artículo académico:  
> **Design of Psychological Well-Being Education Environment Scheme Based on Deep Learning Theory**  
> DOI: [10.1155/2022/3460830](https://doi.org/10.1155/2022/3460830)  
> ⚠️ *Nota: artículo retractado por Hindawi en agosto de 2023.*

---

## 📋 Descripción del proyecto

Este proyecto consiste en una **infografía interactiva de una sola página** (`infografia_bienestar_psicologico.html`) construida únicamente con **HTML5 y CSS3** (sin JavaScript). Presenta cinco hallazgos clave del estudio mencionado en un formato dinámico y visualmente atractivo, optimizado para entornos educativos y digitales.

---

## 🗂️ Estructura de archivos

```
proyecto/
│
├── infografia_bienestar_psicologico.html   # Archivo principal (todo incluido)
└── README.md                               # Este documento
```

> El archivo HTML es **autocontenido**: todo el CSS está embebido en `<style>`. No requiere librerías externas ni conexión a internet.

---

## ✨ Características principales

| Característica | Detalle |
|---|---|
| Tecnología | HTML5 + CSS3 puro (sin JavaScript) |
| Diseño | Mobile-first, totalmente responsive |
| Efectos | Hover con transiciones `ease-in-out` de 0.4s |
| Ícono circular | Pseudo-elementos `::before` y `::after` con rotación animada |
| Línea ondulada | SVG en base64 con `@keyframes` de desplazamiento horizontal |
| Paleta | Tema científico oscuro (`#0A192F`, `#00B4D8`, `#90E0EF`) |
| Fuente | System UI / Segoe UI (sans-serif del sistema) |

---

## 🎨 Paleta de colores

```
#0A192F  →  Fondo principal (azul marino profundo)
#00B4D8  →  Acentos principales (cian brillante)
#90E0EF  →  Detalles suaves (cian claro)
#E6F1FF  →  Texto primario (blanco azulado)
#8892B0  →  Texto secundario (gris lavanda)
#CCD6F6  →  Texto de cuerpo (azul pálido)
```

---

## 🖱️ Interacciones (solo CSS)

Cada ítem de la lista responde al evento `:hover` con los siguientes efectos:

1. **Desplazamiento lateral** — el card se mueve `4px` hacia la derecha.
2. **Borde izquierdo iluminado** — aparece una línea de acento con degradado.
3. **Arco circular animado** — los pseudo-elementos `::before` y `::after` del ícono rotan `180deg` completando el círculo.
4. **Ícono escalado** — el fondo del ícono crece ligeramente (`scale(1.08)`).
5. **Título resaltado** — el color cambia a `#90E0EF`.
6. **Línea ondulada** — aparece bajo el título y se desplaza horizontalmente en bucle.
7. **Texto de descripción** — pasa de `#8892B0` a `#A8B2D8` (más legible).

---

## ⚙️ Guía de personalización

### Cambiar la velocidad del arco circular

Localiza en el CSS el comentario `CÓMO AJUSTAR LA VELOCIDAD DEL ÍCONO` y modifica la duración:

```css
/* Dentro de .icon-wrap, .icon-wrap::before, .icon-wrap::after */
transition: all 0.4s ease-in-out;
/*          ↑ cambia este valor */
/* Rápido: 0.2s | Normal: 0.4s | Suave: 0.7s | Lento: 1s */
```

### Cambiar el SVG de la línea ondulada

1. Diseña tu SVG personalizado, por ejemplo:

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="40" height="6">
  <path d="M0 3 Q10 0 20 3 Q30 6 40 3"
        fill="none" stroke="#00B4D8" stroke-width="1.5"/>
</svg>
```

2. Convierte el SVG a base64 usando una herramienta como [base64encode.org](https://www.base64encode.org/).
3. Reemplaza el valor en el CSS:

```css
.text-col h2::after {
  background-image: url('data:image/svg+xml;base64,TU_NUEVO_BASE64_AQUI');
}
```

### Cambiar la velocidad de la ola

```css
/* Dentro del bloque hover */
animation: wave-slide 2s linear infinite;
/*                    ↑ cambia este valor */
/* Veloz: 0.8s | Normal: 2s | Lento: 4s */
```

### Agregar o quitar ítems

Copia cualquier bloque `<li>` dentro de `<ul class="top-list">` y ajusta:
- El número en `<span class="item-number">`.
- El emoji en `<div class="icon-bg">`.
- El título en `<h2>`.
- La descripción en `<p>`.

---

## 📱 Responsive

| Breakpoint | Comportamiento |
|---|---|
| `< 480px` | Ícono reducido a 54×54px, padding compacto |
| `≥ 480px` | Ícono estándar 64×64px, diseño completo |
| Todos | `max-width: 720px` centrado con `margin: auto` |

---

## 📚 Contenido académico presentado

| # | Hallazgo | Tecnología |
|---|---|---|
| 01 | Educación psicológica basada en aprendizaje profundo | Deep Learning |
| 02 | Evaluación de salud mental con redes neuronales | BPNN |
| 03 | Optimización del modelo | Algoritmos Genéticos (GA) |
| 04 | Diagnóstico psicológico automatizado | Sistema online |
| 05 | Alta precisión del modelo | 92.47% de exactitud |

---

## ⚠️ Aviso sobre la fuente académica

El artículo original fue **retractado** por Hindawi en agosto de 2023 tras detectarse indicadores de manipulación del proceso de publicación, incluyendo: discrepancias en el alcance, contenido incoherente, citas inapropiadas y manipulación del proceso de revisión por pares.

Esta infografía se desarrolló con fines **educativos y de práctica en diseño de información**, no como respaldo o promoción del contenido científico del artículo.

---

## 👤 Créditos

**Diseñado por:** Mauricio Grados Rasmussen  
**Fuente:** Guo, L. (2022). *Design of Psychological Well-Being Education Environment Scheme Based on Deep Learning Theory.* Journal of Environmental and Public Health, Article ID 3460830.  
**DOI:** [10.1155/2022/3460830](https://doi.org/10.1155/2022/3460830)

---

*Infografía construida con HTML5 + CSS3 · Sin dependencias externas · Sin JavaScript*
