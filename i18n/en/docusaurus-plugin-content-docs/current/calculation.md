# Basic Mathematical Operations

The inhabitants of Pythora frequently use Python as a calculator. When handling large datasets or performing quick calculations, Python is often more convenient than a standard calculator. It supports basic arithmetic (addition, subtraction, multiplication, and division) as well as advanced operations like exponentiation, modulo, and floor division.

## Integers

### Basic Arithmetic

Python's integer operations mirror standard mathematical notation. For example, basic addition and subtraction are written as:

```python
print(3 + 2) # Output: 5
print(5 - 2) # Output: 3
```

Like most programming languages, Python uses an asterisk (`*`) for multiplication and a forward slash (`/`) for division. In older versions (Python 2), dividing two integers with `/` performed integer truncation. In modern Python 3, however, `/` always performs float division (e.g., `8 / 2` yields `4.0`). To perform integer division (ignoring the remainder), use the double slash (`//`). Modulo (getting the remainder) is done with `%`, and exponentiation ($x^y$) is written with a double asterisk (`**`):

```python
print(4 * 3) # Output: 12
print(8 / 3) # Output: 2.666...

print(8 // 3) # Output: 2
print(8 % 3)  # Output: 2
print(2 ** 4) # Output: 16
```

The `+` and `-` symbols also act as unary operators to specify positive or negative signs (e.g., `+2`, `-5`). What do you think the following lines will output?

```python
print(2*-5)          # Output: -10
print(1+++2)         # Output: 3
print(1+-+-+-+-+2)   # Output: -1
```

Unary minus combined with the power operator `**` follows a rule that trips up many people: `**` binds more tightly than a minus sign on its left, but less tightly than a minus sign on its right. So `-2**2` means `-(2**2)` and equals -4, not 4; to square negative two you must add parentheses yourself, `(-2)**2`. Meanwhile `2**-2` means 2 to the power of -2 and equals 0.25, no parentheses needed:

```python
print(-2**2)     # Output: -4
print((-2)**2)   # Output: 4
print(2**-2)     # Output: 0.25
```

Floor division `//` and modulo `%` with negative numbers also defy first intuition. Python's `//` rounds toward negative infinity (floor), not toward zero, and the sign of `a % b` follows the divisor. The two always satisfy `a == (a//b)*b + a%b`:

```python
print(-8 // 3)        # Output: -3, not -2
print(-8 % 3)         # Output: 1, not -2
print(divmod(-8, 3))  # Output: (-3, 1); divmod returns quotient and remainder together
```

`divmod(a, b)` computes `a//b` and `a%b` in one go and returns them as a pair — the convenient choice when you need both.

### Number Bases

Python supports representing integers in several number bases. Decimal (base-10) is the default and has no prefix, e.g., `42`.

Binary (base-2) integers are prefixed with `0b` or `0B`. For example, `0b101010` equals decimal `42`.

Octal (base-8) integers are prefixed with `0o` or `0O`. For example, `0o52` equals decimal `42`.

Hexadecimal (base-16) integers are prefixed with `0x` or `0X`. For example, `0x2A` equals decimal `42`.

You can convert an integer into a string representation in a specific base using these built-in functions:

* `bin(x)`: Converts an integer `x` to a binary string.
* `oct(x)`: Converts an integer `x` to an octal string.
* `hex(x)`: Converts an integer `x` to a hexadecimal string.
* `int(string, base)`: Parses a string representation of a number into an integer. If the string contains a base prefix (like `0x` or `0b`), you can pass `base=0` to let Python detect the base automatically.

For example:

```python
x = 42
print(bin(x))  # Output: '0b101010'
print(oct(x))  # Output: '0o52'
print(hex(x))  # Output: '0x2a'

y = '0b101010'
print(int(y, 0))  # Output: 42; base 0 means auto-detect the base from the prefix
```

You can also use `int()` to convert floating-point numbers or numeric strings into integers. Numeric literals may contain underscores as digit separators for readability; they are ignored, so `1_000_000` is one million and `0xFF_FF` is also legal.

