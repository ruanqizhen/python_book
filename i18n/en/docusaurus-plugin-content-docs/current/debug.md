# Debugging

There is a classic adage in software development: "Software always has bugs." No program is perfect. In computer programming, a **bug** refers to a coding error, flaw, or defect that causes a program to behave unexpectedly, crash, or produce incorrect output. Bugs can compromise software functionality, performance, and security. Especially for beginners, programs often run into syntax errors, logical flaws, or data type mismatches. Fortunately, fixing errors is rarely the hard part; the real challenge lies in locating the exact line where the failure occurs. **Debugging** is the systematic process of finding and fixing these issues within your code.

Typically, you know there is a problem when your program's behavior diverges from expectations: it might produce incorrect output for a given input, display a wall of error messages, run excessively slow, freeze, or crash entirely.

## Viewing Program Error Messages

When a critical error occurs at runtime, Python raises an [exception](exception), stops execution, and prints a **traceback** (stack trace) to the console. The traceback contains two main parts:
1. **The Exception Type**: The very last line of the traceback tells you the direct cause of the error (such as `ValueError`, `IndexError`, or `ZeroDivisionError`).
2. **The Stack Trace**: The lines above the error message display the sequence of function calls that led to the failure, including file paths and line numbers.

By analyzing the traceback from bottom to top, you can pinpoint exactly where and why the program failed. If the cause is not immediately clear, you can try running the program with different inputs or isolating suspicious parts of the code to verify your assumptions.

Since Python 3.11, tracebacks also underline the exact sub-expression that failed, with `~` and `^^^^` markers, instead of only naming the line. In the line below, `data["a"]` itself is fine; adding `None` to it is what fails:

```
Traceback (most recent call last):
  File "example.py", line 2, in <module>
    print(data["a"] + None)
          ~~~~~~~~~~^~~~~~
TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'
```

The `~` marks the operands and the `^` points at the failing operation itself. When one line packs in several calls, these markers save a great deal of guessing. Python 3.15's error messages also cover more cases — for example, deleting a near-miss attribute name now suggests the real one with a did-you-mean hint.

## print() Debugging

If a program fails silently without raising an error, you can use a simple yet highly effective debugging technique: printing key variables and state information at strategic points during execution.

To do this, insert `print()` functions around suspicious blocks of code—especially before and after conditional checks, loops, or function invocations. This allows you to track variables and monitor the program's execution flow. If the output of a variable deviates from what you expect after a particular step, the bug is likely located in that section of code.

When using multiple print statements, it helps to label them so you can easily identify where each output originated:

```python
print("[Debug] Starting calculation. key_value =", key_value)
# Code being monitored
print("[Debug] Calculation finished. key_value =", key_value)
```

Once you resolve the issue, remember to delete or comment out these temporary print statements to keep your codebase clean.

While modern Integrated Development Environments (IDEs) offer sophisticated debugging tools, `print()` debugging remains a quick, practical, and widely used method for simple scripts and small projects.

## Logging

While printing is handy, it has limitations. For example, a program might run as a background service or on an embedded device without a physical display. Alternatively, a script might print so much data that it scrolls past too quickly to read. In these scenarios, **logging** is the preferred solution.

Logging means writing execution details and data points to a persistent log file, allowing you to review and analyze the program's history at your convenience. This is particularly valuable for large-scale, production, multi-threaded, or asynchronous applications.

### 1. Import the Logging Module

Python has a built-in `logging` module. To use it, import it at the top of your file:

```python
import logging
```

### 2. Configure Logging

You should configure the logging system when your program starts. This setup lets you define the log format, the file destination, and the default severity level:

```python
logging.basicConfig(level=logging.DEBUG,
                    format='%(asctime)s - %(levelname)s - %(message)s',
                    filename='app.log', filemode='w')
```

In this configuration:
* `logging.basicConfig()`: Configures the logging system.
* `level=logging.DEBUG`: Sets the minimum severity level to record (detailed below).
* `format`: Defines how each log entry is structured. 
  * `%(asctime)s` inserts the timestamp of the log entry.
  * `%(levelname)s` inserts the severity level (e.g., `DEBUG`, `INFO`).
  * `%(message)s` inserts the log message.
* `filename='app.log'`: Directs log output to a file named `app.log` instead of the console.
* `filemode='w'`: Opens the log file in write mode, clearing any old logs when the program starts. (Use `'a'` to append new logs to the end of the file instead).

After running a program with this configuration, the `app.log` file will contain entries like this:

```
2026-06-13 15:37:14,528 - DEBUG - Starting calculation
2026-06-13 15:37:15,530 - INFO - Calculation complete successfully
```

> [!NOTE]
> `logging.basicConfig()` must be called before any other logging actions. It is designed to run only once; subsequent calls to it in other modules will have no effect. If you genuinely need to override an existing configuration — while iterating in Jupyter, or reconfiguring in tests — pass `force=True` to remove the old handlers and configure afresh.

### 3. Choosing Log Levels

To manage log volume and find important messages quickly, categorize your logs by severity. Python provides five standard log levels:

* **DEBUG**: Detailed diagnostic information, primarily used during development.
* **INFO**: General confirmation that the program is running as expected.
* **WARNING**: An indication that something unexpected occurred, or a potential issue might arise (e.g., "disk space low"), but the program is still running.
* **ERROR**: A serious problem that prevented the program from executing a specific function.
* **CRITICAL**: A catastrophic failure that may cause the program to crash or stop running.

When you set a log level in `basicConfig()`, Python only records messages at that level or higher. For example, if you set the level to `WARNING`, Python will record `WARNING`, `ERROR`, and `CRITICAL` logs, but ignore `DEBUG` and `INFO` logs.

### 4. Adding Log Entries to Code

Replace your temporary print statements with permanent log calls. In real code you normally do not call the root logger directly (`logging.debug(...)`); each module gets its own logger named after the module with `logging.getLogger(__name__)`. Log output then shows which module a message came from, and levels can be switched per module, while `basicConfig` is called once at the program's entry point.

```python
import logging

logger = logging.getLogger(__name__)   # one line at the top of each module

logger.debug("Starting calculation. key_value = %s", key_value)
# Code being monitored
logger.debug("Calculation finished. key_value = %s", key_value)
```

Note that the message is not built with an f-string; the format string and its arguments are passed separately, as in `logger.debug("... %s", key_value)`. This is lazy formatting: `logging` only assembles the string if the message's level will actually be output, so filtered-out debug calls cost almost nothing. An f-string, by contrast, is evaluated on every call whether the log line is printed or not. So never use f-strings in log calls; use `%s` placeholders with arguments.

To record exceptions along with their traceback information, set the `exc_info` parameter to `True`:

```python
try:
    x = 1 / 0
except ZeroDivisionError:
    logging.error("An exception occurred", exc_info=True)
```

Alternatively, you can use `logging.exception()`, which automatically records the exception traceback at the `ERROR` level:

```python
try:
    x = 1 / 0
except ZeroDivisionError:
    # Automatically records the traceback
    logging.exception("An exception occurred during calculation")
```

### 5. Analyzing Log Files

When your program runs into an issue, check the log file for exceptions, warnings, or unexpected values. For small log files, you can browse through them in any text editor. For larger logs, use search functions (`Ctrl+F`), command-line utilities (like `grep`), or professional log aggregators (like ELK Stack or Splunk) to parse and filter the output.

### 6. Log Rotation and Management

In a production environment, you should avoid logging at the `DEBUG` level because it can generate massive files that consume disk space rapidly. The `WARNING` or `ERROR` level is usually preferred.

To keep log files from growing indefinitely, implement log rotation. Python's `logging.handlers` module provides built-in handlers for this:
* `RotatingFileHandler`: Automatically rolls over log files when they reach a certain size (e.g., keeping the last five 10MB log files).
* `TimedRotatingFileHandler`: Rolls over log files based on time intervals (e.g., creating a new log file every midnight).

## Beyond print(): Profilers

`print()` and logging answer "what went wrong", but a slow program needs "where did the time go". Python 3.15 organizes profiling under the `profiling` package: `profiling.tracing` (moved from `cProfile`, which remains as an alias) for exact timing, plus the new `profiling.sampling` (codenamed Tachyon, sampling at up to 1 MHz) that can attach to a running process and produce flame graphs. The old `profile` module is deprecated (removal in 3.17) — don't use it.

The most common entry point is still `cProfile`. You can profile a whole script from the command line:

```bash
python -m cProfile -s cumulative your_script.py
```

`-s cumulative` sorts by cumulative time, so the functions at the top of the output are where optimization should start. You can also profile just one part of a program from inside the code:

```python
import cProfile

def slow_function():
    total = 0
    for i in range(1000000):
        total += i * i
    return total

cProfile.run("slow_function()")
```

