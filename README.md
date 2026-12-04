# Mi landing page personal

Landing page personal de Elisa Rodríguez Contreras, arquitecta y directora de proyectos de edificación. Proyecto 1 del curso Makers IA.

## Ver la web
https://rodriguezcontrerasarq-code.github.io/Makers-IA_P1_Elisa-Rodriguez_landing/

## Tecnologías
- HTML5 semántico
- Tailwind CSS v4 (compilado con Tailwind CLI), con colores y tipografías definidos una sola vez en `@theme`
- Diseño responsive, pensado primero para móvil
- Sin JavaScript propio ni backend
- Publicada con GitHub Pages

## Cómo generar los estilos
La configuración de Tailwind está en `input.css` y el resultado se guarda en `styles.css`.

```bash
npm install      # instala Tailwind (solo la primera vez)
npm run dev      # regenera styles.css automáticamente mientras se edita index.html
npm run build    # genera styles.css optimizado antes de publicar
```

## Secciones
Perfil · Sobre mí · Trayectoria y proyectos · Competencias y formación · LinkedIn

## Qué he aprendido construyéndola
- Estructura semántica (`header`, `nav`, `main`, `section`, `article`, `footer`) y accesibilidad (textos `alt`, `aria-label`, orden de los títulos)
- Maquetación responsive con Grid y Flexbox a través de las clases de Tailwind (`sm:`, `md:`, `lg:`)
- Definir colores y tipografías como variables reutilizables
- Control de versiones con Git y GitHub, y publicación con GitHub Pages
