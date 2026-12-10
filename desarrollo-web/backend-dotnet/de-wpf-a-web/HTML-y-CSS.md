# HTML y CSS

## ¿Qué es?

**HTML** es el lenguaje con el que se describe la estructura de una página web: títulos, párrafos, botones, campos de un formulario. **CSS** es el lenguaje con el que se le da aspecto: colores, tamaños, márgenes, posición. El navegador lee ambos y dibuja la interfaz.

## ¿Por qué existe?

En WPF describías la interfaz con **XAML**: un `<Button>`, un `<TextBox>`, un `<StackPanel>`, y le dabas estilo con `Style`, `Setter` y recursos. El navegador no entiende XAML, así que la web tiene su propio par equivalente: HTML para la estructura y CSS para el estilo. Conceptualmente es la misma idea —un lenguaje de marcado declarativo para describir una interfaz—, con otra sintaxis y otro motor que la dibuja.

> Si vienes de WPF: HTML es tu XAML (el árbol de elementos) y CSS es tu hoja de estilos (lo que en WPF repartías entre `Style`, `ResourceDictionary` y propiedades como `Margin` o `Background`).

## ¿Cuándo y para qué se usa?

Toda interfaz web es HTML y CSS, siempre. Da igual si la genera el servidor con Razor, si la pinta un framework de JavaScript o si la produce Blazor: lo que el navegador dibuja al final es HTML con estilos CSS. En el catálogo de esta colección, la ficha de un producto es HTML (el nombre, el precio, el botón) y CSS (que el precio sea grande y el botón destaque).

---

## HTML: un árbol de etiquetas

Igual que en XAML anidabas paneles y controles, en HTML se anidan etiquetas. Cada una abre con `<etiqueta>` y cierra con `</etiqueta>`, y los **atributos** la configuran:

```html
<article class="tarjeta-producto">
  <h2>Teclado mecánico</h2>
  <p class="precio">79,90 €</p>
  <img src="/img/teclado.jpg" alt="Teclado mecánico con retroiluminación" />
  <a href="/productos/1">Ver detalle</a>
</article>
```

Equivalencias rápidas con lo que ya conoces:

| WPF | HTML | Para qué |
|---|---|---|
| `StackPanel`, `Grid`, `Border` | `<div>`, `<section>`, `<article>` | Agrupar y maquetar |
| `TextBlock` | `<p>`, `<span>`, `<h1>`...`<h6>` | Texto |
| `TextBox`, `CheckBox`, `ComboBox` | `<input>`, `<input type="checkbox">`, `<select>` | Entrada de datos |
| `Button` | `<button>` | Acción |
| `Hyperlink` | `<a href="...">` | Navegar |
| `Image` | `<img>` | Imagen |

Las etiquetas tienen **significado** (son *semánticas*): `<h2>` es un título, `<nav>` un menú de navegación, `<button>` un botón. El navegador, los lectores de pantalla y los buscadores usan ese significado, así que elegir la etiqueta correcta no es estética (lo desarrolla [Accesibilidad web](../../frontend/accesibilidad-web/README.md)).

## Formularios: cómo viajan los datos al servidor

El formulario es la pieza de HTML que más usarás al empezar, porque es la forma nativa de enviar datos al servidor sin JavaScript:

```html
<form method="post" action="/productos/nuevo">
  <label for="nombre">Nombre</label>
  <input id="nombre" name="Nombre" required />

  <label for="precio">Precio</label>
  <input id="precio" name="Precio" type="number" step="0.01" min="0" required />

  <button type="submit">Guardar</button>
</form>
```

Qué hace: al pulsar «Guardar», el navegador envía una petición `POST` a `/productos/nuevo` con los campos como pares `Nombre=...&Precio=...`. El atributo `name` es la clave con la que llega cada valor al servidor, y es lo que Razor Pages enlaza con las propiedades de tu clase ([Razor Pages y MVC](Razor-Pages-y-MVC.md)). `required`, `type="number"` y `min` hacen que el navegador avise antes de enviar, pero recuerda que esa validación no protege nada: la que cuenta es la del servidor.

## CSS: reglas que seleccionan elementos

En lugar de poner el estilo elemento a elemento, CSS define **reglas**: un selector que dice a qué elementos se aplica y una lista de propiedades.

```css
/* todos los elementos con class="tarjeta-producto" */
.tarjeta-producto {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 1rem;
}

/* los elementos con class="precio" dentro de una tarjeta */
.tarjeta-producto .precio {
  font-size: 1.5rem;
  font-weight: bold;
}

/* todos los <button> */
button {
  background-color: #2563eb;
  color: white;
}
```

> La clase CSS (`class="tarjeta-producto"`) se parece mucho a aplicar un `Style` con `x:Key` a varios controles: defines el aspecto una vez y lo reutilizas.

