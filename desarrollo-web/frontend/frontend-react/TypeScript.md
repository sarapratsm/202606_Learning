# TypeScript

## ¿Qué es?

TypeScript es JavaScript con tipado estático. Añade un sistema de tipos encima de JavaScript que solo existe mientras desarrollas: el compilador comprueba los tipos y genera JavaScript normal, y el navegador nunca ve TypeScript.

## ¿Por qué existe?

JavaScript es dinámico: una variable puede ser un número ahora y una cadena un segundo después, y un error como pasar un `string` donde se espera un `number` solo aparece al ejecutar (o, peor, en silencio). Eso funciona en un script pequeño y escala muy mal en una aplicación con cientos de componentes.

Si vienes de C#, ya sabes cómo se siente trabajar con tipos: el compilador avisa antes de que el error llegue a producción, el editor autocompleta con precisión y refactorizar no es una apuesta. TypeScript trae esa experiencia al ecosistema JavaScript.

> Si vienes de C#, la mayoría de conceptos te sonarán: interfaces, genéricos, *nullable*, `enum`. La diferencia de fondo es que el sistema de tipos de TypeScript es **estructural**: dos tipos con la misma forma son compatibles aunque se llamen distinto, sin necesidad de heredar ni implementar nada.

## ¿Cuándo y para qué se usa?

En la base de cualquier *frontend* React de cierto tamaño: cada componente, *hook*, llamada a la API y modelo de datos se escribe en `.ts` o `.tsx` (`.tsx` es TypeScript con JSX, la sintaxis de [React](React.md)). En el catálogo de productos de esta colección, los tipos describen lo que devuelve la API y lo que recibe cada componente.

---

## Tipos básicos e inferencia

Las anotaciones van después del nombre, con dos puntos. En la mayoría de casos no hace falta escribirlas: TypeScript **infiere** el tipo del valor, como `var` en C#.

```ts
const nombre: string = "Teclado mecánico";   // anotación explícita
const precio = 79.9;                          // inferido: number
const enOferta = false;                       // inferido: boolean
const etiquetas = ["periféricos", "oferta"];  // inferido: string[]
```

Solo hay un tipo numérico, `number` (no hay `int`, `decimal` ni `double`). Para dinero en serio, el backend debería enviar céntimos enteros o cadenas, y formatear en el cliente.

## Interfaces y tipos: la forma de los datos

Una `interface` (o un `type`) describe la forma de un objeto. Es el equivalente a los DTO de C#, y conviene que coincida con lo que devuelve la API:

```ts
interface Producto {
  id: number;
  nombre: string;
  precio: number;
  descripcion?: string;      // opcional, como string? en C#
  readonly referencia: string;
}
```

Gracias al tipado estructural, cualquier objeto con esas propiedades es un `Producto`, sin `new` ni clase:

```ts
const teclado: Producto = { id: 1, nombre: "Teclado mecánico", precio: 79.9, referencia: "PRD-0001" };
teclado.referencia = "X";   // error: no se puede asignar a 'referencia' porque es de solo lectura
```

`interface` y `type` son casi intercambiables para objetos. Convención práctica: `interface` para formas de objetos, `type` para todo lo demás (uniones, alias).

## Uniones y estrechamiento

Una **unión** dice que un valor puede ser de varios tipos. Con cadenas literales sustituye a muchos `enum`:

```ts
type EstadoPedido = "pendiente" | "enviado" | "entregado";

function etiqueta(estado: EstadoPedido): string {
  switch (estado) {
    case "pendiente": return "Pendiente de envío";
    case "enviado":   return "En camino";
    case "entregado": return "Entregado";
  }
}
```

Si mañana se añade `"cancelado"` a la unión, el compilador marca la función porque ya no devuelve un valor en todos los casos. Y dentro de un `if`, TypeScript **estrecha** el tipo según la comprobación, igual que el *pattern matching* de C#:

```ts
function precioConIva(producto: Producto | null): number {
  if (producto === null) return 0;
  return producto.precio * 1.21;    // aquí TypeScript ya sabe que no es null
}
```

## Funciones y genéricos

Los parámetros y el retorno se anotan igual. Los genéricos funcionan como en C#:

