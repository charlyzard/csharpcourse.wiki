# Números aleatorios

Podemos usar la clase **Random** para generar números pseudoaleatorios.
```csharp
Random miGenerador = new Random();

int miNumeroAleatorio = miGenerador.Next();
```

## Método Next()
Devuelve un número entero no negativo
```csharp
Random alazar = new Random();

// Imprime un número int entre 0 y el valor máximo (MaxInt) 2.147.483.647
Console.WriteLine(alazar.Next());
```

## Método Next(int maximo)
Devuelve un número entero entre 0 y maximo. Nota: el valor maximo no estará incluido entre los resultados posibles
```csharp
Random alazar = new Random();

// Imprime un número int entre 0 y 9 (el 10 no está incluido)
Console.WriteLine(alazar.Next(10));
```

## Método Next(int minimo, int maximo)
Devuelve un número entero entre minimo y maximo. Nota: el valor maximo no estará incluido entre los resultados posibles
```csharp
Random alazar = new Random();

// Imprime un número int entre 10 y 24 (el 25 no está incluido)
Console.WriteLine(alazar.Next(10, 25));
```

## Método NextDouble()
Devuelve un número  double entre 0.0 y 1.0
```csharp
Random alazar = new Random();

// Imprime un número double entre 0.0 y 1.0
Console.WriteLine(alazar.NextDouble());
```

***

[Siguiente - Capítulo 26: Listas](Chapter 26)