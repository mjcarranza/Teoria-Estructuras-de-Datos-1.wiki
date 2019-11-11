**Merge sort:**

- Corta el array en 2 secciones (sección izquierda y derecha), lo que queda lo vuelve a separar y así sucesivamente, hata quedar divisiones de 1.
- se ordena la mitad de la izquierda.
- Se ordena la mitad de la derecha.
- Se combinan las 2 partes.

Imagen del algoritmo:
https://cdn.kastatic.org/ka-perseus-images/ace963383bea8d154f6abd1322a06a73b56b4628.png

Código del profe:
https://github.com/antgonto/datastructures/blob/master/src/sort/MergeSort.java

**Quick sort:**

Se realizó una actividad en la que se debió analizar el código de un ordenamiento utilizando quick sort que fue brindado por el profesor, para la cual se debió escribir el código, ejecutar el código a mano de manera que se puediera notar la forma en la que el algoritmo trabaja, y explicar su funcionamiento en general.

El algoritmo de quick sort, lo que hace es partir la lista a la mitad creando un pivote que va a servir como referencia para compararlo con los valores de "i" y "j", comparando primero un valor de "i" y luego uno de "j", hasta comparar todo los valores y se vuelve a crear otro pivote . La condicion para que se de el intercambio, es que el vlor de la posición "i" sea mayor a pivite, y el valor de la posición "j" sea menor que pivote.

Código utilizado:

https://github.com/antgonto/datastructures/blob/master/src/sort/Quicksort.java