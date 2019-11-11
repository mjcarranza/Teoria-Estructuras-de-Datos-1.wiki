**B-Trees**

_¿Qué son?_
- Se utilizan mucho para bases de datos.
- Premiten gestionar grandes cantidades de datos.
- El árbol está perfectamente balanceado. Los nodos son usualmente llamados páginas
- El propósito de un B-Tree es reducir la profundidad del árbol.

_Propeidades:_
- _Propiedad #1:_ Si la raíz no es una hoja debe tener un máximo de m branches, pero no menos de 2 hijos.
- _Propiedad #2:_ Todos los nodos que no son hojas, excepto la raíz, tienen entre m/2 y m hijos.
- _Propiedad #3:_ Un nodo que no es una hoja con n-1 llaves, debe tener n número de hijos.
- _Propiedad #4:_ Todos los nodod excepto la raíz, deben tener al menos (m/2)-1 llaves y un máximo de m-1 llaves.
- _Propiedad #5:_ Todas las llaves entre los nodos deben estar  en orden ascendente.
 
_Función insertar:_

La insersión envuelve:
- Buscar la llave para insertar en el árbol.
- Si la llave no está en el árbol, la ruta de búsqueda terminará en una hoja.
- Si la hoja no está llena, se insertará el valor.
- Si la hoja está llena, se empieza a hacer split.
- Partir un nodo significa dividir el nodo en mitades en el mismo nivel.
- Si al insertar, el nodo está lleno, el penúltimo valor pasa al nodo de arriba.

_Operación borrar:_
- Esta operación es análoga a la raíz.
- Se debe asegurar que un nodo no se haga demasiado pequeño.
_Hay dos casos para borrar una llave:_
1. Si la llave K está en un nodo X, que es una hoja y tiene más de (m/2)-1 llaves.
2. Si K está en el nodo X que no es una hoja.

_Ventajas de un B-Tree:_
- Las llaves son usadas para indexar
- Las búsquedas rápidas requieren que los datos estén ordenados, solo en los nodos hoja 
- La altura de árblo permanece balanceado.

**B*Tree**
- Es una variación del B-Tree.
- Cada nodo, excepto la raíz y las hojas, tienen al menos (2m-1)/3 hijos.
- La raíz tiene al menos 2 y máximo 2[(2m-2)/3]+1 hijos.
- Todas las hojas están la mismo nivel.
- Cada nodo excepto la raíz, tiene máximo m hijos.
- Usa el espacio de manera diferente, pero el proceso de insersión es más lento.

**Expression Trees**
- Una expresión es una secuencia de tokens (componentes léxicos que siguen una serie de reglas específicas). por ejemplo: 5*3+15 (se realiza primero la multiplicación).

_se trata de un Binary Tree con las siguientes propiedades:_
- Cada hoja es un operando.
- La raíz y los nodos internos son operandos.
- Cada árbol es una subexpresión.

_Preorder:_ Conforme va recorriendo la estructura, se van leyendo los datos. Inicia en la raíz y va de izquierda a derecha.

_Inorder:_ Va hasta el fondo de la estructura y comienza leyendo el valor del hijo izquierdo, luego su padre y luego el hijo derecho. Inicia en la raíz y va de izquierda a derecha.

_Postorder:_ Va hasta el fondo de la estructura y comienza leyendo el valor del hijo izquierdo, luego el del hijo derecho y luego su padre. Inicia en la raíz y va de izquierda a derecha.
*******************************************
**Grafos**

- Son estructuras de datos que tienen un ancho rango de aplicaciones.
- Agrupa entidades fisicas o conceptuales.
- Esta conformado por vértices y aristas.
- Un grafo es denotado como: G={V,A}.
- Un grafo puede ser dirigido o no dirigido.
- Cuando la arista tiene direccion se dice que es un grafo dirigido, si no tiene dirección (una flecha que lo indica), es no dirigido.
- Un arista puede tener un peso asociado denotando una magnitud asociada con la relación.
- Los grafos con peso en las aristas son llamados weighted graphs.
- El grado de V es una cuaidad de un nodo de un grafo. En un grafo no dirigido es el numero de arista que contiene V.
- Un camino es la ruta o el conjunto de nodos que se debe seguir para poder ir de un nodo a otro. P= V0,V1,...,Vn
-+ Cuando en un camino no se repite ningun nodo, se le llama camio simple.
- Un ciclo es un camino simple que inicia y termina en el mismo nodo 
- Un DAG es un grafo acíclico dirigido (directed acyclic graph), es un grafo donde no hay ciclos.
- Un grafo esta conectado si hay un camino entre cualquier par de nodos que lo componen.
- Un grafo esta fuertemente conectado si el grafo esta conectado.

_Representacion de grafos:_
- Los grafos pueden ser repreentados usando una matriz o una lista.
- En una matriz cada elemento puede tomar uno de los siguientes valores: 0 si el grafo no está relacionado con otro,  si lo está.
- si el grafo tiene peso, al hacer la matriz, en lugar de unos y ceros se escribe el valor de la arista con la que se conecta.
- Para representacion por medio de listas se utilizaría una lista enlazada.
- Recorrer un grafo requiere visitar todos los nodos alcanzables partiendo de un nodo específico
_Graph traversals:_
- Búsqueda a en amplitud se utiliza una cola de manera que se lee la raiz, luego se leen todos sus hijos, luego se leen los hijos del hijo izquierdo y luego los hijos del hijo derecho, y así sucesivamente.
- Búsqueda a profundidad se usa una pila. Se lee la raíz y el hijo de la izquierda, si tiene hijos lee el hijo de la izquierda luego cuando llega a una hoja del árbol, se devuelve y procesa el hijo derecho, y asói hasta terminar.

_Graps algorithms:_
- Shortest path Dijkstra. Dijkstra creó u algoritmo para calcular la ruta mas corta haci un nodo en específico.
- 