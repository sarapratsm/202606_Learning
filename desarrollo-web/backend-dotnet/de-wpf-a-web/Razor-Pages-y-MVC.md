# Razor Pages y MVC

## ¿Qué es?

Razor Pages y MVC son dos formas de hacer aplicaciones web con ASP.NET Core en las que **el servidor genera el HTML** y se lo manda terminado al navegador. **Razor** es el lenguaje de plantillas que mezcla HTML con C# para construir esas páginas.

## ¿Por qué existe?

Es la forma más directa de pasar de WPF a la web sin aprender JavaScript ni montar un *frontend* aparte. Sigues escribiendo C# y una plantilla parecida a XAML, y el servidor devuelve la página lista. Encaja con aplicaciones en las que cada acción lleva a otra página: paneles de gestión, formularios, catálogos, informes.

> Si vienes de WPF: una página Razor se parece a un `.xaml` con su code-behind. El fichero `.cshtml` es la vista (tu XAML) y el `.cshtml.cs` es el code-behind, donde se maneja lo que pasa al abrir la página o al enviar un formulario.

## ¿Cuándo y para qué se usa?

Para aplicaciones web «clásicas» en las que el servidor manda la página completa: el alta de un cliente en un sistema de gestión, un catálogo de productos con su buscador, el panel interno de una empresa. Si la aplicación no necesita mucha interactividad instantánea ni una API para móviles, suele ser la opción más sencilla, y es la que usa la [hoja de ruta](Hoja-de-ruta-primera-web.md) de esta colección.

**Razor Pages o MVC**, en una frase: Razor Pages organiza el código **por página** (cada página con su lógica al lado, más simple para empezar); MVC lo organiza **por responsabilidades** en *Controllers*, *Models* y *Views* (más estructura, pensada para aplicaciones grandes). Los dos usan Razor y pueden convivir en el mismo proyecto.

---

## Razor: HTML con C# incrustado

En un fichero `.cshtml`, el carácter `@` cambia de HTML a C#. Con él se insertan valores, se recorren listas y se ponen condiciones:

```cshtml
@page
@model IndexModel

<h1>Catálogo (@Model.Productos.Count productos)</h1>

@if (Model.Productos.Count == 0)
{
    <p>Todavía no hay productos.</p>
}
<ul>
    @foreach (var producto in Model.Productos)
    {
        <li><a asp-page="Detalle" asp-route-id="@producto.Id">@producto.Nombre</a> — @producto.Precio.ToString("C")</li>
    }
</ul>
```

Qué genera: HTML normal, con un `<li>` por producto. El navegador nunca ve el C#: recibe `<li><a href="/Productos/Detalle/1">Teclado mecánico</a> — 79,90 €</li>`. Todo valor insertado con `@` se **escapa** automáticamente: si un nombre contiene `<script>`, se muestra como texto y no se ejecuta.

Los atributos que empiezan por `asp-` son **tag helpers**: generan HTML a partir de información del servidor. `asp-page` y `asp-route-id` construyen la URL correcta del enlace aunque cambien las rutas, igual que un `Binding` en XAML se resuelve contra el contexto.

## El modelo de página: el code-behind

En Razor Pages, el fichero `.cshtml.cs` es una clase que hereda de `PageModel`. Prepara los datos que la vista mostrará y responde a los verbos HTTP con métodos `OnGet`, `OnPost`...:

```csharp
public class IndexModel(IProductoRepository repositorio) : PageModel
{
    public IReadOnlyList<Producto> Productos { get; private set; } = [];

    public void OnGet() => Productos = repositorio.ObtenerTodos();
}
```

`OnGet` se ejecuta al abrir la página, como un `Loaded` de WPF. El repositorio llega por el constructor gracias a la [inyección de dependencias](Inyeccion-de-Dependencias.md).

## Formularios: `OnPost` y el enlace de datos

En lugar de un evento `Click`, un formulario HTML envía un `POST` a la página, y se recoge en `OnPost`. La propiedad marcada con `[BindProperty]` se rellena sola con los campos del formulario:

```csharp
public class CrearModel(IProductoRepository repositorio) : PageModel
{
    [BindProperty]
    public NuevoProducto Entrada { get; set; } = new();

    public void OnGet() { }

    public IActionResult OnPost()
    {
        if (!ModelState.IsValid)
            return Page();                         // vuelve a mostrar el formulario con los errores

        repositorio.Crear(Entrada.Nombre, Entrada.Precio);
        return RedirectToPage("Index");            // Post-Redirect-Get
    }
}

public class NuevoProducto
{
    [Required, StringLength(80)]
    public string Nombre { get; set; } = "";

    [Range(0.01, 10_000)]
    public decimal Precio { get; set; }
}
```

```cshtml
@page
@model CrearModel

<form method="post">
    <label asp-for="Entrada.Nombre"></label>
    <input asp-for="Entrada.Nombre" />
    <span asp-validation-for="Entrada.Nombre"></span>

    <label asp-for="Entrada.Precio"></label>
    <input asp-for="Entrada.Precio" />
    <span asp-validation-for="Entrada.Precio"></span>

    <button type="submit">Guardar</button>
</form>
```

