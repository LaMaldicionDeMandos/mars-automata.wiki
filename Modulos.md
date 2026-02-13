# Modulos

## Transmision
Se utiliza para que un Automata tenga mobilidad. 
### Funciones
*  **`async move(Direction dir)`**
### Requiere:
* **Motor**
* **Rueda**

## Container
Se utiliza para contener materiales, tiene una capacidad limitada de 50
### Funciones
* **`capacity()`**
* **`remaining()`**
* **`async? put(Type type, amount)`**
* **`async? push(Type, amount)`**
* **`async? pushAll(Type)`**
### Requiere:
* **Estructura de Aluminio**
* **Revestimiento**

## Drill (Taladro)
Se utiliza para minar cualquier mineral, hielo o sales. Tiene una capacidad de contener de 1, ese valor se puede obtener y almacenar 
### Funciones
* **`async mine(Direction direction)`**
* **`async deposit(Module<Container> container)`**
### Requiere:
* **Estructura Metalica**
* **Cabezal Perforante**
* **Lubricante**

## Memory
Aumenta la capacidad de almacenamiento, tambien permite persistir datos aunque se reinicie y permite intercambiarse con otros automatas
### Funciones
* **`save(int position, int size, var data, <optional> string name)`**
* **`load(int position, int size)`**
* **`load(int name, int size)`**
### Requiere:
* **Electronica**
* **Revestimiento**

## Scout (Explorador)
Posee herramientas para reconocer el terreno y descubrir yasimientos, es pasivo. A medida que se mueve va descubriendo el terreno en un radio de 1 tile.
Tambien permite detectar yasimientos en determinada direccion
### Funciones
* **`async test(Direction direction)`** Devuelve que porcentaje hay de cada materia prima.
### Requiere:
* **Camara**
* **Sensores**
* **Antena**

## Builder (Construccion)
Permite usar todas las maquina asi como ensamblar cosas en el taller, tambien permite transportar e intercambiar Almacenamientos y dejar items en lugares o almacenamientos. Ademas tiene una base de datos de todo lo que se puede construir en las diferentes maquinas.

La base de datos puede actualizarse via wifi si el Automata posee tambien un modulo de comunicacion, sino debe ir a la base a actualizarse.
### Funciones
* **`updateWifi()`**
* **`update()`**
* **`async configureMachine(Machine machine, Blueprint blueprint)`**
* **`async build(Machine<Workshop> machine, Blueprint blueprint)`**
* **`async getItem(Direction direction)`**
* **`async getItem(Module<Container> container)`**
* **`async deposit(Direction direction)`**
* **`async deposit(Module<Container> container)`**
* **`getBluprints()`**
* **`getBluprints(Machine machine)`**

### Requiere:
* **Estructura de Aluminio**
* **Brazo Robotico**

## Solar Panels
Es pasivo, si es de dia carga la bateria.
Podria llenarse de polvo y requeriria limpieza.

### Funciones
* **`efficiency()`** Otorga un porcentaje de eficiencia, si es de dia y esta limpio retorna 100%, si es de noche retorna 0% y si esta sucio retorna 0% < eficiencia < 100%

### Requiere:
* **Estructura de Aluminio**
* **Celdas Solares**
* **Vidrio**
* **Electronica**

## GPS
Permite a un Automata poder ir a un lugar especifico, usa pathfinding para encontrar el camino adecuado, se puede configurar que hacer en caso de colicion. El modulo se comunica con el modulo de transmision, si no tiene, se producira un error.
### Funciones
* **`configureCollitions(Direction direction)`** Si hay una colicion se mueve en la direccion indicada, si no recibe nada se queda en el lugar, al terminar la acciion recalcula el camino.
* **`async goTo(Position position)`**

### Requiere:
* **Antena**
* **Revestimiento**
* **Electronica**

## Messages System (Modulo de comunicacion)
Permite comunicarse con el sistema de mensajeria de la base. Esto permite poder tener un sistema de mensajes entre Automatas.
### Funciones
* **`putMessage(string topic, string message, Array params)`** 
* **`peek(string topic)`** 
* **`peekAll(string topic)`** 
* **`consume(string topic)`** 
* **`consume(string topic, int index)`** 

### Requiere:
* **Antena**
* **Revestimiento**
* **Electronica**

## Helicoptero
Sirve para volar, consume un poco mas de energia pero se mueve un pooc mas rapido y puede volar por encima de las montañas.
Solo se puede usar con un chasis pequeño ya que no soporta mucha carga.
### Funciones
* **`async up()`** Empieza a volar, ya ahi comienza a consumir energia aunque no se este moviendo 
* **`async move(Direction dir)`**
* **`async down()`** 

### Requiere:
* **Motor**
* **Helice**
* **Electronica**

## Modulo de Bateria Extendida
Agrega una bateria al Automata para tener mayor autonomia.
### Funciones

### Requiere:
No se todavia.