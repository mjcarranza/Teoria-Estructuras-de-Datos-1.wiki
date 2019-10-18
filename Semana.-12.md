**Hash sort**

producir valores de hash para acsesar a datos o para seguridad. Un valor hash es numero generado desde una cadena de texto o texto.

- maps large sets of data to small sets.
- Cada slot es llamado un bucket.
- Transforma llaves en índices.

_Qué es la función en el hash sort?_

**Truncation method**

divide la llave en partes 

**Folding method**
**Mid square method**


cual es el problema con los hash?

-son las colisines que se pueden generar al calcular la función, ya que para diferentes valores es posible que se calcule el mismo resultado.      

**Búsqueda binaria:**

- Encuentra un numero en un array ordenado.
- Compara el elemento de entrada con la mitad del array.
- Si el elemento de entrada coincide, devuelve el índice a dicho elemento.
- Si no, corre el algoritmo con el subarray de la izquierda o derecha.
- El array debe estar ordenado.

Lo que hace es dividir el array y validar si el elemento que se busca es mayor o menor al elemento de la mitad, si no lo encuentra, vuelve a dividir y hace el mismo proceso cmparando ahsta encontrar el elemeto buscado.

_Código:_

https://github.com/antgonto/datastructures/blob/master/src/search/BinarySearch.java                                                                                    8