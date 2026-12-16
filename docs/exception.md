# 异常处理

错误处理机制是编程中一种处理程序运行过程中出现的异常或错误的方式。这种机制允许程序在遇到问题时优雅地处理错误，而不是直接崩溃或产生不可预期的行为。错误处理对于构建健壮和可靠的软件非常重要。在 Python 中，错误处理是通过异常（Exception）机制实现的。“异常”，可以理解为是意想不到的错误，它是程序运行期间发生的特殊事件，会中断程序的正常流程。Python 提供了一种异常处理机制，可以为异常定义特定的响应行为。

## 默认行为

如果在程序中不进行异常捕捉，并且在程序中发生了异常，那么 Python 会用以下方式处理异常：

1. 程序终止： 当 Python 遇到未处理的异常时，程序会立即终止，并且不会执行异常后面的代码。
2. 错误信息输出： Python 会显示一个错误消息和“追踪回溯”（traceback，也叫堆栈跟踪）。错误消息会告诉我们出了什么问题，比如，ValueError、IndexError。堆栈跟踪（Traceback）就像是案发现场的记录。最后一行通常是最关键的，它告诉你具体发生了什么错误（如 ZeroDivisionError）。而上面的每一行，都是在告诉你“是谁调用了谁”，帮助你回溯代码执行的路径。

例如，下面这个代码中有一个除零操作，我们知道，任何数字都是不能被 0 除的，因此它无法正常运行：

```python
def divide(x, y):
    return x / y

result = divide(1, 0)
print("程序继续运行...")
```

运行上面的代码，会得到类似下面的输出：

```
Traceback (most recent call last):
  File "<filename>", line <linenumber>, in <module>
    result = divide(1, 0)
  File "<filename>", line <linenumber>, in divide
    return x / y
ZeroDivisionError: division by zero
```

程序在执行除法时会因错误而终止，因此不会执行后续的 `print("程序继续运行...")` 语句。

对于一些简单的程序，比如我们学习时候写的练习程序，未处理的异常只是导致程序终止，并没有太大问题。但对于正式的产品，或者是复杂的应用程序，如 Web 服务器或 GUI 应用程序，未处理的异常可能导致更严重的后果，比如：断开用户的连接，丢失用户数据，没能正确关闭或释放打开的资源等。因此，适当的异常处理是非常重要的，它不仅可以帮助开发者诊断和修复错误，还可以确保程序在出现错误时，仍然能够优雅地中止或继续运行。


## 捕获异常

### 基本用法

Python 使用 try except 语句来捕捉和处理异常：

```python
try:
    # 可能会抛出异常的代码
    x = 1 / 0
    print("程序继续运行...")
except ZeroDivisionError:
    # 当 ZeroDivisionError 异常发生时的处理代码
    print("除数不能为 0 !")
```

`try:` 下方的代码块是我们认为可能引发异常的部分。

`except ZeroDivisionError:` 下面的代码块是用来处理异常的。except 后面接的是异常的种类。在这个示例中，只针对 ZeroDivisionError 异常进行了处理。当 try 块中的代码引发了 ZeroDivisionError 异常时，Python 会跳过 try 块中剩余的代码，并立即执行这个 except 块中的代码。所以运行这段代码，我们只会看到输出： "除数不能为 0 !"

如果需要获得系统的异常信息，可以把异常通过 as 操作符赋值给一个变量：

```python
try:
    x = 1 / 0
except ZeroDivisionError as e:  # 变量 e 中保存了出错信息
    print(e)                    # 输出： division by zero
```

### 捕捉多种异常

在一个 try 块后面可以跟多个 except 块，捕捉多种异常，比如：

```python
try:
    num = int(input("输入一个数字： "))
    result = 10 / num
    some_list = [1, 2, 3]
    print(some_list[num])

except ZeroDivisionError:
    print("除数不能为 0 !")

except ValueError:
    print("请输入有效数字!")

except IndexError:
    print("索引越界!")
```    

这个示例中，用户首先被要求输入一个数字。如果用户输入 0，则会触发除法操作的除零异常 ZeroDivisionError；如果用户输入的不是有效整数（例如输入字符串），在尝试转换为整数时会引发 ValueError 异常；如果用户输入的数字过小或过大，超出了 some_list 的索引范围，则会触发索引越界异常 IndexError。

异常捕获是有顺序的（从上到下）。如果先捕获了 Exception（它是除 SystemExit、KeyboardInterrupt 等之外的几乎所有异常的基类；真正的顶层基类是 BaseException），后面的 ValueError 永远不会被捕获。这是初学者常犯的错误。

如果多个异常的处理方式相同，也可以把它们写在同一个 except 语句中，比如：

```python
try:
    x = int("a")
except (ZeroDivisionError, ValueError) as e:
    print("出现了异常!")
    print(e)
```

