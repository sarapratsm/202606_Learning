# Descargar y restaurar un backup de Odoo.sh

## ¿Qué es?

Es el procedimiento para bajar una copia de la base de datos de un proyecto Odoo.sh, desde la pestaña *Backups*, y cargarla en un Odoo local. Así tienes en tu ordenador un duplicado de los datos del cliente.

Fuentes: [Odoo.sh: Branches](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/branches.html) (consultada el 2026-12-14) para la política de backups. Las opciones del diálogo de descarga no figuran en las páginas consultadas: se describen tal como aparecen en la interfaz. Los comandos de restauración son los genéricos de PostgreSQL y Odoo y están **sin ejecutar** para esta ficha. El mecanismo de fondo se detalla en [Backups y restauración](../../pruebas-seguras/Backups-y-Restauracion.md).

## ¿Por qué existe?

Entrar en el servidor para cada consulta es lento y tiene riesgos. Una copia local no caduca y no depende de la red. Además, puedes romperla sin consecuencias: si algo sale mal, la borras y vuelves a restaurar. También es la única forma de depurar con tu IDE y tus *breakpoints* contra datos reales.

> Si has trabajado con cualquier base de datos, es lo mismo que pedir un `pg_dump` de producción para tenerlo en tu máquina, solo que Odoo.sh te lo da empaquetado con un botón.

## ¿Cuándo y para qué se usa?

- Para explorar un proyecto al incorporarte, con tiempo y sin miedo a tocar nada.
- Para reproducir en local un error que solo pasa con los datos del cliente.
- Para probar un desarrollo o una migración antes de subirlos a staging.

## Qué backups ofrece Odoo.sh

Según la documentación:

| Rama | Backups automáticos | Backups manuales |
|---|---|---|
| Producción | Diarios. Se conservan 7 diarios, 4 semanales y 3 mensuales. | Sí. Duran tres días. |
| Staging | No. Se puede restaurar en ella un backup de producción. | Sí. Duran tres días. |
| Desarrollo | No. | No. |

Además, Odoo.sh hace un backup automático de tipo *Update* cada vez que un commit cambia la versión de módulos o las dependencias de Python. Los backups mensuales están en servidores aparte: para recuperarlos hay que pedirlo al soporte de Odoo.

## Descargar el backup

En el panel del proyecto, elige la rama (normalmente producción, que es la que tiene backups diarios) y abre la pestaña *Backups*. Cada backup de la lista tiene un botón de descarga.

Al descargar, la interfaz pregunta si quieres incluir el **filestore**:

- **El filestore** es la carpeta donde Odoo guarda los ficheros adjuntos: PDFs, imágenes de productos, documentos subidos... No viven en la base de datos sino en disco, y por eso se pueden dejar fuera.
- **Sin filestore** el fichero es mucho más pequeño y basta para casi todo: consultar datos, entender la configuración o depurar lógica. Lo que se pierde es que los adjuntos e imágenes darán error al abrirlos.
- **Con filestore** solo hace falta si lo que investigas tiene que ver con los propios ficheros: un informe que incrusta imágenes, un adjunto que no se genera...

Según la versión de la interfaz, el diálogo también puede ofrecer descargar la copia **neutralizada** («para pruebas») o **exacta**. Para trabajar en local, elige la neutralizada. Si solo hay versión exacta, neutralízala tú al restaurar (más abajo).

El resultado es un ZIP con la misma estructura que genera el gestor de bases de Odoo:

```text
tienda_prod_2026-12-14.zip
├── dump.sql          ← la base de datos en SQL plano
├── manifest.json     ← versión de Odoo, de PostgreSQL y módulos instalados
└── filestore/        ← solo si lo has pedido
```

## Restaurar en local

Hay dos caminos. Los dos llevan a una base nueva en tu PostgreSQL local; en los ejemplos se llama `tienda_copia`.

### Con el gestor de bases de Odoo

Con tu Odoo local arrancado, abre `http://localhost:8069/web/database/manager` y pulsa *Restore Database*. Pide la contraseña maestra (`admin_passwd` de tu `odoo.conf`), el ZIP, el nombre de la base nueva y si es una copia. Marca **«This database is a copy»**: así Odoo le asigna un identificador nuevo y no se confunde con la original.

