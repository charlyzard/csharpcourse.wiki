# Funciones
```
<visibilidad> <tipo de retorno> <nombre>(<parametros>)
{
	<código de la función>
}
```
```
public void HazAlgo()
{
    Console.WriteLine("Estamos trabajando en ello...");
}
```
```
public int SumaDosNumeros(int numero1, int numero2)
{
    int resultado = numero1 + numero2;
    return resultado;
}
```
```
int resultado = SumaDosNumeros(10, 5);
Console.WriteLine(resultado);
```
```
public int SumaDosNumeros(int numero1, int numero2)
{
    int resultado = numero1 + numero2;
    if(resultado > 10)
    {
        return resultado;
    }
    return 0;
}
```
## Parámetros especiales
### ref
### out
### params