# Arrays
```
string[] nombres;
```

Antes de usarlo hay que instanciarlo.

```
string[] nombres = new string[2];
```




```
nombres[0] = "Chiquito de la Calzada";
```

## Iterar un array

```
using System;
using System.Collections;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] nombres = new string[2];

            nombres[0] = "Chiquito de la Calzada";
            nombres[1] = "Pepelu";

            foreach(string s in nombres)
                Console.WriteLine(s);

            Console.ReadLine();
        }
    }
}
```