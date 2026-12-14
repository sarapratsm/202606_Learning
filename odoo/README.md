# Odoo — Guía de tecnología

Colección sobre **Odoo** (el ERP de código abierto), organizada en cuatro bloques:

- **Entorno**: qué es Odoo y cómo está montado, cómo probar sin romper producción, dónde guardar la configuración y cómo acceder a los datos de un proyecto en Odoo.sh.
- **Backend**: búsquedas y filtros, botones de acción, notificaciones e integración con otros sistemas.
- **Frontend**: el cliente web (assets, componentes Owl, plantillas QWeb, SCSS), el systray y el bus de eventos.
- **Proyecto y comunidad**: hitos de proyecto con su facturación, y cómo contribuir un fix a Odoo o a la OCA.

Está escrita para perfiles junior, sin dar por supuesta experiencia previa con Odoo ni con sistemas de gestión. Cada bloque y cada subcolección tienen su propio índice con orden de lectura. Si empiezas de cero, recórrelos en el orden de abajo.

---

## 1. [Entorno](entorno/README.md)

### [Fundamentos](entorno/fundamentos/README.md)

Qué es Odoo y cómo está montado por dentro. Necesario para que todo lo demás tenga sentido.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 1 | [Odoo](entorno/fundamentos/Odoo.md) | El punto de partida: qué es, para qué sirve y cómo encaja Python + PostgreSQL. |
| 2 | [Módulos y Apps](entorno/fundamentos/Modulos-y-Apps.md) | Cómo se añade funcionalidad; por qué instalar un módulo es un cambio serio. |
| 3 | [Partner, Usuario y Empleado](entorno/fundamentos/Partner-Usuario-y-Empleado.md) | Los tres modelos de "persona" de Odoo y por qué no son lo mismo: contacto vs. login vs. ficha laboral. |
| 4 | [Modo desarrollador](entorno/fundamentos/Modo-Desarrollador.md) | El interruptor que revela la capa técnica y por qué hay que usarlo con cuidado. |
| 5 | [Recordsets](entorno/fundamentos/Recordsets.md) | La estructura de datos que devuelve cualquier consulta del ORM, y la trampa de compararla contra un id plano. |

### [Pruebas seguras](entorno/pruebas-seguras/README.md)

Dónde probar, cómo aislar los datos reales y cómo tener siempre marcha atrás.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 6 | [Entornos: desarrollo, staging y producción](entorno/pruebas-seguras/Entornos-dev-staging-produccion.md) | La idea base: separar entornos para tener un sitio donde equivocarte. |
| 7 | [Duplicar la base de datos](entorno/pruebas-seguras/Duplicar-Base-de-Datos.md) | El primer paso: una copia realista de producción para probar sobre datos de verdad. |
| 8 | [Neutralizar la base de datos](entorno/pruebas-seguras/Neutralizar-Base-de-Datos.md) | El paso imprescindible: apagar en la copia todo lo que puede escaparse al mundo real. |
| 9 | [Backups y restauración](entorno/pruebas-seguras/Backups-y-Restauracion.md) | Tu red de seguridad: cómo volver atrás cuando algo sale mal. |
| 10 | [Pruebas seguras sobre un Odoo en producción](entorno/pruebas-seguras/Pruebas-Seguras-en-Produccion.md) | La síntesis: el checklist de buenas prácticas que reúne todo lo anterior. |

### [Configuración de parámetros](entorno/configuracion-parametros/README.md)

Las distintas maneras de guardar un valor configurable en Odoo, para no dejarlo clavado en el código.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 11 | [El fichero odoo.conf](entorno/configuracion-parametros/El-Fichero-odoo-conf.md) | La capa de infraestructura: lo que el servidor necesita para arrancar. |
| 12 | [Parámetros del sistema (ir.config_parameter)](entorno/configuracion-parametros/Parametros-del-Sistema.md) | El almacén global clave-valor de la base de datos, editable en caliente. |
| 13 | [Ajustes (res.config.settings)](entorno/configuracion-parametros/Ajustes.md) | La pantalla amable que expone esos parámetros al usuario de negocio. |
| 14 | [Configuración por compañía](entorno/configuracion-parametros/Configuracion-por-Compania.md) | El mismo parámetro con un valor distinto en cada empresa. |
| 15 | [Valores por defecto](entorno/configuracion-parametros/Valores-por-Defecto.md) | Qué se precarga en un campo al crear un registro, y desde dónde definirlo. |
| 16 | [Referencias por ID externo (XML ID)](entorno/configuracion-parametros/Referencias-por-ID-Externo.md) | Apuntar a un registro concreto sin clavar su ID numérico, y cómo adoptar sin duplicar uno que ya existía a mano. |

### [Acceso a los datos en Odoo.sh](entorno/acceso-a-datos-en-odoo-sh/README.md)

