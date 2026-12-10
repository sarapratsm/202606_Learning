# React

## ¿Qué es?

React es una librería de JavaScript para construir interfaces de usuario a base de **componentes**: funciones que reciben datos y devuelven la descripción de lo que debe verse. Se ocupa solo de la capa de presentación; el enrutado, las llamadas a la API o los estilos los ponen otras librerías.

## ¿Por qué existe?

Antes de React, mantener la pantalla al día cuando cambiaban los datos significaba manipular el DOM a mano: buscar el elemento, cambiar su texto, añadir una fila, quitar otra ([JavaScript y el navegador](../../backend-dotnet/de-wpf-a-web/JavaScript-y-el-Navegador.md)). Con una interfaz grande, ese código se vuelve frágil: basta olvidar un caso para que lo que se ve no coincida con los datos.

React le da la vuelta: se describe **qué** debe verse para unos datos dados, y React calcula **cómo** cambiar el DOM para llegar ahí. Cuando los datos cambian, la función del componente se vuelve a ejecutar y React aplica solo las diferencias.

> Si vienes de WPF, la idea es la del *data binding*: la interfaz es función de los datos y no se toca a mano. La diferencia es que en React no hay `INotifyPropertyChanged`: el componente se vuelve a ejecutar entero cuando su estado cambia, y React compara el resultado con el anterior.

## ¿Cuándo y para qué se usa?

En cualquier aplicación web donde un *backend* expone una API y la interfaz necesita consumirla de forma interactiva: un panel de ventas, una app de tareas, el catálogo de productos de esta colección, que pide los productos a `/api/productos` y permite filtrarlos y añadir nuevos sin recargar la página.

El proyecto se crea con [Vite](Vite.md), que compila el código y lo sirve en desarrollo:

```bash
pnpm create vite catalogo-web --template react-ts
cd catalogo-web && pnpm install && pnpm dev
```

---

## Componentes y JSX

Un componente es una función que devuelve **JSX**: una sintaxis parecida a HTML dentro de TypeScript (ficheros `.tsx`).

```tsx
interface Producto {
  id: number;
  nombre: string;
  precio: number;
}

function TarjetaProducto({ producto }: { producto: Producto }) {
  return (
    <article className="tarjeta-producto">
      <h3>{producto.nombre}</h3>
      <p>{producto.precio.toFixed(2)} €</p>
    </article>
  );
}
```

Lo que más despista de JSX al principio:

| HTML | JSX | Por qué |
|---|---|---|
| `class="..."` | `className="..."` | `class` es palabra reservada en JavaScript |
| `onclick="..."` | `onClick={funcion}` | Eventos en *camelCase*, con una función, no una cadena |
| `<input>` | `<input />` | Toda etiqueta se cierra |
| Texto fijo | `{expresion}` | Las llaves insertan cualquier expresión TypeScript |

Los nombres de componentes empiezan por mayúscula (`TarjetaProducto`); los de etiquetas HTML, en minúscula.

## Props: los parámetros del componente

Las **props** son los datos que el componente padre pasa al hijo, como los parámetros de un método o las *dependency properties* de un `UserControl`. Son de solo lectura: el hijo no las modifica.

```tsx
function ListaProductos({ productos }: { productos: Producto[] }) {
  return (
    <section>
      {productos.map((p) => (
        <TarjetaProducto key={p.id} producto={p} />
      ))}
    </section>
  );
}
```

Qué hace: pinta una tarjeta por producto. Para listas no hay `foreach` en JSX: se usa `.map()`, y cada elemento lleva una `key` única y estable (el `id`), que React usa para saber qué elemento es cuál cuando la lista cambia.

## Estado: datos que cambian

Cuando un dato cambia por la interacción y debe reflejarse en pantalla, se guarda en **estado** con el *hook* `useState`. Un buscador que filtra la lista mientras se escribe:

```tsx
import { useState } from "react";

function Catalogo({ productos }: { productos: Producto[] }) {
  const [texto, setTexto] = useState("");

  const visibles = productos.filter((p) =>
    p.nombre.toLowerCase().includes(texto.toLowerCase())
  );

  return (
    <>
      <input value={texto} onChange={(e) => setTexto(e.target.value)} placeholder="Buscar..." />
      <p>{visibles.length} productos</p>
      <ListaProductos productos={visibles} />
    </>
  );
}
```

Qué pasa en cada pulsación: `setTexto` guarda el nuevo valor, React vuelve a ejecutar `Catalogo`, `visibles` se recalcula con el texto nuevo y React actualiza en el DOM solo el contador y las tarjetas que cambian.

Tres reglas que explican casi todos los problemas de estado:

