Tipo: Nota permanente
Fecha: 2026-11-25
Referencias:
* 
Temas: #Docker #Imagenes-docker #Seguridad 
### ¿Porque reconstruir periódicamente las imágenes docker?
Reconstruir nuestras imagenes de docker con regularidad es una excelente practica de seguridad, ya que nos permite actualizar nuestros sistemas a versiones que contienen parches de seguridad.

#### Caso de uso real
Tenemos un Saas que se vende a dueños de veterinarias, el Saas consiste en un frontend hecho con React y un backend hecho con FastAPI, la situación es que hace unos días se encontró una vulnerabilidad HIGH en paquetes de python por lo que nuestro producto se encuentra en riesgo.
Por suerte esta vulnerabilidad ya ha sido parchada por los mantenedores de las imágenes oficiales base que usamos para construir nuestro producto, el problema es que nosotros no lo sabemos aun.
El caso de uso presentado arriba representa la problemática que viene con no reconstruir las imágenes regularmente y ejemplifica el porque es importante hacerlo. Es importante reconstruir las imágenes dado que no siempre nos vamos a enterar a tiempo cuando encuentren una vulnerabilidad, es por esta razón que reconstruir las imágenes en cortos periodos de tiempo se vuelve en una practica excelente para evitar vulnerabilidades en nuestros sistemas.

#### ¿Con que herramientas disponemos?
La principal herramienta es el siguiente comando de docker:
```bash
# Comando para construir una imagen
docker build .
```

Ademas podemos usar herramientas como trivy para verificar las vulnerabilidades conocidas en una imagen de docker.
```bash
trivy image mi-image:1.0
```

### Notas Relacionadas
[[Uso de trivy en docker]]
[[Firmas digitales en docker]]
[[Imagenes base confiables]]
