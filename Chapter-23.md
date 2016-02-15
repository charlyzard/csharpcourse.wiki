# Genéricos
Los genéricos permiten retrasar la especificación del tipo de datos de los elementos en una clase o método, hasta que sean usador en el programa. En otras palabras, los genéricos nos permiten escribir clases o métodos que pueden funcionar con cualquier tipo de datos.
## Clase genérica
```csharp
   public class MiArrayHacendado<T>
   {
      private T[] array;
      public MiArrayHacendado(int tamanyo)
      {
         array = new T[tamanyo];
      }
      
      public T obtenElemento(int indice)
      {
         return array[indice];
      }
      
      public void fijaElemento(int indice, T valor)
      {
         array[indice] = valor;
      }
   }
```
Ejemplo de uso:
```csharp
         //declaramos un array de int
         MiArrayHacendado<int> intArray = new MiArrayHacendado<int>(5);
         
         //fijamos los valores
         for (int c = 0; c < 5; c++)
         {
            intArray.fijaElemento(c, c*5);
         }
         
         //recuperamos los valores
         for (int c = 0; c < 5; c++)
         {
            Console.Write(intArray.obtenElemento(c) + " ");
         }
         
         Console.WriteLine();
         
         //declaramos un array de char
         MiArrayHacendado<char> charArray = new MiArrayHacendado<char>(5);
         
         //le damos valores
         for (int c = 0; c < 5; c++)
         {
            charArray.fijaElemento(c, (char)(c+97));
         }
         
         //recuperamos los valores
         for (int c = 0; c< 5; c++)
         {
            Console.Write(charArray.obtenElemento(c) + " ");
         }
         Console.WriteLine();
         
         Console.ReadKey();
```
## Método genérico

```csharp
      static void Intercambiar<T>(ref T elemento1, ref T elemento2)
      {
         T temp;
         temp = elemento1;
         elemento1 = elemento2;
         elemento2 = temp;
      }

      Perro scooby = new Perro();
      Perro scotty = new Perro();

      Intercambiar<Perro>(ref scooby, ref scotty);
```


***
[Siguiente - Capítulo 24: Delegados](Chapter 24)