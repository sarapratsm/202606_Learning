# Acceso a los datos en Odoo.sh

## ¿Qué es?

Es el mapa de las vías que ofrece Odoo.sh, la plataforma alojada de Odoo, para llegar a los datos de un proyecto. Son cuatro: la interfaz web, una copia descargada de la base, la consola del servidor (Shell o SSH) y un conector para una IA. Esta ficha explica cuándo conviene cada una. Las dos siguientes de la colección desarrollan las vías técnicas.

Fuentes: documentación de Odoo.sh 18.0, páginas [Branches](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/branches.html), [Settings](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/settings.html) y [Advanced](https://www.odoo.com/documentation/18.0/administration/odoo_sh/advanced.html), consultadas el 2026-12-14. Lo que no sale de ellas se marca como observado en la interfaz.

## ¿Por qué existe?

Al llegar a un proyecto Odoo que ya está en marcha, casi siempre surge una pregunta parecida: «¿qué entiende este cliente por *marca* o *modelo*?» o «¿por qué esta factura sale con este importe?». La respuesta está en los datos, y en Odoo.sh no hay un único servidor de base de datos al que conectarse con un cliente SQL, como pasaría en una instalación propia. La plataforma gestiona los servidores y da acceso controlado a través de su panel.

La idea clave es sencilla: **Odoo es un programa que corre sobre una base de datos PostgreSQL**. Puedes mirar esos datos desde arriba, con la aplicación, o desde abajo, con la base. Cada vía de acceso es un punto distinto de esa escala.

> Si vienes del mundo web, piensa en una aplicación desplegada en un PaaS como Heroku: tienes la web, puedes descargar un volcado de la base, abrir una consola en el contenedor o conectarte por SSH, pero no administras la máquina.

## ¿Cuándo y para qué se usa?

- **Entender un proyecto al incorporarte.** Ver cómo están configurados los productos, qué campos se usan y qué datos reales hay.
- **Diagnosticar un error.** Encontrar el registro concreto que provoca un fallo, algo que a veces no se ve desde la interfaz.
- **Reproducir un problema en local.** Probar un desarrollo contra datos realistas sin tocar el servidor.
- **Consultas puntuales.** Contar registros, buscar duplicados o comprobar un valor que la interfaz no muestra.

## Primero, en qué rama estás

En Odoo.sh cada rama de Git tiene su propia base de datos y una de tres etapas. El detalle está en [Entornos: desarrollo, staging y producción](../../pruebas-seguras/Entornos-dev-staging-produccion.md#odoosh-como-alternativa-gestionada). Para acceder a datos lo que importa es esto:

| Etapa | Datos | ¿Se puede tocar sin miedo? |
|---|---|---|
| **Producción** | Los reales, los que usa el cliente. | No. Cualquier cambio es real e inmediato. |
| **Staging** | Copia **neutralizada** de producción: sin acciones planificadas y con el correo saliente interceptado. | Sí. Para eso existe: datos realistas sin consecuencias. |
| **Desarrollo** | Base nueva con datos de demostración. | Sí, pero no tiene los datos del cliente. |

La regla práctica: **para entender o probar, staging**. Producción solo para mirar, y con cuidado.

Todas las vías que siguen son **por rama**. En el panel del proyecto (`https://www.odoo.sh/project/<proyecto>/branches`) eliges la rama a la izquierda, y las pestañas de arriba (*History*, *Mails*, *Shell*, *Editor*, *Monitor*, *Logs*, *Backups*...) actúan sobre esa rama. La Shell de staging no es la de producción.

## Las cuatro vías

### 1. La interfaz web de Odoo

Es la más simple: abres la base de staging (botón *Connect* de la rama) y navegas como lo haría el cliente. Con el [modo desarrollador](../../fundamentos/Modo-Desarrollador.md) activado ves además los nombres técnicos de los campos, los modelos y las vistas.

Sirve para entender el negocio: cómo están dados de alta los productos, qué categorías existen, qué hace un flujo. No sirve para consultas masivas ni para ver lo que la interfaz no muestra.

### 2. Una copia de la base en local

Desde la pestaña *Backups* descargas un volcado de la base y lo restauras en tu Odoo local. Tienes una copia completa, sin límite de tiempo y sin riesgo para nadie. Se explica en [Descargar y restaurar un backup de Odoo.sh](Descargar-y-Restaurar-un-Backup-de-Odoo-sh.md).

### 3. La consola del servidor: Shell y SSH

La pestaña *Shell* abre en el navegador una terminal dentro del contenedor de esa rama, con `psql` (SQL directo) y `odoo-bin shell` (Python con el ORM de Odoo). Con SSH llegas a esa misma terminal desde tu ordenador, y por tanto también desde una herramienta de IA que trabaje en tu terminal. Se explica en [Shell y SSH en Odoo.sh](Shell-y-SSH-en-Odoo-sh.md).

### 4. Un conector MCP para una IA

Un servidor MCP deja que un asistente como Claude consulte Odoo con herramientas propias, a través de la API y con un usuario de integración. Hay que instalarlo o configurarlo en cada base: no viene de serie. Se trata en [Conectar Claude y Odoo con MCP](../../../ia/mcp/Conectar-Claude-y-Odoo.md).

## Cómo elegir

| Necesidad | Vía recomendada | Por qué |
|---|---|---|
| Entender cómo trabaja el cliente | Interfaz web de staging | Ves los datos como los ve quien los usa. |
| Probar un desarrollo con datos reales | Backup restaurado en local | Sin caducidad, sin red y sin afectar a nadie. |
| Diagnosticar un error que solo pasa en el servidor | Shell de la rama afectada | Mismo código, misma base, mismos logs. |
| Consultas SQL rápidas sin montar nada | Shell (`psql`) en staging | Inmediato, y se puede descartar. |
| Que una IA explore los datos por ti | SSH, o MCP si ya está instalado | SSH no requiere instalar nada en la base. MCP da herramientas acotadas y permisos de un usuario de Odoo. |

## Roles: qué te deja hacer el proyecto

Las colaboraciones de un proyecto Odoo.sh tienen un rol, que asigna quien administra el proyecto desde *Settings*:

| Rol | Qué dice la documentación |
|---|---|
| **Admin** | Acceso completo a todas las herramientas. Solo este rol ve los ajustes del proyecto y el registro de auditoría. |
| **Tester** | Trabaja en staging y desarrollo, con copias de datos de producción, pero no llega a la base de producción con las herramientas de Odoo.sh. |
| **Developer** | Es el rol por defecto al añadir a alguien. No puede conectarse a las bases de producción ni de staging, y tampoco usar allí la Shell ni ver los logs. |

> La tabla de permisos de la página de *Settings* lo concreta: *Shell* en staging es para Tester y Admin; *Shell* y *Backups* de producción, solo para Admin. Los permisos se muestran con círculos verdes y rojos, que se pierden si copias la tabla como texto. Si una pestaña no te aparece, lo primero es comprobar tu rol con quien administra el proyecto.

## Errores frecuentes

| Síntoma | Causa probable |
|---|---|
| No ves la pestaña *Backups* o *Shell* de producción | Tu rol no da acceso. Pide el cambio a quien administra el proyecto. |
| La base de staging ha desaparecido | Las bases de staging se borran automáticamente al mes. Hay que reconstruir la rama. |
| Has hecho una consulta y los datos «no cuadran» con lo que dice el cliente | Estás en staging, que es una foto del día en que se copió producción, no los datos de hoy. |
| Has modificado datos pensando que era staging | Estabas en la Shell de producción. Odoo.sh la marca en rojo precisamente por eso. |

## Buenas prácticas avanzadas

- **Comprueba la rama antes de cada comando, no solo al abrir.** Con varias pestañas de Shell abiertas es fácil escribir en la equivocada. Lo profesional es mirar siempre el *prompt* o el color, y trabajar en producción solo con consultas `SELECT`.
- **Staging envejece: recréalo cuando necesites datos frescos.** Una base de staging es una copia del día en que se creó. Si vas a diagnosticar algo que pasó ayer en producción, reconstruye staging antes de buscar, o descarga un backup reciente de producción.
- **Prefiere la vía menos potente que resuelva la pregunta.** La interfaz respeta permisos y validaciones; `odoo-bin shell` respeta el ORM pero se salta los permisos de usuario; `psql` se lo salta todo. Cuanto más abajo, más fácil es dejar datos incoherentes.
- **Un backup descargado contiene datos personales del cliente.** Trátalo como información confidencial: no lo subas a repositorios ni a servicios externos y bórralo cuando ya no lo necesites.

## Documentación oficial

- [Odoo.sh: Branches](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/branches.html): las etapas, cada pestaña de una rama (Shell, Backups, Logs...) y el comando SSH. Es la página principal para todo lo de esta colección.
- [Odoo.sh: Settings](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/settings.html): colaboraciones y roles, con su tabla de permisos.
- [Odoo.sh: Advanced](https://www.odoo.com/documentation/18.0/administration/odoo_sh/advanced.html): uso de la Shell y avisos sobre trabajar en producción.

---

*En resumen: en Odoo.sh puedes mirar los datos desde arriba (la web), llevártelos (el backup) o bajar al servidor (Shell y SSH); elige siempre la rama de staging y la vía menos potente que responda tu pregunta.*
