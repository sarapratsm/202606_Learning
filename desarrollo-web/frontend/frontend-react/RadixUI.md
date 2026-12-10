# Radix UI

## ¿Qué es?

Radix UI es una colección de **componentes primitivos sin estilos** (*headless*) para React: diálogos, menús desplegables, selectores, pestañas, *tooltips*. Cada uno trae resuelta la lógica de interacción y la accesibilidad (teclado, foco, atributos ARIA), pero no impone ningún aspecto visual.

## ¿Por qué existe?

Un modal accesible no es un `<div>` que se muestra y se oculta. Hay que llevar el foco al abrirlo y devolverlo al cerrarlo, impedir que el tabulador salga del modal, cerrarlo con `Escape`, anunciarlo a los lectores de pantalla con los roles correctos y pintarlo por encima del resto de la página. Un menú desplegable o un selector tienen otra lista igual de larga. Hacerlo bien desde cero en cada proyecto es caro, y hacerlo mal deja la aplicación inutilizable para quien navega con teclado o lector de pantalla.

Radix resuelve esa parte una vez y deja el aspecto en manos del proyecto.

> Si vienes de WPF: Radix es como los controles de WPF con plantillas vacías. Un `ComboBox` ya sabe abrirse, navegar con las flechas y seleccionar, y tú le das el aspecto con su `ControlTemplate`. Radix da el comportamiento y tú pones las clases.

## ¿Cuándo y para qué se usa?

Casi siempre de forma indirecta, como la capa inferior de [shadcn/ui](shadcn-ui.md): cuando se usa un `<Dialog>`, un `<DropdownMenu>` o un `<Select>` de shadcn/ui, debajo hay un componente de Radix. Se usa directamente cuando hace falta un componente que shadcn/ui no trae, o se construye una librería de componentes propia.

---

## Instalación

Radix se distribuye como un paquete único con todas las primitivas, o como paquetes sueltos por componente:

```bash
pnpm add radix-ui                    # todas las primitivas
pnpm add @radix-ui/react-dialog      # o solo la que se necesita
```

## Componentes por piezas

Cada primitiva se compone de piezas con un papel concreto (*compound components*). Un diálogo de confirmación para borrar un producto, estilado con [Tailwind CSS](TailwindCSS.md):

```tsx
import { Dialog } from "radix-ui";

function ConfirmarBorrado({ producto, alConfirmar }: { producto: Producto; alConfirmar: () => void }) {
  return (
    <Dialog.Root>
      <Dialog.Trigger className="rounded-md bg-red-600 px-3 py-1 text-white">Borrar</Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50" />
        <Dialog.Content className="fixed left-1/2 top-1/2 w-96 -translate-x-1/2 -translate-y-1/2 rounded-lg bg-white p-6">
          <Dialog.Title className="text-lg font-semibold">¿Borrar {producto.nombre}?</Dialog.Title>
          <Dialog.Description className="mt-2 text-gray-600">Esta acción no se puede deshacer.</Dialog.Description>
          <div className="mt-4 flex justify-end gap-2">
            <Dialog.Close className="rounded-md px-3 py-1">Cancelar</Dialog.Close>
            <Dialog.Close onClick={alConfirmar} className="rounded-md bg-red-600 px-3 py-1 text-white">
              Borrar
            </Dialog.Close>
          </div>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

Qué resuelve Radix sin una línea más:

| Pieza | Comportamiento incluido |
|---|---|
| `Root` | Guarda el estado abierto/cerrado |
| `Trigger` | Abre al hacer clic o con Intro/Espacio; devuelve el foco aquí al cerrar |
| `Portal` | Pinta el contenido al final del `<body>`, por encima de todo |
| `Content` | Atrapa el foco dentro, cierra con `Escape` y al hacer clic fuera, añade `role="dialog"` |
| `Title`, `Description` | Enlaza título y descripción con el diálogo para los lectores de pantalla |

## Estado controlado o no controlado

Como un `<input>` de React, cada primitiva funciona sola (no controlada) o con el estado en manos del componente padre (controlada):

```tsx
const [abierto, setAbierto] = useState(false);

<Dialog.Root open={abierto} onOpenChange={setAbierto}>
  ...
</Dialog.Root>
```

El modo controlado sirve cuando algo externo tiene que abrir o cerrar el diálogo, por ejemplo cerrarlo tras una petición a la API que termina bien.

## Estilos según el estado: `data-*`

Radix expone el estado de cada pieza en atributos `data-*` (`data-state="open"`, `data-disabled`, `data-highlighted`), y Tailwind puede seleccionarlos con su prefijo de atributo:

```tsx
<Dialog.Content className="data-[state=open]:animate-in data-[state=closed]:animate-out ...">
```

Es la forma de animar la entrada y la salida ([tailwindcss-animate](tailwindcss-animate.md)) y de estilar estados sin lógica en el componente.

---

## Errores frecuentes

- **`DialogContent requires a DialogTitle for the component to be accessible`** en la consola: falta el `Title`. Si no debe verse, se envuelve en un componente de texto oculto visualmente, pero tiene que existir.
- **El diálogo aparece detrás de otros elementos**: falta el `Portal`, o un `z-index` del proyecto supera al del contenido.
- **El botón del `Trigger` no hereda los estilos del componente propio**: con `asChild`, Radix pasa su comportamiento al hijo en lugar de crear su propio `<button>` (`<Dialog.Trigger asChild><Boton>Borrar</Boton></Dialog.Trigger>`).

## Buenas prácticas avanzadas

- **Usa `asChild` para no anidar botones.** `<Dialog.Trigger><Boton /></Dialog.Trigger>` genera un `<button>` dentro de otro, HTML inválido que rompe el foco. Con `asChild`, el `Trigger` no crea elemento propio y transfiere sus props y eventos al componente hijo.
- **No desactives la accesibilidad «porque estorba».** Las advertencias de Radix (un `Title` que falta, una `Description` ausente) señalan problemas reales para quien usa lector de pantalla. Silenciarlas convierte un componente accesible en uno que solo lo parece.
- **Prefiere los componentes de shadcn/ui si el proyecto ya los usa.** Envuelven Radix con los estilos y convenciones del proyecto. Usar Radix directamente en un sitio y shadcn en otro para el mismo tipo de componente produce dos aspectos y dos comportamientos.

## Documentación oficial

- [Radix Primitives](https://www.radix-ui.com/primitives/docs/overview/introduction) — cada componente con su anatomía, la API de cada pieza y la tabla de interacciones de teclado que implementa. La página de accesibilidad explica qué patrones de WAI-ARIA sigue.

## Recursos didácticos

- [WAI-ARIA Authoring Practices: patrones](https://www.w3.org/WAI/ARIA/apg/patterns/) — los patrones de accesibilidad que implementa Radix (diálogo, menú, *combobox*), con ejemplos en vivo. Muestra todo lo que habría que programar a mano sin una librería como esta.

---

*En resumen: Radix UI pone el comportamiento accesible de diálogos, menús y selectores — foco, teclado y ARIA — y deja el aspecto en manos del proyecto; casi siempre se usa a través de shadcn/ui, pero conviene saber que es él quien hace el trabajo difícil.*
