# Propiedades
Permiten controlar el acceso a las variables de la clase. Permiten a la clase mostrar una forma pública de obtener y cambiar valores, a la vez que esconden la implementación y la comprobación de errores.
```csharp
private string color;

public string Color
{
    get { return color; }
    set { color = value; }
}
```

***

```csharp
public string Color
{
    get;
    set;
}
```

***

```csharp
public string Color
{
    get 
    {
        return color.ToUpper(); 
    }
    set 
    { 
        if(value == "rojo")
            color = value; 
        else
            Console.WriteLine("Este coche solo puede pintarse de rojo!");
    }
}
```

***
[Siguiente - Capítulo 14: Constructores y destructor](Chapter 14)