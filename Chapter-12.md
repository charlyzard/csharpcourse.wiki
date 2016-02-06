# Clases
* clase
* métodos - funciones
* atributos - campos
* objeto
* instancia
* constructor
```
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

    class Coche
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
[Siguiente - Capítulo 13: Propiedades](Chapter 13)