**TIPOS DE DATOS**

**Datos abstractos:**

-Es una serie de objetos agrupados con una serie de operaciones.
-Son abstracciones matemáticas. Su definición no incluye ninguna forma de implementar operadores.
-Es una colección de datos.

_Pensamos en:_ Integers, Reals, Booleans

-	Cada uno tiene operaciones como suma, resta etc.
-	Pensando en ADTs tenemos: listas, colas, conjuntos, graphs
-	Como cualquier otro tipo de dato, tiene operaciones asociadas como, por ejemplo: add, remove, contains.

_¿Cómo implementarlo?_

-	Se puede implementar utilizando clases, porque permiten esconder los detalles de implementación.
-	No es un concepto de OO.
-	En el contexto OO puede ser lo mismo que una interfase o clase con algunas características.

_¿Qué operaciones deben ir en el ADT?_

-	Es una decisión de diseño del programador.
-	Hay que ser cuidadoso de no exponer los detalles de implementación.
************************************
**ARRAYS**

-	Son objetos para un grado muy limitado.
-	Se declara de acuerdo con el tipo de datos.
-	Pueden ser considerados como instancias de una comprendida clase de array.

_¿Cómo declararlo?_

Int [ ] a;

Int a[ ]; 

Int [ ] a = newInt[10];

Int [b] = {5,4,3,2}


-	Se queda con el tamaño en que se declaró, es decir, no se puede modificar ni su tamaño ni sus valores.
-	Se pueden acceder mediante índices.

_LIMITACIONES DE LO ARRAYS:_ 

-	Cuesta mucho cambiar su tamaño, por ejemplo, se debe crear un nuevo array, copiando todo lo del array anterior hacia el nuevo con el nuevo tamaño.
-	Lo datos en el array están todos juntos.
*************************************
**MATRICES**

Una matriz puede ser imaginada como un array de dos dimensiones o un array de arrays. Ejemplo: 

Int [][] nums = newInt[5][4]
*********************************
**LINKED LIST (listas enlazadas)**

-	Cada elemeto de la estructura  es un nodo.
-	Puede cambiarse su tamaño, ya que es una estructura dinámica.
-	Un nodo contiene un campo de datos que hace referencia a otro nodo.
-	El ultimo nodo apunta a “null”.
-	Para incrementar el desempeño, especialmente cuando se inserta un nodo al final se puede añadir una referencia al último nodo (lista con dos finales).
**********************************
**LISTAS DOBLEMENTE ENLAZADAS:**

-	 Su ventaja es que nos podemos devolver al nodo anterior.
-	Cada nodo tiene dos referencias, la primera al nodo siguiente y la segunda al nodo anterior.
-	Es un poco más compleja al tener nodos en las dos direcciones.
****************************
**LISTAS ENLAZADAS CIRCULARES**

-	Son listas donde todo nodo tiene un sucesor y el “último” elemento es el predecesor del “primero”.

_Ejemplo:_ 	A   >   B   >   C   >   D   >   A


-	Para borrar un nodo se hace de la misma manera que en las listas enlazadas normales, al igual que si se quiere insertar u nodo.

_¿Cuándo usarlos?_

-	Son útiles para aplicaciones que necesitan acceso a ambos finales.
-	El nodo “cabeza” es el nodo que se va insertando.
***************************
**STACKS / PILAS**

-	Permiten acceso a solo un ítem, el cual, es el último ítem insertado.
-	Los procesadores usan pilas intensivamente.
-	Muchos algoritmos necesitan usar pilas.
-	LIFO (LAST IN, FIRST OUT),(ULTIMO EN ENTRAR, PRIMERO EN SALIR)
-	Tiene tres principales operaciones:

1. Pop (borra el elemento que esta en la parte de arriba, lo lee y lo elimina).
2. Push(añade un elemento a la pila).
3. Peek(obtiene el elemento que está arriba de la pila sin eliminarlo).
**********************************
**COLAS/QUEUES**

Es similar a las pilas e implementa FIFO.

-	Internamente el sistema operativo usa colas intensivamente por ejemplo cuando imprimimos muchos archivos al mismo tiempo, en este caso se imprime el que se mando primero, luego el segundo y así sucesivamente.
-	Son usadas para hacer abstracciones de muchas situaciones reales.

_Tres operaciones principales:_

-	Enqueue: Añadir un elemento al posterior de la cola.
-	Dequeue: remueve el elemento de adelante.
-	Peek: obtiene el element en Font sin removerlo.

Al sacar un elemento se saca el primer elemento insertado, no el ultimo.
Una forma es evitar mover el array completo después de la instrucción de dequeue.

Posición:
3  /  2  /  1  /  0

Elemento:
15  /  29  /  48  /  54

Front = 3

Rear = 0

_Código del profe:_ https://github.com/antgonto/datastructures 
************************************
**COLA DE PRIORIDAD**

* Es una estructura de datos mas especializada que una cola o pila.
* Es una herramienta muy útil en muchas caciones.
* Es como una cola normal, es decir, tiene un elemento del frente y uno posterior. Los datos son removidos desde el frente.

