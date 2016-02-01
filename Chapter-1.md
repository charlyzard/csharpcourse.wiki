# Capítulo 1

## Hello World!

```
using System;
using System.Collections.Generic;
using System.Text;
namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, world!");
            Console.ReadLine();
        }
    }
}
```

## Explicación

### Palabras clave: using
**using** es una palabra clave que importa un espacio de nombres. Las palabras clave son propias de cada lenguaje y no pueden usarse para nombrar a nuestras creaciones.
```
using System;
using System.Collections.Generic;
using System.Text;
```
### Espacios de nombres
Un espacio de nombres es una colección de clases. Nos permiten usar funcionalidad creada por otras personas.
```
namespace ConsoleApplication1
```

### Todo son clases
```
class Program
```
### El código en sí
```
static void Main(string[] args)
```
* static indica que no hace falta instanciar la clase para usar el método
* void indica que el método no devuelve ningún valor
* Main es el nombre del método. Es el punto de entrada a nuestra aplicación y el primer código que se ejecutará.
* args contendrá los parámetros que se hayan pasado al programa