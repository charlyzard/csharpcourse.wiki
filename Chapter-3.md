# Capítulo 3

## Variables

Ver en la wikipedia: [Variables](https://es.wikipedia.org/wiki/C_Sharp#Variables)

```
<visibilidad> <tipo de datos> <nombre> = <valor>; 
```
```
int number1, number2;

Console.WriteLine("Por favor, introduzca un número:");
number1 = int.Parse(Console.ReadLine());

Console.WriteLine("Gracias. Otro más:");
number2 = int.Parse(Console.ReadLine());

Console.WriteLine("La suma de los dos números: " + (number1 + number2));

Console.ReadLine();
```