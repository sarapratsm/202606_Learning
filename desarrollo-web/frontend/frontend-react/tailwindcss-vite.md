# @tailwindcss/vite

## ¿Qué es?

Es el plugin oficial que integra [Tailwind CSS](TailwindCSS.md) en [Vite](Vite.md). Se encarga de leer el código del proyecto, detectar qué clases de Tailwind se usan y generar solo ese CSS, tanto en desarrollo como en la compilación de producción.

## ¿Por qué existe?

Tailwind no es una hoja de estilos fija que se descarga entera: genera el CSS a partir de las clases que aparecen en el código. Alguien tiene que ejecutar ese proceso cada vez que cambia un fichero. Hasta la versión 3, se hacía a través de PostCSS, con su fichero de configuración y el de Tailwind coordinados a mano.

Desde la versión 4, el plugin de Vite hace ese trabajo directamente dentro de la cadena de compilación de Vite: menos configuración y compilaciones más rápidas.

> Si vienes de .NET: es como un generador de código (*source generator*) que se engancha al compilador. Se registra una vez y produce su salida en cada compilación sin que lo invoques.

## ¿Cuándo y para qué se usa?

En cualquier proyecto que use Tailwind CSS 4 con Vite. Se configura al crear el proyecto y no se vuelve a tocar.

---

## Instalación y configuración

```bash
pnpm add -D tailwindcss @tailwindcss/vite
```

Se registra en `vite.config.ts`:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

Y el CSS de entrada, importado desde `main.tsx`, solo necesita una línea:

```css
/* src/index.css */
@import "tailwindcss";
```

Con eso, al usar `className="p-4 bg-white"` en un componente, el plugin genera las reglas de `p-4` y `bg-white`. Al guardar un componente con clases nuevas, el navegador recibe el CSS actualizado sin recargar la página.

No hacen falta `tailwind.config.js` ni `postcss.config.js`. La personalización del tema se hace en el mismo CSS con `@theme` ([Tailwind CSS](TailwindCSS.md)).

## Qué ficheros analiza

El plugin detecta automáticamente los ficheros del proyecto en los que buscar clases, ignorando lo que está en `.gitignore` (como `node_modules`) y los ficheros binarios. Si alguna clase vive en un sitio que no detecta (por ejemplo, en una librería de componentes de `node_modules`), se añade la ruta con `@source`:

```css
@import "tailwindcss";
@source "../node_modules/@mi-empresa/componentes";
```

---

## Errores frecuentes

- **No se aplica ningún estilo**: falta importar el CSS de entrada en `main.tsx` (`import './index.css'`), o falta el plugin en `vite.config.ts`.
- **Un proyecto con `postcss.config.js` y `@tailwindcss/postcss` además del plugin**: los dos procesan Tailwind. Con Vite basta el plugin; la variante de PostCSS es para herramientas que no son Vite.
- **Las clases de una librería externa no aparecen**: no está en las rutas que analiza el plugin. Añádela con `@source`.

## Buenas prácticas avanzadas

- **Con Vite, usa el plugin y no la integración por PostCSS.** Las dos funcionan, pero el plugin se integra con el grafo de módulos de Vite y es más rápido en proyectos grandes. La variante PostCSS queda para herramientas sin plugin propio.
- **Mantén un único CSS de entrada.** Varios ficheros con `@import "tailwindcss"` generan el CSS base varias veces. Un solo punto de entrada que importe los demás ficheros CSS propios evita duplicados y problemas de orden.

## Documentación oficial

- [Tailwind CSS: instalación con Vite](https://tailwindcss.com/docs/installation/using-vite) — los pasos de instalación, mantenidos al día con cada versión.
- [Tailwind CSS: detección de clases en el código](https://tailwindcss.com/docs/detecting-classes-in-source-files) — qué ficheros se analizan, cómo se usa `@source` y por qué las clases deben aparecer completas en el código.

---

*En resumen: `@tailwindcss/vite` conecta Tailwind con Vite en una línea de configuración y otra de CSS, y genera en cada compilación solo el CSS de las clases que el proyecto usa.*
