# POO PYTHON
## Clases y objetos
En Python, una clase es una plantilla o modelo que define las características y comportamientos de un objeto.
Una clase se define utilizando la palabra clave class, seguida del nombre de la clase.
Dentro de la clase, se definen los atributos (variables) y métodos (funciones) que describen las características y comportamientos del objeto.
Un objeto es una instancia de una clase, es decir, una representación concreta de la clase.
Para crear un objeto, se utiliza el nombre de la clase seguido de paréntesis ().
### Ejemplo
class Persona:
def __init__(self, nombre, edad):
self.nombre = nombre
self.edad = edad
def saludar(self):
print(f"¡Hola, mi nombre es self.nombre y tengo self.edad años!")
## Constructores
El constructor __init__() es un método especial que se utiliza para inicializar los atributos de un objeto cuando se crea.
El primer parámetro del constructor siempre debe ser self, que hace referencia a la instancia actual del objeto.
Dentro del constructor, puedes asignar valores a los atributos del objeto utilizando la sintaxis self.atributo = valor.
###  Ejemplo
class Persona:
    def __init__(self, nombre, edad, ocupacion):
        self.nombre = nombre
        self.edad = edad
        self.ocupacion = ocupacion

    def presentarse(self):
        print(f"Hola, mi nombre es {self.nombre}, tengo {self.edad} años y soy {self.ocupacion}.")
