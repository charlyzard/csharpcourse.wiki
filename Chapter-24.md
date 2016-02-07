# Delegados
Un delegado es un objeto que sabe como llamar a un método.
```
delegate int Operacion (int x);
```
Operacion es compatible con cualquier método que acepte un int como parámetro y devuelva también un int. Por ejemplo con el método Cuadrado:
```
static int Cuadrado (int x) {
    return x * x;
}
```
Ejemplo de invocación:
```
Operacion t = Cuadrado;

// ahora podemos usarlo así:
int resultado = t(3); // resultado sería igual a 9
```
Podemos crear métodos que acepten un delegado como parámetro:
```
public static void Transformar (int[] valores, Operacion t)
{
    for (int i = 0; i < valores.Length; i++)
    valores[i] = t (valores[i]);
}
```
## Delegados multicast
Las variables de delegados tienen la capacicad de hacer multicast. Esto significa que no sólo pueden referenciar un sólo método, si no que también pueden referenciar varios métodos. De esta forma cuando llamemos al delegado, todos los métodos referenciados serán llamados en orden.
```
delegate void UnDelegado ();

UnDelegado d = MetodoCualquiera1;
d += MetodoCualquiera2;
d += MetodoCualquiera3;

// Al llamar al delegado, primero se llamara a MetodoCualquiera1,  después a MetodoCualquiera2 y por último a MetodoCualquiera3
d();
```