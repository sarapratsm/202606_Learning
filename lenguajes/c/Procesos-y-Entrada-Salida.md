# Procesos y entrada/salida en POSIX

## ¿Qué es?

Es el conjunto de **llamadas al sistema** con las que un programa en C pide al sistema operativo (Linux, macOS, cualquier Unix) que cree procesos nuevos, ejecute otros programas, espere a que terminen y lea o escriba en ficheros a bajo nivel. Son funciones como `fork`, `exec`, `wait`, `open`, `read` y `write`, definidas por el estándar POSIX.

## ¿Por qué existe?

Un programa no puede crear procesos ni tocar el disco por sí mismo: eso es trabajo del núcleo (*kernel*), que reparte la CPU y protege los recursos entre programas. Las llamadas al sistema son la puerta controlada para pedírselo.

Conocerlas importa aunque no programes en C a diario: son lo que hay debajo de `Process.Start` en .NET, de `subprocess` en Python, de cómo arranca un contenedor de Docker o de por qué un servidor web se reparte en varios *workers*. Entender `fork` y los descriptores de fichero explica muchos comportamientos «misteriosos» de los entornos de alto nivel.

> Si vienes de .NET o Java: un **proceso** es como una aplicación entera con su propia memoria, y lo que aquí hace `fork` + `exec` es lo que `Process.Start("programa")` hace por ti en un solo paso.

## ¿Cuándo y para qué se usa?

- **Servidores que atienden a varios clientes** creando un proceso por cliente (lo desarrolla [Sockets TCP](Sockets-TCP.md)).
- **Lanzar otros programas** desde el tuyo: una *shell*, un planificador de tareas, un script de despliegue.
- **E/S de bajo nivel**: leer y escribir ficheros, tuberías o *sockets* con la misma interfaz, sin la capa de `FILE*` de `stdio`.

---

## Conceptos previos

- **Proceso**: un programa en ejecución, con su propia memoria, sus ficheros abiertos y un identificador numérico, el **PID**.
- **Proceso padre e hijo**: todo proceso lo crea otro. El que crea es el padre; el creado, el hijo. Cada proceso conoce su PID (`getpid()`) y el de su padre (`getppid()`).
- **Descriptor de fichero**: un número entero pequeño que representa algo abierto (un fichero, una tubería, un *socket*, la terminal). Los tres primeros están abiertos siempre: `0` es la entrada estándar, `1` la salida estándar y `2` la salida de errores.
- **Convención de error**: casi todas estas funciones devuelven `-1` si fallan y dejan el motivo en la variable global `errno`. `perror("texto")` imprime el texto seguido de ese motivo en lenguaje humano.

## Crear un proceso: `fork`

`fork()` duplica el proceso que la llama. A partir de esa línea hay **dos procesos** ejecutando el mismo código, con una copia cada uno de la memoria. Lo único que los distingue es lo que devuelve `fork`:

| Valor devuelto | Dónde |
|---|---|
| `0` | En el hijo |
| PID del hijo (> 0) | En el padre |
| `-1` | En el padre, si no se pudo crear (y no hay hijo) |

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    int pedidos = 10;
    pid_t pid = fork();

    if (pid == -1) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        pedidos++;                     // solo cambia la copia del hijo
        printf("Hijo %d: pedidos = %d\n", getpid(), pedidos);
    } else {
        printf("Padre %d, mi hijo es %d: pedidos = %d\n", getpid(), pid, pedidos);
    }
    return 0;
}
```

Salida posible (el orden entre padre e hijo no está garantizado):

```text
Padre 4120, mi hijo es 4121: pedidos = 10
Hijo 4121: pedidos = 11
```

Lo importante del ejemplo: tras el `fork`, **la memoria no se comparte**. El hijo incrementa su copia de `pedidos` y el padre sigue viendo 10. Para que dos procesos intercambien datos hace falta un mecanismo explícito ([Comunicación entre procesos](Comunicacion-entre-Procesos.md)). Lo que sí se hereda son los **descriptores abiertos**: padre e hijo comparten los mismos ficheros y *sockets*, y eso es lo que aprovecha un servidor.

## Esperar al hijo: `wait` y `waitpid`, y los zombis

Cuando un hijo termina, el sistema conserva un resto mínimo (su PID y su código de salida) hasta que el padre lo recoge. Un hijo terminado y no recogido es un **proceso zombi**: no consume CPU, pero ocupa una entrada en la tabla de procesos. Un servidor que crea miles de hijos sin recogerlos acaba sin poder crear más.

`wait` bloquea al padre hasta que termina **un** hijo cualquiera; `waitpid` permite elegir cuál y si bloquear:

```c
#include <sys/wait.h>

