# Vite

## ¿Qué es?

Vite es la herramienta de desarrollo y compilación de proyectos *frontend* modernos. Tiene dos papeles: un **servidor de desarrollo** que sirve el código al navegador casi al instante y lo actualiza al guardar, y un **comando de compilación** que empaqueta el proyecto en ficheros estáticos optimizados para producción.

## ¿Por qué existe?

El navegador no ejecuta TypeScript ni JSX, y servir cientos de ficheros sueltos en producción sería lento. Hace falta una herramienta que transforme y empaquete el código (*bundler*). Las de la generación anterior, como Webpack, empaquetaban **todo** el proyecto antes de servir nada en desarrollo: en proyectos grandes, arrancar tardaba decenas de segundos y cada cambio, varios más.

Vite aprovecha que los navegadores modernos entienden módulos ES (`import`/`export`): en desarrollo sirve cada fichero por separado, transformándolo solo cuando el navegador lo pide, y al guardar un cambio actualiza únicamente ese módulo. Para producción sí empaqueta y optimiza.

> Si vienes de .NET: `vite` (desarrollo) es tu `dotnet watch`, que recarga al guardar, y `vite build` es tu `dotnet publish`, que genera lo que se despliega.

## ¿Cuándo y para qué se usa?

En cualquier proyecto con React (u otros frameworks como Vue o Svelte). Es la forma recomendada de crear un proyecto React sin un framework completo encima, y la que usa el catálogo de esta colección:

```bash
pnpm create vite catalogo-web --template react-ts
```

---

## Los tres comandos

Las plantillas los dejan como scripts en `package.json`:

```bash
pnpm dev       # servidor de desarrollo en http://localhost:5173, con recarga al guardar
pnpm build     # compila a dist/: HTML, JS y CSS minificados y con huella en el nombre
pnpm preview   # sirve dist/ en local, para comprobar el resultado de producción
```

Tras `pnpm build`, `dist/` contiene algo así:

```text
dist/index.html
dist/assets/index-B3kL9xQa.js     142.31 kB │ gzip: 45.20 kB
dist/assets/index-Cx7vP2mD.css      8.14 kB │ gzip:  2.31 kB
```

La huella en el nombre (`B3kL9xQa`) cambia cuando cambia el contenido, así que esos ficheros se pueden cachear para siempre en el navegador. En producción **no se usa el servidor de Vite**: se sirven los ficheros de `dist/` con cualquier servidor web, o desde el propio ASP.NET Core en `wwwroot/`.

## `vite.config.ts`

La configuración vive en la raíz del proyecto. La de un *frontend* que habla con una API de ASP.NET Core:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    port: 5173,
    proxy: {
      '/api': { target: 'http://localhost:5000', changeOrigin: true },
    },
  },
})
```

| Opción | Qué hace |
|---|---|
| `plugins` | Amplía Vite: [@vitejs/plugin-react](vitejs-plugin-react.md) para JSX y Fast Refresh, [@tailwindcss/vite](tailwindcss-vite.md) para los estilos |
| `server.proxy` | Reenvía las peticiones a `/api` al *backend* en desarrollo, para usar rutas relativas sin problemas de CORS ([Comunicación entre frontend y backend](../../backend-dotnet/de-wpf-a-web/Comunicacion-Frontend-Backend.md)) |
| `resolve.alias` | Atajos de importación, como `@/` para `src/` |
| `build.outDir` | Carpeta de salida, por ejemplo el `wwwroot` del proyecto de ASP.NET Core |

## Variables de entorno

Vite lee ficheros `.env`, `.env.development`, `.env.production` y sus variantes `.local` (no versionadas). Solo las variables con prefijo `VITE_` llegan al código del navegador:

```bash
# .env.production
VITE_NOMBRE_TIENDA=Catálogo Ejemplo
```

```ts
const titulo = import.meta.env.VITE_NOMBRE_TIENDA
```

Qué pasa al compilar: Vite **sustituye** `import.meta.env.VITE_NOMBRE_TIENDA` por el texto literal en el JavaScript generado. El valor queda escrito en un fichero que descarga cualquiera.

## Recarga en caliente (HMR)

Al guardar un fichero, Vite envía al navegador solo el módulo cambiado y, con el plugin de React, sustituye el componente **sin perder el estado** de la página: un formulario a medio rellenar sigue rellenado. Si el cambio no se puede aplicar en caliente (por ejemplo, en un fichero que exporta algo que no es un componente), recarga la página entera.

---

## Errores frecuentes

- **`import.meta.env.API_URL` es `undefined`**: falta el prefijo `VITE_`, o se añadió el `.env` con el servidor arrancado (hay que reiniciarlo).
- **En producción, las rutas del *frontend* dan `404`** (`/productos/42` al recargar): el servidor web no devuelve `index.html` para rutas que no son ficheros. Hay que configurarlo (en ASP.NET Core, `MapFallbackToFile("index.html")`).
- **Funciona con `pnpm dev` y falla con `pnpm build`**: Vite no comprueba tipos; el `build` suele incluir `tsc --noEmit`, que sí lo hace ([TypeScript](TypeScript.md)).

## Buenas prácticas avanzadas

- **Nunca pongas secretos en variables `VITE_`.** Se escriben literalmente en el JavaScript que descarga el navegador. Una clave de API en `VITE_STRIPE_SECRET` es una clave publicada. Lo secreto vive en el *backend*, y el *frontend* le pide a él lo que necesite.
- **Comprueba el resultado de producción, no solo el de desarrollo.** En desarrollo Vite sirve módulos sueltos y en producción empaqueta con otra herramienta (Rollup o Rolldown, según la versión): hay errores que solo aparecen tras `build`. `pnpm build && pnpm preview` antes de dar algo por terminado.
- **Divide el paquete por rutas.** Con `import()` dinámico (o el *lazy loading* de [TanStack Router](TanStackRouter.md)), cada pantalla se descarga cuando se visita, en lugar de un único fichero enorme. Un panel de administración que casi nadie abre no debería pesar en la primera carga de todos.
- **Vigila el tamaño de lo que añades.** Vite avisa si un fragmento supera los 500 kB. Antes de subir el límite, mira qué ocupa: `rollup-plugin-visualizer` muestra el paquete como un mapa, y suele aparecer una librería entera importada para usar una función.

## Documentación oficial

- [Documentación de Vite](https://es.vite.dev/guide/) — la guía, en español: por qué Vite, la estructura del proyecto, variables de entorno y despliegue de un sitio estático. La [referencia de configuración](https://vite.dev/config/) lista cada opción.

## Recursos didácticos

- [vite.new](https://vite.new/react-ts) — abre un proyecto de Vite con React y TypeScript en el navegador (StackBlitz), sin instalar nada, para probar una configuración.

---

*En resumen: Vite es el `dotnet watch` y el `dotnet publish` del frontend — un servidor de desarrollo que sirve módulos al instante y los recarga en caliente, y una compilación que genera ficheros estáticos optimizados que se despliegan sin Vite.*
