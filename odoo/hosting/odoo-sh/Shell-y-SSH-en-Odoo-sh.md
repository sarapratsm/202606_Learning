# Shell y SSH en Odoo.sh

## ¿Qué es?

La pestaña *Shell* de una rama de Odoo.sh abre, en el navegador, una terminal Linux dentro del contenedor donde corre esa rama. SSH es la forma de abrir esa misma terminal desde tu propio ordenador. Desde ella tienes `psql`, para consultar la base en SQL, y `odoo-bin shell`, para trabajar con el ORM de Odoo en Python.

Fuentes: [Odoo.sh: Branches](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/branches.html) y [Odoo.sh: Advanced](https://www.odoo.com/documentation/18.0/administration/odoo_sh/advanced.html), consultadas el 2026-12-14. El botón para autorizar tu IP no aparece en esas páginas: se describe tal como se ve en la interfaz. Los comandos están **sin ejecutar** para esta ficha.

## ¿Por qué existe?

Hay preguntas que la interfaz no responde bien: «¿cuántos productos no tienen marca?», «¿qué registro tiene este valor raro que rompe el informe?». Desde la web habría que abrir listados, filtrar y exportar. Desde una terminal es una consulta.

Además, la terminal está **en el mismo sitio que el problema**: mismo código, misma base, mismos logs. Es la herramienta de diagnóstico cuando algo falla en el servidor y no en local.

> Si conoces Docker, es como un `docker exec -it <contenedor> bash` sobre el contenedor de Odoo, con las herramientas ya instaladas y la base configurada.

## ¿Cuándo y para qué se usa?

- Consultas rápidas sobre los datos sin descargar nada.
- Diagnosticar un error leyendo los logs y los registros implicados.
- Actualizar un módulo o reiniciar el servicio en una rama de staging o desarrollo.
- Dejar que una herramienta de IA que trabaja en tu terminal explore el servidor por SSH.

## Cada rama tiene su Shell

La Shell es una pestaña **de cada rama**. Si abres la Shell con la rama de producción seleccionada, estás en producción; con staging, en staging. Odoo.sh pinta en **rojo** la Shell de producción como aviso.

La documentación lista estos comandos disponibles en la Shell:

| Comando | Para qué |
|---|---|
| `psql` | Consola SQL conectada a la base de esa rama. |
| `odoo-bin shell` | Consola Python con el entorno de Odoo (`env`) cargado. |
| `odoo-update` | Actualiza módulos. |
| `odoosh-restart` | Reinicia el servicio `http` o `cron`. |
| `lnav ~/logs/odoo.log` | Navega por el log del servidor. |
| `odoosh-storage` | Muestra el espacio usado por el contenedor. |

Las sesiones largas o inactivas se pueden cortar en cualquier momento, así que la Shell no sirve para procesos de horas.

## Consultar con `psql`

`psql` ya está conectado a la base de la rama: no pide usuario, contraseña ni nombre de base. Escribe una consulta y la tienes. Por ejemplo, cuántos productos hay de cada categoría:

```sql
SELECT c.name, count(*)
FROM product_template t
JOIN product_category c ON c.id = t.categ_id
GROUP BY c.name
ORDER BY count(*) DESC;
```

La salida es una tabla en la propia terminal:

```text
       name        | count
-------------------+-------
 All / Saleable    |   812
 All / Accesorios  |   143
```

Para orientarte, `\dt product*` lista las tablas que empiezan por `product` y `\d product_template` muestra las columnas de una. Los nombres de tabla son los del modelo con `_` en vez de `.`: `product.template` → `product_template`.

Ten en cuenta que algunos campos traducibles, como `name` en muchos modelos, se guardan en JSON por idioma desde Odoo 16. Para leerlos en un idioma: `t.name->>'es_ES'`.

### Si vas a modificar algo: transacción

La documentación es clara: cualquier sentencia que cambie datos, siempre dentro de una transacción, y probada antes en staging. Así puedes revisar el efecto antes de confirmarlo:

```sql
BEGIN;
UPDATE product_template SET active = false WHERE default_code LIKE 'OLD-%';
-- psql responde: UPDATE 37  ← ¿es el número que esperabas?
ROLLBACK;   -- o COMMIT; si todo cuadra
```

## Consultar con `odoo-bin shell`

`odoo-bin shell` arranca Odoo sin servidor web y te deja en un intérprete de Python con la variable `env`, la misma que usas en el código de un módulo. La ventaja sobre SQL es que trabajas con modelos, campos calculados y relaciones, no con tablas. Por ejemplo, los productos sin referencia interna:

```python
>>> products = env['product.template'].search([('default_code', '=', False)])
>>> len(products)
58
>>> products[:3].mapped('name')
['Funda universal', 'Cargador USB-C', 'Soporte coche']
```

Dos detalles importantes:

- **Se ejecuta como superusuario**, sin reglas de acceso: verás registros que un usuario normal no vería.
- **Los cambios no se guardan solos.** Al salir se descartan si no haces `env.cr.commit()`. En producción, eso es una red de seguridad: no la quites sin motivo.

## Conectarse por SSH

SSH te da la misma terminal pero en tu ordenador: con tu editor, tu historial y cualquier herramienta local.

Necesitas dos cosas. La primera, una **clave SSH pública** dada de alta en tu perfil de Odoo.sh. La segunda, permisos en el proyecto para esa rama. El comando tiene esta forma, y el panel lo muestra ya montado en el desplegable del botón de conexión de cada rama:

```bash
ssh <id-del-build>@<dominio-del-build>
# p. ej.: ssh 25004381@tienda-staging-25004381.dev.odoo.com
```

Cada build tiene su propio identificador: cuando la rama se reconstruye, cambia, así que copia siempre el comando del panel.

### Autorizar tu IP

En la interfaz actual, junto al acceso SSH hay una opción para **autorizar tu IP** («*allow my IP*»). Al aceptarla, tu dirección queda autorizada para conectarse por SSH **durante una hora**. Pasado ese tiempo hay que volver a autorizarla. Es un mecanismo de seguridad habitual: el puerto no queda abierto a todo internet, solo a quien lo ha pedido explícitamente y por poco tiempo.

### SSH y herramientas de IA

Como SSH funciona desde tu terminal, una herramienta de IA que trabaje en ella puede usarlo: le das el comando de conexión y le pides que revise algo en el servidor, como un log, una consulta o un fichero de configuración. En la práctica es parecido a descargarse el backup y tenerlo en local, pero sin descargar nada.

Comparado con un [conector MCP](../../../ia/mcp/Conectar-Claude-y-Odoo.md), SSH no requiere instalar nada en la base y llega a todo: SQL, Python y logs. Precisamente por eso es también más peligroso. Un MCP expone solo las herramientas que define y actúa con los permisos de un usuario de Odoo.

## Errores frecuentes

| Síntoma | Causa |
|---|---|
| `Permission denied (publickey)` | Tu clave pública no está en el perfil de Odoo.sh, o tu cliente SSH usa otra clave. Prueba con `ssh -i ~/.ssh/id_ed25519 ...`. |
| La conexión SSH no responde o se rechaza | La autorización de tu IP ha caducado (dura una hora) o has cambiado de red. Vuelve a autorizarla. |
| El comando SSH de ayer ya no funciona | La rama se ha reconstruido y el id del build ha cambiado. Copia el comando nuevo del panel. |
| Los cambios hechos en `odoo-bin shell` han desaparecido | Faltaba `env.cr.commit()`. |
| `psql` muestra `{"en_US": "...", "es_ES": "..."}` en un nombre | Es un campo traducible guardado como JSON. Usa `name->>'es_ES'`. |

## Buenas prácticas avanzadas

- **En producción, solo lectura.** Si tienes que corregir datos, prepara y prueba el cambio en staging, y en producción ejecútalo dentro de `BEGIN` comprobando el número de filas afectadas antes del `COMMIT`. Un `UPDATE` sin `WHERE` en producción no tiene botón de deshacer.
- **Prefiere `odoo-bin shell` a `psql` para escribir.** El ORM recalcula campos dependientes, respeta restricciones de Python y deja rastro en el *chatter*. Un `UPDATE` en SQL se salta todo eso y puede dejar totales, stocks o contadores incoherentes.
- **Limita lo que la IA puede hacer por SSH.** Indícale explícitamente que solo lea, conéctala a staging y no a producción, y revisa cada comando que proponga antes de aceptarlo. Una IA con SSH a producción tiene el mismo poder que tú.
- **Mira los logs antes que los datos.** `lnav ~/logs/odoo.log` con un filtro por `ERROR` o por la hora del fallo suele señalar el modelo y el registro exactos. Así la consulta posterior va directa al grano.

## Documentación oficial

- [Odoo.sh: Branches, sección Shell](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/branches.html): la lista de comandos de la Shell y el formato del comando SSH.
- [Odoo.sh: Advanced](https://www.odoo.com/documentation/18.0/administration/odoo_sh/advanced.html): `odoo-bin shell`, instalar y actualizar módulos desde la consola, y avisos para producción.
- [Documentación de `psql`](https://www.postgresql.org/docs/current/app-psql.html): los metacomandos (`\dt`, `\d`, `\x`) que hacen cómoda la consola.

## Recursos didácticos

- [Explainshell](https://explainshell.com/): desmenuza cualquier comando de terminal opción por opción. Útil para entender lo que propone una IA antes de ejecutarlo.
- [PostgreSQL Exercises](https://pgexercises.com/): ejercicios interactivos de SQL sobre PostgreSQL para soltarse con `JOIN` y `GROUP BY` antes de consultar una base real.

---

*En resumen: la Shell te sienta dentro del servidor de una rama, con `psql` para preguntar en SQL y `odoo-bin shell` para preguntar con el ORM; SSH te lleva al mismo sitio desde tu terminal, pero solo con tu clave y tu IP autorizada durante una hora.*
