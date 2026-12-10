# TanStack Router

## ¿Qué es?

TanStack Router es una librería de **enrutado en el cliente** para React: decide qué componente se muestra según la URL del navegador, sin recargar la página. Su rasgo distintivo es el tipado completo: rutas, parámetros y cadenas de consulta (`?pagina=2`) están tipados de extremo a extremo, y un enlace a una ruta que no existe es un error de compilación.

## ¿Por qué existe?

En una aplicación de una sola página (SPA), el navegador carga el HTML una vez y después todo ocurre en JavaScript. Para que la URL siga teniendo sentido —que se pueda compartir un enlace al producto 42, usar el botón de atrás o recargar sin perder la pantalla— alguien tiene que leer la URL, decidir qué pintar y actualizarla al navegar.

Las librerías de enrutado anteriores lo resolvían, pero sin tipos: un parámetro de ruta era siempre una cadena sin comprobar y un enlace mal escrito fallaba al ejecutar. TanStack Router trae a la navegación la seguridad de tipos que ya existe en el resto de un proyecto con [TypeScript](TypeScript.md), y añade carga de datos y validación de la URL.

> Si vienes de ASP.NET Core: es el enrutado de Razor Pages (una ruta por fichero, parámetros en el nombre) pero en el navegador, y con parámetros tipados como un `[FromRoute] int id`.

## ¿Cuándo y para qué se usa?

En cualquier SPA de React con varias pantallas: la lista del catálogo, el detalle de un producto, el formulario de alta, un listado con filtros que deben quedar en la URL. Si la aplicación usa un framework completo como Next.js, el enrutado viene con él y esta librería no hace falta.

---

## Puesta en marcha: rutas basadas en ficheros

```bash
pnpm add @tanstack/react-router
pnpm add -D @tanstack/router-plugin
```

El plugin de [Vite](Vite.md) observa la carpeta `src/routes/` y genera automáticamente el árbol de rutas tipado (`src/routeTree.gen.ts`) cada vez que se añade o renombra un fichero:

```ts
// vite.config.ts
import { tanstackRouter } from "@tanstack/router-plugin/vite";

export default defineConfig({
  plugins: [tanstackRouter({ target: "react", autoCodeSplitting: true }), react()],
});
```

El nombre de cada fichero determina su URL:

```text
src/routes/
  __root.tsx                 →  la plantilla común (cabecera, menú) de todas las páginas
  index.tsx                  →  /
  productos/
    index.tsx                →  /productos
    $productoId.tsx          →  /productos/42      ($ = parámetro)
    nuevo.tsx                →  /productos/nuevo
```

Y el *router* se crea a partir del árbol generado:

```tsx
// main.tsx
import { createRouter, RouterProvider } from "@tanstack/react-router";
import { routeTree } from "./routeTree.gen";

const router = createRouter({ routeTree });
declare module "@tanstack/react-router" {
  interface Register { router: typeof router }   // activa los tipos en toda la aplicación
}

createRoot(document.getElementById("root")!).render(<RouterProvider router={router} />);
```

## Una ruta con parámetro

```tsx
// src/routes/productos/$productoId.tsx
import { createFileRoute } from "@tanstack/react-router";

export const Route = createFileRoute("/productos/$productoId")({
  component: DetalleProducto,
});

function DetalleProducto() {
  const { productoId } = Route.useParams();   // tipado: string
  return <h1>Producto {productoId}</h1>;
}
```

La ruta raíz `__root.tsx` contiene la plantilla común y un `<Outlet />` donde se pinta la página actual, como el `@RenderBody()` de un *layout* de Razor.

## Navegar con enlaces tipados

```tsx
import { Link } from "@tanstack/react-router";

<Link to="/productos/$productoId" params={{ productoId: String(producto.id) }}>
  {producto.nombre}
</Link>
```

Si la ruta no existe o falta un parámetro, TypeScript marca el error al escribir. Para navegar desde código (tras guardar un formulario, por ejemplo) está `useNavigate()`, con los mismos tipos.

