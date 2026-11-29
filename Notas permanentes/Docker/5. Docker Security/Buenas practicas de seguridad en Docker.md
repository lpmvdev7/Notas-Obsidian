Tipo: Nota permanente
Fecha: 2026-11-11
Referencias:
* 
Temas: #Docker #Seguridad  

### Lista de buenas practicas de seguridad en docker
Cuando trabajamos con docker en local por lo general no nos preocupamos de las implicaciones de seguridad relacionadas a nuestro ambiente de desarrollo, esto cambia drasticamente en entornos productivos, ya que cualquier vulnerabilidad por mas pequeña que sea se puede convertir en un problema mayusculo si no se sabe de donde viene.
Es por esto que existen varias buenas practicas que se recomiendan seguir cuando se trabaja con contenedores docker en ambientes productivos.

A continuación presento una lista de aquellas buenas practicas de seguridad en contenedores docker.

1. **Hardening del host:** El hardening del host es una práctica de seguridad que consiste en proteger el sistema operativo que ejecuta el daemon de Docker. Esto incluye aplicar parches de seguridad, habilitar actualizaciones automáticas, controlar permisos y reducir los servicios expuestos, entre otras medidas.

2. **Rootless mode**: Consiste en ejecutar el daemon de Docker (y los contenedores) con un usuario normal, sin privilegios de administrador. El usuario root es el más poderoso en sistemas tipo Unix: tiene acceso prácticamente ilimitado a todos los recursos del servidor. Si el daemon corre como root y un atacante logra escapar de un contenedor, obtiene control total del host. En modo rootless, ese mismo escape solo le daría los permisos de un usuario sin privilegios. Por eso es una buena práctica en servidores de producción, y como ingenieros de software es nuestra responsabilidad desarrollar sistemas seguros para los usuarios.

3. **Comunicación segura con el daemon**: Esta práctica está muy ligada a la anterior. El daemon de Docker expone un socket Unix (por defecto `/var/run/docker.sock`) que utilizan clientes como la CLI de Docker. Quien tenga acceso a este socket controla de facto el daemon y, dado que Docker puede montar archivos del host dentro de contenedores, equivale a tener acceso root al sistema.

4. **Asegurar la confiabilidad de las imágenes**: Es fundamental verificar la procedencia de las imágenes que usamos. Como las imágenes se construyen por capas, la base de cada imagen que creamos pertenece a un tercero, y heredamos todo lo que contiene. Por eso conviene usar registros y publicadores confiables (como las Docker Official Images), fijar versiones específicas o digests en lugar de `latest`, y escanear las imágenes en busca de vulnerabilidades.

5. **Imágenes ligeras y actualizadas**: Mantener las imágenes pequeñas y al día reduce la superficie de ataque: menos paquetes significan menos vulnerabilidades potenciales. Una forma efectiva de lograrlo es el multi-stage build, que permite compilar en una etapa y copiar solo el resultado a la imagen final. Así, las herramientas de desarrollo no llegan a producción y la imagen únicamente contiene el código ya compilado y lo necesario para ejecutarlo. También ayudan las imágenes base mínimas (`slim`, `alpine`, `distroless`), y reconstruir las imágenes con regularidad para incorporar parches de seguridad.

6. **El principio del mínimo privilegio**: El principio del minimo privilegio nos dice que un usuario o un sistema debe tener los privilegios minimos que sean suficientes para ejecutar sus funciones.

7. **Gestión de secretos**: Los valores sensibles, como contraseñas de bases de datos o API keys, no deben escribirse en el código, en el Dockerfile ni quedar incrustados en las imágenes, ya que permanecen en las capas y pueden extraerse

8. **Redes seguras**: Muchas veces la mejor forma de proteger un servicio es hacerlo inaccesible desde el exterior. Con redes personalizadas e internas de Docker podemos aislar contenedores entre sí y exponer únicamente los servicios necesarios.

9. **Monitoreo**: Una parte clave de mantener seguras nuestras aplicaciones es monitorearlas: revisar logs, métricas y eventos del sistema para identificar comportamientos anormales. Esto permite detectar incidentes a tiempo y tomar medidas preventivas o correctivas antes de que escalen.

A lo largo de varias notas estaré profundizando mas en como aplicar estas buenas practicas de seguridad en nuestros contenedores.

### Notas Relacionadas
[[Linux Hardening]]
[[Docker Rootless Mode]]
[[Imagenes base confiables]]
[[Docker Hardened Images]]
[[Firmas digitales en docker]]
[[Multistage building]]
[[Imagenes docker rootless]]
[[Gestion de secretos en Docker]]



