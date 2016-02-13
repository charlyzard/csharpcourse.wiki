# Bucles

## while
```csharp
while(condicion)
{
   // Este bloque se ejecutará mientras condicion siga siendo cierta
}
```
```csharp
using System;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            int numero = 0;

            while(numero < 5)
            {
                // Este bloque se ejecutará mientras el número sea menor que 5
                Console.WriteLine(numero);
                numero = numero + 1;
            }

            Console.ReadLine();
        }
    }
}
```
## do-while
```csharp
do
{
    // Este código se ejecutará una vez mínimo 
    // Luego se ejecutará contínuamente mientras la condición sea cierta

} while (condicion);
```
```csharp
do
{
    Console.WriteLine(numero);
    numero = numero + 1;
} while(number < 5);
```
## for
```csharp
for (inicializacion; condicion; iterador)
    cuerpo

/* El bucle for hace estos pasos:
   1. Ejecuta la inicializacion
   2. Si la condición es verdadera ejecuta el cuerpo
   3. Ejecuta el iterador
   4. Vuelve al paso 2 */
```
```csharp
using System;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            int numero = 5;

            for(int i = 0; i < numero; i++)
                Console.WriteLine(i);

            Console.ReadLine();
        }
    }
}
```
## foreach
La instrucción foreach repite un grupo de instrucciones para cada elemento de un array o colección de objetos que implementa la interfaz IEnumerable
```csharp
        int[] fiboarray = new int[] { 0, 1, 1, 2, 3, 5, 8, 13 };
        foreach (int elemento in fiboarray)
        {
            System.Console.WriteLine(elemento);
        }
        System.Console.WriteLine();
```
```csharp
        const string s = "mi mensaje";
	foreach (char c in s)
	{
	    Console.WriteLine(c);
	}
```
## break - continue

*  break sale totalmente del bucle
```csharp
// Este fragmento imprime 1 2
for (int i = 1; i <= 5; i++)
{
    if (i == 3)
        break;

    Console.Write(i + " ");
}
```
*  continue salta a la siguiente iteración
```csharp
// Este fragmento imprime 1 2 4 5
for (int i = 1; i <= 5; i++)
{
    if (i == 3)
        continue;

    Console.Write(i + " ");
}
```

## Ejercicios con for
*  Ejercicio 9.1: Usando for escribe código que imprima este patrón de asteriscos:
```
*******
******
*****
****
***
**
*
```

*  Ejercicio 9.2: Usando for escribe código que imprima este patrón:
```
1******
12*****
123****
1234***
12345**
123456*
1234567
```

## Ejercicios con while
*  Ejercicio 9.3: Escribe un programa que pregunte al usuario por la respuesta correcta entre varias opciones.
El usuario podrá elegir si quiere continuar contestando o si quiere parar. Ver el ejemplos:
```
Cuál es la palabra clave para salir de un bucle en C#?
a. int
b. continue
c. break
d. exit

Elija una: b

Incorrecto!

Probar de nuevo? pulse s para continuar:
```
*  Ejercicio 9.4: Escribe un programa que imprima la tabla de caracteres equivalente a los códigos Ascii entre 1 y 122.
El programa imprimira 10 caracteres por línea. 

## Ejercicios con do-while

*  Ejercicio 9.5: Reescribe el ejercicio 9.3 de la sección "while" pero esta vez usando do-while
*  Ejercicio 9.6: Reescribe el ejercicio 9.4 de la sección "while" pero esta vez usando do-while

***
[Siguiente - Capítulo 10: Funciones](Chapter 10)