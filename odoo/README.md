# Odoo — Guía de tecnología

Colección sobre **Odoo** (el ERP de código abierto): qué es, dónde se aloja, cómo probar sin romper producción, cómo se desarrolla en el servidor y en el navegador, y cómo se contribuye al proyecto.

Está escrita para perfiles junior, sin dar por supuesta experiencia previa con Odoo ni con sistemas de gestión. Esta página es el mapa; el detalle de cada ficha y su orden de lectura están en el índice de cada colección.

---

## Colecciones

| Colección | Qué encontrarás |
|---|---|
| [Fundamentos](fundamentos/README.md) | Qué es Odoo, los módulos, los modelos de «persona» y el modo desarrollador. |
| [Hosting](hosting/README.md) | Las plataformas donde vive una instalación. De momento, [Odoo.sh](hosting/odoo-sh/README.md): ramas, builds, rebuilds, logs y acceso a los datos. |
| [Pruebas seguras](pruebas-seguras/README.md) | Entornos separados, copias neutralizadas y backups, en cualquier hosting. |
| [Backend](backend/README.md) | Desarrollo en el servidor: [modelos y datos](backend/modelos-y-datos/README.md) (incluido [`create`](backend/modelos-y-datos/Metodo-create.md)), [vistas y filtros](backend/vistas-y-filtros/README.md), [configuración](backend/configuracion/README.md), [notificaciones](backend/notificaciones/README.md) e [integración con sistemas externos](backend/integracion-con-sistemas-externos/README.md). |
| [Frontend](frontend/README.md) | El cliente web: assets, componentes Owl, plantillas QWeb, SCSS, systray y bus de eventos. |
| [Funcional](funcional/README.md) | Las aplicaciones de Odoo desde el uso. De momento, [hitos de proyecto](funcional/hitos-de-proyecto/README.md) y su facturación. |
| [Contribución](contribucion/README.md) | Cómo llevar un fix al núcleo de Odoo o a un módulo de la OCA. |

---

## Por dónde empezar

| Si tu caso es… | Recorrido |
|---|---|
| Empiezo de cero | [Fundamentos](fundamentos/README.md) → [Pruebas seguras](pruebas-seguras/README.md) |
| Voy a programar en el servidor | [Fundamentos](fundamentos/README.md) → [Modelos y datos](backend/modelos-y-datos/README.md) → [Vistas y filtros](backend/vistas-y-filtros/README.md) → el resto de [Backend](backend/README.md) |
| Voy a tocar el cliente web | [Fundamentos](fundamentos/README.md) → [Frontend](frontend/README.md) |
| Mantengo una instalación | [Pruebas seguras](pruebas-seguras/README.md) → [Hosting](hosting/README.md) → [El fichero odoo.conf](backend/configuracion/El-Fichero-odoo-conf.md) |
| Necesito conectar Odoo con otro sistema | [Integración con sistemas externos](backend/integracion-con-sistemas-externos/README.md) |
| He encontrado un bug que no es de mi código | [Contribución](contribucion/README.md) |

---

> ¿Te interesa cómo un sistema separa los datos de varios clientes en una misma instalación? Échale un ojo a la guía de [multi-tenancy](../arquitectura-de-software/multi-tenancy/README.md). Y para que un asistente de IA consulte datos de Odoo, ver [Conectar Claude y Odoo](../ia/mcp/Conectar-Claude-y-Odoo.md).
