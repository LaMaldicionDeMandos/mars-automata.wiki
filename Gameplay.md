# Gameplay

## Energia
Cada modulo del Automata sera el responsable de consumir la energia necesaria para que el modulo funcione, si el hardware no puede dar la energia, el modulo no funciona (Por ahora lo dejo simple, sin error solo no funciona)
Las maquinas tambien consumen energia (mucha) por lo que deben estar conectadas a la base o a alguna bateria (Recomendable conectada a la base porque deberian tener una gran bateria.
La maquinas pueden estar pegadas a la base o conectadas por cables.

## Minado
No va a haber zonas que tengan un solo mineral, sino que va a haber un alto porcentaje de regolito y focos con porcentajes de otros minerales.
Por ejemplo una zona solo con regolito tendra (tentativamente, luego se vera) un 99% de regolito y un 1% o 2% de otros materiales. Podria ser uno solo o un poco de aquello y de otra cosa.

Los focos de un material generalmente seguira teninedo un alto porcentaje de regolito, pero tambien un porcentaje relativamente mas alto del mineral,
por ejemplo un foco de hierro podria tener 80% de regolito 79% de hierro y un 1% de otros minerales.

El hielo y el regolito salino si tienen focos especificos del 100%, esto es porque suelen ser lagos congelados, ademas el regolito salado siempre aparecera debajo del hielo, o sea que en un tile que tiene hielo, en cuanto se vaya acabando aparecera regolito salado
Por ejemplo, puede ser asi. si hay 1000 de hielo y 1000 de regolito salado, al comienzo al excabar sacaremos 100% de hielo.
Si tenemos 800 de hielo y 1000 de regolito salado, tendremos 80% hielo y 20% regolito salado.
Asi hasta que se acaben.

El calculo sera de la siguiente manera
`ph = h/1000`
`pr = 1 - ph`

## Crafteo
Cada maquina primero debe ser configurada con lo que se desea craftear, si recibe un material que no es, lo rechaza.
Luego de configurada la maquina vera que materiales tiene, si falta algun material se fija si ese material esta en la zona de carga.
Una vez que la maquina carga todos los materiales comienza el proceso de produccion.
Al terminar se consumen los materiales y se produce el resultado, dejandolo en la zona de descarga.
Tanto la zona de carga como la de descarga tienen un tope maximo, el de la zona de carga no debe ser mucho pero el de descarga podria ser como el de un container.

Las maquinas seguiran trabajando hasta que se apaguen o mientras no tenga configuracion, la configuracion se pisa o se puede borrar.

Hay maquinas que funcionan solas, pero las quimicas y el taller requieren de un automata en la maquina (Se puede ver como un recurso mas no consumible).

## Investigacion
La investigacion sera un proceso pasivo, si bien se debe elegir que investiar, una vez seleccionada la investigacion solo se requerira que se envie al laboratorio los materiales de los productos que se quieren investigar y una vez esten, el proceso se hara automaticamente, es un proceso largo.

La idea seria que una vez que se descubre un mineral, se avise que hay disponible una investigacion, y la investigacion desbloqueada sera lo que pueda hacerse con ese mineral.

Si la investigacion es algo mas complejo, se necesita primero desbloquear todo lo que lo produce primero.

## Recoleccion de CO<sub>2</sub>
El CO<sub>2</sub> se acumula constantemente en un tanque presurizado, se va acumulando lentamente y cuando se necesita se acumula llenan bombonas con el  CO<sub>2</sub> de este tanque, El tanque tiene un tope paximo y se puede vaciar, si se vacia la unica opcion es esperar a que se vuelva a cargar lentamente.

El tanque se puede fabricar, requerira mucha cantidad de elementos porque debe ser grande.
