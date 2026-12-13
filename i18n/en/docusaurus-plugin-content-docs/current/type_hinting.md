# Type Hinting in Modern Python

In the early days of the planet Pythora, Python was renowned for its unrestrained "dynamic typing." Swordsmen back then executed their moves blazingly fast; they didn't care about the exact shape or length of a weapon (the variable type). As long as it could slash (had the required method), it was good enough for battle. This was the famous philosophy of "Duck Typing."

However, as the projects across various factions grew massively in scale, this unbridled freedom began to show its flaws. Writing code was fast, but maintaining it became a nightmare: is this `data` parameter supposed to be a list, a dictionary, or a custom object? Without reading through lines of source code or running into runtime crashes, it was impossible to be certain.

To solve this, Python introduced **Type Hinting** starting in version 3.5. It retains the flexibility of a dynamic language while bringing the rigor and self-documenting capabilities characteristic of statically typed languages.

## Dynamic Typing vs. Static Typing

Traditional Python code is dynamically typed, meaning variable types are only determined at runtime:

```python
def process_user(user_id):
    # Should user_id be an integer or a string here?
    return user_id * 2
```

If you pass the integer `3`, it returns `6`; if you pass the string `"3"`, it returns `"33"`. This ambiguity can easily plant hidden bugs.

With type hinting, the intent of the function becomes instantly clear:

```python
def process_user(user_id: int) -> int:
    return user_id * 2
```

Using the colon `:`, we annotate that `user_id` should be an integer, and with the arrow `->`, we specify that the function's return value is also an integer.

> **Note**: Type hints are just that—hints. The interpreter does not enforce them: pass a string where an `int` is annotated and the program runs exactly as it would have before (or crashes somewhere downstream). Their job is to help developers read code, to give IDEs (PyCharm, VS Code) precise completion and warnings, and to let static checkers catch mistakes before the code runs.
>
> That said, "the interpreter completely ignores annotations" is no longer accurate either. Since Python 3.14, annotations are **evaluated lazily** by default (PEP 649/749): defining a function or class no longer computes the annotation expressions immediately; they are evaluated only when someone actually reads them, so forward references no longer need quotes and imports get faster. And someone does read them—`dataclass` builds `__init__` from annotations, and Pydantic and FastAPI use them for data validation. We will draw this line carefully below: annotations themselves validate nothing; whoever reads them decides whether to enforce them.

## The Modern Spelling: Built-in Types First

Besides the basic `int`, `float`, `str`, and `bool`, real code constantly deals with container types. The good news is that modern Python spells these plainly: built-in types with square brackets for containers, and a vertical bar to combine possibilities—no need to haul capitalized names out of the `typing` module first.

### Lists and Dictionaries

We can state precisely what a list holds, and what types a dictionary's keys and values have:

```python
# A list containing strings
def get_user_names(user_ids: list[int]) -> list[str]:
    return [f"User_{uid}" for uid in user_ids]

# A dictionary mapping string keys to float values
def calculate_scores() -> dict[str, float]:
    return {"Alice": 95.5, "Bob": 88.0}
```

The same pattern covers `set[str]`, `tuple[str, int]` (fixed-length tuples), `tuple[int, ...]` (any number of same-typed items), and so on. Built-in generics have been available since Python 3.9, and they are what new code should use today.

### Multiple Possibilities: Join with a Bar

When a value can be one of several types, join them with `|`. The most common case is "maybe there is no result"—a union with `None`:

```python
def find_user(username: str) -> dict | None:
    if username == "admin":
        return {"id": 1, "role": "admin"}
    return None  # No match found
```

Seeing `dict | None` tells callers they must check for `None` before use, and the type checker will hold them to it. Variables can be annotated the same way: `result: int | None = None`.

While we are here, let us retire a widespread redundancy: `int | float` is usually unnecessary. In Python's type system, `int` is already considered compatible with `float`—passing an integer where `float` is annotated is perfectly legal. So an area function is simply `def square_area(side_length: float) -> float`; there is no need to list both. Save the bar for genuinely incompatible types, such as `str | bytes` or `dict | None`.

### Any Type and Callables: `Any` and `Callable`

When you genuinely don't care about a value's type, or are interfacing with untyped legacy code, `Any` acts as an escape hatch, telling the checker: "don't worry about this one." But it punches a hole in the type system, so avoid it when you can.

