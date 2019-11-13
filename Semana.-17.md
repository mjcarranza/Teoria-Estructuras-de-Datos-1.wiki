**GRAPHS ALGORITMS**

**Shortest path Floyd**

- Calcula la ruta mas corta de cada nodo a cada nodo usando programación dinámica.
- Representa el grafo como una matriz de pesos.
- Determina una nueva matiz D de nxn elementos donde D(i,j) es la ruta mas corta de V(i) a V(j).
- K es el nodo a travez del cual se quiere llegar otro nodo.

_D(inicio)[i,j]:_
-  Si hay una arista, se coloca el peso de dicha arista.
- El valor de la arista hacia el mismo nodo es cero.
- Si o exista camino de un nodod hacia otro, se escribe el simbolo de infinito

_Q(inicial)[i,j]:_ 
- 0 si i=j o D(ij)=infinito.

**Minimal spanning tree**
- Un grafo no dirigido tiene relaciones simetricas a travez de un grafo.
- una tarea comun es determinar si para cualquier par de vertices, hay un camino que los conecta, en otras palabras, si no es un grafo conectado.
- Un minimal spanning tree es un subconjunto de grafos que cubre todos los vertices y sus aristas tienen una suma del peso minimo. Adem[as, no tiene ciclos, es decir, un nodo no tiene m[as de 2 aristas
- Si todos los vertices estan en el arbol, es un grafo conectado.

**KRUSKAL**

