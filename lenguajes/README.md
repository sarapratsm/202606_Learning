# Lenguajes y runtimes — Guías

Fundamentos de lenguajes y plataformas de ejecución, previos a cualquier framework concreto.

---

## Contenido

### [C# y .NET](csharp-dotnet/README.md)
El lenguaje C# moderno, el runtime de .NET, MSBuild como sistema de build y NuGet para las dependencias; atributos y cancelación cooperativa con `CancellationToken`; y la configuración tipada de una aplicación .NET con el patrón Options (`Microsoft.Extensions.Options`).

### [C y programación de sistemas POSIX](c/README.md)
Programación de sistemas en C: procesos (`fork`, `exec`, `wait`) y E/S con descriptores, comunicación entre procesos (tuberías, colas de mensajes y señales), hilos con `pthread` y su sincronización (mutex, variables de condición, semáforos), y *sockets* TCP con los tres modelos de servidor. Incluye las chuletas originales en PDF.

### [JavaScript](javascript/README.md)
Características del lenguaje JavaScript moderno, independientes de cualquier framework: la sintaxis de propagación (*spread*) y las propiedades abreviadas para construir y copiar objetos.
