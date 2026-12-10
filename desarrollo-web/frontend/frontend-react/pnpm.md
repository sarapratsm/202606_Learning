# pnpm

## ¿Qué es?

pnpm es un gestor de paquetes para proyectos JavaScript y TypeScript, alternativo a npm y Yarn. Instala las dependencias declaradas en `package.json`, ejecuta los scripts del proyecto y fija las versiones exactas en un fichero de bloqueo, siendo más rápido y gastando mucho menos disco que npm.

## ¿Por qué existe?

npm, el gestor que viene con Node.js, copia todas las dependencias de cada proyecto en su propia carpeta `node_modules`. Con tres proyectos que usan React, hay tres copias de React en el disco, y cada instalación las vuelve a copiar.

pnpm guarda cada versión de cada paquete **una sola vez** en un almacén global y la enlaza desde los proyectos. Además organiza `node_modules` de forma estricta: un proyecto solo puede importar lo que declara en su `package.json`, no las dependencias de sus dependencias.

> Si vienes de .NET: es como la caché global de NuGet (`~/.nuget/packages`), que guarda cada paquete una vez y la comparten todos los proyectos. npm, en cambio, se parece a copiar los binarios dentro de cada proyecto.

## ¿Cuándo y para qué se usa?

En cualquier proyecto *frontend*: al clonar el repositorio se ejecuta `pnpm install` para traer React, las librerías de interfaz y las herramientas de compilación, y después los scripts del proyecto (`pnpm dev`, `pnpm build`, `pnpm test`) en local y en la integración continua.

---

## Instalación

pnpm se activa con **Corepack**, que viene con Node.js y respeta la versión que fije el proyecto:

```bash
corepack enable
pnpm --version
```

Si el `package.json` declara `"packageManager": "pnpm@10.x.y"`, Corepack usa exactamente esa versión: todo el equipo y la integración continua trabajan con el mismo pnpm sin instalarlo a mano.

## `package.json`: el `.csproj` del frontend

`package.json` declara las dependencias y los comandos del proyecto, igual que un `.csproj` declara paquetes y destinos:

```json
{
  "name": "catalogo-web",
  "packageManager": "pnpm@10.12.1",
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "test": "vitest",
    "lint": "eslint ."
  },
  "dependencies": {
    "react": "^19.1.0",
    "react-dom": "^19.1.0"
  },
  "devDependencies": {
    "typescript": "~5.8.3",
    "vite": "^7.0.0"
  }
}
```

| Campo | Qué contiene | Equivalente en .NET |
|---|---|---|
| `dependencies` | Lo que necesita la aplicación para ejecutarse | `PackageReference` normales |
| `devDependencies` | Herramientas de desarrollo: compilador, linter, tests | `PrivateAssets="all"` en analizadores |
| `scripts` | Comandos con nombre | *Targets* de MSBuild, o un `Makefile` |

Los símbolos delante de la versión son rangos: `^19.1.0` acepta cualquier `19.x.y` igual o superior; `~5.8.3` solo parches `5.8.x`. Las versiones exactas que se instalaron quedan en el fichero de bloqueo.

## Los comandos del día a día

```bash
pnpm install                  # instala lo que dice package.json y pnpm-lock.yaml
pnpm add @tanstack/react-query        # añade una dependencia
pnpm add -D vitest            # añade una dependencia de desarrollo
pnpm remove zustand           # la quita
pnpm dev                      # ejecuta el script "dev"
pnpm outdated                 # lista lo que tiene versiones nuevas
pnpm dlx create-vite@latest   # ejecuta un paquete sin instalarlo (como npx)
```

`pnpm dev` es atajo de `pnpm run dev`: cualquier script de `package.json` se ejecuta por su nombre.

## El fichero de bloqueo

`pnpm-lock.yaml` registra la versión exacta de cada paquete instalado, incluidas las dependencias de las dependencias. Se **versiona en git**, y garantiza que todo el equipo y la integración continua instalen lo mismo.

En la integración continua se instala sin permitir que el fichero cambie:

```bash
pnpm install --frozen-lockfile
```

Si `package.json` y el fichero de bloqueo no coinciden (alguien añadió una dependencia sin instalar), el comando falla en lugar de instalar versiones distintas de las probadas. En CI, pnpm lo activa por defecto.

## `node_modules` estricto

La diferencia de pnpm que más se nota al migrar desde npm: si el código importa un paquete que no está en su `package.json` (porque llegaba como dependencia de otro), con npm funciona por casualidad y con pnpm falla:

```text
Error: Cannot find module 'scheduler'
```

No es un error de pnpm: es una dependencia no declarada que con npm habría roto el día que el paquete intermedio dejara de incluirla. La solución es declararla con `pnpm add`.

---

## Errores frecuentes

- **`ERR_PNPM_OUTDATED_LOCKFILE` en la integración continua**: se cambió `package.json` sin ejecutar `pnpm install` y versionar el fichero de bloqueo resultante.
- **`Cannot find module`** tras migrar desde npm: una dependencia que se usaba sin declarar (ver arriba).
- **Dos ficheros de bloqueo** (`package-lock.json` y `pnpm-lock.yaml`): alguien instaló con npm. Borra el de npm y usa un solo gestor; `packageManager` en `package.json` ayuda a que no se repita.

## Buenas prácticas avanzadas

- **Fija la versión de pnpm con `packageManager` y Corepack.** Distintas versiones de pnpm pueden generar ficheros de bloqueo distintos, y las diferencias aparecen como cambios fantasma en cada *pull request*. Una versión fijada lo evita.
- **Revisa el fichero de bloqueo en las revisiones de código.** Un `pnpm-lock.yaml` que cambia cientos de líneas en un *pull request* que solo añadía una librería pequeña indica una actualización en cascada que nadie pidió. Es también donde aparece una dependencia nueva con nombre sospechoso.
- **Controla qué paquetes ejecutan scripts al instalarse.** Algunos paquetes ejecutan código en `postinstall`, que es una vía conocida de ataques a la cadena de suministro. Las versiones recientes de pnpm no los ejecutan salvo que se aprueben (`pnpm approve-builds`); no apruebes en bloque sin mirar.
- **Separa bien `dependencies` y `devDependencies`.** En una aplicación que se compila con Vite la diferencia afecta poco al resultado, pero en una librería que se publica o en una imagen de Docker que instala solo producción (`pnpm install --prod`), una herramienta mal clasificada infla el resultado o lo rompe.

## Documentación oficial

- [Documentación de pnpm](https://pnpm.io/es/motivation) — la sección «Motivación» explica el almacén y el `node_modules` estricto; la referencia de la CLI lista cada comando con sus opciones.
- [Node.js: Corepack](https://nodejs.org/api/corepack.html) — cómo fija Corepack la versión del gestor de paquetes por proyecto.

## Recursos didácticos

- [Comparativa de rendimiento de gestores de paquetes](https://pnpm.io/benchmarks) — tiempos de instalación de npm, Yarn y pnpm en distintos escenarios (con caché, sin caché, con fichero de bloqueo).

---

*En resumen: pnpm instala y gestiona las librerías del frontend como NuGet las del backend, guardando cada versión una sola vez y obligando a declarar todo lo que se usa; el fichero de bloqueo, versionado y congelado en CI, es lo que garantiza que todos ejecutan lo mismo.*
