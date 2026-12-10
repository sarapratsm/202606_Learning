# HTTP

## ¿Qué es?

HTTP es el idioma con el que el navegador y el servidor se hablan. Funciona por **peticiones y respuestas**: el cliente envía una petición («dame esta página», «guarda este formulario») y el servidor devuelve una respuesta con un código que resume qué ha pasado.

## ¿Por qué existe?

En WPF no hacía falta nada de esto: para obtener datos llamabas a un método y ya estaba, todo en memoria. Como en la web el cliente y el servidor están en máquinas distintas ([Modelo cliente-servidor](Modelo-Cliente-Servidor.md)), hace falta un protocolo común para entenderse por la red. HTTP es ese protocolo, y es el que usa toda la web.

> Si vienes de WPF, piensa en cada petición HTTP como una llamada a un método que vive en otro ordenador: le mandas argumentos, esperas y recibes un resultado. La gran diferencia es que entre una llamada y la siguiente el servidor **no recuerda nada** de ti.

## ¿Cuándo y para qué se usa?

Cada vez que abres una web, envías un formulario o una aplicación consulta datos, hay HTTP por debajo. En el catálogo de productos de esta colección: abrir la lista es una petición, abrir la ficha de un producto es otra, y guardar el formulario de alta es otra más. Cada acción de la persona usuaria suele traducirse en una o varias peticiones.

---

## Anatomía de una petición y una respuesta

Lo más útil para perder el miedo a HTTP es verlo en crudo. Con la web del catálogo arrancada (`dotnet watch`), `curl -i` muestra la respuesta completa:

```bash
curl -i https://localhost:7001/api/productos/1
```

Lo que viaja por la red es texto. La petición que envía `curl`:

```http
GET /api/productos/1 HTTP/1.1
Host: localhost:7001
Accept: */*
```

Y la respuesta del servidor:

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: Thu, 10 Dec 2026 10:15:02 GMT

{"id":1,"nombre":"Teclado mecánico","precio":79.90}
```

Las piezas de cada mensaje:

| Pieza | En la petición | En la respuesta |
|---|---|---|
| Primera línea | Verbo, ruta y versión: `GET /api/productos/1` | Código de estado: `200 OK` |
| Cabeceras (*headers*) | Metadatos: qué formato acepta, credenciales, *cookies* | Metadatos: formato del cuerpo, caché, *cookies* nuevas |
| Cuerpo (*body*) | Datos enviados (al crear o actualizar) | El contenido: HTML, JSON, una imagen... |

## Los verbos: qué quieres hacer

El verbo dice la intención de la petición. Con la misma ruta, cada verbo es una operación distinta:

```text
GET    /api/productos       → dame la lista de productos (leer)
GET    /api/productos/1     → dame el producto 1
POST   /api/productos       → crea un producto nuevo (datos en el cuerpo)
PUT    /api/productos/1     → reemplaza el producto 1
DELETE /api/productos/1     → borra el producto 1
```

Dos propiedades de los verbos que deciden cómo se comportan navegadores, proxies y reintentos:

| Verbo | ¿Modifica datos? | ¿Repetirlo da el mismo resultado (idempotente)? |
|---|---|---|
| `GET` | No | Sí |
| `PUT` | Sí | Sí: reemplazar dos veces deja lo mismo |
| `DELETE` | Sí | Sí: borrar dos veces deja lo mismo |
| `POST` | Sí | **No**: dos `POST` crean dos productos |

## Los códigos de estado: qué ha pasado

Cada respuesta trae un número de tres cifras. El primer dígito ya dice de quién es el problema:

| Familia | Significado | Ejemplos |
|---|---|---|
| **2xx** | Todo bien | `200 OK`, `201 Created` (se creó), `204 No Content` (bien, sin cuerpo) |
| **3xx** | Ve a otro sitio | `301` (se movió para siempre), `302` (redirección temporal), `304 Not Modified` (usa tu copia) |
| **4xx** | Culpa del cliente | `400 Bad Request` (datos mal), `401` (no has iniciado sesión), `403` (no tienes permiso), `404 Not Found` |
| **5xx** | Culpa del servidor | `500 Internal Server Error`, `503 Service Unavailable` |

Por ejemplo, crear un producto con un precio que el servidor rechaza:

```bash
curl -i -X POST https://localhost:7001/api/productos \
     -H "Content-Type: application/json" \
     -d '{"nombre":"Teclado","precio":-50}'
```

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{"title":"One or more validation errors occurred.","status":400,
 "errors":{"Precio":["El precio debe ser mayor que cero."]}}
```

