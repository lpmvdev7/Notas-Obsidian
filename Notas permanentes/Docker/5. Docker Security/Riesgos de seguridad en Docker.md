Tipo: Nota permanente
Fecha: 2026-11-12
Referencias:
* 
Temas: #Docker #Seguridad 
### 1. Codigo Malicioso en imagenes
Como ya sabemos los contenedores son instancias de imágenes, las imágenes que creamos para nuestras aplicaciones parten de un imagen base, una imagen que pertenece a un tercero, si estas imágenes no han sido verificadas de que pertenezcan a una fuente confiable, estas pueden contener código malicioso o backdoors. Un ejemplo de esto es el cryptojacking, aqui alguien introduce un minero de criptomonedas dentro de nuestro servidor si incluimos su imagen, robando la capacidad del servidor y disparando las cuotas de electricidad por las nubes.

### 2. Modo privilegiado sin restricciones
Dependiendo de los desarrollos que estemos haciendo con docker puede que algunas aplicaciones necesiten acceder a las capacidades del sistema operativo host, esto se hace mediante una flag llamada --privileged.
Cabe recalcar que el uso de esta flag es una muy mala practica de seguridad ya que permite al contenedor usar recursos del sistema operativo host de manera ilimitada.
Lo bueno es que existe una alternativa a esta mala practica, las Linux capabilities, estas nos permiten agregar capacidades a nuestros contenedores respetando el principio del mínimo privilegio.

### 3. Configuración de red débil o mal hecha.
Exponer puertos innecesarios o usar configuraciones de red por defecto puede hacer que los contenedores sean vulnerables a ataques que exploten las vulnerabilidades en protocolos de red. Adicionalmente la comunicación sin restricciones entre contenedores permite a los atacantes moverse entre los contenedores pertenecientes a esa red, ampliando así el daño del ataque de uno a varios contenedores dentro de una misma red.

### 4. Runtimes de contenedores sin parches
Los runtimes de contenedores son el software que permite la ejecución de los contenedores, en el caso de docker, es el docker engine. Estos runtime pueden tener vulnerabilidades que afectan incluso a aquellos contenedores con buenas practicas de seguridad, por ejemplo [CVE-2024-21626](https://nvd.nist.gov/vuln/detail/cve-2024-21626)
### 5. Recursos de almacenamiento inseguros
Malas configuraciones o pobres practicas cuando se maneja recursos de almacenamiento para contenedores pueden desencadenar riesgos de seguridad. Por ejemplo montar un directorios de datos sensibles del host en el contenedor como /var/run/docker.sock puede exponer el daemon de docker al contenedores haciendo posible comprometer el sistema entero.


### Notas Relacionadas
[[Buenas practicas de seguridad en Docker]]

