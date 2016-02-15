# Enumeraciones

Es un conjunto de valores con nombre que se corresponde con una serie de valores, normalmente enteros.

```csharp
public enum Dias { Lunes, Martes, Miercoles, Jueves, Viernes, Sabado, Domingo }
```
Por defecto al primer nombre se le asigna el valor 0, al segundo el 1, al tercero el 2, etc...
```csharp
Dias dia = Dias.Lunes;
Console.WriteLine((int)dia); // Esta línea imprimirá un 0
Console.ReadLine();
```
Si queremos que el primer valor sea 1, podemos hacerlo así:
```csharp
public enum Dias { Lunes = 1, Martes, Miercoles, Jueves, Viernes, Sabado, Domingo }
```
Se pueden asignar con números:
```csharp
Dias dia = (Dias)5;
```
## Ejemplos
```csharp
enum Tempuratura { Frio, Regular, Calor, };

public enum Colores {
    rojo,
    azul,
    verde,
    amarillo }
```

***

[Siguiente - Capítulo 21: Excepciones](Chapter 21)