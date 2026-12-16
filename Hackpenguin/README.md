# Hackpenguin (DockerLabs)

En la máquina Hackpenguin de DockerLabs de nivel medio hemos usado algunas técnicas como:

1. **Escaneo de puertos** con Nmap
2. **Reconocimiento web** con Gobuster
3. **Esteganografía** usando Steghide para extraer un archivo de una imagen y **stegcracker** para crackear su contraseña
4. **Cracking de contraseñas** con John the Ripper para descifrar la contraseña de Keepass (**keepass2john**)
5. **Escalada de privilegios** modificando el script para aplicar SetUID a `/bin/bash` y obtener shell como root.

## Enumeración

Empezamos la enumeración con un escaneo de puertos completo con nmap.

```bash
# Nmap 7.95 scan initiated Thu Apr  3 11:59:06 2025 as: /usr/lib/nmap/nmap -p- --open -sVC --min-rate 3000 -n -Pn -oN escaneo 172.17.0.2
Nmap scan report for 172.17.0.2
Host is up (0.0000030s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.6 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 fa:13:95:24:c7:08:e8:36:51:6d:ab:b2:e5:3e:3b:da (ECDSA)
|_  256 e2:f3:81:1f:7d:d0:ea:ed:e0:c6:38:11:ed:95:3a:38 (ED25519)
80/tcp open  http    Apache httpd 2.4.52 ((Ubuntu))
|_http-server-header: Apache/2.4.52 (Ubuntu)
|_http-title: Apache2 Ubuntu Default Page: It works
MAC Address: 02:42:AC:11:00:02 (Unknown)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Thu Apr  3 11:59:13 2025 -- 1 IP address (1 host up) scanned in 7.06 seconds
```

El escaneo nos reporta dos puertos abiertos:

22/tcp: Donde corre el servicio SSH 

80/tcp: Donde corre el servicio HTTP, con un Apache/2.4.52 y una página por defecto.

### Reconocimiento web

Vamos al navegador para comprobar la página por defecto de Apache y si, allí está.

![apache.png](images/apache.png)

Como no vemos nada interesante por aqui haremos un poco de fuzzing para descubrir directorios o archivos ocultos. 

![gobuster.png](images/gobuster.png)

Gobuster tampoco nos muestra nada interesante, solo una pagina llamada penguin.html y un archivo con una foto de esa misma web.

![web1.png](images/web1.png)

![foto.png](images/foto.png)

## Estenografia

Después de un ratito dando vueltas y palos de ciego se nos ocurre descargar esa imagen y buscar posibles archivos ocultos dentro de ella con técnicas de estenografía

### Steghide

Encontramos una herramienta llamada StegHide que permite tanto incrustar como extraer información oculta en diversos formatos entre ellos imagenes `jpg.`

Usamos el comando `steghide info penguin.jpg` para ver si nos da información sobre posibles datos ocultos, la herramienta nos pide un salvoconduto, es decir una contraseña para acceder a la información. (Eso ya nos demuestra que realmente si existe algo dentro).

![steghide1.png](images/steghide1.png)

Como no tenemos contraseña buscaremos la manera de ejercer fuerza bruta sobre steghide para encontrarla. 

### stegcracker

Encontramos una herramienta para `kali` llamada `stegcracker`. 

La instalamos y ejecutamos y nos encuentra el `salvoconducto`:`chocolate`

![stegcracker.png](images/stegcracker.png)

Ya con la contraseña podemos extraer la información de la imagen, se trata de un archivo de `keepass`  llamado `penguin.kdbx.`

![steghidextract.png](images/steghidextract.png)

Keepass es un gestor de contraseñas que puede contener credenciales cifradas que necesitas descifrar con una contraseña maestra. Como no tenemos esa contraseña podemos intentar descifrarla con `john`, concretamente con `keepass2john`

## John y keepass2john

Extraemos el hash para `john` y nos descifra la contraseña se trata de `penguin:password1`

![john.png](images/john.png)

Ejecutamos keepass y ponemos la clave maestra, nos abre el gestor y localizamos una entrad llamada Pingucontraseña con `usuario:pinguino` y `contraseña:pinguinomaravilloso123`

![keepassi.png](images/keepassi.png)

Como nota, decir que probamos de conectarnos via `SSH` con ese usuario y no funcionó , así que probamos el usuario original que era `penguin` y ahí si que pudimos entrar.

![ssh.png](images/ssh.png)

## Escalada de privilegios

Una vez dentro vemos que en nuestro directorio hay dos archivos un `archivo.txt` que contiene la frase “pinguino no hackeable” y un [`script.sh`](http://script.sh) que contiene un script en `bash` que precisamente es el que crea ese archivo. Nos fijamos en los permisos y el `script.sh` esta escrito por root.

![investigacion.png](images/investigacion.png)

Tambien nos fijamos que nosotros tenemos permisos para modificar el script asi que lo modificamos añadiendo esta linea.

```bash
chmod u+s /bin/bash
```

Esta linea cambia los permisos a `/bin/bash` aplicando el `bit-setuid`, lo que hara es permitir que cualquier usuario que ejecute `/bin/bash` lo haga con privilegios de root.

Ejecutamos el comando y al observar los procesos vemos que el proceso `bash` se esta ejecutando como root por lo que el script ha funcionado, ahora solo debemos abrir una shell en `bash`.

```bash
bash -p
```

Donde el parametro `-p` hara que bash no respete las restricciones de perfil de usuario.

![rootsi.png](images/rootsi.png)

Maquina powneada!