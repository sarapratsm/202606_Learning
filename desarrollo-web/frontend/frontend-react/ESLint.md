# ESLint

## ¿Qué es?

ESLint es una herramienta de **análisis estático** para JavaScript y TypeScript: lee el código sin ejecutarlo y avisa de errores probables, malas prácticas e incumplimientos de las convenciones del equipo. Muchos de sus avisos se pueden corregir automáticamente.

## ¿Por qué existe?

JavaScript no tiene un compilador que rechace código sospechoso: una variable que no se usa, una comparación que siempre es falsa o una promesa que nadie espera solo dan la cara al ejecutar, o nunca. TypeScript cubre los errores de tipos, pero no los de patrones: código que compila y es casi seguro un error.

ESLint añade esa capa de revisión automática, configurable por proyecto.

> Si vienes de .NET: ESLint es el equivalente a los analizadores de Roslyn (las advertencias `CA` y `IDE`) junto con un `.editorconfig` que fija su severidad. Detecta patrones problemáticos más allá de lo que comprueba el compilador.

## ¿Cuándo y para qué se usa?

En cualquier proyecto *frontend*, en tres momentos: en el editor, que subraya los problemas mientras se escribe; antes de cada *commit* o en el script `lint`; y en la integración continua, donde un error de ESLint impide fusionar el cambio. La plantilla de React con [Vite](Vite.md) lo trae configurado.

---

## La configuración: `eslint.config.js`

Desde ESLint 9, la configuración es un único fichero JavaScript (*flat config*) que exporta una lista de bloques. Cada bloque dice a qué ficheros se aplica y qué reglas activa. La que genera la plantilla `react-ts` de Vite:

```js
// eslint.config.js
import js from "@eslint/js";
import globals from "globals";
import reactHooks from "eslint-plugin-react-hooks";
import reactRefresh from "eslint-plugin-react-refresh";
import tseslint from "typescript-eslint";
import { defineConfig, globalIgnores } from "eslint/config";

export default defineConfig([
  globalIgnores(["dist"]),
  {
    files: ["**/*.{ts,tsx}"],
    extends: [
      js.configs.recommended,                  // reglas base de JavaScript
      tseslint.configs.recommended,            // reglas de TypeScript
      reactHooks.configs["recommended-latest"],// reglas de los hooks de React
      reactRefresh.configs.vite,               // compatibilidad con Fast Refresh
    ],
    languageOptions: { ecmaVersion: 2020, globals: globals.browser },
  },
]);
```

Cada pieza de `extends` es un paquete con su propia ficha en esta colección: [@eslint/js](eslint-js.md), [typescript-eslint](typescript-eslint.md), [eslint-plugin-react-hooks](eslint-plugin-react-hooks.md) y [eslint-plugin-react-refresh](eslint-plugin-react-refresh.md). `globals.browser` le dice a ESLint que `window` o `document` existen y no son variables sin declarar.

Si un proyecto tiene un `.eslintrc.json` en lugar de `eslint.config.js`, usa el formato antiguo (anterior a ESLint 9). Las ideas son las mismas, pero la sintaxis no es compatible.

## Ejecutarlo

```bash
pnpm lint                 # el script del proyecto, normalmente "eslint ."
pnpm eslint src --fix     # corrige automáticamente lo que pueda
```

Una salida típica:

```text
src/components/ListaProductos.tsx
   4:10  error    'useMemo' is defined but never used                  @typescript-eslint/no-unused-vars
  18:5   warning  React Hook useEffect has a missing dependency: 'id'  react-hooks/exhaustive-deps

✖ 2 problems (1 error, 1 warning)
```

Cada aviso indica fichero, línea, columna, severidad, mensaje y el **nombre de la regla**, que es lo que se busca en la documentación para entender por qué existe.

## Severidad y ajustes de reglas

Cada regla puede estar en `"off"`, `"warn"` (avisa, no hace fallar el comando) o `"error"` (el comando termina con código de error y la integración continua falla). Un bloque posterior sobrescribe a los anteriores, lo que permite ajustar por tipo de fichero:

```js
export default defineConfig([
  // ...la configuración anterior...
  {
    rules: { "no-console": ["warn", { allow: ["warn", "error"] }] },
  },
  {
    files: ["**/*.test.{ts,tsx}"],
    rules: { "@typescript-eslint/no-explicit-any": "off" },   // más permisivo en las pruebas
  },
]);
```

Para una excepción puntual hay comentarios de desactivación, que deberían llevar el motivo:

```ts
// eslint-disable-next-line react-hooks/exhaustive-deps -- solo debe ejecutarse al montar
```

## ESLint no es un formateador

ESLint detecta **problemas**; el **formato** (sangría, comillas, saltos de línea) es trabajo de un formateador como Prettier. Las dos herramientas conviven: Prettier formatea al guardar y ESLint revisa. Las reglas de estilo que chocarían con Prettier se desactivan (con `eslint-config-prettier`) para que no se peleen.

---

## Errores frecuentes

- **`'React' must be in scope when using JSX`** o reglas de un proyecto antiguo: configuración heredada del formato anterior a ESLint 9 o de React anterior a la 17.
- **El editor no muestra avisos pero el comando sí**: falta la extensión de ESLint en el editor, o el editor usa otra versión de ESLint que la del proyecto.
- **`Parsing error: Unexpected token` en un `.tsx`**: el bloque que cubre esos ficheros no incluye el *parser* de TypeScript (lo aporta `tseslint.configs.recommended`).

## Buenas prácticas avanzadas

- **Avisos o errores, pero nunca cientos de avisos ignorados.** Una salida con 300 *warnings* que nadie mira entrena al equipo a no leerla, y el aviso importante se pierde entre el ruido. Las reglas que importan, en `error`; las que no, desactivadas. El número de avisos debería ser cero.
- **Exige el motivo en cada desactivación.** Con `linterOptions: { reportUnusedDisableDirectives: "error" }` ESLint avisa de los `eslint-disable` que ya no hacen falta; y la convención de añadir `-- motivo` hace que una revisión de código pueda juzgar si la excepción tiene sentido.
- **Ejecuta ESLint solo sobre lo que cambia antes del *commit*.** Con `lint-staged` y un gancho de git, cada *commit* revisa únicamente sus ficheros en segundos. La revisión completa se reserva para la integración continua.
- **Activa las reglas con información de tipos donde compense.** Las reglas más valiosas de typescript-eslint (promesas sin esperar, `await` innecesarios) necesitan leer el proyecto TypeScript entero y son más lentas. Merece la pena para el código de la aplicación; en ficheros de configuración, no.

## Documentación oficial

- [Documentación de ESLint](https://eslint.org/docs/latest/use/getting-started) — la guía de configuración (*flat config*), la referencia de cada regla integrada y la guía de migración desde `.eslintrc`.

## Recursos didácticos

- [ESLint Config Inspector](https://eslint.org/docs/latest/use/configure/debug#use-the-config-inspector) — `pnpm eslint --inspect-config` abre en el navegador una vista de qué reglas se aplican a cada fichero y de dónde viene cada una. Resuelve en un minuto el «¿por qué me sale este aviso?».

---

*En resumen: ESLint es el analizador estático del frontend — los analizadores de Roslyn del mundo JavaScript —, configurado en un único fichero que combina presets de reglas, y útil solo si sus avisos se mantienen a cero para que el importante no se pierda.*
