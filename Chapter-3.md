# Capítulo 3

## Variables

Ver en la wikipedia: [Variables](https://es.wikipedia.org/wiki/C_Sharp#Variables)

Una variable es simplemente un pedazo de memoria al que le asignamos un nombre. Una variable representa un valor numérico o de cadena o un objeto de una clase. El valor que la variable almacena puede cambiar, pero el nombre sigue siendo el mismo. En C# las variables tienen 4 atributos:

1. visibilidad - Indica quién puede acceder a la variable. Lo veremos en el capítulo [Capítulo 15: Visibilidad](Chapter 15)
2. tipo - Puede ser un tipo de los vistos en el [Capítulo 2: Tipos de datos](Chapter 2) o un tipo de datos personalizados. 
3. nombre - Puede contener números, letras y el subrayado. Siempre debe comenzar por letra o subrayado.
4. valor - Opcionalmente podemos asignar un valor a la variable cuando la creamos.

Se declaran de esta forma:

```
[<visibilidad>] <tipo de datos> <nombre> [= <valor>]; 
```

Ejemplos:
```csharp
// Reserva un hueco de 4 bytes en la memoria en el que podremos almacenar números enteros.
// A este hueco le llamaremos puntosdevida. Además guarda el valor 80 en dicho hueco
int puntosdevida = 80;  

// Reserva un hueco de 4 bytes en la memoria en el que podremos almacenar números decimales.
// A este hueco le llamaremos gravedad. Además guarda el valor 9.8 en dicho hueco
float gravedad = 9.8f;  

// Reserva un hueco en la memoria en el que podremos almacenar un valor booleano (verdadero o falso).
// A este hueco le llamaremos haceCalor. Además guarda el valor false en dicho hueco
public bool haceCalor = false;  

// Reserva un hueco en la memoria en el que podremos almacenar una cadena de texto.
// A este hueco le llamaremos nombreDelPersonaje. Además guarda el valor "Shepard" en dicho hueco
private string nombreDelPersonaje = "Shepard";  

// Podemos declarar variables sin asignarles un valor inicial
int municion;  

// y más tarde podemos asignarle un valor
municion = 20;  

// El método Console.WriteLine() imprime cadenas de texto por la salida estándar
Console.WriteLine("Dime tu nombre: ");

// El método Console.ReadLine() lee cadenas de texto de la entrada estándar
// Nos devuelve un string que podemos almacenar en una variable
string nombre = Console.ReadLine();
```
## Convertir otros tipos a cadena de texto (string)
En C# todos los objetos tienen un método llamado ToString(), que devuelve una representación en cadena de texto del valor del objeto
```csharp
// Creamos una variable int llamada numero y le asignamos el valor numérico 100
int numero = 100;

// Esta línea nos da error, ya que numero es de tipo int y texto es un string
// No podemos asignarlo directamente
string texto = numero; // ERROR

// Para convertir a texto usamos el método ToString()
// En este caso el valor numero.ToString() devuelve el valor "100" (que es un string y si que podemos asignarlo a texto)
string texto = numero.ToString();
```

***

```csharp
// En ocasiones el compilador llama al método ToString() automáticamente para facilitarnos la vida
// Por ejemplo, en estas líneas:
int numero = 666;
Console.WriteLine("El número de la bestia es : " + numero);

// Lo que el compilador está haciendo es esto:
Console.WriteLine("El número de la bestia es : " + numero.ToString());
```
## Convertir desde cadena de texto (string) a otros tipos
A veces necesitamos hacer la operación contraria, convertir un texto en otro tipo de variable
```csharp
// Creamos una variable string llamada texto y le asignamos el valor "100" (es un texto, no un valor numérico)
string texto = "100";

// Esta línea nos da error, ya que numero es de tipo int y texto es un string
// No podemos asignarlo directamente
int numero = texto; // ERROR
```
Existen varias formas de hacer la conversión. A continuación veremos dos de ellas:

### Usando el método Parse
Los tipos básicos tienen un metodo llamado Parse que acepta un string como parámetro y lo convierte al tipo desde el que se hace la llamada
```csharp
int miNumero = int.Parse("239453");

float miDecimal = float.Parse("32123,343");

bool miVerdaderoOFalso = bool.Parse("false");
```

### Usando la clase Convert
La clase estática Convert nos ofrece la misma funcionalidad. Tiene distintos métodos que permiten convertir strings a diferentes tipos básicos.
```csharp
int miNumero = Convert.ToInt32("239453");

float miDecimal = Convert.ToSingle("32123,343");

bool miVerdaderoOFalso = Convert.ToBoolean("false");
```

## Tres formas de imprimir variables
```csharp
string nombre = "Antonio";
string primerApellido = "García";
string segundoApellido = "López";

// Las tres sentencias siguientes imprimen el mismo resultado:

// Esta usa la suma (+) de strings. La suma de dos strings devuelve un string que es la concatenación de los operandos
// Por ejemplo:  "hola" + "que ase"         ->  da como resultado el string "holaque ase"
Console.WriteLine("Nombre: " + nombre + " " + primerApellido + " " + segundoApellido);

// En este ejemplo:
// {0} hace referencia al primer parámetro detrás de la cadena de texto (en este caso nombre)
//     El valor de nombre será convertido en string y colocado en la posición que indica el {0}
// {1} hace referencia al segundo parámetro detrás de la cadena de texto (en este caso primerApellido)
// {2} hace referencia al tercer parámetro detrás de la cadena de texto (en este caso segundoApellido)
Console.WriteLine("Nombre: {0} {1} {2}", nombre, primerApellido, segundoApellido);

// Esta forma es nueva en C# versión 6
// Fijarse en el signo $ antes de la cadena
Console.WriteLine($"Nombre: {nombre} {primerApellido} {segundoApellido}");
```

### Ejemplos

```csharp
using System;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            string nombre = "Antonio";
            string apellido = "García";

            Console.WriteLine("Nombre: " + nombre + " " + apellido);

            Console.WriteLine("Introduzca un nombre de pila:");
            nombre = Console.ReadLine();

            Console.WriteLine("Nuevo nombre: " + nombre + " " + apellido);

            Console.ReadLine();
        }
    }
}
```

***

```csharp
int numero1, numero2;

Console.WriteLine("Por favor, introduzca un número:");
numero1 = int.Parse(Console.ReadLine());

Console.WriteLine("Gracias. Otro más:");
numero2 = int.Parse(Console.ReadLine());

Console.WriteLine("La suma de los dos números: " + (numero1 + numero2));

Console.ReadLine();
```

## Imprimir con formato

```csharp
// Imprimir : "n n n n" usando {0}
char letra = 'n'
Console.WriteLine("{0} {0} {0} {0}", letra);

string nombre = "Pepito";
int edad = 36;
string colordepelo = "castaño";
Console.WriteLine("Hola {0}. Tienes {1} años y tu pelo es {2}", nombre, edad, colordepelo);
````
Ver en detalle [formatos](https://msdn.microsoft.com/es-es/library/0c899ak8%28v=vs.110%29.aspx)

## Ejercicios

*  Ejercicio 3.1: Escribe código en C# que declare una variable que almacene la edad de una persona. Después haz que el programa la muestre por la pantalla de esta forma:
```
Tienes 20 años.
```
*  Ejercicio 3.2: Escribe código en C# que muestre por la pantalla el siguiente patrón de asteriscos:
```
*****
*****
*****
*****
*****
```

*  Ejercicio 3.3: Haz un programa que declare dos variables numéricas, una entera (int) y otra flotante (float), además de una cadena de caracteres (string) y que les asigne los valores: 10, 12.5, y "Programación en C#" respectivamente. Después muestra sus valores por la pantalla.

*  Ejercicio 3.4: Haz un programa que le pregunte al usuario su nombre y después lo muestre por la pantalla de esta forma:
```
Hola Pepito! Me encanta tu nombre.
```

***
[Siguiente - Capítulo 4: Constantes](Chapter 4)