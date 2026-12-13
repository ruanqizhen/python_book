# Dictionaries and Sets

## Creating a Dictionary

The dictionary (`dict`) is one of Python's most powerful built-in data types. In other languages, similar associative structures are known as maps, hash tables, or associative arrays.

### Using Curly Braces

A dictionary stores collections of key-value pairs. In a dictionary literal, the entire structure is enclosed in curly braces `{ }`, elements are separated by commas, and keys are separated from their corresponding values by a colon (`:`). To define a dictionary, write:

```python
# Create an empty dictionary
empty_dict = {}

# Create a dictionary with content
person = {
    "Name": "Jane Doe",
    "Age": 30,
    "City": "Pythora"
}
```

Points to note:
* Dictionary keys must be **hashable**: they must have a hash value that never changes during their lifetime. Integers, floats, and strings are hashable; lists, dictionaries, and sets are not, and cannot be keys. Note that "hashable" is not exactly "immutable": a tuple is immutable, yet `(1, [2])` is still unhashable because it contains a list, so it cannot be a key; conversely, an instance of an ordinary custom class can have its attributes modified, yet it is hashable by default (hashed by identity) and can be a key. The real requirement is only this: a key's hash and equality must not change while it is used as a key, or lookups would break.
* Keys are unique: adding a duplicate key overwrites its existing value.
* Values can be of any data type, including lists, tuples, or other dictionaries.
* A dictionary remembers the insertion order of its pairs, and iteration follows that order. This has been guaranteed by the language specification since Python 3.7 (CPython already behaved this way in 3.6), so you can rely on it; equality, however, ignores order: `{'a': 1, 'b': 2} == {'b': 2, 'a': 1}` is `True`.

### The dict() Function

The `dict()` function can be used to create a dictionary from other data structures.

You can create a dictionary by passing key-value pairs as keyword arguments to the `dict()` constructor:

```python
# Using keyword arguments
my_dict = dict(Name="Alice Smith", Age=25, City="New York")
```

Alternatively, you can pass a sequence of two-item collections (like a list of tuples) to `dict()`:

```python
# Using a list of (key, value) tuples
pairs = [("Name", "Bob Jones"), ("Age", 25), ("City", "New York")]
my_dict = dict(pairs)
```

If you have two separate lists—one containing keys and the other containing values—you can pair them together using the `zip()` function before passing them to `dict()`:

```python
keys = ["Name", "Age", "City"]
values = ["Charlie Brown", 25, "New York"]
my_dict = dict(zip(keys, values))
```

### Dictionary Comprehension