Es lo más cómodo, pero el gestor carga el ZIP entero en el servidor y se atasca con bases grandes.

### Por línea de comandos

Con bases grandes, o si prefieres control, hazlo a mano. Primero descomprime y crea la base vacía:

```bash
unzip tienda_prod_2026-12-14.zip -d tienda_backup
createdb tienda_copia
```

Después carga el SQL. Tarda de segundos a muchos minutos según el tamaño:

```bash
psql -d tienda_copia -f tienda_backup/dump.sql > /dev/null
```

Si descargaste el filestore, cópialo a la carpeta de datos de tu Odoo, en una subcarpeta con el **nombre de la base nueva**. La carpeta de datos la marca `data_dir` en `odoo.conf`. Por defecto en Linux es `~/.local/share/Odoo`:

```bash
mkdir -p ~/.local/share/Odoo/filestore
cp -r tienda_backup/filestore ~/.local/share/Odoo/filestore/tienda_copia
```

### Neutralizar antes de arrancar

Si la copia no venía neutralizada, desactiva lo que puede salir al mundo real (correos, acciones planificadas, pasarelas de pago) **antes** de arrancar Odoo con ella:

```bash
./odoo-bin -c odoo.conf -d tienda_copia neutralize
```

Este subcomando existe desde Odoo 16. Qué desactiva exactamente se explica en [Neutralizar la base de datos](../../pruebas-seguras/Neutralizar-Base-de-Datos.md). Después ya puedes arrancar Odoo con `-d tienda_copia` y entrar.

## Errores frecuentes

| Síntoma | Causa |
|---|---|
| Odoo arranca, pero falla al cargar módulos (`ModuleNotFoundError` o módulos «no encontrados») | Tu `addons_path` local no tiene los mismos módulos (propios, de la OCA o Enterprise) que el proyecto. Revisa `modules` en `manifest.json`. |
| Error al cargar `dump.sql` por versión de PostgreSQL | La copia viene de una versión de PostgreSQL más nueva que la tuya. Mira `pg_version` en `manifest.json`. |
| Imágenes rotas y adjuntos que no abren | Descargaste sin filestore, o lo copiaste a una carpeta con otro nombre que el de la base. |
| No puedes entrar con tu usuario | Las contraseñas son las de producción. Cámbiala con `odoo-bin shell` o pide acceso al administrador del proyecto. |
| Llegan correos a clientes desde tu portátil | La copia era exacta y no la neutralizaste. Para Odoo de inmediato. |

## Buenas prácticas avanzadas

- **Lee `manifest.json` antes de restaurar.** Te dice la versión exacta de Odoo y de PostgreSQL y la lista de módulos instalados. Dos minutos de lectura ahorran media hora de errores de arranque por un módulo que no tienes en local.
- **Restaura siempre en una base nueva con un nombre que grite «copia».** Algo como `tienda_copia_1214`. Nunca reutilices el nombre de producción: así ningún script ni marcador del navegador te lleva por error a la base equivocada.
- **Guarda la base recién restaurada como plantilla.** Con `createdb -T tienda_copia tienda_prueba` tienes una base desechable en segundos. Si una prueba la rompe, la borras y clonas otra, sin volver a cargar el SQL.
- **Sin filestore por defecto, y borra los volcados al terminar.** Además de ocupar menos, un backup sin adjuntos expone menos datos sensibles. Cualquier copia en tu disco es responsabilidad tuya.

## Documentación oficial

- [Odoo.sh: Branches](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/branches.html): la política de backups por etapa (frecuencia, conservación, backups manuales).
- [`pg_dump` y `psql` (PostgreSQL)](https://www.postgresql.org/docs/current/backup-dump.html): cómo se crea y se carga un volcado SQL plano, para cuando la restauración falla.
- [Command-line interface: neutralize (Odoo)](https://www.odoo.com/documentation/18.0/developer/reference/cli.html): referencia de `odoo-bin` y sus subcomandos, entre ellos `neutralize` y `shell`.

---

*En resumen: descarga el backup sin filestore, restáuralo en una base nueva con nombre de copia, neutralízalo antes de arrancar y tendrás producción en tu portátil sin poner nada en riesgo.*
