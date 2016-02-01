# Switch
```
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

```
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


```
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