Tipo: Nota permanente
Fecha: 2026-11-22
Referencias:
* https://docs.docker.com/engine/security/rootless/#install 
* https://www.youtube.com/watch?v=JuHeBBRaLWc
Temas: #root #Docker #Seguridad #seguridad-docker 
### ¿Que es el Rootless mode en docker?
El rootles mode de docker es una forma de utilizar docker sin ser el usuario root, el usuario root es el usuario mas poderosos en sistemas unix, el enfoque del modo rootless en docker es que el usuario no sea root al momento de ejecutar el daemon de docker, dado que esto permite a posibles atacantes explotar vulnerabilidades y tomar el control del host.
![](https://joeeey.com/static/7f75c190da09969d5c2a95fce8dbb30f/d8bb9/covers.png)

### Verificando el usuario con el que correo docker
Para verificar el usuario con el que corre el daemon de docker utilizamos el siguiente comando:
```bash
# Ver a quien petenece el daemon de docker
ps -fC dockerd
```

La salida del comando es la siguiente
```bash
UID          PID    PPID  C STIME TTY          TIME CMD
root        1933       1  0 10:51 ?        00:00:04 /usr/bin/dockerd -H fd:// --containerd=/ru
```

#### Instalar docker rotless
Ahora que ya sabemos que el daemon de docker se ejecuta como root tenemos que asegurarnos de instalar el rootless mode, dado que la ejecución como root representa un riesgo de seguridad para el servidor donde se ejecuta docker.
```bash
# Instalamos el paquete uidmap
sudo apt install uidmap

# Verificamos que los siguientes archivos tengan al menos 65536 UIDs y GIDs suboridinadas para el usuario.
grep ^$(whoami): /etc/subuid
grep ^$(whoami): /etc/subgid

# Verificamos el status del daemon de docker
sudo systemctl status docker

# Deshabilitamos el daemon de docker
sudo systemctl disable --now docker.service docker.socket

# Eliminamos el socket de docker
sudo rm /var/run/docker.sock

# Ejecutamos el script de instalacion de dockerd-rootless
dockerd-rootless-setuptool.sh install

# Verificar que docker este ejecutado en modo rootless
systemctl --user status docker.service
```

### Notas Relacionadas
[[Buenas practicas de seguridad en Docker]]
[[Linux Hardening]]

