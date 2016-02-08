# Operadores

[Operadores en la wikipedia](https://es.wikipedia.org/wiki/C_Sharp#Constantes)

[Operadores en detalle y precedencia](https://msdn.microsoft.com/en-us/library/6a71f45d%28v=vs.140%29.aspx)

## Operadores Primarios

Son los operadores con la prioridad más alta.

*  x.y – acceso a miembro.
```csharp
// Usamos el . para acceder a la clase Console del espacio de nombres System
// Después usamos el . para acceder al método WriteLine de la clase Console
System.Console.WriteLine("Hola");
```

*  x?.y – acceso a miembro condicional con null. Devuelve null si x es null.
```csharp
int? cantidad = clientes?[0]?.Pedidos?.Cantidad();
// es equivalente a:
int? cantidad = null;
if (clientes != null && clientes?[0] != null && clientes?[0]?.Pedidos != null)
    cantidad = clientes?[0]?.Pedidos?.Cantidad();
```
*  f(x) – llamada a función.
```csharp
// Usamos los ( ) para llamar al método WriteLine y pasarle los parámetros
System.Console.WriteLine("Hola");
```

*  a[x] – indexar objeto agregado.
```csharp
string[] nombres = new string[2];
// Usamos el [ ] para acceder al elemento en la posición 0 del array 'nombres'
nombres[0] = "Chiquito de la Calzada";
```
*  a?[x] – indexar condicional con null. Devuelve null si a es null.

*  x++ – postincremento. Devuelve el valor de x y después incrementa el valor de x.
```csharp
int i = 10;
int f = i++;
// Tras estas sentencias f = 10, i = 11
```
*  x-- – postdecremento. Devuelve el valor de x y después decrementa el valor de x.
```csharp
int i = 10;
int f = i--;
// Tras estas sentencias f = 10, i = 9
```
*  new – instanciar un tipo.
```csharp
Animal xarro = new Animal();
```

*  typeof – devuelve un objeto System.Type que representa al operando.
```csharp
System.Type tipo = typeof(int);
```
*  checked – habilita la comprobación de overflow para operaciones con enteros.
```csharp
int diez = 10;
int i2 = 2147483647 + ten; // el resultado es mayor que el valor máximo posible para un int
// La siguiente línea muestra -2,147,483,639 como la suma de 2,147,483,647 y 10.
// Se ha producido un desbordamiento (overflow)
Console.WriteLine(i2);

// Si hubieramos hecho
int i2 = checked (2147483647 + ten);
// el programa lanzaría una excepción OverflowException
```
*  unchecked – deshabilita la comprobación de overflow para operaciones con enteros. Es la configuración por defecto del compilador

*  default(T) – devuelve el valor por defecto de T, null para tipos por referencia, cero para tipos numéricos, y miembros llenos de cero/null en los miembros de las estructuras.
```csharp
int numero = default(int);  // numero valdrá 0
```
*  delegate – declara y devuelve una instancia de delegado.

*  sizeof – devuelve el tamaño en bytes del tipo del operando.
```csharp
int tamanyoDeUnInt = sizeof(int);
// Valdrá 4, ya que un int ocupa 4 bytes
```
*  -> – dereferencia de puntero combinada con acceso a miembro.

## Operadores unarios

Tienen menos prioridad que la sección anterior y más que la siguiente.

*  +x – devuelve el valor de x.
```csharp
int x = 10;
int y = +x;
// y valdrá 10 (lo mismo que x)
```

*  -x – negación numérica.
```csharp
int x = 10;
int y = -x;
// y valdrá -10
```
*  !x – negación lógica.
```csharp
bool y = !false;
// y valdrá true
```

*  ~x – complemento de bit. Invierte todos los bits de un número

*  ++x – preincremento. Devuelve el valor de x después de incrementarlo
```csharp
int x = 10;
int y = ++x;
// tanto y como x valdrán 11
```

*  --x – predecremento. Devuelve el valor de x después de decrementarlo
```csharp
int x = 10;
int y = --x;
// tanto y como x valdrán 9
```

*  (T)x – conversión de tipos.
```csharp
double x = 1234.7;
int a;
a = (int)x; // Convertimos el double en int (perdiendo los decimales por el camino)
```
*  Await – espera a una Task.

*  &x – dirección de.

*  *x – derreferencia.

## Operadores multiplicativos

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente.

*  x * y – multiplicación

*  x / y – división. Si los operandos son enteros, el resultado se trunca hacia 0

*  x % y – módulo. Es el resto de la división entera

## Operatores aditivos

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente.

*  x + y – suma

*  x – y – resta

## Operadores de desplazamiento

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente.

*  x << y – desplaza los bits de x, y posiciones hacia la izquierda, rellenando con ceros la parte derecha.

*  x >> y – desplaza los bits de x, y posiciones hacia la derecha. Si x es int o long, los bits de la izquierda se rellenan con el bit de signo. Si x es uint o ulong, los bits de la izquierda se rellenan con ceros.

## Operadores relacionales y de comprobación de tipos

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x < y – menor que (true si x es menor que y).

*  x > y – mayor que (true si x es mayor que y).

*  x <= y – menor o igual que.

*  x >= y – mayor o igual que.

*  x Is y – compatibilidad de tipos. Devuelve true si x puede ser convertido en el tipo de la derecha.

*  x As y – conversión de tipos. Devuelve x convertido en el tipo que se indica en y, pero devuelve null dónde (y)x devolvería una excepción.


## Operadores de igualdad

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x == y – igualdad. Por defecto, para tipos de referencia distintos a string string, devuelve si las referencias son iguales (test de identidad). Sin embargo, los tipos pueden sobrecargar ==, así que si quieres hacer un test de identidad, es mejor usar el método ReferenceEquals del objeto.

*  x != y – distintos. Ver la explicación de ==. Si un tipo sobrecarga el operador ==, entonces está obligado a sobrecargar también !=.

## Operador AND lógico

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x & y – AND lógico a nivel de bits. Suele usarse con tipos enteros y enums.



## Operador XOR lógico

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x ^ y – XOR lógico a nivel de bits. Suele usarse con tipos enteros y enums.




## Operador OR lógico

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x | y – OR lógico a nivel de bits. Suele usarse con tipos enteros y enums.



## Operador AND condicional

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x && y – AND lógico. Si el primer operando es false, C# no evaluará el segundo operando.





## Conditional OR Operator

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x || y – OR lógico. Si el primer operando es true, C# no evaluará el segundo operando.



## Operador de fusión con null

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x ?? y – devuelve x si es distinto de null; si x es null, entonces devuelve y.




## Operador condicional

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  t ? x : y – si la condición t es true, entonces evalúa y devuelve x; si t es false, evalúa y devuelve y.


```
condicion ? primera_expresion : segunda_expresion;
```
Este código:
```csharp
int numero = 345;
bool esPar = ((numero % 2) == 0) ? true : false;
```

es equivalente a:
```csharp
int numero = 345;
bool esPar;
if ((numero % 2) == 0)
     esPar = true
else
     esPar = false
```


## Operadores de asignación y Lambda

Tienen menos prioridad que los de la sección anterior y más que los de la siguiente

*  x = y – asignación. Asigna a x el valor de y.

*  x += y – suma y asignación. Suma los valores de x e y, después almacena el resultado en x, y devuelve el nuevo valor. Si x es un evento, y debe ser una función apropiada que C# añade como gestor de eventos.

*  x -= y – resta y asignación. Resta los valores de x e y, después almacena el resultado en x, y devuelve el nuevo valor. Si x es un evento, y debe ser una función apropiada que C# quita de la lista de gestores de eventos.

*  x *= y – multiplicación y asignación. Multiplica los valores de x e y, después almacena el resultado en x, y devuelve el nuevo valor.

*  x /= y – división y asignación. Divide los valores de x e y, después almacena el resultado en x, y devuelve el nuevo valor.

*  x %= y – modulo y asignación. Obtiene el resto de la división entre x e y, después almacena el resultado en x, y devuelve el nuevo valor.

*  x &= y – AND y asignación. Hace un AND entre los valores de x e y, después almacena el resultado en x, y devuelve el nuevo valor.

*  x |= y – OR y asignación. Hace un OR entre los valores de x e y, después almacena el resultado en x, y devuelve el nuevo valor.

*  x ^= y – XOR y asignación. Hace un XOR entre los valores de x e y, después almacena el resultado en x, y devuelve el nuevo valor.

*  x <<= y – desplazamiento a la izquierda y asignación. Desplaza los bits de x hacia la izquierda y posiciones, almacena el resultado en x, y devuelve el nuevo valor.

*  x >>= y – desplazamiento a la derecha y asignación. Desplaza los bits de x hacia la derecha y posiciones, almacena el resultado en x, y devuelve el nuevo valor.

*  => – declaración lambda.

## Ejercicios

*  Ejercicio 6.1: Escribe un programa que genere la siguiente salida (calculando los valores, evidentemente):
```
valor de x         valor de y     expresión                resultado
10                 5              x=y+3                    x=8
10                 5              x=y-2                    x=3
10                 5              x=y*5                    x=25
10                 5              x=x/y                    x=2
10                 5              x=x%y                    x=0
```

*  Ejercicio 6.2: Escribe un programa que genere la siguiente salida (calculando los valores, evidentemente):
```
valor de x         valor de y     expresión                resultado
10                 5              x+=y                     x=15
10                 5              x-=y-2                   x=7
10                 5              x*=y*5                   x=250        
10                 5              x/=x/y                   x=5
10                 5              x%=y                     x=0
```

*  Ejercicio 6.3: Escribe código que pregunte al usuario un número entero, lo almacene en una variable llamada a y posteriormente imprima información de este tipo:
```
El valor de a es 10.
El valor de ++a es 11.
El valor de a es 11.
El valor de a++ es 11.
El valor de a es 12.
El valor de --a es 11.
El valor de a es 11.
El valor de a-- es 11.
El valor de a es 10.
```

*  Ejercicio 6.4: Escribe código que imprima el resultado de las siguientes operaciones:
```
-1 + 3 * 5
(24+5) % 7
15 + -4*6 / 11
2 + 10 / 6 * 1 - 7 % 2 
```
*  Ejercicio 6.5: Escribe un programa que pregunte un número al usuario e imprima la tabla de multiplicar de ese número:
```
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
...
5 x 10 = 50 
```
*  Ejercicio 6.6: Escribe un programa que pregunte al usuario cuatro números y luego imprima la media (la suma de los 4 números dividida por 4)

*  Ejercicio 6.7: Escribe un programa que pregunte al usuario un dígito e imprima con ese número un dibujo como este:
```
33333
3   3
3   3
3   3
33333
```
*  Ejercicio 6.8: Escribe un programa que le pregunte al usuario 3 letras, las almacene en variables 'char' y luego las imprima por la pantalla en orden inverso a como se introdujeron. Para convertir a 'char' el string que devuelve ReadLine, podemos usar el método 'char.Parse' (igual que usábamos 'int.Parse' en otros ejemplos) o el método 'Convert.ToChar' (también hay un método 'Convert.ToInt32' que hace prácticamente lo mismo que 'int.Parse').

*  Ejercicio 6.9: Escribe un programa que pregunte al usuario por la altura y la anchura de un rectángulo. Almacenar estos dos números en variables de tipo 'double'. Para convertir un string en double podemos usar 'double.Parse' o 'Convert.ToDouble'. Una vez con estos datos tendremos que imprimir por pantalla:
```
1. El área del rectángulo (altura x anchura)
2. El perímetro del rectángulo (la suma de los cuatro lados)
3. La diagonal (es la raiz cuadrada de la suma de los catetos (anchura y altura) al cuadrado). La raíz cuadrada de un número x se puede calcular con el método 'Math.Sqrt(x)'
```

***
[Siguiente - Capítulo 7: If-else](Chapter 7)
