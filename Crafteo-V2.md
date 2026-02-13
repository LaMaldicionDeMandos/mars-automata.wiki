# Crafteo
**Nota:** Los elementos que se encuentran en esta documentación no son los definitivos, pueden ir cambiando.

## Concepto de Capas de producción 
Teniendo se definen niveles de capas

### Niveles
Resursos Basicos → Materiales Basicos → Compuestos → Componentes → Items finales

Por ejemplo un material basico puede ser Hierro que se obtiene a partir de mineral de hierro que es un Recurso Basico, un electrolito puede ser un compuesto que se genera a partir de agua (Material basico) y Sales (material basico), podria haber Compuestos que se fabrican a partir de un Materiales basicos y Recursos basicos.

### Subtipos de componentes
Los componentes tienen subtipos, es solamente una forma de organizar los componentes dentro del juego.
* **Energeticos:** Relacionados con generación, almacenamiento o conducción de energía.
* **Estructurales:** Dan forma física y soporte.
* **Electronicos:** Todo lo que tenga lógica o procesamiento.
* **Electromecanicos:** Realizan una funcion mecanica.
* **Sensorial:** Revela informacion oculta.
* **Quimicos:** .

## Maquinas
Son las maquinas que se encargaran de craftear.
* **Refinadora:** Recibe regolito y separa los minerales.
* **Horno Termico:** Sirve para producir elementos que necesitan calor, por ejemplo derretir el hielo para craftear agua.
* **Recolector de CO<sub>2</sub>:** Recolector pasivo de CO<sub>2</sub>.
* **Impresora 3D:** Sirve para craftear cosas que se pueden hacer en una impresora 3D que puede recibir cualquier materia prima, por ejemplo plastico, aluminio incluso hierro y concreto.
* **Fabrica de componentes:** Sirve para producir componentes varios usando materiales para mezclarlos y craftear componentes.
* **Ensambladora:** Sive para ensambliar items finales o componentes que se craftean simplemente agrupando otros componentes, por ejemplo un Panel solar o un Automata.

## Recursos Basicos
Estos recursos se obtienen de los diferentes terrenos del mapa
* **Regolito:** Es simplemente la roca marciana, es muy abundante, se obtiene del terreno tipo roca.
* **Regolito Salino:** Se obtiene del tipo de terreno regolito salino, se encuentra al minar hielo cuando queda poco hielo en el terreno.
* **Mineral de Hierro:** Se obtiene al refinar regolito si en este hay mineral de hierro. 
* **Mineral de Aluminio:** Se obtiene al refinar regolito si en este hay mineral de aluminio. 
* **Mineral de Cobre:** Se obtiene al refinar regolito si en este hay mineral de cobre. 
* **Tierras Raras:** Se obtiene al refinar regolito si en este hay tierras raras.

## Materiales Basicos
Estos materiales se obtienen al procesar los minerales o sales, son los compuestos basicos para craftear el resto
|Recurso Crudo|Producto|Ratio|Ticks|Energia necesaria|Maquina que lo produce|
|:------------|:-------|-----|----:|----------------:|:---------------------|
|Hielo|Agua|1 → 1|4|6|Horno Termico|
|Hielo|Sales|1 → 0.1|4|6|Horno Termico|
|Regolito|Ceramica|1 → 0.1|5|5|Horno Termico|
|Mineral de Hierro|Hierro|1 → 0.7|5|5|Refinadora|
|Mineral de Aluminio|Aluminio|1 → 0.6|6|6|Refinadora|
|Mineral de Cobre|Cobre|1 → 0.65|5|5|Refinadora|
|Regolito Salino|Sales|1 → 0.8|4|4|Refinadora|
|Tierras Raras|Silicio|1 → 0.4|8|10|Refinadora|

## Compuestos
Son Materiales que se obtienen a partir de los materiales basicos, pueden producirse con 1, 2 o mas ateriales basicos o compuestos
|Producto|Recurso|Cantidad|Ticks|Energia necesaria|Maquina que lo produce|
|:-------|:------|-------:|----:|----------------:|:---------------------|
|Silicio Refinado|Silicio|2|6|8|Horno Termico|
|Placa Conductora|Cobre|2|5|6|Fabrica de Componentes|
||Ceramica|1|
|Electrolito|Agua|1|4|5|Horno Termico|
||Sales|1|
|Iman|Hierro|2|5|6|Horno Termico|

## Componentes
Son los componentes que forman parte de un item final, por si solos no suelen ser utiles, aunque pueden serlo, por ejemplo el cableado tambien puede ser un item final

