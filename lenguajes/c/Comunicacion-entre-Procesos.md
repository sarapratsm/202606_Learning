# Comunicación entre procesos (IPC) en POSIX

## ¿Qué es?

IPC (*Inter-Process Communication*) es el conjunto de mecanismos que ofrece el sistema operativo para que procesos distintos, que no comparten memoria, se pasen datos o se avisen entre sí. Esta ficha cubre los tres más habituales en C: **tuberías** (*pipes*), **colas de mensajes** y **señales**.

## ¿Por qué existe?

Tras un `fork`, padre e hijo tienen cada uno su copia de la memoria (lo explica [Procesos y entrada/salida](Procesos-y-Entrada-Salida.md)): si el hijo calcula algo y lo guarda en una variable, el padre nunca lo ve. Es una protección deliberada —un proceso no puede corromper la memoria de otro—, pero obliga a usar un canal explícito cuando sí quieren colaborar.

Cada mecanismo resuelve una necesidad distinta: un flujo continuo de bytes (tubería), mensajes con tipo que pueden leerse en otro orden (cola) o un simple «eh, para» sin datos (señal).

> Si vienes de aplicaciones web, piensa en una tubería como un *stream* entre dos programas, en una cola de mensajes como un RabbitMQ en miniatura dentro de la misma máquina, y en una señal como un evento sin carga.

## ¿Cuándo y para qué se usa?

- **Tubería**: el padre lanza un hijo y le pasa datos (o los recoge). Es lo que hace la terminal con `ls | grep pedido`.
- **Cola de mensajes**: varios procesos productores y consumidores que intercambian mensajes estructurados, por ejemplo, procesos que dejan pedidos y un proceso que los procesa.
- **Señal**: pedir a un proceso que termine, que recargue la configuración o avisarle de un evento (un hijo ha terminado, el usuario ha pulsado Ctrl+C).

---

## Tuberías: `pipe`

`pipe` crea un canal **unidireccional** con dos descriptores: `fd[0]` para leer y `fd[1]` para escribir. Lo que se escribe por un extremo se lee por el otro, en el mismo orden. Combinado con `fork`, sirve para que padre e hijo se comuniquen, porque los dos heredan ambos extremos.

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); return 1; }

    pid_t pid = fork();
    if (pid == 0) {                        // hijo: escribe
        close(fd[0]);                      // no va a leer
        const char *msg = "Pedido 42 listo";
        write(fd[1], msg, strlen(msg) + 1);
        close(fd[1]);
        _exit(0);
    }

    close(fd[1]);                          // padre: lee, no va a escribir
    char buffer[64];
    ssize_t n = read(fd[0], buffer, sizeof buffer);
    if (n > 0) printf("El padre recibe: %s\n", buffer);
    close(fd[0]);
    waitpid(pid, NULL, 0);
    return 0;
}
```

Salida:

```text
El padre recibe: Pedido 42 listo
```

El detalle que decide si el programa funciona: **cada proceso cierra el extremo que no usa**. El `read` del padre solo devuelve `0` (fin de datos) cuando **todos** los descriptores de escritura están cerrados. Si el padre olvida cerrar su `fd[1]`, un bucle de lectura no termina nunca, porque el propio padre mantiene abierto un escritor.

Otras propiedades útiles:

- `read` sobre una tubería vacía **se bloquea** hasta que alguien escribe.
- Escribir en una tubería sin ningún lector hace que el proceso reciba la señal `SIGPIPE` (y por defecto termine).
- Para comunicación en los dos sentidos se crean **dos** tuberías, una por dirección.

## Colas de mensajes (System V)

Una cola de mensajes guarda mensajes completos, cada uno con un **tipo** numérico. A diferencia de la tubería, no hace falta que los procesos sean padre e hijo: cualquier proceso que conozca la **clave** de la cola puede usarla, y los mensajes se pueden leer filtrando por tipo.

El mensaje es una estructura que **tiene que empezar por un `long`** con el tipo (mayor que 0):

```c
#include <sys/ipc.h>
#include <sys/msg.h>

struct mensaje_pedido {
    long tipo;          // obligatorio y el primero: 1 = nuevo, 2 = cancelado...
    int  id_pedido;
    char cliente[50];
};
```

**Crear o abrir la cola.** `ftok` genera una clave a partir de una ruta existente y un número, de modo que procesos distintos obtienen la misma clave sin acordarla a mano:

```c
key_t clave = ftok("/tmp/tienda", 'P');
int cola = msgget(clave, 0666 | IPC_CREAT);
if (cola == -1) { perror("msgget"); return 1; }
```

**Enviar.** El tamaño que se pasa es el de los datos **sin contar el `long` del tipo**:

```c
struct mensaje_pedido m = { .tipo = 1, .id_pedido = 42 };
strcpy(m.cliente, "Marina Costa");
if (msgsnd(cola, &m, sizeof m - sizeof m.tipo, 0) == -1) perror("msgsnd");
```

**Recibir.** El cuarto argumento elige qué mensaje se lee: `0` el primero de la cola, un número positivo el primero de ese tipo:

```c
struct mensaje_pedido recibido;
if (msgrcv(cola, &recibido, sizeof recibido - sizeof recibido.tipo, 1, 0) == -1) {
    perror("msgrcv");
} else {
    printf("Nuevo pedido %d de %s\n", recibido.id_pedido, recibido.cliente);
}
```

Qué hace: el proceso consumidor se bloquea hasta que hay un mensaje de tipo `1` y lo saca de la cola. Con el *flag* `IPC_NOWAIT` en lugar de `0`, devuelve error inmediatamente si no hay ninguno.

**Borrarla.** Una cola **sobrevive a los procesos que la crearon**: sigue existiendo en el sistema hasta que alguien la elimina o se reinicia la máquina.

```c
msgctl(cola, IPC_RMID, NULL);
```

Desde la terminal, `ipcs -q` lista las colas existentes e `ipcrm -q <id>` borra una. Es la primera comprobación cuando un programa «recibe mensajes viejos» de una ejecución anterior.

> Existen también las colas de mensajes POSIX (`mq_open`, `mq_send`), con una interfaz más moderna basada en nombres. Las System V de esta ficha son las más habituales en material docente y en código antiguo; el concepto es el mismo.

## Señales

Una señal es una notificación asíncrona que el sistema o otro proceso envía a un proceso. No lleva datos: solo un número. Las más comunes:

| Señal | Número habitual | Cuándo llega | Comportamiento por defecto |
|---|---|---|---|
| `SIGINT` | 2 | El usuario pulsa Ctrl+C | Terminar |
| `SIGTERM` | 15 | Petición amable de terminar (`kill pid`) | Terminar |
| `SIGKILL` | 9 | Terminación forzosa (`kill -9 pid`) | Terminar; **no se puede capturar** |
| `SIGCHLD` | 17 | Un hijo ha terminado | Ignorar |
| `SIGPIPE` | 13 | Escritura en una tubería o *socket* sin lector | Terminar |
| `SIGUSR1`, `SIGUSR2` | 10, 12 | Libres para uso propio | Terminar |

**Enviar** una señal es `kill`, aunque no siempre sea para matar:

```c
kill(pid_hijo, SIGTERM);      // pide al hijo que termine ordenadamente
```

**Capturar** una señal es asociarle una función (*handler*). La forma recomendada es `sigaction`, más predecible que la antigua `signal`:

```c
#include <signal.h>