To pass a function as an argument—as in the higher-order functions from the functional programming chapter—use `Callable`. It now lives in `collections.abc`, alongside abstract container types like `Iterable` and `Mapping`:

```python
from collections.abc import Callable

# 'action' must be a function that takes a string and returns an int
def execute_task(task_name: str, action: Callable[[str], int]) -> int:
    print(f"Executing task: {task_name}")
    return action(task_name)
```

A useful habit: annotate parameters generously and return values precisely. If a function merely needs to iterate, annotate `Iterable[int]` rather than `list[int]`, so tuples and generators are welcome too; for the return value, write the concrete `list[int]` so callers know exactly what they are getting.

> **Compatibility footnote (you will meet these in older code)**: Before Python 3.9, built-in types could not be used as generics, so people imported capitalized `List[int]` and `Dict[str, float]` from `typing`; multiple possibilities were spelled `Union[int, float]`, and "maybe `None`" was `Optional[dict]` (equivalent to `dict | None`—note it means "may be `None`", not "the argument may be omitted"); `Callable` also came from `typing` back then. All of these still run and are everywhere in older projects. Learn to read them, but write the modern spellings above in new code.

## Advanced but Everyday

Beyond the basics, a handful of tools show up constantly in real projects. None of them is for showing off; each answers a specific awkward situation.

### Protocol: Duck Typing, Written Down for the Checker

Duck typing says "as long as it has the method, it works," but a type checker needs that method written down. `Protocol` does exactly that: it describes a shape without requiring inheritance.

```python
from typing import Protocol

class SupportsClose(Protocol):
    def close(self) -> None: ...

def shutdown(resource: SupportsClose) -> None:
    resource.close()
```

Anything with a `close()` method—a file, a network connection, a class of your own—can be passed to `shutdown`, with no shared base class required. This is the static version of duck typing: interfaces matched by structure, not by bloodline.

### TypedDict: A Blueprint for a Dictionary

JSON from an API or a parsed config file has fixed keys with fixed value types, yet it is still just a dict. `TypedDict` writes that structure down so the checker can catch misspelled keys:

```python
from typing import NotRequired, TypedDict

class UserDict(TypedDict):
    id: int
    name: str
    nickname: NotRequired[str]  # this key may be absent (Python 3.11+)

user: UserDict = {"id": 1, "name": "Alice"}
```

At runtime it remains a plain dict and validates nothing; it is a blueprint for the checker and for human readers. When the fields grow methods or need validation, graduate to a `dataclass` or a Pydantic model.

### Generics: The PEP 695 Syntax

A function that returns the first element of a list has a return type that depends on what the list holds—that is what generics are for. Since Python 3.12 (PEP 695), type parameters go in square brackets right after the function or class name:

```python
def first[T](items: list[T]) -> T:
    return items[0]

class Box[T]:
    def __init__(self, content: T):
        self.content = content

type UserId = int              # type alias, new spelling since 3.12
type Vector = list[float]
```

`first([1, 2, 3])` is inferred to return `int`, `first(["a"])` to return `str`—no need to paper over it with `Any`. In older code you will see the equivalent legacy spelling: `T = TypeVar("T")` followed by `def first(items: list[T]) -> T`, and aliases as plain assignments like `UserId = int`. Recognize those; write the bracket syntax in new code.

### Self: "An Instance of My Own Class"

Builder-style chainable methods and copy methods return "whatever class the caller belongs to"—and for a subclass, that must still be the subclass. `Self` (Python 3.11+) exists for exactly this:

```python
from typing import Self

class Query:
    def where(self, condition: str) -> Self:
        ...  # record the condition
        return self

class SortedQuery(Query):
    pass

q = SortedQuery().where("age > 18")  # q is inferred as SortedQuery, not Query
```

Annotate the return as `Query` instead, and the type information "downgrades" the moment a subclass calls the method; chaining a subclass-only method afterwards would draw a checker error.

### Literal: Only These Values, Please

When a parameter accepts only a few fixed strings, let the checker enforce it instead of burying it in documentation:

```python
from typing import Literal

def open_data(mode: Literal["r", "w"]) -> None:
    ...

open_data("r")   # fine
open_data("x")   # checker error: not one of the allowed values
```

