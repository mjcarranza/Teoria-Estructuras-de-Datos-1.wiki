**Búsqueda binaria:**

- Encuentra un numero en un array ordenado.
- Compara el elemento de entrada con la mitad del array.
- Si el elemento de entrada coincide, devuelve el índice a dicho elemento.
- Si no, corre el algoritmo con el subarray de la izquierda o derecha.
- El array debe estar ordenado.

Lo que hace es dividir el array y validar si el elemento que se busca es mayor o menor al elemento de la mitad, si no lo encuentra, vuelve a dividir y hace el mismo proceso cmparando  ahsta encontrar el elemeto buscado.

Código: 

https://github.com/antgonto/datastructures/blob/master/src/search/BinarySearch.java