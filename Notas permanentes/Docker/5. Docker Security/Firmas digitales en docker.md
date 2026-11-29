Tipo: Nota permanente
Fecha: 2026-11-24
Referencias:
* 
Temas: #Firmas-digitales #Imagenes-docker #Docker #seguridad-docker #Seguridad 
### ¿Que es cosign?
cosign es una herramienta que nos permite firmar nuestros archivos, esto con el objetivo de verificar la autenticidad de una pieza de software.
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRMh6IYLDD0ivnNCPsKekqT4jWedbJ8_v7yyhSr0X__oA&s=10)

#### Instalando cosign
cosign esta hacho en go, para su instalacion necesitamos tener go instalado. Lo instalamos con el siguiente comando.
```bash
# Instalamos cosign
go install github.com/sigstore/cosign/v3/cmd/cosign@latest

# Ruta del ejecutable de cosign
which cosign
/home/pablo/go/bin/cosign
```

### Ejemplo de cosign
```bash
# Listamos las imagenes
docker image ls
lpmv024085/apppy:1.0

# Generamos un par de llaves
cosign generate-key-pair

# Firmamos nuestro contenedor con nuestra llave privada
cosign sign --key cosign.key lpmv024085/apppy:1.0

# Verificamos nuestra firma, usando la llave publica
cosign verify --key cosign.pub lpmv024085/apppy:digest
```

>Nota: el comando **cosign generate-key-pair** es interactivo por defecto, ya que nos pedirá una contraseña por stdin.

### ¿Que es un digest en docker?
Un digest en docker es una hash que nos ayuda a identificar una imagen en especifico, a diferencia de los tags, los digest son inmutables y apuntan únicamente a una imagen, por lo que si reconstruimos una imagen varias veces esta tendria un digest diferente
```bash
# Averiguar el digest de una imagen
docker image inspect lpmv024085/apppy:1.0 | grep ""
```


### Notas Relacionadas
[[Buenas practicas de seguridad en Docker]]


