Tipo: Nota permanente
Fecha: 2026-11-25
Referencias:
* 
Temas: #Docker #Docker-volumes #read 
### ¿Que es un contenedor Read-only?
Los contenedores read-only son contenedores cuyo sistema de archivos no podemos modificar, solo leer. Si queremos crear un archivo estos no lo permitiraran.

```bash
# Cracion de un contenedor de solo lectura
docker run --name="ubuntu" -ti --read-only ubuntu:latest
```

### El problema con los contenedores Read-only
Los contenedores read-only nos ayudan a prevenir posibles modificaciones indeseadas en nuestros sistemas de archivos, pero en algunas ocasiones esto puede resultar contraproducente, en ciertas ocasiones nuestros sistemas necesitaran crear archivos u otras operaciones de escrituras. Para estos casos existen dos soluciones:

#### Creación de sistema de archivos temporal con tmpfs para almacenamiento temporal en el contenedor
Con la opción **--tmpfs** podemos crear una sistema de archivos temporal en la memoria RAM.
```bash
# Contenedor read-only con un filesystem de escritura en /tmp
docker run --name="server" --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m -ti ubuntu:latest
```

#### Volúmenes de Docker
Si no queremos montar un sistema de archivos temporal tambien podemos montar un volumen con permisos de escritura.
```bash
docker run --name="d-server" --read-only -v /home/pablo/read-only-examples/mi-data:/mi-data:rw -ti debian:latest
```

#### Read-only en docker-compose
Este es un ejemplo de como se habilita read-only en archivos de docker compose.
```yml
services:
	api:
		image: python:3.12-slim
		read_only: true
		tmpfs:
			- /tmp:rw,noexec,nosuid,size=64m
		volumes:
			- api-data:/app/data
		user: "1000:1000"
		security_opt:
			- no-new-privileges:true
volumes:
	api-data:
```

>**Nota: Es importante mencionar que montar volúmenes con permisos de escritura consiste en si mismo una practica de seguridad arriesgada, ya que estos permisos representan en si áreas disponibles de ataque, es por esta razón que vale la pena preguntarse si nuestras aplicaciones realmente necesitan esos permisos, y en caso de que si diseñar una estrategia de seguridad cuya base sea el principio del mínimo privilegio.**
### Notas Relacionadas
[[Montaje de Volumenes Docker]]
[[Docker Volumes]]
[[Recursos limitados en Contenedores Docker]]
[[Uso de linux Capabilities en contenedores Docker]]
