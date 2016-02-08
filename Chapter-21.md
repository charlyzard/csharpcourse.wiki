# Excepciones

Una excepción es un error que se produce durante la ejecución de un programa.
```csharp

int[] numeros = new int[2];

numeros[0] = 23;
numeros[1] = 32;
numeros[2] = 42; // Esta línea dará error (estamos accediendo al tercer elemento y sólo hay 2)

foreach(int i in numeros)
    Console.WriteLine(i);
Console.ReadLine();

```
## try-catch
Se pueden atrapar de esta forma:
```csharp
try
{
    int[] numeros = new int[2];

    numeros[0] = 23;
    numeros[1] = 32;
    numeros[2] = 42; // Esta línea dará error (estamos accediendo al tercer elemento y sólo hay 2)

    foreach(int i in numeros)
        Console.WriteLine(i);
}
catch
{
    Console.WriteLine("Se ha producido un error!");
}
Console.ReadLine();
```
Para ver qué tipo de excepción es:
```csharp
catch(Exception ex)
{
    Console.WriteLine("Se ha producido un error: " + ex.Message);
}
```
Si queremos filtrar por tipo de excepción:
```csharp
catch(IndexOutOfRangeException ex)
{
    Console.WriteLine("Un índice está fuera de rango!");
}
catch(Exception ex)
{
    Console.WriteLine("Se ha producido un error de otro tipo: " + ex.Message);
}
```
## finally
```csharp
try
{
    int[] numeros = new int[2];

    numeros[0] = 23;
    numeros[1] = 32;
    numeros[2] = 42; // Esta línea dará error (estamos accediendo al tercer elemento y sólo hay 2)

    foreach(int i in numeros)
        Console.WriteLine(i);
}
catch(IndexOutOfRangeException ex)
{
    Console.WriteLine("Un índice está fuera de rango!");
}
catch(Exception ex)
{
    Console.WriteLine("Se ha producido un error de otro tipo: " + ex.Message);
}
finally
{
    Console.WriteLine("Hemos llegado al final de nuestro bloque try. Hora de hacer limpieza!");
}
Console.ReadLine();
```
la parte finally se ejecutará siempre. Sirve para hacer limpieza, cerrar archivos, etc., incluso cuando se haya producido algún imprevisto


***
[Siguiente - Capítulo 22: Estructuras](Chapter 22)