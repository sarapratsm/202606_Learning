# IA — Guías

Cómo trabajar con modelos generativos desde el punto de vista de quien programa, en dos frentes.

En **texto**: qué información deben recibir los modelos de lenguaje (LLMs), cómo gestionarla cuando crece, cómo integrarlos en una aplicación que aguante producción y cómo usarlos para escribir código sin perder el control de lo que entra en el repositorio.

En **imagen generativa**: cómo funciona por dentro un modelo de difusión y cómo dejar de pedirle imágenes al azar para imponerle la estructura exacta que hace falta.

---

## Contenido

### [Ingeniería con LLMs](ingenieria-con-llms/README.md)
El recorrido completo en dos frentes: programar con IA (agentes de codificación, prompting, desarrollo dirigido por especificación, revisión de código generado y cómo empaquetar y distribuir las extensiones del agente con plugins y marketplaces) y construir software con LLMs (API, salidas estructuradas, tool use, agentes, MCP, evaluaciones, coste, seguridad).

### [MCP (Model Context Protocol)](mcp/README.md)
Cómo conectar Claude a tus propios sistemas: los mensajes del protocolo, la configuración en Claude Code, Claude Desktop, claude.ai y la API, cómo escribir un servidor en Python, sus riesgos de seguridad, y un caso completo para conectar Claude con Odoo.

### [Context Engineering](context-engineering/README.md)
Cómo diseñar y gestionar todo lo que recibe un LLM en cada llamada: ventana de contexto, RAG, memoria de agentes, compactación, aislamiento entre agentes y caché de *prompt*.

### [Ollama](ollama/README.md)
Cómo ejecutar modelos de lenguaje en tu propio equipo y usarlos desde código: instalar Ollama, llamar a su API REST (chat, opciones, esquema JSON), y elegir modelo según parámetros, cuantización y memoria; incluye la trampa del contexto que se recorta en silencio.

### [Imagen generativa](imagen-generativa/README.md)
Las familias de modelos generativos (VAE, GAN, CVAE y difusión), cómo funciona un modelo de difusión como Stable Diffusion (latente, denoising, VAE, semilla, guidance scale) y cómo imponerle una estructura concreta con ControlNet — el catálogo de preprocesadores, la calibración del peso y la ventana de control, y cómo apilar varios sin degradar el resultado.
