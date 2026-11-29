Tipo: Nota permanente
Fecha: 2026-11-21
Referencias:
* 
Temas:  #Redes #Linux #Secure-shell #Seguridad #Comandos 
### ¿Que es sshd?
sshd es el daemon que controla la parte del servidor de openssh, se podria decir que es un comando para ver el estado del daemon de ssh.

El mejor uso que tiene este comando es ver las configuraciones de seguridad de ssh que se aplican para poder entrar a un servidor.
```bash
sudo sshd -T
```

El comando anterior nos muestra todas las configuraciones que se estan aplicando a ssh, esto lo convierte en una herramienta para auditar configuraciones.

En caso de que queramos cambiar las configuraciones de ssh tenemos que editar este archivo.
```bash
sudo vim /etc/ssh/sshd_config
```
### Notas Relacionadas
[[secure shell]]
[[ssh]]

