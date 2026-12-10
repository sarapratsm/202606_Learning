# jsdom

## ¿Qué es?

jsdom es una implementación en JavaScript de las API del navegador (el DOM, `window`, `document`, los eventos) que se ejecuta en Node.js. Permite que las pruebas de componentes de React funcionen sin abrir ningún navegador.

## ¿Por qué existe?

Las pruebas se ejecutan en Node.js, que no tiene navegador: no existen `document`, `HTMLElement` ni los eventos de clic. Pero [React](React.md) necesita un DOM donde pintar los componentes, y las pruebas necesitan consultarlo («¿aparece el nombre del producto?»).

Abrir un navegador real para cada prueba sería lento y frágil. jsdom ofrece un DOM simulado en memoria, suficiente para pintar componentes, buscar elementos y disparar eventos, en milisegundos.

> Si vienes de .NET: es como el proveedor en memoria de Entity Framework o `WebApplicationFactory`: una versión ligera del entorno real que permite probar sin levantar la infraestructura completa, con la condición de saber qué no simula.

## ¿Cuándo y para qué se usa?

Como **entorno** de las pruebas de componentes con [Vitest](Vitest.md) y [@testing-library/react](testing-library-react.md). No se importa en el código de las pruebas: se activa en la configuración y a partir de ahí `document` y `window` existen.

---

## Activarlo

```bash
pnpm add -D jsdom
```

```ts
// vite.config.ts
export default defineConfig({
  test: { environment: "jsdom" },
});
```

Si solo unos ficheros lo necesitan (las pruebas de funciones puras no), se puede activar por fichero con un comentario al principio:

```ts
// @vitest-environment jsdom
```

Con eso, una prueba puede pintar un componente y consultar el DOM resultante:

```tsx
import { render, screen } from "@testing-library/react";

it("muestra el nombre del producto", () => {
  render(<TarjetaProducto producto={{ id: 1, nombre: "Teclado mecánico", precio: 79.9 }} />);
  expect(screen.getByText("Teclado mecánico")).toBeInTheDocument();
});
```

`render` monta el componente en el `document` que proporciona jsdom, y `screen` busca dentro de él.

## Qué simula y qué no

Conocer los límites evita perseguir fallos que no existen en el navegador real, o confiar en pruebas que no comprueban lo que parece:

| Simula | No simula |
|---|---|
| El árbol del DOM, atributos, clases y texto | La maquetación: tamaños y posiciones son `0` (`getBoundingClientRect`) |
| Eventos (`click`, `input`, `submit`) y su propagación | El CSS real: `getComputedStyle` no aplica las hojas de estilo del proyecto |
| Formularios, foco básico, `localStorage` | La navegación entre páginas y la carga de recursos externos |
| Temporizadores y promesas (con los de Node) | Algunas API recientes (`IntersectionObserver`, `ResizeObserver`, `matchMedia`) |

Las API que faltan se sustituyen en el fichero de preparación de las pruebas cuando un componente las usa:

```ts
// src/setupTests.ts
window.matchMedia ??= (consulta: string) =>
  ({ matches: false, media: consulta, addEventListener: () => {}, removeEventListener: () => {} }) as unknown as MediaQueryList;
```

---

## Errores frecuentes

- **`TypeError: window.matchMedia is not a function`** (o lo mismo con `ResizeObserver`): un componente usa una API que jsdom no implementa. Se simula en `setupTests.ts`.
- **Una prueba que comprueba visibilidad pasa aunque el elemento esté oculto por CSS**: jsdom no aplica las hojas de estilo del proyecto, así que no sabe que una clase oculta el elemento.

## Buenas prácticas avanzadas

- **No pruebes con jsdom lo que depende de pintar.** Maquetación, desbordamientos, animaciones o elementos fuera de la pantalla no existen en jsdom. Esas comprobaciones van en el modo navegador de Vitest o en pruebas *end-to-end* con Playwright.
- **Valora `happy-dom` si la suite es grande.** Es otra implementación del DOM, más rápida y menos completa. Se cambia con `environment: "happy-dom"`; si las pruebas solo pintan componentes y disparan eventos, la diferencia de tiempo se nota en suites de cientos de pruebas.

## Documentación oficial

- [Repositorio de jsdom](https://github.com/jsdom/jsdom) — el README describe qué partes del navegador implementa y las opciones de configuración.
- [Vitest: entornos de prueba](https://vitest.dev/guide/environment.html) — cómo elegir entre `node`, `jsdom` y `happy-dom`, globalmente o por fichero.

---

*En resumen: jsdom es el navegador simulado en memoria que permite pintar y consultar componentes de React en las pruebas sin abrir un navegador — rápido y suficiente para el DOM y los eventos, pero ciego a la maquetación y al CSS.*
