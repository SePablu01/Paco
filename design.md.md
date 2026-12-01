# Especificación de Diseño (`design.md`)

## 1. Estilo visual
Diseño minimalista y limpio inspirado en **Apple.com**: fondo gris muy claro (`#f5f5f7`), tarjetas blancas (`#ffffff`), tipografía legible y mucho espacio libre.

## 2. Estructura y medidas
- **Contenedor principal**: ancho variable entre `1000px` (`min-width`) y `2000px` (`max-width`).
- **Maquetación**: basada en **Flexbox** (`display: flex`) en cabecera, menú, bloque `main` + `aside`, tarjetas de artículos y footer.
- **Unidades**:
  - **Absolutas (`px`)**: estructura general (ancho del sitio, ancho del `aside`, separación entre cajas, bordes).
  - **Relativas (`rem`, `em`, `%`)**: tamaños de texto, márgenes interiores de botones y porcentaje de imágenes.

## 3. Paleta de colores (`:root`)
- Fondo general: `#f5f5f7`
- Fondo tarjetas: `#ffffff`
- Bloques secundarios: `#eef0f4`
- Texto principal: `#222222`
- Color de acento (botones e iconos): `#0071e3`
- Pie de página: `#1d1d1f`

## 4. Tipografía e iconos
- **Fuente**: `Inter` desde Google Fonts.
- **Iconos**: Font Awesome 6. Todas las imágenes llevan atributo `alt`.

## 5. Reglas para agentes IA
- Mantener Flexbox como sistema de colocación principal.
- Usar siempre las variables definidas en `:root`.
- Conservar el menú desplegable y el botón fijo en la esquina inferior derecha (`position: fixed`).