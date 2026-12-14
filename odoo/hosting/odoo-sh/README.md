# Acceso a los datos en Odoo.sh — Guía de tecnología

Guía sobre **cómo llegar a los datos de un proyecto alojado en Odoo.sh**, la plataforma gestionada de Odoo. Cubre desde la interfaz web hasta una copia en local o la consola del servidor. Está pensada para perfiles backend que se incorporan a un proyecto ya en marcha y necesitan entender sus datos, o diagnosticar un error que solo ocurre en el servidor.

Da por sabidos los [fundamentos](../../fundamentos/README.md) y conviene haber leído [Entornos: desarrollo, staging y producción](../../pruebas-seguras/Entornos-dev-staging-produccion.md), donde se explican las etapas de las ramas de Odoo.sh.

---

## Orden de lectura recomendado

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 1 | [Acceso a los datos en Odoo.sh](Acceso-a-los-Datos-en-Odoo-sh.md) | El mapa: las cuatro vías de acceso, en qué rama usarlas y qué te deja hacer tu rol. |
| 2 | [Descargar y restaurar un backup de Odoo.sh](Descargar-y-Restaurar-un-Backup-de-Odoo-sh.md) | La vía más segura: una copia de la base en tu ordenador, con o sin filestore. |
| 3 | [Shell y SSH en Odoo.sh](Shell-y-SSH-en-Odoo-sh.md) | La vía más directa: `psql` y `odoo-bin shell` en el servidor, y SSH con IP autorizada, también para herramientas de IA. |

---

> Para el detalle de cómo funciona por dentro un backup de Odoo, ver [Backups y restauración](../../pruebas-seguras/Backups-y-Restauracion.md). Y para que una IA consulte Odoo con herramientas acotadas en vez de por SSH, ver [Conectar Claude y Odoo con MCP](../../../ia/mcp/Conectar-Claude-y-Odoo.md).
