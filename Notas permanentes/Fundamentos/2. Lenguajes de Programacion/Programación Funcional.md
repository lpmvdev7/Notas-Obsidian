Tipo: Nota permanente
Fecha: 2026-12-05
Referencias:
* https://www.youtube.com/watch?v=ibNt-ymwpos&list=PLYA8UVXahTPqlwv42BmvXI8WHU4TEgmig&index=3
Temas: #Paradigmas-programacion 
### ¿Que es la programación funcional?
La programación funcional es un paradigma que consiste en la construcción de soluciones de software mediante la composición y ejecución de funciones, procurando evitar los cambios de estado y la modificación de datos.
En  lugar de resolver los problemas paso a paso, nos centramos en las transformaciones que se deben realizar sobre los datos.
#### Principios de la programación funcional
1. **Funciones puras**: Una función siempre produce el mismo resultado si recibe los mismos argumentos.
2. **Inmutabilidad**: Evitar modificar los datos originales
3. **Funciones de primera clase**: Las funciones pueden almacenarse en variables, pasarse como argumentos y retornarse desde otras funciones.
4. **Funciones de orden superior:** Funciones que reciben otras funciones como argumentos o las devuelven.
5. **Composición de funciones**: Combinar varias funciones para producir resultados mas complejos.
6. **Evitar efectos secundarios:** Reducir modificaciones externas, como alteración de variables globales o escribir sobre archivos.

#### Ejemplo practico
Tenemos una lista de estudiantes y queremos obtener los nombres de aquellos estudiantes que aprobaron, siguiendo un enfoque imperativo la solución del problema seria la siguiente:
```python
# Solucion con enfoque imperativo
estudiantes = [
	{"nombre": "Jose", "calificacion": 70},
    {"nombre": "Miguel", "calificacion": 50},
    {"nombre": "Gerardo", "calificacion": 90},
    {"nombre": "Ramiro", "calificacion": 40}	
]

aprobados = []

for estudiante in estudiantes:
	if estudiante["calificacion"] >=60:
		aprobados.append(estudiante["nombre"])

print(aprobados)
```

```python
# Solucion con enfoque funcional
estudiantes = [
	{"nombre": "Jose", "calificacion": 70},
    {"nombre": "Miguel", "calificacion": 50},
    {"nombre": "Gerardo", "calificacion": 90},
    {"nombre": "Ramiro", "calificacion": 40}	
]

aprobados = list(
	map(
		lambda estudiante: estudiante["nombre"],
		filter(
			lambda estudiante: estudiante["calificacion"] >=60
			,estudiantes
		)
	)
)
print(aprobados)
```

### Ejercicios
#### Procesamiento de pedidos
Una tienda en linea necesita implementar un modulo que proceso los pedidos de sus clientes.
Actualmente, el sistema recibe una colección de pedidos y necesita determinar cuales pueden procesarse, calcular sus importes finales y generar un reporte de ventas.

Cada pedido contiene:
* Identificador del pedido
* Nombre del cliente
* Lista de productos
* Estado del pedido

Los productos contienen:
* Nombre
* Precio unitario
* Cantidad

**Requerimientos funcionales**
1. **Filtrar pedidos**: Seleccionar exclusivamente los pedidos cuyo estado sea pendiente
2. **Calcular subtotal**: Calcular el subtotal de cada pedido multiplicando el precio de cada producto por su cantidad y sumando los resultados.
3. **Aplicar descuento**: Aplicar un descuento del 10% cuando el subtotal del pedido sea superior a $5000
4. **Generar información del pedido**: Cada pedido procesado debe producir un nuevo diccionario con esta estructura.
```python
{
	"id": 1,
	"cliente": "Jose",
	"subtotal": 16000,
	"descuento": 1600,
	"total": 14400
}
```
5. **Generar reporte general**: Obtener los siguientes datos: 
	* Cantidad total de pedidos procesados
	* Ingresos totales después de descuentos
	* Cantidad de pedidos que recibieron descuento.

```python
pedidos = [
    {
        "id": 1,
        "cliente": "Jose",
        "estado": "pendiente",
        "productos": [
            {"nombre": "Laptop", "precio": 15000, "cantidad": 1},
            {"nombre": "Mouse", "precio": 500, "cantidad": 2}
        ]
    },
    {
        "id": 2,
        "cliente": "Miguel",
        "estado": "cancelado",
        "productos": [
            {"nombre": "Teclado", "precio": 1200, "cantidad": 1}
        ]
    },
    {
        "id": 3,
        "cliente": "Gerardo",
        "estado": "pendiente",
        "productos": [
            {"nombre": "Monitor", "precio": 4500, "cantidad": 2},
            {"nombre": "Audifonos", "precio": 800, "cantidad": 1}
        ]
    },
    {
        "id": 4,
        "cliente": "Ramiro",
        "estado": "pendiente",
        "productos": [
            {"nombre": "Mouse", "precio": 500, "cantidad": 1},
            {"nombre": "Teclado", "precio": 1200, "cantidad": 2}
        ]
    }
]
```


