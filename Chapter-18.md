# Clases abstractas

Se marcan con la palabra clave **abstract** al definirla. Suelen usarse para definir conceptos abstractos más que cosas concretas. Puede que ni llegues a usarlas nunca.

```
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
```
AnimalDeCuatroPatas unAnimal = new AnimalDeCuatroPatas();
```

## Métodos abstractos
Obligan a todas las subclases a implementarlos
```
public abstract string Describe();
```