Cómo llegar a los datos de un proyecto alojado en Odoo.sh: la interfaz web, una copia en local o la consola del servidor.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 17 | [Acceso a los datos en Odoo.sh](entorno/acceso-a-datos-en-odoo-sh/Acceso-a-los-Datos-en-Odoo-sh.md) | El mapa: las cuatro vías de acceso, en qué rama usarlas y qué permite cada rol. |
| 18 | [Descargar y restaurar un backup de Odoo.sh](entorno/acceso-a-datos-en-odoo-sh/Descargar-y-Restaurar-un-Backup-de-Odoo-sh.md) | Una copia de la base en tu ordenador, con o sin filestore, neutralizada antes de arrancar. |
| 19 | [Shell y SSH en Odoo.sh](entorno/acceso-a-datos-en-odoo-sh/Shell-y-SSH-en-Odoo-sh.md) | `psql` y `odoo-bin shell` en el servidor de cada rama, y SSH con IP autorizada, también para una IA. |

---

## 2. [Backend](backend/README.md)

### [Búsqueda y filtros](backend/busqueda-y-filtros/README.md)

Ya en clave de desarrollo, cómo se construyen las herramientas de búsqueda y filtrado de un listado.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 20 | [Dominios](backend/busqueda-y-filtros/Dominios.md) | El cimiento: el lenguaje con el que Odoo expresa cualquier filtro. |
| 21 | [Vista de búsqueda](backend/busqueda-y-filtros/Vista-de-Busqueda.md) | Dónde se declaran los filtros, agrupaciones y campos buscables de un listado. |
| 22 | [Search Panel](backend/busqueda-y-filtros/Search-Panel.md) | El panel lateral de filtrado por facetas: el tema estrella y el más visual. |
| 23 | [Dominios dinámicos](backend/busqueda-y-filtros/Dominios-Dinamicos.md) | Filtros que se calculan según el contexto: otro campo, el usuario o una lógica en Python. |

### [Botones de acción](backend/botones-de-accion/README.md)

Cómo se añade un botón que ejecuta código propio sobre un registro, y cómo se hereda la vista que lo aloja.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 24 | [Botones de acción en Kanban](backend/botones-de-accion/Botones-de-Accion-en-Kanban.md) | `type="object"`, herencia de vistas con `xpath`, y qué hace Odoo con lo que el método devuelve. |

### [Notificaciones](backend/notificaciones/README.md)

Cómo avisa Odoo a las personas: el aviso flotante, el diálogo que bloquea, el historial del *chatter*, el correo con plantilla y la tarea con fecha límite.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 25 | [Tipos de notificación](backend/notificaciones/Tipos-de-Notificacion.md) | El mapa: los diez mecanismos, los cuatro ejes que los separan y la tabla de decisión. |
| 26 | [Notificaciones de interfaz](backend/notificaciones/Notificaciones-de-Interfaz.md) | El aviso flotante: `display_notification` desde Python y el servicio `notification` desde JavaScript. |
| 27 | [Errores y avisos bloqueantes](backend/notificaciones/Errores-y-Avisos.md) | Las excepciones que el cliente sabe presentar, y por qué un `raise` deshace la transacción entera. |
| 28 | [Chatter, mensajes y seguidores](backend/notificaciones/Chatter-y-Seguidores.md) | El historial del registro: `message_post`, subtipos, seguidores y rastreo de campos. |
| 29 | [Plantillas de correo](backend/notificaciones/Plantillas-de-Correo.md) | `mail.template`: renderizado, cola de envío, adjuntos e idioma del destinatario. |
| 30 | [Actividades](backend/notificaciones/Actividades.md) | El aviso que además es trabajo: `activity_schedule`, tipos, cierre y cadenas. |
| 31 | [Tiempo real con el bus](backend/notificaciones/Tiempo-Real-con-el-Bus.md) | El empujón al navegador abierto: `_bus_send`, `bus_service`, canales propios y el envío tras el *commit*. |
| 32 | [Notificaciones push del navegador](backend/notificaciones/Notificaciones-Push-del-Navegador.md) | El aviso con Odoo cerrado: suscripciones, claves VAPID y el cron de envío. |
| 33 | [Notificaciones sin código](backend/notificaciones/Notificaciones-sin-Codigo.md) | Acciones automatizadas: plantillas, actividades, seguidores y *webhooks* configurados desde la interfaz. |

### [Integración con sistemas externos](backend/integracion-con-sistemas-externos/README.md)

