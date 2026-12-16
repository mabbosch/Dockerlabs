# SecretJenkins (DockerLabs)

## Técnicas utilizadas

- Enumeración de servicios con Nmap.
- Enumeración web con Gobuster.
- Identificación de LFI en Jenkins.
- Auditoría de credenciales SSH con Hydra.
- Escalada de privilegios mediante permisos sudo y Python Library Hijacking.

## 1. Enumeración

### Nmap

Empezamos el reconocimiento de la máquina con un escaneo exhaustivo con `nmap`.

```bash
# Nmap 7.95 scan initiated Thu May 22 13:59:25 2025 as: /usr/lib/nmap/nmap -p- --open -sVC -n -Pn --min-rate 5000 -oN escaneo.txt 172.17.0.2
Nmap scan report for 172.17.0.2
Host is up (0.0000040s latency).
Not shown: 65533 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.2p1 Debian 2+deb12u2 (protocol 2.0)
| ssh-hostkey: 
|   256 94:fb:28:59:7f:ae:02:c0:56:46:07:33:8c:ac:52:85 (ECDSA)
|_  256 43:07:50:30:bb:28:b0:73:9b:7c:0c:4e:3f:c9:bf:02 (ED25519)
8080/tcp open  http    Jetty 10.0.18
|_http-title: Site doesn't have a title (text/html;charset=utf-8).
|_http-server-header: Jetty(10.0.18)
| http-robots.txt: 1 disallowed entry 
|_/
MAC Address: 02:42:AC:11:00:02 (Unknown)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Thu May 22 13:59:33 2025 -- 1 IP address (1 host up) scanned in 7.93 seconds
```

Nmap nos reporta dos puertos abiertos:

`22/tcp` que corresponde al servicio `SSH` con `OpenSSH 9.2p1`.

`8080/tcp` que corresponde al protocolo `HTTP`, donde nos encuentra un directorio `robots.txt` habilitado.

### Reconocimiento web

Vamos al navegador a ver qué encontramos y vemos un Jenkins corriendo por el puerto 8080.

![web1.png](images/web1.png)

Probamos algunas credenciales pero no conseguimos entrar así que haremos un poco de fuzzing con `gobuster` a ver qué nos encuentra.

### Gobuster

![gobuster.png](images/gobuster.png)

`Gobuster` nos encuentra infinidad de directorios, en el directorio `/people` ganamos acceso a un panel de control con algunas funciones, pero lo interesante es que encontramos la versión de Jenkins.

![panel.png](images/panel.png)

![jenkinsversion.png](images/jenkinsversion.png)

## 2. Explotación

### Searchsploit

Buscamos posibles vulnerabilidades con `searchsploit` y encontramos un `LFI`  y un exploit para explotarlo.

![searchsploit.png](images/searchsploit.png)

Nos hacemos con el exploit y conseguimos leer el archivo /`etc/passwd`.

![exploit.png](images/exploit.png)

### Hydra

Nos da el nombre de un potencial usuario así que usamos `hydra` para conseguir su password de `SSH`. Encontramos sus credenciales `bobby:chocolate`

![hydra.png](images/hydra.png)

Accedemos como `bobby` al servidor por `SSH.`

![ssh.png](images/ssh.png)

## 3. Escalada de privilegios

### Bobby/pinguinito

Usamos el comando `sudo -l` para ver si tenemos algún privilegio y nos dice que podemos usar `Python3` como usuario `pinguinito` sin necesidad de contraseña.

![sudolbobby.png](images/sudolbobby.png)

Utilizamos el siguiente comando:

```python
 sudo -u pinguinito python3  -c 'import pty; pty.spawn("/bin/bash")'
```

Este comando lanza una shell interactiva como el usuario `pinguinito` utilizando Python y el módulo `pty`. Simula un entorno de terminal completo desde una shell básica.

Lo lanzamos y nos convertimos en `pinguinito`.

![escaladabobby.png](images/escaladabobby.png)

### Pinguinito/root

Usamos de nuevo `sudo -l` y nos dice que nuestro usuario puede ejecutar un `script.py` de `python` como usuario root sin credenciales.

![sudolpinguinito.png](images/sudolpinguinito.png)

### Python Library Hijacking

Le echamos un vistazo al script para ver qué hace y como lo podemos explotar.

![script.png](images/script.png)

Este script copia el archivo `/opt/script.py` a `/tmp/script_backup.py` utilizando la función `shutil.copy()`.

No tenemos permiso para modificar el script en sí pero lo interesante es que usa la librería shutil así que podemos intentar un Python Library Hijacking que consiste en colocar un archivo malicioso con el mismo nombre que una librería estándar (por ejemplo, `shutil.py`) en el mismo directorio del script que se ejecuta, aprovechando que Python carga primero los módulos locales. Esto permite ejecutar código arbitrario si el script se ejecuta con privilegios elevados.

Como no disponemos de ningún editor de texto en esta máquina utilizamos `echo` para montar el script `shutil.py`

```python
import os
os.system (/bin/bash)
```

Este script ejecuta una shell (`/bin/bash`) en el sistema usando el módulo `os` de `Python.`

Lo ejecutamos y nos convertimos en `root`. 

## 4. Máquina comprometida

¡Máquina powneada!

![root.png](images/root.png)