volatile sig_atomic_t terminar = 0;

void al_recibir_sigterm(int sig) {
    terminar = 1;             // solo marcar: el trabajo se hace fuera
}

int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = al_recibir_sigterm;
    sigaction(SIGTERM, &sa, NULL);
    sigaction(SIGINT, &sa, NULL);

    while (!terminar) {
        procesar_siguiente_pedido();
    }
    guardar_estado_y_cerrar();
    return 0;
}
```

Qué hace: al recibir `SIGTERM` o Ctrl+C, el programa no muere a medias, sino que termina el pedido en curso, guarda el estado y sale. Es el patrón de **apagado ordenado** que esperan Docker o systemd cuando paran un servicio.

`signal(SIG, SIG_IGN)` ignora una señal. El caso más útil es `signal(SIGCHLD, SIG_IGN)` para que los hijos no queden zombis, y `signal(SIGPIPE, SIG_IGN)` en servidores, para que un cliente que se desconecta no tumbe el proceso (el `write` devolverá `-1` con `errno = EPIPE`).

---

## Cuál elegir

| Necesidad | Mecanismo |
|---|---|
| Pasar un flujo de bytes entre padre e hijo | Tubería |
| Mensajes estructurados entre procesos no emparentados | Cola de mensajes |
| Leer mensajes filtrando por tipo o prioridad | Cola de mensajes |
| Avisar sin datos (terminar, recargar, hijo acabado) | Señal |
| Compartir un bloque grande de datos sin copiarlo | Memoria compartida (`shm_open`, `mmap`), con sincronización |
| Comunicar procesos en máquinas distintas | [Sockets](Sockets-TCP.md) |

## Buenas prácticas avanzadas

- **En un *handler* de señal, solo marca una variable.** El *handler* interrumpe al programa en cualquier punto, incluso en mitad de un `printf` o un `malloc`. Llamar desde él a funciones que no son *async-signal-safe* (la mayoría de `stdio` y `malloc`) puede corromper su estado interno. Marca un `volatile sig_atomic_t` y haz el trabajo en el bucle principal.
- **Usa `sigaction` y no `signal`.** El comportamiento de `signal` varía entre sistemas (en algunos el *handler* se desinstala tras la primera señal). `sigaction` es explícito, y con `SA_RESTART` evita que llamadas como `read` fallen con `EINTR` al llegar una señal.
- **Borra las colas de mensajes al terminar, y contempla que existan de antes.** Una cola huérfana de una ejecución anterior que se cerró mal conserva sus mensajes. Un consumidor que arranca y procesa pedidos de ayer es un error difícil de rastrear. Limpia con `IPC_RMID` en el apagado ordenado y revisa `ipcs` cuando algo no cuadre.
- **Diseña los mensajes con tamaño fijo y sin punteros.** Un puntero dentro de un mensaje no significa nada en otro proceso, porque cada uno tiene su propio espacio de memoria. Copia los datos dentro de la estructura (como el `char cliente[50]` del ejemplo).

## Documentación oficial

- [man7.org: `pipe(7)`](https://man7.org/linux/man-pages/man7/pipe.7.html), [`sysvipc(7)`](https://man7.org/linux/man-pages/man7/sysvipc.7.html) y [`signal(7)`](https://man7.org/linux/man-pages/man7/signal.7.html) — las páginas de visión general de cada mecanismo; `signal(7)` incluye la lista de funciones seguras dentro de un *handler*.

## Recursos didácticos

- [Material original de referencia](material-original/ManualProcessos.pdf) — la chuleta en catalán con `pipe`, `msgget`, `msgsnd`, `msgrcv`, `kill` y `signal`.
- [Beej's Guide to Interprocess Communication](https://beej.us/guide/bgipc/) — capítulos dedicados a tuberías, colas de mensajes y señales, con programas completos para compilar y probar.

---

*En resumen: los procesos no comparten memoria, así que se comunican por canales explícitos — tuberías para flujos entre parientes, colas para mensajes con tipo entre cualquiera, y señales para avisos sin datos que conviene atender marcando una variable y nada más.*
