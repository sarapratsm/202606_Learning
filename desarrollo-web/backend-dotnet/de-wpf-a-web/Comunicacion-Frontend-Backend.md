# Comunicación entre frontend y backend

## ¿Qué es?

Es el conjunto de piezas —proxy de desarrollo, CORS y red entre contenedores— que permiten que un *frontend* de una sola página (SPA, como React) y una Web API en ASP.NET Core, que se ejecutan como programas separados y en puertos distintos, hablen entre sí tanto en desarrollo como en producción.

## ¿Por qué existe?

En WPF la interfaz y la lógica vivían en el mismo proceso: llamar a un servicio era una llamada a un método en memoria. Con una SPA, el *frontend* (servido por su propio servidor de desarrollo, como Vite) y el *backend* (otra aplicación, en otro puerto) son dos programas que se comunican por HTTP, incluso en tu propia máquina.

Eso trae dos problemas nuevos: cómo no escribir la dirección del *backend* por todo el código del *frontend*, y cómo convivir con la **política de mismo origen** del navegador, que bloquea por defecto las peticiones de JavaScript hacia un origen distinto del de la página.

> Si vienes de WPF: es como si la ventana y el servicio de negocio vivieran en dos procesos distintos y tuvieran que hablar por red en lugar de con una llamada directa en memoria.

## ¿Cuándo y para qué se usa?

En cualquier aplicación con un *frontend* SPA (React, Angular, Vue) y un *backend* independiente: el catálogo con su panel en React, una app de tareas, un panel de administración. Se necesita en desarrollo local, para que el navegador no bloquee las peticiones, y en producción, para que el *frontend* encuentre la API.

Si la interfaz la genera ASP.NET Core ([Razor Pages](Razor-Pages-y-MVC.md) o [Blazor](Blazor.md)), todo vive en el mismo origen y nada de esto hace falta.

---

## El origen y la política de mismo origen

Un **origen** es la combinación de esquema, *host* y puerto. Para el navegador, estos son tres orígenes distintos:

```text
http://localhost:5173      ← el frontend (servidor de desarrollo de Vite)
http://localhost:5000      ← la Web API
https://catalogo.ejemplo.com
```

Cuando el JavaScript de una página servida desde `localhost:5173` hace `fetch("http://localhost:5000/api/productos")`, el navegador envía la petición, pero **no deja que el código lea la respuesta** a menos que el servidor diga explícitamente que acepta ese origen. El error que aparece en la consola:

```text
Access to fetch at 'http://localhost:5000/api/productos' from origin 'http://localhost:5173'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present
on the requested resource.
```

Hay dos formas de resolverlo: que las peticiones parezcan del mismo origen (el proxy) o que el servidor autorice el otro origen (CORS).

## En desarrollo: el proxy de Vite

El servidor de desarrollo puede interceptar las peticiones a `/api/*` y reenviarlas a la API. Para el navegador, todo sale del mismo origen:

```ts
// vite.config.ts
import { defineConfig } from 'vite'

export default defineConfig({
  server: {
    proxy: {
      '/api': { target: 'http://localhost:5000', changeOrigin: true },
    },
  },
})
```

Y el código del *frontend* usa siempre rutas relativas:

```ts
const respuesta = await fetch('/api/productos')
```

Qué pasa: el navegador pide `http://localhost:5173/api/productos` (mismo origen que la página, sin problema de CORS), Vite la reenvía a `http://localhost:5000/api/productos` y devuelve la respuesta. El *frontend* nunca conoce el puerto de la API.

## CORS: cuando los orígenes son distintos de verdad

Si en producción el *frontend* y la API viven en dominios distintos (`catalogo.ejemplo.com` y `api.ejemplo.com`), el servidor tiene que declarar qué orígenes acepta. Eso es **CORS** (*Cross-Origin Resource Sharing*):

```csharp
builder.Services.AddCors(opciones =>
    opciones.AddPolicy("Frontend", politica => politica
        .WithOrigins("https://catalogo.ejemplo.com", "http://localhost:5173")
        .AllowAnyHeader()
        .AllowAnyMethod()));

// ...
app.UseRouting();
app.UseCors("Frontend");      // después de UseRouting y antes de UseAuthorization
app.UseAuthorization();
app.MapControllers();
```

Qué hace: añade a las respuestas la cabecera `Access-Control-Allow-Origin` con el origen permitido, y el navegador deja leerlas. Para peticiones que no son «simples» (un `PUT`, o un `POST` con JSON), el navegador envía antes una petición de comprobación `OPTIONS` (*preflight*) que este mismo middleware responde.

