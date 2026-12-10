# Vitest

## ¿Qué es?

Vitest es un framework de pruebas para JavaScript y TypeScript integrado con [Vite](Vite.md): usa la misma configuración y la misma transformación de código que la aplicación, así que las pruebas se escriben y ejecutan sin montar un sistema de compilación aparte. Su API es compatible con la de Jest, el estándar anterior.

## ¿Por qué existe?

Jest fue durante años el framework de pruebas por defecto en JavaScript, pero tiene su propio sistema para transformar TypeScript, JSX y módulos. En un proyecto con Vite eso supone mantener dos configuraciones (una para la aplicación y otra para las pruebas) que divergen: un alias o un plugin que funciona en la aplicación falla en las pruebas.

Vitest reutiliza la configuración de Vite: lo que compila en la aplicación compila en las pruebas. Y aprovecha la transformación rápida de Vite para que el modo de observación vuelva a ejecutar solo las pruebas afectadas por un cambio.

> Si vienes de .NET: Vitest es el xUnit del *frontend*. `describe` agrupa como una clase de pruebas, `it` o `test` es un `[Fact]`, `it.each` un `[Theory]`, `expect(...).toBe(...)` un `Assert.Equal`, y `vi.fn()` hace lo que hace NSubstitute.

## ¿Cuándo y para qué se usa?

Para las pruebas unitarias y de componentes del *frontend*: funciones de utilidad (formatear un precio, calcular el total del carrito), *hooks* y acciones de un *store*, y componentes de React junto con [@testing-library/react](testing-library-react.md). Las pruebas que recorren la aplicación entera en un navegador real son otra herramienta: [Playwright](../../../testing/e2e/README.md).

---

## Puesta en marcha

```bash
pnpm add -D vitest
```

La configuración de pruebas va dentro de `vite.config.ts`, en la clave `test`:

```ts
/// <reference types="vitest/config" />
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",              // DOM simulado para probar componentes (ver jsdom)
    setupFiles: ["./src/setupTests.ts"],
    globals: true,                     // describe, it y expect sin importarlos
  },
});
```

Y un script en `package.json`: `"test": "vitest"`.

## Una prueba

Las pruebas viven junto al código, en ficheros `*.test.ts` o `*.test.tsx`:

```ts
// src/lib/carrito.test.ts
import { describe, it, expect } from "vitest";
import { totalCarrito } from "./carrito";

describe("totalCarrito", () => {
  it("suma precio por cantidad de cada línea", () => {
    const lineas = [
      { productoId: 1, nombre: "Teclado", precio: 79.9, cantidad: 1 },
      { productoId: 2, nombre: "Ratón", precio: 24.5, cantidad: 2 },
    ];
    expect(totalCarrito(lineas)).toBeCloseTo(128.9);
  });

  it.each([
    [[], 0],
    [[{ productoId: 1, nombre: "Cable", precio: 5, cantidad: 3 }], 15],
  ])("con %j devuelve %d", (lineas, esperado) => {
    expect(totalCarrito(lineas)).toBe(esperado);
  });
});
```

```bash
pnpm test              # modo observación: vuelve a ejecutar al guardar
pnpm vitest run        # una sola pasada, para la integración continua
```

Salida de una pasada:

```text
 ✓ src/lib/carrito.test.ts (3 tests) 4ms
   ✓ totalCarrito > suma precio por cantidad de cada línea
   ✓ totalCarrito > con [] devuelve 0
   ✓ totalCarrito > con [{...}] devuelve 15

 Test Files  1 passed (1)
      Tests  3 passed (3)
```

`toBeCloseTo` compara números decimales con tolerancia, porque `79.9 + 49` en coma flotante no es exactamente `128.9`.

## Las comprobaciones más usadas

