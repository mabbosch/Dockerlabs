# Whoiam (DockerLabs)

## Información de la máquina

- Plataforma: DockerLabs
- Dificultad: Fácil

## Técnicas utilizadas

- **Reconocimiento:**
    - `nmap`: Descubrir puertos, servicios y versiones.
    - `wpscan`: Detectar vulnerabilidades de WordPress.
    - `gobuster`: Enumerar directorios ocultos.
- **Explotación:**
    - Acceso al panel WordPress con credenciales encontradas.
    - Modificación de un theme para insertar una *reverse shell PHP*.
- **Escalada de privilegios:**
    - `sudo find` con `exec` → shell como `rafa`.
    - `sudo debugfs` → escape a shell como `ruben`.
    - `sudo bash script` vulnerable (`eq` sin validar entrada) → **Command Injection** → shell como `root`.

## 1. Enumeración

Empezamos el reconocimiento de la máquina con un escaneo de puertos abiertos, versiones y posibles vulnerabilidades con nmap.

### Nmap

```bash
nmap -p- --open -sVC -n -Pn --min-rate 5000 172.19.0.2 -oN escaneo.txt
```

```bash
Starting Nmap 7.95 ( https://nmap.org ) at 2025-06-30 05:10 EDT
Nmap scan report for 172.19.0.2
Host is up (0.0000030s latency).
Not shown: 65534 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))
|_http-title: Whoiam
|_http-server-header: Apache/2.4.58 (Ubuntu)
|_http-generator: WordPress 6.5.4
MAC Address: 02:42:AC:13:00:02 (Unknown)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 8.24 seconds
```

Nmap nos reporta un solo puerto abierto, el 80/tcp con servicio HTTP, donde corre un Apache y un WordPress.

### WPScan

Como corre un WordPress usaremos WpScan para encontrar posibles vulnerabilidades.

![wp1.png](images/wp1.png)

Encontramos un theme desactualizado con la lista de directorios visibles, encontramos también dos usuarios, uno llamado developer y otro llamado erik.

![wp2.png](images/wp2.png)

Como aún no tenemos acceso al panel de control de WordPress y no hemos encontrado ninguna contraseña hacemos un poco de fuzzing web para poder listar los directorios ocultos y los propios de WordPress.

### Gobuster

![gobuster.png](images/gobuster.png)

Gobuster nos proporciona diferentes directorios relacionados con WordPress y otro interesante llamado backups.

![backupsweb.png](images/backupsweb.png)

Nos descargamos el archivo y encontramos unas credenciales de un usuario llamado developer.

![creds.png](images/creds.png)

## 2. Explotación

Probamos las credenciales y accedemos al panel de WordPress.

![dashwordpres.png](images/dashwordpres.png)

Una vez aquí ya tenemos acceso a twentytwentyfour y cambiamos la plantilla de funciones por una revshell PHP (PentestMonkey).

![dashfuntions.png](images/dashfuntions.png)

Ponemos el servidor en escucha con `netcat` y la recibimos. 

Conseguimos acceso al servidor como `www-data`.

![reversellegado.png](images/reversellegado.png)

Tratamos la `tty` y nos dirigimos a la carpeta /home donde observamos dos usuarios más, como usuario `www-data` no tenemos acceso a nada probaremos escalar privilegios.

![listar.png](images/listar.png)

## 3. Escalada de privilegios

### www-data/rafa

Ejecutamos el comando `sudo -l` y nos muestra que podemos utilizar `find` con privilegios de `rafa`.

Para ello utilizaremos este comando `find . -exec /bin/bash \;` aprovechando la opción `exec` que nos permite ejecutar comandos, de esta manera con `find .` cada vez que encuentre un archivo nos abre una shell, en este caso como `rafa`

![escal1.png](images/escal1.png)

Lo ejecutamos y ya somos `rafa`.

### rafa/ruben

Usamos Sudo para el usuario rafa también y vemos que podemos usar `debugfs` como usuario ruben, `debugfs` es una herramienta para manipular directamente sistemas de archivos 

![esc2a.png](images/esc2a.png)

Miramos las opciones y tienen diversos comandos para ejecutar.

Como podemos ejecutar comandos, probamos un escape a `shell` `!/bin/bash` y funciona, ya somos ruben.

![ruben.png](images/ruben.png)

### ruben/root

Utilizamos `sudo -l` de nuevo y el comando nos informa que podemos usar `bash` para ejecutar el script “`penguin.sh`”

Lo listamos y vemos que solo tenemos permisos de lectura por lo que no podremos modificarlo, vamos a ver que hace el script.

![script.png](images/script.png)

El script en sí parece que no tiene una función muy útil, solo lee el número que el usuario pone y lo compara, si el número es igual a 42 pone correcto sino pone incorrecto.

Pero este script también si nos fijamos permite escalar porque evalúa la entrada con -eq sin validarla. Esto nos permite hacer inyección de comandos. Usaremos la siguiente estructura:

| `a[ ... ]` | Hace que la sintaxis parezca válida para Bash |
| --- | --- |
| `$(/bin/bash >&2)` | Ejecuta una shell como root (por estar en un script con `sudo`) |
| `+42` | Completa la expresión para que el `[[ ... -eq 42 ]]` no rompa |

```bash
a[$(/bin/bash>&2)]+42
```

Hacemos una prueba con el comando `whoami` para ver si realmente funciona, y después completamos la escalada como root.

![root.png](images/root.png)

## 4. Máquina comprometida

Máquina comprometida con acceso como `root`.
