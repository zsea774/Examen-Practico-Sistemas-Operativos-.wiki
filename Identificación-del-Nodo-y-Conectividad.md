**Configuración y verificación del hostname:**

Desde la terminal de CentOS Stream 10 se comprobó el nombre del servidor utilizando el siguiente comando:

`hostname`

El resultado obtenido fue `srv.interciclo`, que identifica al servidor dentro de la red local.

**Comprobación de la dirección IP:**

Se verificó la dirección IP asignada a la interfaz de red `enp0s3` mediante el comando:

`ip a`

El servidor utiliza la dirección `192.168.1.59/24`, con puerta de enlace `192.168.1.1`.

**Prueba de conectividad a Internet:**

Para comprobar que el servidor tenía acceso a Internet, se realizó una prueba de conectividad enviando 10 paquetes a la dirección `8.8.8.8`.

`ping -c 10 8.8.8.8`

La prueba se completó correctamente, obteniendo 10 paquetes enviados, 10 recibidos y un 0 % de pérdida.

**Resultado de la prueba:**

<img width="395" height="152" alt="image" src="https://github.com/user-attachments/assets/8224ac69-afaf-4c10-bd0a-539fced4bb2d" />
