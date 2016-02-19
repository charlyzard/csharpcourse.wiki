## Ficheros

Para un uso básico podemos usar la clase estática File que se haya en el espacio de nombres:
```csharp
using System.IO;
```
## Metodo File.ReadAllText (string nombreDelFichero)
Devuelve un string con el contenido del fichero de texto cuya ruta le pasamos en el parámetro
```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
	string file = File.ReadAllText("C:\\mitexto.txt");
	Console.WriteLine(file);
    }
}
```