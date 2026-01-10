# Modulos

## Transmision
Se utiliza para que un Automata tenga mobilidad. 
### Funciones
*  **`moveBy(Direction dir)`**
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
* **`mine()`**
* **`deposit(Module<Deposit> module)`**
### Requiere:
* **Estructura Metalica**
* **Cabezal Perforante** **TODO**
* **Lubricante** **TODO**