# Capítulo 5

## Literales

Un literal es una representación en código fuente de un valor.

Ejemplos de literales:
```csharp
23232  //entero
0xFFFE //entero en hexadecimal
9.5f   //float
2343.653 //double
'b'    //char
"Hola" //string
'\n'   //salto de línea (Intro)
```

### Literales enteros

| Tipo | Ejemplos |
| ------ | --------- |
| decimal | 245, [0..9]+ |
| hexadecimal | 0xF5, 0x[0..9, A..F, a..f]+ |
| entero largo | 12L |
| entero largo sin signo | 654UL |

### Literales flotantes
| Tipo | Ejemplos |
| ------ | --------- |
| float | 23.5F, 23.5f; 1.72E3F, 1.72E3f, 1.72e3F, 1.72e3f |
| double | 23.5, 23.5D, 23.5d, 1.72E3, 1.72E3D |
| decimal | 9.95M |

### Literales carácter
| Tipo | Ejemplos |
| ------ | --------- |
| char | 'a', 'Z', '\u0231' |

### Literales string
| Tipo | Ejemplos |
| ------ | --------- |
| string | "Hello, world"; "C:\\Windows\\", @"C:\Windows\" |

### Secuencias de escape
| Tipo | Ejemplos |
| ------ | --------- |
| Alerta (timbre) | \a |
| Retroceso | \b |
| Avance de página | \f |
| Nueva línea | \n |
| Retorno de carro | \r |
| Tabulador horizontal | \t |
| Tabulador vertical | \v |
| Nulo | \0 |
| Comilla simple | \' |
| Comilla doble | \" |
| Barra inversa | \\ |

Ver en la wikipedia: [Literales](https://es.wikipedia.org/wiki/C_Sharp#Literales)

***
[Siguiente - Capítulo 6: Operadores](Chapter 6)
