# Miembros estáticos
## Clase estática
Sólo puede tener miembros estáticos y no se puede instanciar
```csharp
public static class Rectangulo
{
    public static int CalculaArea(int ancho, int alto)
    {
        return ancho * alto;
    }
}
```
Habría que llamarla directamente sobre la clase:
```csharp
Console.WriteLine("The area is: " + Rectangulo.CalculaArea(5, 4));
```
## Mezclar miembros estáticos y no estáticos
Es posible mezclar los dos tipos de miembros
```csharp
public class Rectangulo
{
    private int ancho, alto;

    public Rectangulo(int ancho, int alto)
    {
        this.ancho = ancho;
        this.alto = alto;
    }

    public void ImprimeArea()
    {
        Console.WriteLine("Área : " + Rectangle.CalculateArea(this.ancho, this.alto));
    }

    public static int CalculaArea(int ancho, int alto)
    {
        return ancho * alto;
    }
}
```

***

[Siguiente - Capítulo 17: Herencia](Chapter 17)