# Enumeraciones

Es un conjunto de valores con nombre que se corresponde con una serie de valores, normalmente enteros.

```
public enum Dias { Lunes, Martes, Miercoles, Jueves, Viernes, Sabado, Domingo }
```
Por defecto al primer nombre se le asigna el valor 0, al segundo el 1, al tercero el 2, etc...
```
Dias dia = Dias.Lunes;
Console.WriteLine((int)dia);
Console.ReadLine();
```