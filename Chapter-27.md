# Hilos

La clase Thread nos permite crear hilos de ejecución nuevos (también llamados subprocesos).

Es necesario usar este espacio de nombres para tener acceso a ella:
```csharp
using System.Threading;
```
Ejemplo de uso:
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
El ejemplo anterior crea un hilo secundario que se encrga de imprimir el número 2. El hilo principal de ejecución continúa imprimiendo 1. Los dos hilos se ejecutan simultáneamente. Debería imprimir por la pantalla algo parecido a esto:
```
1
    2
1
    2
1
    2
1
    2
1
    2
```
## Método Thread.Sleep (Int32)
Es un método estático que suspende el hilo actual durante el número de milisegundos especificado.
```csharp
Thread.Sleep(500); // Suspende el hilo actual durante medio segundo
```
## Método Join ()
Bloquea el hilo que realiza la llamada hasta que el hilo sobre el que se hace la llamada finaliza.
```csharp
using System;
using System.Threading;

namespace EjemploJoin
{
    class Program
    {
        static void Main()
        {
            Thread h = new Thread(HazAlgo);
            h.Start();

            h.Join();    // Con esta línea esperamos a que h termine antes de proseguir

            Console.WriteLine("El hilo h ha terminado!");
        }

        static void HazAlgo() {
            for (int i = 0; i < 5; i++)
                Console.WriteLine(i);
        }
    }
}
```
## Documentación completa de la clase Thread
[Clase Thread](https://msdn.microsoft.com/es-es/library/system.threading.thread%28v=vs.110%29.aspx)