Cómo conectar Odoo con otros sistemas en las dos direcciones —que otros llamen a Odoo y que Odoo llame a otros— y cómo hacerlo de forma robusta: credenciales acotadas, reintentos, idempotencia y cola de pendientes.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 34 | [API externa de Odoo](backend/integracion-con-sistemas-externos/API-Externa-de-Odoo.md) | La puerta que Odoo ya trae: JSON-2 y la clásica XML-RPC, con ejemplos de lectura y escritura. |
| 35 | [Claves de API y usuarios de integración](backend/integracion-con-sistemas-externos/Claves-de-API-y-Usuarios-de-Integracion.md) | Autenticar una integración sin usar la contraseña de nadie y con permisos mínimos. |
| 36 | [Endpoints REST con controladores](backend/integracion-con-sistemas-externos/Endpoints-REST-con-Controladores.md) | Tu propio contrato y webhooks: controladores, autenticación y códigos HTTP. |
| 37 | [Llamar a APIs externas desde Odoo](backend/integracion-con-sistemas-externos/Llamar-a-APIs-Externas-desde-Odoo.md) | Tiempos límite, reintentos y por qué una llamada externa no se deshace con el rollback. |
| 38 | [Manejo de errores en integraciones](backend/integracion-con-sistemas-externos/Manejo-de-Errores-en-Integraciones.md) | Clasificar errores, idempotencia, cola de pendientes y qué hacer con lo fallido. |

---

## 3. [Frontend](frontend/README.md)

### [Frontend de Odoo](frontend/frontend-js/README.md)

La parte del cliente web que se ejecuta en el navegador: estructura de un módulo, componentes Owl, plantillas QWeb de cliente y estilos SCSS.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 39 | [Estructura y assets](frontend/frontend-js/Estructura-y-Assets.md) | Dónde van los ficheros, cómo se declaran en el manifest y cómo ver los cambios. |
| 40 | [Componentes OWL](frontend/frontend-js/Componentes-OWL.md) | Clase, estado reactivo, props, ciclo de vida y servicios de Odoo. |
| 41 | [Plantillas QWeb de cliente](frontend/frontend-js/Plantillas-QWeb-de-Cliente.md) | El lenguaje de plantillas de cada componente y cómo heredar una existente. |
| 42 | [SCSS y clases CSS](frontend/frontend-js/SCSS-y-Clases-CSS.md) | Estilos acotados, y cómo resolver los choques con Bootstrap y con Odoo. |

### [Systray](frontend/systray/README.md)

Cómo se añade un icono propio a la barra de navegación superior, con su propio componente Owl.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 43 | [Systray](frontend/systray/Systray.md) | El registro `systray`, el componente Owl, de dónde salen los datos y cómo se declara en el manifest. |

### [Bus de eventos de OWL](frontend/bus-de-eventos-owl/README.md)

Cómo dos componentes que no se conocen entre sí —por ejemplo, un botón de una vista y un icono del systray— se avisan de un cambio dentro de la misma pestaña del navegador.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 44 | [El bus de eventos de OWL (env.bus)](frontend/bus-de-eventos-owl/Bus-de-Eventos-OWL.md) | `trigger`, `useBus`, `patch()` y `record.load()`, con ejemplo guiado de principio a fin. |

---

## 4. [Proyecto y comunidad](proyecto-y-comunidad/README.md)

### [Hitos de proyecto](proyecto-y-comunidad/hitos-de-proyecto/README.md)

Cómo se marcan los puntos de entrega de un proyecto y, si el pedido de venta lo pide, cómo alcanzar un hito equivale a entregar —y poder facturar— una parte del pedido.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 45 | [Hitos de proyecto](proyecto-y-comunidad/hitos-de-proyecto/Hitos-de-Proyecto.md) | El concepto, la activación global y por proyecto, la herencia a subtareas y el campo que se vacía sin avisar. |
| 46 | [Facturación por hitos](proyecto-y-comunidad/hitos-de-proyecto/Facturacion-por-Hitos.md) | La cadena producto → línea de pedido → hito, los porcentajes y los errores que dan una factura equivocada. |

### [Contribuir un fix a Odoo y a la OCA](proyecto-y-comunidad/contribucion-a-odoo-y-oca/README.md)

Qué hacer cuando el bug no está en código propio: cómo se propone y se acepta una corrección en el núcleo de Odoo o en un módulo de la comunidad (OCA), y qué hacer mientras esa corrección todavía no ha llegado a una instalación real.

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 47 | [Contribuir un fix al núcleo de Odoo](proyecto-y-comunidad/contribucion-a-odoo-y-oca/Contribuir-un-Fix-al-Nucleo-de-Odoo.md) | El caso más estricto: el fabricante revisa cada cambio y exige firmar un acuerdo de contribución. |
| 48 | [Contribuir un fix a un módulo de la OCA](proyecto-y-comunidad/contribucion-a-odoo-y-oca/Contribuir-un-Fix-a-un-Modulo-OCA.md) | El caso más abierto: revisión por mantenedores de la comunidad, con linters automáticos más exigentes que compensan la ausencia de un único fabricante. |

---

> ¿Te interesa cómo un sistema separa los datos de varios clientes en una misma instalación? Échale un ojo a la guía de [multi-tenancy](../arquitectura-de-software/multi-tenancy/README.md). Y para que un asistente de IA consulte datos de Odoo, ver [Conectar Claude y Odoo](../ia/mcp/Conectar-Claude-y-Odoo.md).
