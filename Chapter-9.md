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
## do-while
```
do
{
    Console.WriteLine(numero);
    numero = numero + 1;
} while(number < 5);
```
## for
```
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