Tipo: Nota permanente
Fecha: 2026-11-17
Referencias:
* https://docs.docker.com/build/building/multi-stage/
Temas: #Docker #Dockerfile #Seguridad 
### ¿Que es el Multistage building?
El multistage building es la practica de creacion de imagenes en docker que consiste en dividir en fases la construcción de una imagen, en las primeras fases se compila la aplicación y se utilizan todas las dependencias de desarrollo, en las ultimas fases se toman los ejecutables de la aplicación y se eliminan las dependencias de desarrollo.
La finalidad del multistage building es crear imágenes mas ligeras y mas seguras.

![](https://miro.medium.com/max/926/1*zEhVBwQmSYOfWONtBf7CMQ.png)

#### Construyendo una imagen con multi-stage building
Tenemos la siguiente imagen de docker, esta funciona perfectamente pero añade dependencias innecesarias, esto es un problema ya que hace la imagen mas pesada, esto ralentizara las operaciones de descarga de la imagen, como podríamos optimizarla ? 
```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y gcc curl

COPY requirements.txt . 

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 3000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "3000"]
```

Dividimos la imagen en dos etapas, en la primera etapa construimos el entorno de desarrollo, instalamos dependencias. En la segunda etapa tomamos lo que ya se ha construido en la etapa anterior y en con esa base copiamos el código base de nuestra aplicación para que este puede ser ejecutado. Dividiendo el build en multiples etapas, logramos que nuestra imagen sea mas ligera y mas segura, ya que nos aseguramos que las dependencias de desarrollo se queden en una etapa anterior y no lleguen a la imagen de produccion.
```dockerfile
# Primer etapa
FROM python:3.11-alpine AS build

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt --prefix=/install

# Seguna etapa 
FROM python:3.11-alpine AS production

WORKDIR /app

COPY --from=build /install /usr/local

COPY . .

EXPOSE 3000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "3000"]
```

#### Ejemplo 2
Tenemos un segundo ejemplo en el que convertimos un dockerfile para una aplicacion de React, en un dockerfile con multi-stage building.
```dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

EXPOSE 5173

CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0"]
```

Lo que hicimos fue crear un dockerfile con dos etapas, en la primer etapa instalamos las dependencias del proyecto y construimos los archivos estáticos de html, css y javascript, en la segunda etapa usamos nginx para servir esos archivos estáticos en un servidor web.
```dockerfile
# Primer etapa
FROM node:22 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install 

COPY . .

RUN npm run build

# Segunda etapa
FROM nginx:alpine AS prod

COPY --from=build /app/dist /usr/share/nginx/html/

CMD ["nginx", "-g", "daemon", "off"] 

nginx -g "daemon off;"
```

#### Ejemplo 3
He creado la siguiente aplicacion usando go, es muy sencilla, únicamente consiste en un hola mundo.
```go
package main

import "fmt"

func main(){
	fmt.Println("hello, world")
}
```

Usando multi-stage building el dockerfile quedaría de la siguiente manera:
1. En la primera fase establecemos el directorio de trabajo y compilamos nuestro archivo de go a un ejecutable que se guardara en /bin
2. En la segunda fase utilizamos la imagen base de todo docker, scratch, con el objetivo de copiar el binario de nuestra aplicación.
```dockerfile
# Primera fase
FROM golang:1.26 AS build

WORKDIR /src

COPY main.go .

RUN go build -o /bin/hello ./main.go

# Seguna fase
FROM scratch
COPY --from=build /bin/hello /bin/hello
CMD ["/bin/hello"]
```


### Notas Relacionadas
[[Sobre los lenguajes de programacion]]
[[Reconstruccion periodica de imagenes]]
[[Imagenes base confiables]]
[[Uso de trivy en docker]]