[Dictionary comprehension](comprehension#dictionary-comprehensions) is also a commonly used method for creating dictionaries, but it is slightly more complex. We will introduce it after covering some other foundational knowledge.

## Common Dictionary Operations

### Checking if a Key Exists

To check if a key exists in a dictionary, use the `in` operator (similar to list membership tests), which returns a boolean:

```python
person = {
    "Name": "David Miller",
    "Age": 43,
    "City": "New York"
}

if "Name" in person:
    print('The key "Name" exists in the dictionary.')
```

Under the hood, checking for key membership in a dictionary is extremely fast and far more efficient than searching a list.

### Accessing Values

Retrieve a value by placing its key inside square brackets, similar to list indexing:

```python
person = {
    "Name": "Ruan Qizhen",
    "Age": 30,
    "City": "New York"
}

print(person["Name"])  # Output: Ruan Qizhen
```

If you request a key that does not exist, Python raises a `KeyError`. (We cover exceptions and how to catch them in the [Exception Handling](exception) chapter.)

To avoid crashes, you can check key membership first, but a cleaner way is to use the `get()` method. If the key is not found, `get()` returns `None` instead of throwing an error. You can also specify a custom fallback value:

```python
person = {
    "Name": "Eva Davis",
    "Age": 20,
    "City": "Chicago"
}

# Using the get method; returns None if the key does not exist
gender = person.get('gender')
print(gender)  # Output: None

# Using the get method with a specified default value
gender = person.get('gender', 'Not Specified')
print(gender)  # Output: Not Specified
```

Accessing values by key is extremely fast because Python dictionaries are implemented using hash tables. We explore these optimizations in the [Data Structures and Algorithms](algorithm) chapter. For now, remember that finding a value via its key is a constant-time operation. Conversely, searching for a key by its value is very slow, as it requires scanning the entire dictionary.

If you need rapid bidirectional lookups between two unique datasets, create two separate dictionaries: one for forward lookup (e.g., mapping ID to Name) and one for reverse lookup (mapping Name to ID).

Because Python is dynamically typed, a single dictionary can mix keys of different types. Note that if two keys evaluate to equal values (like `1` and `1.0`), Python treats them as the same key.

Warning: Never use floats as dictionary keys. Because floating-point math suffers from precision limits (e.g., `0.1 + 0.2` does not equal `0.3`), looking up keys mathematically can fail unexpectedly:

```python
dic = {}
dic[0.3] = 'a'
dic[0.1+0.2] = 'b'
print(dic[0.3])      # Output: a
print(dic[0.1+0.2])  # Output: b    Due to floating-point precision, 0.1+0.2 is not equal to 0.3

dic[1.0] = 'c'
print(dic[1])        # Output: c    1.0 and 1 are the same key
```

### Adding or Modifying Key-Value Pairs

To add a new key-value pair or modify an existing one, assign a value to a key using square brackets:

```python
person = {
    "Name": "Frank Wilson",
    "Age": 30,
    "City": "New York"
}

# Update age
person["Age"] = 35
# Add occupation
person["Occupation"] = "Engineer"

print(person)
# Output: {'Name': 'Frank Wilson', 'Age': 35, 'City': 'New York', 'Occupation': 'Engineer'}
```

If the key is not in the dictionary, Python inserts it. If it is already present, Python overwrites the old value.

To assign a value only if a key is missing (preserving the value if the key is already present), use the `setdefault()` method. `setdefault()` searches for the key: if found, it returns its value; if not, it inserts the key with the specified default and returns that default:

```python
person = {
    "Name": "Grace Taylor",
    "Age": 30,
    "City": "New York"
}

# Using setdefault to set a default value for a non-existent key; here "Salary" does not exist
salary = person.setdefault('Salary', 50000)
print(salary)  # Output: 50000

# Using setdefault to get an existing value; here "City" already exists
city = person.setdefault('City', 'Magic City')
print(city)  # Output: New York

print(person)
# Output: {'Name': 'Grace Taylor', 'Age': 30, 'City': 'New York', 'Salary': 50000}
```

A classic use case for `setdefault()` is counting item occurrences:

```python
counts = {}
words = ['Apple', 'Banana', 'Apple', 'Orange', 'Banana', 'Apple']

for word in words:
    counts.setdefault(word, 0)
    counts[word] += 1

print(counts)  # Output: {'Apple': 3, 'Banana': 2, 'Orange': 1}
```

Here, `setdefault(word, 0)` initializes the count of a new word to `0` so we can safely increment it in the next line.

If you are storing simple counts or accumulators, you can also use `get()` to set a default value on the fly, which is often cleaner:

```python
counts = {}
words = ['Apple', 'Banana', 'Apple', 'Orange', 'Banana', 'Apple']

for word in words:
    counts[word] = counts.get(word, 0) + 1

print(counts)  # Output: {'Apple': 3, 'Banana': 2, 'Orange': 1}
```

We will cover default values extensively in the [Counting](counter) section.

What does the following statement produce?

```python
x, y = x[y] = {}, "a"
print(x)
```

The answer is `{'a': ({}, 'a')}` — more precisely, it prints `{'a': ({...}, 'a')}`, where `{...}` means the dictionary contains a reference to itself. The reason is the order of chained assignment: the right-hand side is evaluated first, giving the tuple `({}, "a")`, and then the targets are assigned from left to right. First `x, y` is unpacked, so `x = {}` and `y = "a"`; then `x[y] = ({}, "a")` runs, and by now `x` and `y` already have values, so the whole tuple is stored under `x["a"]` — and the tuple's first element is `x` itself, so the dictionary refers to itself. This is a puzzle about assignment order; never write code like this in practice.

### Deleting Key-Value Pairs

Delete a key-value pair from a dictionary using the `del` statement:

```python
person = {
    "Name": "Henry Harris",
    "Age": 50,
    "City": "Pythora"
}

del person["Age"]

print(person)  # Output: {'Name': 'Henry Harris', 'City': 'Pythora'}
```

### Getting All Keys and Values

To retrieve dictionary contents, use:
- `keys()`: returns a view of all keys.
- `values()`: returns a view of all values.
- `items()`: returns a view of all key-value pairs as tuples.

These return **view objects**, meaning they are dynamic and automatically reflect any updates or deletions made to the dictionary in real time:

```python
person = {
    "Name": "Henry Clark",
    "Age": 30,
    "City": "New York"
}

keys = person.keys()
print(keys)             # Output: dict_keys(['Name', 'Age', 'City'])
print(person.values())  # Output: dict_values(['Henry Clark', 30, 'New York'])
print(person.items())   # Output: dict_items([('Name', 'Henry Clark'), ('Age', 30), ('City', 'New York')])

del person["Age"]       # Delete a key-value pair from the dictionary; all dictionary views will reflect the change
print(keys)             # Output: dict_keys(['Name', 'City'])
```

Views are extremely useful for loops. To iterate only over values:

```python
person = {
    "Name": "Ivy Martin",
    "Age": 30,
    "City": "New York"
}

for value in person.values():
    print(value)
    
# Output: Ivy Martin  30  New York
```

To traverse keys and values together, iterate over `items()`:

```python
person = {
    "Name": "Jack Robinson",
    "Age": 30,
    "City": "New York"
}

for key, value in person.items():
    print(key, value)

# Output:
# Name Jack Robinson
# Age 30
# City New York
```

Warning: Never add or remove keys while iterating over a dictionary. Doing so raises a `RuntimeError`. If you need to modify keys during a loop, iterate over a static list copy of the keys instead: `for key in list(my_dict.keys()):`.

The `keys()` view also behaves like a set: it supports set operations. To find the keys two dictionaries have in common, for example, you do not need to convert to sets first — just intersect the views (the `items()` view supports this too when its pairs are hashable; the `values()` view does not):

```python
a = {'x': 1, 'y': 2}
b = {'y': 3, 'z': 4}
print(a.keys() & b.keys())  # Output: {'y'} — keys present in both dictionaries
print(a.keys() - b.keys())  # Output: {'x'} — keys only in a
```

### Unpacking

Like lists, dictionaries can be unpacked. The double asterisk (`**`) unpacks dictionary items as keyword arguments. Assuming `my_dict = {'a': 1, 'b': 2}`, the unpacking operation `**my_dict` yields `a=1, b=2`.

Unpacking can conveniently merge two dictionaries:

```python
dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}

merged_dict = {**dict1, **dict2}
print(merged_dict)  # Output: {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

Since Python 3.9, dictionaries also have dedicated merge operators, `|` and the in-place `|=`, which read more clearly and are now the preferred way to merge dictionaries:

```python
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 20, 'c': 3}

