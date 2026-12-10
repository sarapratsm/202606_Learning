# eslint-plugin-react-refresh

## ¿Qué es?

Es un plugin de [ESLint](ESLint.md) con una sola regla importante, `only-export-components`, que avisa cuando un fichero de componentes exporta también otras cosas. Esa mezcla impide que Fast Refresh, la recarga en caliente de React, actualice el componente sin recargar la página.

## ¿Por qué existe?

Fast Refresh ([@vitejs/plugin-react](vitejs-plugin-react.md)) puede sustituir un componente en el navegador conservando su estado solo si el fichero que cambió exporta **únicamente componentes**. Si además exporta una constante o una función normal, no puede saber si quien la importa depende de su valor, y recarga la página entera.

El fallo es silencioso: no hay error, solo una recarga completa que borra lo que había en pantalla (un formulario a medias, un filtro aplicado). Este plugin lo convierte en un aviso visible.

> Si vienes de .NET: es como la recarga en caliente de `dotnet watch`, que solo puede aplicar ciertos cambios sin reiniciar la aplicación. Este plugin avisa de antemano de los cambios que obligarán a reiniciar.

## ¿Cuándo y para qué se usa?

En proyectos React con Vite. La plantilla `react-ts` lo incluye con el preset `reactRefresh.configs.vite`. Solo afecta a la experiencia de desarrollo: el código de producción es el mismo.

---

## Configuración

```js
// eslint.config.js
import reactRefresh from "eslint-plugin-react-refresh";

export default defineConfig([
  {
    files: ["**/*.{ts,tsx}"],
    extends: [reactRefresh.configs.vite],
  },
]);
```

El preset `vite` permite además exportar constantes simples (cadenas, números) junto a los componentes, porque Vite sabe manejarlas.

## La regla `only-export-components`

```tsx
// MAL: el fichero exporta un componente y una función
export function formatearPrecio(precio: number) {
  return `${precio.toFixed(2)} €`;
}

export function TarjetaProducto({ producto }: { producto: Producto }) {
  return <p>{formatearPrecio(producto.precio)}</p>;
}
```

```text
warning  Fast refresh only works when a file only exports components.
         Use a new file to share constants or functions between components  react-refresh/only-export-components
```

La solución es mover lo que no es un componente a su propio fichero:

```tsx
// src/lib/formato.ts
export function formatearPrecio(precio: number) {
  return `${precio.toFixed(2)} €`;
}

// src/components/TarjetaProducto.tsx
import { formatearPrecio } from "@/lib/formato";
export function TarjetaProducto({ producto }: { producto: Producto }) {
  return <p>{formatearPrecio(producto.precio)}</p>;
}
```

Varios componentes en el mismo fichero sí son válidos. Lo que rompe la recarga es mezclar componentes con otras exportaciones.

---

## Errores frecuentes

- **Aviso en los ficheros de rutas o de contextos**: un fichero que exporta un `Context` y su componente proveedor, o una ruta de [TanStack Router](TanStackRouter.md) que exporta el objeto `Route`, mezclan exportaciones por diseño. Se separan en ficheros, o se añaden los nombres permitidos con la opción `allowExportNames`.
- **Aviso en un componente exportado como función anónima** (`export default () => ...`): Fast Refresh necesita que el componente tenga nombre.

## Buenas prácticas avanzadas

- **Úsalo como guía de organización, no solo de recarga.** Separar utilidades, constantes y tipos de los ficheros de componentes también mejora la estructura: las funciones de formato se prueban sin React y se reutilizan sin arrastrar componentes.
- **Ajusta las excepciones en la configuración, no con comentarios en cada fichero.** Si un patrón del proyecto (los ficheros de rutas, por ejemplo) siempre exporta algo más, la opción `allowExportNames` lo permite una vez para todos en lugar de llenar el código de `eslint-disable`.

## Documentación oficial

- [Repositorio de eslint-plugin-react-refresh](https://github.com/ArnaudBarre/eslint-plugin-react-refresh) — el README explica la regla, los presets (`vite`, `recommended`) y las opciones `allowConstantExport` y `allowExportNames`.

---

*En resumen: este plugin avisa cuando un fichero mezcla componentes con otras exportaciones, el motivo silencioso por el que la recarga en caliente recarga la página entera y borra el estado — y la solución es casi siempre mover lo que no es un componente a su propio fichero.*
