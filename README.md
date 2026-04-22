# Restaurante Genérico — Landing Page

Una landing page estática, responsiva y semánticamente accesible para un restaurante colombiano ubicado en Barranquilla. El proyecto fue construido con HTML5, CSS3 puro y JavaScript Vanilla, sin dependencia de frameworks ni librerías de componentes.

---

## Tabla de contenidos

- [Vista general](#vista-general)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Secciones de la página](#secciones-de-la-página)
- [Stack tecnológico](#stack-tecnológico)
- [Sistema de diseño](#sistema-de-diseño)
- [Características técnicas](#características-técnicas)
- [Responsividad](#responsividad)
- [Accesibilidad](#accesibilidad)
- [Uso y despliegue](#uso-y-despliegue)

---

## Vista general

El proyecto consiste en una página de aterrizaje (landing page) de una sola página (SPA-like) para un restaurante. Cuenta con navegación interna mediante anclas, secciones de contenido editorial, galería de platos, información institucional y mapa de ubicación embebido.

El diseño sigue una paleta de colores cálida inspirada en la gastronomía costeña colombiana, con tipografía editorial de alto contraste y animaciones sutiles que enriquecen la experiencia sin afectar el rendimiento.

---

## Estructura del proyecto

```
Landing Page - S3 EX/
├── index.html                  # Documento principal
└── assets/
    ├── css/
    │   └── style.css           # Hoja de estilos principal
    └── js/
        └── script.js           # Lógica del menú móvil
```

> El proyecto no requiere proceso de build, dependencias npm ni configuración adicional. Es completamente estático y puede abrirse directamente desde el navegador o desplegarse en cualquier servidor de archivos.

---

## Secciones de la página

### 1. `#hero` — Cabecera principal
Ocupa el 100% del alto de la ventana (`100vh`). Incluye:
- **Navbar** con logo textual y enlaces de navegación internos.
- **Hero content** con badge animado, titular principal, subtítulo y dos llamadas a la acción (CTA primaria y ghost).
- Imagen de fondo con efecto de zoom suave al hacer hover (`transform: scale(1.04)` con transición de 8 segundos).
- Animaciones de entrada encadenadas (`fadeUp`) con `animation-delay` escalonado.

### 2. `#platos` — Platos destacados
Galería de tres platos en cuadrícula de dos columnas. Características:
- Tarjetas con `overflow: hidden` y `border-radius` generoso.
- Overlay de información (nombre, descripción, precio) que aparece al hacer hover con transición de opacidad.
- Efecto de zoom en la imagen al pasar el cursor (`transform: scale(1.07)`).
- El tercer ítem (impar) se centra automáticamente ocupando ambas columnas al 55% de ancho.

### 3. `#sobre` — Sobre nosotros
Sección editorial en dos columnas (imagen + texto). Incluye:
- Imagen con borde asimétrico (`border-radius: 3rem 1rem 3rem 1rem`) y sombra profunda.
- Badge flotante posicionado en la esquina inferior derecha de la imagen.
- Métricas estadísticas (años, platos, clientes) con tipografía display de gran tamaño.

### 4. `#ubicacion` — Mapa y contacto
Sección en dos columnas sobre fondo verde oscuro. Incluye:
- Lista de datos de contacto con iconografía de Font Awesome.
- `<iframe>` de Google Maps embebido con bordes redondeados y sombra.

### 5. Footer
Pie de página en tres columnas (marca, navegación, redes sociales) con:
- Logo textual en color acento.
- Iconos de redes sociales con efecto hover de elevación y cambio de fondo.
- Franja inferior con nota de copyright.

---

## Stack tecnológico

| Tecnología | Versión / Fuente | Uso |
|---|---|---|
| HTML5 | — | Estructura semántica del documento |
| CSS3 | — | Estilos, layout, animaciones y responsividad |
| JavaScript (Vanilla) | — | Lógica del menú hamburguesa |
| Google Fonts | CDN | Tipografías `Playfair Display` y `Nunito` |
| Font Awesome | 6.0.0 (CDN) | Iconografía |
| Google Maps Embed API | Embed estático | Mapa de ubicación |
| Cloudinary | CDN externo | Hosting de imágenes |

---

## Sistema de diseño

El proyecto define sus tokens visuales mediante **variables CSS** en `:root`, facilitando la consistencia y el mantenimiento:

```css
:root {
    /* Tipografía */
    --fuente-display: 'Playfair Display', serif;   /* Titulares editoriales */
    --fuente-body:    'Nunito', sans-serif;          /* Texto corrido e interfaz */

    /* Paleta de color */
    --color-fondo:        #c99a5b;   /* Fondo cálido principal (tostado) */
    --color-fondo-claro:  #f2dfc0;   /* Fondo claro (crema) */
    --color-letra:        #4b2e2b;   /* Texto principal (marrón oscuro) */
    --color-letra-claro:  #fff8f0;   /* Texto sobre fondos oscuros */
    --color-verde:        #356040;   /* Color institucional primario */
    --color-verde-oscuro: #26472f;   /* Variante oscura para hover y footer */
    --color-acento:       #e8b87a;   /* Dorado, CTAs, highlights */
    --color-sombra:       rgba(75, 46, 43, 0.25);
}
```

### Tipografía
- **Playfair Display** (serif) — utilizada en titulares, nombres de platos y estadísticas. Aporta carácter editorial y sofisticación.
- **Nunito** (sans-serif) — utilizada en texto de cuerpo, navegación y etiquetas. Ofrece legibilidad y calidez.

### Animaciones definidas
| Nombre | Descripción |
|---|---|
| `fadeUp` | Entrada desde abajo con opacidad 0→1. Usada en los elementos del hero con delays escalonados. |
| `bounce` | Rebote vertical. Definida en CSS (sin uso activo en la versión actual). |

---

## Características técnicas

### CSS
- **Layout:** `CSS Grid` en navbar, cuadrícula de platos y footer; `Flexbox` en hero, sección "Sobre" y contacto.
- **Tipografía fluida:** uso de `clamp()` en títulos para escalar suavemente entre breakpoints sin media queries adicionales.
- **Transiciones:** todas las interacciones animadas están gestionadas por `transition` en CSS, sin JavaScript.
- **Scroll suave:** activado globalmente mediante `scroll-behavior: smooth` en el selector universal.
- **Scrollbar:** oculta globalmente con `scrollbar-width: none` para una presentación más limpia.

### JavaScript
El archivo `script.js` gestiona exclusivamente el comportamiento del menú hamburguesa en móvil:

```js
// Abre/cierra el menú y actualiza el atributo aria-expanded
hamburger.addEventListener('click', () => {
    const isOpen = navMenu.classList.toggle('nav-open');
    hamburger.classList.toggle('is-active');
    hamburger.setAttribute('aria-expanded', isOpen);
});

// Cierra el menú al hacer clic en cualquier enlace de navegación
navMenu.querySelectorAll('a').forEach(link => {
    link.addEventListener('click', () => {
        navMenu.classList.remove('nav-open');
        hamburger.classList.remove('is-active');
        hamburger.setAttribute('aria-expanded', 'false');
    });
});
```

---

## Responsividad

El diseño es **mobile-first en estructura** con breakpoints descendentes declarados en `@media`:

| Breakpoint | Cambios principales |
|---|---|
| `≤ 1024px` | Reducción de `padding` en secciones `sobre`, `mapa` y footer. |
| `≤ 920px` | Menú de escritorio oculto; aparece hamburguesa. Layouts de dos columnas pasan a una sola columna (`sobre`, `mapa`, `platos`). |
| `≤ 480px` | Ajuste de tamaño de logo, CTAs del hero en columna, reducción de estadísticas. |

---

## Accesibilidad

El proyecto incorpora buenas prácticas de accesibilidad web (WCAG):

- `aria-label` en el botón hamburguesa y en el `<nav>`.
- `aria-expanded` actualizado dinámicamente según el estado del menú.
- `aria-hidden="true"` en iconos decorativos de Font Awesome.
- `role="menubar"`, `role="none"` y `role="menuitem"` en la lista de navegación.
- `alt` descriptivo en todas las imágenes.
- `title` en el `<iframe>` del mapa de Google.
- Estructura semántica con `<header>`, `<section>`, `<footer>`, `<nav>`, `<ul>`, `<li>`.

---

## Uso y despliegue

### Ejecución local

No se requiere ningún proceso de instalación. Basta con abrir el archivo `index.html` directamente en el navegador, o servir la carpeta con cualquier servidor HTTP estático:

```bash
# Con Python 3
python -m http.server 3000

# Con Node.js (si se tiene npx disponible)
npx serve .
```

Luego accede a `http://localhost:3000` en tu navegador.

### Despliegue en producción

Al ser un proyecto completamente estático, puede desplegarse en cualquiera de las siguientes plataformas sin configuración adicional:

- **Netlify** — arrastrar y soltar la carpeta en el dashboard, o conectar con un repositorio Git.
- **Vercel** — importar el repositorio y desplegar directamente.
- **GitHub Pages** — habilitar Pages desde la configuración del repositorio apuntando a la rama `main`.
- **Amazon S3 + CloudFront** — subir los archivos y habilitar el hosting estático del bucket.

> **Nota:** Las imágenes del proyecto están hospedadas en Cloudinary. Si se requiere independencia total del CDN externo, deben descargarse y referenciarse localmente actualizando las rutas en `index.html`.

---

<div align="center">
  <sub>© 2026 Restaurante Genérico — Financiado por la sociedad de Chikiturbos.</sub>
</div>