Cuando dos reglas aplican propiedades distintas al mismo elemento, gana la **más específica** (un id pesa más que una clase, y una clase más que una etiqueta); a igualdad, la última que aparece. Es lo que se llama *cascada*, y la «C» de CSS.

## Maquetación: Flexbox y Grid

Para colocar elementos en fila, columna o rejilla, CSS tiene dos sistemas que se corresponden con los paneles de WPF:

| CSS | Equivalente en WPF | Para qué |
|---|---|---|
| **Flexbox** (`display: flex`) | `StackPanel`, `DockPanel` | Una dimensión: una fila o una columna |
| **Grid** (`display: grid`) | `Grid` | Dos dimensiones: filas y columnas |

Una rejilla de tarjetas de producto que se adapta sola al ancho de la pantalla:

```css
.listado-productos {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1rem;
}
```

Qué hace: crea tantas columnas de al menos 220 píxeles como quepan, y reparte el espacio sobrante entre ellas. En un móvil sale una columna; en un monitor ancho, cinco o seis, sin escribir una regla por tamaño.

## Dónde va el CSS en un proyecto ASP.NET Core

En un proyecto de Razor Pages, los ficheros estáticos (CSS, imágenes, JavaScript) viven en `wwwroot/` y se enlazan desde la plantilla común `Pages/Shared/_Layout.cshtml`:

```html
<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
```

`asp-append-version` añade a la URL una huella del contenido del fichero, de modo que el navegador descarga la versión nueva cuando cambia y la cachea mientras no cambie.

En proyectos reales es habitual usar un framework de CSS (Bootstrap viene en la plantilla de ASP.NET Core; Tailwind es muy común en proyectos con React) en lugar de escribirlo todo a mano. Entender HTML y CSS «a pelo» sigue siendo la base: sin ella, esas herramientas son magia incomprensible.

---

## Errores frecuentes

- **El estilo «no se aplica».** Otra regla más específica gana. El inspector del navegador (F12 → Elementos → Estilos) muestra qué reglas afectan al elemento y cuál está tachada.
- **Los cambios en el CSS no se ven.** El navegador usa la copia en caché. Recarga forzada (Ctrl+F5) o `asp-append-version` en el enlace.
- **El campo llega vacío al servidor.** Falta el atributo `name` en el `<input>`, o no coincide con la propiedad que espera la página.

## Buenas prácticas avanzadas

- **Usa la etiqueta semántica correcta, no un `<div>` con estilos.** Un `<div onclick="...">` disfrazado de botón *parece* un botón, pero no se puede pulsar con el teclado, no lo anuncian los lectores de pantalla y no envía formularios. `<button>`, `<a>`, `<nav>`, `<form>` y `<label>` traen gratis comportamiento y accesibilidad que tendrías que reimplementar a mano.
- **Entiende la especificidad antes de pelearte con ella.** La reacción refleja ante un estilo que no se aplica es añadir `!important`, que solo escala la guerra. La práctica experta es la contraria: selectores planos (una sola clase), nada de ids para dar estilo y el inspector para ver qué regla gana y por qué.
- **Diseña fluido: la web no tiene tamaño de ventana.** En WPF controlabas el tamaño mínimo de la ventana; en la web la interfaz se verá en un móvil de 360 píxeles y en un monitor de 32 pulgadas. Evita anchos fijos: usa `max-width`, porcentajes, `rem` para el texto y *media queries* o `grid` con `auto-fill` para adaptar la maquetación.
- **Anima `transform` y `opacity`, no `width` ni `top`.** Cambiar el tamaño o la posición real de un elemento obliga al navegador a recalcular la maquetación de la página en cada fotograma, y se nota. `transform` y `opacity` se animan en la GPU sin tocarla.

## Documentación oficial

- [MDN: HTML](https://developer.mozilla.org/es/docs/Web/HTML) y [MDN: CSS](https://developer.mozilla.org/es/docs/Web/CSS) — la referencia de cada etiqueta y cada propiedad, con ejemplos ejecutables y tablas de compatibilidad entre navegadores.
- [Microsoft Learn: ficheros estáticos en ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/static-files) — cómo se sirven `wwwroot/` y sus ficheros, y cómo se controla su caché.

## Recursos didácticos

- [Flexbox Froggy](https://flexboxfroggy.com/#es) y [Grid Garden](https://cssgridgarden.com/#es) — dos juegos en español para aprender Flexbox y Grid colocando ranas y regando zanahorias. En media hora se entiende lo que costaría una tarde de documentación.

---

*En resumen: HTML y CSS son el XAML de la web —uno describe la estructura, el otro el aspecto— y son el formato final de cualquier interfaz, la genere quien la genere.*
