# TanStack Query

## ¿Qué es?

TanStack Query (antes React Query) es una librería que gestiona el ciclo de vida de los **datos que vienen del servidor**: los pide, los guarda en una caché compartida, sabe cuándo están desactualizados, los vuelve a pedir en segundo plano y deja de mostrarlos viejos cuando se modifican. Cada componente declara qué datos necesita y la librería se encarga del resto.

## ¿Por qué existe?

Pedir datos con `useEffect` y `fetch` parece sencillo y deja sin resolver casi todo lo difícil ([React](React.md)): el estado de carga y de error en cada componente, dos componentes que piden lo mismo y lanzan dos peticiones, respuestas que llegan desordenadas, datos que se quedan viejos tras guardar un cambio, y nada de caché al volver a una pantalla.

TanStack Query trata los datos del servidor como lo que son: una **caché** de algo que vive en otro sitio y puede cambiar. Centraliza esa caché y aplica reglas consistentes de cuándo pedir de nuevo.

> Si vienes de .NET: es como un servicio con `IMemoryCache` delante del repositorio, compartido por toda la aplicación, que además sabe invalidar entradas cuando se escribe y avisa a la interfaz cuando llegan datos nuevos.

## ¿Cuándo y para qué se usa?

En cualquier *frontend* React que consuma una API. En el catálogo de esta colección: la lista de productos, el detalle de un producto y el alta de uno nuevo, contra la [Web API](../../backend-dotnet/de-wpf-a-web/Web-API-y-REST.md) de `/api/productos`.

El estado que solo existe en el cliente (un filtro, un modal abierto, el carrito) no va aquí: va en `useState` o en [Zustand](Zustand.md).

---

## Puesta en marcha

```bash
pnpm add @tanstack/react-query
pnpm add -D @tanstack/react-query-devtools
```

Un `QueryClient` (la caché) se crea una vez y se pone a disposición de toda la aplicación:

```tsx
// main.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";

const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 60_000 } },
});

createRoot(document.getElementById("root")!).render(
  <QueryClientProvider client={queryClient}>
    <App />
    <ReactQueryDevtools />
  </QueryClientProvider>
);
```

## Leer: `useQuery`

Una consulta tiene dos piezas: una **clave** (`queryKey`) que identifica el dato en la caché y una **función** (`queryFn`) que lo pide.

```tsx
import { useQuery } from "@tanstack/react-query";

async function obtenerProductos(): Promise<Producto[]> {
  const respuesta = await fetch("/api/productos");
  if (!respuesta.ok) throw new Error(`Error ${respuesta.status}`);
  return respuesta.json();
}

function ListaProductos() {
  const { data, isPending, isError, error } = useQuery({
    queryKey: ["productos"],
    queryFn: obtenerProductos,
  });

  if (isPending) return <p>Cargando...</p>;
  if (isError) return <p>No se pudieron cargar los productos: {error.message}</p>;
  return data.map((p) => <TarjetaProducto key={p.id} producto={p} />);
}
```

Qué hace: la primera vez pide la lista y la guarda bajo la clave `["productos"]`. Si otro componente usa la misma clave, **comparte** el dato sin lanzar otra petición. Al volver a esta pantalla, muestra al instante lo que hay en caché y, si está desactualizado, lo refresca en segundo plano.

`fetch` no lanza excepción con un `404` o un `500`, por eso la función comprueba `respuesta.ok`: TanStack Query solo detecta el error si la función lanza o devuelve una promesa rechazada.

## La clave es la lista de dependencias

Todo lo que usa la `queryFn` tiene que estar en la `queryKey`, igual que las dependencias de un `useEffect`. Un detalle de producto:

```tsx
function DetalleProducto({ id }: { id: number }) {
  const { data } = useQuery({
    queryKey: ["productos", id],
    queryFn: () => obtener<Producto>(`/api/productos/${id}`),
  });
  // ...
}
```

Al cambiar `id`, cambia la clave y se pide el producto nuevo. Si el `id` no estuviera en la clave, se seguiría mostrando el producto anterior. Estructurar las claves de lo general a lo específico (`["productos"]`, `["productos", id]`, `["productos", { categoria, pagina }]`) permite invalidarlas por grupos.

## Fresco o desactualizado: `staleTime` y `gcTime`

Las dos opciones que más cambian el comportamiento, y que más se confunden:

