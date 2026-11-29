Tipo: Nota permanente
Fecha: 2026-11-24
Referencias:
* https://trivy.dev/
Temas:  #Imagenes-docker #Docker #seguridad-docker 
### ¿Como nos puede ayudar trivy en docker?
trivy es una herramienta que nos ayuda a hacer scaneos de seguridad, en docker su uso es muy importante para verificar que las imágenes que usamos para construir nuestras aplicaciones son seguras, ademas es una herramienta excelente para hacer SBOMs (Software Bill of Materials) de nuestros sistemas.

#### Revisando imágenes con trivy
Supongamos que estamos construyendo una API con FastAPI, estamos construyendo el dockerfile y como base de la imagen estaremos usando la imagen 3.13-slim de python, una buena practica que podemos seguir es scanear esa imagen base en pro de verificar las vulnerabilidades conocidas que esta tiene.
```bash
# Revisar una imagen de docker con trivy
trivy image python:3.13-slim

# Filtrar por nivel de severidad BAJA
trivy image --severity LOW python:3.13-slim

# Filtrar por nivel de severidad MEDIA
trivy image --severity MEDIUM python:3.13-slim

# Filtrar por nivel de severidad ALTA
trivy image --severity HIGH python:3.13-slim

# Filtrar por nivel de severidad CRITICO
trivy image --severity CRITICAL python:3.13-slim

# Ignorar aquellas amenazas que no han sido parcheadas
trivy image --ignore-unfixed python:3.13-slim
```

Como podemos ver en los ejemplos, trivy nos ayuda a auditar nuestras imágenes de docker dándonos a conocer las vulnerabilidades que se pueden explotar en las imágenes que usamos, estas vulnerabilidades se conocen como CVEs.

#### Creando reportes con trivy
Como pudimos ver en el ejemplo anterior, trivy nos brinda de mucha información relevante con respecto a CVEs que afectan nuestras imágenes, esta información se nos es mostrada mediante una tabla, es por esta razon que trivy nos da varias opciones de formato para crear reportes únicamente con la información que mas nos interesa.
```bash
# Tabla normal de trivy
trivy image python:3.13-slim

trivy image --format table python:3.13-slim

# Representar los datos en formato JSON y mandar el resultado a un archivo
trivy image --format json --output analisis.json python:3.13-slim
 
# Representar los datos en formato sarif (este formato se puede ver en la UI de github)
trivy image --format sarif --output reporte.sarif python:3.13-slim
```

```bash
# Creamos una plantilla (Go templates)
cat report.tpl
{{ range . }}
  Target: {{ .Target }}

  {{ range .Vulnerabilities }}
    ID: {{ .VulnerabilityID }}
    Package: {{ .PkgName }}
    Severity: {{ .Severity }}
    Installed: {{ .InstalledVersion }}
    Fixed: {{ .FixedVersion }}
  {{ end }}
{{ end }}

# Hacer un reporte con el formato especificado. 
trivy image --format template --template "@reporte.tpl" --output reporte.txt python:3.13-slim
```
#### Creación de SBOMs con trivy
Un SBOM es un inventario que contiene información de todas las dependencias de un producto de software, crear este inventario es muy importante ya que nos ayuda a tareas de auditoria en nuestros sistemas y ademas nos ayuda a llevar un registro de que paquetes se utilizaron en determinadas versiones de nuestro sistema, esto es de gran ayuda si en algún momento sale una nueva vulnerabilidad que tengamos que arreglar.
```bash
# Creacion de un SBOM (Software Bill of Materials)
trivy image --format cyclonedx --output results.cdx.json python:3.13-slim

# Creacion de BOV (Bill of Vulnerabilities)
trivy image --scanners vuln --format cyclonedx --output bov.json python:3.13-slim
```

### Notas Relacionadas
[[Imagenes base confiables]]
[[trivy]]


