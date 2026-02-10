# Crafteo
**Nota:** Los elementos que se encuentran en esta documentación no son los definitivos, pueden ir cambiando.

## Concepto deCadena de producción 
Como consepto quiero seguir una cadena de producción en el que el item final se construye a partir de componentes más simples y estos de otros más simples aún llegando al recurso basico.

La cadena se divide en niveles que representan el tipo de objeto que se craftea, aunque no necesariamente debe ser estricta algunos objetos pueden saltearse niveles.

### Niveles
Resursos Basicos → Materiales Basicos → Compuestos → Componentes → Items finales

Por ejemplo un material basico puede ser Hierro que se obtiene a partir de mineral de hierro que es un Recurso Basico, un electrolito puede ser un compuesto que se genera a partir de agua (Material basico) y Sales (material basico), podria haber Compuestos que se fabrican a partir de un Materiales basicos y Recursos basicos.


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