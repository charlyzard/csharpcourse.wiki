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
                Console.WriteLine("Hey! The number should be 10 or less!");
            else
                if(numero < 0)
                    Console.WriteLine("Hey! The number should be 0 or more!");
                else
                    Console.WriteLine("Good job!");

            Console.ReadLine();
        }
    }
}
```