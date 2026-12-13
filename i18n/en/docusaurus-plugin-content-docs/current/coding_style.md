# Code Style and Standards

## PEP 8 Guidelines

Python coding style broadly follows a style guide known as PEP 8. PEP 8, which stands for [Python Enhancement Proposal 8](https://peps.python.org/pep-0008/), is the official document describing conventions for writing Python code. It aims to improve the readability and consistency of Python codebases.

While the specification is highly detailed, here are some of the most important guidelines:

- **Indentation**: Use 4 spaces per indentation level. Tabs are discouraged.
- **Line Length**: PEP 8 recommends limiting lines to 79 characters, which makes code easier to read on small screens and allows side-by-side file comparison. Today's mainstream formatters (Black, Ruff), however, default to 88—we will discuss the 79-vs-88 trade-off below. Whichever you choose, wrap long expressions appropriately while keeping the logic coherent.
- **Blank Lines**: Surround top-level function and class definitions with two blank lines. Method definitions inside a class should be separated by a single blank line. You can also use single blank lines sparingly inside functions to separate logical sections.
- **Imports**: Put imports on separate lines. Group them in the following order: standard library modules, related third-party libraries, and local application/library-specific modules. Separate each group with a blank line. While you should import only one module per line, importing multiple specific components from a single module (e.g., `from subprocess import Popen, PIPE`) on a single line is acceptable. For slow-starting programs that depend on heavy libraries, Python 3.15's lazy imports (`lazy import`, see [Modules](module)) can defer the actual loading until first use.
- **Whitespace**: Use spaces around operators, such as assignment (`=`), comparison (`==`, `!=`), and arithmetic operators (`+`, `-`). However, avoid spaces around the `=` sign when used to indicate a keyword argument or default parameter value (e.g., `def func(key=value):`). Do not add spaces inside parentheses, brackets, or braces.
- **Comments**: Indent comments to the same level as the code they explain. Write comments as complete sentences. Capitalize the first letter of a comment unless it begins with a case-sensitive identifier. The first line of a function, class, or module should use a triple-quoted string (`"""..."""`) as a docstring to describe its purpose. Inline or block comments explaining code logic should use the `#` prefix.
- **Naming Conventions**: Class names should use PascalCase (CapitalizedWords). Function and variable names should use snake_case (lowercase words separated by underscores). Constants should be written in UPPER_CASE (all capital letters with underscores).
- **Statements**: Write only one statement per line. Do not use semicolons to combine multiple statements on a single line.

## Auto-formatting Code

Keeping style consistent by hand does not scale: an extra space here, a missing blank line there, and the codebase soon looks ragged. The modern approach is to hand style over to tools—and to know which of the two kinds of tool does what:

* **Linters** read your code and point out problems: unused imports, undefined names, style violations, and so on. They mostly *report*; some issues they can also fix automatically. The well-known Flake8, for example, is a linter—it is **not** a formatter and will not rearrange your code's layout.
* **Formatters** don't judge your code; they only handle layout—indentation, spacing, line breaks, quotes—rewriting it into a uniform shape at the press of a button. Black is the best-known example.

Projects used to install a whole chain of these: Flake8 for checking, isort for sorting imports, pyupgrade for modernizing old syntax, Black for formatting, with configuration scattered everywhere. The current de facto standard folds all of that into one tool: **Ruff**.

### Ruff: One Tool Instead of a Chain

Ruff is written in Rust and is dramatically fast—dozens of times faster than the traditional tools, so scanning a whole project takes a blink. It has two main commands, matching the two kinds of tool above:

```sh
pip install ruff        # with uv-managed projects: uv add --dev ruff

ruff check .            # lint: replaces Flake8 + isort + pyupgrade and friends
ruff check --fix .      # lint and auto-fix what can be fixed (sort imports, upgrade syntax, ...)
ruff format .           # format: Black-compatible style
ruff format --check .   # verify formatting without changing files; use this in CI
```

All configuration lives in `pyproject.toml` at the project root, versioned alongside the code, so everyone who clones the repo gets the same standard:

```toml
[tool.ruff]
line-length = 88            # see the 79-vs-88 discussion below
target-version = "py312"    # oldest Python version the project supports

[tool.ruff.lint]
# E/F: pycodestyle and pyflakes issues; I: import sorting (isort);
# UP: upgrade old syntax (pyupgrade); B: bugbear's common pitfalls
select = ["E", "F", "I", "UP", "B"]

[tool.ruff.format]
quote-style = "double"      # use double quotes for strings
```

Note that Ruff enables only a basic set of checks by default. Rules like import sorting (`I`) and syntax upgrades (`UP`) must be turned on explicitly, as above, before Ruff truly replaces isort and pyupgrade. There is no need to enable everything at once: start with these groups and add more as the team gets comfortable.

What about Black? If your project already uses it, keep using it—`ruff format` is deliberately Black-compatible, so migrating later is cheap. For new projects, just go all-in on Ruff and maintain fewer tools. Older formatters such as autopep8 and YAPF are rarely chosen for new work today; knowing their names is enough.

### Line Length: 79 or 88?

Earlier we left a loose end: PEP 8 says 79, yet Black and Ruff default to 88. Isn't that a contradiction?

79 is a relic of the terminal-width era, and PEP 8 itself leaves room for teams to relax it by agreement. Black chose 88—about ten percent wider—for practical reasons: modern screens are far wider, 88 still allows two files side by side, and it avoids many ugly line breaks forced by being one or two characters over. Ruff kept that default, so 88 is now the community's de facto standard.

Our advice: **use the default 88 for new projects**—it is painless and matches most open-source code. Only when a project explicitly demands strict PEP 8 (for example, when contributing to certain older libraries) should you set `line-length` to 79 in the configuration; the formatter will then wrap at 79 automatically. What truly matters is that the whole project uses one number, written in the config file, rather than everyone carrying their own standard in their head. Note also that line length is a target for the formatter, not an iron law: it will not forcibly split overlong strings or URLs. Whether such lines raise a warning is decided separately by the `E501` lint rule.

### In the Editor: Run on Save

Installing the tool is not enough; it should act while you write, not as an afterthought before committing. The modern workflow is to install the official extension and turn on format-on-save, then let the editor handle the rest:

* **VS Code**: install Astral's official Ruff extension (alongside Microsoft's Python extension), then point `settings.json` at Ruff for formatting and automatic fixes on save:

