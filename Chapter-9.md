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
## foreach
```
using System;
using System.Collections;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {            
            ArrayList lista = new ArrayList();
            lista.Add("Antonio Garcia");
            lista.Add("Lucas Grijander");
            lista.Add("Pepe Botella");
            
            foreach(string nombre in lista)
                Console.WriteLine(nombre);

            Console.ReadLine();
        }
    }
}
```
## Ejercicios con for
*  Ejercicio 1: Usando for escribe código que imprima este patrón de asteriscos:
```
*******
******
*****
****
***
**
*
```

*  Ejercicio 2: Usando for escribe código que imprima este patrón:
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