One limit worth knowing: converting between integers and strings is capped at 4300 decimal digits by default, beyond which Python raises `ValueError`. This is a security guard against denial-of-service attacks using absurdly long digit strings; normal code never comes close. If you truly need more, `sys.set_int_max_str_digits()` adjusts the limit.

## Floats

### Basic Arithmetic

Floating-point numbers (floats) represent real numbers with fractional parts. Their arithmetic is identical to integers, but the output will be a float. For example:

```python
print(3.0 + 2.5)  # Output: 5.5
print(5.5 - 2.5)  # Output: 3.0
print(4.0 * 3.0)  # Output: 12.0
print(8.0 / 3.0)  # Output: 2.666...
```

### Notation

Floats can be written in two ways. The most common is standard decimal notation (e.g., `3.14`, `0.001`, `4.0`).
For extremely large or small numbers, you can use scientific notation, employing `e` or `E` to represent powers of 10. E.g., `2.5e2` is $2.5 \times 10^2 = 250.0$, and `1.23E-3` is $1.23 \times 10^{-3} = 0.00123$.

### Special Values

Python floats include three special values defined by the IEEE 754 standard: `inf` (positive infinity), `-inf` (negative infinity), and `nan` (Not a Number, representing undefined or unrepresentable numerical results).

They follow specific arithmetic rules:
- `inf + positive number = inf`
- `inf - positive number = inf`
- `-inf + negative number = -inf`
- `inf + (-inf) = nan` (adding positive and negative infinity is mathematically undefined)
- `inf * 0 = nan`

Consider the following program:

```python
positive_infinity = float("inf")
negative_infinity = float("-inf")
print(positive_infinity + negative_infinity)  # Output: nan
```

Here, `float()` is a built-in function that converts numeric strings or other number types into floats:

```python
print(float(7))       # Output: 7.0
print(float("3.14"))  # Output: 3.14
```

### Rounding Errors

Floating-point math can lead to unexpected rounding errors. Because computers store numbers in binary, certain decimal values (like `0.1` and `0.2`) cannot be represented with perfect precision. E.g.:

```python
print(0.1 + 0.2)  # Output: 0.30000000000000004 instead of 0.3
```

Because of this, you should never compare floating-point numbers directly for exact equality (`==`). Instead, check if their difference falls within a tiny tolerance threshold.

When a task demands exact decimal arithmetic (money is the classic case), use `decimal.Decimal` from the standard library: it follows decimal rules, so `Decimal("0.1") + Decimal("0.2")` is exactly `Decimal("0.3")`. When you want exact fractions instead, there is `fractions.Fraction`: `Fraction(1, 3) + Fraction(1, 6)` equals `Fraction(1, 2)`. Both are slower than float, so use them only when exactness matters.

## Advanced Mathematical Operations

Beyond basic arithmetic, Python provides many built-in functions for numerical computation, such as `abs()`, `round()`, `max()`, `min()`, `sum()`, and others. These functions are highly intuitive:

```python
print(abs(-5))      # Output: 5, absolute value
print(round(2.6))   # Output: 3
print(round(2.5))   # Output: 2 (Note: Python 3 uses banker's rounding, where .5 rounds to the nearest even number)
print(round(3.5))   # Output: 4
```

For advanced math operations, Python provides the built-in `math` and `statistics` libraries. For example, you can calculate the square root of a number using `math.sqrt()`:

```python
import math
print(math.sqrt(2.3))  # Output: 1.51657508881031
```

## Bitwise Operators

Integers can also be manipulated bit by bit in binary. The six operators are:

* `&` bitwise AND: a result bit is 1 only where both operands have 1.
* `|` bitwise OR: a result bit is 1 where either operand has 1.
* `^` bitwise XOR: a result bit is 1 where the operands differ, 0 where they match.
* `~` bitwise NOT: flips every bit. Note that `~x` equals `-x - 1`, so `~5` is -6.
* `<<` left shift: shifts all bits left, equivalent to multiplying by a power of two.
* `>>` right shift: shifts all bits right, equivalent to floor-dividing by a power of two.

