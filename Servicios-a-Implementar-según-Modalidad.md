Para el desarrollo del examen práctico individual se implementaron tres servicios principales en el sistema operativo CentOS Stream 10: DNS mediante BIND, servidor web mediante Apache y acceso remoto mediante SSH.

Estos servicios permiten resolver nombres de dominio dentro de la red local, acceder a una página web y administrar el servidor de forma remota desde otra computadora.

El servidor utilizado tiene las siguientes características:

- **Sistema operativo:** CentOS Stream 10
- **Hostname:** srv.interciclo
- **Usuario:** acarmona
- **Dirección IP:** 192.168.1.59
- **Dominio local:** interciclo.lab
- **Interfaz de red:** enp0s3

---

# Servicio 01 — Servidor DNS (named / BIND)

## 01. Arquitectura y Requisitos

**Descripción del servicio:**

El servidor DNS permite traducir nombres de dominio a direcciones IP. Esto facilita la comunicación entre los equipos, ya que los usuarios pueden acceder a los servicios mediante nombres en lugar de escribir directamente sus direcciones IP.

Para esta práctica se utilizó BIND, cuyo servicio en CentOS Stream 10 se denomina `named`.

Se configuró el dominio local `interciclo.lab`, permitiendo identificar los servicios mediante los siguientes nombres:

- `web.interciclo.lab` — Servidor web Apache.
- `ssh.interciclo.lab` — Acceso remoto SSH.

Ambos nombres apuntan a la dirección IP `192.168.1.59`, correspondiente al servidor CentOS.

**Características del servicio:**

- Paquete: bind
- Servicio: named
- Puerto: 53 TCP/UDP
- Archivo principal: `/etc/named.conf`
- Directorio de zonas: `/var/named/`
- Respaldo: `/root/backups_interciclo/named.conf.actual`

## 02. Despliegue y Configuración

**Instalación del servidor DNS:**

Para instalar el servicio BIND en CentOS Stream 10 se utiliza el siguiente comando:

```bash
sudo dnf install bind bind-utils -y
```

El paquete `bind` proporciona el servidor DNS y `bind-utils` incluye herramientas de consulta como `dig`.

**Configuración del servicio:**

El archivo principal de configuración se encuentra en:

```bash
/etc/named.conf
```

Para consultar su contenido se puede utilizar:

```bash
sudo cat /etc/named.conf
```

En este archivo se establece la configuración general del servidor y la declaración de la zona DNS.

La zona utilizada en esta práctica es `interciclo.lab`.

Los registros DNS necesarios son:

- **NS:** identifica el servidor de nombres autorizado.
- **A:** relaciona los nombres de los servicios con la dirección IPv4.

En esta práctica se comprobó que los registros A de `web.interciclo.lab` y `ssh.interciclo.lab` apuntan a `192.168.1.59`.

**Nota para la documentación:** agregar aquí una captura del archivo de zona real, donde se observen los registros NS y A. No se incluye una configuración inventada porque debe coincidir con la que está guardada en el servidor.

**Habilitación del servicio:**

Para comprobar que el servicio DNS se encuentra activo se ejecutó:

```bash
sudo systemctl is-active named
```

Resultado obtenido:

```text
active
```

También se comprobó que el servicio está habilitado para iniciarse automáticamente:

```bash
sudo systemctl is-enabled named
```

Resultado:

```text
enabled
```

**Evidencia:** insertar captura del estado del servicio `named`.

## 03. Aseguramiento Seguridad SELinux/Firewall

**Configuración del firewall:**

Para permitir las consultas DNS se habilitó el servicio DNS en el firewall.

El comando utilizado para consultar la configuración fue:

```bash
sudo firewall-cmd --list-all
```

En los resultados se observó el servicio `dns` entre los servicios permitidos.

Esto permite recibir consultas DNS a través del puerto 53.

**Verificación de puertos:**

Para comprobar los puertos utilizados por el servidor se ejecutó:

```bash
sudo ss -tulpn | grep -E ':(22|53|80|2222)\b'
```

En el resultado se observó que el servicio DNS escuchaba en el puerto 53 mediante TCP y UDP.

**Seguridad SELinux:**

SELinux permite controlar el acceso de los procesos a los recursos del sistema.

Para verificar su estado se utiliza:

```bash
getenforce
```

Durante las comprobaciones del servidor se verificó que SELinux se encontraba en modo `Enforcing`.

Esto significa que sus políticas de seguridad permanecen activas.

**Evidencia:** insertar captura del firewall y del estado de SELinux.

## 04. Pruebas de Aceptación y Troubleshooting

**Comprobación de la resolución DNS:**

Para verificar que el servidor resolvía correctamente los nombres de dominio, se ejecutaron las siguientes consultas desde CentOS:

```bash
dig @192.168.1.59 web.interciclo.lab +short
```

Resultado:

```text
192.168.1.59
```

También se verificó el dominio del servicio SSH:

```bash
dig @192.168.1.59 ssh.interciclo.lab +short
```

Resultado:

```text
192.168.1.59
```

Estas pruebas demostraron que el servidor DNS respondía correctamente a las consultas de los dos nombres de servicio.

**Comprobación desde Windows:**

Desde la consola de Windows se utilizó:

```cmd
nslookup web.interciclo.lab 192.168.1.59
```

Y posteriormente:

```cmd
nslookup ssh.interciclo.lab 192.168.1.59
```

Ambas consultas devolvieron la dirección IP `192.168.1.59`.

**Problema encontrado:**

Durante las pruebas, Windows no conseguía resolver `ssh.interciclo.lab` cuando se consultaba sin especificar el servidor DNS.

El sistema estaba utilizando otro servidor DNS, por lo que aparecía el mensaje:

```text
Non-existent domain
```

**Solución aplicada:**

Se verificó la configuración DNS de Windows y se comprobó que el servidor CentOS respondía correctamente al consultar directamente la dirección `192.168.1.59`.

También se configuró una entrada local de resolución de nombres en el archivo `hosts` de Windows para permitir el acceso mediante el dominio.

Posteriormente, el comando:

```cmd
ping -4 ssh.interciclo.lab
```

respondió correctamente desde `192.168.1.59`.

Es importante aclarar que el archivo `hosts` permite resolver nombres localmente, pero la validación del servicio BIND se realizó mediante `dig` y `nslookup` consultando directamente al servidor DNS.

**Resultado:**

Se comprobó el funcionamiento del servidor DNS y la resolución de los nombres utilizados para Apache y SSH.

**Evidencias para insertar:**

- Captura de las consultas `dig`.
- Captura de `nslookup` desde Windows.
- Captura del error de resolución encontrado.
- Captura de la resolución correcta.

---

# Servicio 02 — Servidor Web (httpd / Apache)

## 01. Arquitectura y Requisitos

**Descripción del servicio:**

Apache es un servidor web que permite publicar páginas y acceder a ellas mediante un navegador utilizando el protocolo HTTP.

En esta práctica se utilizó Apache para mostrar la página de prueba original de CentOS, personalizada con la identificación del estudiante y la referencia al logo institucional.

El servidor web se encuentra en la dirección `192.168.1.59` y puede consultarse mediante el dominio:

`http://web.interciclo.lab/`

**Características del servicio:**

- Paquete: httpd
- Servicio: httpd
- Puerto: 80 TCP
- Archivo principal: `/etc/httpd/conf/httpd.conf`
- Configuración de bienvenida: `/etc/httpd/conf.d/welcome.conf`
- Directorio web: `/var/www/html/`
- Página de prueba: `/usr/share/httpd/noindex/index.html`
- Respaldo: `/root/backups_interciclo/httpd.conf.actual`

## 02. Despliegue y Configuración

**Instalación de Apache:**

Para instalar Apache en CentOS Stream 10 se utiliza:

