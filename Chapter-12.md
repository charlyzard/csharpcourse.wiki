# Clases
* **Clase** : Una clase permite crear tipos de datos personalizados, agrupando variables de otros tipos, métodos y eventos. Una clase es como un molde a partir del cual podemos crear objetos. Define los datos y el comportamiento.
* **Método - función** : Un método es un bloque de código que contiene un conjunto de sentencias
* **Campo - atributo** : Un campo es una variable de cualquier tipo declarada directamente dentro de una clase o estructura. Se dice que los campos son miembros del tipo que los contiene
* **Objeto - instancia** : Es una variable, un trozo de memoria creado a partir del molde que es la clase
* **Constructor** : Es un método llamado al crear un objeto y que permite inicializarlo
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

## Ejercicios
*  Ejercicio 12.1 - Crea una clase Jugador (haciendo click derecho en el proyecto - Añadir - Nuevo elemento - Clase) con los siguientes campos enteros: vida actual, vida maxima y puntos de experiencia. 
Después, en el método Main del programa, crea una instancia de la clase Jugador y asignale estos valores (v. actual 95, v. máxima 100, experiencia 1000). Nota: para poder asignar los campos desde otra clase, estos deberán ser declarados como públicos (public).

[Siguiente - Capítulo 13: Propiedades](Chapter 13)