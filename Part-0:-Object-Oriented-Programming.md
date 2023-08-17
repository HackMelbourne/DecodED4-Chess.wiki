# Part 0: Intro to Object Oriented Programming (Definitions)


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

**Attributes:** Attributes are variables that store data associated with an object. In the `Cat` class, `name` and `age` are attributes.

**Methods:** Methods are functions defined inside a class that define the behavior of objects. They can perform actions or manipulate data within the class. The `meow` method in our `Cat` class is an example of a method.

**Constructor**🔧 (`__init__`)**:** The `__init__` method is a special method in Python classes that gets called when you create a new object. It initializes the attributes of the object. It's also called the constructor.

## Four Pillars of OOP

**Inheritance:** 👪 Inheritance allows a class to acquire properties of another class such as the attributes and methods. 

**Encapsulation:** 💊 Encapsulation is the concept of bundling data (attributes) and methods that operate on that data within a single unit (the class). It hides the internal details of how things work and provides a clean interface for the outside world to interact with the object.

**Abstraction:** 🖼️ Abstraction is the process of simplifying complex reality by modeling classes and objects that represent real-world entities or concepts.

**Polymorphism:** ⚙️ Polymorphism is the ability of objects of different classes to be treated as objects of a common superclass.

## Examples
### Inheritance

    class Animal:
        def __init__(self, name):
            self.name = name

    class Dog(Animal):
        def speak(self):
            return "Woof!"

    my_dog = Dog("Buddy")
    print(my_dog.name)       # prints "Buddy"
    print(my_dog.speak())    # prints "Woof!"

    class Wolf(Dog):
        def howl(self):
            return "Awooo!"

Visually, that would look something like this.

![Screenshot 2023-08-14 123917](https://github.com/HackMelbourne/DecodED4-Chess/assets/129644653/6b9d46e2-e764-42d4-976f-25d6ce392588)

***
### Polymorphism
Polymorphism enables the same function to behave differently based on the specific instance being operated upon.

    class Shape:
        def area(self):
            pass

    class Circle(Shape):
        def __init__(self, radius):
            self.radius = radius

        def area(self):
            return 3.14 * self.radius * self.radius

    class Rectangle(Shape):
        def __init__(self, width, height):
            self.width = width
            self.height = height

        def area(self):
            return self.width * self.height

    shapes = [Circle(5), Rectangle(4, 6)]
    for shape in shapes:
        print(f"Area: {shape.area()}")

