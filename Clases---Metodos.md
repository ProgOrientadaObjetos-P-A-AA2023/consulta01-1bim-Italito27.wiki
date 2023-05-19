# Clases en python

Las clases en Python permiten empaquetar datos y funcionalidad juntos, creando nuevos tipos de objetos. Cada instancia de clase puede tener atributos para mantener su estado y métodos para modificarlo. Python agrega el mecanismo de clases con una sintaxis y semántica mínimas, combinando características de C++ y Modula-3. Las clases en Python admiten herencia de múltiples clases base, la capacidad de sobrescribir métodos de las clases base y llamar a métodos de la clase base con el mismo nombre. Las clases también pueden modificarse dinámicamente después de su creación.

En Python, los miembros de las clases (incluidos los datos) son públicos y todas las funciones miembro son virtuales. No hay atajos para referirse a los miembros del objeto desde sus métodos; se declara un primer argumento explícito que representa al objeto. Las clases en sí mismas son objetos, lo que permite la importación y renombrado. Los tipos de datos integrados pueden usarse como clases base para que el usuario las extienda. Además, la mayoría de los operadores integrados en Python (aritméticos, de subíndice, etc.) pueden ser redefinidos por instancias de la clase.

## Crear clase Python
Crear una [clase en Python] se puede hacer un tan sólo dos líneas de código haciendo uso de la palabra class.

/*

  class MiClase:
    
      pass

*/

##  Añadir atributos a la clase
Podemos añadir algún atributo de clase. En este caso tenemos atributos generales que pertenecen a la clase y no a la instancia.

/*

class MiClase:

    atributo1 = "valor1"

    atributo2 = "valor2"
*/

(https://docs.python.org/es/3/tutorial/classes.html)

(https://ellibrodepython.com/programacion-orientada-a-objetos/)
# Metodos en phyton

Según la [documentación de Python], las clases en Python se componen de objetos: objetos de clase, objetos de métodos en Python y objetos de instancia. En este último es donde se encuentran los métodos en Python, pues es uno de los atributos que se referencian en los objeto Python de instancia. Un método es una función que constituye un objeto Python, y este, una clase.

## Crear un método en phyton
Se pueden crear métodos con "def" dentro de una clase, pudiendo recibir parámetros como entrada y modificar el estado (como los atributos) de la instancia. Pues bien, haciendo uso de los decoradores, es posible crear diferentes tipos de métodos:

Lo métodos de instancia “normales” que ya hemos visto como metodo()
Métodos de clase usando el decorador @classmethod
Y métodos estáticos usando el decorador @staticmethod
En la siguiente clase tenemos un ejemplo donde definimos los tres tipos de métodos.

/*
class Clase:

    def metodo(self):

        return 'Método normal', self



    def metododeclase(cls):

        return 'Método de clase', cls

    @staticmethod

    def metodoestatico():

        return "Método estático"
*/

### Métodos de instancia
Los métodos de instancia son los métodos normales, de toda la vida, que hemos visto anteriormente. Reciben como parámetro de entrada self que hace referencia a la instancia que llama al método. También pueden recibir otros argumentos como entrada.

Para saber más: El uso de "self" es totalmente arbitrario. Se trata de una convención acordada por los usuarios de Python, usada para referirse a la instancia que llama al método, pero podría ser cualquier otro nombre.

* Pueden acceder y modificar los atributos del objeto.
* Pueden acceder a otros métodos.
* Dado que desde el objeto self se puede acceder a la clase con ` self.class`, también pueden modificar el estado de la clase

### Métodos de clase
A diferencia de los métodos de instancia, los métodos de clase reciben como argumento cls, que hace referencia a la clase.
Se pueden llamar sobre la clase.
Pero también se pueden llamar sobre el objeto.
* No pueden acceder a los atributos de la instancia.
* Pero si pueden modificar los atributos de la clase.

### Métodos estáticos
se pueden definir con el decorador @staticmethod y no aceptan como parámetro ni la instancia ni la clase. Es por ello por lo que no pueden modificar el estado ni de la clase ni de la instancia. Pero por supuesto pueden aceptar parámetros de entrada.
Por lo tanto el uso de los métodos estáticos pueden resultar útil para indicar que un método no modificará el estado de la instancia ni de la clase. Es cierto que se podría hacer lo mismo con un método de instancia por ejemplo, pero a veces resulta importante indicar de alguna manera estas peculiaridades, evitando así futuros problemas y malentendidos.

En otras palabras, los métodos estáticos se podrían ver como funciones normales, con la salvedad de que van ligadas a una clase concreta.


(https://ellibrodepython.com/metodos-estaticos-clase-python)
(https://keepcoding.io/blog/crear-el-metodo-dentro-de-una-clase-de-python/)
(https://docs.python.org/es/3/tutorial/classes.html#class-objects)