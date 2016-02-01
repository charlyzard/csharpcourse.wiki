# Miembros estáticos
## Clase estática
Sólo puede tener miembros estáticos y no se puede instanciar
```
public static class Rectangulo
{
    public static int CalculaArea(int ancho, int alto)
    {
        return ancho * alto;
    }
}
```


```
Console.WriteLine("The area is: " + Rectangulo.CalculaArea(5, 4));
```