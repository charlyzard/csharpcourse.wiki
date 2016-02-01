# Propiedades
Permiten controlar el acceso a las variables de la clase
```
private string color;

public string Color
{
    get { return color; }
    set { color = value; }
}
```

```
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
