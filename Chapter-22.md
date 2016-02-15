# Estructuras
Son una alternativa ligera a las clases. 
```csharp
using System;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            Coche coche;

            coche = new Coche("rojo");
            Console.WriteLine(coche.Describe());

            coche = new Coche("verde");
            Console.WriteLine(coche.Describe());

            Console.ReadLine();

        }
    }

    struct Coche
    {
        private string color;

        public Coche(string color)
        {
            this.color = color;
        }

        public string Describe()
        {
            return "Este coche es " + Color;
        }

        public string Color
        {
            get { return color; }
            set { color = value; }
        }
    }
}
```
*  Son un tipo valor, no un tipo referencia
*  No pueden heredar
*  Pueden implementar interfaces
*  Pueden tener contructores con parámetros (pero todos los miembros de la estructura deberán ser asignados antes de salir del constructor)
*  Suelen usarse para tipos con pocos miembros y del que vayan a crearse muchas instancias


***
[Siguiente - Capítulo 23: Genéricos](Chapter 23)