```python
print(5 & 3)    # Output: 1    (101 & 011 = 001)
print(5 | 3)    # Output: 7    (101 | 011 = 111)
print(5 ^ 3)    # Output: 6    (101 ^ 011 = 110)
print(~5)       # Output: -6
print(5 << 2)   # Output: 20   (equivalent to 5 * 4)
print(20 >> 2)  # Output: 5    (equivalent to 20 // 4)
```

Bitwise operations show up when handling flag bits, permission masks, and protocol fields; everyday business code rarely needs them, so recognizing them is enough. Do not confuse `&` and `|` with the logical operators `and` and `or`: the bitwise ones compute per bit and never short-circuit, while the logical ones look at overall truthiness and do short-circuit.

## Complex Numbers

Python supports complex numbers out of the box. They are written by appending a `j` or `J` to specify the imaginary part:

```python
print((3 + 4j) + (2 - 3j))  # Output: (5+1j)
print((3 + 4j) - (2 - 3j))  # Output: (1+7j)
print((3 + 4j) * (2 - 3j))  # Output: (18-1j)
print((3 + 4j) / (2 - 3j))  # Output: (-0.46153846153846156+1.3076923076923077j)
```

Note that standard functions in the `math` library only accept real numbers. To perform operations on complex numbers, use the `cmath` (complex math) library:

```python
import cmath
print(cmath.sqrt(2+3j))  # Output: (1.6741492280355401+0.8959774761298381j)
```

## Booleans

Booleans represent truth values: `True` and `False`. Under the hood, Python treats booleans as a subclass of integers, where `True` is equivalent to `1` and `False` is equivalent to `0`.

### Data Comparison

Comparing values returns a boolean result. The standard comparison operators are:

These include: greater than (`>`), less than (`<`), greater than or equal to (`>=`), less than or equal to (`<=`), equal to (`==`), and not equal to (`!=`).

```python
print(5 > 3)    # Output: True
print(2 < 8)    # Output: True
print(7 >= 7)   # Output: True
print(4 <= 10)  # Output: True
print(6 == 6)   # Output: True
print(5 != 5)   # Output: False
```

A common beginner mistake is using a single equals sign (`=`) for comparison instead of a double equals sign (`==`). Fortunately, Python's parser will flag this as a syntax error.

These operators also work on non-numeric types like strings, lists, and tuples, where comparison follows lexicographical (dictionary) order.

For example, `"apple" < "banana"` is `True`. String comparisons are case-sensitive and based on ASCII/Unicode character values, where uppercase letters have lower values than lowercase letters. Thus, `"apple" < "Banana"` is `False` (because ASCII `'a'` is `97` while `'B'` is `66`).

While Python automatically handles comparisons between mixed numeric types (like comparing an integer to a float), you cannot compare incompatible types (such as an integer and a string) without casting.

### Chained Comparisons

Python allows you to chain comparison operators to write intuitive range checks. For example, instead of writing `x > 1 and x < 2`, you can write `1 < x < 2`. Python evaluates chained comparisons from left to right: if the first comparison fails, the expression immediately returns `False` without evaluating the rest (short-circuiting).

You can chain any comparison operators together (e.g., `a < b <= c == d`):

```python
x = 21
y = 25

print(20 < x < y < 30)   # Output: True
```

Chained comparisons come with one easily overlooked guarantee: the middle expression is evaluated only once. In `1 < f() < 10`, `f()` is called a single time, not twice as the expansion `(1 < f()) and (f() < 10)` would suggest. That matters when the middle expression has side effects or is expensive.

Although some other operators can also be used in chained comparisons, doing so often reduces code readability and is therefore not recommended.

### Floating-Point Equality

As mentioned earlier, due to binary representation, floats can suffer from rounding errors. Comparing them directly using `==` is risky. To safely compare two floats for equality, verify whether their absolute difference is less than a tiny tolerance value (typically called epsilon):

```python
epsilon=1e-9

x = 0.1 + 0.2
y = 0.3

print(x == y)                # Output: False
print(abs(x - y) < epsilon)  # Output: True
```

