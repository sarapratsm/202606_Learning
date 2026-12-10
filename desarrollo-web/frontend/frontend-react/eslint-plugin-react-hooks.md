# eslint-plugin-react-hooks

## ¿Qué es?

Es el plugin oficial de [ESLint](ESLint.md) del equipo de React que comprueba que los *hooks* (`useState`, `useEffect` y los propios) se usan según sus reglas. Detecta mientras se escribe los errores que, en ejecución, producen estado perdido, efectos con datos viejos o bucles de pintado.

## ¿Por qué existe?

React identifica cada *hook* de un componente por el **orden** en que se llama en cada pintado ([React](React.md)). Si un `useState` está dentro de un `if`, en un pintado se llama y en el siguiente no, y React asigna el estado al *hook* equivocado. Además, un `useEffect` que usa una variable sin declararla en su lista de dependencias sigue viendo el valor antiguo para siempre.

Ninguno de los dos errores lo detecta TypeScript: el código compila. Este plugin comprueba esas reglas en el análisis estático.

> Si vienes de .NET: es un analizador de Roslyn escrito para una librería concreta, como los que vienen con algunos paquetes NuGet para avisar del mal uso de su API.

## ¿Cuándo y para qué se usa?

En cualquier proyecto React con *hooks*, es decir, en todos los modernos. La plantilla de [Vite](Vite.md) lo incluye en `eslint.config.js`.

---

## Configuración

```js
// eslint.config.js
import reactHooks from "eslint-plugin-react-hooks";

export default defineConfig([
  {
    files: ["**/*.{ts,tsx}"],
    extends: [reactHooks.configs["recommended-latest"]],
  },
]);
```

El nombre exacto del preset ha cambiado entre versiones del plugin (`recommended`, `recommended-latest`, `flat.recommended`); la plantilla de Vite y el README de la versión instalada indican el vigente.

## `rules-of-hooks`: los hooks, siempre al principio y siempre en el mismo orden

```tsx
// MAL: el hook depende de una condición
function DetalleProducto({ producto }: { producto: Producto | null }) {
  if (!producto) return <p>Sin producto</p>;
  const [cantidad, setCantidad] = useState(1);   // error: se llama después de un return condicional
  // ...
}

// BIEN: los hooks primero, las condiciones después
function DetalleProducto({ producto }: { producto: Producto | null }) {
  const [cantidad, setCantidad] = useState(1);
  if (!producto) return <p>Sin producto</p>;
  // ...
}
```

Las reglas que comprueba: los *hooks* se llaman en el nivel superior de un componente o de otro *hook* (nunca dentro de `if`, bucles, funciones anidadas ni después de un `return` anticipado), y solo desde componentes o funciones cuyo nombre empieza por `use`.

## `exhaustive-deps`: las dependencias completas

```tsx
function DetalleProducto({ id }: { id: number }) {
  const [producto, setProducto] = useState<Producto | null>(null);

  useEffect(() => {
    obtener<Producto>(`/api/productos/${id}`).then(setProducto);
  }, []);   // aviso: React Hook useEffect has a missing dependency: 'id'
}
```

Sin `id` en la lista, el efecto se ejecuta solo al montar: al navegar del producto 1 al 2 sin desmontar el componente, se sigue mostrando el 1. Con `[id]`, se vuelve a pedir al cambiar. La regla también propone la corrección automática.

## Reglas basadas en el React Compiler

Las versiones recientes del plugin incorporan reglas que comparten análisis con el React Compiler y detectan otros patrones problemáticos: llamar a un `set...` durante el pintado, leer o escribir `ref.current` mientras se pinta, o modificar props y estado directamente. Aparecen en los presets recomendados aunque el proyecto no use el compilador.

---

## Errores frecuentes

- **Añadir la dependencia que pide la regla provoca un bucle infinito**: la dependencia es un objeto o una función que se crea de nuevo en cada pintado. La solución es moverla dentro del efecto, fuera del componente, o estabilizarla; no desactivar la regla.
- **La regla no detecta un *hook* propio**: su nombre no empieza por `use`.

## Buenas prácticas avanzadas

- **No desactives `exhaustive-deps` para «arreglar» un bucle.** Casi siempre el aviso señala un diseño mejorable: un valor que debería calcularse durante el pintado en lugar de en un efecto, o una función que debería vivir dentro del efecto. Un `eslint-disable` aquí suele esconder un error de datos viejos que aparecerá más tarde.
- **Trata los avisos de dependencias como una pista de que quizá sobra el efecto.** Si la lista de dependencias crece sin control, probablemente el efecto está sincronizando estado con estado. La guía oficial «Quizás no necesites un efecto» describe los casos y sus alternativas; para pedir datos, [TanStack Query](TanStackQuery.md) sustituye al efecto entero.
- **Ponlas en `error`, no en `warn`.** Un incumplimiento de `rules-of-hooks` es un error de ejecución seguro, no una cuestión de estilo. Dejarlo como aviso permite que llegue a la rama principal.

## Documentación oficial

- [react.dev: reglas de los hooks](https://es.react.dev/reference/rules/rules-of-hooks) — las reglas que comprueba el plugin y el porqué de cada una.
- [react.dev: eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks) — la lista de reglas del plugin, incluidas las basadas en el React Compiler, con ejemplos.

---

*En resumen: este plugin comprueba en el editor que los hooks se llaman siempre en el mismo orden y que los efectos declaran todo lo que usan, dos errores que compilan sin problema y que en ejecución producen estado perdido y datos viejos.*
