# Sockets TCP en C

## ¿Qué es?

Un *socket* es el extremo de una comunicación por red: el sistema operativo lo representa como un descriptor de fichero sobre el que se lee y se escribe, igual que sobre un fichero o una tubería. La API de *sockets* de Berkeley (`socket`, `bind`, `listen`, `accept`, `connect`) es la forma estándar de programar clientes y servidores TCP en C, y la base sobre la que están construidas las bibliotecas de red de cualquier lenguaje.

## ¿Por qué existe?

Las tuberías y las colas de mensajes solo comunican procesos de la **misma máquina** ([Comunicación entre procesos](Comunicacion-entre-Procesos.md)). Para hablar con otra máquina hace falta una dirección (IP y puerto), un protocolo que garantice que los datos llegan completos y en orden (TCP) y una forma de que un servidor atienda a muchos clientes.

Los *sockets* reutilizan la idea del descriptor: una vez establecida la conexión, `read` y `write` funcionan igual que con un fichero. Lo nuevo es el establecimiento de la conexión y la decisión de cómo atender a varios clientes a la vez.

> Si has usado `HttpClient` en .NET o `fetch` en JavaScript, debajo hay exactamente esto: un `socket`, un `connect` al puerto 443 y una serie de `write` y `read`. HTTP es solo un acuerdo sobre qué bytes enviar por ese canal.

## ¿Cuándo y para qué se usa?

- **Servidores y clientes con protocolo propio**: un servicio de pedidos que recibe peticiones binarias, un servidor de chat, un juego en red.
- **Entender lo que hacen las capas superiores**: por qué un servidor tiene un máximo de conexiones, qué es un puerto «ya en uso», por qué una conexión se queda colgada.
- **Material docente y sistemas empotrados**, donde no hay un framework de red por encima.

---

## Conceptos previos

- **IP y puerto**: la IP identifica la máquina; el puerto (0-65535), el programa dentro de ella. Un servidor «escucha» en un puerto; el cliente se conecta a IP + puerto. Lo desarrolla [Red local e IP](../../redes/redes-y-acceso-remoto/Red-local-e-IP.md).
- **TCP**: protocolo orientado a conexión. Garantiza que los bytes llegan completos, sin duplicar y en orden, pero es un **flujo de bytes**, no de mensajes: lo que se envía con un `write` puede llegar en dos `read`, o dos `write` en uno solo.
- **Orden de bytes de red**: los números en las cabeceras de red van en *big-endian*. `htons` (*host to network short*) convierte un puerto al formato de red; `ntohs` hace lo contrario. Olvidarlo da puertos que «no responden».

## El servidor paso a paso

Un servidor TCP pasa siempre por las mismas cuatro llamadas. El ejemplo es un servidor de pedidos en el puerto 8080.

**1. Crear el *socket*.** `AF_INET` es IPv4 y `SOCK_STREAM` es TCP:

```c
#include <arpa/inet.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

int servidor = socket(AF_INET, SOCK_STREAM, 0);
if (servidor == -1) { perror("socket"); return 1; }
```

**2. Asociarlo a una dirección y un puerto (`bind`).** La dirección se describe con `struct sockaddr_in`:

```c
int si = 1;
setsockopt(servidor, SOL_SOCKET, SO_REUSEADDR, &si, sizeof si);   // ver «Errores frecuentes»

struct sockaddr_in direccion = {0};
direccion.sin_family = AF_INET;
direccion.sin_addr.s_addr = htonl(INADDR_ANY);   // escuchar en todas las interfaces
direccion.sin_port = htons(8080);

if (bind(servidor, (struct sockaddr *)&direccion, sizeof direccion) == -1) {
    perror("bind");
    return 1;
}
```

**3. Ponerlo a escuchar (`listen`).** El segundo argumento es el tamaño de la cola de conexiones pendientes de aceptar:

```c
if (listen(servidor, 16) == -1) { perror("listen"); return 1; }
```

**4. Aceptar conexiones (`accept`).** Se bloquea hasta que llega un cliente y devuelve un **descriptor nuevo** solo para hablar con él. El *socket* del servidor sigue libre para aceptar a los siguientes:

```c
struct sockaddr_in dir_cliente;
socklen_t tam = sizeof dir_cliente;
int cliente = accept(servidor, (struct sockaddr *)&dir_cliente, &tam);
if (cliente == -1) { perror("accept"); }

printf("Conexión desde %s:%d\n", inet_ntoa(dir_cliente.sin_addr), ntohs(dir_cliente.sin_port));
```

A partir de aquí, `read(cliente, ...)` y `write(cliente, ...)` intercambian datos, y `close(cliente)` cierra esa conexión.

## El cliente

El cliente es más corto: crea un *socket* y se conecta con `connect` a la dirección del servidor.

