# Clases abstractas

Se marcan con la palabra clave **abstract** al definirla. Suelen usarse para definir conceptos abstractos más que cosas concretas. Puede que ni llegues a usarlas nunca.

```csharp
namespace ClasesAbstractas
{
    class Program
    {
        static void Main(string[] args)
        {
            Perro perro = new Perro();
            Console.WriteLine(perro.Describe());
            Console.ReadKey();
        }
    }

    abstract class AnimalDeCuatroPatas
    {
        public virtual string Describe()
        {
            return "No sabemos mucho de este animal de cuatro patas";
        }
    }

    class Perro : AnimalDeCuatroPatas
    {

    }
}
```
Las clases abstractas no se pueden instanciar. Código como este producirá un error:
```csharp
AnimalDeCuatroPatas unAnimal = new AnimalDeCuatroPatas();
```

## Métodos abstractos
Obligan a todas las subclases a implementarlos
```csharp
public abstract string Describe();
```
Su utilidad radica en que es posible llamar al método concreteo de cada subclase sin conocer su tipo concreto.
```csharp
namespace ClasesAbstractas
{
    class Program
    {
        static void Main(string[] args)
        {
            System.Collections.ArrayList listaDeAnimales = new System.Collections.ArrayList();
            listaDeAnimales.Add(new Perro());
            listaDeAnimales.Add(new Gato());
            foreach(AnimalDeCuatroPatas animal in listaDeAnimales)
                Console.WriteLine(animal.Describe());
            Console.ReadKey();
        }
    }

    abstract class AnimalDeCuatroPatas
    {
        public abstract string Describe();
    }


    class Perro : AnimalDeCuatroPatas
    {

        public override string Describe()
        {
            return "Soy un perro!";
        }
    }

    class Gato : AnimalDeCuatroPatas
    {
        public override string Describe()
        {
            return "Soy un gato!";
        }
    }
}
```

***

[Siguiente - Capítulo 19: Interfaces](Chapter 19)