有一种写法要特别避免：不写任何异常类型的裸 `except:`。它会捕获一切异常，包括用户按 Ctrl+C 产生的 KeyboardInterrupt、以及程序退出用的 SystemExit——也就是说，用户想中断程序都中断不了，错误也被悄悄吞掉，排查起来极其困难。哪怕确实想捕获“几乎所有”异常，也要写 `except Exception:`，因为 KeyboardInterrupt 和 SystemExit 不属于 Exception 的子类，不会被它误伤。

反过来，如果某个异常出现了也无所谓、明确就是想忽略它，不要写一个空的 except 块，用 `contextlib.suppress` 把意图写清楚：

```python
import contextlib
import os

with contextlib.suppress(FileNotFoundError):
    os.remove("temp.txt")   # 文件不存在也没关系，删不掉就算了
```

这样读代码的人一眼就知道：这里的 FileNotFoundError 是被有意忽略的，而不是漏处理了。
    
### else 子句

在 try except 语句中，可以使用一个可选的 else 子句来定义一段只在没有异常发生时才会执行的代码，比如：

```python
try:
    x = 1 / 1
except ZeroDivisionError:
    print("除数不能为 0 !")
else:
    print("一切正常!")
```

很多时候，else 语句并不是必要的，比如上面的程序，也可以把代码直接写在 try 下面的代码块中：

```python
try:
    x = 1 / 1
    print("一切正常!")
except ZeroDivisionError:
    print("除数不能为 0 !")
```

使用 `else` 主要是为了提高了代码的可读性。因为它可以清晰地区分可能引发异常的代码（位于 `try` 块中）和仅在无异常时执行的代码（位于 `else` 块中）。

else 还有一个重要的功能是 “收窄 try 块的范围”。

如果把所有代码都放在 try 里，可能会意外捕获到你不希望捕获的异常（例如后续逻辑里的 IndexError 被意外捕获了）。

把确信不会出错、或者出错时不希望被当前 except 捕获的代码放在 else 里，可以避免“意外掩盖错误”。这是 else 更深层次的技术价值。

    
### finally 子句

在 `try except` 语句中，还可以使用一个 `finally` 子句。无论 `try` 块中的操作是否触发了异常，`finally` 子句中的代码都会被执行。`finally` 子句中不宜添加任何业务逻辑，其唯一用途是清理和结束任务，例如关闭打开的文件、释放资源、重置某些状态等。比如下面示例

```python
file = None  # 先定义 file
try:
    file = open("sample.txt", "r")
    x = 1 / 0
except FileNotFoundError:
    print("没找到文件!")
except ZeroDivisionError:
    print("除数不能为 0 !")
finally:
    if file:  # 只有文件成功打开了才关闭
        file.close()
```

上面的示例程序中，在 try 代码块中，使用 open 函数以只读模式打开了 "sample.txt" 文件，并将返回的文件对象赋值给变量 file。任何打开的文件都必须被关闭，调用 file.close() 可以关闭文件。但是，把 file.close() 写在 try 块中是不安全的，因为一旦 file.close() 语句之前的任何代码出现了异常，程序就会跳过这一句，导致文件没有被关闭。

正确的方法是把 file.close() 写在 finally 子句中，这样不论是否有异常，程序都会调用它并关闭文件。

需要注意的是，把 `file.close()` 写在整个 `try except` 语句之后，同样是不安全的。因为在 `try except` 语句中，可能还存在有没被捕获的异常，或者它主动抛出了其他异常，这些都会导致 `try except` 语句之后的代码被跳过。只有写在 `finally` 子句中才安全。

```python
# 这是一个不安全的示例
try:
    file = open("sample.txt", "r")
    x = 1 / 0
except ZeroDivisionError:
    print("除数不能为 0 !")
    # 下面这句只是用来演示，它主动抛出一个演示用的异常
    raise ValueError("这是一个被主动触发的异常")
except FileNotFoundError:
    print("没找到文件!")

# 由于上面的语句中又出现了没有被处理的异常（ValueError），下面的关闭文件操作不会被执行
file.close()    
```

