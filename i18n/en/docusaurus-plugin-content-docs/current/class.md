# Classes

## Encapsulation

### Creating a Class

In Python, classes are created using the `class` keyword. A class acts as a blueprint, defining the attributes (variables) and methods (functions) that represent the state and behavior of its objects. Let's start with a basic `Animal` class definition and build upon it:

```python
class Animal:
    pass
```

The `class` keyword is immediately followed by the class name (by convention, using CamelCase, e.g., `Animal`). If a class inherits from a parent class, the parent class name is placed in parentheses after the class name; we will demonstrate this inheritance syntax later. If no parent class is specified, the class automatically inherits from Python's built-in `object` class. In Python, all classes are descendants of the root `object` class.

### Objects of a Class

A class is just a template; to use it, we must instantiate one or more objects (instances) from it. Calling a class name like a function generates a new object of that class, which we can assign to a variable:

```
dog = Animal()
```

### Attributes

Python distinguishes between **class attributes** and **instance attributes**, a distinction that is handled more implicitly in many other languages.

A **class attribute** is a variable defined directly in the class body. It is shared by the class itself and all of its instances. For example, we can track the total number of animal instances created:

```python
class Animal:
    total_animals = 0  # Class variable, tracking the number of animals created

dog = Animal()
print(Animal.total_animals)   # Output: 0, accessing directly via the class name
print(dog.total_animals)      # Output: 0, can also be accessed via the instance
```

Class attributes are accessed using dot notation on the class name (e.g., `Animal.total_animals`). If an instance does not have an attribute with that name, looking up the attribute on the instance (e.g., `dog.total_animals`) falls back to the class attribute value.

An **instance attribute** is unique to a specific object. It is created by assigning a value to an attribute on the instance:

```python
class Animal:
    name = 'Buddy'

dog = Animal()
dog.age = 3
print(dog.age)   # Output: 3
```

Here, `dog.age` accesses the `age` attribute unique to the `dog` object.

