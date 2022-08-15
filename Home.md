# **TP Nro. 02: Explicar que es la programación orientada a objetos. 😎**
***
### _Autor: López, Elías Gabriel._
***
## > ¿Qué es la programación orientada a objetos?

### La programación orientada a objetos tiene características básicas (algunos lenguajes cumplen algunas o todas las características) tales como, estar basado en objetos, clases y tener herencia de clases. Para estar orientado a objetos es necesario tener clases y relaciones de herencia entre ellas.

## > ¿Cuáles son los pilares de la programación orientada a objetos?

### - **Objetos:** elemento fundamental, conjunto complejo de datos y programas, tienen estructura y forman parte de una organización.

### - **Clases:** es la descripción de un conjunto de objetos que tienen misma estructura (atributos) y el mismo comportamiento (métodos). Todos los objetos son una instancia de una clase, es decir ejemplos de la misma.

### - **Instancia:** en la declaración de un objeto establecemos la referencia que identificará al objeto mediante un identificador. Por iniciación nos referimos a la asignación de espacio de memoria para un nuevo objeto y la ligadura de dicho espacio a su identificador, la puesta de valores iniciales en el área de datos para un objeto, sino también el proceso mas general de establecer condiciones iniciales básicas para la manipulación de un objeto. La iniciación se facilita usando constructores de objetos, método siempre invoca un objeto de la clase asociada.

### - **Herencia:** propiedad por la que los ejemplares de una clase hija (subclase) pueden tener acceso tanto a los datos como al comportamiento (métodos) asociados con una clase paterna (superclase). Significa que el comportamiento y datos asociados con las clases hijas son siempre una extensión de las propiedades asociadas con las clases paternas. Una subclase debe reunir todas las propiedades de la clase paterna y otras más.
***
### > _Ejemplos:_ 

![Ejemplo 1 - Herencia](https://drive.google.com/file/d/1brHKdH-PiXo-_dtkNFYHWvvLtlzb0MMC/view?usp=sharing)

![Ejemplo 2 - Jerarquía](https://drive.google.com/file/d/1gDg8pf_DoJeTAED7L9l0fpGnvqR_yCuu/view?usp=sharing)

```
public class Perro 
{
    private String Nombre;
    
    public Perro(String N)
    {
       Nombre = N;
    }

    public void Ladrar()
    {
       System.out.println("ROF ROF...");
    } 
} 
```
***
## Bibliografía: 
### _> Introducción a la Programación Orientada a Objetos con Java, Departamento de Sistemas Informáticos y Computación Universidad Politécnica de Valencia_