```c
int sock = socket(AF_INET, SOCK_STREAM, 0);

struct sockaddr_in servidor = {0};
servidor.sin_family = AF_INET;
servidor.sin_port = htons(8080);
inet_pton(AF_INET, "127.0.0.1", &servidor.sin_addr);

if (connect(sock, (struct sockaddr *)&servidor, sizeof servidor) == -1) {
    perror("connect");          // típico: «Connection refused», nadie escucha ahí
    return 1;
}
write(sock, "PEDIDO 42\n", 10);
```

`inet_pton` convierte la IP en texto al formato binario de red (es la versión moderna de `inet_addr`, y admite IPv6).

## Un protocolo propio: cabecera + datos

Como TCP es un flujo de bytes, cliente y servidor tienen que acordar dónde empieza y acaba cada mensaje. El patrón habitual es enviar primero una **cabecera de tamaño fijo** con la operación y la longitud de lo que viene después:

```c
enum operacion { OP_ALTA_PEDIDO = 1, OP_CONSULTA = 2, OP_SALIR = 3 };

struct cabecera {
    uint32_t operacion;
    uint32_t longitud;       // bytes de datos que siguen a la cabecera
};
```

El servidor lee la cabecera completa, decide qué hacer con un `switch (cab.operacion)` y luego lee exactamente `longitud` bytes. Para leer «exactamente N bytes» hace falta un bucle, porque `read` puede devolver menos de lo pedido:

```c
ssize_t leer_completo(int fd, void *buf, size_t n) {
    size_t leidos = 0;
    while (leidos < n) {
        ssize_t r = read(fd, (char *)buf + leidos, n - leidos);
        if (r <= 0) return r;            // 0 = el otro extremo cerró; -1 = error
        leidos += r;
    }
    return leidos;
}
```

Qué hace: insiste hasta tener los `n` bytes o hasta que la conexión se cierra. Es la función que separa un servidor que funciona en local de uno que funciona en una red real, donde los datos llegan troceados.

> Los campos numéricos de la cabecera deberían enviarse en orden de red (`htonl` al escribir, `ntohl` al leer) si cliente y servidor pueden ser máquinas con arquitecturas distintas.

## Atender a varios clientes: tres modelos

Con el código anterior, el servidor atiende a un cliente y, mientras tanto, los demás esperan. Hay tres formas clásicas de atender a varios a la vez.

### A. Un proceso por cliente (`fork`)

Tras cada `accept`, el servidor crea un hijo que atiende al cliente y muere al terminar ([Procesos y entrada/salida](Procesos-y-Entrada-Salida.md)):

```c
signal(SIGCHLD, SIG_IGN);                 // los hijos no quedan zombis

while (1) {
    int cliente = accept(servidor, NULL, NULL);
    if (cliente == -1) continue;

    if (fork() == 0) {                    // hijo
        close(servidor);                  // no necesita el socket de escucha
        atender_cliente(cliente);
        close(cliente);
        _exit(0);                         // imprescindible: no volver al bucle
    }
    close(cliente);                       // padre: el cliente ya es cosa del hijo
}
```

Cada proceso cierra el descriptor que no le corresponde: el hijo, el de escucha; el padre, el del cliente. Si el padre no cierra el suyo, la conexión no se cierra del todo cuando el hijo termina.

### B. Un hilo por cliente (`pthread`)

Igual idea con [hilos](Hilos-POSIX.md), más ligeros. La complicación aparece si los hilos comparten estado, como una tabla de clientes conectados, que entonces hay que proteger con un mutex:

```c
struct ranura { int socket; pthread_t hilo; int ocupada; };
struct ranura clientes[MAX_CLIENTES];
pthread_mutex_t mutex_clientes = PTHREAD_MUTEX_INITIALIZER;

void *hilo_cliente(void *arg) {
    struct ranura *r = arg;
    atender_cliente(r->socket);
    close(r->socket);
    pthread_mutex_lock(&mutex_clientes);
    r->ocupada = 0;                       // libera la ranura
    pthread_mutex_unlock(&mutex_clientes);
    return NULL;
}

// En el bucle del main, tras el accept:
pthread_mutex_lock(&mutex_clientes);
int pos = buscar_ranura_libre(clientes);
if (pos != -1) clientes[pos] = (struct ranura){ .socket = cliente, .ocupada = 1 };
pthread_mutex_unlock(&mutex_clientes);

if (pos == -1) {
    close(cliente);                       // servidor lleno
} else {
    pthread_create(&clientes[pos].hilo, NULL, hilo_cliente, &clientes[pos]);
    pthread_detach(clientes[pos].hilo);   // nadie hará join: se limpia solo
}
```

### C. Un solo hilo con `select`

En lugar de un hilo o proceso por cliente, un único bucle vigila todos los *sockets* a la vez y atiende solo a los que tienen datos. `select` recibe un conjunto de descriptores y se bloquea hasta que alguno tiene actividad:

