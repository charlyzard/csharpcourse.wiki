# Capítulo 2

## Tipos de datos

C# es un lenguaje fuertemente tipado. No se permiten violaciones de los tipos de datos, es decir, dado el valor de una variable de un tipo concreto, no se puede usar como si fuera de otro tipo distinto a menos que se haga una conversión.

Ver en la wikipedia: (https://es.wikipedia.org/wiki/C_Sharp#Tipos_de_datos)

### Tipos de datos enteros

Tipo | Equivalente BCL | Tamaño | Rango | Significado
--- | --- | --- | --- | ---
byte | System.Byte | 8-bit (1-byte) | 0 a 255 | Entero sin signo
sbyte | System.SByte | 8-bit (1-byte) | -128 a 127 | Entero con signo
short | System.Int16 | 16-bit (2-byte) | -32.768 a 32.767 | Entero corto con signo
ushort | System.UInt16 | 16-bit (2-byte) | 0 a 65.535 | Entero corto sin signo
int | System.Int32 | 32-bit (4-byte) | -2.147.483.648 a 2.147.483.647 | Entero medio con signo
uint | System.UInt32 | 32-bit (4-byte) | 0 a 4.294.967.295 | Entero medio sin signo
long | System.Int64 | 64-bit (8-byte) | -9.223.372.036.854.775.808 a 9.223.372.036.854.775.807 | Entero largo con signo
ulong | System.UInt64 | 64-bit (8-byte) | 0 a 18.446.744.073.709.551.615 | Entero largo sin signo 


## Tipos de datos flotantes

Los tipos de coma flotante pueden representar números con componentes fraccionales (con decimales). Existen dos clases de tipos de coma flotante: '''float''' y '''double'''. El tipo '''double''' es el más utilizado porque muchas funciones matemáticas de la biblioteca de clases de C# usan valores '''double'''. Quizá, el tipo de coma flotante más interesante de C# es '''decimal''', dirigido al uso de cálculos monetarios. La aritmética de coma flotante normal está sujeta a una variedad de errores de redondeo cuando se aplica a valores decimales. El tipo '''decimal''' elimina estos errores y puede representar hasta 28 lugares decimales.


Tipo | Equivalente BCL | Tamaño | Rango | Significado
--- | --- | --- | --- | ---
float | System.Single | 32-bit (4-byte) | ±1.401298E−45 a ±3.402823E+38 | Coma flotante corto
double | System.Double | 64-bit (8-byte) | ±4.94065645841246E−324 a ±1.79769313486232E+308 | Coma flotante largo
decimal | System.Decimal | 128-bit (16-byte) | −7.9228162514264337593543950335 a +7.9228162514264337593543950335 | Coma flotante monetario 

### Tipo de datos carácter

Los caracteres en C# no tienen un tamaño de 8 bits como en muchos otros lenguajes de programación, sino que usan un tamaño de 16 bits. Este tipo de dato se llama <code>char</code> y utiliza la codificación Unicode. No existen conversiones automáticas de tipo entero a <code>char</code>.

Tipo | Equivalente BCL | Tamaño | Rango | Significado
--- | --- | --- | --- | ---
char | System.Char | 16-bit (2-byte) | '\u0000' a '\uFFFF' | Carácter unicode

### Tipo de datos lógico

Para los tipos de datos lógicos no existen conversiones automáticas de tipo entero a <code>bool</code>.

Tipo | Equivalente BCL | Tamaño | Rango | Significado
--- | --- | --- | --- | ---
bool | System.Boolean | 8-bit (1-byte) | true o false | Verdadero o falso 

### Cadenas de carácteres

Ver en la wikipedia: (https://es.wikipedia.org/wiki/C_Sharp#Cadenas_de_caracteres)

### Tipos de datos personalizados

Veremos cómo crear nuestros propios tipos de datos en los capítulos sobre enumeraciones, clases y estructuras.

## Tipos-valor

Los tipos-valor son la mayoría de los tipos incorporados en el lenguaje (todos los tipos numéricos, char y bool), también los struct y los enum.

La asignación de una variable de tipo de valor a otra copia el valor completo del objeto. Esto es diferente de la asignación de variables de tipo de referencia, que copia una referencia en el objeto pero no el propio objeto.

```csharp
public struct Punto { public int X, Y; }

static void Main()
{
    Punto p1 = new Punto();
    p1.X = 7;
    Punto p2 = p1; // Al asignar se hace una copia completa
    Console.WriteLine (p1.X); // 7
    Console.WriteLine (p2.X); // 7
    p1.X = 9; // El cambio en p1.X no afecta a p2.X
    Console.WriteLine (p1.X); // 9
    Console.WriteLine (p2.X); // 7
}
```
## Tipos-referencia

Los tipos-referencia incluyen string, class, array, delegate, e interface. Cuando se asigna una variable referencia a otra, se copia la referencia al objeto pero no el objeto en sí.

```csharp
// Este ejemplo es idéntico al anterior, el único cambio es que definimos Punto como class, en vez de como struct
public class Punto { public int X, Y; }

static void Main()
{
    Punto p1 = new Punto();
    p1.X = 7;
    Punto p2 = p1; // Al asignar sólo se copia la referencia. Tanto p1 como p2 apuntan al mismo contenido
    Console.WriteLine (p1.X); // 7
    Console.WriteLine (p2.X); // 7
    p1.X = 9; // El cambio en p1.X SÍ que afecta a p2.X, ya que p1 y p2 son referencias
    Console.WriteLine (p1.X); // 9
    Console.WriteLine (p2.X); // 9
}
```

### El valor null
La palabra clave **null** es un literal que representa una referencia nula, es decir, que no apunta a ningún objeto.  **null** es el valor predeterminado de variables de tipo referencia.Los tipos de valor normales no pueden ser **null**

```csharp
Random generador = null;
int numero = generador.Next(); // Dará error porque generador no apunta a ningún objeto

// Tendríamos que hacer algo como esto antes de poder usarlo
generador = new Random();

// Tampoco podemos asignar null a un tipo-valor
int puntosdevida = null;  // ERROR
```

[Siguiente - Capítulo 3: Variables](Chapter 3)
