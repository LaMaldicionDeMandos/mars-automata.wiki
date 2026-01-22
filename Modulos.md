# Modulos

## Transmision
Se utiliza para que un Automata tenga mobilidad. 
### Funciones
*  **`async move(Direction dir)`**
### Requiere:
* **Motor**
* **Rueda**

## Container
Se utiliza para contener materiales, tiene una capacidad limitada
### Funciones
* **`put(Type type, amount)`**
* **`push(Type, amount)`**
* **`pushAll(Type)`**
### Requiere:
* **Estructura de Aluminio**
* **Revestimiento**

## Drill (Taladro)
Se utiliza para minar cualquier mineral, hielo o sales. Tiene una capacidad de contener de 1, ese valor se puede obtener y almacenar 
### Funciones
* **`async mine(Direction direction)`**
* **`async deposit(Module<Deposit> module)`**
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
* **`test(Direction direction)`** Devuelve que porcentaje hay de cada materia prima.
### Requiere:
* **Camara**
* **Sensores**
* **Antena**