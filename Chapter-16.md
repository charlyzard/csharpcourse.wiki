# Miembros estáticos

Los miembros estáticos se pueden usar sin crear una instancia de la clase

```csharp


public class Coche
{
    public static int NumeroDeRuedas = 4;
    public static void Conducir() { }
}

// Esto sería el uso normal de una clase, pero al ser estáticos nos dará error
Coche miCoche = new Coche();
miCoche.Conducir();  // ERROR
int i = miCoche.NumerodeRuedas;   // ERROR

// Habría que usarlos así
Coche.Conducir();
int i = Coche.NumeroDeRuedas;

// Cuando usamos Console.WriteLine() estamos usando un método estático 

```

## Clase estática
Sólo puede tener miembros estáticos y no se puede instanciar (es decir, no se puede usar el operador new con ella). Pueden usarse como un contenedor para conjuntos de métodos que sólo operan sobre los parámetros de entrada y no tienen que usar campos internos.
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
Console.WriteLine("El área es: " + Rectangulo.CalculaArea(5, 4));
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
        Console.WriteLine("Área : " + Rectangulo.CalculaArea(this.ancho, this.alto));
    }

    public static int CalculaArea(int ancho, int alto)
    {
        return ancho * alto;
    }
}
```

***

[Siguiente - Capítulo 17: Herencia](Chapter 17)