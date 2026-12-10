# @testing-library/user-event

## ¿Qué es?

user-event es la librería de Testing Library que simula **interacciones reales** en las pruebas: escribir en un campo tecla a tecla, hacer clic, tabular entre campos, seleccionar opciones o pegar texto. Reproduce la secuencia completa de eventos que dispara un navegador, no solo el evento final.

## ¿Por qué existe?

Cuando una persona escribe en un campo, el navegador dispara para cada tecla `keydown`, `keypress`, `beforeinput`, `input` y `keyup`, y al salir del campo, `blur` y `change`. Si el campo está desactivado, no dispara nada. La herramienta de bajo nivel de Testing Library, `fireEvent`, lanza **un** evento aislado: una prueba puede «escribir» en un campo desactivado o saltarse una validación que depende de `blur`, y pasar aunque en el navegador no funcione.

user-event encadena los eventos como lo haría el navegador y respeta sus reglas (no se puede hacer clic en un botón desactivado ni escribir en un campo de solo lectura).

> Si vienes de .NET: es la diferencia entre llamar directamente al método que maneja un evento en una prueba y simular el clic real con una herramienta de automatización de interfaz. La segunda detecta lo que la primera no ve.

## ¿Cuándo y para qué se usa?

En las pruebas de componentes con [@testing-library/react](testing-library-react.md) que tienen interacción: rellenar y enviar el formulario de alta de un producto, usar el buscador del catálogo, recorrer un menú con el teclado.

---

## Uso básico

```bash
pnpm add -D @testing-library/user-event
```

Se crea una sesión con `userEvent.setup()` al principio de cada prueba, y todas las interacciones son asíncronas:

```tsx
import userEvent from "@testing-library/user-event";

it("filtra los productos al escribir en el buscador", async () => {
  const usuario = userEvent.setup();
  render(<Catalogo productos={[{ id: 1, nombre: "Teclado", precio: 79.9 }, { id: 2, nombre: "Ratón", precio: 24.5 }]} />);

  await usuario.type(screen.getByPlaceholderText("Buscar..."), "rat");

  expect(screen.getByText("Ratón")).toBeInTheDocument();
  expect(screen.queryByText("Teclado")).not.toBeInTheDocument();
});
```

Qué hace: escribe `r`, `a`, `t` disparando para cada letra los eventos de teclado y de entrada, igual que en el navegador; el componente filtra con cada pulsación y la prueba comprueba el resultado final.

## Un formulario completo

El caso más representativo: rellenar, enviar y comprobar qué se envió.

```tsx
it("envía el producto con los datos introducidos", async () => {
  const usuario = userEvent.setup();
  const alGuardar = vi.fn();
  render(<FormularioProducto alGuardar={alGuardar} />);

  await usuario.type(screen.getByLabelText("Nombre"), "Ratón inalámbrico");
  await usuario.type(screen.getByLabelText("Precio"), "24.50");
  await usuario.click(screen.getByRole("button", { name: "Guardar" }));

  expect(alGuardar).toHaveBeenCalledWith({ nombre: "Ratón inalámbrico", precio: 24.5 });
});
```

La prueba no sabe nada de cómo guarda el formulario su estado: escribe en los campos por su etiqueta, pulsa el botón por su nombre y comprueba el resultado observable.

## Los métodos más usados

| Método | Simula |
|---|---|
| `click(elemento)` | Mover el puntero y hacer clic (con `pointerdown`, `mousedown`, `focus`, `click`...) |
| `type(elemento, texto)` | Hacer clic en el campo y escribir tecla a tecla |
| `clear(elemento)` | Seleccionar todo el contenido y borrarlo |
| `selectOptions(select, valor)` | Elegir una o varias opciones de un `<select>` |
| `tab()` | Pulsar Tab: mueve el foco al siguiente elemento |
| `keyboard("{Enter}")` | Teclas especiales y combinaciones (`{Control>}a{/Control}`) |
| `paste(texto)` | Pegar desde el portapapeles |

`tab()` y `keyboard()` son la forma de probar que un componente funciona **solo con teclado**, algo que una prueba con `fireEvent.click` no comprueba nunca.

---

## Errores frecuentes

- **La interacción no tiene efecto y la prueba no falla hasta la comprobación**: falta el `await` delante de `usuario.type(...)` o `usuario.click(...)`.
- **`usuario.click` no dispara nada en un botón**: el botón está desactivado o tapado por otro elemento con `pointer-events: none`. Es el comportamiento del navegador, y probablemente un error real del componente.
- **Pruebas lentas con temporizadores simulados**: con `vi.useFakeTimers()`, user-event espera entre teclas y se queda bloqueado. Se crea la sesión con `userEvent.setup({ advanceTimers: vi.advanceTimersByTime })`.

## Buenas prácticas avanzadas

- **Prefiere user-event a `fireEvent` siempre que simules a una persona.** `fireEvent` queda para casos que una persona no puede producir directamente (un evento de *scroll* concreto, un evento personalizado). Para escribir y hacer clic, user-event detecta errores que `fireEvent` deja pasar.
- **Crea una sesión por prueba con `setup()`.** La sesión guarda el estado de teclado y puntero (una tecla mantenida, el elemento con foco). Reutilizarla entre pruebas, o llamar a los métodos directamente sin `setup`, mezcla ese estado entre pruebas.
- **Incluye al menos una prueba solo con teclado en los componentes interactivos.** Recorrer un formulario con `tab()` y enviarlo con `keyboard("{Enter}")` comprueba el orden del foco y que el envío no depende del ratón, dos requisitos de [accesibilidad](../accesibilidad-web/README.md) que se rompen sin que nadie lo note.

## Documentación oficial

- [Testing Library: user-event](https://testing-library.com/docs/user-event/intro) — la API completa, las opciones de `setup()` y la explicación de las diferencias con `fireEvent`.

---

*En resumen: user-event simula a una persona de verdad — tecla a tecla, clic a clic, con las reglas del navegador —, lo que hace que las pruebas de formularios e interacciones detecten lo que fallaría en el navegador y que `fireEvent` deja pasar.*
