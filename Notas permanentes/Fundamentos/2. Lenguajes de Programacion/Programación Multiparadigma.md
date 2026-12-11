Tipo: Nota permanente
Fecha: 2026-12-09
Referencias:
* 
Temas: 
### ¿Que es la programación multiparadigma?
La programación multiparadigma es una practica en software en la que usamos varios paradigmas de programación para resolver una problemática, en la practica esta forma de programar es la mas común en el desarrollo profesional, dado que como ingenieros en software muchas veces tenemos que tomar decisiones sobre la mejor forma de resolver un problema y en muchas ocasiones la mejor forma es usando varios paradigmas de programación.

### Ejercicio
Un profesor necesita un programa que permita administrar las calificaciones de sus estudiantes y obtener estadísticas del grupo.
El programa debe recibir una colección de estudiantes con sus respectivas calificaciones.
```python
estudiantes = [
    {"nombre": "Jose", "calificacion": 85},
    {"nombre": "Miguel", "calificacion": 65},
    {"nombre": "Ana", "calificacion": 95},
    {"nombre": "Pedro", "calificacion": 45},
    {"nombre": "Maria", "calificacion": 75}
]
```

**Requisitos del problema**
1. Programación Orientada a Objetos
	*  Crear una clase Estudiante
	* Cada estudiante debe tener nombre y calificación
	* Implementar un método para determinar si aprobó
	* Implementar un método para mostrar su información
2. Programación imperativa
	* Recorrer la colección de estudiantes
	* Identificar cuantos aprobaron y cuantos reprobaron
	* Calcular la calificación mas alta y mas baja
	* Mostrar los resultados
3. Programación declarativa
	* Obtener una colección de los estudiantes que aprobaron
	* Obtener una colección con los estudiantes que reprobaron
	* Obtener los estudiantes con calificación superior a 80
4. Programación Funcional
	* Calcular el promedio general
	* Crear una nueva colección que contenga únicamente los nombres de los estudiantes
	* Incrementar en 5 puntos las calificaciones de todos los estudiantes, sin modificar la colección original.

**Reglas**
* La calificación mínima es 0 y la máxima es 100
* Se aprueba con una calificación igual o superior a 70

```python
class Estudiante():
    def __init__(self, nombre, calificacion):
        self._nombre = nombre 
        self._calificacion = calificacion

    # Metodos de la clase Estudiante
    def verificar_status(self):
        if self._calificacion < 0:
            return None
        elif self._calificacion > 100:
            return None
        elif self._calificacion >= 70:
            return True
        else:
            return False

    def showInfo(self):
        estudiante = {
            "nombre": self._nombre,
            "calificacion": self._calificacion,
            "aprobado": self.verificar_status()
        }
        return estudiante

class Clase():
    def __init__(self):
        self.estudiantes = []

    # Metodos de la clase Clase
    def agregarAlumno(self, estudiante:Estudiante):
        self.estudiantes.append(estudiante)

    def showClass(self):
        clase = []
        for estudiante in self.estudiantes:
            diccionario_estudiante = {
                "nombre": estudiante._nombre,
                "calificacion": estudiante._calificacion
            }
            clase.append(diccionario_estudiante)

        return clase

    def totalEstudiantesAprobados(self):
        aprobados = 0
        for estudiante in self.estudiantes:
            if estudiante.verificar_status() == True:
                aprobados += 1
        return aprobados

    def totalEstudiantesReprobados(self):
        reprobados = 0
        for estudiante in self.estudiantes:
            if estudiante.verificar_status() == False:
                reprobados += 1
        return reprobados

    def calificacionMasAlta(self):
        calificacion = self.estudiantes[0]._calificacion

        for estudiante in self.estudiantes:
            if calificacion < estudiante._calificacion:
                calificacion = estudiante._calificacion
        return calificacion

    def calificacionMasBaja(self):
        calificacion = self.estudiantes[0]._calificacion

        for estudiante in self.estudiantes:
            if calificacion > estudiante._calificacion:
                calificacion = estudiante._calificacion
        return calificacion

    # Bloque de metodos con programacion declarativa y funcional
    def estudiantesAprobados(self):
        aprobados = filter(lambda x:x["calificacion"]>=70, self.showClass())
        return list(aprobados)

    def estudiantesReprobados(self):
        reprobados = filter(lambda x:x["calificacion"]<70, self.showClass())
        return list(reprobados)

    def estudiantesDestacados(self):
        destacados = filter(lambda x:x["calificacion"]>80, self.showClass())
        return list(destacados)

    def promedioGeneral(self):
        calificaciones = list(map(lambda x:x["calificacion"], self.showClass()))
        suma = sum(calificaciones)
        return suma / len(calificaciones)

    def listNames(self):
        nombres = list(map(lambda x:x["nombre"], self.showClass()))
        return nombres

    def incrementoCalificacion(self):
        calificaciones_incrementadas = map(
            lambda x: {"nombre": x["nombre"], "calificacion": x["calificacion"] + 5} ,
            self.showClass()   
        )
        return list(calificaciones_incrementadas)



def implementacion(estudiantes:list):
    
    salon = Clase()
    for estudiante in estudiantes:
        alumno = Estudiante(estudiante["nombre"], estudiante["calificacion"])
        # print(alumno.showInfo())
        salon.agregarAlumno(alumno)


    informe_calificaciones = {
        'Cantidad_estudiantes_aprobados': salon.totalEstudiantesAprobados(),
        'Total_estudiantes_reprobados': salon.totalEstudiantesReprobados(),
        'Calificacion_mas_alta': salon.calificacionMasAlta(),
        'Calificacion_mas_baja': salon.calificacionMasBaja(),
        'Estudiantes_aprobados': salon.estudiantesAprobados(),
        'Estudiantes_destacados': salon.estudiantesDestacados(),
        'Nombres_estudiantes': salon.listNames(),
        'Promedio_General': salon.promedioGeneral(),
        'Calificaciones_incrementadas': salon.incrementoCalificacion()
    }

    return informe_calificaciones


estudiantes = [
    {"nombre": "Jose", "calificacion": 85},
    {"nombre": "Miguel", "calificacion": 65},
    {"nombre": "Ana", "calificacion": 95},
    {"nombre": "Pedro", "calificacion": 45},
    {"nombre": "Maria", "calificacion": 75}
]

call = implementacion(estudiantes)
print(call)
```


#### Notas Relacionadas
[[Programación imperativa]]
[[Programación declarativa]]
[[Programación Orientada a Objetos]]
[[Programación Funcional]]
[[Programación Lógica]]
[[Programación Multiparadigma]]