Qué pasa al enviar el formulario con el precio vacío: el enlace de datos rellena `Entrada`, las anotaciones `[Required]` y `[Range]` marcan el `ModelState` como no válido, `OnPost` devuelve la misma página y cada `asp-validation-for` muestra su mensaje de error junto al campo. Con datos válidos, el producto se guarda y el navegador vuelve a la lista.

`asp-for` genera el `name`, el `id`, el tipo de `<input>` y los atributos de validación del campo a partir de la propiedad C#. Es el equivalente directo a un `Binding` de WPF, pero de ida y vuelta por HTTP. Para reglas de validación más complejas que las anotaciones, está [FluentValidation](FluentValidation.md).

## MVC: lo mismo, repartido en tres piezas

En MVC, un **controlador** recibe la petición, prepara el **modelo** y elige la **vista** que lo pinta:

```csharp
public class ProductosController(IProductoRepository repositorio) : Controller
{
    public IActionResult Index() => View(repositorio.ObtenerTodos());   // Views/Productos/Index.cshtml

    [HttpPost, ValidateAntiForgeryToken]
    public IActionResult Crear(NuevoProducto entrada)
    {
        if (!ModelState.IsValid) return View(entrada);
        repositorio.Crear(entrada.Nombre, entrada.Precio);
        return RedirectToAction(nameof(Index));
    }
}
```

| | Razor Pages | MVC |
|---|---|---|
| Organización | Por página: `Pages/Productos/Crear.cshtml` + `.cs` | Por tipo: `Controllers/`, `Views/`, `Models/` |
| Rutas | Salen de la ruta del fichero | Convención `/{controlador}/{acción}/{id?}` o atributos |
| Punto fuerte | Páginas centradas en formularios, menos ceremonia | Muchas acciones relacionadas sobre un mismo recurso |
| Recomendado para empezar | Sí | Si ya se conoce MVC o la aplicación será grande |

La plantilla común (cabecera, menú, pie) vive en `Pages/Shared/_Layout.cshtml` (o `Views/Shared/` en MVC), y cada página se inserta en el hueco `@RenderBody()`, como el contenido de una ventana dentro de un marco.

---

## Errores frecuentes

- **Los campos llegan vacíos a `OnPost`**: falta `[BindProperty]` en la propiedad, o el `name` del `<input>` no coincide (usa `asp-for` y se genera solo).
- **`400 Bad Request` al enviar un formulario escrito a mano o desde JavaScript**: falta el *token* antiforgery que `<form method="post">` añade de serie.
- **Los desplegables salen vacíos tras un error de validación**: `return Page()` no vuelve a ejecutar `OnGet` (ver buenas prácticas).

## Buenas prácticas avanzadas

- **Tras un POST con éxito, redirige siempre (patrón Post-Redirect-Get).** Si `OnPost` devolviera la página directamente, pulsar F5 reenviaría el formulario y crearía el producto dos veces. Redirigir convierte la última petición en un GET que se puede recargar sin miedo.
- **No enlaces entidades de base de datos con `[BindProperty]`: usa modelos de entrada.** Si la propiedad enlazada es la entidad completa, cualquiera puede añadir al formulario un campo que no estaba (`EsDestacado=true`) y el enlace de datos lo rellenará obedientemente (*overposting*). Una clase pequeña solo con los campos editables, como `NuevoProducto`, lo impide por construcción.
- **Cuando `ModelState` no es válido, la página tiene que volver a montarse entera.** `OnPost` no ejecuta `OnGet`, así que las listas y datos auxiliares que se cargaban allí llegan vacíos y la página se muestra rota. Extrae esa carga a un método y llámalo en los dos sitios.
- **El *token* antiforgery viene puesto: no lo desactives cuando estorbe.** Razor añade en cada formulario un campo oculto que impide que otra web envíe formularios en nombre de quien tiene la sesión abierta (ataque CSRF). Si un POST desde JavaScript devuelve `400`, la solución es enviar el *token*, no apagar la validación.

## Documentación oficial

- [Microsoft Learn: introducción a Razor Pages](https://learn.microsoft.com/aspnet/core/razor-pages/) — modelo de página, manejadores `OnGet`/`OnPost`, enlace de datos y rutas. La referencia principal para la hoja de ruta.
- [Microsoft Learn: sintaxis de Razor](https://learn.microsoft.com/aspnet/core/mvc/views/razor) — todo lo que se puede escribir después de una `@`, incluidos bloques de código y expresiones explícitas.
- [Microsoft Learn: tag helpers](https://learn.microsoft.com/aspnet/core/mvc/views/tag-helpers/intro) — la lista de `asp-*` integrados y cómo escribir uno propio.

## Recursos didácticos

- [Validación con DataAnnotations](../asp-net-core/Validacion-con-DataAnnotations.md) — la ficha de la colección de ASP.NET Core sobre las anotaciones de validación y el `ModelState`, válida igual para Razor Pages.

---

*En resumen: Razor Pages y MVC generan el HTML en el servidor mezclando C# y plantillas Razor; es el camino más corto desde WPF a la web cuando cada acción lleva a otra página, con un code-behind por página y formularios que se enlazan solos a clases C#.*
