# Capítulo 4

## Constantes

### const

Las constantes son valores inmutables, y por tanto no se pueden cambiar. Cuando se declara una constante con la palabra clave **const**, también se debe asignar el valor. Tras esto, la constante queda bloqueada y no se puede cambiar. Son implícitamente estáticas (static).
```csharp
const double PI = 3.1415;
```
### readonly
A diferencia de const, no requiere que se asigne el valor al mismo tiempo que se declara. Pueden ser miembros de la instancia o miembros estáticos de la clase (static).
```csharp
readonly double E;
E = 2.71828;
```

***
[Siguiente - Capítulo 5: Literales](Chapter 5)