# Listas

La clase genérica **List\<T\>** representa una lista de objetos del mismo tipo que pueden ser accedidos por un índice. Son muy parecidos a los arrays pero aportan más flexibilidad (su tamaño puede cambiar).

## Crear una lista
```csharp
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

## Método AddRange(IEnumerable<T> collection)
Agrega los elementos de la colección especificada al final de la lista. El ejemplo típico es añadir un array a una lista:
```csharp
List<int> numeros = new List<int>();
int[] array = new int[] { 1, 2, 3 };
numeros.AddRange(array);
```
```