int estado;
pid_t terminado = waitpid(pid, &estado, 0);   // espera a ese hijo concreto

if (terminado > 0 && WIFEXITED(estado)) {
    printf("El hijo %d acabó con código %d\n", terminado, WEXITSTATUS(estado));
}
```

Qué hace: espera a que el hijo termine y lee su código de salida con las macros `WIFEXITED` (¿terminó normalmente?) y `WEXITSTATUS` (¿con qué código?). El código es el valor del `return` del `main` del hijo o el argumento de su `exit()`.

Variantes que se usan de verdad:

- `waitpid(-1, &estado, WNOHANG)`: recoge cualquier hijo terminado **sin bloquear**; devuelve `0` si no hay ninguno. Es lo que se pone en un bucle de servidor para limpiar zombis de vez en cuando.
- `signal(SIGCHLD, SIG_IGN)`: le dice al sistema que el padre no quiere los códigos de salida, así que los hijos se recogen solos al terminar. Es la forma más simple de evitar zombis en un servidor que no necesita saber cómo acabó cada hijo (se usa en [Sockets TCP](Sockets-TCP.md)).

## Ejecutar otro programa: la familia `exec`

`exec` **sustituye** el programa del proceso actual por otro: el código, la memoria y la pila se reemplazan, pero el PID y los descriptores abiertos se mantienen. Si `exec` tiene éxito, **no vuelve nunca**: las líneas siguientes ya no existen.

La combinación clásica es `fork` + `exec`: el hijo se convierte en otro programa mientras el padre sigue con lo suyo.

```c
pid_t pid = fork();
if (pid == 0) {
    char *args[] = {"ls", "-l", "/var/pedidos", NULL};   // argv acabado en NULL
    execvp(args[0], args);
    perror("execvp");          // solo se llega aquí si exec ha fallado
    _exit(127);
}
waitpid(pid, NULL, 0);
```

Qué hace: el hijo ejecuta `ls -l /var/pedidos` y el padre espera a que termine. Es, en esencia, lo que hace una terminal cada vez que escribes un comando.

Las variantes se distinguen por dos letras del nombre:

| Letra | Significado | Ejemplo |
|---|---|---|
| `v` | Argumentos en un *array* (`argv`) | `execv`, `execvp` |
| `l` | Argumentos en una lista, uno por parámetro, acabada en `NULL` | `execl("/bin/ls", "ls", "-l", NULL)` |
| `p` | Busca el programa en el `PATH` | `execvp("ls", ...)` frente a `execv("/bin/ls", ...)` |

## Entrada y salida con descriptores

Las funciones de `stdio` (`fopen`, `printf`, `fgets`) son una capa con búfer por encima de estas llamadas. Las llamadas al sistema trabajan directamente con descriptores y bytes, y valen igual para ficheros, tuberías y *sockets*.

```c
#include <fcntl.h>
#include <string.h>
#include <unistd.h>

int fd = open("pedidos.log", O_WRONLY | O_CREAT | O_APPEND, 0644);
if (fd == -1) {
    perror("open");
    return 1;
}