| Opción | Por defecto | Qué decide |
|---|---|---|
| `staleTime` | `0` | Cuánto tiempo se considera **fresco** un dato. Mientras lo es, no se vuelve a pedir |
| `gcTime` | 5 minutos | Cuánto tiempo se conserva en memoria un dato que **ningún componente usa** |

Con `staleTime: 0`, cada vez que un componente se monta o la ventana recupera el foco, el dato se vuelve a pedir. Para un catálogo que cambia pocas veces al día, `staleTime: 60_000` (un minuto) elimina la mayoría de peticiones repetidas.

## Escribir: `useMutation` e invalidación

Las operaciones que modifican datos (`POST`, `PUT`, `DELETE`) son **mutaciones**. Al terminar, se **invalidan** las consultas afectadas para que se vuelvan a pedir:

```tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";

function FormularioProducto() {
  const queryClient = useQueryClient();

  const crear = useMutation({
    mutationFn: (entrada: { nombre: string; precio: number }) =>
      fetch("/api/productos", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(entrada),
      }).then((r) => {
        if (!r.ok) throw new Error(`Error ${r.status}`);
        return r.json() as Promise<Producto>;
      }),
    onSuccess: (producto) => {
      queryClient.invalidateQueries({ queryKey: ["productos"] });
      toast.success(`${producto.nombre} guardado`);
    },
  });

  return (
    <Button disabled={crear.isPending} onClick={() => crear.mutate({ nombre: "Ratón", precio: 24.5 })}>
      {crear.isPending ? "Guardando..." : "Guardar"}
    </Button>
  );
}
```

Qué pasa al guardar: se envía el `POST`; si va bien, `invalidateQueries` marca como desactualizadas todas las consultas cuya clave empieza por `"productos"` (la lista y los detalles) y las que estén en pantalla se vuelven a pedir. La lista muestra el producto nuevo sin código adicional. El aviso usa [sonner](sonner.md).

---

## Errores frecuentes

- **Datos del filtro anterior al cambiar un filtro**: el valor del filtro no está en la `queryKey`.
- **Peticiones constantes al cambiar de pestaña del navegador**: es `refetchOnWindowFocus` con `staleTime: 0`. Ajusta `staleTime` en lugar de desactivar el comportamiento.
- **`No QueryClient set, use QueryClientProvider to set one`**: el componente está fuera del `QueryClientProvider`.

## Buenas prácticas avanzadas

- **No copies `data` a un `useState`.** Meter el resultado de `useQuery` en un estado local con un `useEffect` duplica la fuente de verdad y rompe la sincronización con la caché: la copia no se entera de las invalidaciones. Lee siempre de `data`, y para transformarlo usa la opción `select`.
- **Agrupa las consultas en *hooks* o en fábricas de opciones.** Un `useProductos()` o un `productoQuery(id)` con la clave y la función juntas evita que cada componente escriba su propia clave (y que dos claves para el mismo dato se desincronicen). `queryOptions()` da además tipos para reutilizarlas en el *router* o en `prefetchQuery`.
- **Actualizaciones optimistas solo donde se nota.** Para que marcar algo como favorito sea instantáneo, se actualiza la caché en `onMutate`, se guarda el valor anterior y se restaura en `onError`. Añade complejidad: resérvalo para acciones frecuentes y casi siempre exitosas, no para crear un pedido.
- **Ajusta `staleTime` por tipo de dato, no globalmente a cero ni a infinito.** Un catálogo puede ser fresco un minuto; el stock de un producto en el carrito, segundos; la lista de países, horas. Es la palanca que más peticiones ahorra con menos código.

## Documentación oficial

- [Documentación de TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview) — las guías de *Queries*, *Query Keys*, *Mutations* e *Invalidation* cubren el uso básico de consultas, claves, mutaciones e invalidación; «Important Defaults» explica los comportamientos que más sorprenden.

## Recursos didácticos

- [React Query Devtools](https://tanstack.com/query/latest/docs/framework/react/devtools) — el panel que se añadió en la puesta en marcha: muestra en vivo cada consulta, su estado (fresca, desactualizada, pidiendo) y su contenido. La forma más rápida de entender qué hace la librería.
- [Blog de TkDodo: Practical React Query](https://tkdodo.eu/blog/practical-react-query) — la serie de artículos de uno de los mantenedores, referencia para claves, transformaciones y patrones avanzados.

---

*En resumen: TanStack Query trata los datos del servidor como una caché compartida — una clave por dato, reglas claras de cuándo está fresco y mutaciones que invalidan lo que cambian —, y elimina el `useEffect` con `fetch` y todos los problemas que no resolvía.*
