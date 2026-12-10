# shadcn/ui

## ¿Qué es?

shadcn/ui es una colección de componentes de interfaz para React (botones, diálogos, formularios, tablas, menús) construidos sobre [Radix UI](RadixUI.md) y estilados con [Tailwind CSS](TailwindCSS.md). No se instala como dependencia: una herramienta de línea de comandos **copia el código fuente** de cada componente en el proyecto, donde pasa a ser código propio.

## ¿Por qué existe?

Las librerías de componentes tradicionales se instalan como paquete: rápidas de empezar, pero personalizarlas es pelear contra sus estilos, y cuando un componente no hace exactamente lo que hace falta, no hay forma limpia de cambiarlo. Construirlos desde cero, en cambio, obliga a resolver de nuevo la accesibilidad y el diseño de cada uno.

shadcn/ui toma un camino intermedio: da un punto de partida bien hecho (accesible gracias a Radix, coherente gracias a Tailwind) y lo entrega como código que se puede leer y modificar.

> Si vienes de .NET: es como generar código con `dotnet new` o con el *scaffolding* de Visual Studio en lugar de referenciar un paquete NuGet. El resultado es tuyo: lo editas, lo versionas y no se actualiza solo.

## ¿Cuándo y para qué se usa?

Como base visual de aplicaciones React que necesitan una interfaz coherente sin diseñar cada componente: paneles de administración, formularios, el catálogo de productos de esta colección. Los componentes quedan en `src/components/ui/` y se usan desde las pantallas como cualquier componente propio.

---

## Iniciar y añadir componentes

En un proyecto de [Vite](Vite.md) con Tailwind ya configurado:

```bash
pnpm dlx shadcn@latest init           # crea components.json, la función cn y las variables del tema
pnpm dlx shadcn@latest add button dialog input
```

Qué hace `add button`: crea `src/components/ui/button.tsx` con el código del componente e instala sus dependencias (Radix, [class-variance-authority](class-variance-authority.md)). A partir de ahí, el fichero es del proyecto:

```tsx
import { Button } from "@/components/ui/button";

<Button>Guardar</Button>
<Button variant="destructive" size="sm">Borrar</Button>
<Button variant="outline">Cancelar</Button>
```

`init` también crea `src/lib/utils.ts` con la función `cn` ([tailwind-merge](tailwind-merge.md) + [clsx](clsx.md)), que todos los componentes usan para combinar sus clases con las que reciben.

## Qué hay dentro de un componente

Abrir el fichero generado es la mejor forma de entender shadcn/ui. Un botón es, en esencia:

```tsx
const buttonVariants = cva("inline-flex items-center justify-center rounded-md text-sm font-medium ...", {
  variants: {
    variant: {
      default: "bg-primary text-primary-foreground hover:bg-primary/90",
      destructive: "bg-destructive text-white hover:bg-destructive/90",
      outline: "border bg-background hover:bg-accent",
    },
    size: { default: "h-9 px-4", sm: "h-8 px-3", lg: "h-10 px-6" },
  },
  defaultVariants: { variant: "default", size: "default" },
});

function Button({ className, variant, size, asChild = false, ...props }: ButtonProps) {
  const Comp = asChild ? Slot : "button";
  return <Comp className={cn(buttonVariants({ variant, size }), className)} {...props} />;
}
```

Todas las piezas de esta colección aparecen juntas: variantes con CVA, clases de Tailwind, `cn` para que el `className` de fuera gane, y `asChild` de Radix para que el botón pueda renderizarse como un enlace.

## El tema: variables CSS

Los colores no están escritos en los componentes: usan nombres semánticos (`bg-primary`, `text-muted-foreground`, `border-destructive`) que apuntan a variables CSS definidas en el fichero de estilos:

```css
:root {
  --primary: oklch(0.45 0.2 260);
  --primary-foreground: oklch(0.98 0 0);
  --destructive: oklch(0.58 0.22 27);
}
.dark {
  --primary: oklch(0.7 0.15 260);
}
```

Cambiar la identidad visual de toda la aplicación es cambiar esas variables. Y el modo oscuro es otro juego de valores bajo la clase `.dark`, sin tocar ningún componente.

## Componentes compuestos: el formulario

Algunos «componentes» de shadcn/ui son en realidad patrones que combinan varias librerías. El de formularios integra React Hook Form (estado y envío del formulario) con un esquema de validación (habitualmente Zod) y muestra los errores junto a cada campo con los estilos del tema. Al añadirlo, conviene leer su código para saber qué hace cada librería.

---

## Errores frecuentes

- **`Cannot find module '@/components/ui/button'`**: falta el alias `@` en `tsconfig.json` y en `vite.config.ts`. La guía de instalación para Vite indica cómo configurarlo.
- **Los componentes salen sin estilos**: el CSS con las variables del tema no se importa, o Tailwind no está configurado.
- **Un componente actualizado con `add` pisa cambios propios**: la CLI sobrescribe el fichero. Revisa el *diff* antes de aceptarlo.

## Buenas prácticas avanzadas

- **Personaliza en el componente, no desde fuera.** Si todos los botones del proyecto deben tener otra forma, se cambia `button.tsx`; esa es la ventaja de tener el código. Repartir `className` correctores por cada uso reconstruye el problema de las librerías cerradas.
- **Trata `components/ui/` como código de terceros que mantienes tú.** No se actualiza solo: anota qué componentes se han modificado y por qué, para poder comparar con versiones nuevas de shadcn/ui sin perder los cambios propios.
- **Usa los colores semánticos del tema, nunca valores directos.** Un `bg-blue-600` dentro de un componente no cambia con el tema ni con el modo oscuro. Si falta un color semántico, añade la variable al tema.
- **No añadas todos los componentes por si acaso.** Cada componente añade código y dependencias que hay que mantener. Se añaden cuando hacen falta, uno a uno.

## Documentación oficial

- [Documentación de shadcn/ui](https://ui.shadcn.com/docs) — la instalación para Vite, la lista de componentes con su código y ejemplos, y la página de *theming* con todas las variables del tema.

## Recursos didácticos

- [Bloques de shadcn/ui](https://ui.shadcn.com/blocks) — pantallas completas (paneles, formularios de inicio de sesión, tablas) construidas con los componentes, para ver cómo se combinan en una interfaz real.

---

*En resumen: shadcn/ui entrega componentes accesibles y coherentes como código propio — Radix para el comportamiento, Tailwind y CVA para el aspecto, variables CSS para el tema — y la regla es personalizarlos en su fichero, no desde fuera.*
