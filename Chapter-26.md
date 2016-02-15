# Listas

La clase genérica **List\<T\>** representa una lista de objetos del mismo tipo que pueden ser accedidos por un índice. Son muy parecidos a los arrays pero aportan más flexibilidad (su tamaño puede cambiar).

## Crear una lista
```csharp
// Hay que importar este espacio de nombres para poder usar las listas
using System.Collections.Generic;

List<int> listaDeEnteros = new List<int>();

List<string> listaDeTextos = new List<string>();

List<char> listaDeLetras = new List<char>();
```

## Método Add(T)
Nos permite añadir nuevos elementos a la lista:
```csharp
int numero = 345;
listaDeEnteros.Add(numero);

listaDeLetras.Add('f');

listaDeTextos.Add("Hola");
string texto = Console.ReadLine();
listaDeTextos.Add(texto);
```

## Propiedad Count
Nos indica el número de elementos que hay en la lista
```csharp
List<string> frutas = new List<string>();
// añadimos frutas
frutas.Add("manzana");
frutas.Add("plátano");
frutas.Add("naranja");

Console.WriteLine(frutas.Count); // devolvería 3
```

## Método AddRange(IEnumerable\<T\> coleccion)
Agrega los elementos de la colección especificada al final de la lista. El ejemplo típico es añadir un array a una lista:
```csharp
List<int> numeros = new List<int>();
int[] array = new int[] { 1, 2, 3 };
numeros.AddRange(array);
```

## Método Remove(T elemento)
Quita de la lista la primera ocurrencia del objeto específico que se le pasa como parámetro.
```csharp
List<string> frutas = new List<string>();
// añadimos frutas
frutas.Add("manzana");
frutas.Add("plátano");
frutas.Add("naranja");
frutas.Add("plátano");

// ahora quitamos el plátano
frutas.Remove("plátano"); // esta línea quitaría el primero de los plátanos
Console.WriteLine(frutas.Count); // devolvería 3
```

## Método RemoveAt(int posicion)
Elimina el elemento situado en la posición que le indiquemos. Recordar que el primero está en la posición 0.
```csharp
List<string> frutas = new List<string>();
// añadimos frutas
frutas.Add("manzana");
frutas.Add("plátano");
frutas.Add("naranja");
frutas.Add("plátano");

// ahora quitamos la naranja
frutas.RemoveAt(2); // esta línea quitaría la naranja
```

## Método AddRange(IEnumerable\<T\> coleccion)
Añade la colección indicada al final de la lista. Suele usarse para concatenar dos listas:
```csharp
List<string> comida = new List<string>();
comida.Add("manzana");
comida.Add("plátano");

List<string> verduras = new List<string>();
vegetables.Add("lechuga");
vegetables.Add("zanahoria");

comida.AddRange(verduras);  // Añadimos verduras al final de la lista comidas
Console.WriteLine(comida.Count);  // Ahora tendrá 4 elementos
```

## Documentación completa de la clase List\<T\>
Podemos ver la referencia oficial [List\<T\>](https://msdn.microsoft.com/es-es/library/6sh2ey19%28v=vs.110%29.aspx)