```bash
sudo dnf install httpd -y
```

**Verificación del servicio:**

Para comprobar que Apache estaba funcionando se ejecutó:

```bash
sudo systemctl is-active httpd
```

Resultado:

```text
active
```

También se comprobó su habilitación:

```bash
sudo systemctl is-enabled httpd
```

Resultado:

```text
enabled
```

**Configuración del directorio web:**

El directorio principal de Apache se encuentra en:

```bash
/var/www/html/
```

Para revisar los archivos disponibles se ejecutó:

```bash
sudo ls -la /var/www/html/
```

Se encontraron una página `index.html`, archivos de respaldo y la imagen institucional `ucuencatec.jpg`.

**Personalización de la página de prueba:**

Para cumplir con la modalidad individual se conservó la página de prueba de CentOS, incluyendo la identificación:

`En Mantenimiento por Andy Carmona`

También se agregó una referencia a la imagen institucional:

```html
<img src="/ucuencatec.jpg" alt="UCUENCATEC">
```

**Problema con la página principal:**

Inicialmente Apache mostraba una página sencilla de mantenimiento almacenada en `/var/www/html/index.html`.

Esta página tenía prioridad sobre la página original de prueba de CentOS.

Para solucionar el problema se realizó un respaldo:

```bash
sudo cp -a /var/www/html/index.html /var/www/html/index.html.antes_examen
```

Posteriormente se cambió el nombre del archivo:

```bash
sudo mv /var/www/html/index.html /var/www/html/index.html.temporal
```

De esta manera Apache volvió a mostrar su página de prueba original, que ya contenía la identificación del estudiante.

**Evidencia:** insertar captura de la página de prueba de CentOS con el mensaje de mantenimiento.

## 03. Aseguramiento Seguridad SELinux/Firewall

**Configuración del firewall:**

Para permitir el acceso al servidor web se verificó que el servicio HTTP estuviera habilitado.

```bash
sudo firewall-cmd --list-all
```

En los resultados se observó:

```text
services: cockpit dhcpv6-client dns http ssh
```

El servicio `http` permite las conexiones al servidor Apache mediante el puerto 80.

**Comprobación del puerto HTTP:**

Para verificar que Apache escuchaba en el puerto correspondiente se ejecutó:

```bash
sudo ss -tulpn | grep ':80'
```

En la comprobación se observó que Apache estaba escuchando en el puerto 80.

**Seguridad SELinux:**

Se mantuvo SELinux habilitado en modo `Enforcing`.

Para restaurar el contexto de seguridad de la página web se utilizó:

```bash
sudo restorecon -v /var/www/html/index.html
```

Este comando se ejecutó cuando la página personalizada todavía estaba almacenada en el directorio web.

## 04. Pruebas de Aceptación y Troubleshooting

**Comprobación del servidor web:**

Para verificar la respuesta de Apache se utilizó:

```bash
curl -I http://192.168.1.59/
```

Inicialmente se obtuvo:

```text
HTTP/1.1 403 Forbidden
```

**Problema encontrado:**

El servidor no encontraba una página principal válida en el directorio `/var/www/html/`.

Al revisar los registros de Apache se encontró un mensaje que indicaba que no existía un archivo `index.html` válido para mostrar el contenido.

**Primera solución aplicada:**

Se recuperó temporalmente una página HTML desde un respaldo:

```bash
sudo cp /var/www/html/index.html.respaldo /var/www/html/index.html
```

Después se restauró el contexto de seguridad:

```bash
sudo restorecon -v /var/www/html/index.html
```

Al repetir la consulta se obtuvo:

```text
HTTP/1.1 200 OK
```

**Recuperación de la página original de CentOS:**

Posteriormente, para cumplir con los requisitos de la modalidad individual, se conservó la página de prueba de Apache y se retiró temporalmente el archivo `index.html` personalizado.

Al abrir el navegador apareció correctamente la página original de CentOS con el mensaje:

`En Mantenimiento por Andy Carmona`

**Comprobación del logo institucional:**

Para verificar que Apache podía entregar la imagen se ejecutó:

```bash
curl -I http://192.168.1.59/ucuencatec.jpg
```

Resultado:

```text
HTTP/1.1 200 OK
Content-Type: image/jpeg
```

La respuesta confirmó que el archivo de imagen estaba disponible en el servidor, aunque se debe revisar su visualización completa en la página.

**Acceso mediante el dominio:**

Finalmente se abrió el navegador y se ingresó:

`http://web.interciclo.lab/`

La página de prueba de CentOS se mostró correctamente.

**Resultado:**

Se comprobó que Apache estaba activo, que respondía mediante HTTP y que la página de prueba podía consultarse utilizando el nombre de dominio configurado.

**Evidencias para insertar:**

- Captura del servicio `httpd` activo.
- Captura del error `403 Forbidden`.
- Captura de la respuesta `200 OK`.
- Captura de la página original de CentOS.
- Captura del acceso mediante `web.interciclo.lab`.

---

# Servicio 03 — Acceso Remoto SSH

## 01. Arquitectura y Requisitos

**Descripción del servicio:**

SSH es un protocolo que permite acceder de forma remota a un servidor mediante una conexión cifrada.

En esta práctica se utilizó OpenSSH para administrar CentOS Stream 10 desde Windows mediante la herramienta MobaXterm.

Como requisito del examen individual, se configuró un puerto personalizado y se comprobó la conexión mediante un nombre de dominio.

**Características del servicio:**

- Servicio: sshd
- Puerto personalizado: 2222 TCP
- Archivo principal: `/etc/ssh/sshd_config`
- Dominio: `ssh.interciclo.lab`
- Dirección IP: `192.168.1.59`
- Usuario: `acarmona`
- Cliente SSH: MobaXterm
- Respaldo: `/root/backups_interciclo/sshd_config.actual`

## 02. Despliegue y Configuración

**Configuración del servicio SSH:**

El archivo principal de configuración se encuentra en:

```bash
/etc/ssh/sshd_config
```

Para modificar su contenido se utilizó:

```bash
sudo nano /etc/ssh/sshd_config
```

**Configuración del puerto personalizado:**

Se configuró SSH para utilizar el puerto `2222`, en lugar del puerto predeterminado `22`.

La configuración efectiva fue:

```text
Port 2222
```

**Comprobación de la configuración:**

Para verificar el puerto y las opciones de autenticación se ejecutó:

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication) '
```

Resultado:

```text
port 2222
permitrootlogin no
passwordauthentication yes
```

Esto demuestra que SSH utiliza el puerto personalizado, que no permite el inicio de sesión directo de root y que mantiene habilitada la autenticación mediante contraseña.

**Respaldo de la configuración:**

Antes de realizar los cambios de seguridad se guardó una copia del archivo de configuración.

```bash
sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.seguridad
```

Posteriormente también se realizó un respaldo de la configuración actual:

```bash
sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.actual
```

**Validación de la configuración:**

Antes de aplicar los cambios se utilizó:

```bash
sudo sshd -t
```

Este comando permite detectar errores de sintaxis en la configuración.

Después se aplicaron los cambios mediante:

```bash
sudo systemctl reload sshd
```

**Comprobación del servicio:**

Se ejecutó:

```bash
sudo systemctl is-active sshd
```

Resultado:

```text
active
```

También se verificó que el servicio estuviera habilitado:

```bash
sudo systemctl is-enabled sshd
```

Resultado:

```text
enabled
```

## 03. Aseguramiento Seguridad SELinux/Firewall

**Deshabilitación del acceso root:**

Como medida de seguridad se configuró:

```text
PermitRootLogin no
```

Esto impide el acceso directo al servidor utilizando la cuenta root mediante SSH.

**Configuración de autenticación:**

Se mantuvo habilitada la autenticación mediante contraseña:

```text
PasswordAuthentication yes
```

Esta configuración permitió realizar las pruebas desde MobaXterm utilizando el usuario `acarmona`.

**Problema con la configuración de seguridad:**

Durante las comprobaciones se observó que, aunque el archivo principal contenía `PermitRootLogin no`, la configuración efectiva seguía mostrando:

```text
permitrootlogin yes
```

Al revisar los archivos se encontró una configuración adicional:

```text
/etc/ssh/sshd_config.d/01-permitrootlogin.conf
```

Este archivo contenía una directiva que permitía el acceso root.

**Solución aplicada:**

Se revisó el archivo adicional y se corrigió la configuración para deshabilitar el acceso root.

Después se comprobó nuevamente:

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication) '
```

