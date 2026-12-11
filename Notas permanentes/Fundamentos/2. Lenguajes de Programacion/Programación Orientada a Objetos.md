Tipo: Nota permanente
Fecha: 2026-12-07
Referencias:
* https://www.youtube.com/watch?v=CbfKZ15snfg&list=PLYA8UVXahTPqlwv42BmvXI8WHU4TEgmig&index=4
* https://www.youtube.com/watch?v=tTPeP5dVuA4
Temas: #Paradigmas-programacion 
### ¿Que es la Programación Orientadas a Objetos?
La programación orientada a objetos es un paradigma de programación cuya idea central es modelar en código los objetos y sus comportamientos en el mundo real.
Usando el paradigma orientado a objetos el software se programa identificando las entidades relevantes para un sistema, sus características y comportamientos, siendo estos modelados mediante código como clases, atributos y métodos.

### Glosario POO
* ***Clase en POO**: En POO una clase funciona como un molde que abstrae todas las características de una entidad perteneciente al mundo real con el objetivo de crear instancias en un sistema informático.
* ***Objeto en POO**: En POO un objeto es una instancia de una clase, cuando hablamos de instancia en POO nos referimos a que un objeto pertenece a una clase especifica, por ejemplo un perrito pertenece a una clase Animal. 
* ***Atributo en POO?**: En POO un atributo es una característica perteneciente a un clase, por ejemplo si tenemos una clase perro una característica seria el color de su pelo.
* ***Método en POO?**: En POO un método es un comportamiento perteneciente a un objeto, continuando con el ejemplo de la clase perro un método que podríamos considerar seria el ladrar.
### Los principios de POO
* **Encapsulacion**: Consiste en agrupar los datos y comportamientos dentro de una clase, controlando como se accede y modifica su estado.
* **Abstraccion**: Consiste en exponer las operaciones relevantes de un objeto sin obligar a quien lo implementa a conocer todos los detalles internos relacionados a la lógica de como funciona.
* **Herencia**: Mecanismo por el cual una clase permite pasar las características de una clase a otra.
* **Polimorfismo**: Capacidad de usar las características de una clase en otra, pero de forma diferente.

### Ejemplo de POO
Aquí tenemos un ejemplo básico de programación orientada a objetos, ejemplificado con un automóvil.
```python
class Automovil:
	# Metodo constructor de la clase Automovil
    def __init__(self, marca, modelo, velocidad):
        self.marca = marca
        self.modelo = modelo
        self.velocidad = velocidad

    # Metodos de la clase Automovil
    def acelerar(self, cantidad):
        self.velocidad += cantidad

    def frenar(self, cantidad):
        self.velocidad -= cantidad

    def mostrar_informacion(self):
        print(f"Marca: {self.marca}")
        print(f"Modelo: {self.modelo}")
        print(f"Velocidad: {self.velocidad} km/h")


auto1 = Automovil("Toyota", "Corolla", 0)
auto1.acelerar(50)
auto1.acelerar(30)
auto1.frenar(20)

auto1.mostrar_informacion()
```

**Ejemplo de encapsulamiento**
En este ejemplo privatizamos la propiedad saldo para que esta no pueda ser modificada fuera de la clase, la única forma de modificarla es mediante el método depositar.
```python
# En python para privatizar ya sea una propiedad o metodo usamos __
class CuentaBancaria:
	def __init__(self, saldo):
		self._saldo = saldo
		
	def depositar(self, cantidad):
		if cantidad > 0:
			self._saldo += cantidad
			
	def consultar_saldo(self):
		return self._saldo
		
mi_cuenta = CuentaBancaria(5000)
mi_cuenta.depositar(1000)
mi_cuenta.saldo = 400 # Esto no funciona

print(mi_cuenta.consultar_saldo()) #6000
```