|Producto|Subtipo|Recurso|Cantidad|Ticks|Energia necesaria|Maquina que lo produce|
|:-------|:------|:------|-------:|----:|----------------:|:---------------------|
|Celda Solar|Energetico|Silicio Refinado|2|8|12|Fabrica de Componentes|
|||Placa Conductora|1|
|Estructura de Aluminio|Estructural|Aluminio|3|6|6|Impresora 3D|
|||Ceramica|2|
|Cableado|Energetico|Cobre|2|3|3|Fabrica de Componentes|
|||Plastico?|??|
|Celda Electroquimica|Energetico|Electrolito|1|6|8|Fabrica de Componentes|
|||Placa Conductora|1|
|||Aluminio|1|
|Microchip|Electronico|Silicio Refinado|2|8|10|Fabrica de componentes|
|||Placa Conductora|1|
|Electronica|Electronico|Placa Conductora|1|5|6|Fabrica de Componentes|
|||Cobre|1|
|CPU|Electronico|Microchip|1|6|6|Ensambladora|
|||Electronica|1
|||Cobre|1|
|Motor Electrico|Electromecanico|Bobina|1|6|7|Ensambladora|
|||Estructura de Aluminio|1|
|Bobina|Electromecanico|Cableado|2|6|2|Fabrica de Componentes|
|||Iman|1|
|Rueda|Electromecanico|Aluminio|2|5|5|Impresora 3D|
|||Ceramica|1|
|Sistema de Transmision|Electromecanico|Rueda|4|6|6|Ensambladora|
|||Estructura de Aluminio|1|
|Compartimiento de almacenamiento|Estructural|Estructura de Aluminio|2|5|4|Ensambladora|
|||Ceramica|1|
|Cabezal de Perforación|Electromecanico|Hierro|3|4|4|Impresora 3D|
|||Ceramica|1|
|Actuador Rotacional|Electromecanico|Motor Electrico|1|5|3|Ensambladora|
|||Estructura de Aluminio|1|
|Banco de Memoria|Electronico|Microchip|1|7|8|Fabrica de Componentes|
|||Electronica|1|
|||Placa Conductora|1|
|Sensor de Terreno|Sensorial|Microchip|1|6|7|Fabrica de Componentes|
|||Electronica|1|
|||Cableado|1|
|Brazo Robotico|Electromecanico|Actuador Rotacional|1|7|6|Ensambladora|
|||Estructura de Aluminio|1|
|||Cableado|1|
|Antena|Sensorial|Microchip|1|6|7|Fabrica de Componentes|
|||Cableado|1|
|||Estructura de Aluminio|
|Rotor|Electromecanico|Estructura de Aluminio|1|5|4|Fabrica de Componentes|
|||Motor Electrico|1|

## Items
Estos son los items finales, son objetos utilizables que cumplen alguna función aunque tambien pueden ser componentes para objetos más complejos.

|Producto|Recurso|Cantidad|Ticks|Energia necesaria|Maquina que lo produce|
|:-------|:------|-------:|----:|----------------:|:---------------------|
|Panel Solar|Celda Solar|1|4|2|Ensambladora|
||Estructura de Aluminio|1|
||Cableado|1|
|Bateria|Celda Electroquimica|2|5|4|Ensambladora|
||Estructura de Aluminio|1|
|Chasis Pequeño|Estructura de Aluminio|1|6|5|Ensambladora|
||Celda Electroquimica|1|
||CPU|1|
|Chasis Grande|Estructura de Aluminio|2|10|8|Ensambladora|
|Celda Electroquimica|2|
||CPU|1|
|Modulo de Tracción|Motor electrico|1|8|6|Ensambladora|
||Sistema de Transmision|1|
||Cableado|1|
|Modulo Container|Compartimiento de Alacenamiento|1|6|4|Ensambladora|
||Cableado|1|
|Modulo Taladro|Cabezal de Perforación|1|9|7|Ensambladora|
||Actuador Totacional|1|
||Cableado|1|
|Modulo de Memoria|Banco de Memoria|1|6|5|Ensambladora|
||Estructura de Aluminio|1|
||Cableado|1|
|Modulo de Exploracion|Sensor de Terreno|1|8|6|Ensambladora|
||Estructura de Aluminio|1|
||Placa Conductora|1|
|Modulo Constructor|Brazo Robotico|2|10|8|Ensambladora|
||Placa Conductora|1|
||Cableado|1|
|Modulo de Panel solar|Celda Solar|1|6|5|Ensambladora|
||Estructura de Aluminio|1|
||Cableado|1|
|Modulo GPS|Antena|1|7|6|Ensambladora|
||Microchip|1|
||Placa Conductora|1|
|Modulo de Mensajeria|Antena|1|9|8|Ensambladora|
||Electronica|1|
||Cableado|1|
||Microchip|1|
|Modulo de Vuelo|Rotor|2|10|9|Ensambladora|
||Electronica|1|
||Cableado|1|
|Modulo de Bateria Extendida|Celda Electroquimica|2|8|7|Ensambladora|
||Cableado|2|
||Placa Conductora|1|
||Estructura de Aluminio|1|