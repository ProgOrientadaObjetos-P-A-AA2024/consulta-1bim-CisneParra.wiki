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
## Listas
Las listas en Python son estructuras de datos ordenadas y mutables, lo que significa que pueden contener elementos de diferentes tipos de datos y que se pueden agregar, eliminar o modificar elementos después de crearlas.
Las listas se declaran utilizando corchetes [ ].
Cada elemento de la lista se separa por comas.
Ejemplo: lista = [1, 2, 3, "hola", True]
Los elementos de una lista se pueden acceder mediante su índice.
Los índices en Python comienzan desde 0.
Ejemplo: print(lista[0]) # Salida: 1
Los elementos de una lista se pueden modificar asignando un nuevo valor al índice deseado.
Ejemplo: lista[2] = 4
Agregar elementos: lista.append(elemento), lista.insert(índice, elemento)
Eliminar elementos: lista.remove(elemento), lista.pop(índice)
Concatenar listas: lista1 + lista2
Obtener longitud: len(lista)
Ordenar elementos: lista.sort(), lista.reverse()
Puedes usar un bucle for para iterar sobre los elementos de una lista.
Ejemplo: for elemento in lista:
    print(elemento)
Puedes extraer una porción de una lista utilizando el operador de slicing [start:stop:step].
Ejemplo: print(lista[1:4]) # Salida: [2, 3, "hola"]
## Objetos
En Python, los objetos son instancias de clases, que son plantillas o moldes que definen las características y comportamientos de un objeto. Los objetos en Python tienen atributos (variables) y métodos (funciones) que les permiten interactuar con el programa.
Para crear un objeto, se utiliza el nombre de la clase seguido de paréntesis ().
Ejemplo: persona1 = Persona("Juan", 30)
Los atributos y métodos de un objeto se acceden utilizando la notación de punto ..
Ejemplo:print(persona1.nombre)  # Salida: "Juan"
persona1.saludar()      # Salida: "Hola, mi nombre es Juan y tengo 30 años."
El método __init__() se utiliza para inicializar los atributos de un objeto cuando se crea.
El primer parámetro de __init__() siempre es self, que hace referencia a la instancia actual del objeto.
Ejemplo: def __init__(self, nombre, edad):
    self.nombre = nombre
    self.edad = edad
## Tuplas
Las tuplas en Python son estructuras de datos ordenadas e inmutables, lo que significa que una vez creadas, no se pueden modificar. Las tuplas son muy similares a las listas, pero con algunas diferencias importantes.
Las tuplas se definen utilizando paréntesis () en lugar de corchetes [] como en las listas.
Ejemplo: tupla = (1, 2, 3, "hola", True)
Los elementos de una tupla no se pueden modificar una vez que se han creado.
No se pueden agregar, eliminar o reemplazar elementos en una tupla.
Los elementos de una tupla se pueden acceder mediante su índice, al igual que en las listas.
Ejemplo: print(tupla[2]) # Salida: 3
Las tuplas son útiles para emparejamiento de valores, como en las asignaciones múltiples.
Ejemplo: a, b, c = (1, 2, 3)
Se puede desempaquetar una tupla asignando sus elementos a variables individuales.
Ejemplo: x, y, z = (4, 5, 6)
Se pueden concatenar tuplas utilizando el operador +.
Se pueden obtener porciones de una tupla utilizando el operador de slicing [start:stop:step].
Se puede obtener el número de elementos en una tupla utilizando la función len().
### Ejemplo 
 Creación de tuplas
punto = (2, 3)
persona = ("Juan", 30, "Ingeniero")

 Acceso a elementos de una tupla
print(punto[0])  # Salida: 2
print(persona[1])  # Salida: 30

 Emparejamiento de valores
x, y = (4, 5)
print(x)  # Salida: 4
print(y)  # Salida: 5

 Concatenación de tuplas
tupla1 = (1, 2, 3)
tupla2 = (4, 5, 6)
tupla_concatenada = tupla1 + tupla2
print(tupla_concatenada)  # Salida: (1, 2, 3, 4, 5, 6)

 Longitud de una tupla
print(len(persona))  # Salida: 3




## Bibliografia
Informacion extraida de:
* https://docs.python.org/3/tutorial/classes.html
* https://www.youtube.com/watch?v=ZDa-Z5JzLYM
* https://www.oreilly.com/library/view/fluent-python/9781491946237/