## En producción: un solo origen o dos

Hay dos formas habituales de desplegar, y la elección decide si hace falta CORS:

| Despliegue | Cómo | CORS |
|---|---|---|
| **Mismo origen** | Un proxy inverso (Nginx, Caddy) sirve el *frontend* compilado en `/` y reenvía `/api` a la API, o la propia API sirve los ficheros del *frontend* desde `wwwroot/` | No hace falta |
| **Orígenes distintos** | El *frontend* en un dominio o CDN y la API en otro | Sí, con los orígenes exactos |

Con Docker Compose, el proxy inverso encuentra la API por el **nombre del servicio** dentro de la red interna, no por `localhost`:

```yaml
services:
  api:
    build: ./Catalogo.Api
  web:
    image: caddy
    ports: ["443:443"]
    volumes:
      - ./frontend/dist:/srv            # el frontend compilado
      - ./Caddyfile:/etc/caddy/Caddyfile
```

```text
# Caddyfile
catalogo.ejemplo.com {
    handle /api/* {
        reverse_proxy api:8080          # "api" es el nombre del servicio en Compose
    }
    handle {
        root * /srv
        try_files {path} /index.html
        file_server
    }
}
```

Con este esquema, el código del *frontend* sigue haciendo `fetch('/api/productos')` igual que en desarrollo. El montaje del proxy y los contenedores lo desarrolla [Despliegue en un VPS](../../../devops/despliegue-en-vps/README.md).

---

## Errores frecuentes

- **`blocked by CORS policy` aunque CORS está configurado**: `UseCors` está en el orden equivocado de la tubería, o el origen no coincide exactamente (`http` frente a `https`, el puerto, una barra final).
- **Funciona en desarrollo y da `404` en producción en rutas como `/productos/42`**: el servidor no devuelve `index.html` para las rutas del *frontend* (falta el `try_files` o equivalente).
- **`ECONNREFUSED` en la consola de Vite**: la API no está arrancada o escucha en otro puerto que el `target` del proxy.

## Buenas prácticas avanzadas

- **Nunca escribas la URL del *backend* en el código del *frontend*.** Rutas relativas siempre, y que el proxy (en desarrollo) o el despliegue (en producción) resuelvan el destino. Si cambia el dominio de la API, no se toca una línea del *frontend*.
- **Prefiere el mismo origen en producción.** Servir *frontend* y API bajo el mismo dominio elimina CORS, las peticiones *preflight* (un viaje extra por cada petición no simple) y toda una categoría de errores de configuración. CORS es para cuando los orígenes distintos son una necesidad real.
- **Sé explícito con los orígenes permitidos.** `WithOrigins(...)` con dominios exactos es lo que hace que CORS proteja algo. `AllowAnyOrigin()` combinado con credenciales (cookies) ni siquiera lo permite la especificación, y sin credenciales abre la API a cualquier web.
- **Recuerda qué protege CORS y qué no.** CORS protege a quien usa el navegador de que otra web lea sus datos con su sesión; no impide que un script o `curl` llamen a la API directamente. La autenticación y la autorización siguen siendo imprescindibles.

## Documentación oficial

- [MDN: CORS](https://developer.mozilla.org/es/docs/Web/HTTP/CORS) — la explicación de referencia de la política de mismo origen, las peticiones *preflight* y cada cabecera implicada.
- [Microsoft Learn: habilitar CORS en ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/cors) — políticas con nombre, el orden en la tubería y por qué `AllowAnyOrigin` no se combina con credenciales.
- [Vite: opciones del servidor (`server.proxy`)](https://vite.dev/config/server-options#server-proxy) — la configuración del proxy de desarrollo y sus opciones.

## Recursos didácticos

- La pestaña **Red** (*Network*) de las herramientas de desarrollo del navegador (F12) muestra cada petición, su *preflight* y las cabeceras CORS de la respuesta; un error de CORS siempre aparece ahí con el motivo exacto.
- [React y su ecosistema](../../frontend/frontend-react/README.md) — la colección de este repositorio sobre el lado del *frontend* de esta conversación.

---

*En resumen: frontend y backend son dos programas separados que hablan por HTTP; el proxy de desarrollo y el despliegue bajo un mismo origen evitan casi todos los problemas, y CORS es la forma de autorizar orígenes distintos cuando de verdad hacen falta.*
