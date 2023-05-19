# Constructores en Python

El método __init__() también se llama «constructor». Es llamado por Python cada vez que instanciamos un objeto.

El [constructor] crea el estado inicial del objeto con el conjunto mínimo de parámetros que necesita para existir.
Se ejecuta cuando creamos una instancia de un objeto. Nos permite asignar atributos y realizar operaciones con el objeto en el momento de su creación. También es ampliamente conocido como el constructor.

A diferencia de otros lenguajes, en los que está permitido implementar más de un constructor, en Python solo se puede definir un método __init__().

El método __init__() establece un primer parámetro especial que se suele llamar self (veremos qué significa este nombre en la siguiente sección). Pero puede especificar otros parámetros siguiendo las mismas reglas que cualquier otra función.

/*

  class MiClase:

    atributo1 = "valor1"

    atributo2 = "valor2"

    def __init__(self, argumento1):

        self.argumento1 = argumento1

*/


https://aprendepython.es/core/modularity/oop/

https://ellibrodepython.com/crear-clase-python#crear-clase-python

https://kinsta.com/es/blog/programacion-orientada-objetos-python/#:~:text=Un%20objeto%20en%20Python%20es,cosas%20reales%20que%20te%20rodean.&text=Una%20calculadora%20puede%20ser%20un%20objeto.