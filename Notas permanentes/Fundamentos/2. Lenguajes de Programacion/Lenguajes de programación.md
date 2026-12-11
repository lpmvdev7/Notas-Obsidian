Tipo: Nota permanente
Fecha: 2026-12-01
Referencias:
* 
Temas: 
### ¿Que es un lenguaje de programación?
Un lenguaje de programación es una serie de reglas sintácticas que permiten a los programadores desarrollar lógica que termina convirtiéndose en software.

![](https://www.aprendum.com/blog/wp-content/uploads/2017/11/lenguajesdeprogramacion_principal.jpg)

#### ¿Para que sirven los diferentes tipos de lenguajes de programación?
Cualquier lenguaje de programación sirve para crear cualquier tipo de software, pero es importante distinguir que algunos son mejores que otros para crear ciertos tipos de sistemas dadas sus características técnicas o paradigmas de programación.
Del lado de las características técnicas podemos dividir los lenguajes de programación teniendo en cuenta el como se ejecutan los programas creados con estos:
* Compilados
* Interpretados

#### Lenguajes compilados
Lenguajes que se traducen directamente a instrucciones del cpu mediante un proceso conocido como compilación el cual toma nuestro código y lo transforma a lenguaje maquina.  Los lenguajes compilados ofrecen la ventaja de que nuestras aplicaciones se ejecuten nativamente en la arquitectura de procesador en la que fueron compilados, esto permite la creación de aplicaciones nativas y un control en la distribución del software, pero esto a su vez constituye en una desventaja ya que las aplicaciones compiladas en una arquitectura determinada no se encuentran disponibles universalmente en otros equipos con arquitecturas diferentes.

Algunos ejemplos de lenguajes compilados son:
* C
* C++
* Go
* Rust

```c
# Hola mundo en C
#include <stdio.h>
int main() {
    printf("Hola, mundo\n");
    return 0;
}
```

```c++
# Codigo C++
#include <iostream>
int main() {
	std::cout << "Hola, mundo" << std::end;
	return 0 
}
```

```go
// Codigo en GO
package main
import "fmt"

func main(){
	fmt.Println("Hola, mundo")
}
```

```rust
// Codigo en RUST
fn main(){
	println!("Hola, mundo")
}
```

#### Lenguajes interpretados
Los lenguajes interpretados son aquellos cuyo código de programación se lee, traduce y ejecuta linea por linea en tiempo real mediante un programa llamada interprete, es decir que si tenemos un error en nuestro programa, este nos lo hará saber cuando al ejecutar el programa lleguemos a el error.

Algunos ejemplos de lenguajes interpretados son:
* Javascript
* Python
* Bash

```javascript
// Codigo Javascript
console.log("Hola mundo")
```

```python
# Codigo python
print("Hola mundo")
```

```bash
# Codigo bash
echo "Hola mundo"
```

### Notas Relacionadas
[[Paradigmas de programación]]
[[Bash Scripting]]

	