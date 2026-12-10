# Tiempo real con el bus (`bus.bus`)

## ¿Qué es?

El bus es el mecanismo con el que el servidor de Odoo **empuja** un mensaje a los navegadores que tienen Odoo abierto en ese momento, sin que recarguen ni pregunten nada. Por debajo es una tabla (`bus_bus`), una notificación de PostgreSQL y una conexión WebSocket por pestaña.

## ¿Por qué existe?

Todos los demás mecanismos de esta colección llegan **cuando el navegador pregunta**: el *toast* vuelve en la respuesta a un clic, el chatter se ve al abrir el registro, la campana se actualiza al cargar la página. Pero hay avisos que tienen que llegar **ahora**, a alguien que no ha hecho nada: «ha entrado un pedido nuevo», «otra persona acaba de modificar este registro», «tienes un mensaje en el chat».

Sin el bus, la única forma sería que cada navegador preguntase al servidor cada pocos segundos (*polling*), con el coste de miles de peticiones vacías. El bus invierte el sentido: el navegador abre una conexión y el servidor escribe por ella cuando tiene algo que decir. Es lo que usan el chat de Discuss, los contadores de la barra superior y la actualización en vivo de las actividades.

> Si conoces SignalR en .NET o Socket.IO en Node, es la misma idea: un canal persistente servidor → cliente, con «canales» a los que se suscribe cada conexión. La diferencia es que en Odoo el envío va ligado a la transacción de la base de datos.

## ¿Cuándo y para qué se usa?

- **Avisar a otra persona en el mismo segundo**: Jordi tiene Odoo abierto y debe enterarse de que el pedido SO0042 acaba de confirmarse.
- **Refrescar una vista** cuando el dato cambia en otra sesión: un panel de pedidos pendientes que se actualiza solo.
- **Componentes propios en tiempo real**: el contador de un icono del [systray](../../frontend/systray/README.md) que sube cuando entra un pedido.

Y **no** se usa para nada que no pueda perderse. El bus solo entrega a sesiones conectadas (o que se reconectan en unos pocos minutos): si Jordi no tenía Odoo abierto, el aviso no le llega nunca. Lo que tiene que sobrevivir va por [chatter](Chatter-y-Seguidores.md), [correo](Plantillas-de-Correo.md) o [actividad](Actividades.md), y el bus como mucho lo acompaña.

---

## Cómo viaja un mensaje

```text
 Python (petición de Jordi o de Marina, un cron...)
   │  _bus_send(...)  → INSERT en bus_bus  (dentro de la transacción)
   │
   ├─ COMMIT ──► pg_notify('imbus')         (solo si la transacción se confirma)
   │
 Proceso del bus (worker gevent, puerto 8072)
   │  escucha imbus, busca qué conexiones están suscritas a ese canal
   ▼
 WebSocket abierto en cada pestaña ──► servicio bus_service (JavaScript)
                                         └─► tus suscripciones: subscribe(tipo, callback)
```

Tres conceptos que aparecen en todo lo demás:

- **Canal** (*channel*): a quién va dirigido. Un usuario, un *partner*, un canal de Discuss o un canal propio con nombre.
- **Tipo de notificación** (*notification type*): una cadena que dice qué es el mensaje (`simple_notification`, `shop.order/new`...). El navegador se suscribe por tipo.
- **Carga** (*payload*): el diccionario con los datos, serializado a JSON.

## Enviar: `_bus_send`

Desde Odoo 18, los modelos que pueden ser destinatarios heredan el *mixin* `bus.listener.mixin`, que les da el método `_bus_send(tipo, carga)`. `res.users` y `res.partner` ya lo tienen, así que enviar a un usuario es una línea:

```python
def action_confirm(self):
    self.state = 'confirmed'
    self.user_id._bus_send('simple_notification', {
        'type': 'info',
        'title': _("Order confirmed"),
        'message': _("Order %s has been confirmed.", self.name),
        'sticky': False,
    })
```

Qué hace: deja una fila en `bus_bus` dirigida al canal del usuario Jordi con el tipo `simple_notification`. Ese tipo concreto lo escucha el propio cliente web y lo pinta como un *toast*, igual que `display_notification`, pero **en la pantalla de Jordi**, no en la de quien pulsó el botón.

