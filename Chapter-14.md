# Constructores
Son métodos especiales que permiten instanciar la clase. No tiene valor de retorno. Pueden ser sobrecargados.
```
public Coche()
{

}

public Coche(string color)
{
    this.color = color;
}
```
## Llamar a otros constructores
```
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
```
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
```
~Coche() 
{
    Console.WriteLine("Me derrito...");
}
```

***
[Siguiente - Capítulo 15: Visibilidad](Chapter 15)