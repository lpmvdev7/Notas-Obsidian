Tipo: Nota permanente
Fecha: 2026-11-17
Referencias:
* https://trivy.dev/
Temas:  #Docker #Imagenes-docker #Seguridad #seguridad-docker 

#### Verificar el origen de las imágenes
A continuación listaremos algunas buenas practicas a la hora de buscar imágenes en docker:
* **Preferentemente usar imágenes oficiales:** usar aquellas imágenes con la etiqueta de "Docker Official Image", "Verified Publisher", "Sponsored OSS"
* **Verificar los autores**: Desconfiar de cuentas anonimas, sin repositorio de código enlazado o con pocas descargas.
* **Buscar el código fuente**: Revisar que el dockerfile cuenta con un repositorio en donde ver el código fuente, si este no existe no puedes auditar lo que estas colocando en tu aplicación, lo cual implica un riesgo mayor.
* **Revisar constantemente codigo de la imagen**: Esta va de la mano con la ultima, revisar actualizaciones en el código fuente, issues abiertos y el numero de mantenedores, conocer lo mas que se puede la imagen que se esta usando.
![](https://www.docker.com/app/uploads/2022/03/docker-build-share-run-moby-friends.png)

#### Revisar vulnerabilidades en imágenes con trivy
trivy es una herramienta que analiza imágenes de contenedores, sistemas de archivos, repositorios de git, entre muchas otras cosas con el fin de encontrar vulnerabilidades.

```bash
# Escanear la imagen latest de debian
trivy image debian:latest

# Filtrar por nivel de severidad alto
trivy image --severity HIGH debian:latest
```

### Notas Relacionadas
[[Docker Hardened Images]]