```c
fd_set vigilados, listos;
FD_ZERO(&vigilados);
FD_SET(servidor, &vigilados);
int maximo = servidor;

while (1) {
    listos = vigilados;                                   // select modifica el conjunto
    if (select(maximo + 1, &listos, NULL, NULL, NULL) == -1) break;

    for (int fd = 0; fd <= maximo; fd++) {
        if (!FD_ISSET(fd, &listos)) continue;
        if (fd == servidor) {                             // nueva conexión
            int cliente = accept(servidor, NULL, NULL);
            FD_SET(cliente, &vigilados);
            if (cliente > maximo) maximo = cliente;
        } else {                                          // datos de un cliente
            char buffer[256];
            ssize_t n = read(fd, buffer, sizeof buffer);
            if (n <= 0) { close(fd); FD_CLR(fd, &vigilados); }
            else procesar_peticion(fd, buffer, n);
        }
    }
}
```

Qué hace: si la actividad viene del *socket* de escucha, es un cliente nuevo y se añade al conjunto; si viene de un cliente, se leen sus datos, y un `read` que devuelve `0` significa que se desconectó.

| Modelo | Ventaja | Inconveniente |
|---|---|---|
| `fork` | Aislamiento total: un cliente que hace fallar su proceso no afecta a los demás | Caro con muchos clientes; compartir estado exige IPC |
| Hilos | Ligero, estado compartido sencillo | Hay que sincronizar; un fallo tumba todo el servidor |
| `select` | Un solo hilo, sin sincronización, escala a muchas conexiones lentas | El código se vuelve una máquina de estados; una petición lenta bloquea a todos |

---

## Errores frecuentes

| Mensaje | Causa | Solución |
|---|---|---|
| `bind: Address already in use` | El puerto lo usa otro proceso, o la conexión anterior está en `TIME_WAIT` tras reiniciar el servidor | `SO_REUSEADDR` antes del `bind`; `ss -ltnp` para ver quién ocupa el puerto |
| `connect: Connection refused` | Nadie escucha en esa IP y puerto | Comprobar que el servidor está arrancado y el puerto, convertido con `htons` |
| El servidor muere sin mensaje al desconectarse un cliente | `write` sobre un *socket* cerrado genera `SIGPIPE` | `signal(SIGPIPE, SIG_IGN)` y tratar el `-1` de `write` |
| Mensajes cortados o pegados | Se asume que un `write` equivale a un `read` | Cabecera con longitud y bucle de lectura completa |

## Buenas prácticas avanzadas

- **Trata TCP como un flujo, nunca como mensajes.** Es el error de diseño más común y el más difícil de diagnosticar, porque en `localhost` casi siempre un `write` llega en un `read`. Define el formato de mensaje (longitud fija, cabecera con longitud o delimitador) desde el principio y lee siempre con un bucle que complete lo esperado.
- **Pon tiempos límite.** Un cliente que conecta y no envía nada deja un hilo, un proceso o una ranura ocupados para siempre. `setsockopt` con `SO_RCVTIMEO`, o el último argumento de `select`, evitan que un cliente lento o malicioso agote el servidor.
- **Valida todo lo que llega antes de usarlo.** La `longitud` de la cabecera la decide el cliente: si reservas memoria o lees en un búfer fijo con ese valor sin comprobarlo, un cliente puede hacer que el servidor pida gigas o desborde el búfer. Rechaza longitudes fuera de un máximo razonable.
- **Para muchas conexiones, mira más allá de `select`.** `select` tiene un límite de descriptores (`FD_SETSIZE`, normalmente 1024) y recorre todo el conjunto en cada vuelta. `poll` quita el límite y `epoll` (Linux) o `kqueue` (BSD/macOS) escalan a decenas de miles de conexiones; es lo que usan nginx o Node.js por debajo.

## Documentación oficial

- [man7.org: `socket(7)`](https://man7.org/linux/man-pages/man7/socket.7.html) y [`tcp(7)`](https://man7.org/linux/man-pages/man7/tcp.7.html) — las opciones de *socket* (`SO_REUSEADDR`, `SO_RCVTIMEO`) y el comportamiento de TCP en Linux. Cada llamada tiene además su página: `man 2 accept`, `man 2 select`.

## Recursos didácticos

- [Material original de referencia](material-original/ManualSockets.pdf) — la chuleta en catalán con las funciones de *sockets* y los tres modelos de servidor.
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) — la guía de referencia sobre *sockets* en C, gratuita, completa y muy amena; incluye `poll` y la versión con IPv6.

---

*En resumen: un servidor TCP es `socket`, `bind`, `listen` y `accept`, y un cliente es `socket` y `connect` — lo difícil no es conectar, sino recordar que TCP es un flujo de bytes y elegir cómo atender a muchos clientes a la vez: procesos, hilos o `select`.*
