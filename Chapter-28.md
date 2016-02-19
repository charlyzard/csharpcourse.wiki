## Ficheros

Para un uso básico podemos usar la clase estática File que se haya en el espacio de nombres:
```csharp
using System.IO;
```
## Metodo string File.ReadAllText (string nombreDelFichero)
Devuelve un string con el contenido del fichero de texto cuya ruta le pasamos en el parámetro.
```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
	string contenido = File.ReadAllText("C:\\mitexto.txt");
	Console.WriteLine(contenido);
    }
}
```

## Metodo string[] File.ReadAllLines (string nombreDelFichero)
Devuelve un array de strings con el contenido del fichero de texto cuya ruta le pasamos en el parámetro. Cada una de las strings del array será una línea de texto del fichero
```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
	string[] contenido = File.ReadAllLines("C:\\mitexto.txt");
	foreach (string linea in contenido)
            Console.WriteLine(linea);
    }
}
```
## Método File.WriteAllLines(string nombreDelArchivo, string[] lineas);
Escribe en el fichero cuya ruta le indicamos en el primer parámetro todas las líneas de texto que se le pasan en el segundo. Este método machaca cualquier contenido anterior del fichero.
```csharp
using System.IO;

class Program
{
    static void Main()
    {
        // Escribimos un array de strings a un archivo
        string[] stringArray = new string[]
        {
        "gato",
        "perro",
        "rana"
        };
        File.WriteAllLines("miarchivo.txt", stringArray);
    }
}
```

## Método File.WriteAllText(string nombreDelArchivo, string texto);
Escribe en el fichero cuya ruta le indicamos en el primer parámetro la línea de texto que se le pasa en el segundo. . Este método machaca cualquier contenido anterior del fichero.
```csharp
using System.IO;

class Program
{
    static void Main()
    {
        // Escribimos un string a un archivo
        File.WriteAllText("C:\\tesoro.txt", "El tesoro está en Isla Tortuga");
    }
}
```
## Método File.AppendAllLines(string nombreDelArchivo, string[] lineas);
Similar a File.WriteAllLines pero, en vez de machacar el contenido del fichero, añade las líneas indicadas al final del mismo.
## Método File.AppendAllText(string nombreDelArchivo, string texto);
Similar a File.WriteAllText pero, en vez de machacar el contenido del fichero, añade el texto indicado al final del mismo.

## Documentación completa de la clase
La clase File contiene mucha más funcionalidad. La podemos ver aquí: [Clase File](https://msdn.microsoft.com/es-es/library/system.io.file%28v=vs.110%29.aspx)

## Uso avanzado de ficheros
Para un uso más avanzado de ficheros podemos usar las siguientes clases:

* Las clases adaptadoras StreamReader, StreamWriter, BinaryReader, BinaryWriter, XmlReadery y XmlWriter
* Las clases decoradoras DeflateStream, GZipStream, CryptoStreamy y BufferedStream
* Las clases de más bajo nivel FileStream, IsolatedStorageStream, MemoryStream y NetworkStream