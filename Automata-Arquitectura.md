# Arquitectura del Automata
Se detalla la arquitectura del Automata
<img width="1425" height="211" alt="image" src="https://github.com/user-attachments/assets/fe247586-fbf6-4f31-b107-96a2f2f96350" />

Todos los componentes siguientes son componentes de unity, para el caso de los Modulos (por simplicidad) estos tendran el hardware y el software en el mismo componente.
Los modulos son componentes de los GameObject Modulo que solo pueden vivir dentre de un automata, mientras que el componente software y hardware vienen incluido en el automata.
## Hardware
Es el que se encarga de realizar las cosas fisicas en el juego, por ejemplo el movimiento real, animaciones, etc...

### Bateria
El consumo de la bateria se realiza por medio de esta interface, el modulo le dice al hardware cuanta energia necesita y el hardware la entrega, el modulo no puede funcionar si el hardware no entrega la energia.
El hardware tambien es el encargado de entregar la carga de la bateria.

### Movimiento
Si bien el hardware es el que hace el movimiento fisico, el modulo es el que le da la velocidad de movimiento.
El movimiento se divide en dos partes, rotar y avanzar.
Por lo que se expone la interfaz para realizar estos dos movimientos, el modulo debe pasar cuanta energia necesita y la velocidad del movimiento.

## Modulo Hardware
Es el que se encarga de la comunicación con el hardware, siempre debe pasar como parametro el cunsumo de energia necesario para realizar una tarea.

Tambien es el que define cuanto tiempo va a durar la tarea.

Provee una interfaz que sabe manejar el Modulo Software. Lo que devuelve siempre será un "Future" o un "Promise" ya que todas las llamadas son asincronicas, y estas deben sincronizarlas el software.

### Ejemplo Taladro
El taladro podria tener un metodo "taladrar" que tenga como parametro una dirección y el modulo de deposito donde se debe depositar lo obtenido.
O tambien podria separarse en dos metodos, "taladrar" y depositar, este ultimo podria recibir un modulo deposito como parametro o un indice de la posicion que ocupa el modulo.

## Modulo Software
Es el que se puede comunicar directamente con el Modulo Hardware para realizar una accion, este sabe manejar los metodos del modulo hardware y de la misma manera devuelve un Future o Promise.

La interfaz del Modulo Software debe ser por medio de objetos metodos y params para que pueda usarse en la UI.

## Software
Es el que se encarga de interpretar el programa y ejecutar las tareas basicas y de ejecutar los metodos de los modulos.

Tambien pude tener funciones propias como por ejemplo consultar la bateria.

