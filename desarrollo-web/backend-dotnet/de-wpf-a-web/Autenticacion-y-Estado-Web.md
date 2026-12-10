# Autenticación y estado web

## ¿Qué es?

Es la forma en que una aplicación web **sabe quién eres** (autenticación), **decide qué puedes hacer** (autorización) y **recuerda algo entre una petición y otra** (estado), a pesar de que [HTTP no tiene memoria](HTTP.md). Como cada petición llega «en blanco», el cliente tiene que llevar en cada una la prueba de quién es.

## ¿Por qué existe?

En WPF esto era invisible: la aplicación conocía al usuario de Windows que la había abierto, y el estado vivía en memoria mientras la ventana estaba abierta. En la web no hay nada de eso: el servidor atiende a miles de clientes y olvida cada petición en cuanto responde. Para que «iniciar sesión» signifique algo en las pantallas siguientes, hace falta un mecanismo explícito que viaje con cada petición.

> Si vienes de WPF: olvídate del «usuario actual» como un dato global y permanente. En la web, la identidad es algo que el cliente **adjunta a cada petición**, y el servidor la vuelve a comprobar cada vez.

## ¿Cuándo y para qué se usa?

En cualquier aplicación con inicio de sesión: una tienda que recuerda los pedidos de cada cliente, un panel donde solo entra el personal autorizado, una API que distingue qué puede ver cada consumidor. En el catálogo de esta colección: cualquiera puede ver los productos, pero solo el personal puede añadirlos o borrarlos.

Esta ficha es la versión práctica para ASP.NET Core. Los conceptos en profundidad (sesiones frente a *tokens*, JWT, OAuth2, OpenID Connect, roles y *claims*) están en la colección [Autenticación y autorización](../../../seguridad/acceso/autenticacion-y-autorizacion/README.md).

---

## Autenticación y autorización: dos pasos distintos

| Paso | Pregunta | Si falla | Middleware |
|---|---|---|---|
| **Autenticación** | ¿Quién eres? | `401 Unauthorized` (o redirección al login) | `UseAuthentication()` |
| **Autorización** | ¿Puedes hacer esto? | `403 Forbidden` (o página de acceso denegado) | `UseAuthorization()` |

Se ejecutan en ese orden en la [tubería de middleware](Routing-y-Middleware.md): primero se averigua quién envía la petición y después se comprueba si tiene permiso para el *endpoint* elegido.

## Cómo viaja la identidad: cookies o tokens

Como el servidor no recuerda nada, tras el inicio de sesión entrega al cliente una prueba firmada que este reenvía en cada petición:

```text
1. POST /Login (usuario + contraseña)   → el servidor comprueba y responde con una cookie (o un token)
2. GET  /Productos/Crear (+ cookie)     → el servidor valida la cookie y sabe quién es
3. POST /Productos/Crear (+ cookie)     → otra vez: la identidad va adjunta de nuevo
```

| Mecanismo | Cómo viaja | Lo reenvía | Encaja con |
|---|---|---|---|
| **Cookie de autenticación** | Cabecera `Cookie`, cifrada por ASP.NET Core | El navegador, solo | Aplicaciones con páginas: [Razor Pages y MVC](Razor-Pages-y-MVC.md), [Blazor](Blazor.md) |
| **Token (JWT)** | Cabecera `Authorization: Bearer ...` | El código del cliente, a mano | [Web API](Web-API-y-REST.md) consumida por apps móviles u otros servicios |

## Autenticación con cookie en Razor Pages

La forma mínima de proteger el catálogo. Para un proyecto real se usa ASP.NET Core Identity, que añade usuarios en base de datos, contraseñas con *hash*, confirmación de correo y recuperación de contraseña; el mecanismo de debajo es este mismo.

**1. Registrar el esquema de autenticación y proteger una carpeta** en `Program.cs`:

```csharp
builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(opciones => opciones.LoginPath = "/Login");

builder.Services.AddRazorPages(opciones =>
{
    opciones.Conventions.AuthorizePage("/Productos/Crear");   // exige sesión iniciada
});

// ...
app.UseAuthentication();
app.UseAuthorization();
```

**2. Iniciar sesión**: tras comprobar las credenciales, se crea la identidad con sus *claims* (datos sobre la persona: nombre, rol) y se emite la cookie:

```csharp
public class LoginModel(IUsuarios usuarios) : PageModel
{
    [BindProperty] public string Correo { get; set; } = "";
    [BindProperty] public string Contrasena { get; set; } = "";

    public async Task<IActionResult> OnPostAsync(string? returnUrl)
    {
        var usuario = await usuarios.ValidarAsync(Correo, Contrasena);
        if (usuario is null)
        {
            ModelState.AddModelError("", "Correo o contraseña incorrectos.");
            return Page();
        }

        var claims = new List<Claim>
        {
            new(ClaimTypes.Name, usuario.Nombre),
            new(ClaimTypes.Role, usuario.Rol),          // por ejemplo, "Personal"
        };
        var identidad = new ClaimsIdentity(claims, CookieAuthenticationDefaults.AuthenticationScheme);
        await HttpContext.SignInAsync(new ClaimsPrincipal(identidad));

        return LocalRedirect(returnUrl ?? "/");
    }
}
```

