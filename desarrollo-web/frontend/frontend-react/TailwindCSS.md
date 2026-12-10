# Tailwind CSS

## ¿Qué es?

Tailwind CSS es un framework de CSS basado en **clases de utilidad**: cientos de clases pequeñas que aplican una sola propiedad cada una (`p-4` es un *padding*, `text-xl` un tamaño de letra, `flex` una maquetación) y que se combinan directamente en el marcado, sin escribir hojas de estilo aparte.

## ¿Por qué existe?

Con CSS tradicional, cada componente acaba con su fichero de estilos lleno de nombres inventados (`tarjeta-contenedor`, `boton-azul-grande`) que se pisan entre sí, crecen sin control y nadie se atreve a borrar por si algo los usa. Para saber cómo se ve un elemento hay que saltar entre el marcado y uno o varios ficheros CSS.

Tailwind invierte el enfoque: el estilo se escribe donde está el elemento, con un vocabulario cerrado y consistente (una escala de espacios, una paleta de colores, unos tamaños de letra). El CSS final solo contiene las clases que se usan, así que no crece con el tiempo.

> Si vienes de WPF, piensa en las clases de Tailwind como poner propiedades directamente en el control (`Margin="16" Background="White"`) en lugar de definir un `Style`, pero con valores limitados a los de un sistema de diseño. Para reutilizar, en lugar de `Style` se extrae un componente de React.

## ¿Cuándo y para qué se usa?

Como sistema de estilos de un *frontend* React: maquetación, colores, tipografía, espacios y estados interactivos se declaran con clases en los componentes `.tsx`. En el catálogo de esta colección, las tarjetas de producto, el buscador y los formularios se estilan así. Es también la base de [shadcn/ui](shadcn-ui.md).

La integración con [Vite](Vite.md) se hace con el plugin [@tailwindcss/vite](tailwindcss-vite.md), y el CSS de entrada es una línea:

```css
/* src/index.css */
@import "tailwindcss";
```

---

## Las clases son el estilo

Una tarjeta de producto con Tailwind:

```tsx
function TarjetaProducto({ producto }: { producto: Producto }) {
  return (
    <article className="flex flex-col gap-2 rounded-lg border border-gray-200 bg-white p-4 shadow-sm">
      <h3 className="text-lg font-semibold text-gray-900">{producto.nombre}</h3>
      <p className="text-2xl font-bold text-blue-600">{producto.precio.toFixed(2)} €</p>
      <button className="mt-auto rounded-md bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
        Añadir
      </button>
    </article>
  );
}
```

Cada clase corresponde a una o pocas propiedades CSS. Las más habituales, por grupos:

| Grupo | Ejemplos | Equivale a |
|---|---|---|
| Espacios | `p-4`, `px-6`, `mt-2`, `gap-4` | `padding: 1rem`, *padding* horizontal, `margin-top`, `gap` |
| Maquetación | `flex`, `grid`, `grid-cols-3`, `items-center` | Flexbox y Grid |
| Tamaño | `w-full`, `max-w-md`, `h-10` | `width`, `max-width`, `height` |
| Texto | `text-lg`, `font-semibold`, `text-gray-900` | `font-size`, `font-weight`, `color` |
| Fondo y borde | `bg-white`, `border`, `rounded-lg`, `shadow-sm` | `background`, `border`, `border-radius`, `box-shadow` |

La escala de espacios es numérica: una unidad son `0.25rem`, así que `p-4` es `1rem` (16 píxeles) y `p-8`, `2rem`. Todos los espacios del proyecto salen de la misma escala, y eso es lo que da coherencia visual.

## Estados y tamaños de pantalla: los prefijos

Un prefijo seguido de dos puntos aplica la clase solo en una condición:

```tsx
<button className="bg-blue-600 hover:bg-blue-700 focus-visible:ring-2 disabled:opacity-50">
  Guardar
</button>

<section className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
  {/* una columna en móvil, dos en tablet, cuatro en escritorio */}
</section>
```

| Prefijo | Se aplica cuando |
|---|---|
| `hover:`, `focus-visible:`, `active:`, `disabled:` | El elemento está en ese estado |
| `sm:`, `md:`, `lg:`, `xl:` | La pantalla mide al menos ese ancho (diseño *mobile first*) |
| `dark:` | Está activo el modo oscuro |
| `group-hover:` | El elemento padre con clase `group` está bajo el ratón |

