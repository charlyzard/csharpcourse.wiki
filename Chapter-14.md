# Constructores
Son métodos especiales que permiten instanciar la clase. No tiene valor de retorno. Pueden ser sobrecargados.
```csharp
public Coche()
{

}

public Coche(string color)
{
    this.color = color;
}
```
## Llamar a otros constructores
```csharp
public Coche()
{
    Console.WriteLine("Llamando al constructor sin parámetros!");
}

public Coche(string color) : this()
{
    this.color = color;
    Console.WriteLine("Llamando al constructor con parámetro color!");
}
```
también se pueden pasar parámetros:
```csharp
public Coche(string color) : this()
{
    this.color = color;
    Console.WriteLine("Llamando al constructor con parámetro color!");
}

public Coche(string param1, string param2) : this(param1)
{

}
```

# Destructor
Es llamado por el recolector de basura.
```csharp
~Coche() 
{
    Console.WriteLine("Me derrito...");
}
```

## Ejercicios

*  Ejercicio 14.1 - Crea una clase Mision, con 4 propiedades: Nombre, Descripcion, RecompensaEnPuntosDeExperiencia y RecompensaEnOro. Añade un constructor que acepte esos 4 parámetros. Desde el Main del programa principal crea una misión usando este constructor de 4 parámetros.

***
[Siguiente - Capítulo 15: Visibilidad](Chapter 15)