const char *linea = "Pedido 42 confirmado\n";
ssize_t escritos = write(fd, linea, strlen(linea));
close(fd);
```

Qué hace: abre (o crea) `pedidos.log` para añadir al final y escribe una línea. Los *flags* se combinan con `|`: `O_RDONLY`, `O_WRONLY` o `O_RDWR` para el modo; `O_CREAT` para crearlo si no existe (y entonces el tercer argumento son los permisos, en octal); `O_APPEND` para escribir siempre al final; `O_TRUNC` para vaciarlo al abrir.

`read` y `write` devuelven el número de bytes procesados, y ese número **puede ser menor que el pedido**. `read` devuelve `0` al llegar al final del fichero (EOF). Leer un fichero entero es un bucle:

```c
char buffer[512];
ssize_t n;
int fd = open("pedidos.log", O_RDONLY);
while ((n = read(fd, buffer, sizeof buffer)) > 0) {
    write(1, buffer, n);       // 1 = salida estándar
}
if (n == -1) perror("read");
close(fd);
```

Qué hace: copia el fichero a la pantalla en bloques de 512 bytes, escribiendo exactamente los `n` que se leyeron en cada vuelta.

---

## Errores frecuentes

- **Código que se ejecuta dos veces.** Todo lo que va después del `fork` sin un `if` que separe padre e hijo lo ejecutan los dos. Un `printf` antes del `fork` sin `\n` también puede salir dos veces, porque el búfer de `stdio` se copia al hijo sin vaciar.
- **El hijo que sigue el bucle del padre.** Si el hijo no termina con `exit()` al acabar su trabajo, vuelve al bucle del padre y empieza a crear sus propios hijos: una «bomba de procesos».
- **Zombis acumulados.** `ps` muestra procesos en estado `Z` o `<defunct>`: el padre no llama a `wait` ni ignora `SIGCHLD`.
- **Suponer que `write` escribe todo.** Con ficheros normales casi siempre lo hace, pero con tuberías y *sockets* no: hay que repetir hasta escribir todos los bytes.

## Buenas prácticas avanzadas

- **En el hijo, termina con `_exit` y no con `exit` si algo falla tras el `fork`.** `exit` vacía los búferes de `stdio` heredados del padre y ejecuta sus funciones registradas con `atexit`, y eso puede duplicar salidas o cerrar recursos del padre. `_exit` termina sin tocar nada de eso. Es especialmente importante tras un `exec` fallido.
- **Cierra en cada proceso los descriptores que no usa.** Padre e hijo heredan los mismos descriptores; si los dos dejan abierto un extremo de una tubería o un *socket*, la otra parte nunca recibe el fin de datos (EOF) y se queda esperando. Es la causa número uno de programas que se cuelgan sin motivo aparente.
- **Usa `O_CLOEXEC` al abrir lo que no debe heredar un `exec`.** Sin él, cualquier programa lanzado con `exec` hereda tus ficheros abiertos, incluidos los que contienen credenciales. Con `open(..., O_RDONLY | O_CLOEXEC)` el descriptor se cierra solo al ejecutar otro programa.
- **Comprueba siempre el valor de retorno y usa `perror` en el momento.** `errno` lo sobrescribe la siguiente llamada que falle, incluidas las de `printf`. Si guardas el error para luego, guarda `errno` en una variable justo después del fallo.

## Documentación oficial

- [Páginas de manual de Linux (man7.org)](https://man7.org/linux/man-pages/) — la referencia de cada llamada: `man 2 fork`, `man 2 waitpid`, `man 3 exec`, `man 2 open`. La sección «RETURN VALUE» y «ERRORS» de cada una es lo que más se consulta.
- [Especificación POSIX (The Open Group)](https://pubs.opengroup.org/onlinepubs/9799919799/) — el estándar que garantiza qué se comporta igual en cualquier Unix, para cuando el código tiene que funcionar fuera de Linux.

## Recursos didácticos

- [Material original de referencia](material-original/ManualProcessos.pdf) — la chuleta en catalán de la que parte esta ficha, con la sintaxis de cada función en una línea.
- [Beej's Guide to Interprocess Communication](https://beej.us/guide/bgipc/) — guía clásica, gratuita y con humor, que recorre `fork`, señales y tuberías con ejemplos completos.

---

*En resumen: `fork` duplica el proceso, `exec` lo convierte en otro programa y `wait` recoge al hijo para que no quede zombi — y todo lo que un proceso lee o escribe pasa por descriptores de fichero, la misma interfaz para ficheros, tuberías y sockets.*
