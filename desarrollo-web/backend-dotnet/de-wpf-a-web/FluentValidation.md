# FluentValidation

## ¿Qué es?

FluentValidation es una librería .NET para validar objetos —normalmente los datos de entrada de una petición— escribiendo las reglas con una sintaxis fluida y encadenable, en una clase separada del objeto que se valida.

## ¿Por qué existe?

Validar a mano dentro de un controlador (una sucesión de `if (string.IsNullOrEmpty(...)) return BadRequest(...)`) crece sin control y mezcla el manejo de la petición con las reglas de qué es un dato válido. Las anotaciones sobre la clase de entrada (`[Required]`, `[Range]`) son cómodas, pero no escalan en cuanto una regla depende de otro campo, cambia según el contexto (crear frente a actualizar) o necesita consultar algo externo.

FluentValidation separa «qué forma tienen los datos» (la clase) de «qué reglas deben cumplir» (el validador), en una clase propia que se prueba de forma aislada y se lee casi como una frase.

> Si vienes de WPF y usaste `IDataErrorInfo` o `INotifyDataErrorInfo` con las reglas dentro del `ViewModel`, FluentValidation es esa misma lógica sacada a una clase dedicada, y reutilizable desde la web, una consola o una prueba.

## ¿Cuándo y para qué se usa?

Para validar los datos de entrada antes de que lleguen a la lógica de negocio. En el catálogo: que el nombre de un producto no esté vacío ni sea demasiado largo, que el precio sea positivo, que el precio de oferta sea menor que el normal, que la referencia no exista ya. Cualquier dato que llegue desde fuera de la aplicación es candidato a su propio validador.

Si las reglas son simples y de un solo campo, las anotaciones de datos bastan ([Validación con DataAnnotations](../asp-net-core/Validacion-con-DataAnnotations.md)). FluentValidation compensa cuando aparecen reglas condicionales, entre campos o asíncronas.

---

## Instalación y primer validador

```bash
dotnet add package FluentValidation
dotnet add package FluentValidation.DependencyInjectionExtensions
```

Un validador es una clase que hereda de `AbstractValidator<T>` y declara sus reglas en el constructor:

```csharp
public record CrearProductoDto(string Nombre, string Referencia, decimal Precio, decimal? PrecioOferta);

public class CrearProductoValidator : AbstractValidator<CrearProductoDto>
{
    public CrearProductoValidator()
    {
        RuleFor(x => x.Nombre)
            .NotEmpty()
            .MaximumLength(80);

        RuleFor(x => x.Referencia)
            .NotEmpty()
            .Matches(@"^PRD-\d{4}$").WithMessage("La referencia debe tener el formato PRD-0000.");

        RuleFor(x => x.Precio)
            .GreaterThan(0);
    }
}
```

Cada `RuleFor` elige una propiedad y encadena comprobaciones. `WithMessage` sustituye el mensaje por defecto, que FluentValidation ya trae traducido a varios idiomas según la cultura de la petición.

## Reglas entre campos y condicionales

Lo que las anotaciones no pueden expresar con comodidad:

```csharp
RuleFor(x => x.PrecioOferta)
    .LessThan(x => x.Precio).WithMessage("La oferta debe ser menor que el precio normal.")
    .When(x => x.PrecioOferta is not null);
```

Qué hace: solo si hay precio de oferta, comprueba que sea menor que el normal. `When` y `Unless` condicionan una regla; `DependentRules` encadena reglas que solo se evalúan si las anteriores pasan.

## Ejecutar la validación y devolver los errores

Se registran todos los validadores del proyecto en la [inyección de dependencias](Inyeccion-de-Dependencias.md):

```csharp
builder.Services.AddValidatorsFromAssemblyContaining<CrearProductoValidator>();
```

Y se pide el validador donde se recibe la petición. En una Minimal API:

