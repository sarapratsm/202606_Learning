# Sonner

## ¿Qué es?

Sonner es una librería de React para mostrar notificaciones flotantes temporales (*toasts*): los mensajes que aparecen en una esquina («Producto guardado», «No se pudo conectar») y desaparecen solos. Tiene una API de una línea y un diseño listo para usar, y es el componente de notificaciones de [shadcn/ui](shadcn-ui.md).

## ¿Por qué existe?

Tras una acción, la interfaz tiene que decir qué ha pasado sin interrumpir: un `alert()` del navegador bloquea la página y un modal obliga a cerrarlo. Montar notificaciones propias exige estado global para la cola de mensajes, temporizadores para cerrarlas, animaciones y accesibilidad para que los lectores de pantalla las anuncien.

Sonner resuelve todo eso: se monta un componente una vez y se lanzan mensajes con una función desde cualquier parte, incluso fuera de los componentes.

> Si vienes de WPF: es como un `Snackbar` de Material Design o una notificación de la bandeja del sistema, pero dentro de la propia ventana.

## ¿Cuándo y para qué se usa?

Para informar del resultado de una acción sin cortar el flujo: confirmar que un producto se ha guardado, avisar de que una petición a la API ha fallado, ofrecer «Deshacer» tras borrar algo. No sirve para lo que exige una decisión (borrar definitivamente es un diálogo de confirmación) ni para errores que deben quedarse a la vista hasta resolverse.

---

## Montar el contenedor

El componente `Toaster` se coloca una sola vez, en la raíz de la aplicación:

```tsx
import { Toaster } from "sonner";

export function App() {
  return (
    <>
      <Rutas />
      <Toaster position="bottom-right" richColors closeButton />
    </>
  );
}
```

Con shadcn/ui se añade con `pnpm dlx shadcn@latest add sonner`, que genera un `Toaster` que ya usa los colores del tema.

## Lanzar notificaciones

La función `toast` se importa y se llama desde cualquier sitio, también desde código que no es un componente (un servicio, un manejador de errores):

```tsx
import { toast } from "sonner";

toast.success("Producto guardado");
toast.error("No se pudo conectar con el servidor");
toast("Cambios guardados", { description: "El precio se ha actualizado a 79,90 €" });
```

Una acción en la propia notificación, el patrón de «Deshacer»:

```tsx
toast("Producto borrado", {
  action: { label: "Deshacer", onClick: () => restaurarProducto(producto.id) },
});
```

## Notificaciones ligadas a una promesa

Para operaciones asíncronas, `toast.promise` muestra un mensaje mientras dura y lo sustituye por el de éxito o error al terminar:

```tsx
toast.promise(guardarProducto(entrada), {
  loading: "Guardando producto...",
  success: (producto) => `${producto.nombre} guardado`,
  error: "No se pudo guardar el producto",
});
```

Qué hace: aparece «Guardando producto...» con un indicador de carga, y cuando la promesa se resuelve se transforma en el mensaje de éxito con el nombre devuelto por la API, o en el de error si se rechaza. Con [TanStack Query](TanStackQuery.md), lo habitual es lanzar el `toast` en los `onSuccess` y `onError` de la mutación.

---

## Errores frecuentes

- **`toast()` no muestra nada**: no hay ningún `<Toaster />` montado, o está dentro de un componente que no se pinta en esa pantalla.
- **Las notificaciones aparecen dos veces**: hay dos `<Toaster />` en el árbol (uno en el *layout* y otro en una página).

## Buenas prácticas avanzadas

- **No uses notificaciones para errores que hay que corregir.** Un error de validación en un formulario va junto al campo, y uno que impide seguir va en la propia pantalla. El *toast* desaparece en segundos y quien no lo leyó a tiempo no sabe qué pasó.
- **Ofrece «Deshacer» en lugar de pedir confirmación cuando se pueda.** Para acciones reversibles (archivar, quitar del carrito), ejecutar y ofrecer deshacer es más rápido que un diálogo de «¿Estás seguro?» que se acaba aceptando sin leer. Para lo irreversible, el diálogo sigue siendo obligatorio.
- **Escribe mensajes que digan qué ha pasado y con qué.** «Teclado mecánico guardado» es mejor que «Operación completada», y «No se pudo guardar: el servidor no responde» es mejor que «Error». Un mensaje genérico obliga a adivinar a qué se refiere.
- **Centraliza los errores de red.** En lugar de un `toast.error` en cada llamada, un único punto (el manejador global de errores de TanStack Query, por ejemplo) muestra los fallos de red de forma coherente y evita olvidar alguno.

## Documentación oficial

- [Documentación de Sonner](https://sonner.emilkowal.ski/) — todas las variantes (`success`, `error`, `promise`, personalizadas) y las opciones del `Toaster` (posición, duración, colores, accesibilidad).

---

*En resumen: Sonner muestra notificaciones temporales con una línea desde cualquier parte de la aplicación, y encaja para confirmar resultados y ofrecer «Deshacer», no para errores que la persona tiene que ver y corregir.*