```json
"[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.fixAll.ruff": "explicit",
        "source.organizeImports.ruff": "explicit"
    }
}
```

* **PyCharm**: recent versions ship with built-in Ruff integration (older versions can install the Ruff plugin from the marketplace). Enable it in Settings and turn on running checks and formatting on save. PyCharm's own Reformat Code (Ctrl+Alt+L, or Option+Command+L on macOS) also works, but team projects are better off standardizing on the Ruff configuration in `pyproject.toml`, so nobody's IDE formats to its own taste.

(Note: in very old PyCharm versions without Ruff integration, people wired formatters up manually under Tools -> External Tools. With official integration now available, that manual dance is only needed when maintaining antique setups; there is no need to learn it.)

Finally, put the same commands in your pipeline: a pre-commit hook running `ruff check --fix` and `ruff format` locally before each commit, and `ruff check` plus `ruff format --check` in CI as a safety net. That ends "but it was tidy on my machine" arguments for good—there is exactly one standard, it lives in the repository, and machines enforce it instead of good intentions.

## The Zen of Python

Running the following code:

```python
import this
```

will display a poem:

```
The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

This text is 'The Zen of Python', authored by Tim Peters. It contains profound insights into Python's design philosophy, emphasizing simplicity, readability, and explicitness. A Chinese translation is shown below for comparison:

```
美胜丑陋明胜晦，简胜繁复逸胜乱。扁平优于层层叠，疏散胜于密密缠。
可读性高当第一，特殊不足破常规。错误岂可默然过，除非真需如此为。
面对疑惑不妄猜，做事有法一二三。虽道隐显难察觉，须知心中自有涯。
为人行事贵在做，但勿鲁莽任意行。若成难解或不妥，易解之理或为佳。
命名空间大智慧，善用自然效率高。大道至简行其本，清风朗月任逍遥。
```

Here is how the residents of planet Pythora interpret these principles:

### Beauty

Writing beautiful Python code is not just about aesthetics; it is a form of programming artistry. Clear, clean, and consistent code is significantly easier to understand and maintain.

Readability is crucial for team collaboration and long-term project maintenance. Highly readable code tells a clear story, explicitly communicating its intent and logic. For example, the following code has poor readability:

```python
def calc(x,y):return x/2*y
result=calc(5,7)
print(result)
```

The main issue with this code is its obscure naming. By using descriptive variable and function names, we make the code self-documenting and more readable:

```python
# Option 1: Calculate rectangle area (corresponding to length/width)
def calculate_rectangle_area(length, width):
    return length * width

