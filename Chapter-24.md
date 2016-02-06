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