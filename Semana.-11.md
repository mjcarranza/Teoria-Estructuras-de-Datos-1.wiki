Seguimiento del quick sort...

El algoritmo de quick sort, lo que hace es partir la lista a la mitad creando un pivote que va a servir como referencia para compararlo con los valores de "i" y "j", comparando primero un valor de "i" y luego uno de "j", hasta comparar todo los valores y se vuelve a crear otro pivote . La condicion para que se de el intercambio, es que el vlor de la posición "i" sea mayor a pivite, y el valor de la posición "j" sea menor que pivote.

**Radix sort:**

* Usa una aproximación diferente a los demás algoritmos
* Otros algoritmos ven la llave de cada elemento como una unidad atómica.
* Radix sort desmonta la lista utilizado el módulo de cada número para obtener el dígito final de cada valor, empieza sacnado el módulo y en las siguientes iteraciones, se le saca division entera al nuemro y luego módulo de forma que se obtenga el siguiente número de derecha a izquierda, ordenando la lista por medio de los dígitos comparándolos con los indices de otro array; es decir si el digito es igual al indice del nuevo array, se guarda en esa posicion (no importa si hay 2 o más que coinciden con el mismo indice) y así sucesivamente.

Se realizó una actividad en la que se debió realizar el código (en java) de un radix sort con el fin de entender su funcionamiento, el cuál la semana siguiente será expuesto ante la clase, explicando como se ejecuta el programa.