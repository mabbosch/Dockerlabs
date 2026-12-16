# Dance-samba (DockerLabs)

Creado: 31 de marzo de 2025 13:51

Esta es la primera máquina medium que hago en DockerLabs y la verdad es que me ha gustado bastante, he utilizado técnicas como:

1. Explotación de Samba (SMB) (uso de smbmap y crackmapexec para obtener credenciales).
2. Backdoor SSH (inyección de clave id_rsa.pub para acceso sin contraseña).
3. Escalada de privilegios con abuso del binario file para leer archivos restringidos.

## Enumeración

Empezamos el reto con un escaneo de puertos abiertos, versiones y posibles vulnerabilidades con nmap.

```text
# Nmap 7.95 scan initiated Fri Mar 28 07:56:55 2025 as: /usr/lib/nmap/nmap -p- --open -sVC --min-rate 3000 -n -Pn -oN escaneo 172.17.0.2
Nmap scan report for 172.17.0.2
Host is up (0.0000020s latency).
Not shown: 65531 closed tcp ports (reset)
PORT    STATE SERVICE     VERSION
21/tcp  open  ftp         vsftpd 3.0.5
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_-rw-r--r--    1 0        0              69 Aug 19  2024 nota.txt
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
22/tcp  open  ssh         OpenSSH 9.6p1 Ubuntu 3ubuntu13.4 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 a2:4e:66:7d:e5:2e:cf:df:54:39:b2:08:a9:97:79:21 (ECDSA)
|_  256 92:bf:d3:b8:20:ac:76:08:5b:93:d7:69:ef:e7:59:e1 (ED25519)
139/tcp open  netbios-ssn Samba smbd 4
445/tcp open  netbios-ssn Samba smbd 4
MAC Address: 02:42:AC:11:00:02 (Unknown)
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Host script results:
| smb2-time: 
|   date: 2025-03-28T11:57:08
|_  start_date: N/A
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled but not required

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Fri Mar 28 07:57:12 2025 -- 1 IP address (1 host up) scanned in 17.36 seconds
```

Puertos Abiertos y Servicios:

21 (FTP - vsftpd 3.0.5): Permite acceso anónimo; hay un archivo `nota.txt`.

22 (SSH - OpenSSH 9.6p1): Posible acceso remoto; claves ECDSA y ED25519 identificadas.

139/445 (Samba - SMB): Indica que comparte archivos en red

## FTP

Como vemos que en el puerto 21 existe un archivo llamado `nota.txt` le echaremos un vistazo para ver su contenido ya que podemos acceder fácilmente con anonymous sin necesidad de credenciales.

![ftp.png](images/ftp.png)

La nota nos comenta que Macarena está obsesionada con donald, tendríamos un potencial usuario llamado Macarena.

## Explotación de Samba

A continuación usamos `smbmap` para listar los archivos compartidos, y una vez más nos encontramos con un directorio llamado Macarena.

![smbmap1.png](images/smbmap1.png)

Ahora ya podemos confirmar que Macarena es un usuario, usaremos `crackmapexec` para realizar fuerza bruta y sacar su contraseña para `smb`.

![crackmapexec1.png](images/crackmapexec1.png)

Encontramos el password de macarena que es donald (La pista en el archivo nota.txt ya nos lo estaba anunciando) 

![crackmapexecpass.png](images/crackmapexecpass.png)

Confirmamos que el recurso macarena tenemos permisos de lectura y escritura con `smbmap`

![smb2.png](images/smb2.png)

Nos conectamos al recurso compartido macarena con `smbclient`

Se trata del directorio principal de macarena en `home`

![smbclient1.png](images/smbclient1.png)

Aquí ya encontramos la flag de usuario.

Todavía no tenemos acceso al servidor solo a la carpeta de macarena, y no hay nada más interesante en él.

Probamos las credenciales en el servicio `SSH` por si existía la reutilización de contraseñas pero no sirve. 

Lo que si detectamos es que no existe un directorio `.ssh` por tanto podemos crear una clave `id-rsa` para intentar conectarnos a través de ella.

## Claves id_rsa (Backdoor SSH)

Se generarán dos archivos:

Clave privada (id_rsa): Nunca debe compartirse.

Clave pública (id_rsa.pub): Se puede compartir y es la que se añade a servidores para autenticación sin contraseña.

![keygen.png](images/keygen.png)

- t rsa: Especifica el tipo de clave a generar (en este caso, RSA).
- b 4096: Define el tamaño de la clave en bits (4096 bits para mayor seguridad).

Ahora haremos una copia de las claves a nuestro directorio.

```bash
cp /root/.ssh/id_rsa.pub authorized_keys
cp /root/.ssh/id_rsa.pub id_rsa.pub
```

Creamos el archivo .ssh y ponemos las claves allí.

![backdoor.png](images/backdoor.png)

Ahora solo tenemos que conectarnos por SSH y como agregamos nuestra clave pública en authorized_keys accedemos sin que nos pida contraseña.

![ssh.png](images/ssh.png)

## Escalada de privilegios

En el directorio home encontramos otro llamado secret que dentro contiene un archivo con un hash.

![directorios.png](images/directorios.png)

Nos lo llevamos  a cyberchef para intentar descifrar el contenido, `supersecurepassword`

![pass.png](images/pass.png)

Ejecutamos el comando `sudo -l` y nos pide el password de macarena, probamos el password que habíamos encontrado y funciona, macarena puede usar el comando `file` con privilegios de `root`.

![sudol.png](images/sudol.png)

Nos informamos en la web gtfobins de como aprovecharnos de este binario y nos dice que con esto podremos leer archivos.

Solo hemos de crear una variable con la ruta al archivo a leer y usar `file -f` para leer el contenido del archivo con privilegios elevados.

Probamos de leer la flag de root pero la máquina nos trolea un poco.

![troleo.png](images/troleo.png)

Llegados a este punto intentamos buscar archivos interesantes para poder leer con `find`.

`find / -name "*.txt" 2>/dev/null`

Encontramos un archivo de texto llamado `password.txt` que está creado por `root` y solo él puede leer, nos aprovechamos de file para acceder a él y encontramos el password de `root`

![passwordroot.png](images/passwordroot.png)

![rootpass.png](images/rootpass.png)

¡Nos convertimos en root! y ya podemos acceder a su directorio y leer la flag. Máquina powneada.

![root.png](images/root.png)