Each function gets one line of output; three columns matter most: `ncalls` (how often it was called), `tottime` (time in the function's own code, excluding sub-calls), and `cumtime` (total time including everything it called). A large `tottime` marks the hotspot itself; a large `cumtime` with a small `tottime` means the time went into the functions it calls.

To compare two ways of writing the same thing, `timeit` is the better tool: it runs the code many times and reports the most reliable result, smoothing out one-off fluctuations.

```python
import timeit

# Compare two ways of building a string (10,000 runs each)
t1 = timeit.timeit("''.join(str(i) for i in range(100))", number=10000)
t2 = timeit.timeit("s = ''\nfor i in range(100): s += str(i)", number=10000)
print(t1, t2)
```

It also works from the command line: `python -m timeit "sum(range(100))"`.

## Assertions

Assertions are development aids that check if a given condition is met. The developer asserts that a specific expression must be `True` at a certain point in the code. If the expression evaluates to `False`, Python immediately raises an `AssertionError`:

```python
def apply_discount(product_price, discount):
    final_price = product_price * (1.0 - discount)
    assert 0 <= final_price <= product_price, "Invalid price calculation"
    return final_price
```

Here, we assert that the `final_price` must always fall between `0` and `product_price`. If it does not, the assertion fails and raises an `AssertionError` with the message `"Invalid price calculation"`.

Assertions serve as internal sanity checks to ensure that a function's arguments are valid or that assumptions about data are correct. They help you catch logic errors early before they propagate through the rest of the application.

> [!CAUTION]
> Assertions are only for internal developer checks and can be disabled globally at runtime by running Python with the `-O` (optimize) flag. 
> Never use `assert` to validate user input or enforce security checks (such as checking if a user is logged in). If the program is run with optimization, these assertions are stripped out completely, which can introduce severe security vulnerabilities.

## Debugging with an IDE

Modern Integrated Development Environments (IDEs) offer interactive graphical debuggers; the most common choices today are VS Code (with the official Python extension) and PyCharm. These tools let you pause execution, inspect variable states, and step through code line by line. The workflow below follows VS Code; PyCharm works much the same way, with different keyboard shortcuts:

### 1. Setting Breakpoints
Click the margin next to the line numbers in your code editor. A red dot (breakpoint) will appear, indicating that the debugger should pause execution when it reaches this line.

### 2. Starting the Debugger
Open the Python file you want to debug, click the drop-down arrow next to the run button in the top-right corner, and choose "Python Debugger: Debug Python File" (or press the green start button in the Run and Debug panel on the left). The program starts and pauses at your first breakpoint. On first use VS Code will offer to install the Python extension; accept the prompt.

### 3. Inspecting Variables
Once paused, the debug panel on the left shows the variables in the current scope and their values; hovering over a variable in the editor shows its value too. To keep an eye on an expression, add it to the Watch section.

### 4. Stepping Controls
A control toolbar appears at the top of the window while debugging:
* **Continue (F5)**: Resume execution until the next breakpoint.
* **Step Over (F10)**: Execute the next line of code without entering function calls.
* **Step Into (F11)**: Enter the function called on the current line.
* **Step Out (Shift+F11)**: Finish the current function and pause back in the caller.
* **Restart (Ctrl+Shift+F5)** and **Stop (Shift+F5)**.

### 5. Modifying Variable Values
Right-click a variable in the Variables section and choose "Set Value" to change it on the spot and keep running — handy for testing a hypothesis without editing code.

### 6. Conditional Breakpoints
A breakpoint can pause only when a condition holds. Right-click in the margin beside a line number and choose "Add Conditional Breakpoint", then enter an expression such as `i == 100`. You can also add a logpoint, which prints a message without pausing — print debugging without touching the code.

### 7. Exception Breakpoints
In the Breakpoints section of the debug panel, tick "Raised Exceptions" or "Uncaught Exceptions" to pause automatically when an exception is thrown, on the very line that raised it.

### 8. Call Stack and the Debug Console
The Call Stack section lists the chain of calls from the program's entry point to the current line; clicking a frame shows that scope's variables. While paused, the Debug Console at the bottom evaluates Python expressions in the current scope, so you can read and modify variables interactively.

## Using the Built-in pdb Module

If you are working in a terminal without a graphical IDE, you can debug your code using Python's built-in debugger module, **pdb**.

### 1. Starting the Debugger in Code

To pause your program and enter the interactive debugger, call the built-in `breakpoint()` function directly in your code (available in Python 3.7+):

```python
x = 10
breakpoint()  # The debugger will start here
y = 20
```

When Python reaches `breakpoint()`, it pauses execution and drops you into an interactive command-line interface. The behaviour of `breakpoint()` is controlled by the `PYTHONBREAKPOINT` environment variable: setting it to `0` (as in `PYTHONBREAKPOINT=0 python your_script.py`) disables every `breakpoint()` globally, so a forgotten breakpoint cannot hang a production run; it can also be pointed at a different debugger.

If you want the debugger to start only when a specific error occurs, you can use pdb's post-mortem debugging:

```python
try:
    # Code that might crash
    result = 1 / 0
except Exception:
    import pdb
    pdb.post_mortem()
```

If the script crashes, pdb will start at the exact stack frame that caused the exception, allowing you to inspect variables. Note `except Exception:` rather than a bare `except:` — a bare `except` also catches `KeyboardInterrupt` and `SystemExit` (see the [Exception Handling](exception) chapter), leaving you unable to quit with Ctrl+C while debugging.

### 2. Common Debugger Commands

In the pdb prompt, use the following commands to inspect and step through your code:

* `h` (help): List available commands.
* `n` (next): Run the next line of code (does not step into functions).
* `s` (step): Run the next line of code, stepping into functions if possible.
* `c` (continue): Resume execution until the next breakpoint.
* `q` (quit): Exit the debugger.
* `p <expression>`: Print the value of the expression.
* `l` (list): Show the lines of source code surrounding the current line.
* `ll` (long list): Show all source code of the current function.
* `u` (up): Move up one level in the call stack.
* `d` (down): Move down one level in the call stack.
* `b <line_number>`: Set a breakpoint at the specified line number.
* `cl <breakpoint_number>`: Clear a specific breakpoint.

### 3. Running pdb from the Command Line

If you do not want to modify your source code to add breakpoints, you can launch your script directly through pdb from the terminal:

```bash
python -m pdb your_script.py
```

This starts the script at the very first line of code inside the debugger, allowing you to set up your breakpoints before execution starts.