In the example above, `abs()` is a built-in function that returns the absolute value of the input data. The logic of the comparison is: if the difference between `x` and `y` is less than `epsilon`, they are considered "equal." Choosing an appropriate epsilon value is important. For most applications, `1e-9` or `1e-12` is usually sufficient.

For convenience, Python's `math` module provides a built-in function, `math.isclose()`, designed specifically for this purpose:

```python
import math
print(math.isclose(0.1 + 0.2, 0.3)) # Output: True
```

### Comparing Special Values

In IEEE 754 arithmetic, `nan` represents an undefined numerical result. Comparing `nan` with any value (even itself) using `==` always yields `False`. Any math operation involving `nan` returns `nan`. To check if a variable is `nan`, use `math.isnan()`:

```python
positive_infinity = float("inf")
negative_infinity = float("-inf")
not_a_number = float("nan")

print(positive_infinity == positive_infinity)         # Output: True
print(positive_infinity == positive_infinity + 100)   # Output: True
print(not_a_number == not_a_number)                   # Output: False
```

### Comparing Variable References

While `==` compares the *values* of two objects (e.g., `a == b`), you sometimes need to check if two variables point to the *exact same object in memory*.

The built-in `id()` function returns an object's identity number. If two variables share the same ID, they reference the same object. (In CPython, `id()` happens to return the object's memory address, but that is merely a CPython implementation detail; the language only guarantees the value is unique and constant for the object's lifetime, so do not rely on it being an address.)

```python
a = None
b = [1,2]
c = [1,2]

print(id(None))  # Output: the address of the None data object
print(id(a))     # Output: same address as the previous line
print(id(b))     # Output: a different address
print(id(c))     # Output: yet another different address
```

The output of the program above may differ each time it runs, because the program may place data at different memory addresses on each run. But one hard rule holds: **two different objects that are alive at the same time always have different ids**. An id can only be reused by a new object after the old one has been reclaimed. So when comparing two variables that are both still alive, equal ids always mean the same object — collisions cannot happen by chance.

Instead of comparing IDs manually, you should use the `is` operator. The expression `x is y` is a cleaner equivalent to `id(x) == id(y)`. Its negation is `is not` — note that `is not` is a single operator, not `is` followed by `not`; likewise, the membership operator `not in` is a single operator. When reading `x is not y` or `x not in lst`, do not mentally split them apart:

```python
x = [1,2]    
y = [1,2]    
z = x

print(x == y)       # Output: True   indicates x and y have equal values
print(x is y)       # Output: False  indicates x and y point to different objects
print(x is z)       # Output: True   indicates x and z point to the same object
print(x is not y)   # Output: True   indicates x and y point to different objects
```

If `x is y` is `True`, then `x == y` is typically `True` as well (with the exception of `nan` objects, where `nan is nan` is `True` but `nan == nan` is `False`):

```python
not_a_number = float("nan")

print(not_a_number == not_a_number)       # Output: False, as specified by the IEEE 754 standard
print(not_a_number is not_a_number)       # Output: True

# The following line outputs True, but only because lists perform an optimization during comparison:
# if two elements point to the same object in memory (same id), they are considered equal directly
# without performing a value comparison.
print([not_a_number] == [not_a_number])   # Output: True
```

Certain objects in Python are singletons (only one instance exists in memory globally). The most famous is `None` (representing the absence of a value). Because there is only one `None` object, you should always check for it using `is None` or `is not None` instead of `== None`.

For performance reasons, Python reuses small immutable values (like short strings or small integers) behind the scenes. This optimization (called caching or interning) means independent variables with identical values might share the same memory address:

```python
x = "Pythora 星球"
y = "Pythora" + " " + "星球"

print(x is y)   # Returns True in most cases
```

However, this caching behavior is an internal implementation detail of CPython and is not guaranteed. The two common forms are the small-integer cache — CPython pre-caches the integers from -5 to 256, so with `a = 5; b = 5`, `a is b` is True, but with 1000 it may not be — and string interning, where identifier-like string literals are often merged into a single object. Both can change with the version or the exact way the code is written, so never rely on `is` to check for value equality; always use `==`. In fact, writing a literal next to `is`, as in `x is 5`, makes Python emit a `SyntaxWarning`, because you almost certainly meant `==`.

