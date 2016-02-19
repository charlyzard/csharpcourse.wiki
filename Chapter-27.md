# Hilos

La clase Thread nos permite crear hilos de ejecución nuevos (también llamados subprocesos)

```csharp
using System;
using System.Threading;

namespace EjemploThreads
{
    class Program
    {
        static void Main()
        {
            Thread t = new Thread(EscribeEnParalelo); // Lanzamos una nueva thread cuyo punto de inicio es el método EscribeEnParalelo

            t.Start(); // Empezamos a escribir 2 por la pantalla

                       // Mientras tanto imprimimos 1 en el thread principal
            for (int i = 0; i < 5; i++)
            {
                Console.WriteLine("1");
                Thread.Sleep(1000);  // Dormimos durante un segundo (1000 milisegundos)
            }

            Console.ReadLine();
        }
        static void EscribeEnParalelo()
        {
            for (int i = 0; i < 5; i++)
            {
                Console.WriteLine("    2");
                Thread.Sleep(1000);
            }
        }
    }
}
```