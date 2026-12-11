Tipo: Nota permanente
Fecha: 2026-12-05
Referencias:
* https://www.youtube.com/watch?v=gbHw2nK4XdE&list=PLYA8UVXahTPqlwv42BmvXI8WHU4TEgmig&index=2
Temas:  #Paradigmas-programacion 
### ¿Que es la programación lógica?
La programación lógica es el paradigma de programación en el cual le enseñamos al computador hechos y reglas, para que este logre deducir los resultados basado en los supuestos que establecimos.
La programación lógica se basa en tres elementos fundamentales:
* Hechos: información que consideramos verdadera
* Reglas: Relaciones lógicas que permiten deducir información nueva
* Consultas: Preguntas que realizamos al sistema para obtener respuestas.

```python
# Hechos
edades = {
	"Juan": 20,
	"Pedro": 15,
	"Maria":25
}

# Regla logica
def mayor_de_edad(persona):
	return edades[persona] >=18
	
# Consultas
print(mayor_de_edad("Juan"))
print(mayor_de_edad("Pedro"))
print(mayor_de_edad("Maria"))

```

```python
# Hechos 
numeros = {
	"A": 10,
	"B": -5,
	"C": 0
}

# Reglas logicas
def es_positivo(numero)
	return numeros[numero] > 0
	
def es_negativo(numero):
	return numeros[numero] < 0
	
def es_cero(numero):
	return numeros[numero] == 0
```

### Ejemplo
Creamos un sistema de recomendación de actividades:
**Primer definimos los hechos**
```python
# Hechos
personas = {
	"Juan": {
		"edad":22,
		"dinero": 500
		"llueve": False
	},
	"Pedro": {
        "edad": 16,
        "dinero": 100,
        "llueve": True
    },
    "Maria": {
        "edad": 25,
        "dinero": 50,
        "llueve": False
    }
} 

```

**Después definimos las reglas**
```python
# Reglas
def puede_ir_al_cine(persona):
    return personas[persona]["dinero"] >= 100

def puede_ir_a_nadar(persona):
    return (
        personas[persona]["edad"] >= 18
        and personas[persona]["llueve"] == False
    )

def puede_ir_a_comer(persona):
    return personas[persona]["dinero"] >= 50
    
def puede_ir_de_excursion(persona):
	return (
		personas[persona]["edad"] >= 18 and
		personas[persona]["dinero"] >= 200 and
		personas[persona]["llueve"] == False
	)

```

**Realizamos consultas**
```python
print("Juan puede ir al cine:", puede_ir_al_cine("Juan"))
print("Pedro puede ir a nadar:", puede_ir_a_nadar("Pedro"))
print("Maria puede ir a comer:", puede_ir_a_comer("Maria"))
```

### Ejercicios
Programa que determina la situación académica de diferentes estudiantes:
```python
# Hechos
estudiantes = {
    "Jose": {
        "Calificacion": 70,
        "Asistencia": 10
    },
    "Miguel": {
        "Calificacion": 50,
        "Asistencia": 20
    },
    "Gerardo": {
        "Calificacion": 90,
        "Asistencia": 20
    },
    "Ramiro": {
        "Calificacion": 20,
        "Asistencia": 90
    },
    "Diego": {
        "Calificacion": 80,
        "Asistencia": 90
    }
}

# Reglas
def esta_aprobado(persona):
	return (
		estudiantes[persona]["Calificacion"] >= 70 and 
		estudiantes[persona]["Asistencia"] >= 80
	)

def esta_reprobado(persona):
	return (
		estudiantes[persona]["Calificacion"] < 70
	)

def derecho_evaluacion(persona):
	return(
		estudiantes[persona]["Asistencia"] >= 80
	)
	
def en_riesgo_academico(persona):
	return(
		estudiantes[persona]["Calificacion"] < 70 or
		estudiantes[persona]["Asistencia"] < 80
	)

# Consultas
print("Jose Aprobo: ", esta_aprobado("Jose") )
print("Jose Reprobo: ", esta_reprobado("Jose") )
print("Jose tiene derecho a eval: ", derecho_evaluacion("Jose") )
```

### Notas Relacionadas
[[Programación imperativa]]
[[Programación declarativa]]
[[Programación Orientada a Objetos]]
[[Programación Funcional]]
[[Programación Lógica]]
[[Programación Multiparadigma]]

