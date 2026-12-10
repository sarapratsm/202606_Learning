# MCP (Model Context Protocol) — Guía de tecnología

Cómo conectar Claude a tus propios sistemas con MCP, el protocolo estándar para que una aplicación con un modelo de lenguaje descubra y use herramientas y datos externos: qué mensajes se intercambian, cómo se configura en cada producto de Claude, cómo se escribe un servidor, qué riesgos de seguridad trae, y un caso completo de principio a fin: **conectar Claude con Odoo**.

Está pensada para perfiles backend que ya saben qué es una API y han usado algún asistente de IA, pero no han conectado ninguno a un sistema real. Los ejemplos usan Python con el SDK oficial y un escenario común: el catálogo y los pedidos de una tienda online.

---

## Orden de lectura recomendado

### 1. Entender y usar MCP

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 1 | [Fundamentos de MCP](Fundamentos-de-MCP.md) | Host, cliente y servidor; las primitivas; los mensajes JSON-RPC reales y los dos transportes. El modelo mental sin el que el resto son recetas. |
| 2 | [Conectar servidores MCP a Claude](Conectar-Servidores-MCP-a-Claude.md) | Dónde se configura un servidor en Claude Code, Claude Desktop, claude.ai y la API, con qué ámbitos y sin versionar secretos. |

### 2. Construir y asegurar un servidor

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 3 | [Escribir un servidor MCP](Escribir-un-Servidor-MCP.md) | FastMCP en Python: herramientas bien descritas y acotadas, recursos, *prompts*, el inspector y el paso de stdio a HTTP. |
| 4 | [Seguridad en MCP](Seguridad-en-MCP.md) | Inyección indirecta, servidores de terceros, privilegio mínimo y autenticación de servidores HTTP. Antes de conectar nada que importe. |

### 3. Caso práctico

| # | Archivo | Por qué leerlo aquí |
|---|---|---|
| 5 | [Conectar Claude y Odoo](Conectar-Claude-y-Odoo.md) | Todo lo anterior aplicado a un ERP: usuario de integración, servidor sobre la API JSON-2, herramientas de lectura y de borradores, y configuración en Claude Code y Desktop. |

---

<details>
<summary>Ver todos los archivos</summary>

- [Fundamentos de MCP](Fundamentos-de-MCP.md)
- [Conectar servidores MCP a Claude](Conectar-Servidores-MCP-a-Claude.md)
- [Escribir un servidor MCP](Escribir-un-Servidor-MCP.md)
- [Seguridad en MCP](Seguridad-en-MCP.md)
- [Conectar Claude y Odoo](Conectar-Claude-y-Odoo.md)

</details>

---

> Piezas relacionadas: la ficha [MCP](../ingenieria-con-llms/MCP.md) de Ingeniería con LLMs explica cuándo compensa MCP frente a una herramienta local, y [Salidas estructuradas y tool use](../ingenieria-con-llms/Salidas-Estructuradas-y-Tool-Use.md) cómo usa el modelo las herramientas. Para el lado de Odoo, la colección [Integración de Odoo con sistemas externos](../../odoo/backend/integracion-con-sistemas-externos/README.md) cubre la API externa y las claves en detalle.
