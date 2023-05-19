### Objetos en phyton

Un objeto en Python es una colección única de datos (atributos) y comportamiento (métodos). Puedes pensar en los objetos como cosas reales que te rodean.
Las clases por sí mismas, no son más que modelos que nos servirán para crear objetos en concreto. Podemos decir que una clase, es el razonamiento abstracto de un objeto, mientras que el objeto, es su materialización. A la acción de crear objetos, se la denomina instanciar una clase y dicha instancia, consiste en asignar la clase, como valor a una variable.

## Crear objetos en python 

Los objetos se crean mediante la instanciación de una clase.

Define una clase: Primero, define una clase utilizando la palabra clave class, seguida del nombre de la clase y dos puntos. Dentro de la clase, puedes definir atributos y métodos.
/*

class MiClase:

    def __init__(self, atributo1, atributo2):

        self.atributo1 = atributo1

        self.atributo2 = atributo2
        
    def metodo(self):
        
        pass
*/

Crea una instancia de la clase: Para crear un objeto, simplemente llama al nombre de la clase seguido de paréntesis, opcionalmente proporcionando los valores de los atributos si la clase tiene un método especial llamado __init__, también conocido como constructor.

/*

      objeto = MiClase(valor1, valor2)

*/


https://kinsta.com/es/blog/programacion-orientada-objetos-python/#:~:text=Un%20objeto%20en%20Python%20es,cosas%20reales%20que%20te%20rodean.&text=Una%20calculadora%20puede%20ser%20un%20objeto.

https://uniwebsidad.com/libros/python/capitulo-5/programacion-orientada-a-objetos

https://aprendepython.es/core/modularity/oop/