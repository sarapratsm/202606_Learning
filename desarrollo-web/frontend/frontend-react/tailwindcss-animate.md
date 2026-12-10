# tailwindcss-animate (y tw-animate-css)

## ¿Qué es?

tailwindcss-animate es un plugin de [Tailwind CSS](TailwindCSS.md) que añade clases de utilidad para animaciones de entrada y salida (fundidos, zoom, deslizamientos) directamente en el marcado: `animate-in fade-in`, `slide-in-from-bottom-4`. En proyectos con Tailwind 4, su sustituto es **tw-animate-css**, que ofrece las mismas clases como un fichero CSS en lugar de un plugin.

## ¿Por qué existe?

Una animación en CSS exige definir los `@keyframes` y luego combinar varias propiedades (`animation-name`, `animation-duration`, `animation-fill-mode`...) en una clase propia. Para el caso más común —que un modal aparezca con un fundido y desaparezca igual— es mucho código repetido.

Este paquete encapsula esas animaciones en clases componibles: el tipo de animación, su dirección, su duración y su retardo se eligen con clases independientes, igual que el resto de estilos de Tailwind.

> Si vienes de WPF: es como tener un catálogo de `Storyboard` predefinidos para las animaciones habituales, que se aplican con una propiedad en lugar de declarar cada animación a mano.

## ¿Cuándo y para qué se usa?

Para dar respuesta visual en la interfaz: modales y menús que aparecen y desaparecen, notificaciones que entran desde un lado, tarjetas que surgen al cargar el catálogo. Es la base de las animaciones de los componentes de [shadcn/ui](shadcn-ui.md), que la instala al iniciar un proyecto.

---

## Qué paquete usar según la versión de Tailwind

| Versión de Tailwind | Paquete | Cómo se activa |
|---|---|---|
| 3.x | `tailwindcss-animate` | Como plugin en `tailwind.config.js` |
| 4.x | `tw-animate-css` | Con un `@import` en el CSS |

`tailwindcss-animate` depende del sistema de plugins en JavaScript de Tailwind 3, que la versión 4 sustituyó por configuración en CSS. Por eso shadcn/ui lo marcó como obsoleto en proyectos con Tailwind 4 y pasó a `tw-animate-css`, que mantiene los mismos nombres de clase.

En un proyecto con Tailwind 4:

```bash
pnpm add -D tw-animate-css
```

```css
/* src/index.css */
@import "tailwindcss";
@import "tw-animate-css";
```

En un proyecto antiguo con Tailwind 3, el equivalente es registrar el plugin:

```js
// tailwind.config.js (Tailwind 3)
import animate from "tailwindcss-animate";
export default { plugins: [animate] };
```

## Las clases

Una animación se compone de varias clases: la que la activa (`animate-in` o `animate-out`) y las que describen el efecto.

```tsx
<div className="animate-in fade-in slide-in-from-bottom-4 duration-300">
  Producto añadido al carrito
</div>
```

Qué hace: al aparecer el elemento, pasa de transparente a opaco mientras sube un poco desde abajo, en 300 milisegundos.

| Clase | Efecto |
|---|---|
| `animate-in` / `animate-out` | Activa una animación de entrada o de salida |
| `fade-in` / `fade-out` | Fundido de opacidad |
| `zoom-in-95` / `zoom-out-95` | Escala desde o hasta el 95 % |
| `slide-in-from-top-2`, `slide-in-from-bottom-4`... | Desplazamiento desde un lado (la cifra es la distancia de la escala de espacios) |
| `duration-300`, `delay-150` | Duración y retardo |

## Animaciones de salida con estados

La animación de **salida** es la difícil: si React quita el elemento del DOM, no hay nada que animar. Los componentes de [Radix UI](RadixUI.md) lo resuelven exponiendo el estado en un atributo `data-state` y esperando a que termine la animación antes de desmontar. Las clases se condicionan con el prefijo de atributo de Tailwind:

```tsx
<DialogContent className="data-[state=open]:animate-in data-[state=open]:fade-in-0
                          data-[state=closed]:animate-out data-[state=closed]:fade-out-0">
  ...
</DialogContent>
```

Así trabajan los componentes de shadcn/ui: abrir y cerrar el diálogo dispara la animación correspondiente sin código adicional.

---

## Buenas prácticas avanzadas

- **Respeta `prefers-reduced-motion`.** Hay personas a las que el movimiento en pantalla les provoca mareos. Con el prefijo `motion-safe:` (`motion-safe:animate-in`), la animación solo se aplica si el sistema no pide reducir el movimiento. Es un requisito de [accesibilidad](../accesibilidad-web/README.md), no un detalle.
- **Anima solo opacidad y transformaciones.** Fundidos, escalas y desplazamientos (que es lo que ofrece este paquete) se animan en la GPU sin recalcular la maquetación. Animar `height` o `width` con CSS propio produce saltos.
- **Para animaciones complejas, usa una librería de animación.** Secuencias, gestos, animaciones con física o entre rutas quedan fuera de lo que cubren unas clases; ahí encaja una librería como Motion. Mezclar las dos para el mismo elemento produce conflictos difíciles de depurar.

## Documentación oficial

- [Repositorio de tw-animate-css](https://github.com/Wombosvideo/tw-animate-css) — la lista completa de clases y las diferencias con `tailwindcss-animate`.
- [shadcn/ui: Tailwind v4](https://ui.shadcn.com/docs/tailwind-v4) — el cambio de `tailwindcss-animate` a `tw-animate-css` y cómo actualizar un proyecto existente.

---

*En resumen: estas clases convierten las animaciones de entrada y salida más habituales en utilidades componibles de Tailwind — con `tailwindcss-animate` en Tailwind 3 y `tw-animate-css` en Tailwind 4 —, y combinadas con el `data-state` de Radix animan también la salida de modales y menús.*
