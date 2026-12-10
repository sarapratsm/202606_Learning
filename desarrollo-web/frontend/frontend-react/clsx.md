# clsx

## ¿Qué es?

clsx es una función de utilidad muy pequeña que construye una cadena de clases CSS a partir de condiciones. Recibe cualquier combinación de cadenas, objetos y *arrays*, descarta los valores falsos y devuelve las clases resultantes separadas por espacios.

## ¿Por qué existe?

En React, las clases se asignan como una cadena en `className`. Cuando dependen del estado del componente, construir esa cadena a mano acaba así:

```tsx
className={"tarjeta" + (seleccionada ? " tarjeta-seleccionada" : "") + (agotado ? " opacity-50" : "")}
```

Funciona, pero es ilegible, fácil de romper (un espacio de menos y dos clases se pegan) y deja cadenas vacías o `undefined` por el camino. clsx sustituye la concatenación por una declaración de qué clases van con qué condición.

> Si vienes de C#: es como `string.Join(" ", clases.Where(c => c.Condicion).Select(c => c.Nombre))` empaquetado en una función de una línea.

## ¿Cuándo y para qué se usa?

En cualquier componente con más de un aspecto según su estado: una tarjeta de producto resaltada si está seleccionada y atenuada si está agotada, un botón con estado de carga, un elemento de menú activo. En proyectos con [Tailwind CSS](TailwindCSS.md) se usa casi siempre dentro de la función `cn`, junto con [tailwind-merge](tailwind-merge.md).

---

## Uso

```tsx
import clsx from "clsx";

function TarjetaProducto({ producto, seleccionada }: { producto: Producto; seleccionada: boolean }) {
  const agotado = producto.stock === 0;
  return (
    <article
      className={clsx(
        "rounded-lg border p-4",               // siempre
        seleccionada && "border-blue-600",     // solo si seleccionada
        { "opacity-50": agotado, "cursor-not-allowed": agotado }   // forma de objeto
      )}
    >
      {producto.nombre}
    </article>
  );
}
```

Qué devuelve para un producto seleccionado y con stock: `"rounded-lg border p-4 border-blue-600"`. Las formas que acepta se pueden mezclar:

| Forma | Ejemplo | Incluye la clase si... |
|---|---|---|
| Cadena | `"p-4"` | Siempre |
| Condición `&&` | `seleccionada && "border-blue-600"` | La condición es verdadera |
| Objeto | `{ "opacity-50": agotado }` | El valor de la clave es verdadero |
| *Array* | `["p-4", activa && "font-bold"]` | Según sus elementos, recursivamente |

Los valores `false`, `null`, `undefined`, `0` y la cadena vacía se ignoran, así que no hace falta filtrarlos.

## clsx y tailwind-merge: dos papeles distintos

clsx no sabe nada de Tailwind: si recibe `"p-4"` y `"p-8"`, devuelve las dos. Resolver ese conflicto es trabajo de `twMerge`. Por eso, en proyectos con Tailwind, las dos se combinan en la función `cn`:

```ts
export function cn(...entradas: ClassValue[]) {
  return twMerge(clsx(entradas));
}
```

clsx decide qué clases entran; tailwind-merge, cuál gana cuando chocan.

---

## Buenas prácticas avanzadas

- **Usa la forma de objeto cuando una condición activa varias clases.** `{ "opacity-50 cursor-not-allowed": agotado }` agrupa todo lo que significa «agotado» en una línea, y al leerla se entiende el estado, no solo la clase.
- **No construyas nombres de clase con plantillas dentro de clsx.** `` clsx(`bg-${color}-600`) `` produce una cadena correcta, pero Tailwind no la ve entera en el código y no genera su CSS. Las clases tienen que aparecer completas, por ejemplo en un objeto que mapee cada color a su clase.
- **Elige entre `clsx` y `clsx/lite`.** La variante `lite` solo acepta cadenas y es aún más pequeña; encaja en código donde todas las condiciones se expresan con `&&`. La diferencia de tamaño es mínima, así que lo importante es ser consistente en el proyecto.

## Documentación oficial

- [Repositorio de clsx](https://github.com/lukeed/clsx) — el README completo cabe en una pantalla: las formas de entrada admitidas y la variante `lite`.

---

*En resumen: clsx convierte la concatenación de clases condicionales en una declaración legible que descarta lo falso por sí sola; en proyectos con Tailwind, va siempre de la mano de tailwind-merge dentro de `cn`.*
