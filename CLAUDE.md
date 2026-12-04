# Proyecto: mi landing personal

## Stack
HTML5 + Tailwind CSS (cargado por CDN). Sin JavaScript propio, sin backend
y sin base de datos. Publicada en GitHub Pages.

## Normas
- Colores y tipografías se definen una sola vez como variables en el bloque
  `@theme` de Tailwind (que las convierte en variables CSS de :root). En las
  clases se usan esos nombres (p. ej. `bg-ink`, `text-accent`); nunca colores
  hexadecimales sueltos ni valores arbitrarios tipo `bg-[#123456]`.
- El HTML debe ser semántico: nada de <div> si existe una etiqueta con significado.
- Todas las imágenes llevan alt descriptivo.
- Diseño responsive pensado primero para móvil: clases base para móvil,
  prefijos `md:` y `lg:` para pantallas mayores.
- Contenido solo en español.
- Sencillez: cada bloque de código nuevo se explica en lenguaje claro.
- Antes de hacer cambios grandes, propón el plan y espera aprobación.
- Respóndeme en español.