# Option 2: Calculate triangle area (corresponding to the formula)
def calculate_triangle_area(base, height):
    return base * height / 2
```

The improved versions use descriptive names and a consistent naming style. They also use whitespace (spaces and blank lines) to separate logical components. Overly dense code reduces readability, whereas structured layout makes it scannable. While Python allows writing multiple statements on a single line separated by semicolons, doing so is highly discouraged:

```python
if condition:do_action1();do_action2()
```

The above code should always be split into multiple lines:

```python
if condition:
    do_action1()
    do_action2()
```

Elegant code demonstrates technical maturity and design sense. In Python, utilizing expressive constructs like list comprehensions is often much more elegant and readable than writing out verbose loops:

```python
# Using list comprehension
squares = [x * x for x in range(10)]

# Traditional loop approach
squares = []
for x in range(10):
    squares.append(x * x)
```

Strive to write clear, consistent, and expressive code. With practice, you can turn your source code into a model of clean programming art.

### Simplicity

Simplicity is a core Pythonic value. You should aim to implement functionality using the simplest, most direct methods available, avoiding unnecessary complexity and excessive nesting.

Deeply nested loops, complex conditional structures, and bloated functions are hard to test and maintain. You can reduce nesting depth by breaking down functions, using early returns, or leveraging generators.

For example, here is a piece of code with excessively deep nesting:
        
```python
def process_data(data):
    if data:
        if data.is_valid():
            for item in data.items:
                if item.is_active():
                    # Process each active item
                    pass
                else:
                    # Process inactive items
                    pass
        else:
            print("Invalid data")
    else:
        print("No data provided")
```

Using early returns (guard clauses) flattens the control flow, making the main logic easy to scan:

```python
def process_data(data):
    if not data:
        print("No data provided")
        return
    if not data.is_valid():
        print("Invalid data")
        return

    for item in data.items:
        if item.is_active():
            # Process each active item
            pass
        else:
            # Process inactive items
            pass
```

### Explicitness

Your code should explicitly express its intent rather than relying on implicit behaviors or hidden assumptions. Explicit code is easier to debug, review, and maintain, making it much more accessible to other developers and newcomers alike.

- **Explicit State and Context**:
  - **Descriptive Names**: Choose clear, descriptive variable names. Use `total_price` instead of an ambiguous shortcut like `tp`.
  - **Explicit Parameter Passing**: Avoid relying on hidden contexts; pass parameters explicitly to functions.
- **Transparent Behavior**:
  - **No Implicit Side Effects**: Avoid making unexpected modifications to global states or mutating mutable arguments implicitly.
  - **Explicit Error Handling**: Do not ignore exceptions or pass them silently without reason.
- **Intent-Revealing Design**:
  - **Clear Control Flow**: Avoid writing overly clever or obscure code snippets that require mental parsing. Strive for directness.

For example, when converting user input, you should explicitly handle potential errors to prevent the application from failing or entering an undefined state:

```python
user_input = input("Please enter data: ")

# Explicit error handling
try:
    number = int(user_input)
except ValueError:
    print("Input error! The input is not a valid number.")
    # More error handling logic can be added here, such as requesting re-input
else:
    print(f"The number you entered is: {number}")
```