merged = dict1 | dict2   # a new dictionary; dict1 and dict2 are unchanged; on duplicate keys the right value wins
print(merged)            # Output: {'a': 1, 'b': 20, 'c': 3}
print(dict1)             # Output: {'a': 1, 'b': 2}

dict1 |= dict2           # merge in place, much like dict1.update(dict2)
print(dict1)             # Output: {'a': 1, 'b': 20, 'c': 3}
```

We discuss dictionary unpacking extensively in the [Functions](function#variable-length-arguments) chapter.

### Immutable Dictionaries (frozendict, Python 3.15+)

Python 3.15 adds a builtin `frozendict`: a mapping that cannot be modified after creation. When all keys and values are hashable, a `frozendict` is itself hashable, so it can serve as a dictionary key or be placed in a set — something a regular `dict` cannot do. Note that it is not a subclass of `dict`.

```python
config = frozendict(host="localhost", port=8080)
print(config)  # Output: frozendict({'host': 'localhost', 'port': 8080})

# config["port"] = 9090  # Raises TypeError: does not support modification

# When keys and values are hashable, it can be a key in another dictionary
cache = {frozendict(a=1): "hit"}
print(hash(frozendict(y=2, x=1)) == hash(frozendict(x=1, y=2)))  # Output: True
```

Typical uses are default configurations that must not be changed by accident, or treating a group of key-value pairs as a single key. Its relationship to `dict` mirrors that of `frozenset` to `set`: the mutable version for everyday reads and writes, the immutable version when you need a read-only guarantee or hashability.

## Common Dictionary Methods

Other common dictionary methods include:

- `update(another_dict)`: Merges key-value pairs from another dictionary, overwriting existing keys.
- `pop(key)`: Removes and returns the value of the specified key.
- `clear()`: Clears all items.
- `fromkeys(seq, value)`: Creates a dictionary using keys from a sequence, initialized to a shared default value.

For example:

```python
# Create an initial dictionary
my_dict = {'a': 1, 'b': 2, 'c': 3}