El código dice «la petición estaba mal» y el cuerpo explica qué. ASP.NET Core genera ese formato de error estándar (*Problem Details*) de serie en las API ([Web API y REST](Web-API-y-REST.md)).

## Los datos viajan como JSON (o como HTML)

Un objeto C# no puede viajar por la red: se **serializa** a texto. En una API se usa JSON, que tiene la forma del objeto:

```csharp
public record Producto(int Id, string Nombre, decimal Precio);
// new Producto(1, "Teclado mecánico", 79.90m) viaja como:
// {"id":1,"nombre":"Teclado mecánico","precio":79.90}
```

La cabecera `Content-Type` dice qué formato lleva el cuerpo: `application/json` para datos, `text/html` para una página completa (lo que devuelven [Razor Pages y MVC](Razor-Pages-y-MVC.md)).

## Sin memoria entre peticiones

El cambio mental más grande viniendo de escritorio: **HTTP no tiene estado** (*stateless*). En WPF guardabas el estado en campos del `ViewModel` y seguía ahí entre clics. En HTTP, el servidor atiende la petición, responde y se olvida.

Si el servidor tiene que saber quién eres en la siguiente petición, el cliente tiene que **decírselo cada vez**, normalmente con una *cookie* o un *token* en las cabeceras. Lo desarrolla [Autenticación y estado web](Autenticacion-y-Estado-Web.md).

## HTTPS

HTTP por sí solo viaja en texto plano: cualquiera en la red podría leer contraseñas o *cookies*. **HTTPS** es HTTP dentro de una conexión cifrada (TLS), y es lo que se usa siempre en producción. Por eso la plantilla de ASP.NET Core arranca en `https://localhost` con un certificado de desarrollo (`dotnet dev-certs https --trust` lo marca como de confianza en tu máquina).

---

## Errores frecuentes

- **`curl: (60) SSL certificate problem`** al probar contra `https://localhost`: el certificado de desarrollo no es de confianza para `curl`. Ejecuta `dotnet dev-certs https --trust` o, solo en local, añade `-k`.
- **`415 Unsupported Media Type`** al enviar JSON a una API: falta la cabecera `Content-Type: application/json`.
- **`405 Method Not Allowed`**: la ruta existe, pero no para ese verbo (un `DELETE` donde solo hay `GET`).

## Buenas prácticas avanzadas

- **Respeta el contrato de GET: leer sin efectos secundarios.** Los navegadores precargan enlaces, los proxies guardan copias de los GET y las herramientas los reintentan sin preguntar, porque el protocolo les promete que son inofensivos. Un `GET /pedidos/42/cancelar` puede acabar ejecutándose por una simple precarga. Todo lo que cambie datos va en `POST`, `PUT` o `DELETE`.
- **Diseña sabiendo qué verbos se pueden repetir.** Un cliente puede reintentar un `PUT` sin miedo cuando la red falla; repetir un `POST` exige protección en el servidor (detectar duplicados con una clave de idempotencia). Es lo que evita los pedidos dobles por doble clic.
- **La caché HTTP es la optimización más barata.** La petición más rápida es la que no se hace. Con `Cache-Control` y `ETag`, el servidor puede decir «esto vale una hora» o responder `304 Not Modified` sin cuerpo cuando nada ha cambiado. Casi nadie las configura a propósito, y por eso tantas webs repiten descargas idénticas en cada visita.
- **No devuelvas `200 OK` con un error en el cuerpo.** Las cachés, la monitorización y los clientes genéricos leen el código, no tu JSON. Si algo falló, que el código lo diga (`404`, `400`, `500`) y el cuerpo lo detalle.
- **En C#, no hagas `new HttpClient()` por petición.** Cada instancia abre conexiones que tardan minutos en liberarse, y bajo carga se agotan los *sockets* de la máquina. Reutiliza una instancia o usa `IHttpClientFactory` en ASP.NET Core.

## Documentación oficial

- [MDN: HTTP](https://developer.mozilla.org/es/docs/Web/HTTP) — la referencia práctica de verbos, cabeceras y códigos de estado; la página de cada código explica cuándo usarlo.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — la especificación normativa, para cuando la duda es qué dice exactamente el estándar sobre un verbo o un código.

## Recursos didácticos

- [HTTP Cats](https://http.cat/) — cada código de estado ilustrado con un gato. Sorprendentemente eficaz para recordar el `418`, el `429` y el `503`.

---

*En resumen: HTTP es un protocolo de pregunta-respuesta sin memoria; cada interacción con el servidor es una petición independiente con su verbo, su URL y un código de estado que dice qué ha pasado.*