Resultado:

```text
port 2222
permitrootlogin no
passwordauthentication yes
```

**Configuración del firewall:**

Se verificó que el puerto personalizado estuviera permitido.

```bash
sudo firewall-cmd --list-all
```

En el resultado apareció:

```text
ports: 2222/tcp
```

Esto confirmó que el firewall permitía las conexiones SSH por el puerto personalizado.

**Configuración de SELinux:**

Para comprobar los puertos autorizados para SSH se ejecutó:

```bash
sudo semanage port -l | grep ssh_port_t
```

Resultado:

```text
ssh_port_t    tcp    2222, 22
```

Esto demuestra que SELinux reconocía el puerto `2222` como permitido para el servicio SSH.

No fue necesario deshabilitar SELinux.

## 04. Pruebas de Aceptación y Troubleshooting

**Conexión remota desde MobaXterm:**

Para comprobar el funcionamiento del servicio SSH se creó una sesión desde Windows utilizando los siguientes datos:

- Tipo de sesión: SSH
- Remote host: `ssh.interciclo.lab`
- Username: `acarmona`
- Port: `2222`

Después de establecer la conexión se accedió correctamente a la terminal del servidor CentOS Stream 10.

**Verificación del hostname:**

Desde la sesión remota se ejecutó:

```bash
hostname
```

Resultado:

```text
srv.interciclo
```

**Com
**Verificación del estado del servidor DNS:**

Para comprobar que el servidor DNS se encuentra funcionando correctamente, se ejecutó el siguiente comando:

`sudo systemctl status named --no-pager`

Como resultado, se observó que el servicio `named` se encontraba activo (`active (running)`) y habilitado (`enabled`) para iniciarse automáticamente con el sistema.

**Evidencia del estado del servicio DNS:**

<img width="446" height="197" alt="image" src="https://github.com/user-attachments/assets/921674a4-e36c-41ac-b383-8a7618798cc4" />
**Verificación del archivo de configuración DNS:**

Se revisó el archivo principal de configuración del servidor DNS BIND mediante el siguiente comando:

`sudo cat /etc/named.conf`

Este archivo contiene los parámetros generales del servicio DNS y la configuración de las zonas utilizadas por el servidor.

**Evidencia de la configuración DNS:**`
<img width="304" height="358" alt="image" src="https://github.com/user-attachments/assets/0853097c-15fa-48ef-a427-e1d9b77b1a8f" />
**Configuración de los registros DNS:**

Se configuró la zona directa `interciclo.lab`, utilizando registros NS y A para identificar el servidor de nombres y relacionar los servicios con su dirección IP.

Los nombres configurados son:

- `web.interciclo.lab`
- `ssh.interciclo.lab`

Ambos apuntan a la dirección IP `192.168.1.59`.

**Evidencia de los registros DNS:**

**Configuración de los registros DNS:**

Se configuró la zona directa `interciclo.lab`, utilizando registros NS y A para identificar el servidor de nombres y relacionar los servicios con su dirección IP.

Los nombres configurados son:

- `web.interciclo.lab`
- `ssh.interciclo.lab`

Ambos apuntan a la dirección IP `192.168.1.59`.

**Evidencia de los registros DNS:**