# Using the update method
another_dict = {'e': 5, 'f': 6}
my_dict.update(another_dict)
print(my_dict)                # Output: {'a': 1, 'b': 2, 'c': 3, 'e': 5, 'f': 6}

# Using the pop method
value = my_dict.pop('f')
print(value)                  # Output: 6
print(my_dict)                # Output: {'a': 1, 'b': 2, 'c': 3, 'e': 5}

# Using the clear method
my_dict.clear()
print(my_dict)                # Output: {}

# Using the fromkeys method
keys = ['a', 'b', 'c']
new_dict = dict.fromkeys(keys, 0)
print(new_dict) # {'a': 0, 'b': 0, 'c': 0}
```

Beware a `fromkeys` trap: every key shares the same default object. If the default is a mutable object such as a list or dictionary, changing one key's value changes all of them:

```python
groups = dict.fromkeys(['a', 'b'], [])
groups['a'].append(1)
print(groups)  # Output: {'a': [1], 'b': [1]} — both keys share one list!

# The right way: a dict comprehension gives each key its own list
groups = {key: [] for key in ['a', 'b']}
groups['a'].append(1)
print(groups)  # Output: {'a': [1], 'b': []}
```

So `fromkeys` is only safe when the default is immutable, such as a number, a string, or `None`.

## Comparison of the Four Core Containers

Python provides four core data containers: Lists, Tuples, Dictionaries, and Sets. Understanding their characteristics will help you select the right tool for the job. Python 3.15 adds an immutable dictionary (FrozenDict), the read-only counterpart of a dictionary (just as frozenset relates to set), which is also listed in the table below.

### Characteristics Comparison Table

| Container Type | Declaration Syntax | Ordered | Mutable | Duplicate Elements | Lookup/Retrieval Time Complexity | Typical Use Cases |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **List** | `[a, b, c]` | **Yes** | **Yes** | Allowed | $O(n)$ | Sequential data storage, frequent additions/deletions, dynamic queues |
| **Tuple** | `(a, b, c)` | **Yes** | **No** | Allowed | $O(n)$ | Structured records, multiple return values from functions, dictionary keys |
| **Dict** | `{k: v}` | **Yes** *(3.7+)* | **Yes** | Keys unique, values can repeat | **$O(1)$** | Fast key-value retrieval, JSON data parsing |
| **Set** | `{a, b, c}` | **No** | **Yes** | Elements unique | **$O(1)$** | Fast deduplication, mathematical set operations (intersection, union, difference) |
| **FrozenDict** *(3.15+)* | `frozendict({k: v})` | **Yes** | **No** | Keys unique, values can repeat | **$O(1)$** | Read-only configs; usable as a dict key when hashable |

### Key Points Explained

*   **Ordering**:
    *   **Lists** and **Tuples** are inherently ordered and can be accessed precisely by index (e.g., `arr[0]`).
    *   **Sets** are completely unordered and cannot be accessed by index.
    *   **Dictionaries** (from Python 3.7 onwards) have an underlying implementation that guarantees the iteration order matches the insertion order. However, they are still accessed by key rather than by integer index.
*   **Mutability**:
    *   **Lists**, **Dictionaries**, and **Sets** are mutable; elements can be added, modified, or deleted at any time.
    *   **Tuples** are absolutely immutable once created. Immutability makes tuples safer, faster to access, and allows them to be used as dictionary keys or set elements (because they are "hashable").
*   **Search Performance**:
    *   Finding an element in a **List** or **Tuple** (e.g., `x in arr`) requires traversing from start to end, resulting in linear time complexity **$O(n)$**. If the data volume reaches millions, the speed will significantly degrade.
    *   **Dictionaries** and **Sets** are implemented based on a **Hash Table**. Looking up a key or element (e.g., `key in dict` or `x in set`) only requires one hash calculation for positioning, giving constant time complexity **$O(1)$**. Their lookup speed is almost unaffected by the data size. Therefore, for scenarios requiring frequent lookups, dictionaries or sets should be the preferred choice.

## Sets

A set (`set`) is an unordered collection of unique elements, matching the mathematical concept of a set. It supports operations like union, intersection, and difference. Under the hood, sets are implemented similarly to dictionaries but only contain keys.
Each element in a set must be unique and **hashable** — the same requirement as for dictionary keys. Unlike mathematical sets, programming sets are mutable—you can add or remove elements after creation.

Note: If a tuple contains mutable objects (such as `(1, [2, 3])`), the tuple becomes unhashable and cannot be placed inside a set.

### Creating a Set

You can create a set using curly braces or the `set()` constructor:

```python
my_set = {1, 2, 3, 4}
print(my_set)  # Output: {1, 2, 3, 4}