**Solución**
Esta seria mi solución para el problema planteado.
```python
# Procesamiento de pedidos
pedidos = [
    {
        "id": 1,
        "cliente": "Jose",
        "estado": "pendiente",
        "productos": [
            {"nombre": "Laptop", "precio": 15000, "cantidad": 1},
            {"nombre": "Mouse", "precio": 500, "cantidad": 2}
        ]
    },
    {
        "id": 2,
        "cliente": "Miguel",
        "estado": "cancelado",
        "productos": [
            {"nombre": "Teclado", "precio": 1200, "cantidad": 1}
        ]
    },
    {
        "id": 3,
        "cliente": "Gerardo",
        "estado": "pendiente",
        "productos": [
            {"nombre": "Monitor", "precio": 4500, "cantidad": 2},
            {"nombre": "Audifonos", "precio": 800, "cantidad": 1}
        ]
    },
    {
        "id": 4,
        "cliente": "Ramiro",
        "estado": "pendiente",
        "productos": [
            {"nombre": "Mouse", "precio": 500, "cantidad": 1},
            {"nombre": "Teclado", "precio": 1200, "cantidad": 2}
        ]
    },
    {
        "id": 5,
        "cliente": "Pablo",
        "estado": "pendiente",
        "productos": [
            {"nombre": "Mouse", "precio": 500, "cantidad": 1}
        ]
    }
]

# RF1 Filtrar pedidos cuyo estado sea pendiente
def get_pedidos_pendientes(pedidos):
    return list(filter(lambda x:x["estado"]=="pendiente",pedidos))

def get_pendientes_id(p_pendientes):
    return list(map(lambda x:x["id"],p_pendientes))

def get_products_array(pedidos, number_id):
    pedidos_pendientes = get_pedidos_pendientes(pedidos)
    pedido = list(filter(lambda x:x["id"] == number_id,pedidos_pendientes))
    return pedido[0]["productos"]

def get_cliente_name(pedidos,number_id):
    return list(map(lambda x:x["cliente"],filter(lambda x:x["id"] == number_id,pedidos)))[0]


# RF2 Calcular el subtotal de cada pedido pendiente multplicando el precio de cada producto
# por su cantidad y sumando los resultados
def subtotal_producto(precio, cantidad):
    return precio * cantidad 

def subtotal_productos(productos):
    subtotal = 0
    for producto in productos:
        subtotal += subtotal_producto(producto["precio"], producto["cantidad"])
    return subtotal

# RF3 Aplicar descuento del 10% cuando el subtotal del pedido sea superior a $5000
def descuento(subtotal, porcentaje):
    if subtotal > 5000:
        return subtotal * (porcentaje / 100)
    else:
        return 0



def total(subtotal, descuento):
    return subtotal - descuento



def aplicar_descuento(subtotal):
    cantidad_descuento = descuento(subtotal, 10)
    cantidad_total = total(subtotal, cantidad_descuento)
    return cantidad_total



# RF4 Generar informacion del pedido en formato JSON.
'''
{
    "id": 1,
    "cliente": "Jose",
    "subtotal": 16000,
    "descuento": 1600,
    "total": 14400
}
'''

# Funcion compuesta
def informePedido(pedidos):
    informes = []

    # Funciones
    pendientes = get_pedidos_pendientes(pedidos)
    pendientes_id = get_pendientes_id(pendientes)

    for numero in pendientes_id:

        numero_id = numero
        cliente_nombre = get_cliente_name(pendientes,numero)
        productos = get_products_array(pedidos, numero)

        subtotal_cantidad = subtotal_productos(productos)
        descuento_cantidad = descuento(subtotal_productos(productos),10)
        total_descuento = aplicar_descuento(subtotal_productos(productos))

        # Armar objeto
        info_pedido = {
            "id": numero_id,
            "cliente": cliente_nombre,
            "subtotal": subtotal_cantidad,
            "descuento": descuento_cantidad,
            "total": total_descuento
        }

        informes.append(info_pedido)

    return informes


# RF5 Generar reporte general: Obtener los siguientes datos:
# - Cantidad total de pedidos procesados
# - Ingresos totales depues de descuentos
# - Cantidad de pedidos que recibieron descuento

def reporteGeneral(informe):
    pedidos_procesados = len(informe)
    ingresos_totales = sum(list(map(lambda x:x["total"],informe)))
    pedidos_con_descuento = len(list(filter(lambda x:x["subtotal"] > 5000, informe)))

    reporte = {
        "pedidos_procesados": pedidos_procesados,
        "ingresos_totales": ingresos_totales,
        "pedidos_con_descuento": pedidos_con_descuento
    }

    return reporte


informes = informePedido(pedidos)
reporte = reporteGeneral(informes)


print(f"{informes}\n")
print(f"{reporte}\n")
```
### Notas Relacionadas
[[Programación imperativa]]
[[Programación declarativa]]
[[Programación Orientada a Objetos]]
[[Programación Funcional]]
[[Programación Lógica]]
[[Programación Multiparadigma]]