这个反例还有一个隐藏问题：如果 open() 本身就失败了（比如文件不存在），变量 file 根本没有被赋值，那么最后的 `file.close()` 还会再抛一个 NameError，把真正的错误原因掩盖掉。前面正确示例里先写 `file = None` 并在 finally 中判断 `if file:`，正是为了避免这一点。当然，实际代码中更推荐用 [with 语句](file_io#with-语句)打开文件，关闭的问题就不用自己操心了。

### 不要在 finally 语句中使用 return

在 try 语句中使用 return 可能会导致一些意料之外的行为，例如运行下面的程序：

```python
def final_func():
    try:
        x = 1 + 2
        return x
    finally:
        return 0
        
print(final_func())
```

初看之下，`1+2` 肯定不会引起异常，所以程序应该打印 3，而实际上的结果却是 0。这是因为 try 代码段内的 return, break, continue 语句会触发调用 finally 代码段，而 finally 代码段中的 return 又会清除之前的信息，所以才有了意料之外的结果。

警惕：不要在 finally 语句中使用 return

在 try 块中使用 return 是完全正常的。但如果在 finally 块中也使用了 return，它会覆盖掉 try 或 except 块中的返回值，甚至会吞掉原本应该抛出的异常。

```python
def dangerous_func():
    try:
        return 1  # 本想返回 1
    finally:
        return 0  # finally 的 return 会强行覆盖结果
```

因此，最佳实践是：可以在 try 中 return，但千万不要在 finally 中写 return 语句。同理，finally 中的 break、continue 也会吞掉正在传播的异常，一样不要写。新版本的 Python（3.14 起）会对 finally 中的 return、break、continue 发出 SyntaxWarning，将来甚至可能直接报错。记住一条：finally 只做清理，不改变程序的走向。


## 主动触发异常

在 Python 代码自己没有产生任何异常的情况下，我们也可以使用 raise 语句来主动引发（或者叫抛出）一个异常：

```python
if x < 0:
    raise ValueError("不能使用负数!")
```

上面的代码在发现变量小于零时，会主动抛出一个 ValueError 异常。

通过在代码中检查错误条件并主动抛出异常，我们可以确保程序不会在不合适的状态下继续执行。我们还可以为异常提供明确的错误消息，阐明错误原因，从而在异常发生时更快定位问题。在某些情况下，抛出异常也可以作为一种强制退出函数的方法，让函数不再继续执行。

### 重新抛出与异常链

在 except 块里写一个不带任何参数的裸 `raise`，会把当前正在处理的异常原样重新抛出，保留它完整的堆栈信息。典型场景是：先记录一下日志，然后让异常继续向上传播，交给更上层的代码处理。

```python
try:
    risky_operation()
except ValueError:
    print("记录日志：操作失败")
    raise   # 原样重抛，不要写 raise e，那会重置堆栈、丢失原始出处
```

有时候我们想把底层异常转换成更贴合当前层次的异常，比如把解析失败的 ValueError 换成自己定义的 ConfigError。这时用 `raise ... from ...` 显式建立异常链，原始异常保存在新异常的 `__cause__` 属性里，打印堆栈时也会显示“The above exception was the direct cause of the following exception”，来龙去脉一清二楚：

```python
try:
    port = int(config_text)
except ValueError as e:
    raise ConfigError("端口配置不是数字") from e
```

如果在 except 块里抛新异常时不写 `from`，Python 也会自动把原异常记在新异常的 `__context__` 里（隐式链），堆栈中显示为“During handling of the above exception, another exception occurred”。如果明确不想让读者看到这层关联，可以写 `raise ... from None` 切断显示。

Python 3.11 起，异常对象还有一个 `add_note()` 方法，可以在异常传播途中给它附加说明文字，这些说明会出现在堆栈信息的末尾，适合补充“当时正在处理哪个文件”之类的上下文：

```python
try:
    process(filename)
except ValueError as e:
    e.add_note(f"处理文件 {filename} 时出错")
    raise
```

### 异常组 ExceptionGroup 与 except*

有些场景下一次操作会同时产生多个异常，比如并发执行多个任务、或校验一份配置时发现好几处错误。Python 3.11 引入了异常组 `ExceptionGroup`，把多个异常打包成一个抛出来；捕获时用带星号的 `except*` 按类型把组里的异常拆开分别处理：

```python
try:
    raise ExceptionGroup("校验失败", [
        ValueError("端口不是数字"),
        TypeError("主机名类型错误"),
    ])
except* ValueError as eg:
    print("数值问题：", eg.exceptions)
except* TypeError as eg:
    print("类型问题：", eg.exceptions)
```

注意 `except*` 后面拿到的 eg 仍然是一个异常组（只包含匹配上的那部分异常），可以通过 `eg.exceptions` 拿到里面的各个异常。没有被任何 `except*` 处理的剩余异常会继续向外传播。初学阶段知道有这个机制即可，写并发代码时它会变得很重要。
    
## 自定义异常

在 Python 中，用户自定义的异常通常是标准异常的子类。下面这一段内容，需要在学习了[面向对象编程和类](oop)的概念之后，才会更容易理解。

大多数用户自定义的异常都应继承自 Exception 或 Exception 的一个子类。在自定义的异常类中，可以重写 `__init__` 方法来接受特定的参数。还可以重写 `__str__` 方法，以提供有关异常原因的更多详细信息。

比如，假设我们正在编写一个应用程序，其中需要处理与员工相关的操作。我们可以定义下面两个用户自定义的异常：

* EmployeeNotFound： 表示没有找到某个员工。
* InvalidSalary： 表示工资包含无效数据，例如负数等。

以下是定义这些异常的代码：

```python
class EmployeeError(Exception):
    """这是所有与员工相关的异常类的基类。"""
    pass

class EmployeeNotFound(EmployeeError):
    """表示没有找到某个员工。"""
    def __init__(self, employee_id):
        super().__init__(f"没有找到员工号为： {employee_id} 的员工。")
        self.employee_id = employee_id

    def __str__(self):
        return f"没有找到员工号为： {self.employee_id} 的员工。"

class InvalidSalary(EmployeeError):
    """表示工资包含无效数据，比如是负数等。"""
    def __init__(self, salary_value):
        super().__init__(f"无效的工资数： {salary_value}。 工资必须在 500 到 50000 之间。")
        self.salary_value = salary_value

    def __str__(self):
        return f"无效的工资数： {self.salary_value}。 工资必须在 500 到 50000 之间。"
```

注意上面两个 `__init__` 里都调用了 `super().__init__(...)`，把错误消息传给父类。这样异常的 `args`、默认的字符串表示、以及堆栈里打印的消息都是完整的；如果只保存自己的属性而不调用父类的 `__init__`，`str(e)` 和 `e.args` 就会是空的，日志和调试时容易丢信息。

一旦定义了自定义异常，我们可以像使用内置异常一样使用它们：

```python
def set_salary(employee_id, salary):
    if salary < 0:
        raise InvalidSalary(salary)
    # ... rest of the function ...
```

使用具有描述性名称的自定义异常可以使代码更具可读性，并且可以为特定情况提供更多的上下文信息，帮助调用者更精确地处理不同的异常。
    
## 何时使用异常

在设计函数的时候，我们经常会面临是否需要抛出异常的选择。例如，函数的输入数据应为非空列表，但用户可能输入空列表，甚至其他类型的数据。此时，我们应让函数抛出异常，还是不抛出异常，而是返回特殊值（如 None 或空列表）呢？

这其实并没有一个固定答案，要根据具体的情况来判断，而且有很多因素可能会影响我们的决定：

### 行为保持一致

我们设计一个函数的行为，还要参考同一项目中其它函数，甚至考虑公司的其它项目都是怎么做的。同一个项目的不同部分，最好可以保持一致的行为。如果项目中大多数的函数都是使用异常来处理错误的，那么新设计的函数也应该利用异常处理机制。反之，如果项目中大多数函数是利用返回值作为错误处理机制的（有错误就返回 None，否则返回一个有意义的数据），那么新设计的函数也应该采取类似机制。

有些公司、部门等会有自己的编码规范，如果里面规定了采用何种错误处理机制，那么就应当遵循已有的规范。

### 错误的严重性

对于可以预期的，不严重的错误，一般不需要抛出异常。比如，如果函数的输入参数是一个列表，那么就应该考虑到输入列表为空的情况下。这时候可以考虑在函数内部增加检查输入参数的逻辑，如果输入的列表是空的，就直接返回一个空值，或 None，而不必抛出异常。

如果函数要求输入参数为列表，但用户提供了整数，这种错误较为严重，表明用户可能未正确使用函数。此时可抛出异常，更醒目地提醒用户发生了错误。

### 运行效率

异常处理机制有很明显的优点，它有清晰的处理逻辑，可以携带详细的错误信息，可以支持复杂的处理流程。但它也有缺点，最主要的缺点是有额外的性能开销，毕竟它要携带更多的数据，和控制更复杂的跳转逻辑。从代码的可读性考虑，异常处理机制更清晰明了；但是追求极致性能的程序可能更适合使用返回值作为错误处理机制。

需要注意的是，从 Python 3.11 起，try 块是“零成本”的：只要不真的抛出异常，进入和退出 try 几乎没有任何额外开销。贵的是抛异常本身——构造异常对象、展开堆栈、跳转到处理代码都要花时间。所以判断标准是：如果异常只是偶尔发生的意外情况，用 try 完全没问题；如果“出错”是每秒发生成千上万次的正常流程（比如拿异常当循环结束信号），那就该改用返回值或事前检查。因此，Python 社区非常推崇 EAFP（Easier to Ask for Forgiveness than Permission，请求原谅比请求许可更容易）的编程风格：先尝试执行操作，出了错再处理，而不是到处写 if 检查。这种风格通常比处处检查返回值更高效、更整洁。

### 错误信息

无论采用哪种错误处理机制，都一定要配有针对错误的详细说明。只有这样，函数的使用者才容易理解应当如何处理出现的错误。
