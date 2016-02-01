# Bucles

## while
```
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
                Console.WriteLine(numero);
                numero = numero + 1;
            }

            Console.ReadLine();
        }
    }
}
```