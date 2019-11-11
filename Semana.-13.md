**khan acedemy**

**tiempo constante**


las siguientes opercaciones toma un tiempo constante

asignar un valor a alguna variables
insertar elemento en un array
determinar si un numero binario es par o impar
retrieving element i from an array
retrieving a value from a hash table (dictionary) con una llave

**tiempo logaritmico**

El tiempo logaritmico crece como n crece
algunos ejemplos comunes de tiempo logaritmico:
- Busqueda binaria
-  insertar o borrar elemento en un heap

**tiempo lineal**

El ciclo se ejecuta n veces 
- asume que el statement inside the loop es O (1)
el tiempo total de ciclo es n*O(1)
ejemplo: encontrar in item en una coleccion desordenada o un arbol no balanceado

**tiempo lineitmico**

Are capable of good performance ´with very large data set.

_Algunos ejemplos:_

- Heapsort
- Merge sort
- Quick sort

**tiempo cuadratico**

_Algunos ejemplos:_

- Performing linear in a matrix
- Time complexity of quick sort, which is highly
- Insertion sort

**Tiempo exponencial**

Cuando se usan muchos ciclos anidados.

********************************************
**Hierarchical Data Structures**

**Árboles**

_Que es un árbol?_

- Permite ver las relaciones entre los elementos.
- Es uno de las estructuras de datos mas fundamentales usados en programación
- Combina las ventaa de un array ordenado y una linked list 
* Búsquedas rápidas
* Rápidas insersiones y borrado 
- se pueden usar arrays para los árboles 
- Un árbol esta compuesto por nodos y aristas que son las lineas que conectan los nodos, los nodos se representan con circulos y las aristas con lineas 
- Los nodos estan compuestos de datos y referencias a otros nodos
- Los arboles son entidades matemáticas y hay mucho conocimiento teorico sobre ello.

_Algunos tipos de árboles:_

* Binary trees
* Heap trees
* AVL
* Splay
* B, B+, B*
* Expression trees
* N-ary trees

_Apliicaciones de los árboles:_

- Implementa archivos del sistema.
- Organizacion de datos que necesitan ser buscados 
- Algorimos de compresiones 
- Los compliadores los usan para representar expresiones sintácticas.
- Para realizar un recorrido se va buscando a traves de los nodos, formando un camino
- Un árbol solo puede tener un raíz
- Un nodo en un árbol solo puede tener un padre
- Cualquier nodo tiene exactamente un arista hascia otro nodo. el nodo de arriba es llamado el padre del nodo de abajo.
- Cualquier nodo puede tener uno o más hijos
- Un nodo que no tiene hijos se le llama una hoja
- Cualquier nodo puede ser considerado como la raíz de un subárbol
- Los nodos con el mismo padre son llamados hermanos.
- Hay una longitud del camino de un nodo hacia si mismo que es cero, ya si es hacias otros nodo se cuentan los nodos y esa es la longitud.
- La profundidad de un nodo es el nivel en el que se con respecto a la raiz de todo el arbol.
- La raíz de un arbol tiene profundidad cero
- La altura de un nodo con respecto a otro en un nivel más bajo es dada la longitud entre ellos
