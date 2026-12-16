# AnonymousPenguin

**Plataforma:** DockerLabs

## Técnicas utilizadas

- Enumeración de servicios con Nmap.
- Acceso FTP anónimo y reconocimiento web.
- Subida de archivos y reverse shell PHP.
- Escalada de privilegios mediante permisos sudo y modificación de propietarios de archivos.

## 1. Enumeración

### Nmap

Comenzamos la máquina con un escaneo de puertos abiertos, versiones y posibles vulnerabilidades.

```bash
# Nmap 7.95 scan initiated Thu May 22 07:14:25 2025 as: /usr/lib/nmap/nmap -p- --open -sVC -n -Pn --min-rate 5000 -oN escaneo.txt 172.17.0.2
Nmap scan report for 172.17.0.2
Host is up (0.0000030s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.5
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
| -rw-r--r--    1 0        0            7816 Nov 25  2019 about.html
| -rw-r--r--    1 0        0            8102 Nov 25  2019 contact.html
| drwxr-xr-x    2 0        0            4096 Jan 01  1970 css
| drwxr-xr-x    2 0        0            4096 Apr 28  2024 heustonn-html
| drwxr-xr-x    2 0        0            4096 Oct 23  2019 images
| -rw-r--r--    1 0        0           20162 Apr 28  2024 index.html
| drwxr-xr-x    2 0        0            4096 Oct 23  2019 js
| -rw-r--r--    1 0        0            9808 Nov 25  2019 service.html
|_drwxrwxrwx    1 33       33           4096 Apr 28  2024 upload [NSE: writeable]
| ftp-syst: 
|   STAT: 
| FTP server status:
|      Connected to ::ffff:172.17.0.1
|      Logged in as ftp
|      TYPE: ASCII
|      No session bandwidth limit
|      Session timeout in seconds is 300
|      Control connection is plain text
|      Data connections will be plain text
|      At session startup, client count was 3
|      vsFTPd 3.0.5 - secure, fast, stable
|_End of status
80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))
|_http-title: Mantenimiento
|_http-server-header: Apache/2.4.58 (Ubuntu)
MAC Address: 02:42:AC:11:00:02 (Unknown)
Service Info: OS: Unix

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Thu May 22 07:14:37 2025 -- 1 IP address (1 host up) scanned in 12.47 seconds                                                                                    
```

Nmap nos reporta dos puertos abiertos, el 21 donde corre un servicio `ftp` con sesión `anonymous` abierta y el puerto 80 con servicio `HTTP`.

### FTP

Empezaremos investigando el puerto `ftp`, entrando como usuario `anonymous` y sin contraseña.

![web1.png](images/web1.png)

Listamos los archivos y parece que contiene el directorio de la web.

### 1. Enumeración web

Nos dirigimos a la web y si podemos reconocer las diferentes páginas que nos encontramos en el directorio de `ftp`

![web11.png](images/web11.png)

Vimos que existía un directorio upload, lo comprobamos.

![webupload.png](images/webupload.png)

## 2. Explotación

Por ahora está vacío, probaremos subir un `reverse shell PHP` a `ftp.`

![subir reverse.png](images/subir_reverse.png)

Lo subimos y ahora ya nos aparece en la página de `upload`.

![webupload2.png](images/webupload2.png)

Ponemos `nc` en escucha y activamos nuestra `revshell`, nos llega como usuario `www-data`.

![reverse.png](images/reverse.png)

## 3. Escalada de privilegios

Realizamos el tratamiento de la `tty` para estar más cómodos con una consola totalmente interactiva y nos damos cuenta que existen dos usuarios más, uno llamado `pingu` y otro llamado `gladys`.

### Www-data/Pingu

Probamos la escalada con `sudo -l` y nos dice que podemos ejecutar `man` como usuario `pingu`

![sudodata.png](images/sudodata.png)

Utilizaremos el siguiente comando y nos convertimos en `pingu.`

```bash
sudo -u pingu man man
!/bin/bash
```

![escalada1.png](images/escalada1.png)

### Pingu/Gladys

De nuevo usamos `sudo -l` porque como `pingu` tampoco tenemos privilegios máximos y nos dice que podemos usar E y `dpkg` como usuario gladys sin contraseña. Probamos E pero la versión es bastante nueva para la escalada con la flag `—interactive`

![sudolpingu.png](images/sudolpingu.png)

`Dpkg` es una herramienta que permite instalar, eliminar y gestionar paquetes .deb. Probamos con el siguiente comando:

```bash
sudo -u gladys dpkg -l
!/bin/bash
```

Nos convertimos en `gladys.`

![escalada2.png](images/escalada2.png)

### Gladys/root

Una vez más `sudo -l` nos permite escalar privilegios pero esta vez como `superusuario` . Nos permite usar el binario `chown` sin necesidad de contraseña.

![sudolgladys.png](images/sudolgladys.png)

`chown` es un comando de Linux que cambia el propietario (user) y el grupo (group) de un archivo o directorio.

Si podemos cambiar el propietario de `/etc/passwd` quizás podremos modificarlo y quitar a `root` la contraseña. Probamos de cambiar de propietario el archivo `/etc/passwd` pero no nos daba permiso para escribirlo ya que no teníamos permiso para escribir en el directorio `/etc` así que cambiamos el propietario del directorio entero.

![gladyspermiso etyc.png](images/gladyspermiso_etyc.png)

![etcdegladys.png](images/etcdegladys.png)

Ahora usamos sed que es un comando que nos permite  buscar y reemplazar texto para eliminar la contraseña de root

![etcpasswd.png](images/etcpasswd.png)

```bash
 sed -i 's/root:x:/root::/g' /etc/passwd
```

![canvioetcpassroot.png](images/canvioetcpassroot.png)

## 4. Máquina comprometida

Ahora ya podemos tener acceso a `root` sin necesidad de contraseña.

![surrot.png](images/surrot.png)