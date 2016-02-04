# Herencia
```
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

Creamos una variable de tipo Perro y nos permite usar los métodos de la clase padre (Saludar)
```
Animal animal = new Animal();
animal.Saludar();
Perro perro = new Perro();
perro.Saludar();
```

## override
```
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