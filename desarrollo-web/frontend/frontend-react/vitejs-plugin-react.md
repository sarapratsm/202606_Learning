# @vitejs/plugin-react

## ¿Qué es?

Es el plugin oficial que conecta [Vite](Vite.md) con [React](React.md). Le enseña a Vite a transformar JSX y activa **Fast Refresh**, la recarga en caliente que actualiza un componente al guardar sin perder el estado de la página.

## ¿Por qué existe?

Vite entiende JavaScript y TypeScript, pero no sabe qué hacer con JSX (`<TarjetaProducto />`) ni cómo sustituir un componente de React en caliente. Esas dos cosas dependen de cómo funciona React por dentro, así que viven en un plugin aparte.

> Si vienes de .NET: es como el SDK de un tipo de proyecto (`Microsoft.NET.Sdk.Web`). No escribes código contra él, pero sin él la herramienta de compilación no sabe tratar los ficheros del proyecto.

## ¿Cuándo y para qué se usa?

En cualquier proyecto que combine Vite y React. La plantilla `react-ts` ya lo trae configurado, y en el día a día no se toca: se nota cuando funciona (al guardar, el cambio aparece sin perder lo escrito en un formulario) y cuando deja de funcionar (la página se recarga entera).

---

## Configuración

Se registra en `vite.config.ts`, y la configuración por defecto cubre casi todos los casos:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

Con eso, los ficheros `.jsx` y `.tsx` se transforman y Fast Refresh queda activo en desarrollo. En la compilación de producción, el plugin solo transforma el JSX; no añade código de ejecución.

## Qué hace con el JSX

El JSX se convierte en llamadas a funciones de React. Este componente:

```tsx
export function TarjetaProducto({ nombre }: { nombre: string }) {
  return <h3 className="titulo">{nombre}</h3>
}
```

se compila, en esencia, a:

```js
import { jsx } from 'react/jsx-runtime'
export function TarjetaProducto({ nombre }) {
  return jsx('h3', { className: 'titulo', children: nombre })
}
```

Por eso no hace falta escribir `import React from 'react'` en cada fichero (la «transformación automática de JSX», por defecto desde React 17): el plugin añade el `import` necesario.

## Fast Refresh

Al guardar un fichero que solo exporta componentes, el plugin sustituye esos componentes en la página y React los vuelve a pintar **conservando su estado** (`useState`). Si el fichero exporta además otras cosas (una constante, una función normal), Fast Refresh no puede garantizar que el cambio sea seguro y recarga la página entera.

Esa regla es la que comprueba [eslint-plugin-react-refresh](eslint-plugin-react-refresh.md): avisa cuando un fichero mezcla componentes con otras exportaciones.

## Variantes y opciones

| Paquete u opción | Cuándo |
|---|---|
| `@vitejs/plugin-react` (este) | Por defecto. Usa Babel cuando se le pasan plugins de Babel; si no, la transformación rápida de Vite |
| `@vitejs/plugin-react-swc` | Proyectos grandes que quieren compilar más rápido con SWC (un compilador escrito en Rust) y no necesitan plugins de Babel |
| `react({ babel: { plugins: [...] } })` | Para plugins de Babel concretos, como el React Compiler (`babel-plugin-react-compiler`) |

---

## Errores frecuentes

- **Al guardar, la página se recarga entera en lugar de actualizarse**: el fichero exporta algo que no es un componente, o un componente anónimo (`export default () => ...`). Ponle nombre y separa las otras exportaciones.
- **El estado se pierde en un componente concreto**: Fast Refresh reinicia el estado si cambian los *hooks* de ese componente (se añade o quita un `useState`). Es intencionado.

## Buenas prácticas avanzadas

- **No añadas plugins de Babel si no los necesitas.** Sin plugins, la transformación la hace el compilador rápido de Vite; con cualquier plugin de Babel, todos los ficheros pasan además por Babel, que es más lento. En proyectos grandes la diferencia en el arranque y en cada guardado se nota.
- **Exporta componentes con nombre, uno por fichero cuando sea posible.** Además de que Fast Refresh funcione, los nombres aparecen en las herramientas de desarrollo y en las trazas de error, donde un `Anonymous` no ayuda a nadie.

## Documentación oficial

- [Repositorio de `@vitejs/plugin-react`](https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-react) — el README lista las opciones (`include`, `exclude`, `babel`, `jsxImportSource`) y las diferencias con la variante SWC.

---

*En resumen: `@vitejs/plugin-react` es la pieza que hace que Vite entienda React — transforma el JSX y mantiene el estado al recargar en caliente — y en el día a día solo se nota cuando un fichero mezcla componentes con otras exportaciones.*
