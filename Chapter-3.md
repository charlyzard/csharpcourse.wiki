# Capítulo 3

## Variables

Ver en la wikipedia: [Variables](https://es.wikipedia.org/wiki/C_Sharp#Variables)

```
<visibilidad> <tipo de datos> <nombre> = <valor>; 
```
```
int number1, number2;

Console.WriteLine("Please enter a number:");
number1 = int.Parse(Console.ReadLine());

Console.WriteLine("Thank you. One more:");
number2 = int.Parse(Console.ReadLine());

Console.WriteLine("Adding the two numbers: " + (number1 + number2));

Console.ReadLine();
```