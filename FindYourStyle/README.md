# FindYourStyle (DockerLabs)

En esta máquina de DockerLabs hemos usado las siguientes técnicas:

- **Escaneo con Nmap**: Identificación de puertos y servicios.
- **Fuzzing con Gobuster**: Descubrimiento de rutas activas.
- **Explotación con Metasploit**: Uso de vulnerabilidades de Drupal para obtener acceso.
- **Reverse Shell**: Mejora de la shell interactiva.
- **Escalada de Privilegios**: Obtención de credenciales y acceso root con sudo.

## Enumeración

### nmap

Empezamos con un escaneo de puertos abiertos, versiones y posibles vulnerabilidades con nmap.

```tsx
# Nmap 7.95 scan initiated Thu May  1 04:13:57 2025 as: /usr/lib/nmap/nmap -p- --open -sVC -n -Pn --min-rate 5000 -oN escaneo.txt 172.17.0.2
Nmap scan report for 172.17.0.2
Host is up (0.0000030s latency).
Not shown: 65534 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.25 ((Debian))
| http-robots.txt: 22 disallowed entries (15 shown)
| /core/ /profiles/ /README.txt /web.config /admin/ 
| /comment/reply/ /filter/tips/ /node/add/ /search/ /user/register/ 
| /user/password/ /user/login/ /user/logout/ /index.php/admin/ 
|_/index.php/comment/reply/
|_http-generator: Drupal 8 (https://www.drupal.org)
|_http-server-header: Apache/2.4.25 (Debian)
|_http-title: Welcome to Find your own Style | Find your own Style
MAC Address: 02:42:AC:11:00:02 (Unknown)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Thu May  1 04:14:10 2025 -- 1 IP address (1 host up) scanned in 12.41 seconds
```

El escano nos da un solo puerto abierto, el 80 (HTTP), contiene una web que corre un Drupal 8 y tiene varias rutas ocultas en el archivo robots.txt.

Comfirmamos la version de Drupal lellendo las cabeceras con curl.

![version.png](images/version.png)

### Reconocimiento web

Vamos al navegador para analizar la web.

![web1.png](images/web1.png)

Comprovamos el archivo robots.txt.

![robots.png](images/robots.png)

### Fuzzing de directorios con Gobuster

Nos montamos un diccionario para analizar las rutas con gobuster, para ver cual de ellas estan activas.

![rutas.png](images/rutas.png)

![rutasgobuster.png](images/rutasgobuster.png)

Analizamos algunas de ellas pero no nos lleban a ningun lado.

### Búsqueda de vulnerabilidades en `searchsploit`

LLegados a este punto buscaremos vulnerabilidades de drupal 8 ya que se encuentra desactualizado.

![search.png](images/search.png)

Encontramos infinidad de vulnerabilidades y algunos modulos de Metasploit asi que probamos con eso.

## Explotación

### Metasploit

Buscamos el modulo dentro de Metasploit.

![meta1.png](images/meta1.png)

Nos interesa el 0, lo configuramos.

![meta2.png](images/meta2.png)

Lo lanzamos y somos www-data en una sesión de meterpreter, usaremos el comando shell para movernos mas cómodamente.

![meta3.png](images/meta3.png)

como la shell de metasploit tiene algunas cadencias intentamos una reverse shell para trabajar mejor.

### Reverse-shell

![bash.png](images/bash.png)

![reverse.png](images/reverse.png)

Hacemos el tratamiento de la `tty` y seguimos nuestra investigación.

## Escalada de privilegios

### www-data a ballenita

Encontramos un usuario en el directorio home llamado `ballenita,` pero en su directorio no hay nada [interesante.](http://interesante.cd)

![directorios.png](images/directorios.png)

Investigando un poco sobre Drupal, averiguamos que hay un archivo sensible llamado `settings.php` el cual puede contener credenciales. Lo buscamos.

![settings.png](images/settings.png)

El archivo `settings.php` es bastante largo asi que buscaremos en el la palabra password para ver si contiene credenciales.

### Robo de credenciales

![password.png](images/password.png)

Encontramos un `password:ballenitafeliz` el cual lo mas provable es que sea del usuario `ballenita`, probamos y ya somos ballenita.

![ballenita.png](images/ballenita.png)

### Ballenita a root

### Sudo

Usamos el comando `sudo -l` para ver si hay alguna manera de escalar privilegios aprovechandonos de `sudo`

![sudol.png](images/sudol.png)

Podemos usar los comandos `ls` y `grep` como superusuario `root.`

Nos vamos a la web gtfobins para ver como aprovecharnos de ello y nos dice que podemos usar el comando grep para leer archivos.

![Captura 17](images/captura-17.png)

No sabemos que archivo leer, intentamos con el archivo shadow pero no damos con el password, asi que decidimos aprobecharnos del comando ls para ver si hay algo en el directorio de root. Encontramos un archivo llamado `secretitomaximo.txt.`

![rootdirectorio.png](images/rootdirectorio.png)

Usamos `grep` para leerlo y encontramos un password, lo usamos y ya somos `root.` Máquina powneada.

![root.png](images/root.png)