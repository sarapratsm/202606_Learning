# Zustand

## ¿Qué es?

Zustand es una librería pequeña para gestionar **estado global** en aplicaciones React: un almacén (*store*) fuera del árbol de componentes que cualquier componente puede leer y modificar, sin pasar los datos de padre a hijo ni envolver la aplicación en proveedores.

## ¿Por qué existe?

En React los datos bajan de padres a hijos por props ([React](React.md)). Cuando dos componentes alejados en el árbol necesitan el mismo dato —la cabecera y la página de pago, ambos con el carrito—, hay que subir el estado al antepasado común y pasarlo nivel a nivel por componentes que no lo usan (*prop drilling*). React trae `Context` para evitarlo, pero cada cambio en un contexto vuelve a pintar a todos sus consumidores.

Zustand guarda el estado fuera de React y permite que cada componente se suscriba solo a la parte que le interesa: se vuelve a pintar únicamente si esa parte cambia.

> Si vienes de .NET: un *store* de Zustand es como un servicio *singleton* con estado, inyectado donde se necesita, que además avisa a la interfaz cuando cambia. Algo así como un `ViewModel` compartido por varias vistas de WPF.

## ¿Cuándo y para qué se usa?

Para **estado de la interfaz** que comparten componentes alejados: el carrito de la compra, los filtros activos del catálogo, si el menú lateral está abierto, las preferencias de visualización.

**No** se usa para los datos que vienen del servidor (la lista de productos, el detalle de un pedido): eso es caché del servidor y se gestiona con [TanStack Query](TanStackQuery.md). Esa separación es la decisión de diseño más importante del estado en React.

---

## Crear un store

Un *store* se crea con `create`, que recibe una función con el estado inicial y las acciones que lo modifican:

```ts
// src/stores/carrito.ts
import { create } from "zustand";

interface LineaCarrito { productoId: number; nombre: string; precio: number; cantidad: number }

interface CarritoState {
  lineas: LineaCarrito[];
  anadir: (producto: Producto) => void;
  quitar: (productoId: number) => void;
  vaciar: () => void;
}

export const useCarrito = create<CarritoState>()((set) => ({
  lineas: [],
  anadir: (producto) =>
    set((estado) => {
      const existente = estado.lineas.find((l) => l.productoId === producto.id);
      return {
        lineas: existente
          ? estado.lineas.map((l) => (l.productoId === producto.id ? { ...l, cantidad: l.cantidad + 1 } : l))
          : [...estado.lineas, { productoId: producto.id, nombre: producto.nombre, precio: producto.precio, cantidad: 1 }],
      };
    }),
  quitar: (productoId) => set((estado) => ({ lineas: estado.lineas.filter((l) => l.productoId !== productoId) })),
  vaciar: () => set({ lineas: [] }),
}));
```

`set` funciona como el `set...` de `useState`: recibe el estado nuevo (o una función que lo calcula a partir del anterior) y se **fusiona** con el actual. Igual que en React, el estado no se modifica, se sustituye (los `map` y el operador `...` crean objetos nuevos).

## Leer con selectores

El *store* es un *hook*. Se le pasa un **selector**, una función que extrae la parte del estado que el componente necesita:

```tsx
function IconoCarrito() {
  const unidades = useCarrito((s) => s.lineas.reduce((total, l) => total + l.cantidad, 0));
  return <span className="badge">{unidades}</span>;
}

function BotonAnadir({ producto }: { producto: Producto }) {
  const anadir = useCarrito((s) => s.anadir);
  return <Button onClick={() => anadir(producto)}>Añadir al carrito</Button>;
}
```

Qué pasa al pulsar «Añadir»: la acción actualiza `lineas`, Zustand vuelve a ejecutar los selectores de los componentes suscritos y solo repinta aquellos cuyo resultado ha cambiado. `IconoCarrito` se actualiza porque cambió el número de unidades; `BotonAnadir` no, porque la función `anadir` es la misma.

No hace falta ningún proveedor que envuelva la aplicación: el *store* existe en cuanto se importa.

## Persistir en el navegador

El *middleware* `persist` guarda el estado en `localStorage` y lo recupera al recargar, útil para el carrito:

```ts
import { persist } from "zustand/middleware";

export const useCarrito = create<CarritoState>()(
  persist(
    (set) => ({ /* ...el mismo estado y acciones... */ }),
    { name: "carrito", version: 1 }
  )
);
```

`version` permite migrar los datos guardados cuando cambia la forma del estado, para no cargar un carrito con un formato antiguo.

---

## Errores frecuentes

- **Un componente se repinta con cualquier cambio del *store***: se usa sin selector (`const estado = useCarrito()`), lo que suscribe a todo.
- **Bucle infinito de pintado con un selector que devuelve un objeto nuevo** (`useCarrito((s) => ({ lineas: s.lineas, total: ... }))`): cada ejecución devuelve un objeto distinto, que Zustand interpreta como un cambio. Selecciona valores sueltos o usa `useShallow`.
- **El estado persistido no coincide con el tipo actual**: cambió la forma del estado y no se subió `version` ni se escribió la migración.

## Buenas prácticas avanzadas

- **No guardes en Zustand lo que viene del servidor.** Copiar la lista de productos de la API a un *store* obliga a reimplementar a mano la caché, la invalidación y la recarga, y es la causa habitual de pantallas con datos viejos. Los datos del servidor, con TanStack Query; Zustand, para el estado que solo existe en el cliente.
- **Selecciona lo mínimo, y deriva dentro del selector.** Un selector que devuelve exactamente el número que pinta el componente (como el total de unidades) es la forma de que solo se repinte cuando ese número cambia. Para varios valores a la vez, `useShallow` compara el resultado propiedad a propiedad.
- **Pon la lógica en las acciones del *store*, no en los componentes.** `anadir(producto)` encapsula la regla de sumar cantidad si el producto ya estaba; si esa lógica vive en el componente, se duplica en cada botón que añade al carrito. Las acciones también se prueban sin pintar nada (`useCarrito.getState().anadir(...)`).
- **Varios *stores* pequeños mejor que uno gigante.** Un *store* por dominio (carrito, filtros, interfaz) se entiende, se persiste y se prueba por separado. Un único *store* global acaba siendo el «objeto Dios» del *frontend*.

## Documentación oficial

- [Documentación de Zustand](https://zustand.docs.pmnd.rs/) — la guía de inicio, el uso con TypeScript (el doble paréntesis de `create<T>()(...)`) y los *middlewares* `persist`, `devtools` e `immer`.

## Recursos didácticos

- [TkDodo: Working with Zustand](https://tkdodo.eu/blog/working-with-zustand) — artículo de uno de los mantenedores de TanStack Query con los patrones recomendados: selectores atómicos, acciones separadas del estado y *stores* pequeños.

---

*En resumen: Zustand es un almacén global mínimo al que cada componente se suscribe con un selector para repintarse solo cuando cambia lo que usa — ideal para el estado de la interfaz que comparten partes lejanas, y equivocado para los datos del servidor.*