```csharp
app.MapPost("/api/productos", async (CrearProductoDto entrada,
                                      IValidator<CrearProductoDto> validador,
                                      IProductoRepository repositorio) =>
{
    var resultado = await validador.ValidateAsync(entrada);
    if (!resultado.IsValid)
        return Results.ValidationProblem(resultado.ToDictionary());

    var creado = repositorio.Crear(entrada.Nombre, entrada.Precio);
    return Results.Created($"/api/productos/{creado.Id}", creado);
});
```

Con un precio de oferta mayor que el normal, la respuesta es un `400` en el formato estándar *Problem Details*, igual que el de la validación automática de ASP.NET Core:

```json
{
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": { "PrecioOferta": ["La oferta debe ser menor que el precio normal."] }
}
```

`resultado.ToDictionary()` agrupa los errores por propiedad, que es justo lo que espera `ValidationProblem`.

## Reglas asíncronas

Cuando la regla necesita consultar algo externo, como que la referencia no exista ya, se usa `MustAsync`:

```csharp
public CrearProductoValidator(IProductoRepository repositorio)
{
    RuleFor(x => x.Referencia)
        .MustAsync(async (referencia, cancelacion) => !await repositorio.ExisteReferenciaAsync(referencia, cancelacion))
        .WithMessage("Ya existe un producto con esa referencia.");
}
```

Las reglas asíncronas solo se ejecutan con `ValidateAsync`; con `Validate` lanzan una excepción.

## Probar un validador

Al ser una clase normal, se prueba sin levantar la web. La librería trae utilidades para ello:

```csharp
var validador = new CrearProductoValidator();

var resultado = validador.TestValidate(new CrearProductoDto("Teclado", "PRD-0001", 50m, 60m));

resultado.ShouldHaveValidationErrorFor(x => x.PrecioOferta);
resultado.ShouldNotHaveValidationErrorFor(x => x.Nombre);
```

---

## Errores frecuentes

- **`No service for type 'IValidator<CrearProductoDto>'`**: falta `AddValidatorsFromAssemblyContaining`, o el validador está en otro ensamblado distinto del indicado.
- **`Validator contains asynchronous rules but was invoked synchronously`**: se llamó a `Validate` con reglas `MustAsync`. Usa `ValidateAsync`.
- **La validación «no se ejecuta» en un controlador**: FluentValidation no se engancha solo al enlace de datos (ver abajo); hay que llamarla.

## Buenas prácticas avanzadas

- **Un validador por operación, no uno genérico con condicionales.** Crear y actualizar un producto casi siempre tienen reglas distintas aunque compartan campos (al actualizar, la referencia existe y debe existir). Validadores pequeños y separados se leen y se prueban mejor que uno grande lleno de ramas.
- **Valida en el borde de la aplicación, y protege las invariantes también dentro.** El validador comprueba la forma de lo que llega; las reglas que hacen válido un producto (precio positivo) deben protegerse además en el propio modelo de dominio, porque el caso de uso puede llamarse desde otro sitio (una importación, una tarea programada) que no pase por el validador.
- **Cuidado con acumular reglas asíncronas.** Cada `MustAsync` contra la base de datos es una consulta por petición. Si varias reglas necesitan el mismo dato, cárgalo una vez o agrúpalas en una sola regla.
- **No dependas del paquete `FluentValidation.AspNetCore`.** El enganche automático al *model binding* que ofrecía está marcado como obsoleto por el propio proyecto. Lo recomendado es resolver el validador por inyección de dependencias y ejecutarlo explícitamente, o envolverlo en un filtro de *endpoint* propio.

## Documentación oficial

- [Documentación de FluentValidation](https://docs.fluentvalidation.net/) — validadores integrados, reglas condicionales y asíncronas, mensajes personalizados y la sección de pruebas. La página «ASP.NET Core» explica por qué se abandonó la validación automática y qué hacer en su lugar.
- [Repositorio de FluentValidation](https://github.com/FluentValidation/FluentValidation) — el código y el historial de cambios entre versiones mayores, útil al actualizar.

---

*En resumen: FluentValidation saca las reglas de validación del controlador a una clase propia, legible y probable por separado, capaz de expresar reglas entre campos, condicionales y asíncronas que las anotaciones no alcanzan.*
