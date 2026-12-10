# Lucide React

## ¿Qué es?

Lucide React es una librería de iconos SVG distribuidos como componentes de [React](React.md): se importa el icono por su nombre y se usa como cualquier otro componente, con su tamaño, color y grosor de trazo configurables. Es el conjunto de iconos que usa por defecto [shadcn/ui](shadcn-ui.md).

## ¿Por qué existe?

Una interfaz necesita iconos en todas partes: botones de acción, estados, navegación. Las alternativas clásicas tienen inconvenientes: descargar ficheros SVG sueltos y mantenerlos a mano, o cargar una fuente de iconos entera (como las antiguas fuentes de Font Awesome) aunque solo se usen diez, con su peso y sus problemas de accesibilidad.

Lucide da un conjunto amplio y coherente (todos con el mismo estilo de trazo) donde cada icono es un componente independiente: el paquete final solo incluye los que se importan.

> Si vienes de WPF: es como tener una librería de `Path` con geometrías ya hechas, todas con el mismo estilo, que se colocan como un control más y heredan el color del texto.

## ¿Cuándo y para qué se usa?

En la capa de componentes de cualquier aplicación React: el icono de la papelera en el botón de borrar un producto, la lupa del buscador, el carrito de la cabecera, las flechas de la paginación.

---

## Uso

```bash
pnpm add lucide-react
```

Cada icono se importa por su nombre en *PascalCase*, el mismo que aparece en el buscador de [lucide.dev](https://lucide.dev/icons):

```tsx
import { Search, ShoppingCart, Trash2 } from "lucide-react";

function Cabecera({ articulos }: { articulos: number }) {
  return (
    <header className="flex items-center gap-4">
      <Search className="size-5 text-gray-500" aria-hidden="true" />
      <button aria-label={`Carrito, ${articulos} artículos`}>
        <ShoppingCart className="size-6" />
      </button>
    </header>
  );
}
```

Qué genera: un `<svg>` en línea por icono, con `stroke="currentColor"`, de modo que **toma el color del texto** que lo rodea. Por eso con [Tailwind CSS](TailwindCSS.md) se controla con las mismas clases que el texto (`text-red-600`, `size-5`).

| Prop | Por defecto | Para qué |
|---|---|---|
| `size` | `24` | Ancho y alto en píxeles (o usar `className="size-5"`) |
| `color` | `currentColor` | Color del trazo; normalmente se deja heredar |
| `strokeWidth` | `2` | Grosor del trazo |
| `absoluteStrokeWidth` | `false` | Mantiene el grosor visual al cambiar el tamaño |

## Iconos con texto: botones

El caso más común: un icono acompañando al texto de un botón.

```tsx
<Button variant="destructive" size="sm">
  <Trash2 aria-hidden="true" />
  Borrar
</Button>
```

Cuando hay texto, el icono es decoración y se marca con `aria-hidden="true"` para que el lector de pantalla no lo anuncie. Cuando el botón **solo** tiene el icono, el botón necesita un nombre accesible con `aria-label`; si no, se anuncia como «botón» sin más.

---

## Errores frecuentes

- **`Module has no exported member 'Trash'`**: el nombre no coincide. Los iconos se renombran a veces entre versiones; el buscador de lucide.dev muestra el nombre actual y los alias.
- **El icono no cambia de color con `fill`**: los iconos de Lucide son de trazo, no de relleno. El color se cambia con el color del texto o la prop `color`.

## Buenas prácticas avanzadas

- **Importa los iconos uno a uno, nunca el paquete entero.** `import { Trash2 } from "lucide-react"` permite que el empaquetador elimine los más de mil iconos no usados. Un `import * as Iconos` o cargar iconos por nombre dinámico (`Iconos[nombre]`) mete el conjunto completo en el paquete final.
- **Decide qué icono es decoración y cuál transmite información.** Un icono junto a un texto que dice lo mismo es decorativo (`aria-hidden`); un icono solo, o uno que indica un estado que no está escrito (un aviso de stock bajo), necesita texto alternativo. Es la diferencia más común entre una interfaz accesible y una que no lo es.
- **Mantén un único conjunto de iconos en el proyecto.** Mezclar Lucide con iconos de otra librería produce trazos, grosores y proporciones distintos que se notan aunque no se sepa decir por qué. Si falta un icono, Lucide acepta iconos propios con el mismo estilo (`createLucideIcon`).

## Documentación oficial

- [Documentación de Lucide para React](https://lucide.dev/guide/packages/lucide-react) — instalación, props y cómo crear iconos propios. El [buscador de iconos](https://lucide.dev/icons) muestra el nombre exacto de cada componente.

---

*En resumen: Lucide React da iconos coherentes como componentes que heredan el color del texto y solo pesan si se importan; lo que hay que cuidar es importarlos uno a uno y darles texto accesible cuando transmiten algo.*
