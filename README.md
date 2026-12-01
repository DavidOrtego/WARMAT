# WARMAT | Jiu Jitsu Co.

Maquetación web de la tienda online de ropa y equipamiento deportivo de Jiu Jitsu **WARMAT**, desarrollada con **HTML5 semántico**, **SASS** con nomenclatura **BEM** y enfoque **Mobile First**.

## Vistas

- `index.html`: página de inicio (cabecera, buscador y cesta, carrusel, catálogo de productos y pie de página).
- `producto.html`: vista de detalle de producto (migas de pan, galería, selector de tallas, cantidad, botón CTA y descripción).

## Estructura del proyecto

```text
WARMAT/
├── index.html
├── producto.html
├── images/
├── build/
│   └── index.css
└── styles/
    ├── base/
    │   ├── _variables.scss
    │   └── _reset.scss
    ├── components/
    │   ├── _buttons.scss
    │   ├── _forms.scss
    │   └── _nav.scss
    ├── layout/
    │   ├── _header.scss
    │   ├── _footer.scss
    │   └── _grid.scss
    ├── pages/
    │   ├── _home.scss
    │   └── _product.scss
    └── main.scss
```

## Guía de estilos aplicada

- **Colores**: Deep Black (`#0F1113`), Carbon Gray (`#1A1D20`), Blood Red (`#9E2A2B`), Bright Crimson (`#C93436`), Pure White (`#FFFFFF`) y Cool Gray (`#9CA3AF`).
- **Tipografías**: `Bebas Neue` (titulares, precios y CTA) y `Plus Jakarta Sans` (textos, UI y navegación).
- **Responsive**: diseño **Mobile First** con salto a escritorio en `@media (min-width: 768px)`.

## Compilar SASS

```bash
sass --watch styles/main.scss:build/index.css
```
