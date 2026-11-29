Tipo: Nota permanente
Fecha: 2026-11-26
Referencias:
* https://man7.org/linux/man-pages/man7/capabilities.7.html
Temas: #seguridad-docker #Docker #Capabilities 
### Capabilities en docker
Por defecto los contenedores de docker no tienen capabilites, estan desactivadas, las capabilities le dan acceso a los contenedores a procesos o servicios del host, lo cual se busca evitar a toda costa a menos que sea estrictamente necesario.
El comando mas peligroso en docker respecto a las capabilities es el comando:
```bash
# ESTO ES UNA PESIMA PRACTICA DE SEGURIDAD
docker run --privileged --name=app -d -p 80:80 python:3.11-alpine
```

#### Flags para ejecutar capabilites
A continuación muestro una lista de todas las flags disponibles para implementar capabilities en nuestros contenedores docker.
```bash
--cap-add #Añadir capabilities 
--cap-drop # Eliminar capabilities
--privileged # Correr el contenedor con todos los privilegios
--device=[] # Permitir la ejecuccion de dispositivos dentro del contenedor, alternativa a --privileged
```

#### Uso de cap-drop
Por defecto docker asigna capabiliites de linux a los contenedores, una buena practica de seguridad que podemos hacer es partir desde cero con nuestrsos contenedores e irles asignando capabilities (cap-add) sobre el host conforme estos las necesiten y solo si la necesitan.
```bash
docker run --name=app -d -p 80:80 --cap-drop=ALL python:3.11-slim
```

La documentación oficial de docker nos proporciona una lista de aquellas capabilites que están habilitadas por defecto en los contenedores:
```bash
AUDIT_WRITE
CHOWN
DAC_OVERRIDE
FOWNER
FSETID
KILL
MKNOD
NET_BIND_SERVICE
NET_RAW
SETFCAP
SETGID
SETPCAP
SETUID
SYS_CHROOT
```

#### Uso de cap-add
Así como docker asigna capabilities por defecto a los contenedores, también existe una lista de capabilities que no se encuentran habilitadas por defecto y que pueden estarlo mediante --cap-add.
```bash
docker run --name=mi-web -d -p 80:80 --cap-add=NET_ADMIN mi-react-app:1.0
```

En la documentación de docker existe una lista de aquellas capabilites que no estan añadidas a los contenedores por defecto:
```bash
AUDIT_CONTROL
AUDIT_READ
BLOCK_SUSPEND
BPDF
CHECKPOINT_RESTORE
DAC_READ_SEARCH
IPC_LOCK
IPC_OWNER
LEASE
LINUX_INMUTABLE
MAC_ADMIN
MAC_OVERRIDE
NET_ADMIN
NET_BROADCAST
PERFMON
SYS_ADMIN
SYS_BOOT
SYS_MODULE
SYS_NICE
SYS_PACCT
SYS_PTRACE
SYS_RAWIO
SYS_RESOURCE
SYS_TIME
SYS_TTY_CONFIG
SYSLOG
WAKE_ALARM
```

#### Uso en docker compose
También podemos usar capabilities en archivos de docker compose, aqui un ejemplo:
```yml
services:
  server:
    container_name: "server1"
    image: "busybox"
    stdin_open: true
    tty: true
    cap_drop:
      - ALL
    cap_add:
      - NET_ADMIN
      
```

### Notas Relacionadas
[[Linux Capabilities]]


