**Implementación de Heap**

Es un árbol estrictamente binario pero cuesta más ordenarlo. El hijo izquierdo de un nodo es (k*2)+1 y el derecho es (k*2)+2 donde el valor de "k" es el indice del array, y la raíz del arbol es k=0.

¿Cómo determinar el padre de un nodo?

- El padre de de cualquier nodo es (k-1)/2 donde k es la posicion del nodo al que se le va a buscar el padre. 
- El máximo valor está en la raíz.

_Operación de remover:_

remueve el nodo con el key más alto que en estos casos es la raíz.

_Operación de insersión:_

El valor a insertar se va comparando de manera que el árbol quede ordenado con el mayor valor en la raíz y los menores valores en el fondo del árbol (hojas).

_Swapping:_

Lo que hace es ir comparando de manera que el mayor valor quede en la posición más alta del arbol

**Árboles enarios**
- Es básicamente un árbol que puede tener n hijos.
- Cada nodo puede tener uno, dos o muchos hijos.
- Son más complicados de implementar que un árbol binario.
- Los nodos que no tienen hijos son hojas.
- Los nodos con el mismo padre se llaman hermanos.
- Para acceder a los hijos de un nodo hay que recorrer la lista de hijos de un padre, la cual se recorre de izquierda a derecha, se puede usar una linked list, circular, doblemente enlazada, etc, aunque dependiendo de la ocasión puede ser menos o más eficiente la búsqueda.

**B-trees**

- Permite gestionar grandes cantidades de datos.