Tipo: Nota permanente
Fecha: 2026-12-03
Referencias:
* https://www.youtube.com/watch?v=v3rM3USu7JQ&list=PLYA8UVXahTPqlwv42BmvXI8WHU4TEgmig&index=6 
Temas: #Paradigmas-programacion 
### ¿Que es la programación imperativa?
La programación imperativa es el paradigma de programación en el cual los desarrolladores de software detallan el paso a paso de como se debe resolver un problema.

### Características de la programación imperativa
* Uso de variables para almacenar datos
* Uso de estructuras de control
* Se piensa de manera secuencial

### Ejemplo
Sumar los números del 1 al 5
```python
suma = 0
for i in range(1,6):
	suma = suma + i

print(suma)
```

### Ejercicios
#### Calculadora de promedio
Una universidad necesita un programa que permita calcular el promedio de un estudiante a partir de sus calificaciones.

Se tienen los siguientes requisitos:
* Solicitar al usuario cuantas calificaciones desea registrar
* Solicitar cada calificación individualmente
* Acumular todas las calificaciones.
* Calcular el promedio
* Mostrar el promedio obtenido
* Indicar si el estudiante aprobó o reprobó

Reglas de negocio:
* Las calificaciones deben estar entre 0 y 10
* Una calificación de 7 o superior representa una materia aprobada
* El promedio final debe ser igual o superior a 7 para aprobar.

```python
status = ""
calificaciones = []
n_calificaciones = int(input("¿Cuantas calificaciones deseas registrar?: "))

if n_calificaciones <= 0:
    print("Numero de registros no valido")
else:
    for n in range(n_calificaciones):
        calificacion = float(input("Coloca la calificacion: "))
        if calificacion >= 0 and calificacion <= 10:
            calificaciones.append(calificacion)
        else:
            while(calificacion < 0 or calificacion > 10 ):
                print("Calificacion invalida")
                calificacion = float(input("Coloca la calificacion: "))
            calificaciones.append(calificacion)

    suma_calificaciones = 0
    for calificacion in calificaciones:
        suma_calificaciones = suma_calificaciones + calificacion

    promedio = suma_calificaciones / n_calificaciones

    if promedio >= 7:
        status = "APROBADO"
    else:
        status = "REPROBADO"

    print(f"Promedio: {promedio}")
    print(f"Status: {status}")
```

#### Analizador de números
Una empresa necesita un programa para analizar una secuencia de números enteros introducidos por un usuario.
El programa debe solicitar números hasta que el usuario introduzca 0 

Se tienen los siguientes requisitos:
* Solicitar números enteros continuamente
* Finalizar la captura cuando el usuario introduzca el 0
* Contar la cantidad de números positivos
* Contar la cantidad de números negativos
* Calcular la suma de todos los números introducidos
* Identificar el numero mayor
* Identificar el numero menor.

```python
numeros = []

usuario = int(input("Coloca un numero entero: "))
numeros.append(usuario)

while usuario != 0:
    usuario = int(input("Coloca un numero entero: "))
    numeros.append(usuario)

# Calcular la suma de todos los numeros introducidos
suma = 0
for numero in numeros:
    suma = suma + numero

print(f"Suma total: {suma}")

# Contar la cantidad de numeros positivos
positivos = []
for numero in numeros:
    if numero >0:
        positivos.append(numero)

print(f"Numeros positivos {len(positivos)}")

# Contar la cantidad de numeros negativos
negativos = []
for numero in numeros:
    if numero < 0:
        negativos.append(numero)

print(f"Numeros negativos: {len(negativos)}")

# Identificar el numero mayor
current = numeros[0]
for numero in numeros:
    if numero > current:
        current = numero

print(f"Numero mayor: {current}")

# Identificar el numero menor
current = numeros[0]
for numero in numeros:
    if numero < current:
        current = numero

print(f"Numero menor: {current}")
```


### Notas Relacionadas
[[Programación imperativa]]
[[Programación declarativa]]
[[Programación Orientada a Objetos]]
[[Programación Funcional]]
[[Programación Lógica]]
[[Programación Multiparadigma]]


