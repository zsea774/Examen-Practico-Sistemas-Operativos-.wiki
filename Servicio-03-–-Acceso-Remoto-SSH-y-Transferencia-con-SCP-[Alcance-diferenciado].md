## 01. Arquitectura y Requisitos

SSH (Secure Shell) es un protocolo que permite acceder y administrar servidores de manera remota mediante conexiones seguras.

En esta práctica se implementó el servicio SSH en CentOS Stream 10, utilizando un puerto personalizado para el acceso remoto y restringiendo el ingreso directo del usuario root.

**Características del servidor:**

1. - **Sistema operativo:** CentOS Stream 10
2. - **Servicio:** OpenSSH
3. - **Nombre del servidor:** srv.interciclo
4. - **Dirección IP:** 192.168.1.59
5. - **Dominio:** ssh.interciclo.lab
6. - **Puerto personalizado:** 2222
7. - **Usuario:** acarmona
8. - **Cliente remoto:** MobaXterm desde Windows

Para la modalidad individual se requiere comprobar la conexión SSH mediante el dominio y el puerto personalizado. La transferencia de archivos mediante SCP no es obligatoria.

## 02. Despliegue y Configuración

### Instalación y verificación del servicio

Se verificó que el servicio SSH estuviera disponible, activo y habilitado para iniciarse automáticamente con el sistema operativo.

### Respaldo de la configuración

Antes de realizar modificaciones, se respaldó el archivo principal de configuración de SSH en el directorio /root/backups_interciclo/, con la finalidad de conservar una copia de seguridad.

### Configuración del puerto SSH

Se modificó la configuración del servicio para utilizar el puerto 2222 en lugar del puerto predeterminado 22.

También se deshabilitó el acceso remoto directo del usuario root, permitiendo la administración mediante un usuario autorizado.

Posteriormente, se verificó la configuración efectiva y se recargó el servicio para aplicar los cambios.

## 03. Seguridad: SELinux y Firewall

### Configuración de SELinux

Se comprobó que SELinux reconoce el puerto 2222 como un puerto autorizado para el servicio SSH, permitiendo su funcionamiento bajo las políticas de seguridad del sistema.

### Configuración del firewall

Se verificó que el firewall permite las conexiones entrantes mediante el puerto 2222/TCP, necesario para establecer conexiones remotas al servidor.

### Restricción del usuario root

Se comprobó que el acceso remoto directo del usuario root se encuentra deshabilitado, mejorando la seguridad del servidor.

## 04. Pruebas de Aceptación y Troubleshooting

### Verificación de la configuración SSH

Se comprobó que el servicio utiliza correctamente el puerto personalizado 2222 y que el acceso directo del usuario root está restringido.

<img width="485" height="98" alt="image" src="https://github.com/user-attachments/assets/df5f11a9-05db-43b2-8f15-f62f996fe905" />


Se verificó la configuración del puerto 2222, la restricción del usuario root y la autorización del puerto mediante SELinux.

<img width="633" height="422" alt="image" src="https://github.com/user-attachments/assets/a2f84a4e-fd9e-43fe-94c1-b8ea82320d02" />

<img width="326" height="112" alt="image" src="https://github.com/user-attachments/assets/f25a2bb6-be18-4819-870c-eff9ccb43633" />