my_list = [1, 2, 2, 3, 4, 4, 5]
my_set = set(my_list)
print(my_set)  # Output: {1, 2, 3, 4, 5}

# Create an empty set
empty_set = set()
```

Because elements must be unique, any duplicates are silently discarded. Remember: you cannot create an empty set using `{}` (which defines an empty dictionary). Use `set()` instead.

### Common Operations

Sets share dictionary lookup speeds. Common set operations include:

* Adding elements: Use the `add()` method.

```python
# Create an empty set
s = set()

# Using the add() method to add elements
s.add("Apple")
s.add("Banana")
s.add("Orange")

# Sets are unordered; print will show all elements, but the order is not guaranteed
print(s)  # Output: {'Apple', 'Banana', 'Orange'}
```

* Membership testing: Use the `in` keyword to check if an element exists in a set.

```python
s = set(['Apple', 'Banana', 'Orange'])

# Using the in keyword to check if an element exists in the set
if "Orange" in s:
    print("The set contains Orange") 
    
if "Orange" not in s:
    print("The set does not contain Orange") 
```

* Removing elements: `remove(x)` deletes `x` and raises a `KeyError` if it is not found. `discard(x)` deletes `x` but does not throw an error if the element is missing:

```python
s = set(['Apple', 'Banana', 'Orange'])

# Using the remove() method to delete an existing element
s.remove("Banana")
print(s)  # Output: {'Apple', 'Orange'}

# Attempting to use remove() on a non-existent element raises a KeyError
# To avoid this error, first check if the element exists
if "Banana" in s:
    s.remove("Banana")

# Using discard() to remove an element; no error is raised even if the element does not exist
s.discard("Banana")    # Since "Banana" has already been removed, this line has no effect
s.discard("Apple")
print(s)  # Output: {'Orange'}
```

* Length: Use the `len()` function to get the size of a set, i.e., the number of elements.

```python
s = set(['Apple', 'Banana', 'Orange'])