For mutable data types, Python generally allocates separate memory for separate objects to prevent changes to one from affecting the other. As noted above, an id may be reused, but only after the previous object has been reclaimed; while two objects are both alive, their ids are guaranteed to differ.

### Logical Operations

Logical operations evaluate conditions using boolean logic. They are commonly used to control program flow inside `if` statements and loops.

Here are the three basic boolean operators in Python:
* `and` operator: The result is `True` only when both operands are `True`.
* `or` operator: The result is `True` if at least one of the operands is `True`.
* `not` operator: Used to negate a boolean value.

For example:
```python
print(True and True)   # Result: True
print(True and False)  # Result: False
print(True or False)   # Result: True
print(False or False)  # Result: False
print(not True)        # Result: False
print(not False)       # Result: True
```

#### Booleans as Numbers

Because booleans are a subclass of integers, performing math on them coerces `True` to `1` and `False` to `0`:

```python
print(True + 1)       # Result: 2
print(False + 1)      # Result: 1
print(True - False)   # Result: 1
```

#### Other Data Types as Booleans

In Python, values of other data types can be evaluated as booleans. Values representing emptiness or zero are considered **falsy** (evaluate to `False`). These include `False`, `None`, `0`, `0.0`, empty strings `""`, empty lists `[]`, and empty dictionaries `{}`. All other values are **truthy** (evaluate to `True`):

```python
print(not "")     # Output: True
print(not "abc")  # Output: False
print(not 0)      # Output: True
print(not 3)      # Output: False
```

Python's `and` and `or` operators use short-circuit evaluation and return the actual operand value rather than a strict boolean:
* `and`: returns the first falsy value, or the last value if all are truthy.
* `or`: returns the first truthy value, or the last value if all are falsy.

For example:

```python
print(1 or 0)      # Output: 1
print(2 and 0)     # Output: 0
print(0 or [])     # Output: []
print(2 and [])    # Output: []
```

Note operator precedence: `not` binds less tightly than comparisons, so `not x is None` actually means `not (x is None)`. And `is not` is itself a single comparison operator, with the same precedence as `==` and `is`:

```python
print(False is not None)     # Output: True
print(False is (not None))   # Output: False
```

## Compound Assignment Operators

Compound assignment operators combine an arithmetic operation with assignment. For example, `a += 2` is shorthand for `a = a + 2`:

```python
a = 5
a += 2    # Equivalent to a = a + 2
print(a)  # Output: 7
```

Commonly used compound assignment operators in Python include:
- `+=` : Addition assignment
- `-=` : Subtraction assignment
- `*=` : Multiplication assignment
- `/=` : Division assignment
- `%=` : Modulo assignment (remainder of division)
- `//=` : Floor division assignment (quotient of division, ignoring remainder)
- `**=` : Exponentiation assignment
- `&=` : Bitwise AND assignment
- `|=` : Bitwise OR assignment
- `^=` : Bitwise XOR assignment
- `<<=` : Left shift assignment
- `>>=` : Right shift assignment

Unlike languages like C/C++ or Java, Python does not support unary increment or decrement operators like `i++` or `--i`. You must use `i += 1` or `i -= 1`. (Note that writing `++i` is syntactically valid in Python, but it acts as two unary positive signs and has no effect on the value of `i`).

While we are here, meet the assignment expression, nicknamed the walrus operator `:=`. Ordinary assignment is a statement and cannot appear where a value is expected; `:=` assigns inside an expression and yields the assigned value, as in `if (n := len(data)) > 10:`, which stores the length in `n` and then compares it, avoiding computing it twice. It suits this "compute once, use twice" pattern, but readability comes first — do not sprinkle it everywhere just because you can.

## Exercises
- Calculate the area and circumference of a circle with radius r.
- Write a program to convert an input temperature in Fahrenheit to Celsius.
