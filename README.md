# Cafetería Aroma — Entrega Final (Responsive + SASS + Bootstrap)

Este proyecto cumple con los requisitos de la consigna: **sitio responsive** (mobile-first) maquetado con **Bootstrap 5** (grid + utilitarias), **SASS** con arquitectura por **partials**, uso de **variables, mixins, extend**, animaciones/transiciones; y enlaza **único CSS compilado** desde los SCSS.

## Estructura de carpetas
```
.
├─ index.html
└─ assets/
   ├─ css/
   │  └─ main.css              # CSS compilado desde SCSS (único linkado en el HTML)
   ├─ scss/
   │  ├─ base/
   │  │  ├─ _variables.scss
   │  │  ├─ _reset.scss
   │  │  └─ _typography.scss
   │  ├─ mixins/
   │  │  ├─ _breakpoints.scss  # @mixin respond(...)
   │  │  └─ _helpers.scss      # %btn-base y utilitarios
   │  ├─ components/
   │  │  ├─ _navbar.scss
   │  │  ├─ _hero.scss
   │  │  ├─ _cards.scss
   │  │  └─ _buttons.scss
   │  ├─ layout/
   │  │  ├─ _grid.scss
   │  │  └─ _footer.scss
   │  ├─ pages/
   │  │  └─ _home.scss
   │  ├─ utils/
   │  │  └─ _animations.scss
   │  └─ main.scss             # Importa todos los parciales
   └─ img/                     # (opcional)
```

## Tecnologías incluidas
- **Bootstrap 5** (CDN) — grid, utilitarias y JS del collapse de la navbar.
- **SASS/SCSS** — arquitectura modular:
  - **Variables:** paleta de cafés, tipografías, z-index, breakpoints.
  - **Mixins:** `respond()` para media queries, `fluid-type()` para tamaños fluidos.
  - **Extend:** `%btn-base` para normalizar botones.
  - **Map + @each:** genera utilidades de spacing (ej.: `.mt-sm`, `.pb-lg`).
  - **Nesting:** aplicado en componentes (navbar, hero, cards, footer).
- **Animaciones/Transiciones:** `@keyframes fadeUp`, `subtlePulse`, transiciones en tarjetas y botones.

## Cómo compilar SASS localmente (opcional para la corrección)
> Si el docente compila con Node/Dart Sass, el resultado será compatible. Para entregar alcanza con incluir `assets/css/main.css` (y el repo con los SCSS).

1. **Instalar** (una sola vez):  
   ```bash
   npm i -D sass
   ```

2. **Compilar una vez:**  
   ```bash
   npx sass assets/scss/main.scss assets/css/main.css --style=expanded --no-source-map
   ```

3. **Vigilar cambios (modo watch):**  
   ```bash
   npx sass assets/scss/main.scss assets/css/main.css --watch --style=expanded --source-map
   ```

> La **única hoja** CSS linkeada en `index.html` es `assets/css/main.css`, cumpliendo la consigna. Puedes subir el repo sin `node_modules` (ver `.gitignore`).

## Accesibilidad y Semántica
- Tags semánticos (`header`, `nav`, `main`, `section`, `footer`).
- Un solo `h1` por página, jerarquía de titulares.
- Imágenes con `alt` descriptivo y `loading="lazy"` donde corresponde.
- Navegación con enlaces internos y desplazamiento suave.

## Responsive y buenas prácticas
- Mobile-first, grid de Bootstrap (`container`, `row`, `col-*`), utilitarias (`gap`, `g-`, `py-*`, etc.).
- Sin **scroll horizontal** (normalizado con `box-sizing` y control de `overflow-x`).
- Imágenes `img-fluid` y contenedores con `max-width`.
- Animaciones sutiles y transiciones enfocadas en elementos relevantes (tarjetas/botones).

## Git y GitHub Pages
1. Inicializá tu repositorio (si aún no lo hiciste) y subí los archivos:
   ```bash
   git init
   git add .
   git commit -m "feat: estructura final (Bootstrap + SASS)"
   git branch -M main
   git remote add origin YOUR_REPO_URL
   git push -u origin main
   ```
2. Activá **GitHub Pages**: `Settings` → `Pages` → `Source: Deploy from a branch` → `Branch: main /root` → **Save**.  
3. Compartí la URL pública que te genere GitHub Pages.

## Notas
- No se incluyen `node_modules`. Ver `.gitignore`.
- El contenido es propio del proyecto (sin *lorem ipsum*). Las imágenes son de uso libre (Unsplash) y avatares de demostración.
- Podés ajustar dirección/horarios desde el footer (se actualizó a CABA para evitar referencias ficticias).

¡Éxitos con la entrega! ☕️
