# Psycho (DockerLabs)

# Enumeración

## Nmap

Empezamos con un escaneo de puertos abiertos, versiones y posibles vulnerabilidades con nmap.

```text
# Nmap 7.95 scan initiated Fri May  2 06:26:45 2025 as: /usr/lib/nmap/nmap -p- --open -sVC -n -Pn --min-rate 5000 -oN escaneo.txt 172.17.0.2
Nmap scan report for 172.17.0.2
Host is up (0.0000030s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.4 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 38:bb:36:a4:18:60:ee:a8:d1:0a:61:97:6c:83:06:05 (ECDSA)
|_  256 a3:4e:4f:6f:76:f2:ba:50:c6:1a:54:40:95:9c:20:41 (ED25519)
80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))
|_http-server-header: Apache/2.4.58 (Ubuntu)
|_http-title: 4You
MAC Address: 02:42:AC:11:00:02 (Unknown)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Fri May  2 06:26:52 2025 -- 1 IP address (1 host up) scanned in 7.00 seconds
```

Nmap nos reporta dos puertos abiertos;

22/tcp = Servicio SSH con OpenSSH 9.6p1.

80/tcp = Servicio HTTP con Apache.

## Reconocimiento web

Nos dirigimos al navegador para ver qué nos ofrece la web.

![web1.png](images/web1.png)

La página aparentemente no tiene nada por donde tirar solo un mensaje de error en la parte de abajo que podría sugerir un `LFI.`

![error.png](images/error.png)

## Gobuster

De momento haremos un poco de fuzzing web con `gobuster.`

![gobuster.png](images/gobuster.png)

Encontramos un index.php y un assets que es donde se guardan los archivos, le echamos un vistazo.

![assets.png](images/assets.png)

Solo disponemos de una imagen de fondo y nada más.

## Wfuzz

Llegados a este punto vamos a probar el `LFI` buscando el parámetro que nos hace falta con `wfuzz`.

![wfuzz.png](images/wfuzz.png)

Nos saca un parámetro llamado `secret` lo probamos y nos saca el archivo `/etc/passwd`.

![webetc.png](images/webetc.png)

![etcpasswd.png](images/etcpasswd.png)

Parece que tenemos dos usuarios, uno llamado `luisillo` y otro llamado `vaxei`.

# Explotación

## LFI (id_rsa vaxei)

Probamos fuerza bruta con `hydra` para encontrar las contraseñas pero no nos sirve, así que se nos ocurre que pueda existir una clave `id_rsa` de alguno de los usuarios.

Encontramos la de `vaxei`.

![idrsavaixei.png](images/idrsavaixei.png)

Creamos el archivo con la clave le damos permisos 600 y conseguimos conectarnos por `SSH`.

![sshvaxei.png](images/sshvaxei.png)

# Escalada de privilegios

## Vaxei - Luisillo

Utilizamos el comando `sudo -l` para ver si tenemos algún privilegio interesante, y nos dice que podemos usar `perl` como usuario `luisillo`

![sudolvaixei.png](images/sudolvaixei.png)

![GTFOBins](images/gtfobins.png)

La página `gtfobins` nos dice cómo conseguirlo.

Nos convertimos en `luisillo.`

![aluisillo.png](images/aluisillo.png)

## Luisillo - root

Utilizamos de nuevo el comando `sudo -l` para luisillo y vemos que podemos ejecutar un `script` en `python` como `root`.

![sudoluis.png](images/sudoluis.png)

Le echamos un vistazo al `script`, no parece tener mucho sentido aunque quizás podríamos modificarlo.

![script.png](images/script.png)

Miramos los permisos y vemos que no tenemos permisos de escritura así que no podremos modificar el `script`, lo que sí podríamos hacer es hacer un  Python library hijacking.

![permisosscript.png](images/permisosscript.png)

El plan es reemplazar la librería `subprocess` creando una nosotros con :

```python
import os
os.system("/bin/bash")
```

De este modo cuando se ejecute el `script` buscará la librería y como encontrará la nuestra primero, nos abrirá una shell como `root.`

Si nos fijamos en el `PATH` vemos que primero buscará en el directorio del script.

![path.png](images/path.png)

Creamos [`subprocess.py`](http://subprocess.py) y ejecutamos el script, nos convierte en root. Máquina powneada.

![subprocesroot.png](images/subprocesroot.png)