_... continuacion de la semana anterior..._

* dependiendo del orden, un árbol puede quedar desbalanceado. ¿Que quiere decir esto? El desvalanceo de un árbol binario puede hacer que sea más complejo a la hora de buscar elementos, por el contrario, si el árbol está balanceado, es mucho más eficiente.

_Implementación de árboles:_

- Se puede hacer usando listas, o arrays.
- Para borrar un elemento, cuando el nodo es una hoja, es tan simple como borrar ese nodo. Pero en el cado de que el nodo tenga hijos, una alternativa es buscar el mayor de la izquierda en el caso de que solo haya hijos a la izquierda o preferiblemente el menor de la derecha en el caso de que el nodo tenga 2 hijos o solo exista el hio derecho.

**Árboles AVL**

- Se llama así por los nombres de quienes lo iventaron: AVL significa Adelson-Velskii and Landis.
- Es un ärbol binario ccon una condicion de balanceo. esta condicion asegura que su profundidad sea O(log O).
- En el caso de un desvalanceo donde el árbol solo tiene hijos a la derecha o solo hijos a la izquierda, una busqueda puede ser completamente secuencial, perdiendo el propósito del árbol.
- cada nodo de un AVL tiene un factor de balanceo, que es definido como la altura de los hijos izquierdos menos la altura de los hijos derechos o viceversa, para que el árbol quede valanceado sus factores deben estar entre -1 y 1.
- Insertar un nuevo nodo puede distorsionar el balanceo del árbol

_Para insertar un nodo:_

- Siga el mismo proceso para un ärbol binario normal, los nuevos nodo son agregados como una hoja con factor de balance 0
- Suba el camino hacia la raíz, para recalcular el factor de balance nuevamente.
- Solamente los nodo en dicho camino van a cambiar su valor al balancear nuevamente.
- Una insersión de derecha a derecha o de izquierda a izquierda puede ser resuelto con una sola rotación, pero en el caso de que sea de derecha a izquierda o viceversa, requiere de 2 o más movimientos.
- Si está desbalanceado a la izquierda, re rota a la derecha y viceversa.

**Splay tree**

