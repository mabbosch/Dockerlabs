# Mirame (DockerLabs)

## Reconocimiento

### nmap

Empezamos con un escaneo de puertos y versiones con nmap.

```tsx
# Nmap 7.95 scan initiated Mon May 19 13:10:29 2025 as: /usr/lib/nmap/nmap -p- --open -sVC -n -Pn --min-rate 5000 -oN escaneo.txt 172.17.0.2
Nmap scan report for 172.17.0.2
Host is up (0.0000030s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.2p1 Debian 2+deb12u3 (protocol 2.0)
| ssh-hostkey: 
|   256 2c:ea:4a:d7:b4:c3:d4:e2:65:29:6c:12:c4:58:c9:49 (ECDSA)
|_  256 a7:a4:a4:2e:3b:c6:0a:e4:ec:bd:46:84:68:02:5d:30 (ED25519)
80/tcp open  http    Apache httpd 2.4.61 ((Debian))
|_http-title: Login Page
|_http-server-header: Apache/2.4.61 (Debian)
MAC Address: 02:42:AC:11:00:02 (Unknown)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Mon May 19 13:10:36 2025 -- 1 IP address (1 host up) scanned in 7.11 seconds
```

Nmap nos reporta dos puertos abiertos:

22/tcp - SSH OpenSSH 9.2p1

80/tcp - http    Apache httpd 2.4.61 

### Reconocimiento web

Nos dirigimos al navegador para ver qué podemos encontrar y nos topamos con un panel de login.

Hacemos algunas pruebas de usuarios y password por defecto pero no ocurre nada.

![web1.png](images/web1.png)

### Gobuster

Realizamos un poco de fuzzing de directorios para ver si encontramos algo.

Encontramos un para de directorios , uno llamado `page.php` y otro llamado `auth.php`

![gobuster.png](images/gobuster.png)

`Auth.php` parece contener un mensaje de error de cuando fallamos en el login.

![auth.png](images/auth.png)

`Page.php`  Contiene un panel donde introducimos una ciudad y nos reporta la temperatura.

![page.png](images/page.png)

Llegados a este punto y después de hacer algunas pruebas volvemos al panel de login y introducimos una comilla en la parte del usuario y una contraseña cualquiera y la web nos da un error que nos confirma la `sql injection.`

![error sql.png](images/error_sql.png)

## Explotación

### Sqlmap

Usamos sqlmap para probar las inyecciones enviandole una data cualquiera, en este caso admin y test.

```tsx
sqlmap -u "[http://172.17.0.2/auth.php](http://172.17.0.2/auth.php)" --data="username=admin&password=test" --dbs --batch
```

![sqlmap1.png](images/sqlmap1.png)

Encontramos una base de datos llamada `users`.

![sqlmap1a.png](images/sqlmap1a.png)

Vamos a por las tablas,

```tsx
sqlmap -u "[http://172.17.0.2/auth.php](http://172.17.0.2/auth.php)" --data="username=admin&password=test" -D users --tables --batch
```

Encontramos una tabla llamada usuarios.

![sqlmap2.png](images/sqlmap2.png)

Ahora miraremos las columnas para ver si contienen passwords.

```tsx
sqlmap -u "[http://172.17.0.2/auth.php](http://172.17.0.2/auth.php)" --data="username=admin&password=test" -D users -T usuarios --columns --batch
```

Contiene usernames y passwords.

![sqlmap3.png](images/sqlmap3.png)

Volcamos toda la info de la tabla y encontramos varios usuarios y contraseñas.

```tsx
sqlmap -u "[http://172.17.0.2/auth.php](http://172.17.0.2/auth.php)" --data="username=admin&password=test" -D users -T usuarios --dump --batch 
```

![sqlmap4.png](images/sqlmap4.png)

En la tabla nos aparece un usuario llamado `directorio` con un password `directoriotravieso`, despues de quedarme un poco atascada, probé en poner ese password en la url y Bingo! encontramos una imagen.

![directorio.png](images/directorio.png)

![directorioimagen.png](images/directorioimagen.png)

### Esteganografia (steghide,stegcracker)

Nos llevamos la imagen a nuestra maquina para analizarla bien.

Utilizamos steghide para ver si esta ocultando algún archivo con esteganografia.

![steghide.png](images/steghide.png)

Nos pide un passphrase por lo que esta claro que si esta escondiendo algún tipo de archivo.

Usamos stegcracker para intentar sacar el passphrase. Lo encontramos, es `chocolate`

![stegcracker.png](images/stegcracker.png)

Extraemos la data, un archivo zip llamado ocultito.zip.

![ocultito.png](images/ocultito.png)

### John

Al intentar descomprimir el archivo vemos que tambien esta protegido por contraseña, asi que usaremos las herramientas de John para averiguarlo.

Primero zip2john

![zip2john.png](images/zip2john.png)

Después John, encontramos el password `stupid1`

![john1.png](images/john1.png)

![john2.png](images/john2.png)

Al descomprimirlo nos aparece un archivo de texto llamado `secret.txt` que contiene unas credenciales. `carlos:carlitos`

![ocultitodesc.png](images/ocultitodesc.png)

Probamos de conectarnos por SSH y funciona.

![ssh.png](images/ssh.png)

## Escalada de privilegios

Para escalar privilegios no tenemos suerte con `sudo` pero los binarios `SUID` si encontramos uno interesante, `find`

![suid.png](images/suid.png)

Encontramos en GTFObins un comando para la escalado, ya somos `root`.

![root.png](images/root.png)