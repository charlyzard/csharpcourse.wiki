# Delegados
Un delegado es un objeto que sabe como llamar a un método.
```csharp
delegate int Operacion (int x);
```
Operacion es compatible con cualquier método que acepte un int como parámetro y devuelva también un int. Por ejemplo con el método Cuadrado:
```csharp
static int Cuadrado (int x) {
    return x * x;
}
```
Ejemplo de invocación:
```csharp
Operacion t = Cuadrado;

// ahora podemos usarlo así:
int resultado = t(3); // resultado sería igual a 9
```
Podemos crear métodos que acepten un delegado como parámetro:
```csharp
public static void Transformar (int[] valores, Operacion t)
{
    for (int i = 0; i < valores.Length; i++)
    valores[i] = t (valores[i]);
}
```
## Delegados multicast
Las variables de delegados tienen la capacicad de hacer multicast. Esto significa que no sólo pueden referenciar un sólo método, si no que también pueden referenciar varios métodos. De esta forma cuando llamemos al delegado, todos los métodos referenciados serán llamados en orden.
```csharp
delegate void UnDelegado ();

UnDelegado d = MetodoCualquiera1;
d += MetodoCualquiera2;
d += MetodoCualquiera3;

// Al llamar al delegado, primero se llamara a MetodoCualquiera1,  después a MetodoCualquiera2 y por último a MetodoCualquiera3
d();
```
## Eventos
Son un tipo especial de delegados que expone sólamente un subconjunto de la funcionalidad necesaria para un modelo de emisor -> suscriptores:
* emisor - es un tipo que contiene un campo delegado. El emisor elige cuando emitir llamando al delegado
* suscriptor - son los receptores del mensaje del emisor. Deciden cuando empezar o dejar de escuchar usando += o -= sobre el delegado del emisor
```csharp

        // Definimos el delegado
        public delegate void GestorDePrecioCambiado (decimal precioAntiguo, decimal precioNuevo);

        public class AccionBursatil
        {
            string empresa;
            decimal precio;
            public AccionBursatil(string empresa) { this.empresa = empresa; }
            public event GestorDePrecioCambiado PrecioHaCambiado;
            public decimal Precio
            {
                get { return precio; }
                set
                {
                    if (precio == value) return; // Si el precio no ha cambiado, salimos
                    decimal precioAntiguo = precio;
                    precio = value;
                    if (PrecioHaCambiado != null) // Si hay alguien a la escucha
                        PrecioHaCambiado(precioAntiguo, precio); // disparamos el evento.
                }
            }
        }
```

***
[Siguiente - Capítulo 25: Números aleatorios](Chapter 25)