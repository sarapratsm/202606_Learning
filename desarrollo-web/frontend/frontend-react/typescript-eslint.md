# typescript-eslint

## ¿Qué es?

typescript-eslint es el proyecto que permite a [ESLint](ESLint.md) entender TypeScript. Aporta un *parser* que lee la sintaxis de TypeScript (tipos, interfaces, genéricos) y un conjunto de reglas específicas, algunas de las cuales usan la información de tipos del proyecto para detectar errores que el compilador deja pasar.

## ¿Por qué existe?

ESLint nació para JavaScript: sin ayuda, no sabe leer `interface Producto { ... }` ni `precio as number`. Además, hay errores que compilan sin problema en TypeScript y son casi siempre un fallo: una promesa que nadie espera, un `any` que desactiva la comprobación de tipos, una condición que siempre es verdadera según los tipos.

typescript-eslint resuelve las dos cosas: hace que ESLint lea TypeScript y añade reglas que aprovechan los tipos.

> Si vienes de .NET: es la diferencia entre el compilador de C# y los analizadores de Roslyn como `CA2012` (usar `ValueTask` correctamente) o `CS4014` (llamada asíncrona sin `await`). El compilador acepta el código; el analizador avisa de que probablemente no hace lo que crees.

## ¿Cuándo y para qué se usa?

En cualquier proyecto React escrito en TypeScript, como parte de la configuración de ESLint. La plantilla de [Vite](Vite.md) lo incluye con el preset `recommended`.

---

## Configuración

```bash
pnpm add -D typescript-eslint
```

```js
// eslint.config.js
import js from "@eslint/js";
import tseslint from "typescript-eslint";
import { defineConfig } from "eslint/config";

export default defineConfig([
  {
    files: ["**/*.{ts,tsx}"],
    extends: [js.configs.recommended, tseslint.configs.recommended],
  },
]);
```

El preset configura el *parser* de TypeScript para esos ficheros, activa las reglas recomendadas y desactiva las de [@eslint/js](eslint-js.md) que el compilador de TypeScript ya cubre mejor.

## Los presets

| Preset | Qué añade | Necesita información de tipos |
|---|---|---|
| `recommended` | Errores probables sin coste extra (`no-explicit-any`, `no-unused-vars` que entiende tipos) | No |
| `strict` | Lo anterior más reglas más exigentes | No |
| `stylistic` | Convenciones de estilo propias de TypeScript | No |
| `recommendedTypeChecked` | Lo de `recommended` más reglas que consultan los tipos | **Sí** |
| `strictTypeChecked` | La combinación más exigente | **Sí** |

## Reglas con información de tipos: las más valiosas

Las reglas que consultan los tipos detectan errores que ni el compilador ni el ESLint normal ven. El caso más típico, una promesa sin esperar:

```ts
async function guardarProducto(entrada: CrearProductoDto) { /* ... */ }

function alPulsarGuardar() {
  guardarProducto(entrada);   // @typescript-eslint/no-floating-promises
  cerrarFormulario();
}
```

Compila sin problemas, pero el formulario se cierra antes de saber si el guardado ha funcionado, y si falla, el error se pierde. La regla obliga a esperar la promesa (`await`), a gestionar su error (`.catch`) o a marcarla explícitamente como ignorada (`void guardarProducto(entrada)`).

Para activarlas, ESLint necesita leer el proyecto de TypeScript:

```js
export default defineConfig([
  {
    files: ["**/*.{ts,tsx}"],
    extends: [js.configs.recommended, tseslint.configs.recommendedTypeChecked],
    languageOptions: {
      parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname },
    },
  },
]);
```

Otras reglas de este grupo que atrapan errores reales: `no-misused-promises` (pasar una función `async` donde se espera una normal, como en un `onClick` de un formulario), `await-thenable` (esperar algo que no es una promesa) y `no-unnecessary-condition` (comprobaciones que según los tipos nunca pueden fallar).

---

## Errores frecuentes

- **`Parsing error: Cannot read file 'tsconfig.json'`**: las reglas con tipos no encuentran el proyecto. Revisa `tsconfigRootDir`, o que el fichero analizado esté incluido en algún `tsconfig`.
- **ESLint tarda mucho más tras activar `recommendedTypeChecked`**: es lo esperado, porque construye el programa TypeScript completo. Ver la última buena práctica.
- **Avisos de `no-unused-vars` en parámetros obligatorios**: se configura la regla para ignorar los que empiezan por guion bajo (`argsIgnorePattern: "^_"`).

## Buenas prácticas avanzadas

- **Activa las reglas con información de tipos en el código de la aplicación.** `no-floating-promises` y `no-misused-promises` atrapan una de las fuentes de errores más difíciles de diagnosticar en *frontend*: operaciones asíncronas cuyo fallo desaparece en silencio. Su coste en tiempo de análisis compensa con creces.
- **Prohíbe `any` y ofrece `unknown` como alternativa.** `no-explicit-any` en `error` obliga a pensar el tipo; cuando de verdad no se conoce, `unknown` fuerza a comprobarlo antes de usarlo. Un `any` aceptado sin más es un agujero por el que se escapa toda la comprobación de tipos.
- **Excluye de las reglas con tipos los ficheros que no están en el proyecto.** Ficheros de configuración como `vite.config.ts` o `eslint.config.js` a menudo no están en el `tsconfig` de la aplicación. Un bloque que les desactive las reglas con tipos (`tseslint.configs.disableTypeChecked`) evita errores de *parsing* y tiempos de análisis inútiles.

## Documentación oficial

- [Documentación de typescript-eslint](https://typescript-eslint.io/getting-started) — la configuración paso a paso, la tabla de presets y la página de [linting con información de tipos](https://typescript-eslint.io/getting-started/typed-linting) con su impacto en el rendimiento.
- [Lista de reglas](https://typescript-eslint.io/rules/) — cada regla con su motivación y ejemplos de código correcto e incorrecto; el icono 💭 marca las que necesitan tipos.

---

*En resumen: typescript-eslint hace que ESLint lea TypeScript y añade reglas que usan los tipos del proyecto para atrapar errores que compilan — como las promesas que nadie espera —, el tipo de fallo que más cuesta encontrar después.*