> En Odoo 17 y anteriores no existe el *mixin*: se llama directamente a `self.env['bus.bus']._sendone(destino, tipo, carga)`, donde `destino` es el registro (`self.user_id.partner_id`) o una tupla de canal. El resto de la ficha vale igual cambiando esa línea.

### Tipos propios

`simple_notification` sirve para mostrar un aviso. Para que un componente reaccione a su manera, define tu propio tipo y su carga:

```python
self.user_id._bus_send('shop.order/confirmed', {
    'id': self.id,
    'name': self.name,
    'amount_total': self.amount_total,
})
```

Nadie escucha `shop.order/confirmed` hasta que un componente JavaScript se suscribe (sección siguiente). La convención de Odoo es `modelo/evento`, y conviene seguirla para no chocar con tipos estándar.

## Recibir: el servicio `bus_service`

En el cliente web, el servicio `bus_service` gestiona la conexión. Un componente Owl se suscribe a un tipo y recibe la carga:

```javascript
/** @odoo-module **/
import { Component, useState, onWillUnmount } from "@odoo/owl";
import { useService } from "@web/core/utils/hooks";

export class ShopOrderCounter extends Component {
    static template = "shop.ShopOrderCounter";

    setup() {
        this.state = useState({ confirmed: 0 });
        this.busService = useService("bus_service");
        const onConfirmed = (payload) => {
            this.state.confirmed++;
            console.log(`Pedido ${payload.name} confirmado`);
        };
        this.busService.subscribe("shop.order/confirmed", onConfirmed);
        onWillUnmount(() => this.busService.unsubscribe("shop.order/confirmed", onConfirmed));
    }
}
```

Qué hace: cada vez que llega un mensaje de tipo `shop.order/confirmed` al canal de este usuario, el contador sube y se vuelve a pintar el componente. El `unsubscribe` al desmontar evita que un componente destruido siga recibiendo mensajes (y acumulando *callbacks* si se monta varias veces).

Los canales del usuario conectado (el suyo, el de su *partner*, los de Discuss en los que participa) se suscriben solos. Para escuchar un canal propio hace falta añadirlo, como se ve a continuación.

## Canales propios

Enviar a un usuario concreto cubre la mayoría de casos. Pero a veces el destinatario es un **grupo**: «todos los que tienen abierto el panel de pedidos». Para eso se usan canales con nombre.

El envío, a un canal que es una cadena:

```python
self.env['bus.bus']._sendone('shop_orders_dashboard', 'shop.order/new', {
    'id': self.id, 'name': self.name,
})
```

La suscripción, desde el componente del panel:

```javascript
this.busService.addChannel("shop_orders_dashboard");
this.busService.subscribe("shop.order/new", (payload) => this.loadOrders());
```

Y la parte que suele olvidarse: **el servidor decide quién puede suscribirse a qué**. Un canal que el navegador pide con `addChannel` solo se acepta si el método `_build_bus_channel_list` de `ir.websocket` lo deja pasar. Para canales propios hay que extenderlo:

```python
class IrWebsocket(models.AbstractModel):
    _inherit = 'ir.websocket'

    def _build_bus_channel_list(self, channels):
        channels = list(channels)
        if 'shop_orders_dashboard' in channels:
            channels.remove('shop_orders_dashboard')
            if self.env.user.has_group('sales_team.group_sale_salesman'):
                channels.append('shop_orders_dashboard')
        return super()._build_bus_channel_list(channels)
```

Qué hace: si el navegador pide el canal del panel, solo se mantiene en la lista cuando el usuario es comercial. Sin esta comprobación, cualquier usuario conectado podría escuchar cualquier canal con nombre conocido, y con él los datos que viajen por él.

## La semántica transaccional

Es el detalle que más sorprende y el que hace al bus seguro de usar: **el mensaje sale solo si la transacción se confirma**.

`_bus_send` inserta la fila en `bus_bus` dentro de la transacción en curso, y el aviso a PostgreSQL (`pg_notify`) se registra para después del *commit*. Consecuencias:

- Si el método lanza un `UserError` después de `_bus_send`, el *rollback* borra la fila y **no sale nada**. No hay avisos de «pedido confirmado» sobre pedidos que al final no se confirmaron.
- El mensaje sale **al final** de la petición, no en la línea donde se llama. En un proceso largo (un cron que confirma 500 pedidos), todos los mensajes llegan juntos al terminar, no a medida que avanza.
- Si necesitas que algo salga en medio de un proceso largo, tiene que ir en transacciones separadas (por ejemplo, con `self.env.cr.commit()` en un cron), con todo lo que eso implica para la consistencia.

