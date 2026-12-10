# @testing-library/jest-dom

## ¿Qué es?

jest-dom es una librería que añade a `expect` comprobaciones específicas para el DOM: `toBeInTheDocument`, `toBeDisabled`, `toHaveValue`, `toBeVisible` y otras. Funciona con [Vitest](Vitest.md) y con Jest, a pesar del nombre.

## ¿Por qué existe?

Las comprobaciones genéricas saben comparar valores, pero no hablan el idioma de una interfaz. Comprobar que un botón está desactivado sin jest-dom obliga a leer propiedades del elemento a mano:

```ts
expect((screen.getByRole("button", { name: "Guardar" }) as HTMLButtonElement).disabled).toBe(true);
```

jest-dom permite escribirlo como lo que es, y además da mensajes de error que explican qué esperaba y qué encontró:

```ts
expect(screen.getByRole("button", { name: "Guardar" })).toBeDisabled();
```

> Si vienes de .NET: es lo que Shouldly o FluentAssertions son para xUnit — comprobaciones que se leen como frases y que fallan con mensajes útiles.

## ¿Cuándo y para qué se usa?

En todas las pruebas de componentes con [@testing-library/react](testing-library-react.md): comprobar que aparece un mensaje de error, que el botón de enviar está desactivado mientras se guarda, que un campo tiene el valor esperado.

---

## Activarlo

```bash
pnpm add -D @testing-library/jest-dom
```

Se importa una vez en el fichero de preparación de las pruebas, con la entrada específica de Vitest (que también añade los tipos):

```ts
// src/setupTests.ts
import "@testing-library/jest-dom/vitest";
```

```ts
// vite.config.ts
test: { environment: "jsdom", setupFiles: ["./src/setupTests.ts"] }
```

## Las comprobaciones más usadas

Sobre un formulario de alta de producto:

```tsx
it("desactiva el botón y marca el error si falta el nombre", async () => {
  render(<FormularioProducto />);

  expect(screen.getByLabelText("Nombre")).toBeRequired();
  expect(screen.getByLabelText("Nombre")).toHaveValue("");
  expect(screen.getByRole("button", { name: "Guardar" })).toBeDisabled();
  expect(screen.queryByRole("alert")).not.toBeInTheDocument();
});
```

| Comprobación | Pregunta |
|---|---|
| `toBeInTheDocument()` | ¿Está el elemento en la página? |
| `toBeVisible()` | ¿Es visible (no oculto con `hidden`, `display: none` en línea, etc.)? |
| `toBeDisabled()` / `toBeEnabled()` | ¿Está desactivado o activo? |
| `toHaveValue(valor)` | ¿Qué valor tiene el campo? |
| `toBeChecked()` | ¿Está marcada la casilla o la opción? |
| `toHaveTextContent(texto)` | ¿Contiene ese texto? |
| `toHaveAccessibleName(nombre)` | ¿Qué nombre anuncia un lector de pantalla? |
| `toHaveAttribute(nombre, valor)` | ¿Tiene ese atributo? |

---

## Errores frecuentes

- **`Property 'toBeInTheDocument' does not exist on type 'Assertion'`**: falta la importación en el fichero de preparación, o se importó `@testing-library/jest-dom` en lugar de la entrada `/vitest`, que es la que registra los tipos.
- **`toBeVisible` pasa con un elemento oculto por una clase CSS**: jsdom no aplica las hojas de estilo del proyecto ([jsdom](jsdom.md)); solo ve los estilos en línea y atributos como `hidden`.

## Buenas prácticas avanzadas

- **Comprueba estados, no clases.** `toBeDisabled()` o `toHaveAttribute("aria-invalid", "true")` comprueban lo que percibe la persona y lo que anuncia el lector de pantalla; `toHaveClass("btn-disabled")` comprueba un detalle de estilo que cambiará en la próxima refactorización.
- **Para comprobar ausencias, combina `queryBy` con `.not.toBeInTheDocument()`.** `getBy` lanza su propio error si no encuentra el elemento, así que `expect(getBy...).not.toBeInTheDocument()` nunca llega a comprobar nada útil. Con `queryBy`, la intención («no debe estar») queda clara y el mensaje de error también.

## Documentación oficial

- [Repositorio de jest-dom](https://github.com/testing-library/jest-dom) — la lista completa de comprobaciones con su descripción y ejemplos, y las instrucciones de uso con Vitest.

---

*En resumen: jest-dom añade a `expect` comprobaciones con el vocabulario de una interfaz — está, es visible, está desactivado, tiene este valor — que se leen como frases y fallan con mensajes que dicen exactamente qué esperaba.*
