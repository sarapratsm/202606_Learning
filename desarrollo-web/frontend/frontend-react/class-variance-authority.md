# class-variance-authority

## ¿Qué es?

class-variance-authority (CVA) es una pequeña librería de TypeScript para definir las **variantes** de un componente (primario o secundario, pequeño o grande) como una tabla de clases CSS con tipos. A partir de esa tabla genera una función que devuelve las clases correctas para cada combinación.

## ¿Por qué existe?

Los componentes visuales reutilizables casi siempre tienen variantes: un botón puede ser `primario`, `secundario` o `peligro`, y `sm`, `md` o `lg`. Sin una herramienta, las clases se construyen con condicionales que crecen con cada variante nueva:

```tsx
// Sin CVA: frágil, sin tipos y difícil de leer
const clases = `rounded px-4 ${variante === "primario" ? "bg-blue-600 text-white" : ""} ${
  variante === "peligro" ? "bg-red-600 text-white" : ""} ${tamano === "sm" ? "text-sm" : "text-base"}`;
```

CVA lo convierte en una declaración: una tabla de qué clases corresponden a cada valor de cada variante, con TypeScript comprobando que solo se usan valores válidos.

> Si vienes de C#: es como sustituir una cadena de `if`/`else` por un `switch` sobre un `enum`, con el compilador avisando si se pasa un valor que no existe.

## ¿Cuándo y para qué se usa?

En la capa de componentes reutilizables de un proyecto con [Tailwind CSS](TailwindCSS.md): botones, etiquetas, alertas, tarjetas. Es la forma en que [shadcn/ui](shadcn-ui.md) define sus componentes, así que aparece en `src/components/ui/` de muchos proyectos.

---

## Definir variantes

`cva` recibe las clases base (siempre presentes) y un objeto con las variantes:

```tsx
import { cva } from "class-variance-authority";

const boton = cva("inline-flex items-center rounded-md font-medium transition-colors", {
  variants: {
    variante: {
      primario: "bg-blue-600 text-white hover:bg-blue-700",
      secundario: "bg-gray-100 text-gray-900 hover:bg-gray-200",
      peligro: "bg-red-600 text-white hover:bg-red-700",
    },
    tamano: {
      sm: "h-8 px-3 text-sm",
      md: "h-10 px-4",
      lg: "h-12 px-6 text-lg",
    },
  },
  defaultVariants: { variante: "primario", tamano: "md" },
});
```

El resultado es una función. Se le pasan los valores y devuelve la cadena de clases:

```tsx
boton({ variante: "peligro", tamano: "sm" });
// "inline-flex items-center rounded-md font-medium transition-colors bg-red-600 text-white hover:bg-red-700 h-8 px-3 text-sm"

boton();
// las clases base más las de "primario" y "md", por los valores por defecto
```

## Tipos para las props del componente

`VariantProps` extrae de la definición el tipo de las variantes, para usarlo en las props del componente sin repetirlo:

```tsx
import { type VariantProps } from "class-variance-authority";

type BotonProps = React.ButtonHTMLAttributes<HTMLButtonElement> & VariantProps<typeof boton>;

export function Boton({ variante, tamano, className, ...resto }: BotonProps) {
  return <button className={cn(boton({ variante, tamano }), className)} {...resto} />;
}
```

Al usarlo, el editor autocompleta `variante="..."` con los tres valores válidos, y `variante="exito"` es un error de compilación. `cn` es la combinación de [clsx](clsx.md) y [tailwind-merge](tailwind-merge.md) que permite que quien usa el botón añada sus propias clases en `className` y que estas ganen sobre las de la variante.

```tsx
<Boton variante="peligro" tamano="sm" onClick={borrarProducto}>Borrar</Boton>
```

## Variantes compuestas

Para clases que solo se aplican con una **combinación** concreta de variantes:

```tsx
compoundVariants: [
  { variante: "primario", tamano: "lg", class: "uppercase tracking-wide" },
],
```

---

## Buenas prácticas avanzadas

- **Escribe las clases completas, nunca construidas.** CVA solo combina cadenas: si una variante es `` `bg-${color}-600` ``, Tailwind no encuentra la clase en el código y no la genera. Cada valor de la tabla debe contener las clases literales.
- **Pocas variantes con nombres de intención, no de aspecto.** `variante: "peligro"` sobrevive a un cambio de diseño; `variante: "rojo"` no, porque el día que la acción destructiva pase a ser naranja el nombre miente. Y si un componente acumula cinco ejes de variantes, probablemente son dos componentes.
- **Exporta la función de variantes además del componente.** Exportar `boton` permite aplicar el mismo aspecto a otro elemento (un enlace `<a>` que debe parecer un botón) sin duplicar clases. Es lo que hace shadcn/ui con `buttonVariants`.

## Documentación oficial

- [Documentación de CVA](https://cva.style/docs) — la API completa (`cva`, `VariantProps`, `compoundVariants`) y ejemplos con Tailwind y con otras librerías de estilos.

---

*En resumen: CVA convierte las variantes de un componente en una tabla tipada de clases, de modo que `variante="peligro"` siempre produce las mismas clases y un valor que no existe es un error de compilación, no un botón sin estilo.*