Qué pasa: `SignInAsync` cifra y firma los *claims* dentro de una cookie y la envía en la respuesta. En cada petición siguiente, el middleware de autenticación la descifra y deja la identidad en `User`, disponible en cualquier página: `User.Identity.Name`, `User.IsInRole("Personal")`. Quien intente abrir `/Productos/Crear` sin sesión es redirigido a `/Login?ReturnUrl=%2FProductos%2FCrear`, y tras iniciar sesión vuelve a donde quería ir.

**3. Cerrar sesión** es borrar la cookie: `await HttpContext.SignOutAsync();`.

## Autorizar: roles y políticas

Más allá de «tener sesión», se puede exigir un rol o una regla con nombre (una **política**):

```csharp
builder.Services.AddAuthorization(opciones =>
    opciones.AddPolicy("PuedeEditarCatalogo", p => p.RequireRole("Personal", "Administracion")));
```

```csharp
[Authorize(Policy = "PuedeEditarCatalogo")]
public class CrearModel : PageModel { /* ... */ }
```

En una Web API se usa el mismo atributo sobre el controlador o la acción. Y en la vista, para no mostrar botones a quien no puede usarlos:

```cshtml
@if (User.IsInRole("Personal"))
{
    <a asp-page="/Productos/Crear">Añadir producto</a>
}
```

Ocultar el botón es solo comodidad: la protección real es el `[Authorize]` del servidor.

## Estado entre peticiones

No todo lo que hay que recordar es la identidad. Las opciones, de menor a mayor duración:

| Dónde | Dura | Para qué | Ojo con |
|---|---|---|---|
| `TempData` | Hasta la siguiente petición | Mensajes tras una redirección («Producto creado») | No sirve para nada más |
| Sesión (`AddSession`) | Mientras dure la sesión del navegador | Datos pequeños y temporales, como un carrito sin cuenta | Por defecto vive en memoria de un servidor: se pierde al reiniciar |
| Cookie propia | Lo que se configure | Preferencias del navegador (idioma, tema) | La puede leer y modificar quien usa el navegador |
| **Base de datos** | Para siempre | Pedidos, perfiles, todo lo que importa | — |

La regla: lo que debe perdurar va a la base de datos, no a la memoria del proceso, porque el servidor puede reiniciarse o haber varias copias atendiendo.

---

## Errores frecuentes

- **`[Authorize]` no tiene efecto**: falta `UseAuthentication()` o está después de `UseAuthorization()`.
- **Tras iniciar sesión se vuelve a pedir el login en bucle**: la cookie no se guarda porque la aplicación no va por HTTPS y la cookie está marcada como `Secure`, o el `LoginPath` también exige autorización.
- **`403` en lugar de `401`**: la persona sí está autenticada, pero no cumple el rol o la política.

## Buenas prácticas avanzadas

- **Un JWT está firmado, no cifrado: cualquiera puede leerlo.** El contenido de un JWT es texto en Base64: la firma garantiza que nadie lo ha modificado, no que nadie lo pueda leer. Solo lleva la identidad y los permisos mínimos, nunca datos sensibles.
- **Dónde se guarda el token importa tanto como el token.** Un JWT en `localStorage` lo puede leer cualquier JavaScript de la página: un solo script comprometido (XSS) y la identidad está robada. Para aplicaciones de navegador, una cookie `HttpOnly`, `Secure` y `SameSite` es la opción más defendible; el token a mano queda para clientes que no son un navegador.
- **Un JWT no se puede «cerrar»: planifica la caducidad.** Una cookie de sesión se puede invalidar en el servidor; un JWT firmado vale hasta que caduca. Si se emiten tokens de 30 días y hay que expulsar a alguien, no se puede. El patrón profesional: tokens de acceso cortos (minutos) y un *refresh token* revocable en el servidor.
- **No escribas tu propio almacenamiento de contraseñas.** ASP.NET Core Identity, o un proveedor externo con OpenID Connect, resuelven el *hash* con sal, el bloqueo tras intentos fallidos y la recuperación de contraseña. Reinventarlo es la forma más común de introducir una vulnerabilidad ([Algoritmos de hash modernos](../../../seguridad/algoritmos-de-hash/README.md)).

## Documentación oficial

- [Microsoft Learn: autenticación con cookies sin Identity](https://learn.microsoft.com/aspnet/core/security/authentication/cookie) — el ejemplo de inicio de sesión con cookie completo, con las opciones de la cookie (caducidad, renovación, atributos de seguridad).
- [Microsoft Learn: introducción a ASP.NET Core Identity](https://learn.microsoft.com/aspnet/core/security/authentication/identity) — la solución completa para usuarios y contraseñas en base de datos.
- [Microsoft Learn: autorización basada en directivas](https://learn.microsoft.com/aspnet/core/security/authorization/policies) — roles, *claims* y políticas con requisitos propios.

## Recursos didácticos

- [jwt.io](https://jwt.io/) — pega cualquier JWT y verás su contenido descodificado al instante. La demostración más rápida de que un token firmado no es secreto.
- [Protección del login](../../../seguridad/acceso/proteccion-del-login/README.md) — la colección de este repositorio sobre cómo limitar intentos de inicio de sesión en ASP.NET Core.

---

*En resumen: como HTTP no recuerda nada, en la web la identidad viaja adjunta a cada petición —por cookie o por token—, el servidor la vuelve a comprobar cada vez y decide con roles y políticas qué permite, y el estado importante vive en la base de datos, no en la memoria del servidor como en WPF.*
