Tipo: Nota permanente
Fecha: 2026-11-26
Referencias:
* 
Temas: #Secretos #seguridad-docker 
### ¿Que es un secreto?
Un secreto es toda aquella información sensible que no pueda ser accesible para todos, en el desarrollo de software esta información puede ser API KEYs, CONTRASEÑAS DE BASES DE DATOS entre muchas otras cosas. El filtrar esta información en nuestros proyectos de software consistiría en un riesgo de seguridad altísimo para la empresa o proyectos en los que estemos trabajando ya que el acceso a esta información es básicamente tener la llave de acceso a servicios críticos en una infraestructura tecnológica.

#### Malas practicas en dockerfile y docker-compose

##### Malas practicas en el dockerfile
Las malas practicas en el dockerfile con respecto a los secretos van directamente relacionadas a dos directivas muy usadas: **ENV** y **ARG**.
* Malas practicas con ENV: las malas practicas con ENV se refieren a colocar directamente en el dockerfile el valor de un secreto, esto es una muy mala practica dado que el dockerfile en muchas ocasiones se sube a github y por ende queda registrado en el historial de versiones del proyecto, otra es porque con herramientas de la cli de docker como **docker inspect** podemos extraer las credenciales directamente en texto plano.
* Malas practicas con ARG: Si bien pareciera que ARG soluciona el problema de ENV dado que no colocamos el codigo directamente en el dockerfile, este si representa un problema dado que pasamos como argumento el secreto, lo cual hace que la ejecuccion del comando quede registrada en los logs del servidor, por lo que tambien es una muy mala practica.
```dockerfile
# Ejemplo de malas practicas en el dockerfile con ENV 
ENV API_KEY=ff34t34erfefwefw
COPY .env /app/.env
ARG DB_PASSWORD=23232323
```

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Esto es una mala practica
ARG API_KEY

RUN pip install --no-cache-dir requests

COPY . .

RUN echo "API KEY CONFIGURADA: $API_KEY"

CMD ["python", "app.py"]
```

```bash
# Esto es una muy mala practica 
docker build --build-arg API_KEY=23erfdfdfdgfdgegeg -t myapp:1.0 .
```

##### Malas practicas en docker-compose
Las malas practicas en el docker compose son muy parecidas dado que es un archivo de texto plano.
```yml
services:
  backend:
    image: python:3.12-slim
    container_name: backend
    environment:
      DATABASE_URL: postgresql://admin:SuperSecret123@db:5432/production
      API_KEY: sk-123456789abcdef
    command: python app.py

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: SuperSecret123
      POSTGRES_DB: production
```


#### Buenas practicas en dockerfile y docker-compose

##### Buenas practicas de secretos en dockerfile
Las buenas practicas respecto a la gestión de secretos en dockerfiles son muy fáciles de seguir, la regla es no colocar información sensible en el archivo en lugar de eso podemos hacer lo siguiente:
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN --mount=type=secret,id=npm_token NPM_TOKEN=$(cat /run/secrets/npm_token) npm ci
```

```bash
docker build --secret id=npm_token,src=./npm_token.txt -t miapp .
```

**¿Que hace esa instrucción RUN en el dockerfile**
```dockerfile
RUN --mount=type=secret,id=npm_token NPM_TOKEN=$(cat /run/secrets/npm_token) npm ci
```
* **RUN**: indicamos la ejecuccion de un comando mientras se crea la imagen
* **--mount=type=secret,id=npm_token**: Se monta un secreto llamada npm_token en la carpeta /run/secrets/npm_token
* **NPM_TOKEN=$(cat /run/secrets/npm_token)**: Se usa una subshell para leer el archivo con el objetivo de asignarle el valor de esa lectura a la variable de entorno NPM_TOKEN.
* **npm ci**: se instalan dependencias

##### Buenas practicas de secretos en docker-compose
Las buenas practicas en docker compose son las mismas relacionadas al dockerfile, no colocar secretos directamente en el texto del archivo ni pasarlos como argumentos en stdin.
```yml
services:
  app:
    image: miapp
    secrets:
      - db_password
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

Es esencial revisar revisar la documentación oficial de las imágenes en pro de verificar las variables de entorno admitidas para que en base a eso seamos capaces de crear archivos con nuestros valores.

**¿Como se ve un archivo que contiene secretos**
Un archivo que contiene secretos tiene que tener únicamente el valor de ese secreto. La mejor practica es tener un archivo por cada secreto.
```bash
#incorrecto
API_KEY=fergreegegvfv
```

```bash
#correcto
fergreegegvfv
```


### Notas Relacionadas
[[dockerignore]]


