# Interfaces

Una interfaz es un contrato. Las clases que implementan una interface están obligadas a implementar todos sus métodos y propiedades. Se parecen a clases abstractas con todos los métodos abstractos.

La diferencia principal es que una clase puede implementar muchas interfaces, pero sólo puede heredar de una clase.

```csharp
namespace Interfaces
{
    class Program
    {
        static void Main(string[] args)
        {
            List<Perro> perros = new List<Perro>();
            perros.Add(new Perro("Fido"));
            perros.Add(new Perro("Snoopy"));
            perros.Add(new Perro("Pluto"));
            perros.Sort();
            foreach(Perro perro in perros)
                Console.WriteLine(perro.Describe());
            Console.ReadKey();
        }
    }

    interface IAnimal
    {
        string Describe();

        string Nombre
        {
            get;
            set;
        }
    }

    class Perro : IAnimal, IComparable
    {
        private string nombre;

        public Dog(string nombre)
        {
            this.Nombre = nombre;
        }

        public string Describe()
        {
            return "Hola, soy un perro y me llamo " + this.Nombre;
        }

        public int CompareTo(object obj)
        {
            if(obj is IAnimal)
                return this.Nombre.CompareTo((obj as IAnimal).Nombre);
            return 0;
        }

        public string Nombre
        {
            get { return nombre; }
            set { nombre = value; }
        }
    }
}
```
## Ejercicios
*  Ejercicio 19.1 - Dadas las interfaces:
```csharp
interface IAnimal
{
    string Nombre { get; set; }
    void Expresarse();
}

interface IMascota
{
    void Jugar();
}
```
crea las clases Perro y Gato que implementen las dos interfaces. El perro imprimirá "Guau!" al Expresarse, mientras que el gato imprimirá "Miau". Para Jugar, el perro imprimirá "Échame la pelota" y el gato "Juego con la madeja".

Una vez creadas, pruébalas con el siguiente código:
```csharp
            IAnimal[] animales = new IAnimal[2];

            animales[0] = new Perro();
            animales[0].Nombre = "Scooby";

            animales[1] = new Gato();
            animales[1].Nombre = "Perla";

            foreach (IAnimal animal in animales)
            {
                Console.WriteLine("Soy {0}", animal.Nombre);
                animal.Expresarse();


                (animal as IMascota).Jugar();
            }
```
***

[Siguiente - Capítulo 20: Enumeraciones](Chapter 20)