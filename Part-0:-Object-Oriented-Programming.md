# Part 0: Intro to Object Oriented Programming (Definitions


**Class:** A class is a blueprint or a template for creating objects. It defines a set of attributes (data) and methods (functions) that the objects will have.

    class Cat:
        def __init__(self, name, age):
            self.name = name
            self.age = age
        
        def meow(self):
            return "Miowww!"

**Object:** An object is an instance of a class. It represents a real-world entity or concept. It can have its own unique data and behavior.

    my_cat = Cat("Kaya", 3)
    my_other_cat = Cat("Moose", 90)

***
**Attributes:** Attributes are variables that store data associated with an object. In the `Cat` class, `name` and `age` are attributes.

**Methods:** Methods are functions defined inside a class that define the behavior of objects. They can perform actions or manipulate data within the class. The `meow` method in our `Cat` class is an example of a method.

Constructor🔧 (`__init__`): The `__init__` method is a special method in Python classes that gets called when you create a new object. It initializes the attributes of the object. It's also called the constructor.