Methods are also attributes of an object, but they are callable. We will explore how Python handles this binding in the [Dynamic Access to Attributes](objects#dynamic-access-to-attributes) section.

### Initialization Method

The initialization method (`__init__`) configures an object's initial state when it is created. Although programmers with Java or C++ backgrounds often refer to `__init__` as a "constructor," in Python, the constructor is technically `__new__` (which creates the raw object instance), while `__init__` is an initializer that populates the instance after creation. (We explore [the `__new__` method](objects#the-__new__-method) in detail in the next chapter.)

Setting attributes on an object one by one after creation is tedious and error-prone. A cleaner approach is to pass initial values during instantiation using the `__init__` method, which Python automatically calls when an object is created. 

`__init__` belongs to a group of special methods (often called "dunder" methods because they start and end with a double underscore). The first parameter of `__init__` must always be `self`, which represents the active object instance. When calling an instance method, Python automatically passes the instance reference to `self` behind the scenes.

```python
class Animal:
    def __init__(self, name, species):
        self.name = name
        self.species = species

# Usage:
dog = Animal("Buddy", "Dog")
chick = Animal("Feather", "Chicken")

print(dog.name)       # Output: Buddy
print(chick.name)     # Output: Feather
```

In this code, the `__init__` method accepts the custom arguments `name` and `species`, binding them as instance attributes via `self.name` and `self.species`.

Unlike some statically typed languages, Python does not support function overloading, meaning you cannot define multiple `__init__` methods with different parameters. However, you can achieve the same flexibility by using default argument values or defining custom [factory methods](#factory-methods).

### Same-name Variables (Attributes)

If a class attribute and an instance attribute share the same name, the instance attribute masks the class attribute when accessed through an object:

```python
class Animal:
    name = "Animal"
    def __init__(self, name, species):
        self.name = name
        self.species = species

# Usage:
dog = Animal("Buddy", "Dog")

print(Animal.name)     # Output: Animal - accessing class attribute via class name
print(dog.name)        # Output: Buddy - accessing instance attribute via object
```

To prevent confusion and avoid bugs, always access class attributes using the class name rather than an instance. This is especially important when dealing with mutable attributes, where in-place modifications can lead to unexpected behaviors:

```python
class MyCounter:
    internal_a = []
    internal_b = []
    internal_c = []
    def __init__(self):
        self.internal_a = self.internal_a + [1]  # Relatively clear: instance attribute
        self.internal_b += [1]                   # Confusing
        self.internal_c.append(1)                # Relatively clear: class attribute
        
counter_1 = MyCounter()
counter_2 = MyCounter()

print(counter_1.internal_a)    # Output: [1]     Instance attribute
print(counter_1.internal_b)    # Output: [1, 1]  Class attribute
print(counter_1.internal_c)    # Output: [1, 1]  Class attribute

print(counter_2.internal_a)    # Output: [1]     Instance attribute
print(counter_2.internal_b)    # Output: [1, 1]  Class attribute
print(counter_2.internal_c)    # Output: [1, 1]  Class attribute

print(MyCounter.internal_a)    # Output: []
print(MyCounter.internal_b)    # Output: [1, 1]
print(MyCounter.internal_c)    # Output: [1, 1]
```

Let's unpack what happened in the initializer of `MyCounter`:
* `internal_a`: The `+` operator evaluates to a new list object, which is then bound as an instance attribute on `self`. The class attribute remains an empty list `[]`.
* `internal_b`: The `+=` operator first modifies the list in place (equivalent to calling `.extend()`), so no new list is created. But there is a second half to the story: `self.internal_b += [1]` is still an assignment, so after the in-place modification the result is bound back to `self.internal_b`, creating an instance attribute of the same name in the instance's `__dict__`. It just happens to point to the *same* list object as the class attribute, which is why it looks like the class attribute is being modified. You can verify this: `counter_1.__dict__['internal_b'] is MyCounter.internal_b` is `True`.
* `internal_c`: Calling the `.append()` method modifies the shared class list in place, affecting all instances. Unlike `internal_b`, there is no assignment here, so the instance's `__dict__` never gains an `internal_c` entry at all — reading it returns the class attribute, pure and simple.

To write clean, predictable code, always target the class name explicitly when accessing or modifying class attributes:

```python
class MyCounter:
    internal_a = []
    internal_b = []
    internal_c = []
    def __init__(self):
        MyCounter.internal_a = MyCounter.internal_a + [1]  
        MyCounter.internal_b += [1]                   
        MyCounter.internal_c.append(1)             
```

Also, be aware that class bodies do not share scopes with nested list comprehensions or generator expressions:

```python
a = 1
class MyCounter:
    a = 8
    b = [a]                      # Here, the class attribute a is used
    c = [a for i in range(2)]    # Here, the global variable a is used
    
print(MyCounter.b)   # Output: [8]
print(MyCounter.c)   # Output: [1, 1]      
```

> [!IMPORTANT]
> A class body's scope is not visible inside a comprehension: the variable `a` inside the comprehension skips the class scope and falls back to searching the global namespace, resolving to `1` rather than the class attribute `8`. This is a classic advanced scope gotcha. Mechanically, comprehensions used to be implemented as a separate nested function; since Python 3.12 they are inlined into the surrounding code (PEP 709), which is faster but changes nothing semantically — the iteration variable still does not leak into the class body, and the class scope is still invisible. The one exception: the outermost iterable of a comprehension is evaluated in the enclosing (class) scope, so in `c = [x for x in range(a)]` that `a` would be the class attribute `8`.

### Instance Methods

An instance method represents a behavior or action that an object can perform. It is defined inside a class and accepts `self` as its first parameter, allowing it to inspect and modify the object's attributes:

```python
class Animal:
    def __init__(self, name, species):
        self.name = name
        self.species = species

    def speak(self):
        print("This is the default sound.")

    def eat(self):
        print(f"{self.name} is eating.")

# Usage:
dog = Animal("Buddy", "Dog")
dog.speak()       # Output: This is the default sound.
dog.eat()         # Output: Buddy is eating.
```

Because instance methods are bound to specific object instances, they can read and write attributes unique to the instance they belong to.

### Class Methods

Unlike instance methods, **class methods** are bound to the class itself, rather than individual instances. The first parameter of a class method represents the class object and is conventionally named `cls` (instead of `self`).

Class methods are used to inspect or modify class-wide state (such as class attributes) or perform actions that do not depend on any specific instance's attributes.

To define a class method, decorate the function using `@classmethod`. You can call class methods directly on the class or on any of its instances:

```python
class Animal:
    total_animals = 0  # Class variable, tracking the number of animals created

    def __init__(self, species):
        self.species = species
        Animal.total_animals += 1

    # Class method
    @classmethod
    def get_total_animals(cls):
        return cls.total_animals
        
cat = Animal("Cat")
dog = Animal("Dog")

# Using the class method
print(Animal.get_total_animals())  # Output: 2
print(cat.get_total_animals())     # Output: 2, equivalent to calling via the class
```

In Python, classes cannot define an instance method and a class method with the same name; the last definition processed will overwrite previous ones.

Class-level methods and attributes are not unique to Python: Java and C# declare them with the `static` keyword, and Ruby has class methods (singleton methods attached to the class object). What is distinctive about Python is that, because [everything is an object](objects), a class is itself a first-class object (an instance of the `type` metaclass), so a class attribute is simply an attribute of that object — and a class method receives the class itself as `cls`. Called through a subclass, `cls` is the subclass, unlike a Java `static` method, which cannot be overridden, only hidden. We will see this again under polymorphism.

#### Factory Methods

A common use case for class methods is defining **factory methods**. A factory method handles complex initialization logic, parses alternative inputs, or applies dynamic configurations before instantiating and returning a configured object:

```python
class Animal:
    total_animals = 0  # Class variable, tracking the number of animals created

    def __init__(self, species, age=None, gender=None):  # Define all possible attributes in init
        self.species = species
        self.age = age
        self.gender = gender

    # Class method for getting the total animal count
    @classmethod
    def get_total_animals(cls):
        return cls.total_animals

    # Factory method for creating complex animal objects
    @classmethod
    def create_complex_animal(cls, species, age, gender):
        # The factory method handles parameter logic, then calls init
        return cls(species, age, gender)

# Using the factory method to create an animal
complex_animal = Animal.create_complex_animal("Panda", 5, "Male")

# Checking the attributes of the newly created complex animal
print(f"Species: {complex_animal.species}; Age: {complex_animal.age}; Gender: {complex_animal.gender}")

# Output:
# Species: Panda; Age: 5; Gender: Male
```

### Static Methods

If a helper function defined inside a class does not need to read or write instance-level or class-level attributes, define it as a **static method**. While a static method behaves identically to a standalone global function, placing it inside the class keeps the namespace clean and organizes utility functions with the classes they support.

To define a static method, apply the `@staticmethod` decorator. Unlike instance or class methods, static methods do not receive implicit first arguments (`self` or `cls`):

```python
class Animal:
    @staticmethod
    def is_healthy(sound):
        return sound != "silent"


# Using the static method
sound = "barking"
print(Animal.is_healthy(sound))  # Output: True
```

Static methods are ideal for utility functions. For example, a `Point` class can expose a static method to calculate the distance between any two point instances:

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    @staticmethod
    def distance(p1, p2):
        """Calculate the distance between two points"""
        return ((p1.x - p2.x)**2 + (p1.y - p2.y)**2)**0.5


p1 = Point(1, 2)
p2 = Point(3, 4)

print(Point.distance(p1, p2))
```

## Inheritance

Inheritance allows a new class (a **subclass** or **derived class**) to inherit attributes and methods from an existing class (a **parent class**, **base class**, or **superclass**). This supports code reuse and allows subclasses to specialize behaviors:

```python
# Define the parent class
class Animal:
    def __init__(self, species):
        self.species = species

    def speak(self):
        print(f"I am a {self.species}")

# Define the subclass
class Dog(Animal):  # Specify the parent class name in parentheses to indicate inheritance
    def __init__(self, name, breed):
        # Call the parent class's constructor
        super().__init__(species="Dog")
        self.name = name
        self.breed = breed

    # Override the parent class's method
    def speak(self):
        print(f"I am a {self.breed} named {self.name}. I can bark.")

    # Subclass-specific method
    def wag_tail(self):
        print(f"{self.name} is wagging its tail.")
```

The subclass `Dog` inherits `Animal`'s properties. It overrides `__init__` and `speak()`, and defines a new subclass-specific method `wag_tail()`.

Inside overridden methods, use the `super()` function to call the parent class's implementation. For example, `super().__init__(species="Dog")` delegates the initialization of common attributes to the parent class.

> [!TIP]
> Always use `super()` instead of explicitly calling the parent class by name (e.g., `Animal.__init__(self)`). `super()` decouples the subclass from its specific parent, making inheritance paths easier to refactor, and is essential for resolving method resolution order (MRO) correctly in [multiple inheritance](multiple_inheritance) structures.

We can instantiate and test our classes like this:

```python
dog = Dog(name="Buddy", breed="Golden Retriever")
dog.speak()     # Output: I am a Golden Retriever named Buddy. I can bark.
dog.wag_tail()  # Output: Buddy is wagging its tail.

cat = Animal(species="Cat")
cat.speak()     # Output: I am a Cat
```

### Checking Inheritance Relationships

The built-in `issubclass()` function checks if one class inherits from another. It returns `True` if the first argument is a descendant of the second:

```python
# Define the parent class
class Animal:
    def __init__(self):
        pass

# Define the subclass
class Dog(Animal): 
    def __init__(self):
        pass
        
# An unrelated class
class Plant:
    def __init__(self):
        pass
      
print(issubclass(Dog, Animal))     # Output: True
print(issubclass(Animal, object))  # Output: True
print(issubclass(Plant, object))   # Output: True
print(issubclass(Plant, Animal))   # Output: False
```

### Checking Whether an Object is an Instance of a Class

The built-in `isinstance()` function checks if an object is an instance of a specific class or inherits from it:

```python
# Define the parent class
class Animal:
    def __init__(self):
        pass

# Define the subclass
class Dog(Animal): 
    def __init__(self):
        pass
        
# An unrelated class
class Plant:
    def __init__(self):
        pass
      
dog = Dog()
plant = Plant()

print(isinstance(dog, Animal))    # Output: True
print(isinstance(dog, object))    # Output: True
print(isinstance(plant, object))  # Output: True
print(isinstance(plant, Animal))  # Output: False
```

## Polymorphism

While statically typed languages (like Java and C++) implement polymorphism strictly via class inheritance or interfaces, Python utilizes **duck typing**.

Duck typing is derived from the phrase: *"If it walks like a duck, swims like a duck, and quacks like a duck, then it is a duck."* In Python, an object's suitability is determined by the methods and behaviors it exposes, rather than its explicit class hierarchy. This dynamic model focuses on interface contracts rather than strict type checks:

```python
class Cat:
    def speak(self):
        return "Meow!"

class Dog:
    def speak(self):
        return "Woof!"

def animal_voice(animal):
    return animal.speak()

cat = Cat()
dog = Dog()

# Since both Cat and Dog have a speak method, they can be handled by the animal_voice function
print(animal_voice(cat))  # Output: Meow!
print(animal_voice(dog))  # Output: Woof!
```

The `animal_voice()` function does not perform type checking; it simply calls the `.speak()` method on the passed object. As a result, `Cat` and `Dog` objects exhibit polymorphic behavior.

Class methods also support polymorphism: whichever class you call through becomes `cls`, so if a subclass overrides a class method, calling it on the subclass runs the subclass version. (This differs from Java `static` methods, which cannot be overridden and are resolved by the declared type.) For example, we can invoke class methods dynamically across a collection of classes:

```python
class Dog:
    @classmethod
    def speak(cls):
        return f"{cls.__name__} Woof!"

class Cat:
    @classmethod
    def speak(cls):
        return f"{cls.__name__} Meow!"

def animal_voice(classes):
    for c in classes:
        print(c.speak()) 
    
# Test polymorphism
animal_voice([Dog, Cat])

# Output:
# Dog Woof!
# Cat Meow!
```

## Access Restrictions

Languages like C++ and Java use keywords like `private` or `protected` to enforce data hiding. In Python, all class attributes and methods are public by default.

### Naming Conventions

To implement access control, Python developers rely on naming conventions to signal intent:

* **Single Underscore (`_variable`)**: Tells developers that the attribute or method is intended for internal use within the class and should not be accessed directly by consumer code. While Python does not prevent access, modifying protected attributes violates library APIs.

```python
class MyClass:
    def __init__(self):
        self._protected_variable = "Protected"
    
    def _protected_method(self):
        return "This is a protected method"
```

* **Double Underscore Name Mangling (`__variable`)**: If a name begins with a double underscore (and does not end with one), the interpreter performs **name mangling**, rewriting the attribute name to `_ClassName__variable`. This is not a security feature (you can still access it using the mangled name), but rather a mechanism to prevent naming collisions with subclass attributes:

```python
class MyClass:
    def __init__(self):
        self.__private_variable = "Private"
    
    def __private_method(self):
        return "This is a private method"
```

Because `__private_variable` is mangled to `_MyClass__private_variable`, attempting to access `obj.__private_variable` directly raises an `AttributeError`.

### Hiding Data

A defensive design pattern is to treat attributes as private, accessing them only through public getter and setter methods. This allows classes to run custom logic, perform range checks, and audit writes:

```python
class Animal:
    def __init__(self, name):
        self._name = name

    def get_name(self):
        return self._name


def main():
    animal = Animal("Buddy")

    # Not recommended to access class data directly
    # print(animal._name)

    # Recommended to access class data via method calls
    print(animal.get_name())

if __name__ == "__main__":
    main()
```

### Property Decorators

Using explicit getter and setter methods can make code verbose. Python provides the `@property` decorator to expose getter and setter methods as standard attributes, combining encapsulation with clean syntax:

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius
    
    @property
    def radius(self):
        """Get the radius of the circle"""
        return self._radius
    
    @radius.setter
    def radius(self, value):
        """Set the radius of the circle, ensuring it is a positive number"""
        if value <= 0:
            raise ValueError("Radius must be a positive number")
        self._radius = value
        
    @radius.deleter
    def radius(self):
        """Prevent deleting the radius attribute and print a message"""
        print("Radius attribute cannot be deleted!")
        # If deletion is needed, call del self._radius
    
    @property
    def area(self):
        """Calculate the area of the circle"""
        return 3.14 * self._radius * self._radius

# Test:
c = Circle(5)    # Create a circle object with radius 5
print(c.radius)  # Output: 5
print(c.area)    # Output: 78.5

c.radius = 3     # Set the radius via the setter method
print(c.radius)  # Output: 3
print(c.area)    # Output: 28.26

# Running the following code will cause an error
# c.radius = -2  # Invalid radius, will raise ValueError
# c.area = 5     # Read-only attribute, not writable, will raise AttributeError
```

In this code:
* `@property` decorates `radius()`, exposing it as a read attribute.
* `@radius.setter` defines the setter method, validating input values before assignment.
* `@radius.deleter` runs clean-up code or blocks deletions when `del c.radius` is called.
* `area()` has a `@property` decorator but no setter, making it a read-only computed attribute.

Property decorators are the standard way to expose attributes in Python classes.

## Data Classes (@dataclass)

We often write simple classes whose sole purpose is to serve as structured data containers:

```python
class Knight:
    def __init__(self, name: str, power: int, skill: str):
        self.name = name
        self.power = power
        self.skill = skill
```

To make these containers useful, we typically have to write boilerplate methods like `__repr__` (for clean string output) and `__eq__` (to support equality checks like `k1 == k2`):

```python
class Knight:
    def __init__(self, name: str, power: int, skill: str):
        self.name = name
        self.power = power
        self.skill = skill

    def __repr__(self):
        return f"Knight(name={self.name!r}, power={self.power!r}, skill={self.skill!r})"

    def __eq__(self, other):
        if not isinstance(other, Knight):
            return NotImplemented
        return (self.name, self.power, self.skill) == (other.name, other.power, other.skill)
```

Writing this boilerplate across dozens of data models is tedious and error-prone. Python 3.7 resolved this by introducing **Data Classes**.

### Elegant Modern Syntax

Decorating a class with `@dataclass` tells Python to automatically generate common special methods like `__init__`, `__repr__`, and `__eq__` based on type annotations defined in the class body:

```python
from dataclasses import dataclass

@dataclass
class Knight:
    name: str
    power: int
    skill: str
    state: str = "Healthy"  # Supports setting default values
```

We can instantiate and compare objects out of the box:

```python
# Automatically generated __init__ method, supports positional or keyword arguments
k1 = Knight("Arthur", 100, "Excalibur")
k2 = Knight("Arthur", 100, "Excalibur")
k3 = Knight("Lancelot", 95, "Heavenly Strike")

# 1. Automatically generated __repr__ method, clear and beautiful output
print(k1)
# Output: Knight(name='Arthur', power=100, skill='Excalibur', state='Healthy')

# 2. Automatically generated __eq__ comparison method, compares by field values
print(k1 == k2)  # Output: True
print(k1 == k3)  # Output: False
```

### Why Should You Use Data Classes?

1. **Eliminates Boilerplate**: Automates initialization, serialization, and equality check definitions.
2. **Field Defaults**: Allows setting default values directly in annotations (e.g., `state: str = "Healthy"`).
3. **Immutable Models**: Specify `@dataclass(frozen=True)` to make instance attributes read-only. Python then also generates `__hash__`, so instances can be used as dictionary keys or set elements — **provided every field is itself hashable**. If a field holds a list or another unhashable object, `hash()` still raises `TypeError`: freezing stops attribute assignment, it does not freeze the contents of the fields.
4. **Tooling Integration**: Leveraging type hints makes data classes compatible with static type checkers (like mypy) and IDE autocomplete systems. This book targets Python versions that are still maintained (3.9 is end-of-life); the `slots=True` and `kw_only=True` options below are available since Python 3.10.

For classes that act primarily as data containers, `@dataclass` is usually the default choice — but not unconditionally. When data arrives from outside the program and needs runtime validation, or when the data is really a tuple or a dict, other tools fit better, as the last subsection of this section explains.

### Mutable Defaults: field(default_factory=...)

The first trap everyone hits with data classes is giving a field a list or dict default. The intuitive spelling:

```python
from dataclasses import dataclass

@dataclass
class Knight:
    name: str
    skills: list = []   # Raises immediately!
```

This raises `ValueError: mutable default <class 'list'> for field skills is not allowed: use default_factory` as soon as the class is defined. The reason is the same as with mutable function defaults: if every instance shared one list, one knight learning a new skill would change every other knight's skill list too. Data classes simply refuse the spelling up front.

The correct spelling is `field(default_factory=list)`: pass a factory function that is called once per instance, so each instance gets its own list:

```python
from dataclasses import dataclass, field

@dataclass
class Knight:
    name: str
    skills: list = field(default_factory=list)

k1 = Knight("Arthur")
k2 = Knight("Lancelot")
k1.skills.append("Excalibur")
print(k1.skills)   # Output: ['Excalibur']
print(k2.skills)   # Output: [], unaffected
```

The factory can also be `dict`, `set`, or any zero-argument callable returning the default value.

### slots, kw_only, and __post_init__

A few more `@dataclass` options are well worth knowing (`slots` and `kw_only` require Python 3.10+):

- `slots=True`: store attributes in `__slots__` instead of a per-instance `__dict__`, saving memory and slightly speeding up access. The trade-off is that instances can no longer grow attributes that were not declared in the class. Worth enabling when you create very many instances, such as loading hundreds of thousands of records.
- `kw_only=True`: the generated `__init__` accepts keyword arguments only, so callers must write parameter names. With many fields, positional arguments are easy to get in the wrong order; forcing names prevents that and makes adding or removing fields safer.
- `__post_init__`: if the class defines this method, the generated `__init__` calls it automatically at the end. It is the place for validating arguments or computing derived fields.

```python
from dataclasses import dataclass, field

@dataclass(slots=True, kw_only=True)
class Knight:
    name: str
    power: int
    skills: list = field(default_factory=list)
    level: str = field(init=False)   # Not passed by the caller; computed in __post_init__

    def __post_init__(self):
        if self.power < 0:
            raise ValueError("Power cannot be negative")
        self.level = "Grand Master" if self.power >= 90 else "Knight Errant"

k = Knight(name="Arthur", power=100)
print(k)
# Output: Knight(name='Arthur', power=100, skills=[], level='Grand Master')
# Knight("Arthur", 100) raises TypeError, because kw_only requires parameter names
```

If the class also uses `frozen=True`, assigning a derived field inside `__post_init__` cannot be written as plain `self.level = ...` (the freeze mechanism will reject it); use `object.__setattr__(self, "level", ...)` instead.

### ClassVar and InitVar

Annotated variables in the class body normally all become fields. Two annotations opt out:

- `ClassVar` (from `typing`) marks a class variable. It belongs to no instance and appears in neither the generated `__init__`, `__repr__`, nor equality — handy for things like counting how many knights have been created.
- `InitVar` (from `dataclasses`) is accepted by `__init__` and handed to `__post_init__`, but is not stored as a field. It suits inputs that are needed during construction and never again.

```python
from dataclasses import dataclass, field, InitVar
from typing import ClassVar

@dataclass
class Knight:
    name: str
    bonus: InitVar[int] = 0          # Used during construction only, not stored
    power: int = field(init=False)   # The real field, computed from bonus
    total: ClassVar[int] = 0         # Class variable, not a field

    def __post_init__(self, bonus):
        self.power = 50 + bonus
        Knight.total += 1

k = Knight("Arthur", bonus=50)
print(k)             # Output: Knight(name='Arthur', power=100), no bonus or total
print(Knight.total)  # Output: 1
```

### Data Classes vs. NamedTuple, TypedDict, and Pydantic

Several tools can hold a group of named values; they differ in semantics, not syntax:

| Tool | What it really is | When it fits |
| --- | --- | --- |
| `@dataclass` | An ordinary class | Data containers inside your program; methods, defaults, mutable or frozen |
| `NamedTuple` | An immutable tuple subclass | The data really is a tuple: unpacking, indexing, use as a dict key — coordinates, one row of a query result |
| `TypedDict` | A plain dict at runtime | The data really is a dict: parsed JSON, the shape of `**kwargs`; the annotations serve static checking only, with no runtime validation |
| Pydantic (third-party) | A model class with runtime validation | Data from outside the program — API requests, config files — where types must be checked and converted and errors reported at runtime |

A simple decision order: if the data comes from outside and needs validation, use Pydantic; if it must stay a dict or a tuple, use `TypedDict` or `NamedTuple`; otherwise — data your program produces and consumes itself — `@dataclass` is the sound default.
