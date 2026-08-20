# El Filo Barbería — Landing Page

Landing page de una sola vista para **El Filo**, una barbería tradicional ficticia
ubicada en Quetzaltenango. El sitio presenta la propuesta de la barbería, su lista
de precios, la historia del negocio y el horario/ubicación para reservar una cita.

Construida únicamente con **HTML5 semántico** y **CSS3** (sin frameworks ni
JavaScript), como práctica de estructura, accesibilidad y estilos desde cero.

## Estructura del proyecto

```
/
├── index.html          # Documento principal (header, nav, main, secciones, footer)
├── styles.css           # Hoja de estilos externa
├── assets/
│   └── sillon-barbero.svg   # Ilustración del sillón de barbero (imagen del hero)
└── README.md
```

## Cómo ejecutarlo

1. Cloná o descargá este repositorio.
2. Abrí la carpeta en **Visual Studio Code** (o Cursor).
3. Instalá la extensión **Live Server** si no la tenés.
4. Hacé clic derecho sobre `index.html` → **"Open with Live Server"**
   (o el botón "Go Live" en la barra inferior).
5. El sitio se abrirá automáticamente en `http://127.0.0.1:5500/` (o puerto similar).

No requiere instalación de dependencias ni compilación: es HTML y CSS puros.

## Detalles técnicos

- **Semántica:** `<header>`, `<nav>`, `<main>`, cuatro `<section>` (`hero`,
  servicios, nosotros, horario/ubicación) y `<footer>`, con jerarquía de
  encabezados `h1 → h2 → h3`.
- **Accesibilidad:** enlace "saltar al contenido", estados `:focus-visible`
  en enlaces y botones, texto alternativo descriptivo en la imagen, y
  animación del poste de barbero desactivada si el usuario prefiere
  movimiento reducido (`prefers-reduced-motion`).
- **CSS:** selectores de tipo, clase e ID; pseudoclases `:hover` y
  `:focus-visible`; modelo de caja (margin/padding/border) aplicado en
  tarjetas, botones y divisores; unidades relativas (`rem`, `em`, `%`,
  `clamp()`) para tipografía y espaciado.
- **Diseño:** paleta oscura de carbón con acentos en latón, rojo de barbería
  y azul acero, tipografía `Bebas Neue` (títulos), `Archivo` (texto) y
  `JetBrains Mono` (etiquetas y precios).
