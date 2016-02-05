# Arrays
```
string[] nombres;
```

Antes de usarlo hay que instanciarlo.

```
string[] nombres = new string[2];
```




```
nombres[0] = "Chiquito de la Calzada";
```

## Iterar un array

```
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
```
for(int i = 0; i < nombres.Length; i++)
    Console.WriteLine("Elemento número " + i + ": " + nombres[i]);
```
## Poblar un array
```
int[] numeros = new int[5] { 4, 3, 8, 0, 5 };
```
más corto aún:
```
int[] numeros = { 4, 3, 8, 0, 5 };
```
## Ordenar un array
```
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
## Ejercicios
*  Ejercicio 11.1 Crea un programa que pregunte al usuario 5 números, los almacene en un array y los muestre en orden inverso (el primero será el último introducido, etc.)
*  Ejercicio 11.2 Escribe un programa que pregunte al usuario por las notas de 20 alumnos (2 clases de 10 alunos, usando un array bidimensional), y que muestre la media de cada grupo. 