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

## Ejercicios

*  Ejercicio 13.1 - Crea una clase Persona, con las propiedades Nombre, PrimerApellido y SegundoApellido. Crea una propiedad NombreCompleto de sólo lectura y que devuelva el nombre completo a partir de las propiedades Nombre, PrimerApellido y SegundoApellido.
Crea otra propiedad de sólo lectura llamada Longitud, que devuelva la longitud del nombre completo (incluyendo los espacios en blanco entre el nombre y el primer apellido, etc.).
En el método Main del programa crea una instancia de Persona, rellena los datos personales y luego comprueba que las propiedades creadas funcionan correctamente.

***
[Siguiente - Capítulo 14: Constructores y destructor](Chapter 14)
