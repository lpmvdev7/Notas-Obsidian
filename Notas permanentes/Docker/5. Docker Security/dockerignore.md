Tipo: Nota permanente
Fecha: 2026-11-28
Referencias:
* https://www.youtube.com/watch?v=UHWCkDbN0yM
* https://docs.docker.com/build/concepts/context/#dockerignore-files
Temas: 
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
Nuestra aplicacion puede depender de variables de entorno o secretos para funcionar, estos datos sensibles no deben ir a la construccion de la image, es por eso que los archivos o carpetas que contengan estos valores deberian ir en el .dockerignore, docker ya proporciona mecanismos seguros para montar estos valores.
```bash
# Archivo .dockerignore
node_modules
env/*
.env
env
```

### Caso de uso con un dockerignore


### Notas Relacionadas



