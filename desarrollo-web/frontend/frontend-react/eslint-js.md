# @eslint/js

## ¿Qué es?

`@eslint/js` es el paquete oficial que contiene las **reglas base de ESLint para JavaScript** y el preset `recommended`: el conjunto mínimo de reglas que detectan errores casi seguros en cualquier código JavaScript o TypeScript.

## ¿Por qué existe?

Desde ESLint 9 las reglas integradas y sus configuraciones predefinidas se publican en un paquete aparte del núcleo de [ESLint](ESLint.md). `@eslint/js` es ese paquete: aporta `js.configs.recommended`, que es la base sobre la que se añaden las reglas de TypeScript y de React.

> Si vienes de .NET: es como el conjunto de reglas recomendado de los analizadores de Roslyn que viene activado por defecto, antes de añadir analizadores de terceros.

## ¿Cuándo y para qué se usa?

En la configuración de ESLint de cualquier proyecto JavaScript o TypeScript, como primer elemento de la lista de presets. La plantilla de React con [Vite](Vite.md) ya lo incluye.

---

## Uso

```js
// eslint.config.js
import js from "@eslint/js";
import { defineConfig } from "eslint/config";

export default defineConfig([
  {
    files: ["**/*.{js,jsx,ts,tsx}"],
    extends: [js.configs.recommended],
  },
]);
```

| Configuración | Qué activa |
|---|---|
| `js.configs.recommended` | Las reglas que señalan errores casi seguros, sin opiniones de estilo |
| `js.configs.all` | Todas las reglas integradas; pensado para explorar, no para usarlo tal cual |

## Qué detecta el preset recomendado

Algunas de las reglas incluidas, con el tipo de error que atrapan:

```js
if (producto.precio = 0) { ... }           // no-cond-assign: asignación dentro de una condición
const total = calcular(); const total = 0;  // no-redeclare: variable declarada dos veces
switch (estado) { case "enviado": avisar(); case "entregado": cerrar(); }
                                           // no-fallthrough: un case cae en el siguiente sin break
let productos = []; productos = productos; // no-self-assign: asignación sin efecto
if (typeof precio === "nmber") { ... }     // valid-typeof: comparación con un tipo que no existe
```

Todas son errores que JavaScript ejecuta sin quejarse. Con TypeScript, algunas se solapan con el compilador; por eso [typescript-eslint](typescript-eslint.md) desactiva las que el compilador ya cubre.

---

## Buenas prácticas avanzadas

- **Úsalo como base, no como única configuración, en un proyecto TypeScript.** El preset base no entiende los tipos: reglas como `no-unused-vars` dan falsos avisos con tipos e interfaces. typescript-eslint sustituye esas reglas por sus versiones que sí entienden TypeScript; por eso los dos presets van juntos y en ese orden.
- **No actives `js.configs.all`.** Incluye reglas contradictorias entre sí y de puro estilo, y cada actualización de ESLint añade reglas nuevas que aparecerían de golpe como errores. Parte de `recommended` y activa reglas sueltas cuando haya un motivo.

## Documentación oficial

- [Reglas de ESLint](https://eslint.org/docs/latest/rules/) — la lista de reglas integradas; las marcadas con ✅ son las del preset `recommended`, y cada una explica con ejemplos qué código acepta y cuál no.

---

*En resumen: `@eslint/js` aporta las reglas integradas de ESLint y el preset `recommended`, la base de errores casi seguros sobre la que se añaden las reglas de TypeScript y de React.*
