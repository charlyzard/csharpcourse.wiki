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