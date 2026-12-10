# tailwind-merge

## ¿Qué es?

tailwind-merge es una función de utilidad (`twMerge`) que combina cadenas de clases de [Tailwind CSS](TailwindCSS.md) resolviendo los conflictos: cuando dos clases afectan a la misma propiedad CSS, conserva solo la última.

## ¿Por qué existe?

En CSS, cuando dos clases fijan la misma propiedad, no gana la que aparece última en el atributo `class`, sino la que está definida después **en la hoja de estilos**. Con Tailwind ese orden lo decide la herramienta, no quien escribe el componente:

```tsx
<div className="p-8 p-4">   {/* ¿8 o 4? Depende del orden interno de Tailwind, no de este atributo */}
```

Esto se convierte en un problema real con los componentes reutilizables: un `<Boton>` trae `px-4` y quien lo usa quiere `px-8` para un caso concreto. Si se concatenan las dos clases, el resultado depende del azar del orden interno.

> Si vienes de C#: es como fusionar dos diccionarios de configuración donde las claves repetidas del segundo deben sustituir a las del primero. `twMerge` sabe qué clases son «la misma clave» (la misma propiedad CSS) aunque tengan nombres distintos.

## ¿Cuándo y para qué se usa?

En componentes reutilizables que aceptan clases desde fuera (`className`) para sobrescribir las suyas: botones, tarjetas, campos de formulario. Casi siempre a través de la función `cn`, que combina [clsx](clsx.md) con `twMerge` y es la convención de [shadcn/ui](shadcn-ui.md).

---

## Uso básico

```ts
import { twMerge } from "tailwind-merge";

twMerge("px-4 py-2 bg-blue-600", "px-8");   // "py-2 bg-blue-600 px-8"
twMerge("text-sm text-lg");                  // "text-lg"
twMerge("p-4", "px-8");                      // "p-4 px-8": px-8 sobrescribe solo el horizontal
twMerge("hover:bg-blue-600", "bg-red-600");  // se conservan las dos: son estados distintos
```

Qué hace en cada caso: detecta el grupo de cada clase (*padding* horizontal, tamaño de letra, color de fondo), y si dos clases son del mismo grupo y del mismo prefijo, se queda con la última. Las que no chocan se conservan.

## La función `cn`

En la práctica, `twMerge` casi nunca se usa sola: se combina con `clsx`, que resuelve las clases condicionales, en un *helper* que suele vivir en `src/lib/utils.ts`:

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...entradas: ClassValue[]) {
  return twMerge(clsx(entradas));
}
```

Y en un componente que permite sobrescribir sus clases:

```tsx
function TarjetaProducto({ producto, destacado, className }: TarjetaProductoProps) {
  return (
    <article className={cn("rounded-lg border bg-white p-4", destacado && "border-blue-600", className)}>
      {producto.nombre}
    </article>
  );
}

<TarjetaProducto producto={teclado} className="p-6" />   // el p-6 sustituye al p-4
```

`clsx` decide qué clases entran según las condiciones; `twMerge` decide cuál gana cuando chocan. El orden de los argumentos importa: lo que se pasa desde fuera (`className`) va al final para que tenga la última palabra.

---

## Errores frecuentes

- **Una clase propia del tema no se fusiona** (`text-marca` y `text-lg` se tratan como el mismo grupo, o al revés): tailwind-merge conoce las clases estándar de Tailwind, pero no las que nacen de un tema personalizado con nombres ambiguos. Se le enseñan con `extendTailwindMerge`.
- **Versión incompatible con Tailwind**: cada versión mayor de tailwind-merge corresponde a una de Tailwind (la 3.x, a Tailwind 4). Con la combinación equivocada, algunas clases nuevas no se reconocen.

## Buenas prácticas avanzadas

- **Pon `className` siempre el último en `cn`.** Es lo que hace que un componente sea sobrescribible de forma predecible: las clases del llamador ganan a las del componente. Si se pone antes, el componente gana siempre y la prop `className` engaña.
- **No uses `twMerge` donde no hay conflicto posible.** Analiza cadenas en cada pintado y tiene un coste. En componentes que no reciben clases desde fuera, `clsx` basta. En listas muy largas, merece la pena medir.
- **Configura los tokens propios del tema.** Si el proyecto define tamaños de letra o colores con nombres propios en `@theme`, añádelos con `extendTailwindMerge`; si no, `cn("text-titulo", "text-lg")` puede conservar las dos y el resultado vuelve a depender del orden de la hoja de estilos.

## Documentación oficial

- [Repositorio de tailwind-merge](https://github.com/dcastil/tailwind-merge) — la documentación vive en la carpeta `docs/`: qué conflictos resuelve, la tabla de versiones compatibles con Tailwind y cómo configurarlo con `extendTailwindMerge`.

---

*En resumen: `twMerge` decide qué clase de Tailwind prevalece cuando dos se pelean por la misma propiedad, y junto con `clsx` en la función `cn` es lo que hace que un componente acepte clases desde fuera sin resultados impredecibles.*
