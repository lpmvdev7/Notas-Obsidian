Tipo: Nota permanente
Fecha: 2026-12-04
Referencias:
* https://www.youtube.com/watch?v=bfcEG-gf1kA&t=4s
* https://www.youtube.com/watch?v=j6FCewxjrBM
Temas: #Paradigmas-programacion 
### ¿Que es la programación declarativa?
La programación declarativa es el paradigma centrado en describir el resultado que se quiere obtener, en lugar de especificar el paso a paso de como debe obtenerse.
La programación declarativa se podría definir como el arte de decirle al computador el resultado esperado sin la necesidad de decirle el paso a paso para lograrlo.

#### Ejemplos

**Enfoque imperativo**
En este primer fragmento de código se resuelve si los números de una lista son pares usando el paradigma imperativo, es decir diciéndole al programa el paso a paso a seguir.
```python
# Se crea una lista de numeros del 1 al 10
numeros = [1,2,3,4,5,6,7,8,9,10]

# Se crea una lista vacia
pares = []

# Recorremos la lista del 1 al 10 filtrando los numeros pares.
for numero in numeros:
	if numero % 2 == 0:
		pares.append(numero)
		
# Imprimimos los numeros pares
print(pares)
```

**Enfoque declarativo**
En este segundo fragmento resolvemos la problemática usando un paradigma declarativo.
```python
numeros = [1,2,3,4,5,6,7,8,9,10]

resultado = list(filter(lambda numero: numero % 2 == 0, numeros))
print(resultado)
```

### Ejercicios
#### Obtener números mayores a 15 y crear una lista con ellos.
Dada una lista de números, obtén una nueva lista que contenga exclusivamente números mayores a 15.
```python
numeros = [12,5,8,21,30,17,42,9]

resultado = list(filter(lambda x:x>15,numeros))

print(resultado)
```

#### Transformación de datos
Dada una lista de precios, aplica un descuento del 15% a cada precio y genera una nueva lista.
```python
precios = [100,250,500,750,1000]

#Obtener el 15% de los numeros originales
percentage_prices = list(map(lambda x: x - ((x*15)/100),precios))

print(percentage_prices)
```

#### Ordenamiento
Dada una lista de nombres, obtén una lista ordenada alfabéticamente y otra ordenada de acuerdo con la longitud de cada nombre, del mas corto al mas largo.
```python
nombres = ["Carlos", "Ana", "Roberto", "Luis", "Fernanda"]

# Orden alfabetico
nombres_alfabetico = sorted(nombres)

# Orden por longitud (menor a mayor)
nombres_menor = sorted(nombres, key=len)

# Orden por longitud (mayor a menor)
nombres_mayor = sorted(nombres, key=len, reverse=True)

print(nombres_alfabetico)
print(nombres_menor)
print(nombres_mayor)
```

#### Validación de información
Dada una lista de usuarios:
* Obtén una lista con los nombres de los usuarios mayores de edad
* Comprueba si todos los usuarios son mayores de edad
* Comprueba si existe al menos un usuario menor de edad.

```python
# Ejercicio 4. Validacion de Informacion
usuarios = [
    {"nombre": "Carlos", "edad": 25},
    {"nombre": "Ana", "edad": 17},
    {"nombre": "Roberto", "edad": 32},
    {"nombre": "Luis", "edad": 16},
    {"nombre": "Fernanda", "edad": 28}
]

# Obtener los nombres de los mayores de edad
mayores_edad = list(map(lambda x:x["nombre"], filter(lambda x: x["edad"]>=18,usuarios)))
print(mayores_edad)

# Comprobar si todos los usuarios son mayores de edad
areAllUsersAdults = lambda arr1, arr2: len(arr1) == len(arr2)
print(f"Todos son mayores de edad?  {areAllUsersAdults(usuarios, mayores_edad)}")

# Comprueba a los usuarios menores de edad
menores_edad = list(map(lambda x:x["nombre"], filter(lambda x:x["edad"]<18, usuarios)))
print(f"Numero de menores de edad {len(menores_edad)}")
```

#### Procesamiento de ventas
Dado una lista que contiene registro de ventas. 
* Calcula el importe total de cada producto (precio * cantidad)
* Obtén únicamente los productos cuyo importe sea superior a $2000
* Calcula el importe total de todas las ventas
* Ordena los productos de mayor a menor importe.

```python
ventas = [
    {"producto": "Laptop", "precio": 15000, "cantidad": 2},
    {"producto": "Mouse", "precio": 300, "cantidad": 5},
    {"producto": "Teclado", "precio": 800, "cantidad": 3},
    {"producto": "Monitor", "precio": 5000, "cantidad": 1},
    {"producto": "Audifonos", "precio": 1200, "cantidad": 4}
]

# Calcular el importe total de cada producto
totales = list(map(lambda x:x["precio"]*x["cantidad"],ventas))
print(totales)


# Obtener los productos cuyo importe sea superior a $2,000
mas_vendidos = list(map(lambda x: x["producto"], filter(lambda x:(x["precio"]*x["cantidad"]) > 2000, ventas)))
print(mas_vendidos)


# Calcular el importe total de todas las ventas
suma_totales = sum(totales)
print(suma_totales)

# Ordenar los productos de mayor a menor importe
ventas_ordenadas = sorted(ventas, key=lambda x:x["precio"]*x["cantidad"], reverse=True)
print(ventas_ordenadas)
```

### Usos comunes de la programación declarativa en la industria
La programación declarativa se encuentra presente en muchas tecnologías usadas por desarrolladores para crear o mantener productos, entre las que puedo recordar se encuentran:
* sql
* dockerfiles
* React js


### Notas Relacionadas
[[Programación imperativa]]
[[Programación declarativa]]
[[Programación Orientada a Objetos]]
[[Programación Funcional]]
[[Programación Lógica]]
[[Programación Multiparadigma]]



