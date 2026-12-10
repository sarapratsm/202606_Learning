# @testing-library/react

## ¿Qué es?

React Testing Library es una librería para probar componentes de React **como los usa una persona**: se pinta el componente y se buscan los elementos por lo que se ve y por su papel en la página (un botón con cierto texto, un campo con cierta etiqueta), no por detalles internos como clases CSS o el estado del componente.

## ¿Por qué existe?

Las pruebas de componentes de la generación anterior inspeccionaban el interior: qué valor tenía el estado, qué método se había llamado, qué clase CSS tenía un `div`. Se rompían con cualquier refactorización aunque el componente siguiera funcionando igual, y pasaban aunque estuviera roto para quien lo usa.

Testing Library parte de un principio: cuanto más se parece una prueba a cómo se usa el software, más confianza da. Si la persona ve un botón «Guardar», la prueba busca un botón «Guardar».

> Si vienes de .NET: es la diferencia entre probar un controlador comprobando sus campos privados y probarlo a través de su contrato HTTP con `WebApplicationFactory`. Se prueba lo observable desde fuera.

## ¿Cuándo y para qué se usa?

Para probar componentes con [Vitest](Vitest.md) en un DOM simulado ([jsdom](jsdom.md)): que un formulario muestra sus errores, que una lista pinta los productos que recibe, que pulsar «Añadir» llama a la acción correcta. Se completa con [jest-dom](testing-library-jest-dom.md) para las comprobaciones y [user-event](testing-library-user-event.md) para las interacciones.

---

## Pintar y buscar

```bash
pnpm add -D @testing-library/react @testing-library/dom
```

`render` monta el componente; `screen` busca en lo que se ha pintado:

```tsx
import { render, screen } from "@testing-library/react";

it("muestra el nombre y el precio del producto", () => {
  render(<TarjetaProducto producto={{ id: 1, nombre: "Teclado mecánico", precio: 79.9 }} />);

  expect(screen.getByRole("heading", { name: "Teclado mecánico" })).toBeInTheDocument();
  expect(screen.getByText("79.90 €")).toBeInTheDocument();
});
```

Qué hace: pinta la tarjeta en el DOM de jsdom y comprueba que hay un encabezado con el nombre y un texto con el precio. Si mañana la tarjeta cambia sus clases o su estructura interna, la prueba sigue pasando mientras se vea lo mismo.

## Qué consulta usar

Las consultas siguen un orden de preferencia: primero las que usaría cualquier persona (incluida la que navega con lector de pantalla), y solo al final las que dependen de la implementación.

| Prioridad | Consulta | Busca por | Ejemplo |
|---|---|---|---|
| 1 | `getByRole` | Rol accesible y nombre | `getByRole("button", { name: "Guardar" })` |
| 2 | `getByLabelText` | Etiqueta de un campo | `getByLabelText("Precio")` |
| 3 | `getByPlaceholderText`, `getByText` | Texto de ayuda o contenido | `getByText("Sin productos")` |
| 4 | `getByTestId` | Atributo `data-testid` | Último recurso, cuando no hay nada visible |

`getByRole` es la preferida porque comprueba a la vez que el elemento existe **y** que es accesible: si un «botón» es un `<div>` con un `onClick`, no lo encuentra.

Cada consulta tiene tres variantes según lo que se espera:

| Variante | Si no lo encuentra | Para qué |
|---|---|---|
| `getBy...` | Lanza error | El elemento debe estar ya |
| `queryBy...` | Devuelve `null` | Comprobar que algo **no** está |
| `findBy...` | Espera (hasta 1 s) y luego lanza | Elementos que aparecen tras algo asíncrono |

## Contenido que aparece más tarde

Un componente que carga productos de la API los muestra después de la respuesta. `findBy` espera a que aparezcan:

```tsx
it("muestra los productos tras cargarlos", async () => {
  render(
    <QueryClientProvider client={new QueryClient()}>
      <ListaProductos />
    </QueryClientProvider>
  );

  expect(screen.getByText("Cargando...")).toBeInTheDocument();
  expect(await screen.findByText("Teclado mecánico")).toBeInTheDocument();
  expect(screen.queryByText("Cargando...")).not.toBeInTheDocument();
});
```

La respuesta de la API se simula en la frontera, por ejemplo con MSW (*Mock Service Worker*), que intercepta las peticiones `fetch` y devuelve datos de prueba. Los componentes que usan [TanStack Query](TanStackQuery.md) necesitan un `QueryClientProvider` también en las pruebas; lo habitual es una función `renderConProveedores` que envuelve todos los proveedores de la aplicación.

---

## Errores frecuentes

- **`Unable to find an accessible element with the role "button" and name "Guardar"`**: el mensaje incluye la lista de roles que sí encontró, lo que suele revelar que el texto es otro o que el elemento no es un botón real.
- **`Found multiple elements with the text`**: hay varios elementos con ese texto. Acota la búsqueda con `within(contenedor)` o con una consulta más específica.
- **Avisos de `act(...)`**: algo actualiza el estado después de que la prueba ha terminado de comprobar. Suele resolverse esperando con `findBy` en lugar de `getBy`.

## Buenas prácticas avanzadas

- **Usa `getByRole` por defecto y deja que te diga si el componente es accesible.** Si una prueba no encuentra el botón por su rol, lo normal es que el componente tenga un problema de accesibilidad, no la prueba. Arreglar el componente mejora las dos cosas a la vez.
- **No pruebes detalles de implementación.** Comprobar el estado interno, el número de veces que se pinta o qué *hook* se llamó ata la prueba a cómo está escrito el componente. La prueba debería poder sobrevivir a reescribir el componente entero si se comporta igual.
- **Usa `screen` en lugar de desestructurar el resultado de `render`.** `const { getByText } = render(...)` funciona, pero `screen.getByText` es más corto de mantener y el editor lo autocompleta igual. Es la recomendación de los autores de la librería.
- **Simula la red, no los módulos de datos.** Interceptar las peticiones con MSW deja que el componente, TanStack Query y la función de `fetch` se ejecuten de verdad. Simular el *hook* de datos prueba un componente que en producción no existe.

## Documentación oficial

- [Testing Library: React](https://testing-library.com/docs/react-testing-library/intro/) — la API de `render` y la guía de [prioridad de consultas](https://testing-library.com/docs/queries/about#priority), que es la página que más conviene leer.

## Recursos didácticos

- [Testing Playground](https://testing-playground.com/) — se pega HTML y sugiere la mejor consulta para cada elemento según la prioridad recomendada. Útil para aprender a elegir entre `getByRole`, `getByLabelText` y el resto.
- [Common mistakes with React Testing Library](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library) — artículo del autor de la librería con los errores más habituales y su corrección.

---

*En resumen: React Testing Library prueba los componentes como los usa una persona — buscando botones, etiquetas y textos por su papel en la página —, de modo que las pruebas sobreviven a las refactorizaciones y de paso señalan los problemas de accesibilidad.*
