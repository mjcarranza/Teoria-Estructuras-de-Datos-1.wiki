**ESTRUCTURA SWITCH CASE:**

switch (selector-entero) { 

   case valor-entero1 : sentencia; break; 

   case valor-entero2 : sentencia; break; 

   case valor-entero3 : sentencia; break; 

   case valor-entero4 : sentencia; break; 

   case valor-entero5 : sentencia; break; 

   / / . . . . . . . . . . . . . . . . . . . . . . . . . . . //

   default : sentencia; break; 

}

Se escribe siempre la palabra “case” antes de cada instrucción y se debe escribir la instrucción “break” para evitar de este modo que se ejecuten todos los casos seguidamente y hacer que solo se ejecute el caso deseado.

Por si no se cumple ninguno de los casos se debe escribir la palabra “default”, esto lo que hace es evitar que se quiebre el programa imprimiendo un mensaje que advierte sobre la nula ejecución del código.

La función “switch” acepta los siguientes tipos de datos:
-	Integer
-	Strings 
********************************************
**ARRAY – ARREGLOS**

Grupo de variables relacionadas que comparten el mismo tipo y nombre. Es posible almacenar cualquier tipo de dato java siempre que todos sean del mismo tipo.

Pueden tener una o varias dimensiones, un array de una dimensión se llama vector y de 2 o más se llama matriz.
Parra acceder a la información se hace con índice numérico n donde el rango va de cero a n-1.

Para declarar un vector o una matriz se especifica el tipo de información, el número de posiciones o los valores que almacenará.

**Declaración de un vector:**

int [] edades = new int[5]; o int [] edades = {20, 19, 21, 26, 28};

**Declaración de una matriz:**

int [][] edades = new int[2][5]; o int [][] edades = {{20, 19, 21, 26, 28}, {27, 31, 14, 42, 39}};

**Clase vector:**

Implementa un arreglo de objetos. Una instancia de la clase vector puede almacenar cualquier tipo de objeto Java válido.

**Operaciones con la clase vector:**

-	Añadir elementos a un objeto de la clase Vector
-	Determinar el tamaño 
-	Remover elementos
-	Acceso a los elementos
****************************************************
**LISTAS ENLAZADAS**

Consiste en una secuencia de nodos, en los que se guardan campos de datos arbitrarios y una o dos referencias, enlaces o punteros al nodo anterior o posterior. El principal beneficio de las listas enlazadas respecto a los vectores convencionales es que el orden de los elementos enlazados puede ser diferente al orden de almacenamiento en la memoria o el disco, permitiendo que el orden de recorrido de la lista sea diferente al de almacenamiento.

**
************************************
**FUNCIÓN THIS**

La función “this” en java es como la función “self” en Python, tienen la misma función.

**CLASES ABSTRACTAS**

-	Estas clases se utilizan para modelar conceptos abstractos de los que no es posible crear instancias.

**Características:**

* No se pueden crear instancias de una clase abstracta. 
* Pueden contener métodos abstractos y no abstractos. 
* Declaración de una clase abstracta:   
public abstract class Shape{ . . . } 
* Declaración de un método abstracto:  
abstract void draw(); 
* Herencia de una clase abstracta:  
public class OvalShape extends Shape { … }

**************************************
**INTERFASES**

* Especifican solo métodos abstractos.
* Solo admiten constantes.
* Cuando se usa una interfaz se deben especificar todos los métodos que se encuentren en esa interfaz o al menos hacer referenciar a éstos, si no, la clase se debe especificar como abstracta.
* Usando interfaces se puede heredar de forma múltiple.
