# Visibilidad
* public: accesible desde cualquier lugar. Es la visibilidad por defecto de las enumeraciones y las interfaces.
* protected: accesible desde la propia clase o desde clases que hereden de ella.
* internal: accesible desde el mismo proyecto.
* protected internal: como internal, pero también es accesible a las clases que hereden de ella, incluso desde otro proyecto.
* private: sólo accesible pormiembros de la misma clase. Es la visibilidad más restrictiva de todas. Las clases y las estructuras tienen esta visibilidad por defecto.

## Ejemplos
```csharp
// la clase es public
public class Triciclo
{
    // este metodo es protected
    protected void Pedalear() { }

    // campo private
    private int ruedas = 3;

    // propiedad protected internal
    protected internal int Ruedas
    {
        get { return ruedas; }
    }
}
```

***
[Siguiente - Capítulo 16: Miembros estáticos](Chapter 16)