# Capítulo 1

## Descargar Visual Studio Community 2015

Para seguir el curso es necesario Visual Studio Community 2015 o MonoDevelop. La descarga:

[Descargar Visual Studio Community 2015](https://download.microsoft.com/download/3/3/A/33A5E2EF-2846-4769-AA2D-AF3B23A51F65/vs_community.exe)

[Descargar MonoDevelop](http://www.monodevelop.com/download/)

## Crear un nuevo proyecto en Visual Studio
Pinchamos en Archivo - Nuevo - Proyecto...
![](https://github.com/charlyzard/csharpcourse/blob/master/images/1nuevoproyecto.png)

Elegimos "Visual C#" y "Aplicación de consola". También debemos elegir una carpeta pra el proyecto y un nombre:
![](https://github.com/charlyzard/csharpcourse/blob/master/images/2nuevoproyecto2.png)

Nos aparecerá el fichero Program.cs listo para empezar a meter código:
![](https://github.com/charlyzard/csharpcourse/blob/master/images/3nuevoproyecto3.png)

## Hola mundo!

```csharp
using System;
using System.Collections.Generic;
using System.Text;
namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            // Este programa muestra por la pantalla "Hola mundo!"

            Console.WriteLine("Hola mundo!");
            Console.ReadLine();
        }
    }
}
```

## Explicación

### Palabras clave: using
**using** es una palabra clave que importa un espacio de nombres. Las palabras clave son propias de cada lenguaje y no pueden usarse para nombrar a nuestras creaciones.
```csharp
using System;
using System.Collections.Generic;
using System.Text;
```
### Espacios de nombres
Un espacio de nombres es una colección de clases. Nos permiten usar funcionalidad creada por otras personas.
```csharp
namespace ConsoleApplication1
```
suelen tener esta forma:
```
<Empresa>.(<Producto>|<Tecnologia>)[.<Caracteristica>]
Ejemplos:
Fabrikam.Math
Litware.Security
Microsoft.Media
Microsoft.Media.Design

```

### Todo son clases
Todo nuestro código debe pertenecer a una clase. En este caso el entorno nos ha creado automáticamente una clase que se llama Program
```csharp
class Program
```
Las clases se verán en el [Capítulo 12: Clases](Chapter 12) y sucesivos.

### El código en sí
```csharp
static void Main(string[] args)
```
* static indica que no hace falta instanciar la clase para usar el método. Lo veremos en el [Capítulo 16: Miembros estáticos](Chapter 16)
* void indica que el método no devuelve ningún valor. Lo veremos en el [Capítulo 10: Métodos](Chapter 10)
* Main es el nombre del método. Es el punto de entrada a nuestra aplicación y el primer código que se ejecutará.
* args contendrá los parámetros que se hayan pasado al programa

## Sentencias
Un programa en C# está formado por 'sentencias' que se ejecutan una tras otra. Las sentencias terminan con el signo ;
```csharp
Console.WriteLine("Hola mundo!");
```
La sentencia anterior imprime cadenas de texto por la salida estándar. Esta sentencia llama al método WriteLine de la clase estática Console, pasándole una cadena de texto como parámetro.

***
```csharp
Console.ReadLine();
```
Lee una línea de la entrada estándar. En este ejemplo sirve para pausar el programa hasta que se pulse Intro

## Bloque de sentencias
Es un bloque de sentencias simples, delimitadas por { }
```csharp
// Esto es un bloque de sentencias que contiene dos sentencias simples y otro bloque de sentencias interno
{
    Console.WriteLine("Hola mundo!");
    Console.ReadLine();

    // Esto es un bloque de sentencias anidado dentro de otro
    {
         Console.WriteLine("Hola mundo desde el bloque interno!");
         Console.ReadLine();
    }
}
```

## Comentarios

Los comentarios nos ayudan a entender mejor el código. No hacen nada de por sí, pero son muy recomendables ya que a veces cuesta ver que hace una parte concreta de código, especialmente si ha sido programado por otra persona o incluso por nosotros mismos en el pasado.

```csharp
// bla, bla, bla
```
```csharp
/* bla, bla, bla
bla, bla, bla
bla, bla, bla
bla, bla, bla
bla, bla, bla */
```

## Compilación
El compilador de C# convierte el código fuente que especificamos en nuestros ficheros .cs en un ensamblado. 
Hay dos tipos de ensamblados:

1. Aplicación - Contiene un método Main y es ejecutable. En Windows tendrá la extensión .exe
2. Librería (biblioteca) - Es similar a una aplicación pero sin método de entrada Main. Sirve para crear paquetes de código que puedan ser referenciados en nuestra aplicación o en otras. En Windows tendrá la extensión .dll

### Compilar desde la línea de comandos
Tras instalar el entorno de desarrollo tendremos disponible el programa csc.exe (C Sharp Compiler). Este programa nos permite compilar nuestros archivos .cs de esta forma:
```
csc HolaMundo.cs
```
este comando compilaría nuestro fichero HolaMundo.cs en un ejecutable llamado HolaMundo.exe

Si quisieramos crear una librería (dll) en vez de un ejecutable:
```
csc /target:library HolaMundo.cs
```

***
[Siguiente - Capítulo 2: Tipos de datos](Chapter 2)