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
