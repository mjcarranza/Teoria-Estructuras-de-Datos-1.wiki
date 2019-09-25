**Algoritmos de ordenación**
*******************************
Mantener una lista de elementos en es importante para facilitar las búsquedas. Hay muchos algoritmos para ordenar listas. El objetivo principal es obtener mejores y más eficientes ordenamientos.

como describir la eficiencia al comparar algoritmos de ordenacion?
* Escojer la operacion central para ordenar algoritmos: la operacion que compara 2 valores. 
* Relaciona la efecicencia de cada algoritmo del numero de elementos en la lista (N) como una medida.

**Ordenación por selección**
- es como ordenar una lista de numeros utilizando prioridad.(se selecciona el de valor mas bajo)
- Un ejemplo de un problema:
tenemos una lista de nombres y nos piden ordenarlos en orden alfebético. Como resolverlo?

_Consideración de espacio:_
* mantener una segunda lista de los elementos involucrados usando mas memoria.
* un leve ajuste involucra un intercambio de elementos.

`public class Selection_sort{
   public static int[] do_selection_sort(int [] arr){
     int index = i;
     for(int i=; i < arr.lenght; i++)
       if(arr[j] < arr[index])
          index = j;
     int = Smaller_number = arr[index];
     arr[index] = arr[i]
     arr[i] = Smaller_number;
   }
   return arr;
 }`

**Bubble sort**

0Este algoritmo lo que hace es ordenar una lista de elementos llevando los elementos de mayor valor al final comparando cada uno de la lista y así sucesivamente, hasta que en el inicio de la lista quede el elmento de menor valor, al llegar al final de la lista, inicia uevamente en la posicion cero y hace el mismo procedimiento. El algoritmo se repite n(n-1) veces.

_Ejemplo:_
ordenar un grupo de niños por tamaño ascendente.

_Solución:_
- iniciar a la izquierda y comparar los niños de las posiciones 0 y 1. Si el de la izquierda es más alto, intercambielos, si no no haga nada. Luego enfoquese en los niños que están e las posiciones 1 y 2, y continue con el procedimiento hasta llegar al lado derecho.

**Insertion sort**

Este algoritmo, al igual que los anteriores, ordena una lista de elementos pero su diferencia es que va comparando hasta encontrar un valor menor, al encontrarlo, lo lleva al inicio(si hay un valor en el inicio de la lista que es menor al valor que esta comparando, entonces queda ahí, es decir, hace el intercambio si el vaolr comparado de la posicion izquierda es mayor al de la derecha), una vez ahí, se devuelde al punto donde encontró el valor que llevó al inicio y sigue sucesivamente hasta llegar al final. Este algoritmo es más eficiente hablando en tiempos de ejecución que los algoritmos anteriores, ya que reduce en gran tamaño la cantidad de comparaciones de los valores.

Revisar el código en repositorio del profe.

**Shell sort**

- Está basado en el insertion sort, pero añade una nueva caracteristica que dramaticalmete mejora el rendimiento.
- Es bueno implementarlo en arrays de tamaño medio.

Este algiritmo divide en 2 la lista de elementos y compara el primer elemento con el elemento (n/2)+1, luego de la comparación pasa a comparar el segundo elemento con el de (n/2)+2, cuando llega al final de la lista, inicia al principio de esta haciendo comparaciones como si se tratara de un insertion sort. 