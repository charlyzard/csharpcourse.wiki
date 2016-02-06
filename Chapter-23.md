# Genéricos
```
   public class MiArrayHacendado<T>
   {
      private T[] array;
      public MiArrayHacendado(int tamanyo)
      {
         array = new T[tamanyo + 1];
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

```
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