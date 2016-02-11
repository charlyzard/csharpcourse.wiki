# If - else

## if
Permite que una parte del código sólo se ejecute cuando se cumpla cierta condición
```csharp
if (condicion)
    sentencia;    // esta sentencia sólo se ejecuta si condicion es true


if (condicion)
{
    // este bloque sólo se ejecuta si condicion es true
}
```

## if - else
Permite que se ejecute una parte u otra del código dependiendo de si cierta condición es verdadera o falsa
```csharp
// if-then-else sentencia
if (condicion)
{
    // esta parte se ejecuta si la concidion es cierta
}
else
{
    // esta parte se ejecuta si la concidion es falsa
}
// Sólo se ejecuta una de las dos partes
```

## Ejemplos

```csharp
using System;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            int numero;

            Console.WriteLine("Introduzca un número entre 0 y 10:");
            numero = int.Parse(Console.ReadLine());

            if(numero > 10)
                Console.WriteLine("Hey! Dije que menor o igual a 10!");
            else
                if(numero < 0)
                    Console.WriteLine("Hey! Nunca positifo! Dije que mayor o igual a 0!");
                else
                    Console.WriteLine("Good job!");

            Console.ReadLine();
        }
    }
}
```

explicar bloques y ámbitos

En la wikipedia: [Instrucciones de control](https://es.wikipedia.org/wiki/C_Sharp#Instrucciones_de_control)

```csharp
if((number <= 10) && (number >= 0))
    Console.WriteLine("Todo es fabuloso!");
else
    Console.WriteLine("Hey! El número debería ser 0 o más y 10 o menos!");
```

## Ejercicios
*  Ejercicio 7.1: Haz un programa que pregunte al usuario 3 números enteros e imprima por la pantalla el mayor de los 3.

*  Ejercicio 7.2: Haz un programa que pregunte al usuario por la nota del examen (float entre 0 y 10) e imprima si es un sobresaliente, notable, etc.


***
[Siguiente - Capítulo 8: Switch](Chapter 8)