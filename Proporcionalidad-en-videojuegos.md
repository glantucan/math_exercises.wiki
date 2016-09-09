
## Proporcionalidad
Tenemos la suerte de que hay un montón de situaciones en la vida real que podemos simular en videojuegos con una simple relación de proporcionalidad.

**Ejemplo:**
La velocidad (cuando es constante, o hablamos de velocidad media) es una relación de proporcionalidad entre el espacio recorrido y el tiempo que se tarda en recorrerlo. Cuando un objeto se mueve 5 metros en 2 segundos, si sabemos que su velocidad es constante, y queremos saber cuanto tardará en recorrer 20 metros, o sea 4 veces esa distancia, sabemos que tenemos que multiplicar el tiempo por ese mismo número: 4.  

Si queremos usar la velocidad para calcular la distancia que se recorre en un tiempo determinado, es mucho más cómodo expresarla como los metros que se recorren en 1 segundo. En el ejemplo anterior sería 5/2 m/s = 2.5 m/s, ose 2.5 metros en 1 segundo.
 
Así si multiplicamos los segundos por 15, osea, queremos saber el espacio recorrido en 15 segundos, sólo tenemos que multiplicar el valor de los metros por 15 en la velocidad: 2.5 · 15 = 37.5 metros recorridos en 15 segundos.
 
Podemos hacer esta cuenta sencilla porque sabemos que en este tipo de situación (velocidad constante) la distancia recorrida es proporcional a la velocidad y al tiempo transcurrido. (s = v·t)

**Fíjate** en que allí donde hay una relación de proporcionalidad, también hay una relación de proporcionalidad inversa. 

El tiempo que tardas en recorrer una determinada distancia es proporcional a la distancia, pero inversamente proporcional a la velocidad: a más velocidad, menos tiempo.  (t = s/v)


Normalmente no hacemos todo este razonamiento porque estamos muy acostumbrados a pensar en velocidades, pero lo importante es que seas capaz de reconocer la proporcionalidad entre dos cantidades y aplicar el razonamiento anterior a cualquier situación en la que haya una relación de proporcionalidad.
	
* En un videojuego el daño que te hace estar en una zona radiactiva o con una atmósfera ácida es porporcional al tiempo que pasas en ella, o dándole la vuelta el tiempo que puedes pasar en una atmósfera nociva es inversamente proporcinal a los puntos de daño que te quita por segundo.
* El número de pociones de vida que puedes comprar en el mercadillo del mago es proporcional al dinero que tienes, e inversamente proporcional al precio de cada poción de vida.
* Cuando se genera una escena proceduralmente hay que usar relaciones de proporcionalidad constantemente para colocar los objetos en el escenario:
	* El número de baldosas que caben en una habitación es direcatmente proporcional al tamaño de la misma, e inversamente proporcional al tamaño de la baldosa.  
	* El número de escalones que tiene una escalera es proporcional a la altura de la misma e inversamente proporcional a la altura del escalón.
	* ...

* El tiempo transcurrido desde el inicio del juego en un Update() es proporcional al numero de fotogramas reproducidos y a la duración de cada fotograma (aunque en este caso sea mejor medirlo de otras formas).

Los siguientes ejercicios sirven para practicar en el reconocimiento y resolución de situaciones y problemas en los que la proporcionalidad juega un papel importante. Como para colocar y mover cosas en el espacio se trabaja con vectores en la mayoría de los caso tendrás que combinar estos razonamientos con los trabajados en los ejercicios anteriores.