# Notificaciones push del navegador

## ¿Qué es?

Son los avisos que aparecen como **notificación del sistema operativo** (la ventanita de la esquina de Windows o macOS, o la del móvil) aunque la pestaña de Odoo esté cerrada. Odoo las implementa con el estándar Web Push: el navegador registra una suscripción, Odoo la guarda y, cuando hay algo que avisar, envía el mensaje al servicio de push del navegador, que lo entrega.

## ¿Por qué existe?

El [bus](Tiempo-Real-con-el-Bus.md) solo llega a quien tiene Odoo abierto. La campana y el correo llegan siempre, pero no interrumpen: se miran cuando se miran. Entre los dos queda un hueco: avisar **ya** a alguien que **no** está mirando Odoo. Es lo que hace un mensaje directo de Discuss en el móvil, o una mención en el chatter cuando tienes la pestaña cerrada.

Web Push resuelve ese hueco sin aplicación nativa: el propio navegador mantiene una conexión con el servicio de push de su fabricante (Google, Mozilla, Apple) y despierta un *service worker* de Odoo cuando llega un mensaje.

> Si has trabajado con Firebase Cloud Messaging en una app móvil, es la misma idea llevada al navegador: un registro del dispositivo, un servidor que envía y un intermediario del fabricante que entrega.

## ¿Cuándo y para qué se usa?

- **Mensajes directos y menciones** en Discuss y en el chatter, para usuarios internos que no tienen Odoo abierto.
- **Avisos urgentes** a usuarios internos que deben enterarse aunque estén en otra aplicación: Jordi tiene que saber que Marina ha escrito en el pedido SO0042.
- **Usuarios en el móvil** con Odoo instalado como aplicación web (PWA).

No sirve para clientes externos sin usuario (para ellos, [correo](Plantillas-de-Correo.md)), ni para nada que deba quedar registrado: el push es una forma más de **entregar** un mensaje que ya existe en Odoo, no un registro en sí mismo.

---

## Las piezas

| Pieza | Qué es | Dónde vive |
|---|---|---|
| **Claves VAPID** | Par de claves que identifica a tu servidor ante los servicios de push | Parámetros del sistema (`ir.config_parameter`), generadas por Odoo la primera vez que hacen falta |
| ***Service worker*** | Script que el navegador ejecuta en segundo plano y que muestra la notificación al recibirla | Lo sirve el cliente web de Odoo |
| **Suscripción** | El «buzón» de un navegador concreto: una URL del servicio de push y sus claves | Modelo `mail.push.device`, una fila por navegador y usuario |
| **Cola de envío** | Las notificaciones pendientes de enviar | Modelo `mail.push`, procesado por un cron |

El flujo completo:

```text
1. Jordi acepta el permiso de notificaciones en su navegador
2. El service worker crea una suscripción y Odoo la guarda en mail.push.device
3. Marina escribe en el chatter de SO0042 y Jordi es seguidor con preferencia «en Odoo»
4. Odoo crea el mensaje y encola el push en mail.push
5. El cron envía el push al servicio del navegador de Jordi, firmado con la clave VAPID
6. El navegador despierta el service worker, que muestra la notificación del sistema
```

## Qué dispara un push

Lo importante para quien programa: **en general no se envía un push «a mano»**. Odoo lo genera como un canal más de entrega de los mensajes que ya conoces:

- Un `message_post` o `message_notify` que notifica a un usuario interno cuya preferencia es recibir las notificaciones **en Odoo** (`notification_type = 'inbox'`), además de llegar a su campana, genera un push a sus navegadores suscritos.
- Los mensajes de Discuss (directos y de canales) a los miembros que no están conectados.

Es decir, este código, que ya aparecía en [Chatter, mensajes y seguidores](Chatter-y-Seguidores.md), puede acabar en una notificación del sistema operativo sin cambiar una línea:

```python
self.message_notify(
    partner_ids=self.user_id.partner_id.ids,
    body=_("Marina Costa asks to change the delivery address of %s.", self.name),
    subject=_("Change requested on %s", self.name),
)
```

Qué hace: crea la notificación para Jordi. Si Jordi tiene preferencia «en Odoo», aparece en su campana; y si además tiene un navegador suscrito, Odoo encola un push con el asunto y un extracto del cuerpo. Si su preferencia es «por correo», recibe un correo y no hay push.

Por eso los dos ajustes que deciden si un push sale están **en el usuario, no en tu código**: su preferencia de notificación y si ha dado permiso en el navegador.

## Activarlo como usuario

El navegador solo deja pedir el permiso tras una acción de la persona, así que Odoo lo ofrece desde la interfaz (por ejemplo, un aviso en Discuss que invita a activar las notificaciones). Al aceptarlo:

- Se registra el *service worker* y se crea la suscripción en `mail.push.device`.
- Si el permiso se deniega, el navegador no vuelve a preguntar: hay que reactivarlo a mano desde la configuración del sitio en el propio navegador.