## Cadena de consulta validada

Los filtros y la paginación de un listado deben vivir en la URL, para que se puedan compartir y sobrevivan a una recarga. TanStack Router los valida y les da tipo:

```tsx
// src/routes/productos/index.tsx
export const Route = createFileRoute("/productos/")({
  validateSearch: (search: Record<string, unknown>) => ({
    pagina: Number(search.pagina ?? 1),
    categoria: typeof search.categoria === "string" ? search.categoria : undefined,
  }),
  component: ListaProductos,
});

function ListaProductos() {
  const { pagina, categoria } = Route.useSearch();   // { pagina: number; categoria?: string }
  // ...
}
```

Qué pasa con `/productos?pagina=abc`: la validación convierte el valor, y el componente recibe siempre un `number`. Con una librería de esquemas como Zod, la validación es más declarativa y da mensajes de error.

## Cargar datos antes de pintar: `loader`

Una ruta puede cargar sus datos antes de mostrarse. Combinado con [TanStack Query](TanStackQuery.md), el *loader* llena la caché y el componente la lee:

```tsx
const productoQuery = (id: string) =>
  queryOptions({ queryKey: ["productos", id], queryFn: () => obtener<Producto>(`/api/productos/${id}`) });

export const Route = createFileRoute("/productos/$productoId")({
  loader: ({ context, params }) => context.queryClient.ensureQueryData(productoQuery(params.productoId)),
  component: DetalleProducto,
});
```

Así la pantalla no aparece medio vacía con indicadores de carga: el *router* espera a los datos (o los toma de la caché si ya estaban). El `queryClient` llega a través del contexto del *router*, que se configura al crearlo.

---

## Errores frecuentes

- **`routeTree.gen.ts` no existe o está desactualizado**: el plugin de Vite no está configurado, o está después de `react()` en la lista de plugins.
- **`404` al recargar una URL como `/productos/42` en producción**: el servidor no devuelve `index.html` para rutas del cliente ([Vite](Vite.md)).
- **Los tipos de `Link` no comprueban nada**: falta la declaración `Register` que asocia el *router* a los tipos.

## Buenas prácticas avanzadas

- **Pon en la URL todo el estado que se quiera compartir.** Filtros, orden, página y pestaña activa en la cadena de consulta (validada con `validateSearch`) hacen que un enlace reproduzca exactamente la pantalla, que el botón de atrás funcione y que recargar no lo pierda. Guardarlos en `useState` los pierde todos.
- **Divide el código por rutas.** Con `autoCodeSplitting`, cada ruta se descarga cuando se visita. Una pantalla de administración pesada no debería ralentizar la primera carga del catálogo.
- **Usa `loader` con TanStack Query, no en su lugar.** El *loader* decide **cuándo** cargar (antes de pintar, al pasar el ratón sobre un enlace con *preload*); TanStack Query decide **cómo** se guarda y se refresca. El *loader* solo, sin caché, vuelve a pedir los datos en cada navegación.
- **No versiones a mano `routeTree.gen.ts`.** Es un fichero generado: se versiona (para que el proyecto compile sin arrancar Vite) pero no se edita, y sus cambios en una revisión de código solo reflejan rutas añadidas o renombradas.

## Documentación oficial

- [Documentación de TanStack Router](https://tanstack.com/router/latest/docs/framework/react/overview) — las guías de rutas basadas en ficheros, parámetros de búsqueda y carga de datos, con un apartado específico de integración con TanStack Query.

## Recursos didácticos

- [Ejemplos de TanStack Router](https://tanstack.com/router/latest/docs/framework/react/examples/quickstart-file-based) — proyectos completos y ejecutables en el navegador, desde el más básico hasta autenticación y carga de datos con caché.

---

*En resumen: TanStack Router lleva el enrutado del cliente al mundo tipado — rutas por fichero, parámetros y cadena de consulta comprobados por TypeScript, y carga de datos antes de pintar — para que una URL rota sea un error de compilación y no un fallo en producción.*