# Using len() to get the size of the set
print(len(s))  # Output: 3
```

### Mathematical Set Operations

Sets are often used for their mathematical operations, including:

* **Union**: The set containing all elements from both sets, using the `union()` method or the `|` operator.
* **Intersection**: The set of elements that belong to both sets, using the `intersection()` method or the `&` operator.
* **Difference**: The set of elements that belong to the first set but not the second, using the `difference()` method or the `-` operator.
* **Symmetric Difference**: The set of elements that are in either the first or second set, but not in both, using the `symmetric_difference()` method or the `^` operator.
* **Subset**: Checks whether all elements of the first set are also in the second set, using the `issubset()` method or the `<=` operator; a proper subset (subset but not equal) uses `<`.
* **Superset**: Checks whether the first set contains all elements of the second set, using the `issuperset()` method or the `>=` operator; a proper superset uses `>`.
* **Disjoint**: Checks whether two sets share no elements at all, using the `isdisjoint()` method.

Operation examples:

```python
# Define two sets
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

# Union
print(A.union(B))           # Output: {1, 2, 3, 4, 5, 6}
print(A | B)                # Output: {1, 2, 3, 4, 5, 6}

# Intersection
print(A.intersection(B))    # Output: {3, 4}
print(A & B)                # Output: {3, 4}

# Difference
print(A.difference(B))      # Output: {1, 2}
print(A - B)                # Output: {1, 2}

# Symmetric Difference
print(A.symmetric_difference(B))  # Output: {1, 2, 5, 6}
print(A ^ B)                # Output: {1, 2, 5, 6}

# Subset
print(A.issubset(B))        # Output: False
print({1, 2} <= A)          # Output: True — {1, 2} is a subset of A
print({1, 2} < A)           # Output: True — proper subset

# Superset
print(A.issuperset(B))      # Output: False
print(A >= {1, 2})          # Output: True — A is a superset of {1, 2}

# Disjoint
print(A.isdisjoint({7, 8})) # Output: True — no common elements
print(A.isdisjoint(B))      # Output: False — 3 and 4 are common
```

Here is a more practical example. Suppose we have two lists, one of friends and one of colleagues. We need to find people who are both friends and colleagues:

```python
# Friend list
friends = ["Alice", "Bob", "Charlie", "David"]

# Colleague list
colleagues = ["Eva", "Frank", "Alice", "Bob"]

# Using sets to find people who are both friends and colleagues
friends_set = set(friends)
colleagues_set = set(colleagues)
common = friends_set.intersection(colleagues_set)

print("People who are both friends and colleagues:", common)
```

### Immutable Sets: frozenset

Sets have an immutable counterpart, `frozenset`. Once created it cannot gain or lose elements, but it supports all the set operations above. Because it is immutable — and hashable when its elements are — a `frozenset` can be a dictionary key or an element of another set, which a plain `set` cannot:

```python
tags = frozenset(['python', 'programming'])
# tags.add('new tag')  # AttributeError: frozenset has no add method

# It can be used whole as a dictionary key
index = {frozenset(['a', 'b']): 'entries containing both a and b'}
print(index[frozenset(['b', 'a'])])  # Output: entries containing both a and b — order affects neither equality nor hash

print(tags | {'debugging'})  # a three-element frozenset; operations on frozensets return frozensets
```

Typical uses are a fixed set of options that must not be changed by accident, or treating a group of elements as a single key. Its relationship to `set` mirrors that of `frozendict` to `dict`, introduced earlier.

## Exercises

1. **Remove duplicates from a list**: Write a program that removes duplicate elements from a list and returns a list containing only unique elements.
2. **Find the maximum value in a dictionary**: Use a loop structure to find the maximum numerical value in a dictionary and return its corresponding key.
3. **Calculate the sum of all values in a dictionary**
4. **Print all subsets of a set**: For example, all subsets of the set `{1, 2}` are: the empty set `set()`, `{1}`, `{2}`, `{1, 2}`.
5. **Count word frequency**: Write a program that takes an English text as input and counts the number of occurrences of each word.
