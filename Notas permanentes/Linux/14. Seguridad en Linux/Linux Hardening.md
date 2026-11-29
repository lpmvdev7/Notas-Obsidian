Tipo: Nota permanente
Fecha: 2026-11-17
Referencias:
* https://www.youtube.com/watch?v=xEOT79CQs80
* https://www.youtube.com/watch?v=KRvOByHf5jU
Temas: #Seguridad #Docker #Linux 
### ¿Que es el hardening?
El hardening es la practica de seguridad que nos ayuda a limitar la superficie de impacto de un ataque a nuestros servidores, esto al añadir varias capas de seguridad a nuestro servidor.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTTD_QusEhJkIWehPoQfxUO2cWp66dinvtNuRqSi2Ij2VHoMis2cJFYYPo&s=10)

### ¿Que tenemos que tener en cuenta al hacer hardening de nuestro servidor?
Para hacer hardening de nuestro servidores tenemos que tener en cuenta varias configuraciones, a continuación pasare una lista de todas ellas, y al final de esta nota estaremos configurando un servidor linux con cada paso recomendado.

1. Actualizar y parchear el sistema
2. Crear un administrador seguro
3. Configuración de firewrall
4. Uso de Fail2ban
5. Desactivar servicios innecesarios
6. AppArmor
7. Journalctl
8. Kernel hardening
9. Configuración segura de SSH
10. Auditoria con Lynis

### Haciendo hardening de un servidor
Para este ejemplo usaremos una maquina virtual con ubuntu server instalado, para ello utilizamos QEMU un programa que nos ayuda a crear maquinas virtuales mediante linea de comandos.
Aquí esta el comando que usamos para ejecutar la maquina virtual.
```bash
qemu-system-x86_64   
-enable-kvm \   
-cpu host \
-m 2048 \
-smp 2 \
-drive file=disco/ubuntu-server.qcow2,if=virtio,format=qcow2 \  
-boot order=c \
-netdev user,id=net0,hostfwd=tcp::2222-:22
-device virtio-net-pci,netdev=net0
```

#### Mantener el sistema actualizado
Mantener nuestro sistema al día de las mas recientes actualizaciones es una excelente practica de seguridad, podemos hacer esto con comandos simples de actualización dependiendo de la distribución que estemos usando, pero esto no es del todo confiable ya que mas temprano que tarde nos vamos a olvidar de atender esta necesidad de nuestro sistema. Para ello existe el paquete unattended-upgrades, que mediante un dameon ejecuta estas actualizaciones en segundo plano sin necesidad de que escribamos los comandos a mano.
```bash
# Instalar el paquete unattended-upgrades
sudo apt install unattended-upgrades

# Revisar que el daemon este ejecutandose (active y enabled)
sudo systemctl status unattended-upgrades.service
```

#### Crear un administrador seguro
Dado que el usuario root es muy poderoso, con el fin de asegurar nuestro sistema tenemos que crear un usuario administrador que pertenezca al grupo sudo. 
```bash
# Asginamos un nombre de usuario siguiendo una nomenclatura segura
# <iniciales>-<tipo-usuario>-<hash>
sudo useradd lpmv-adm-a83f92c1 -m -s /bin/bash && sudo passwd lpmv-adm-a83f92c1
sudo usermod -aG sudo lpmv-adm-a83f92c1
```

#### Configuración del firewall
Las reglas del firewall dependen mucho de que servicios queramos que sean accesibles al publico. En este ejemplo únicamente cubriremos la parte mas básica de ufw, pero por ejemplo si tuviéramos un servidor web, lógicamente tendríamos que permitir el trafico entrante al puerto 80, la clave esta aquí, permitir el trafico únicamente en aquellos servicios estrictamente necesarios.
```bash
# Denegar el trafico entrante
sudo ufw default deny incoming 

# Denegar el trafico saliente
sudo ufw default allow outgoing

# Permitir el trafico ssh
sudo ufw allow ssh
```

