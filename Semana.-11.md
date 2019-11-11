**Radix sort:**

* Usa una aproximación diferente a los demás algoritmos
* Otros algoritmos ven la llave de cada elemento como una unidad atómica.
* Radix sort desmonta la lista utilizado el módulo de cada número para obtener el dígito final de cada valor, empieza sacnado el módulo y en las siguientes iteraciones, se le saca division entera al nuemro y luego módulo de forma que se obtenga el siguiente número de derecha a izquierda, ordenando la lista por medio de los dígitos comparándolos con los indices de otro array; es decir si el digito es igual al indice del nuevo array, se guarda en esa posicion (no importa si hay 2 o más que coinciden con el mismo indice) y así sucesivamente.

Se realizó una actividad en la que se debió realizar el código (en java) de un radix sort con el fin de entender su funcionamiento, el cuál la semana siguiente será expuesto ante la clase, explicando como se ejecuta el programa.