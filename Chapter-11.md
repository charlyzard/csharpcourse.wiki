# Arrays
```csharp
string[] nombres;
```

Antes de usarlo hay que instanciarlo.

```csharp
string[] nombres = new string[2]; // Creamos un array de 2 strings

nombres[0] = "Chiquito de la Calzada";  // El primer elemento siempre tiene el índice 0
nombres[1] = "Marianico el corto"; 
nombres[2] = "loquesea"; // Esto dará error. Estamos intentando acceder a un elemento que no existe
```

```csharp
char[] vocales = new char[5]; // Creamos un array con espacio para 5 chars

//Con los corchetes accedemos al elemento que nos interesa
vocales[0] = 'a';
vocales[1] = 'e';
vocales[2] = 'i';
vocales[3] = 'o';
vocales[4] = 'u';

Console.WriteLine (vocales[1]); // Imprimirá e
```

## Longitud de un array
Podemos usar la propiedad Length para saber la longitud de un array (cuántos elementos tiene)
```csharp
// Creamos un array con tamaño para 100 ints
int[] misNumeros = new int[100];

// Tamaño valdrá 100
int tamanyo = misNumeros.Length;
```

## Iterar un array

```csharp
for (int i = 0; i < vocales.Length; i++)
    Console.Write (vocales[i]); // aeiou
```

```csharp
using System;
using System.Collections;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] nombres = new string[2];

            nombres[0] = "Chiquito de la Calzada";
            nombres[1] = "Pepelu";

            foreach(string s in nombres)
                Console.WriteLine(s);

            Console.ReadLine();
        }
    }
}
```
también se puede iterar con cualquiera de los bucles vistos anteriormente
```csharp
for(int i = 0; i < nombres.Length; i++)
    Console.WriteLine("Elemento número " + i + ": " + nombres[i]);
```
## Poblar un array
```csharp
int[] numeros = new int[5] { 4, 3, 8, 0, 5 };
```
más corto aún:
```csharp
int[] numeros = { 4, 3, 8, 0, 5 };
```
## Ordenar un array
```csharp
using System;
using System.Collections;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] numeros = { 4, 3, 8, 0, 5 };

            Array.Sort(numeros);

            foreach(int i in numeros)
                Console.WriteLine(i);

            Console.ReadLine();
        }
    }
}
```
## Arrays multidimensionales
Pueden crearse arrays con más de una dimensión:
```csharp
int[,] colorDelPixel = new int[1920, 1080];
colorDelPixel[24, 457] = 0;

char[,] ahorcado = new char[,]
{
    { '/', '-', '-', '-', '-' } ,
    { '|', ' ', ' ', '|', ' ' } ,
    { '|', ' ', ' ', 'O', ' ' } ,
    { '|', ' ', '/', '|', '\\' } ,
    { '|', ' ', ' ', '|', ' ' } ,
    { '|', ' ', '/', ' ', '\\' } ,
    { '|', ' ', ' ', ' ', ' ' } 
};

int[,] matriz = new int[,]
{
    {0,1,2},
    {3,4,5},
    {6,7,8}
};
```
### Longitud de arrays multidimensionales
Tenemos que usar el método GetLength(dimension), para saber la longitud de cada dimensión del array (la primera es 0)
```csharp
// Con esta línea creamos un array tridimensional para almacenar 100 * 50 * 75 = 375000 ints
// Como cada int ocupa 4 bytes, el array ocupará 375000 * 4 = 1500000 bytes (aprox. un mega y medio de ram)
int[,,] misPuntos3D = new int[100, 50, 75];

Console.WriteLine("Tamaño de la 1ª dimensión del array : {0}", misPuntos3D.GetLength(0)); // 100
Console.WriteLine("Tamaño de la 2ª dimensión del array : {0}", misPuntos3D.GetLength(1)); //  50
Console.WriteLine("Tamaño de la 3ª dimensión del array : {0}", misPuntos3D.GetLength(2)); //  75
```

### Iterar un array multidimensional
```csharp

for (int i = 0; i < misPuntos3D.GetLength(0); i++)          // recorremos la 1ª dimensión
    for (int j = 0; j < misPuntos3D.GetLength(1); j++)      // recorremos la 2ª dimensión
        for (int k = 0; k < misPuntos3D.GetLength(2); k++)  // recorremos la 3ª dimensión
            misPuntos3D[i, j, k] = i * j * k;     // a cada elemento del array le damos el valor de multiplicar su posición
                                                  // por ejemplo el elemento misPuntos3D[4, 2, 1] valdrá 8
```


## Ejercicios
*  Ejercicio 11.1 Crea un programa que pregunte al usuario 5 números, los almacene en un array y los muestre en orden inverso (el primero será el último introducido, etc.)
*  Ejercicio 11.2 Escribe un programa que almacene los números del 1 al 25 en un array bidimensional de 5x5 y luego los imprima con el siguiente formato:
```
1	2 	3	4 	5	 
6	7 	8	9 	10
11	12 	13	14 	15
16	17 	18	19 	20
21	22 	23	24 	25
```
*  Ejercicio 11.3 Escribe un método que acepte como parámetro un array bidimensional de char y lo imprima por la pantalla. Por ejemplo:
```csharp
char[,] ahorcado = new char[,]
{
    { '/', '-', '-', '-', '-' } ,
    { '|', ' ', ' ', '|', ' ' } ,
    { '|', ' ', ' ', 'O', ' ' } ,
    { '|', ' ', '/', '|', '\\' } ,
    { '|', ' ', ' ', '|', ' ' } ,
    { '|', ' ', '/', ' ', '\\' } ,
    { '|', ' ', ' ', ' ', ' ' } 
};

ImprimeArrayBidimensional(ahorcado);  // Debería mostrar esto por la pantalla:
```
```
/----
|  |
|  O
| /|\
|  |
| / \
|
```

*  Ejercicio 11.4 - Inspirado en el ejercicio anterior crea el método ImprimeAhorcado(int errores) que imprima el ahorcado según el número de errores que se le pasen:
  *  0 - Imprime sólo la horca
  *  1 - Imprime la horca, la cabeza y el cuerpo
  *  2 - Imprime la horca, la cabeza, el cuerpo y el brazo derecho
  *  3 - Imprime la horca, la cabeza, el cuerpo y los dos brazos
  *  4 - Imprime la horca, la cabeza, el cuerpo, los dos brazos y la pierna derecha
  *  5 - Imprime la horca, la cabeza, el cuerpo, los dos brazos y las dos piernas
```
0 errores
/----
|  |
|
|
|
|
|

1 errores
/----
|  |
|  O
|  |
|  |
|
|

2 errores
/----
|  |
|  O
|  |\
|  |
|
|

3 errores
/----
|  |
|  O
| /|\
|  |
|
|

4 errores
/----
|  |
|  O
| /|\
|  |
|   \
|

5 errores
/----
|  |
|  O
| /|\
|  |
| / \
|
```
***
[Siguiente - Capítulo 12: Clases](Chapter 12)