Requisitos que no dependen de Odoo:

- **HTTPS obligatorio.** Los navegadores no permiten *service workers* ni push en HTTP (salvo `localhost`). En una instalación sin certificado, el push simplemente no aparece.
- **El sistema operativo también decide.** Si las notificaciones del navegador están silenciadas en Windows o en modo «no molestar», el push llega al navegador pero no se ve.
- **iOS solo admite push en aplicaciones web instaladas** en la pantalla de inicio, no en Safari normal.

## Lo que pasa en el servidor

Dos detalles que conviene conocer para diagnosticar:

- **Las claves VAPID se generan una vez y no se deben cambiar.** Si se regeneran (por ejemplo, al borrar los parámetros del sistema en una copia de base de datos), todas las suscripciones existentes quedan inválidas y los usuarios tienen que volver a aceptar el permiso.
- **El envío lo hace un cron** que procesa la cola `mail.push`. Si el cron está desactivado o atascado, los pushes se acumulan y no sale ninguno. Cuando un servicio de push responde que la suscripción ya no existe (el usuario borró los datos del navegador, por ejemplo), Odoo elimina ese `mail.push.device`.

> **Copias de base de datos.** En una copia de producción para pruebas, las suscripciones de `mail.push.device` siguen apuntando a los navegadores reales de las personas. Si el cron de push está activo en la copia, **les llegarán avisos de pruebas al móvil**. Neutralizar la base de datos debe incluir vaciar esa tabla o desactivar el cron: ver [Neutralizar la base de datos](../../entorno/pruebas-seguras/Neutralizar-Base-de-Datos.md).

---

## Errores frecuentes

| Síntoma | Causa | Qué hacer |
|---|---|---|
| Nunca se ofrece activar las notificaciones | La instalación va por HTTP | Servir Odoo por HTTPS |
| A una persona no le llegan, a otras sí | Su preferencia es «por correo», o denegó el permiso en el navegador | Revisar su preferencia en Odoo y el permiso del sitio en su navegador |
| A nadie le llegan desde hace días | El cron de envío de push está desactivado o fallando | Revisar el cron y su registro de errores |
| Han dejado de llegar a todo el mundo tras restaurar una copia | Se regeneraron las claves VAPID | Restaurar los parámetros originales o pedir que se reactive el permiso |
| Llegan avisos de pruebas al móvil de personas reales | Copia de producción con suscripciones y cron activos | Neutralizar la copia antes de usarla |

## Buenas prácticas avanzadas

- **Escribe asuntos que se entiendan sin abrir Odoo.** El push muestra el asunto y un extracto corto. «Nuevo mensaje» obliga a abrir la aplicación para saber si importa; «Marina Costa pide cambiar la dirección de SO0042» deja decidir desde la notificación. Es la diferencia entre un aviso útil y uno que la gente acaba silenciando.
- **No conviertas cada evento en un push.** Como el push sale de las notificaciones a usuarios internos, un `message_notify` a todo el equipo por cada pedido nuevo se traduce en decenas de avisos en el móvil al día. Reserva las notificaciones personales para lo que de verdad pide atención, y deja el resto como nota en el chatter sin destinatarios.
- **Incluye el push en el checklist de neutralización.** Es el canal de fuga más olvidado de una copia de producción, porque no pasa por el servidor de correo que ya se desactivó. Vaciar `mail.push.device` en la copia cuesta una línea de SQL y evita el aviso de pruebas en el móvil de la dirección.
- **Respeta la preferencia de la persona en vez de forzar un canal.** Si alguien eligió recibir por correo, no le añadas un bus o un push «para que se entere antes». La preferencia por usuario es el mecanismo que Odoo da para que cada persona controle sus interrupciones; saltársela es la vía más rápida a que apaguen todo.

## Documentación oficial

- [Código del módulo `mail`: modelos `mail.push` y `mail.push.device`](https://github.com/odoo/odoo/tree/18.0/addons/mail/models) — no hay documentación dedicada; la referencia es el código. Busca dónde se encola el push en `mail_thread.py` para ver qué notificaciones lo generan en tu versión.
- [MDN: Push API](https://developer.mozilla.org/es/docs/Web/API/Push_API) — el estándar del navegador: suscripción, *service worker* y por qué hace falta HTTPS.

## Recursos didácticos

- [web.dev: notificaciones push](https://web.dev/articles/push-notifications-overview) — explicación visual del recorrido completo entre servidor, servicio de push y navegador, con las claves VAPID en su sitio.

---

*En resumen: el push de Odoo es una forma más de entregar las notificaciones a usuarios internos, que llega aunque Odoo esté cerrado — lo deciden la preferencia de cada persona, su permiso en el navegador y un cron, y es el canal que hay que acordarse de apagar en las copias de pruebas.*
