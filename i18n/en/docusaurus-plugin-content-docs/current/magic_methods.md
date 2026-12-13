# Magic Methods

Only magic can defeat magic. For a language as powerful as Python, it must have some magic to control it.

When writing methods for your own classes, some attribute or method names cannot be used arbitrarily. This is because Python predefines certain names with special meanings, known as magic methods and magic attributes. In Python, these are also referred to as special methods/attributes or dunder (double underscore) methods/attributes. They are prefixed and suffixed with double underscores—for example, the previously introduced `__init__`, `__new__`, and `__call__` methods, and the `__name__` and `__doc__` attributes.

Magic methods and attributes allow us to customize the internal behavior of objects, enabling advanced features such as operator overloading (redefining the behavior of addition, subtraction, multiplication, division, etc.) and attribute access.

## Construction, Destruction, and Printing

Let's use a simple example to understand these basic magic methods. Suppose we want to create a simple `Point` class that represents a point on a two-dimensional plane:

```python
class Point:
    # Initialize a newly created object
    def __init__(self, x=0, y=0):
        self.x = x
        self.y = y
        print(f"Created point ({self.x}, {self.y})")

    # Destructor method, called when the object is destroyed
    def __del__(self):
        print(f"Point ({self.x}, {self.y}) destroyed")

    # Returns a "formal" representation, typically can be used to recreate the object
    def __repr__(self):
        # Returns the class name and parameters, e.g. "Point(1, 2)"
        return f"{self.__class__.__name__}({self.x}, {self.y})"

    # Returns an "informal" representation, used for printing or logging
    def __str__(self):
        return f"({self.x}, {self.y})"
        
# Test:
p = Point(1, 2)      # Output: Created point (1, 2)
print(p)             # Output: (1, 2)
print(repr(p))       # Output: Point(1, 2)
del p                # Output: Point (1, 2) destroyed
```
        
