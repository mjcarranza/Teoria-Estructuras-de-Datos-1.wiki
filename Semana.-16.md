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
- Cuando en un camino no se repite ningun nodo, se le llama camio simple.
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