`Literal` suits small value sets used in one place. When the set grows or travels across the codebase, promote it to an [enumeration](iterator#enumerations).

### Annotated: A Type with a Spec Sheet Attached

`Annotated` attaches metadata to a type: the checker looks at the type, runtime frameworks read the attached notes.

```python
from typing import Annotated
from pydantic import Field

Age = Annotated[int, Field(ge=0, le=150)]  # an int between 0 and 150
```

FastAPI uses this to declare query-parameter constraints, Pydantic to declare field validation rules—same pattern both times: the type is the type, the rules are the rules, written in one place.

### overload: Return Type Depends on the Argument

Some functions return different types depending on what they were passed. `@overload` lets you spell out each combination, and the checker picks the matching one:

```python
from typing import overload

@overload
def parse(raw: str) -> int: ...
@overload
def parse(raw: None) -> None: ...
def parse(raw: str | None) -> int | None:
    return int(raw) if raw is not None else None
```

The first two lines are a "signature menu" for the checker; the last definition is the real implementation. Without overloads, the return would have to be `int | None`, forcing every caller to check for `None` even when they plainly passed a string.

### Final: This Name Shall Not Be Reassigned

Writing constants in UPPER_CASE is only a convention; `Final` turns it into a rule the checker enforces:

```python
from typing import Final

MAX_RETRIES: Final = 3
MAX_RETRIES = 5  # checker error: cannot assign to a Final
```

As ever, this constrains static checking only—the interpreter will not stop you at runtime. That boundary is the subject of the next section.

## Annotations Don't Validate—But Someone Reads Them

This is the point beginners most often get wrong, so it deserves its own section: **writing an annotation does not give you runtime validation.**

```python
def greet(name: str) -> str:
    return "Hello " + name

greet(123)  # the interpreter doesn't object; it fails later, at the concatenation
```

`dataclass` behaves the same way: it reads annotations to generate `__init__`, but it does not check types—if a dataclass `User` declares `id: int`, then `User(id="3")` happily stores the string. Actual validation is done by libraries like Pydantic, which deliberately read the annotations and check and convert incoming data against them:

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int

print(User(id="3"))    # Output: id=3 — the string was converted to an int
User(id="abc")         # raises ValidationError: it cannot be converted
```

FastAPI's request validation is built on Pydantic. So when you hear "FastAPI validates automatically using type hints," understand where the credit belongs: with the framework that reads the annotations, not with the annotations themselves. An annotation is a contract written for people and tools; whether that contract is enforced at runtime is up to whoever reads it.

## Static Type Checking: mypy, pyright, and ty

If the interpreter does not enforce annotations, how do we know the ones we wrote are correct? With static type checkers: they analyze the source before it runs and flag type mismatches that would otherwise become bugs. There are three main contenders today:

* **mypy**: the veteran, with the most mature ecosystem and the most plugins. Install it with `pip install mypy` and run `mypy .`; new projects can start in strict mode with `mypy --strict`, while existing ones tighten gradually.
* **pyright**: Microsoft's checker, the engine behind VS Code's Pylance language service—fast, with strong type inference and its own strict mode.
* **ty**: the new-generation checker from Astral, the makers of Ruff, built for speed; version 1.0 reached stable in December 2026. Projects already using Ruff can adopt it with little friction.

All three are configured in `pyproject.toml` (under `[tool.mypy]`, `[tool.pyright]`, and `[tool.ty]` respectively), next to the Ruff configuration, so the project's standards sit in one place. Don't agonize over the choice: use whichever your team already uses, or try ty or pyright for a new project. What matters is picking **one** and running it in CI, rather than letting three tools argue with each other.

Taking mypy as the example, suppose we have code with a type error:

```python
# test_types.py
def greet(name: str) -> str:
    return "Hello " + name

# ERROR: Passing an int instead of a str
greeting = greet(123)
```

Running `mypy test_types.py` reports the problem immediately, without executing the code:

```text
$ mypy test_types.py
test_types.py:6: error: Argument 1 to "greet" has incompatible type "int"; expected "str"
Found 1 error in 1 file (checked 1 source file)
```

## Summary

In modern collaborative Python development, type hinting has become an essential baseline skill. Whether it's FastAPI (which reads type hints to validate requests and generate documentation) or Pydantic (the well-known data validation library), modern frameworks are built on this mechanism—remember, the annotation is the contract, and validation is the work of whoever reads it.

Cultivating the habit of writing type hints not only supercharges your IDE's auto-completion capabilities but also leaves the clearest possible signposts for your teammates—and for your future self months down the line.