#### Instalar Fail2ban
Fail2ban detecta los intentos de autenticacion sospechosos en un servidor linux y dado nuestras configuraciones bloquea temporalmente a las direcciones ip que hacen esto.
```bash
# Instalar fail2ban
sudo apt install fail2ban

# Verificar el status de fail2ban
sudo systemctl status fail2ban
```

#### Desactivar servicios innecesarios
Nuestro servidor tiene que tener únicamente lo necesario para servir las aplicaciones de nuestros clientes, para ello tenemos que filtrar y eliminar aquellos servicios que no necesitemos.
```bash
# Ver todos los servicios activos
sudo systemctl list-unit-files --type=service --state=enabled
```
Con el comando anterior podemos hacer una investigación de para que sirve cada uno de los servicios activos y en base a eso tomar la decisión de si apagarlos o no dependiendo de su importancia para nuestras tareas.

#### Usar AppArmor
AppArmor nos permite crear perfiles de seguridad para nuestras aplicaciones, añadiendo una capa extra de seguridad a nuestras aplicaciones. AppArmor viene instalado por defecto en distribuciones de linux derivadas de debian, pero puedo ser utilizado en mas distribuciones.
```bash
# Verificar que apparmor este activo
sudo systemctl status apparmor

#Generar perfiles de seguridad 
```

#### Uso de journalctl
Journalctl es el daemon de logs en sistemas linux, este nos puede decir cualquier cosa que este pasando en nuestros servidores, con conocimientos de esta herramienta podemos programar que los logs de nuestros servicios se manden a cierta hora o muchas otras cosas, es una herramienta muy poderosa para tener nuestros sistemas bien administrados.
```bash
sudo journalctl -p3 -xb
```

#### Kernel hardening
Esta practica consiste en reducir la superficie de un ataque, restringiendo lo que puede hacer el usuario y el propio root, limitar la exposicion de red y bloquear vectores comunes de escala de privilegios o explotación de memoria.

#### SSH Hardening
A continuacion estaremos configurando ssh de tal manera que podamos acceder a nuestro servidor de forma segura.
```bash
# Creamos una llave ssh desde nuestra maquina
ssh-keygen -t ed25519 -C "QEMU-VM"

# Mandamos la llave publica al servidor remoto
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 lpmvdev7@localhost 
```

Para este punto ya podremos entrar a nuestro servidor, pero vale la pena hacer mas configuraciones en ssh para controlar quien y como entra a nuestro servidor.
```bash
# Entramos a la carpeta de configuracion ssh
cd /etc/ssh

# Editamos el siguiente archivo
sudo vim sshd_config
```

Dentro de ese archivo editamos lo siguiente:
```bash
PermitRootLogin no
MaxAuthTries 1
PasswordAuthentication no
```

Recargamos el daemon de ssh
```bash
sudo systemctl daemon-reload

sudo systemctl restart ssh.socket
```

Ahora nadie se puede loguear como root usando ssh, cualquier persona que intente loguearse y falle en la autenticacion sera bloqueada y el acceso mediante contraseña no esta permitido, lo que significa que las unicas personas que pueden acceder al server son aquellas con una llave ssh.

En caso de querer aplicar mas cambios, existe un comando de ssh que nos permite ver la configuración efectiva de OpenSSH, el comando es el siguiente:
```bash
sudo sshd -T
```
#### Auditoria con lynis
Instalamos lynis.
```bash
sudo apt install lynis
```

Hacer una auditoria de nuestro sistema.
```
lynis audit system 
```

### Conclusión
Esta lista de buenas practicas no es una guia absoluta, pero al seguirla podemos estar seguros que estamos añadiendo mas capas de seguridad a nuestras aplicaciones.
### Notas Relacionadas
[[QEMU]]
[[lynis]]
[[apparmor]]
[[Kernel hardening]]
[[journalctl]]
[[ssh]]
[[Fail2ban]]
[[Usuarios]]
[[ufw]]