In the code above:
* When a new object is created, the `__init__` method is executed immediately to initialize the object's state. Here, we initialize two attributes: `x` and `y`.
* When the object is destroyed (e.g., when it is no longer referenced), the `__del__` method is called. In our example, it simply prints a message, but in real applications, it can be used to release resources, such as closing files or terminating network connections.
* The `repr()` function calls the `__repr__` method. It returns a string representing a Python expression that can typically be used to recreate the object. In our example, `repr(point)` will return a string like `Point(1, 2)`. You can find an interesting application of this in [The repr() Function](miscellaneous#the-repr-function) section of the [Some Fun Programs](miscellaneous) chapter.
* When we print an object or convert it to a string, the `__str__` method is called. In our example, `str(point)` will return `(1, 2)`.


If multiple variables point to the same object, `__del__` is called only after all variables pointing to it have been deleted. For example:

```python
class Point:
    def __init__(self, x=0, y=0):
        self.x = x
        self.y = y
        print(f"Created point ({self.x}, {self.y})")

    def __del__(self):
        print(f"Point ({self.x}, {self.y}) destroyed")

p = Point(1, 2)      # Constructor is called
print("=====Separator======")
q = p                # New variable points to the existing object, constructor is not called
del p                # There are still other variables pointing to this object, destructor is not called
print("=====Separator======")
del q                # All variables have been deleted, destructor is called to destroy the object

# Output:
# Created point (1, 2)
# =====Separator======
# =====Separator======
# Point (1, 2) destroyed
```

**Note:** In Python, avoid relying on `__del__` to automatically release resources (such as closing files or network connections). Python's garbage collection mechanism does not guarantee when `__del__` will be executed — with reference cycles or interpreter shutdown in play, it may not run at all. The preferred approach is to use context managers (the `with` statement), which make the release point explicit.

If you really need a "clean up when the object goes away" safety net, don't use `__del__` for it either — the standard library's `weakref.finalize` is more reliable. It registers a callback that runs when the object is collected (or at normal interpreter exit), without the resurrection and reference-cycle pitfalls of `__del__`:

```python
import weakref

class Connection:
    def __init__(self, name):
        self.name = name
        # Register the cleanup callback. Note: the callback must not
        # reference self, or the object would never be collected
        # and the callback would never fire.
        self._finalizer = weakref.finalize(self, print, f"Closing connection {name}")

conn = Connection("db")
del conn   # Output: Closing connection db
```

Even so, `weakref.finalize` is only a safety net: whenever a `with` block can manage the lifetime explicitly, don't stake cleanup on garbage-collection timing.

## Operators

### Arithmetic Operators

Arithmetic magic methods allow you to redefine how arithmetic operators behave on custom objects. The most commonly used methods include:

* `__add__(self, other)`: Defines addition behavior. When the `+` operator is used, this method of the left-hand operand is called.
* `__sub__(self, other)`: Defines subtraction behavior for the `-` operator.
* `__mul__(self, other)`: Defines multiplication behavior for the `*` operator.
* `__truediv__(self, other)`: Defines true division behavior (`/`).
* `__floordiv__(self, other)`: Defines floor (integer) division behavior (`//`).
* `__mod__(self, other)`: Defines modulo (remainder) behavior for the `%` operator.
* `__pow__(self, power[, modulo])`: Defines exponentiation behavior for the `**` operator or the built-in `pow()` function.

Python's standard library `fractions` module provides a `Fraction` class for representing mathematical fractions (it is not a builtin). Below, we write a simplified version of a `Fraction` class to demonstrate the implementation and usage of arithmetic magic methods. Our `Fraction` class has two attributes representing the numerator and denominator:

```python
from math import gcd

class Fraction:
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("Denominator cannot be 0!")
        if denominator < 0:
            # Normalize the sign: the minus sign always lives on the
            # numerator, and the denominator is always positive
            numerator, denominator = -numerator, -denominator

        common = gcd(numerator, denominator)
        self.numerator = numerator // common
        self.denominator = denominator // common

    def __add__(self, other):
        new_numerator = self.numerator * other.denominator + other.numerator * self.denominator
        new_denominator = self.denominator * other.denominator
        return Fraction(new_numerator, new_denominator)

    def __sub__(self, other):
        new_numerator = self.numerator * other.denominator - other.numerator * self.denominator
        new_denominator = self.denominator * other.denominator
        return Fraction(new_numerator, new_denominator)

    def __mul__(self, other):
        new_numerator = self.numerator * other.numerator
        new_denominator = self.denominator * other.denominator
        return Fraction(new_numerator, new_denominator)

    def __truediv__(self, other):
        new_numerator = self.numerator * other.denominator
        new_denominator = self.denominator * other.numerator
        return Fraction(new_numerator, new_denominator)

    def __repr__(self):
        return f"{self.numerator}/{self.denominator}"

# Test code
f1 = Fraction(3, 4)
f2 = Fraction(5, 6)

print(f"{f1} + {f2} = {f1 + f2}")       # Output: 3/4 + 5/6 = 19/12
print(f"{f1} - {f2} = {f1 - f2}")       # Output: 3/4 - 5/6 = -1/12
print(f"{f1} * {f2} = {f1 * f2}")       # Output: 3/4 * 5/6 = 5/8
print(f"{f1} / {f2} = {f1 / f2}")       # Output: 3/4 / 5/6 = 9/10
```

A word on the sign normalization in `__init__` above: a zero denominator raises immediately, and a negative denominator flips both signs (multiplying numerator and denominator by -1), so the minus sign always lives on the numerator and the denominator is always positive. That way `Fraction(1, -2)` and `Fraction(-1, 2)` are both stored as -1/2, and later comparisons and equality checks won't be thrown off by different spellings of the same value.

Note that these common operators are all binary operators, operating on two operands. During evaluation, Python calls the corresponding method on the left-hand operand. Taking addition as an example, when evaluating `f1 + f2`, Python calls the `__add__(self, other)` method of `f1`. In this call, `self` points to `f1`, and `other` points to `f2`.

The two operands do not need to be of the same type, as long as the left operand's `__add__` method handles the other type. For instance, we can modify the `__add__` method in the `Fraction` class to allow addition with an integer:

```python
from math import gcd

class Fraction:
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("Denominator cannot be 0!")
        if denominator < 0:
            # Normalize the sign: the minus sign always lives on the
            # numerator, and the denominator is always positive
            numerator, denominator = -numerator, -denominator

        common = gcd(numerator, denominator)
        self.numerator = numerator // common
        self.denominator = denominator // common

    def __add__(self, other):
        if isinstance(other, Fraction):
            new_numerator = self.numerator * other.denominator + other.numerator * self.denominator
            new_denominator = self.denominator * other.denominator
        elif isinstance(other, int):
            new_numerator = self.numerator + other * self.denominator
            new_denominator = self.denominator
        else:
            raise TypeError("Addition only supports Fraction or integer types")
        
        return Fraction(new_numerator, new_denominator)

    def __repr__(self):
        return f"{self.numerator}/{self.denominator}"
        
# Test code
frac1 = Fraction(1, 2)
frac2 = Fraction(3, 4)

result1 = frac1 + frac2  # Adding two Fraction instances
result2 = frac1 + 3      # Adding a Fraction instance and an integer

print(result1)           # Output:  5/4
print(result2)           # Output:  7/2
```

In the code above, the `__add__` method checks the type of the `other` parameter. If it is another fraction, it performs fraction addition; if it is an integer, it converts it to a common denominator and adds. This allows us to compute `frac1 + 3` directly. However, if we try to compute `3 + frac1`, it will raise a `TypeError`. This is because the `__add__` method of the built-in `int` object does not know how to handle a `Fraction` object. To support operations where our custom object is on the right-hand side (e.g., `3 + frac1`), we can implement the reflected arithmetic method `__radd__`:

```python
    # Handle the case of 3 + frac1
    def __radd__(self, other):
        # Addition is commutative, so just call __add__ directly
        return self.__add__(other)
```

### Comparison Operators

Comparison magic methods allow you to redefine comparison behaviors between objects. Common comparison magic methods include:

* `__eq__(self, other)`: Defines equality behavior for the `==` operator.
* `__ne__(self, other)`: Defines inequality behavior for the `!=` operator.
* `__lt__(self, other)`: Defines less-than behavior for the `<` operator.
* `__le__(self, other)`: Defines less-than-or-equal behavior for the `<=` operator.
* `__gt__(self, other)`: Defines greater-than behavior for the `>` operator.
* `__ge__(self, other)`: Defines greater-than-or-equal behavior for the `>=` operator.

We can extend our simplified `Fraction` class with these comparison magic methods to compare the relative values of two fractions. Two points of craft first: you don't have to hand-write all six comparison methods. The standard library's `functools.total_ordering` decorator derives the rest from `__eq__` plus any one ordering method (usually `__lt__`), so we only write those two. And there is a rule for unfamiliar types: don't force the computation and don't just raise — return `NotImplemented`. That tells Python "I can't handle this; ask the other object, or fall back to the default rules." For example, `Fraction(1, 2) == "hello"` should be `False`, not a crash from trying to read a `numerator` attribute off a string.

```python
from functools import total_ordering
from math import gcd

@total_ordering
class Fraction:
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("Denominator cannot be 0!")
        if denominator < 0:
            numerator, denominator = -numerator, -denominator

        common = gcd(numerator, denominator)
        self.numerator = numerator // common
        self.denominator = denominator // common

    def __eq__(self, other):
        if not isinstance(other, Fraction):
            return NotImplemented
        return self.numerator == other.numerator and self.denominator == other.denominator

    def __lt__(self, other):
        if not isinstance(other, Fraction):
            return NotImplemented
        # Comparing a/b with c/d becomes a*d < c*b
        # (denominators are normalized positive, so the inequality never flips)
        return self.numerator * other.denominator < other.numerator * self.denominator

    def __hash__(self):
        # Must stay consistent with __eq__: equal fractions, equal hashes
        return hash((self.numerator, self.denominator))

    def __repr__(self):
        return f"{self.numerator}/{self.denominator}"

# Test
f1 = Fraction(1, 2)  # 1/2
f2 = Fraction(3, 4)  # 3/4

print(f1 == f2)  # False
print(f1 < f2)   # True
print(f1 <= f2)  # True (derived by total_ordering)
print(f1 > f2)   # False (same)
print(f1 >= f2)  # False (same)
print(f1 != f2)  # True (__ne__ defaults to negating __eq__)
print(f1 == "hello")  # False, not an error
```

Hidden in here is the eq/hash contract, and it must be stated plainly: as soon as a class defines `__eq__`, Python automatically sets that class's `__hash__` to `None`, and its instances become unhashable — they cannot go in a `set` or serve as `dict` keys. This is protection, not punishment: the hashing rule is "equal objects must have equal hashes," and the default hash is based on object identity, which no longer matches our new notion of equality, so Python disables it rather than let it silently misbehave. To make instances hashable again, explicitly define `__hash__` as above, and keep it consistent with `__eq__` (here, because fractions are reduced and denominators are positive, equal fractions necessarily share the same numerator and denominator, so hashing the pair works). Conversely, if an object is mutable and its equality can change over time, don't define `__hash__` at all — leave it unhashable rather than risk putting it in a `set` and never finding it again.

### Type Conversion

Type conversion magic methods customize how objects are cast into built-in types. Python's built-in type conversion functions delegate to these methods. Common ones include:

* `__int__(self)`: Called when invoking `int(obj)`.
* `__float__(self)`: Called when invoking `float(obj)`.
* `__bool__(self)`: Called when invoking `bool(obj)` (e.g., in conditional checks).

Let's add type conversion methods to our `Fraction` class to support converting a fraction to an integer, a floating-point number, or a boolean. One trap to name up front: `int()` truncates toward zero (it simply drops the fractional part), while `//` is floor division (rounding toward negative infinity). For positive numbers they agree; for negative numbers they part ways: `int(-1.5)` is `-1`, but `-3 // 2` is `-2`. So `__int__` must not lazily be written as `self.numerator // self.denominator` — it has to follow the truncation rule.

```python
from math import gcd

class Fraction:
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("Denominator cannot be 0!")
        if denominator < 0:
            # Normalize the sign: the minus sign always lives on the
            # numerator, and the denominator is always positive
            numerator, denominator = -numerator, -denominator
        common = gcd(numerator, denominator)
        self.numerator = numerator // common
        self.denominator = denominator // common

    def __int__(self):
        # int() truncates toward zero; it does not floor.
        # Divide the absolute value, then put the sign back.
        quotient = abs(self.numerator) // self.denominator
        return quotient if self.numerator >= 0 else -quotient

    def __float__(self):
        # Convert to float
        return self.numerator / self.denominator

    def __bool__(self):
        # If the fraction is not 0, it is True, otherwise False
        return self.numerator != 0

    def __str__(self):
        return f"{self.numerator}/{self.denominator}"

# Test
f = Fraction(3, 4)
print(int(f))     # 0
print(float(f))   # 0.75
print(bool(f))    # True, because 3/4 is not 0

print(int(Fraction(-3, 2)))  # -1, truncation toward zero; // would give -2, which is wrong
print(Fraction(3, -2))       # -3/2, the denominator's sign is normalized onto the numerator

f_zero = Fraction(0, 1)
print(bool(f_zero))  # False, because the numerator is 0
```

`__bool__` also has a fallback rule worth remembering: if a class does not define `__bool__`, Python falls back to `__len__` to decide truthiness — nonzero length is `True`, zero length is `False`. So the container class in the next section is falsy when empty even without a `__bool__`. If neither method is defined, instances are always `True`.

## Data Structures

Container magic methods allow custom objects to behave like Python's built-in collection types (such as lists, tuples, or dictionaries). Here are some common container magic methods:

* `__len__(self)`: Returns the number of elements in the container, corresponding to the built-in `len()` function.
* `__getitem__(self, key)`: Retrieves an element using key or index access, corresponding to `obj[key]`.
* `__setitem__(self, key, value)`: Assigns a value using key or index access, corresponding to `obj[key] = value`.
* `__delitem__(self, key)`: Deletes an element from the container, corresponding to `del obj[key]`.
* `__contains__(self, item)`: Checks if an item exists in the container, corresponding to the `item in obj` expression.
* `__iter__(self)`: Returns an iterator over the container's elements, corresponding to the `iter(obj)` function.

Suppose we want to create a custom `SortedList` class that behaves like a standard Python list, with the restriction that its internal data remains sorted at all times. For simplicity, we will wrap a standard list internally, even though sorting on every modification is inefficient:

```python
class SortedList:
    def __init__(self, initial_data=None):
        self.data = sorted(initial_data) if initial_data is not None else []

    def __len__(self):
        return len(self.data)

    def __getitem__(self, index):
        return self.data[index]

    def __setitem__(self, index, value):
        self.data[index] = value
        self.data.sort()

    def __delitem__(self, index):
        del self.data[index]

    def __contains__(self, value):
        return value in self.data

    def append(self, value):
        self.data.append(value)
        self.data.sort()

    def __iter__(self):
        return iter(self.data)

    def __repr__(self):
        return repr(self.data)

# Test
lst = SortedList([3, 1, 2])
print(lst)           # [1, 2, 3]
lst.append(0)
print(lst)           # [0, 1, 2, 3]
lst[1] = 5           # Change the value of the second element to 5, then the data is re-sorted
print(lst)           # [0, 2, 3, 5]
del lst[2]
print(lst)           # [0, 2, 5]
```


## Attribute Access

Attribute access magic methods allow you to customize how attributes are retrieved, modified, or deleted on an object. The key methods are:

* `__getattr__(self, name)`: Invoked only when attempting to access an attribute that does not exist on the object.
* `__setattr__(self, name, value)`: Invoked whenever an attribute is set on the object (e.g., `obj.name = value`).
* `__delattr__(self, name)`: Invoked when attempting to delete an attribute (e.g., `del obj.name`).
* `__getattribute__(self, name)`: Invoked for *any* attribute access on the object, regardless of whether the attribute exists.

Suppose we want to create a class that keeps a history of all modifications to its attributes, while also preventing certain forbidden attribute names from being set:

```python
class HistoricalAttributes:
    def __init__(self):
        # Use super().__setattr__ to bypass custom logic and prevent initialization crashes
        super().__setattr__('_history', {})
        super().__setattr__('_forbidden_attributes', ["forbidden", "history"])

    def __setattr__(self, name, value):
        # At this point self._history already safely exists
        if hasattr(self, '_forbidden_attributes'):
             if name in self._forbidden_attributes:
                raise AttributeError(f"'{name}' is a read-only attribute.")
            
        # Record history
        if name not in self._history:
            self._history[name] = []
        self._history[name].append(value)
        
        super().__setattr__(name, value)

    def history_of(self, name):
        # Return the history of an attribute
        return self._history.get(name, [])

# Test
obj = HistoricalAttributes()
obj.x = 10
obj.x = 20
obj.y = 5
print(obj.history_of('x'))  # Output: [10, 20]
print(obj.history_of('y'))  # Output: [5]
# obj.forbidden = 99        # Raises AttributeError: 'forbidden' is a read-only attribute.
```



## Context Management

Context managers, used with the `with` statement, guarantee that setup and cleanup operations (like opening/closing files, acquiring/releasing locks, or establishing/terminating database connections) are executed reliably, even if errors occur inside the block. The context manager protocol consists of two methods:

* `__enter__(self)`: Executed when entering the `with` block. The value returned by this method is bound to the target variable in the `as` clause.
* `__exit__(self, exc_type, exc_value, traceback)`: Executed when exiting the `with` block. If the block exited cleanly, all three exception arguments are `None`. If an exception occurred, these arguments carry the exception's type, value, and traceback. Returning `True` from this method suppresses the exception; returning `False` (or `None`) allows the exception to propagate normally.

Suppose we want to create a custom timer class that tracks the execution time of a code block:


Use the right clock for timing: `time.perf_counter()` is a monotonic clock that only ever moves forward, purpose-built for measuring intervals. Don't time with `time.time()` — that is the wall clock (calendar time), and clock synchronization or a manual time change can make it jump backwards, producing elapsed times that can even be negative.

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self  # This self will be used by the with statement's as clause

    def __exit__(self, exc_type, exc_value, traceback):
        self.end = time.perf_counter()
        print(f"Elapsed time: {self.end - self.start:.2f} seconds")
        return False  # If an exception occurs, do not suppress it

# Usage example
with Timer() as t:
    for _ in range(1000000):
        pass

# Output similar to: Elapsed time: 0.13 seconds
```

## Common Attributes

* `__dict__`: A dictionary containing all of the object's writable attributes. By default, Python uses this dictionary to store instance variables, allowing attributes to be added or modified dynamically at runtime.

```python
class MyClass:
    def __init__(self, x, y):
        self.x = x
        self.y = y

obj = MyClass(1, 2)
print(obj.__dict__)  # Output: {'x': 1, 'y': 2}

obj.value = 3        # Add a new attribute to the object
print(obj.__dict__)  # Output: {'x': 1, 'y': 2, 'value': 3}
```

* `__slots__`: A class-level variable (usually a tuple or list of strings) that specifies the only attributes instances of the class are allowed to have. By defining `__slots__`, Python avoids creating the `__dict__` dictionary for each instance, which significantly reduces memory usage.

```python
from math import gcd

class Fraction:
    __slots__ = ('numerator', 'denominator')
    
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("Denominator cannot be 0!")
        if denominator < 0:
            # Normalize the sign: the minus sign always lives on the
            # numerator, and the denominator is always positive
            numerator, denominator = -numerator, -denominator

        common = gcd(numerator, denominator)
        self.numerator = numerator // common
        self.denominator = denominator // common

# Test
f = Fraction(1, 2)  # 1/2

# The following code will raise an error, because __slots__ restricts to only 'numerator' and 'denominator'
# f.value = 3
```    
    
In the above example, we can only set the numerator and denominator attributes for Fraction instances. Attempting to set other attributes will raise an AttributeError.

`__slots__` has a few pitfalls worth stating up front:

* A subclass that doesn't declare `__slots__` gets `__dict__` back: its instances can once again grow arbitrary attributes, and the memory savings evaporate. To keep the benefit, every subclass must declare its own `__slots__` (listing only the new attribute names, not repeating the parent's). Declaring `__slots__ = ()` in a subclass is fine too — it means "no new slots."
* Weak references are restricted: by default, an instance with `__slots__` cannot be weakly referenced (`weakref.ref(obj)` raises), unless `'__weakref__'` is included in `__slots__`. Likewise, include `'__dict__'` if you want a dictionary back — though that rather defeats the purpose.
* Multiple inheritance has a layout-conflict restriction: if several base classes have non-empty `__slots__`, Python cannot assemble the subclass instance layout and raises immediately (`TypeError: multiple bases have instance lay-out conflict`). With multiple inheritance, typically only one base may have non-empty slots; the others must have no slots or empty ones.
* The modern spelling: for a data class, don't hand-write `__slots__` — use `@dataclass(slots=True)` and get the field declarations and the slots in one go:

```python
from dataclasses import dataclass

@dataclass(slots=True)
class Point:
    x: float
    y: float

p = Point(1, 2)
# p.z = 3   # Raises AttributeError: there is no such slot
```
        

* `__doc__`: Stores the docstring (documentation string) defined at the top of the class, function, or module.

```python
class MyClass:
    """This is a docstring for MyClass."""
    pass

print(MyClass.__doc__)  # Output: This is a docstring for MyClass.
```

* `__name__`: The name of the class, function, method, generator, or module.

```python
print(MyClass.__name__)  # Output: MyClass
```

* `__module__`: The name of the module in which the class or function was defined (e.g., `__main__` or a library name).

```python
print(MyClass.__module__)  # Typically outputs: __main__
```

* `__bases__`: A tuple containing the direct base classes of a class (used for inheritance inspection).

```python
class Parent:
    pass

class Child(Parent):
    pass

print(Child.__bases__)  # Output: (<class '__main__.Parent'>,)
```

* `__class__`: A reference to the class object that the instance belongs to.

```python
obj = MyClass()
print(obj.__class__)  # Output: <class '__main__.MyClass'>
```
