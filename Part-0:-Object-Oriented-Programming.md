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