_Ejemplo:_ como en las filas de la instituciones publicas en las que hay una fila de prioridad para adultos mayores, etc.

Añadir un elemento a la cola es diferente. los elementos son ordenados utilizando una llave.

El elemento con la menor llave/clave siempre estará al frente. Los elementos son insertados en la posición apropiada para mantener el orden.

Lo dificil esta a la hora de insertar un elemento, ya que este no es añadido en el top si no dependiendo de la prioridad, (lo de la prioridad se puede definir, por ejemplo, puede ser que el menor valor tiene la mayor prioridad, entonces lo que va a hacer el programa es que va buscar un lugar donde meter un valor con respecto a la condición, es decir, ordena los datos).
***************************************
**ALGORITMOS**

_¿Qué es un algoritmo?_

Un algoritmo es un finito conjunto de instrucciones precisas para programar una computación or para resolver problemas. es una bien ordenada colección de ambiguas y efectivas operaciones computacionales que cuando son ejecutadas producen un resultado y se detiene en una finita cantidad de tiempo.

_Finitud:_ Se determina después de un finito numero de pasos.

_Definitivo:_ cada paso es precisamente definido. no hay ambiguedad.

* Tiene una entrada bien definida.
* tiene una salida.
* La efectivadad hace lograr su propósito.

_Determinsta/unicidad:_ Los resultados de cada paso son uncamente definidos por la entrada y el resultado de los siguientes pasos.

_¿Qué es un algoritmo de análisis?_

Un método para estimar el consumo de recursos de un algoritmo.

_¿Por qué analizar un algoritmo?_

* Para comparar las caracteristicas de un algoritmo de modo que se pueda evaluar su sensibilidad en varias aplicaciones.
* Comparar un algoritmo con otro para la misma aplicación o propósito.
* Clasificar problemas y algoritmos por dificultad.
* Para predecir el decempeño, comparar los parámetros (con cuáles parámetros funciona mejor?), afinar parametros.
* Entender mejor y mejorar las implementaciones y algoritmos.

_Factores que afectan el tiempo de un proceso:_

-	El sistema de la computadora(CPU, memory, disk).
-	Compilador.
-	Lenguaje de programación.
-	Sistema operativo.
-	Desarrollador.
-	Tamaño de entrada.
-	Aplicaciones siendo actualmente ejecutadas en la computadora.

_Caracteristicas de interés:_

-	Tiempo(CPU) (cuanto tarda en ejecución).
-	Espacio(disk, memory) (cunata memoria se utiliza).
-	Ancho de banda del internet(que tanto esta siendo utilizado el internet).
-	Espacio en disco.
-	Dispositivos periféricos.
-	Cualquier otro recurso en la computadora.
-       Empírico(benchmark)
-       Simulacional(datos simulados).
-       Analitico(modelos matematicos).

_Cual es el mejor enfoque?_

- Clasifica probemas computacionales de acuerdo con su complejidad.
- Tiempo de complejidad.
- Espacio de complejidad.
- clasifica la cantidad de tiempo que le toma al algoritmo ejecutarse.
- Representa el algoritmo como una de tamaño de la entrada.
- Se enfoca en operaciones dominantes, las que ejecutan más operaciones primitivas.
- El tiempo es estimado contando instrucciones elementales.
- Analiza el rango de crecimiento de una función.

_Que es el tiempo?_

- Reloj de pared o tiempo real.
- Tiempo del CPU.
- Número de instrucciones ejecutadas.

_Velocidad del reloj:_

- Frecuencia a la que el CPU trabaja.
- Es mesurado en hertz o gigahertz************************************************************************
- Una mayor frecuencia se traduce en un mayor rango del reloj (cantidad de ciclos del reloj por minnuto).
- Cuantas istrucciones se puede ejecutar por cada ciclo del reloj.

_Rendimiento del CPU:_

- Ciclos poir instruccion
- Instrucciones por ciclo
- Instrucciones por segundo
- Instrucciones elementales vs instrucciones compuestas.

_Instrucciones elementales:_

- Instrucciones que toman el mismo tiempo y este tiempo es independiente del tamaño de la entrada.
- No nos importa cuantos ciclos de instruccion necesitan ser ejecutados.
- T es una variable que depende de la arquitectura y el harware, denota el tiempo requerido para ejecutar la intruccion.

_Instrucciones de tiempo costante:_

- Operadores aritmeticos basicos (+, -, ....).
- Operadores betwise (<<, >>)
- Operadores logicos (==, !=, and, or).
- Saltos (devuelve valores, beak).

_Como clacular las complejidades?_

_mejor, peor y promedio:

- Mejor escenario: uso de recursos al minimo
- Peor escenario: uso de recursos al maximo.
- Escenario promedio: uso de recursos moderado.

_Notación big-O:_

- El trabajo puede ser calculado como na funcion del tamaño de la entrada de un algoritmo.
- Es posible expresar una aproximacion de la funcion utilizando una notacion matematica llamada _order of magnitude o Big-O_.

Nota: A mayor cantidad de instruciones, menor crecimiento en el tiempo.
