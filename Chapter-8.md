# Switch
```csharp
int number = 1;
switch(number)
{
    case 0:
        Console.WriteLine("El número es cero!");
        break;
    case 1:
        Console.WriteLine("El número es uno!");
        break;
}
```

```csharp
Console.WriteLine("Te mola C# ? (si/no/puede)");
string input = Console.ReadLine();
switch(input.ToLower())
{
    case "si":
    case "puede":
        Console.WriteLine("Mooooola!");
        break;
    case "no":
        Console.WriteLine("Pringao!");
        break;
}
```


```csharp
Console.WriteLine("Te mola C# ? (si/no/puede)");
string input = Console.ReadLine();
switch(input.ToLower())
{
    case "si":
    case "puede":
        Console.WriteLine("Mooooola!");
        break;
    case "no":
        Console.WriteLine("Pringao!");
        break;
    default:
        Console.WriteLine("Lo siento, no entender");
        break;
}
```

## Ejercicios
*  Ejercicio 8.1: Escribe un programa que detecte pulsaciones de teclado (con Console.Read()). Si el usuario ha pulsado un número, lo mostraremos por la pantalla. Para cualquier otra tecla imprimiremos 'Tecla no permitida'.

*  Ejercicio 8.2: Escribe un programa que permita al usuario elegir la respuesta correcta a una pregunta. Por ejemplo:
```
¿Cuál es la forma correcta de declarar una variable que almacene un entero en C#?

a. int 1x=10;
b. int x=10;
c. float x=10.0f;
d. string x="10";

Escoja la respuesta correcta: c

¡Respuesta incorrecta!
```

***
[Siguiente - Capítulo 9: Bucles](Chapter 9)