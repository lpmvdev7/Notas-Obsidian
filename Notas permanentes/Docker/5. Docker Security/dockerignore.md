Tipo: Nota permanente
Fecha: 2026-11-28
Referencias:
* https://www.youtube.com/watch?v=UHWCkDbN0yM
* https://docs.docker.com/build/concepts/context/#dockerignore-files
Temas: #Docker #dockerignore
### ¿Para que sirve el archivo .dockerignore?
El archivo .dockerignore le indica a docker aquellas carpeta o archivos que debe ignorar cuando este construyendo la imagen de nuestra aplicación. 

### Uso de .dockerignore
El archivo comparte sintaxis con los archivos tipo .gitignore.

#### Ejemplo 1
Por ejemplo, si tenemos una aplicación de node, es algo común no meter los node_modules en la imagen, ya que eso aumentaría el peso de esta.
```bash
# Archivo .dockerignore
node_modules
```

#### Ejemplo 2
En una aplicación de python, es común colocar la carpeta pycache en .dockerignore dado que al igual que el node_modules, añadiría peso innecesario a nuestra aplicación.
```bash
# Archivo .dockerignore
__pycache__
```

#### Ejemplo 3
Nuestra aplicación puede depender de variables de entorno o secretos para funcionar, estos datos sensibles no deben ir a la construcción de la image, es por eso que los archivos o carpetas que contengan estos valores deberían ir en el .dockerignore, docker ya proporciona mecanismos seguros para montar estos valores.
```bash
# Archivo .dockerignore
node_modules
env/*
.env
env
```

### Caso de uso con un .dockerignore
Trabajamos como Devops Engineer en una empresa que desarrolla SaaS para clínicas veterinarias. El equipo de desarrollo ha creado una API Rest utilizando Python, FastAPI y PostgreSQL.
Una de nuestras responsabilidades como Devops Engineer es preparar el contexto de construcción para generar nuestra imagen de docker segura y ligera

La estructura de nuestro proyecto es la siguiente:
```bash
veterinary-api/
├── app/
│   ├── main.py
│   ├── models.py
│   └── database.py
├── tests/
│   ├── test_main.py
│   └── test_database.py
├── venv/
│   └── ...
├── .venv/
│   └── ...
├── __pycache__/
│   └── ...
├── .git/
│   └── ...
├── .github/
│   └── workflows/
├── logs/
│   ├── app.log
│   └── error.log
├── uploads/
│   ├── dog.png
│   └── cat.jpg
├── secrets/
│   ├── database_password.txt
│   └── api_key.txt
├── .env
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── README.md
└── pytest.ini
```

Debemos crear un archivo .dockerignore que evite los siguientes archivos:
* Archivos que incluyan credenciales y secretos en la imagen
* Archivos pesados que aumenten el tamaño de la imagen
* Archivos de caches o temporales
* Archivos relacionados a desarrollo
* Archivos de pruebas
* Archivos de documentación

```BASH
# ARCHIVO DOCKERIGNORE

# Entornos virtuales
venv/
.venv/

# Python
__pycache__/

# Git
.git/
.github/
.gitignore

# Testing
tests/
pytest.ini

# Archivos
uploads/

# Secretos
secrets/
.env

# Documentacion
*.md
```
### Notas Relacionadas
[[Dockerfile]]
[[Buenas practicas de seguridad en Docker]]

