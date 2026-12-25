# Curso de Sass – Platzi

> 🚧 **Proyecto en actualización.** Este repositorio crece conforme avanzo en el curso.

Práctica del curso de Sass de Platzi. El proyecto, **MiTienda**, es una página sencilla de tienda con un encabezado y tarjetas de producto.

## Estructura

```text
.
├── README.md
└── MiTienda/
    ├── index.html        # Página de la tienda
    ├── main.scss         # Estilos fuente: aquí se hacen los cambios
    └── css/
        ├── main.css      # CSS compilado: no editar a mano
        └── main.css.map  # Relaciona el CSS con el archivo .scss
```

## Cómo usarlo

Para ver la página, abre `MiTienda/index.html` en el navegador.

Para modificar los estilos necesitas [Node.js](https://nodejs.org/). Desde la raíz del repositorio, compila Sass con:

```bash
npx sass MiTienda/main.scss MiTienda/css/main.css
```

Para recompilar automáticamente al guardar cambios:

```bash
npx sass --watch MiTienda/main.scss MiTienda/css/main.css
```

## Conceptos practicados

- **Variables:** colores y espaciado reutilizables (`$color`, `$spacing`).
- **Anidamiento:** estilos de `h2` y `button` dentro de `.card`.
- **Selector padre (`&`):** estado `:hover` del botón.
