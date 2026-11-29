Tipo: Nota permanente
Fecha: 2026-11-24
Referencias:
* https://docs.docker.com/dhi/how-to/use/
Temas: #Imagenes-docker #Seguridad #seguridad-docker #Docker 
### ¿Que son las Docker Hardened Images?
Las Docker Hardened Images son imagenes creadas por docker cuyo enfoque es ser lo mas seguras posibles, para ello el equipo de docker se encarga de que estas imagenes tengan las dependencias minimas posibles para que una aplicacion pueda ejecutarse.
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ3da2Lghzzr0hZOqM6H_obzHPyPGWJD94lY5I5RfuB8A&s=10)


### ¿Como utilizar una hardened image?
Para utilizar una hardened image tenemos que estar logueados en el registro oficial de docker para las hardened images, este es el comando.
```bash
# Iniciar sesion en el registro oficial de las hardened images
docker login dhi.io

# Descargar una imagen hardened de python
docker pull dhi.io/python:2.13

# Verificacion con trivy de la seguridad de la imagen 
trivy image dhi.io/python:2.13
```

#### Consideraciones sobre la adopcion de DHI
Las docker hardened images estan construidas intencionalmente construidas con la mínima cantidad de paquetes, con el objetivo de mejorar la seguridad. Esto quiere decir que aquellas imágenes que son utilizadas en producción no contienen dependencias de desarrollo como shells o administradores de paquetes.



### Notas Relacionadas
[[Imagenes base confiables]]
[[Docker Image]]


