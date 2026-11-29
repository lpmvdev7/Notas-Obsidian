Tipo: Nota permanente
Fecha: 2026-08-14
Referencias:
* 
Temas: 
### ¿Que es tmux?
Tmux es una aplicacion de terminal que nos permite administrar multiples sesiones de terminal en una sola ventana, esto mediante el uso de comandos  y atajos de teclado.
El mejor caso de uso con el que puedo describir a tmux es cuando estas trabajando en varias cosas al mismo tiempo en una terminal, esto te orilla a abrir multiples ventanas de terminal, con tmux eso ya no es un problema ya que puedes manejar todo desde una sola ventana con mutiples ventanas hijas.
![](https://tmux.app/img/real/home-three-panes.png?v=20261028)

#### ¿Que es una sesión en tmux?
Una sesión en tmux es un entorno de trabajo dentro del cual puedes ejecutar múltiples terminales dentro de la misma ventana, esto permite al usuario realizar tareas de manera mas rapida y eficiente sin dejar su entorno de trabajo.
Dentro de las sesiones creamos paneles los cuales son instancias de una sesión en tmux.

### Comandos de tmux
A continuación pasaremos a listar los comandos tmux mas utilizados.
```bash
# Crear una sesion nueva de tmux
tmux

# Crear una sesion con nombre
tmux new -s <nombre>

# Listar las secciones
tmux ls 

# Entrar a una seccion
tmux attach -t <nombre>

# Desconectarse de una sesion
tmux detach 

# Eliminar una session 
tmux kill-session -t <nombre>

# Crear un panel horizontal
tmux split-window -h

# Crear un panel vertical
tmux split-window -v

# Listar los paneles
tmux list-panes

# Listar los comandos disponibles en tmux
tmux list-commands
```

### Atajos de teclados en tmux
Algunos de los atajos de teclado mas usados en tmux son aquellos relacionados a paneles en sesiones tmux.
```text
CTRL + B "" -> Crear un panel vertical 
CTRL + B % -> Crear un panel horizontal
CTRL + B (UP, DOWN, LEFT, RIGHT) -> Moverse entre paneles
CTRL + B ? -> Ver informacion de atajos de teclado
```

### Notas Relacionadas