## Requisitos de despliegue

En desarrollo, con un solo proceso, el bus funciona sin configurar nada. En producción con varios *workers* (`workers > 0` en `odoo.conf`), las conexiones WebSocket las atiende un proceso aparte (gevent) en otro puerto, `gevent_port` (por defecto `8072`), y el proxy inverso tiene que enviar allí la ruta `/websocket`:

```nginx
location /websocket {
    proxy_pass http://odoo_gevent;        # upstream hacia el puerto 8072
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

Si falta esta regla, todo lo demás funciona, pero nada llega en tiempo real: el chat no se actualiza, los contadores no se mueven y en la consola del navegador aparecen errores de conexión al WebSocket. Es la primera comprobación cuando «el bus no funciona en producción pero sí en mi máquina».

---

## Errores frecuentes

| Síntoma | Causa | Qué hacer |
|---|---|---|
| Nada llega en producción, en local sí | El proxy no reenvía `/websocket` al puerto gevent | Añadir la regla del proxy y comprobar `gevent_port` |
| El mensaje llega, pero tarde, todos a la vez | Se envían dentro de un proceso largo, en una sola transacción | Es lo esperado: salen al hacer *commit* |
| El aviso no llega nunca y no hay errores | Se lanza una excepción después del envío y el *rollback* lo borra | Mover el envío al final o separar transacciones |
| El componente recibe el mensaje dos o tres veces | Se suscribe en cada montaje y nunca cancela la suscripción | `unsubscribe` en `onWillUnmount` |
| `addChannel` no tiene efecto | `_build_bus_channel_list` no acepta ese canal | Extenderlo comprobando permisos |

## Buenas prácticas avanzadas

- **Envía identificadores, no registros enteros.** La carga viaja por la red a cada sesión suscrita y queda guardada en `bus_bus`. Manda el `id` y lo mínimo para pintar algo; si el componente necesita más, que lo lea con el ORM con los permisos del usuario que lo mira. Así tampoco filtras campos que ese usuario no podría leer.
- **Trata el bus como una pista, no como la fuente de verdad.** Al recibir `shop.order/new`, lo robusto es recargar la lista desde el servidor, no insertar la carga a mano. Si se perdió un mensaje (reconexión, pestaña dormida), la siguiente recarga lo corrige; si construyes el estado sumando mensajes, el error se acumula.
- **Controla el acceso en `_build_bus_channel_list`, siempre.** Un canal con nombre que no se filtra es un canal público para cualquier usuario autenticado. Es fácil de olvidar porque en desarrollo se prueba como administrador y todo funciona.
- **No uses el bus desde un cron para avisar de algo importante.** El cron corre cuando nadie está mirando: es justo el momento en que es más probable que no haya sesiones abiertas. Desde un cron, chatter o actividad; el bus, como complemento.
- **Agrupa envíos en lote.** Confirmar 200 pedidos con un `_bus_send` por pedido genera 200 mensajes a la misma sesión. Un único mensaje con la lista de ids (o un «hay cambios, recarga») es más barato para el servidor, para la red y para el componente que lo recibe.

## Documentación oficial

- [Código del módulo `bus`](https://github.com/odoo/odoo/tree/18.0/addons/bus) — no hay una página de documentación dedicada al bus; la referencia real es el código. Mira `models/bus.py` (`_sendone`, la limpieza de mensajes), `models/bus_listener_mixin.py` (`_bus_send`) y `models/ir_websocket.py` (`_build_bus_channel_list`).
- [Odoo: despliegue y proxy inverso](https://www.odoo.com/documentation/18.0/administration/on_premise/deploy.html) — la configuración de `workers`, `gevent_port` y la regla del proxy para `/websocket`.

## Recursos didácticos

- [Buscar `_bus_send` en el código de Odoo](https://github.com/search?q=repo%3Aodoo%2Fodoo+_bus_send+language%3APython&type=code) — los usos reales en Discuss, actividades y POS enseñan qué tipos y cargas se usan en la práctica.

---

*En resumen: el bus empuja mensajes a quien tiene Odoo abierto en ese momento, solo si la transacción se confirma — perfecto para que la interfaz reaccione al instante, y equivocado para cualquier aviso que no pueda perderse.*
