# Seguridad — Guías

Fundamentos de seguridad aplicada que toda persona que desarrolla full-stack debería manejar, agrupados en tres bloques (**acceso**, **secretos** y **privacidad y legal**) más una colección transversal sobre algoritmos de hash.

---

## [Algoritmos de hash modernos](algoritmos-de-hash/README.md)
Qué algoritmo de hash usar en cada situación y por qué: las propiedades del hash criptográfico, las familias rápidas (SHA-2, SHA-3, BLAKE) frente a las funciones lentas para contraseñas (PBKDF2, bcrypt, scrypt, Argon2id), la sal y sus homónimos, las herramientas de .NET, y el criterio que lo decide todo — la entropía del secreto.

---

## [Acceso](acceso/README.md)

### [Autenticación y autorización](acceso/autenticacion-y-autorizacion/README.md)
Quién eres y qué puedes hacer: sesiones y tokens, JWT, OAuth2, OpenID Connect y control de acceso con RBAC, claims y ACL.

### [Protección del login](acceso/proteccion-del-login/README.md)
Cómo frenar la fuerza bruta y el DoS contra un endpoint de login en ASP.NET Core: límite de intentos por IP y por cuenta con backoff, el diccionario en memoria que crece sin cota, y cómo obtener la IP real del cliente detrás de un reverse proxy sin abrir un bypass.

---

## [Secretos](secretos/README.md)

### [Gestión de secretos en desarrollo](secretos/gestion-de-secretos-en-desarrollo/README.md)
Cómo manejar claves de API, contraseñas y claves de cifrado sin que acaben en git: por qué se separan del código, qué hacer cuando una ya tocó un commit, user-secrets de .NET y el orden de precedencia de la configuración, y el cifrado en reposo de credenciales con AES-GCM y su clave maestra.

### [Secretos en llamadas salientes](secretos/secretos-en-llamadas-salientes/README.md)
El complemento en runtime: cómo evitar filtrar una credencial al usarla para llamar a una API externa (logs, redirects, URLs de terceros, TLS).

---

## [Privacidad y legal](privacidad-y-legal/README.md)

### [Cookies y datos personales](privacidad-y-legal/cookies-y-datos-personales/README.md)
Qué puede guardar una web en el navegador y qué datos puede recoger sobre las personas: los atributos de una cookie, cuáles necesitan consentimiento y cómo debe ser el aviso, y el RGPD aplicado a formularios, registros del servidor y proveedores externos (qué es un dato personal, base legal, derechos y plazos).

### [Textos legales en webs](privacidad-y-legal/textos-legales-en-webs/README.md)
Qué textos debe tener una web (aviso legal, política de privacidad, política de cookies y condiciones) y quién puede evaluarlos: quién responde de ellos, qué perfil profesional y qué titulación hacen falta para revisarlos, y qué autoridades los controlan.