**Ejemplo de Abstraccion**
En este ejemplo se define una superclase abstracta, MetodoPAgo, que declara el método abstracto pagar(). Al ser una clase abstracta, no puede ser instanciada directamente; su función es establecer un contrato que todas sus subclases deben cumplir. Las subclases TarjetaCredito y PayPal heredan de ella e implementan pagar() a su manera, encapsulando la lógica interna de cada método de pago. De este modo, el resto de la aplicación puede trabajar con cualquier MetodoPago llamando a pagar(), sin conocer los detalles de cada implementacion.
```python
from abc import ABC, abstractmethod

class MetodoPago(ABC):
	# Clase Abstracta: define que se puede hacer, NO COMO
	@abstractmethod
	def pagar(self, monto):
		pass
		
class TarjetaCredito(MetodoPago):
	def __init__(self, numero):
		self.numero = numero
	
	def pagar(self, monto):
		# Detalles ocultos: validacion, conexion con el banco, etc
		print(f"Pagando ${monto} con tarjeta terminada en {self.numero[-4:]}")
		
class PayPal(MetodoPago):
	def __init__(self, correo):
		self.correo = correo
		
	def pagar(self, monto):
		print(f"Pagando ${monto} con la cuenta {self.correo}")
		
# USO
def procesar_compra(metodo: MetodoPago, total)
	metodo.pagar(total)

procesar_compra(TarjetaCredito("1234567812345678"), 500)
procesar_compra(PayPal("ana@correo.com"), 300)
```

**Ejemplo de Herencia**
En este ejemplo creamos una superclase Empleado la cual hereda tanto su constructor como sus métodos internos a las clases hijas Developer y Gerente. 
```python
# Superclase Empleado
class Empleado:
	def __init__(self, nombre, salario):
		self.nombre = nombre
		self.salario = salario
	
	def mostrar_informacion(self):
		print(self.nombre, self.salario)
	
# Clase Desarrollador
class Developer(Empleado):
	def programar(self):
		print(f"{self.nombre} esta programando")

# Clase Gerente
class Gerente(Empleado):
	def organizar_equipo(self):
		print(f"{self.nombre} esta organizando al equipo")
		
# Uso
dev = Developer("Luis", 25000)
gerente = Gerente("Carlos", 40000)

dev.mostrar_informacion()
dev.programar()

gerente.mostrar_informacion()
gerente.organizar_equipo()
```

**Ejemplo de Polimorfismo**
En este ejemplo tenemos tres clases diferentes: Tarjeta, PayPal y Transferencia cada una de ellas tiene un mismo método pagar, el polimorfismo se presenta aquí dado que dependiendo de la clase el método se comporta de forma diferente.
```python
class Tarjeta:
	def pagar(self, cantidad):
		print(f"Pagando ${cantidad} con tarjeta")
	

class PayPal:
	def pagar(self, cantidad):
		print(f"Pagando ${cantidad} con PayPal")
		
class Transferencia:
	def pagar(self, cantidad):
		print(f"Pagando ${cantidad} mediante transferencia")
		
# Uso
metodos_pago = [
	Tarjeta(),
	PayPal(),
	Transferencia()
]

for metodo in metodos_pago:
	metodo.pagar(500)

```

### Ejercicio de POO
Programa que modula el inventario de una tienda usando POO.
```python
class Producto:
    def __init__(self, nombre, precio, stock):
        self.nombre = nombre
        self.precio = precio
        self._stock = stock

    def mostrar_informacion(self):
        return f"Nombre: {self.nombre}, Precio: {self.precio}, Stock: {self._stock}"

    def vender(self, cantidad):
        if cantidad < 0:
            return f"Operacion no valida"
        elif cantidad <= self._stock:
            self._stock -= cantidad
            return f"Vendido, stock restante: {self._stock}"
        else:
            return "No hay suficiente stock"


    def reabastecer(self, cantidad):
        if cantidad < 0:
            return "Operacion no valida"
        else:
            self._stock += cantidad
            return f"{self._stock}"

    def calcular_valor_inventario(self):
        return self._stock * self.precio



class Inventario: 
    def __init__(self):
        self.productos = []

    def agregar_producto(self,producto:Producto):
        self.productos.append(producto)
        return self.productos

    def mostrar_productos(self):
        for producto in self.productos:
            print(producto.nombre)
    
    def calcular_valor_total(self):
        valor_total = 0
        for producto in self.productos:
            valor_total +=producto.calcular_valor_inventario()
        return valor_total


inventario = Inventario()

laptop = Producto("Laptop", 15000, 10)
mouse = Producto("Mouse", 500, 20)
teclado = Producto("Teclado", 800, 15)

inventario.agregar_producto(laptop)
inventario.agregar_producto(mouse)
inventario.agregar_producto(teclado)

inventario.mostrar_productos()

print(inventario.calcular_valor_total())
```

### Notas Relacionadas
[[Programación imperativa]]
[[Programación declarativa]]
[[Programación Orientada a Objetos]]
[[Programación Funcional]]
[[Programación Lógica]]
[[Programación Multiparadigma]]




