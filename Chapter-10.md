# Funciones

En la wikipedia [Métodos](https://es.wikipedia.org/wiki/C_Sharp#M.C3.A9todos)

```
<visibilidad> <tipo de retorno> <nombre>(<parametros>)
{
	<código de la función>
}
```
```csharp
public void HazAlgo()
{
    Console.WriteLine("Estamos trabajando en ello...");
}
```
```csharp
public int SumaDosNumeros(int numero1, int numero2)
{
    int resultado = numero1 + numero2;
    return resultado;
}
```
```csharp
int resultado = SumaDosNumeros(10, 5);
Console.WriteLine(resultado);
```
```csharp
public int SumaDosNumeros(int numero1, int numero2)
{
    int resultado = numero1 + numero2;
    if(resultado > 10)
    {
        return resultado;
    }
    return 0;
}
```
## Parámetros especiales
### ref
```csharp
static void Main(string[] args)
{
    int numero = 20;
    SumaCinco(numero);
    Console.WriteLine(numero);
    Console.ReadKey();
}

static void SumaCinco(int numero)
{
    numero = numero + 5;
}
```
```csharp
static void Main(string[] args)
{
    int numero = 20;
    SumaCinco(numero);
    Console.WriteLine(numero);
    Console.ReadKey();
}

static void SumaCinco(ref int numero)
{
    numero = numero + 5;
}
```
### out
out permite que el parámetro no esté inicializado antes de pasarlo a la función. También nos obliga a asignarle algún valor antes de dejar la función.
```csharp
static void Main(string[] args)
{
    int numero = 20;
    SumaCinco(numero);
    Console.WriteLine(numero);
    Console.ReadKey();
}

static void SumaCinco(out int numero)
{
    numero = numero + 5;
}
```
### params
```csharp
static void SaludaPersonas(string[] nombres) { }
// Se llamaría así:
SaludaPersonas(new string[] { "Paco", "Pepe", "Toni" });
```
permite pasar cero parámetros
```csharp
static void Main(string[] args)
{
    SaludaPersonas(0);
    SaludaPersonas(25, "John", "Jane", "Tarzan");
    Console.ReadKey();
}

static void SaludaPersonas(int unParametroQueNoUso, params string[] nombres)
{
    foreach(string nombre in nombres)
        Console.WriteLine("Bo que pasa, " + nombre);
}
```
## Sobrecargar funciones

Funciones con el mismo nombre pero con parámetros diferentes
```csharp
class Matemagicas
{
    public static int Suma(int numero1, int numero2)
    {
        return Suma(numero1, numero2, 0);
    }

    public static int Suma(int numero1, int numero2, int numero3)
    {
        return Suma(numero1, numero2, numero3, 0);
    }

    public static int Suma(int numero1, int numero2, int numero3, int numero4)
    {
        return numero1 + numero2 + numero3 + numero4;
    }
}
```
## Recursividad

Los métodos pueden llamarse a sí mismos. Si dentro de un método existe la llamada a sí mismo decimos que el método es recursivo.
```csharp
        int Factorial(int fact)
        {
            if (fact > 0)
            {
                int valor = fact * Factorial(fact - 1);
                return valor;
            }
            else
                return 1;
        }
```

## Ejercicios
*  Ejercicio 10.1. Crea un programa con la siguiente estructura y crea las funciones que faltan:
```csharp
public static void Main()
{
    DecirHola("Pedro");
    DecirAdios();
} 
```

*  Ejercicio 10.2. Crea un programa con la siguiente estructura y crea la función que cuenta espacios en blanco:
```csharp
public static void Main()
{
    Console.WriteLine("La frase \"Hola, ¿cómo estás?\" contiene {0} espacios en blanco", CuentaEspacios("Hola, ¿cómo estás?") );
} 
```
*  Ejercicio 10.3. Crea una función llamada "Doblar" que calcule y devuelva el doble de un número entero que se le pasa como parámetro. Por ejemplo, Doblar(7) deberiá devolver 14.
*  Ejercicio 10.4. Modifica la función "Doblar" del ejercicio 10.3, para que devuelva void y modifique directamente el entero que se le pasa como parámetro.

***
[Siguiente - Capítulo 11: Arrays](Chapter 11)