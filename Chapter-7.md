# If - else

```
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

```
if((number <= 10) && (number >= 0))
    Console.WriteLine("Todo es fabuloso!");
else
    Console.WriteLine("Hey! El número debería ser 0 o más y 10 o menos!");
```