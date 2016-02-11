# Herencia
La herencia permite crear nuevas clases que reutilizan, extienden y modifican los comportamientos definidos en otras clases. Una clase sólo puede heredar de una única clase, pero sí que puede tener multiples herederos
* clase base
* clase derivada
```csharp
public class Animal
{
    public void Saludar()
    {
        Console.WriteLine("Hola, soy algún tipo de animal!");
    }
}

public class Perro : Animal
{

}
```

Creamos una variable de tipo Perro y nos permite usar los métodos y campos de la clase padre (Saludar) siguiendo los criterios de visibilidad
```csharp
Animal animal = new Animal();
animal.Saludar();
Perro perro = new Perro();
perro.Saludar();
```

## override
```csharp
public class Animal
{
    // Ojo al virtual
    public virtual void Saludar()
    {
        Console.WriteLine("Hola, soy algún tipo de animal!");
    }
}

public class Perro : Animal
{
    // Ojo al override
    public override void Saludar()
    {
        Console.WriteLine("Hola, soy un perrete!");
    }

}
```
La palabra clave **virtual** se utiliza para indicar que se permite invalidar este elemento en una clase derivada.
El modificador **override** es necesario para ampliar o modificar la implementación abstracta o virtual.

## Acceder a métodos de la clase base

Si se necesita acceder al método del padre se puede hacer usando **base.**

```csharp
public override void Saludar()
{
    base.Saludar(); // Llamamos al método Saludar de la clase Animal
    Console.WriteLine("Y además soy un perrete!");
}
```

También se puede llamar al constructor de la clase base:

```csharp
    public class Objeto
    {
        public int ID { get; set; }
        public string Nombre { get; set; }

        public Objeto(int id, string nombre)
        {
            ID = id;
            Nombre = nombre;
        }
    }



    public class PocionDeCuracion : Objeto
    {
        public int SaludQueCura { get; set; }
                                                                           // Aqui llamamos al constructor del padre
        public PocionDeCuracion(int id, string nombre, int saludQueCura) : base(id, nombre)
        {
            SaludQueCura = saludQueCura;
        }
    }
```
## Ejercicios
*  Ejercicio 17.1 - Crea una clase SerVivo con las propiedades VidaActual y VidaMaxima. Crea un constructor de 2 parámetros para rellenar dichas propiedades. Después, crea una clase Monstruo que herede de la clase SerVivo. En la clase Monstruo añade las propiedades Nombre, RecompensaEnPuntosDeExperienca y RecompensaEnOro. En la clase Monstruo crea un constructor de 5 parámetros que permita inicializar las 3 propiedades de Monstruo y las 2 de SerVivo (reutilizando el constructor de SerVivo de 2 parámetros). Desde el método Main del programa crea una instancia de Monstruo usando dicho constructor.

***
[Siguiente - Capítulo 18: Clases abstractas](Chapter 18)