| Vitest | Equivalente en xUnit | Para qué |
|---|---|---|
| `expect(a).toBe(b)` | `Assert.Same` / `Assert.Equal` (valores) | Igualdad estricta (`===`) |
| `expect(a).toEqual(b)` | `Assert.Equivalent` | Igualdad de contenido de objetos y *arrays* |
| `expect(lista).toHaveLength(3)` | `Assert.Equal(3, lista.Count)` | Longitud |
| `expect(() => fn()).toThrow("mensaje")` | `Assert.Throws` | Excepción |
| `await expect(promesa).rejects.toThrow()` | `Assert.ThrowsAsync` | Promesa rechazada |

## Dobles de prueba con `vi`

`vi` es el objeto de utilidades: funciones simuladas, sustitución de módulos y control del tiempo.

```ts
import { vi } from "vitest";
import { guardarProducto } from "./api";

vi.mock("./api");   // sustituye todas las exportaciones del módulo por funciones simuladas

it("guarda y devuelve el producto creado", async () => {
  vi.mocked(guardarProducto).mockResolvedValue({ id: 7, nombre: "Ratón", precio: 24.5 });

  const creado = await crearDesdeFormulario({ nombre: "Ratón", precio: 24.5 });

  expect(guardarProducto).toHaveBeenCalledWith({ nombre: "Ratón", precio: 24.5 });
  expect(creado.id).toBe(7);
});
```

Qué hace: `vi.mock` sustituye el módulo `./api` para que la prueba no haga peticiones reales; `mockResolvedValue` decide qué devuelve; `toHaveBeenCalledWith` comprueba con qué se llamó, como `Received()` en NSubstitute. Para el tiempo, `vi.useFakeTimers()` y `vi.advanceTimersByTime(...)` evitan esperar de verdad.

---

## Errores frecuentes

- **`ReferenceError: document is not defined`** en una prueba de componente: falta `environment: "jsdom"` (o `happy-dom`) en la configuración.
- **`describe is not defined`**: se usan los globales sin `globals: true`, o falta añadir `vitest/globals` a los tipos de `tsconfig.json`.
- **Las pruebas pasan en local y fallan en CI**: el modo observación no termina nunca; en la integración continua se usa `vitest run`.

## Buenas prácticas avanzadas

- **Simula en la frontera, no por dentro.** Sustituir el módulo que hace las peticiones (o mejor, interceptar la red con MSW) deja el resto del código real. Simular cada función interna produce pruebas que pasan aunque la aplicación esté rota, porque comprueban las simulaciones y no el código.
- **Restaura las simulaciones entre pruebas.** Con `restoreMocks: true` en la configuración, cada prueba empieza con dobles limpios. Sin ello, una prueba que cambia el valor devuelto contamina a la siguiente según el orden de ejecución, el tipo de fallo intermitente más difícil de rastrear.
- **Mide la cobertura, pero no persigas el número.** `vitest run --coverage` muestra qué líneas no ejecuta ninguna prueba: es útil para encontrar ramas olvidadas. Exigir un porcentaje fijo lleva a pruebas que ejecutan código sin comprobar nada.
- **Considera el modo navegador para componentes delicados.** jsdom simula el DOM pero no lo pinta ni calcula estilos. Para componentes que dependen de maquetación, foco real o API del navegador que jsdom no implementa, el modo navegador de Vitest ejecuta las mismas pruebas en un navegador de verdad.

## Documentación oficial

- [Documentación de Vitest](https://vitest.dev/guide/) — la guía de inicio, la [API de `expect`](https://vitest.dev/api/expect.html) y la página de *mocking* con `vi`. La sección de migración desde Jest es útil al leer ejemplos antiguos.

## Recursos didácticos

- [Vitest UI](https://vitest.dev/guide/ui.html) — `pnpm vitest --ui` abre una interfaz web con el árbol de pruebas, sus resultados y la cobertura; ayuda a explorar una suite grande.
- [Testing en .NET](../../../testing/testing-dotnet/README.md) — la colección del lado del *backend*, para comparar conceptos con xUnit, Shouldly y NSubstitute.

---

*En resumen: Vitest es el xUnit del frontend con Vite — reutiliza la configuración de la aplicación, ejecuta en modo observación lo que cambia y simula dependencias con `vi` —, y sus pruebas valen más cuanto más cerca de la frontera se ponen los dobles.*
