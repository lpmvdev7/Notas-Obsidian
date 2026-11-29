Tipo: Nota permanente
Fecha: 2026-11-17
Referencias:
* 
Temas: 
### ¿Que es una imagen rootless?
Una imagen de docker rootless es aquella imagen que no tiene definido al usuario root como responsable de los procesos dentro de un contenedor. Esta configuración se hace en el dockerfile mediante el uso de la directiva USER.
Cabe aclarar que una imagen puede ser rootless por dentro, pero el proceso encargado de convertir esa imagen en un contenedor es propiedad del usuario root, esto puede evitarse si el host esta configurado para ejecutar el daemon de docker en rootless mode.

#### Crear una imagen rootless
En este ejemplo tenemos una imagen cuyos procesos son administrador po el usuario python-user
```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN useradd -m python-user

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt 

COPY . .

RUN chown -R python-user:python-user .

USER python-user

EXPOSE 8000

CMD ["python","app.py"]
```

#### Ejercicio 1 
En este dockerfile se implementa una estrategia de multi-stage building y ademas se asigna al usuario appuser como dueño del contenedor.
```dockerfile
# Primera fase
FROM python:3.12-slim AS build

WORKDIR /app

COPY requirements.txt .

RUN pip install --prefix=/install --no-cache-dir -r  requirements.txt

# Seguna fase
FROM python:3.12-slim AS production

WORKDIR /app

COPY --from=build /install /usr/local

COPY . .

RUN useradd -m appuser

RUN chown -R appuser:appuser .

USER appuser

EXPOSE 8000

CMD ["python", "app.py"]
```


### Notas Relacionadas
[[Contenedores Docker Read-only]]
[[Recursos limitados en Contenedores Docker]]
[[Uso de linux Capabilities en contenedores Docker]]
[[Linux Capabilities]]
[[Docker Rootless Mode]]
[[Multistage building]]


