# Learning — Guías de tecnología

Colección personal de guías de tecnología en español, organizadas por categoría (y, en las categorías grandes, en subcarpetas temáticas con su propio índice). Cada carpeta de tema es autónoma: un README-índice y una ficha por tecnología o concepto, pensadas para leerse sin conocer ningún proyecto concreto. Empiezan por una introducción accesible y desarrollan el tema con la profundidad que pida, siempre con ejemplos de código guiados.

---

## Categorías

### [Arquitectura de software](arquitectura-de-software/README.md)
- Clean Architecture
- Patrones de diseño
- Domain-Driven Design
- Multi-tenancy
- Tipos de APIs y diseño y mantenimiento de contratos

### [Desarrollo web](desarrollo-web/README.md)
- **Backend con .NET:** ASP.NET Core desde cero (novedades sobre .NET Core, atributos, modelos de programación web y despliegue), transición desde C# WPF a la web y correo transaccional
- **Frontend:** stack con React, Vite y TypeScript, eventos del DOM (jerarquía Event, UIEvent, MouseEvent y PointerEvent), accesibilidad con WCAG, efecto parallax con CSS e integración de un manual de usuario dentro de una app React
- **Publicación:** SEO técnico, direcciones web y metadatos (canónica, hreflang, robots.txt, sitemap, Open Graph, JSON-LD y redirecciones), webs multiidioma e imágenes y derechos de autor

### [Lenguajes y runtimes](lenguajes/README.md)
- Fundamentos de C# y .NET (lenguaje, runtime, MSBuild y NuGet)
- Características avanzadas del lenguaje (atributos y metaprogramación)
- Características de JavaScript moderno (spread y propiedades abreviadas)
- Programación de sistemas en C con POSIX (procesos, comunicación entre procesos, hilos y sincronización, y sockets TCP)

### [Bases de datos](bases-de-datos/README.md)
- PostgreSQL
- Acceso a datos en .NET
- Caching con Redis
- Migraciones de esquema
- Bases de datos documentales (MongoDB)

### [Testing](testing/README.md)
- Testing en .NET (xUnit, Shouldly, NSubstitute)
- Fixtures y configuración de pruebas
- Testcontainers y pruebas de integración
- Testing end-to-end (E2E) con Playwright
- Metodologías guiadas por pruebas y especificaciones (TDD, BDD y SDD)

### [DevOps y control de versiones](devops/README.md)
- Git
- CI/CD
- GitHub: administración de organizaciones (permisos, equipos, rulesets, seguridad y gobierno) y Dependabot (actualización automática de dependencias, alertas de seguridad y fusión automática)
- Docker
- Despliegue en un VPS propio (proxy inverso, HTTPS, backups, VPN)
- Almacenamiento de objetos con Cloudflare R2
- Observabilidad
- Mensajería asíncrona

### [Seguridad](seguridad/README.md)
- Algoritmos de hash modernos
- Autenticación y autorización (OAuth2, OIDC, JWT)
- Límite de intentos de login (por IP y por cuenta, y resolución de IP real tras reverse proxy)
- Cookies y datos personales (consentimiento y RGPD)
- Textos legales web y marco de evaluación
- Manejo seguro de secretos (almacenamiento en desarrollo y prevención de fugas en llamadas salientes)

### [Redes](redes/README.md)
- Conexiones remotas
- Carpetas compartidas y almacenamiento en red (NAS)
- SSH
- VPN y túneles seguros

### [Odoo](odoo/README.md)
- Fundamentos de arquitectura del ERP
- Entornos de prueba seguros sobre bases de datos en producción
- Hosting en Odoo.sh: ramas, builds, rebuilds y logs, y acceso a los datos de un proyecto (backups en local, Shell con psql y odoo-bin shell, SSH)
- Búsquedas y filtros avanzados (dominios, search panel, filtros dinámicos)
- Gestión de parámetros de configuración (odoo.conf, parámetros del sistema, ajustes, IDs externos)
- Mecanismos de notificación (avisos flotantes, excepciones, chatter, seguidores, plantillas de correo, actividades, bus en tiempo real, push del navegador y acciones automatizadas)
- Botones de acción (type="object") y ejecución de lógica desde vistas
- Herencia de vistas con xpath
- Frontend del cliente web (assets, componentes Owl, plantillas QWeb de cliente y SCSS)
- Integración en el systray (iconos personalizados en la barra superior)
- Bus de eventos de OWL (env.bus) para reactividad e intercomunicación de componentes
- Flujo de contribución de fixes al núcleo de Odoo y módulos de OCA
- Hitos de proyecto, entregables y facturación
- Integración con sistemas externos (API externa JSON-2/XML-RPC, claves de API, endpoints REST con controladores, llamadas salientes y manejo robusto de errores)

### [IA](ia/README.md)
- Ingeniería con LLMs (desarrollo asistido con agentes de código, plugins y marketplaces)
- Construcción de software con modelos (APIs, tool use, sistemas multiagente, MCP, evaluaciones, costes y seguridad)
- MCP en profundidad (protocolo, configuración en Claude, servidores propios, seguridad y conexión de Claude con Odoo)
- Context engineering (diseño, optimización y gestión del contexto en prompts)
- Ollama (modelos de lenguaje locales: instalación, API REST, elección de modelo y rendimiento)
- Imagen generativa: VAE, GAN y CVAE, modelos de difusión (Stable Diffusion) y control estructural con ControlNet (preprocesadores, pesos, ventanas de control y multi-ControlNet)

---

## Otros contenidos del repositorio

Lo que no son guías vive en [`_meta/`](_meta/) y en [`.claude/`](.claude/), para que en la raíz solo queden las categorías:

- [Configuración de Claude Code](_meta/claude/README.md): copia de la configuración personal (instrucciones, ajustes, línea de estado y memoria).
- [Skill `crear-tutorial`](.claude/skills/crear-tutorial/SKILL.md): metodología para añadir nuevas guías a este repositorio. Es global: `~/.claude/skills/crear-tutorial` es un enlace a esta carpeta (ver [cómo recrearlo](_meta/claude/README.md#la-skill-crear-tutorial)).
- [PENDIENTES.md](_meta/PENDIENTES.md): temas que aún no están escritos.
- [REESCRITURA.md](_meta/REESCRITURA.md): documento de trabajo de la conversión de las colecciones al formato de guía completa.