```ts
async function obtener<T>(url: string): Promise<T> {
  const respuesta = await fetch(url);
  if (!respuesta.ok) throw new Error(`Error ${respuesta.status}`);
  return respuesta.json() as Promise<T>;
}

const productos = await obtener<Producto[]>("/api/productos");
productos[0].nombre;   // autocompletado y comprobación de tipos
```

Ojo con ese `as`: es una **aserción**, una promesa al compilador de que la API devuelve `Producto[]`. TypeScript no lo comprueba al ejecutar. Si la API cambia, el error aparece más tarde y lejos de aquí (ver «Buenas prácticas avanzadas»).

## El compilador y `tsconfig.json`

`tsconfig.json` configura el compilador. En un proyecto creado con [Vite](Vite.md), lo importante ya viene puesto:

| Opción | Qué hace | Recomendación |
|---|---|---|
| `strict` | Activa todas las comprobaciones estrictas, incluida la de `null` | Siempre `true` |
| `noUncheckedIndexedAccess` | `productos[5]` pasa a ser `Producto \| undefined` | Muy recomendable |
| `noEmit` | `tsc` solo comprueba tipos; Vite genera el JavaScript | `true` en proyectos con Vite |

En un proyecto con Vite, Vite **no comprueba tipos** al compilar (solo los elimina, para ir rápido). La comprobación la hace `tsc --noEmit`, que suele estar en el script `build` y en la integración continua:

```bash
pnpm tsc --noEmit
# src/components/TarjetaProducto.tsx:12:7 - error TS2322: Type 'string' is not assignable to type 'number'.
```

---

## Errores frecuentes

- **`Object is possibly 'undefined'`**: con `strict`, TypeScript obliga a comprobar los valores que pueden faltar. Es el equivalente a los avisos de *nullable* de C#, y casi siempre señala un error real.
- **El proyecto arranca con errores de tipos**: Vite no los comprueba en desarrollo. El editor y `tsc --noEmit` sí.
- **`any` por todas partes**: desactiva la comprobación en silencio. El linter ([typescript-eslint](typescript-eslint.md)) puede prohibirlo.

## Buenas prácticas avanzadas

- **Valida en la frontera lo que llega de fuera.** Los tipos desaparecen al ejecutar: si la API devuelve `precio` como cadena, el `as Producto[]` no lo detecta y el error aparece en otra parte. En el punto donde entran datos externos, valida con una librería de esquemas (como Zod) que comprueba la forma al ejecutar y además genera el tipo TypeScript.
- **Genera los tipos desde el contrato de la API en lugar de escribirlos a mano.** Si el backend publica OpenAPI, herramientas como `openapi-typescript` generan las interfaces. Escribirlas a mano es copiar el contrato y esperar que nadie lo cambie.
- **Prefiere uniones de literales a `enum`.** Los `enum` de TypeScript generan código al ejecutar y tienen comportamientos poco intuitivos; una unión como `"pendiente" | "enviado"` da la misma seguridad, autocompleta igual y desaparece al compilar.
- **Usa `unknown` en lugar de `any` cuando no sabes el tipo.** `any` desactiva la comprobación; `unknown` obliga a comprobar el valor antes de usarlo. Es la diferencia entre tapar un agujero y señalarlo.

## Documentación oficial

- [Manual de TypeScript](https://www.typescriptlang.org/docs/handbook/intro.html) — la referencia oficial. Hay una sección pensada para quien llega desde C# o Java ([TypeScript para programadores de lenguajes OOP](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html)).
- [Referencia de `tsconfig`](https://www.typescriptlang.org/tsconfig) — cada opción del compilador explicada con ejemplos.

## Recursos didácticos

- [TypeScript Playground](https://www.typescriptlang.org/play) — editor en el navegador que muestra los errores de tipos y el JavaScript generado al instante. Ideal para probar una duda sin crear un proyecto.

---

*En resumen: TypeScript trae el rigor de los tipos de C# al ecosistema JavaScript, con un sistema estructural que comprueba la forma de los datos mientras desarrollas — y que desaparece al ejecutar, por eso lo que llega de fuera hay que validarlo igualmente.*