- **El estado no se modifica, se sustituye.** `productos.push(nuevo)` no provoca un nuevo pintado; `setProductos([...productos, nuevo])` sí, porque React compara referencias.
- **Lo que se puede calcular, no se guarda en estado.** `visibles` es un cálculo a partir de `productos` y `texto`; guardarlo en otro `useState` obligaría a sincronizarlo a mano.
- **El estado vive en el componente más cercano que lo necesita.** Si dos hermanos necesitan el mismo dato, se sube al padre y se baja por props. Si lo necesitan muchos componentes lejanos, se usa un almacén global como [Zustand](Zustand.md).

## Efectos: sincronizar con el exterior

`useEffect` ejecuta código **después** de pintar, para sincronizar el componente con algo de fuera de React: una suscripción, un temporizador, una API del navegador.

```tsx
import { useEffect } from "react";

function TituloPagina({ cantidad }: { cantidad: number }) {
  useEffect(() => {
    document.title = `Catálogo (${cantidad})`;
  }, [cantidad]);    // se vuelve a ejecutar solo cuando cambia "cantidad"
  return null;
}
```

El segundo argumento es la lista de dependencias: el efecto se repite cuando cambia alguna. Si devuelve una función, React la llama antes de repetirlo y al desmontar el componente (para cancelar suscripciones o temporizadores).

Para **pedir datos a la API**, en lugar de `useEffect` con `fetch` a mano se usa una librería como [TanStack Query](TanStackQuery.md), que resuelve la caché, la carga, los errores y las peticiones duplicadas que un `useEffect` deja sin resolver.

## Hooks propios

Un *hook* propio es una función que empieza por `use` y agrupa lógica con estado para reutilizarla, como un servicio pequeño:

```tsx
function useFiltro(productos: Producto[]) {
  const [texto, setTexto] = useState("");
  const visibles = productos.filter((p) => p.nombre.toLowerCase().includes(texto.toLowerCase()));
  return { texto, setTexto, visibles };
}
```

Los *hooks* tienen dos reglas: se llaman solo en el nivel superior de un componente o de otro *hook* (nunca dentro de un `if` o un bucle) y solo desde componentes o *hooks*. [eslint-plugin-react-hooks](eslint-plugin-react-hooks.md) las comprueba.

---

## Errores frecuentes

- **`Each child in a list should have a unique "key" prop`**: falta la `key` en el `.map()`, o se usa el índice en una lista que se reordena.
- **El estado no se actualiza en pantalla**: se modificó el objeto o el *array* en lugar de sustituirlo.
- **`Too many re-renders`**: se llama a un `set...` directamente durante el pintado (`onClick={setAbierto(true)}` en lugar de `onClick={() => setAbierto(true)}`).
- **Un efecto que se ejecuta en bucle**: depende de un objeto o una función que se crea de nuevo en cada pintado.

## Buenas prácticas avanzadas

- **Probablemente no necesitas ese `useEffect`.** El uso más extendido y equivocado de `useEffect` es sincronizar un estado con otro (`useEffect(() => setTotal(...), [lineas])`). Provoca dos pintados y estados intermedios incoherentes. Si un valor se calcula a partir de props o estado, se calcula durante el pintado; los efectos son para sistemas externos.
- **No uses el índice como `key` en listas que cambian.** Con `key={indice}`, al borrar el primer elemento React cree que se ha borrado el último y reutiliza los componentes en la posición equivocada: un campo de texto conserva lo escrito en otra fila. La `key` debe identificar el dato, no la posición.
- **Mide antes de memorizar.** `useMemo`, `useCallback` y `memo` evitan cálculos o pintados, pero cuestan memoria y complejidad. En la mayoría de componentes el pintado es barato; aplica memorización donde el perfilador de React Developer Tools muestre un problema, o deja que lo haga el React Compiler si el proyecto lo usa.
- **Separa el estado del servidor del estado de la interfaz.** Los productos que vienen de la API son una copia en caché de datos del servidor (con su invalidación y recarga); el texto del buscador o un modal abierto son estado de la interfaz. Mezclarlos en el mismo almacén es la causa habitual de datos desactualizados. Lo primero, con [TanStack Query](TanStackQuery.md); lo segundo, con `useState` o [Zustand](Zustand.md).

## Documentación oficial

- [react.dev](https://es.react.dev/learn) — la documentación oficial, en español. La sección «Aprende React» es un curso completo con ejercicios; «Pensar en React» es la mejor introducción al modelo mental.
- [react.dev: Quizás no necesites un efecto](https://es.react.dev/learn/you-might-not-need-an-effect) — la guía oficial sobre el error más común con `useEffect`.

## Recursos didácticos

- [React Developer Tools](https://es.react.dev/learn/react-developer-tools) — extensión del navegador que muestra el árbol de componentes con sus props y su estado, y un perfilador que resalta qué se vuelve a pintar y por qué.

---

*En resumen: React convierte datos en interfaz con componentes que son funciones — props hacia abajo, estado local con `useState`, efectos solo para sincronizar con el exterior — y vuelve a ejecutarlos cuando los datos cambian para actualizar solo lo necesario.*
