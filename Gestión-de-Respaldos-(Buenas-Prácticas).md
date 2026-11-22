# 2.2 Gestión de Respaldos (Buenas Prácticas)

**Creación de copias de seguridad:**

Antes de realizar modificaciones en los archivos de configuración de los servicios DNS, Apache y SSH, se realizaron copias de seguridad para evitar la pérdida de información y poder recuperar las configuraciones anteriores en caso de algún error.

Para organizar los respaldos se utilizó el siguiente directorio:

`/root/backups_interciclo/`

**Respaldo de la configuración del servidor DNS:**

Se realizó una copia del archivo de configuración de BIND, donde se encuentran las configuraciones principales del servicio DNS.

```bash
sudo cp -a /etc/named.conf /root/backups_interciclo/named.conf.actual
```

Este respaldo permite conservar la configuración del servidor DNS.

**Respaldo de la configuración de Apache:**

Se realizó una copia del archivo principal de configuración del servidor web Apache.

```bash
sudo cp -a /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.actual
```

Este archivo contiene las configuraciones generales utilizadas para el funcionamiento del servidor web.

**Respaldo de la configuración SSH:**

También se realizó una copia del archivo de configuración de SSH, utilizado para administrar el acceso remoto al servidor.

```bash
sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.actual
```

Este respaldo permite conservar la configuración del servicio SSH, incluyendo los ajustes realizados para el puerto personalizado.

**Verificación de los respaldos realizados:**

Después de realizar las copias de seguridad, se utilizó el siguiente comando para comprobar que los archivos se encontraban guardados correctamente.

```bash
sudo ls -lh /root/backups_interciclo/
```

Al ejecutar el comando se visualizaron los archivos de respaldo correspondientes a DNS, Apache y SSH.

También se conservaron respaldos anteriores, como `sshd_config.original`, `sshd_config.seguridad` y `welcome.conf.original`.

**Evidencia de los respaldos:**

*Insertar aquí la captura de pantalla donde se muestran los archivos almacenados en `/root/backups_interciclo/`.*

**Resultado:**
<img width="446" height="311" alt="image" src="https://github.com/user-attachments/assets/96077b30-bf4b-425b-9fae-52fc7bdf4123" />

Se logró verificar que los archivos de configuración de los servicios principales cuentan con copias de seguridad dentro del directorio establecido.

De esta manera, se pueden recuperar las configuraciones guardadas en caso de que se presenten errores durante la administración del servidor CentOS Stream 10.
