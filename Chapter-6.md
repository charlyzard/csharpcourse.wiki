# Operadores

[Operadores en la wikipedia](https://es.wikipedia.org/wiki/C_Sharp#Constantes)

[Operadores en detalle y precedencia](https://msdn.microsoft.com/en-us/library/6a71f45d%28v=vs.140%29.aspx)

## Operador condicional
```
condicion ? primera_expresion : segunda_expresion;
```
Este código:
```
int numero = 345;
bool esPar = ((numero % 2) == 0) ? true : false;
```

es equivalente a:
```
int numero = 345;
bool esPar;
if ((numero % 2) == 0)
     esPar = true
else
     esPar = false
```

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