*Mobile first* significa que la clase sin prefijo es la de móvil, y los prefijos añaden cambios a partir de cierto ancho.

## Personalizar el tema

Desde la versión 4, Tailwind se configura **en CSS**, con la directiva `@theme`, en lugar de un `tailwind.config.js`:

```css
@import "tailwindcss";

@theme {
  --color-marca: #1d4ed8;
  --font-sans: "Inter", system-ui, sans-serif;
}
```

Cada variable del tema genera sus clases: `--color-marca` crea `bg-marca`, `text-marca`, `border-marca`. Y como son variables CSS normales, se pueden usar también en CSS propio con `var(--color-marca)`.

Para un valor puntual fuera de la escala hay **valores arbitrarios** entre corchetes: `w-[327px]`, `bg-[#ff6600]`. Son una salida de emergencia, no la norma.

## Reutilizar estilos

Cuando la misma combinación de clases se repite, la forma de reutilizar en Tailwind no es crear una clase CSS, sino un **componente**: `<Boton>` encapsula sus clases, igual que un `UserControl`. Para componentes con variantes (primario, secundario, pequeño, grande) se usa [class-variance-authority](class-variance-authority.md), y para combinar clases condicionales sin conflictos, [clsx](clsx.md) y [tailwind-merge](tailwind-merge.md).

---

## Errores frecuentes

- **Una clase construida con plantillas no funciona** (`` `bg-${color}-600` ``): Tailwind genera el CSS buscando nombres de clase completos en el código, y ese nombre no aparece nunca entero. Escribe las clases completas en un objeto (`{ rojo: "bg-red-600", azul: "bg-blue-600" }`).
- **Dos clases de la misma propiedad y gana «la que no era»** (`p-2 p-4`): en CSS no gana la última del atributo `class`, sino la que se definió después en la hoja de estilos. Se resuelve con [tailwind-merge](tailwind-merge.md).
- **Un proyecto antiguo con `tailwind.config.js` y `@tailwind base`**: es la sintaxis de la versión 3. La guía de actualización oficial cubre el paso a la 4.

## Buenas prácticas avanzadas

- **No uses `@apply` para recrear CSS tradicional.** `@apply` copia clases de Tailwind dentro de una regla CSS propia (`.boton { @apply px-4 py-2 ... }`). Usado de forma general, devuelve los nombres inventados y los ficheros CSS que Tailwind quería evitar. La reutilización se hace con componentes.
- **Define los tokens de diseño en `@theme` en lugar de usar valores arbitrarios.** Si `bg-[#1d4ed8]` aparece en diez sitios, es un color de marca sin nombre: cambiarlo es buscar y reemplazar. Con `--color-marca` se cambia en un sitio y el editor lo autocompleta.
- **Instala la extensión de Tailwind en el editor y el plugin de Prettier.** La extensión autocompleta las clases y muestra el CSS que generan; `prettier-plugin-tailwindcss` ordena las clases siempre igual, lo que hace legibles los *diffs* y las revisiones.
- **Cuida el foco visible.** Al quitar los estilos por defecto de un botón es fácil perder el indicador de foco del teclado. `focus-visible:ring-2` en los elementos interactivos mantiene la [accesibilidad](../accesibilidad-web/README.md) sin mostrar el anillo al hacer clic con el ratón.

## Documentación oficial

- [Documentación de Tailwind CSS](https://tailwindcss.com/docs) — el buscador de la documentación es la forma más rápida de encontrar la clase para una propiedad CSS. Empieza por «Styling with utility classes» y «Theme variables».
- [Guía de actualización a la versión 4](https://tailwindcss.com/docs/upgrade-guide) — los cambios respecto a la 3 (configuración en CSS, plugin de Vite) y la herramienta que migra un proyecto automáticamente.

## Recursos didácticos

- [Tailwind Play](https://play.tailwindcss.com/) — editor en el navegador para probar clases y ver el resultado al instante, sin crear un proyecto.

---

*En resumen: Tailwind sustituye las hojas de estilo con nombres inventados por un vocabulario cerrado de clases de utilidad que se escriben en el propio componente — y cuando algo se repite, se reutiliza con un componente, no con una clase CSS.*
