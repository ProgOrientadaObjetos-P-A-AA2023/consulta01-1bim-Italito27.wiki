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
