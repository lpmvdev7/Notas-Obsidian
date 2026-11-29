Tipo: Nota permanente
Fecha: 2026-11-26
Referencias:
* https://docs.docker.com/engine/containers/resource_constraints/
Temas: #Docker #Almacenamiento-docker 
### Como limitar recursos a nuestros contenedores docker?
El comando docker run cuenta con flags que nos permite manipular el poder de procesamiento y la capacidad de RAM máxima que puede usar un contenedor en tiempo de ejecución, esta característica de docker nos permite evitar problemáticas de seguridad como ataques de denegación de servicio al saturar la memora de un servidor.

#### Aplicacion de limites mediante el comando docker run
```bash
# Limitar el uso de memoria RAM hasta 512mb
docker run -d --name mi-app --memory=512m nginx:alpine

# Limitar el uso de la cpu a medio nucleo
docker run -d --name app --cpus=0.5 nginx:alpine

# Limitar el numero de procesos que levanta el contenedor
docker run --name app --pids-lmit=100 nginx:Alpine

# Limitar el almacenamiento del filesystem escribible del contenedor
docker run -d --name app --storage-opt size=2G nginx:alpine

docker run -d --name app --tmpfs /tmp:size=100m nginx:alpine
```


#### Aplicación de limites mediante docker compose
Como ya sabemos en muchas ocasiones las instrucciones de un comando docker run se pueden trasladar a un archivo yml de docker compose, a continuación mostrare los comandos docker run y sus equivalentes en compose.yml.

##### Ejemplo 1 
```bash
docker run -d --name mi-app --memory=512m nginx:alpine
```

```yml
services:
  mi-app:
    image: nginx:alpine
    deploy:
      resources:
        limits:
          memory: 512M
```

##### Ejemplo 2 
```bash
docker run --name="frontend" --cpus=0.50 --memory=50m --pids-limit=1 nginx:alpine
```

```yml
services:
  frontend:
    image: example/webapp
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 50M
          pids: 1
        reservations:
          cpus: "0.25"
          memory: 20M
```

##### Ejemplo 3
```bash
docker run -d --name app --cpus=0.5 nginx:alpine
```

```yml
services:
  app:
    image: nginx:alpine
    deploy:
      resources:
        limits:
          cpus: 0.5
```

##### Ejemplo 4
```bash
docker run --name app --pids-lmit=100 nginx:alpine
```

```yml
services:
 app:
  image: nginx:alpine
  deploy:
   resources:
    limits:
	 pids: 100
```

##### Ejemplo 5 
```bash
docker run -d --name app --tmpfs /tmp:size=100m nginx:alpine
```

```yml
services:
  app:
    image: nginx:alpine
    tmpfs:
      - /tmp:size=100m
```

#### Revisar e inspeccionar los limites de nuestros contenedores
Para revisar los limites que hemos impuesto a nuestros contenedores tenemos los siguientes comandos:
```bash
docker stats

docker inspect mi-app

docker inspect mi-app --format '{{ .HostConfig.Memory }}'
```

### Notas Relacionadas
[[docker run vs docker compose]]
[[Docker Container]]
[[Buenas practicas de seguridad en Docker]]
