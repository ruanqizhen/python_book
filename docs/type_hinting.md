# 现代 Python 的类型提示

在 Pythora 星球的早期岁月中，Python 以其无拘无束的“动态类型”闻名江湖。那时的剑客们出招如风，不问兵器长短（变量类型），只要能拔出剑来（拥有该方法），便能上阵杀敌。这就是著名的“鸭子类型”。

然而，随着各大门派的项目规模日益庞大，这种无拘无束渐渐显露出了弊端。代码写得快，但别人接手时却看得云里雾里：这个函数的 `data` 参数到底是个列表、字典，还是一个自定义的对象？如果不去一行行阅读源码，甚至运行起来报错，谁也无法确定。

为了解决这个问题，Python 从 3.5 版本开始引入了**类型提示（Type Hinting）**。它在保留了 Python 动态语言特性的同时，赋予了代码静态语言般的严谨与自解释能力。

## 动态类型 vs 静态类型

传统的 Python 代码是动态类型的，变量的类型在运行时才会确定：

```python
def process_user(user_id):
    # 这里 user_id 到底应该是数字还是字符串？
    return user_id * 2
```

如果你传入整数 `3`，它返回 `6`；如果你传入字符串 `"3"`，它返回 `"33"`。这很容易在不知不觉中埋下隐患。

而加上类型提示后，函数的意图瞬间变得清晰：

```python
def process_user(user_id: int) -> int:
    return user_id * 2
```

通过冒号 `:` 我们标注了 `user_id` 应该是一个整数，通过箭头 `->` 标注了函数的返回值也是一个整数。

> **注意**：Python 的类型提示仅仅是“提示”，解释器不会拿它来强制校验。即使你把字符串传给标注了 `int` 的参数，程序依然会像以前一样运行（或者在别处报错）。它的主要作用是辅助开发者阅读、让 IDE（如 PyCharm 或 VS Code）提供精准补全和警告，以及供静态检查工具在运行前挑错。
>
> 不过「解释器完全忽略注解」这句话如今也不准确了。自 Python 3.14 起，注解默认**延迟求值**（PEP 649/749）：定义函数或类时不再立即计算注解表达式，而是等真正有人来读时才求值，所以前向引用不用再加引号，导入也更快。而确实有人会来读——`dataclass` 靠注解生成 `__init__`，Pydantic 和 FastAPI 靠注解做数据校验。下文会专门讲清这条界线：注解本身不校验，谁读了它、谁才负责校验。

## 现代写法：先用内置类型

除了最基础的 `int`、`float`、`str`、`bool` 之外，实战中经常遇到更复杂的容器类型。好消息是，现代 Python 的写法非常直白：容器直接用内置类型加方括号，多种可能用竖线连接，不需要先去 `typing` 模块里搬一堆大写名字。

### 列表与字典

我们可以精确地指出列表里装的是什么，字典的键和值分别是什么类型：

```python
# 指定这是一个包含字符串的列表
def get_user_names(user_ids: list[int]) -> list[str]:
    return [f"User_{uid}" for uid in user_ids]

# 指定字典的键是字符串，值是浮点数
def calculate_scores() -> dict[str, float]:
    return {"Alice": 95.5, "Bob": 88.0}
```

同样的套路适用于 `set[str]`、`tuple[str, int]`（定长元组）、`tuple[int, ...]`（任意长度的同类型元组）等等。这种内置泛型写法自 Python 3.9 起可用，今天写新代码就该用它。

### 多种可能：用竖线连接

有时一个变量可能是多种类型之一，用 `|` 连接即可。最常见的场景是「可能没有结果」，也就是和 `None` 联合：

```python
def find_user(username: str) -> dict | None:
    if username == "admin":
        return {"id": 1, "role": "admin"}
    return None  # 如果没有找到，返回 None
```

调用方看到 `dict | None`，就知道必须先判空再用，检查工具也会盯着他这么做。变量同样可以标注：`result: int | None = None`。

这里顺便纠正一个流传很广的冗余写法：`int | float` 多数时候没必要。在 Python 的类型体系里，`int` 本就被视为与 `float` 兼容——标注了 `float` 的参数，传整数进去完全合法。所以计算面积的函数直接写 `def square_area(side_length: float) -> float` 就够了，不必把 int 和 float 并列。竖线留给真正互不兼容的类型，比如 `str | bytes`、`dict | None`。

### 任意类型与可调用对象：`Any` 与 `Callable`

当你确实不在乎一个变量是什么类型，或者在对接一段没有类型的遗留代码时，可以使用 `Any` 充当「逃生舱」，告诉检查工具：「别管这个，随它去吧。」但它等于在类型系统上打了个洞，能不用就不用。

如果需要将一个函数作为参数传递（就像我们在函数式编程章节看到的高阶函数），可以使用 `Callable`。它现在住在 `collections.abc` 里，和 `Iterable`、`Mapping` 这些抽象容器类型做邻居：

```python
from collections.abc import Callable

# action 参数必须是一个接收字符串并返回整数的函数
def execute_task(task_name: str, action: Callable[[str], int]) -> int:
    print(f"正在执行任务: {task_name}")
    return action(task_name)
```

一个实用的小习惯：参数类型尽量写得宽容。函数只需要「能遍历」时，标注 `Iterable[int]` 而不是 `list[int]`，这样元组、生成器传进来都合法；返回值则写具体的 `list[int]`，让调用方心里有数。

> **兼容注脚（老代码里会见到）**：在 Python 3.9 之前，内置类型不能直接做泛型，人们从 `typing` 导入大写的 `List[int]`、`Dict[str, float]`；多种可能写成 `Union[int, float]`，「可能为 None」写成 `Optional[dict]`（等价于 `dict | None`，注意它表示「可以是 None」，不是「参数可省略」）；`Callable` 当时也从 `typing` 导入。这些写法今天仍然能运行，在老项目里随处可见，读懂即可，新代码请用上面的现代写法。

## 进阶但常用

基础写法之外，还有几个工具在真实项目里出场率很高。它们不是用来炫技的，每一个都对应一种具体的别扭场景。

### Protocol：把鸭子类型写给检查工具看

Python 的鸭子类型说「只要有这个方法就行」，但检查工具需要你把「这个方法」写下来。`Protocol` 就是干这个的：它只描述「长什么样」，不要求继承。

```python
from typing import Protocol

class SupportsClose(Protocol):
    def close(self) -> None: ...

def shutdown(resource: SupportsClose) -> None:
    resource.close()
```

任何带 `close()` 方法的对象——文件、网络连接、你自己写的类——都能传给 `shutdown`，不需要它们继承自某个共同基类。这正是鸭子类型的静态版本：接口靠结构对齐，而不是靠血统。

### TypedDict：给字典画一张图纸

接口返回的 JSON、配置文件解析出的字典，键是固定的、每个键的类型也是固定的，但它终究是个 dict。这时用 `TypedDict` 把结构写清楚，检查工具就能帮你逮住键名拼写错误：

```python
from typing import NotRequired, TypedDict

class UserDict(TypedDict):
    id: int
    name: str
    nickname: NotRequired[str]  # 这个键可以缺席（Python 3.11 起）

user: UserDict = {"id": 1, "name": "Alice"}
```

注意它运行时仍然是普通 dict，不做任何校验；它只是给检查工具和读代码的人看的图纸。字段多到需要方法、校验时，就该考虑 `dataclass` 或 Pydantic 模型了。

### 泛型：PEP 695 新语法

写一个「从列表里取第一个元素」的函数，返回类型取决于列表里装什么——这就是泛型。自 Python 3.12 起（PEP 695），类型参数直接写在函数名、类名后面的方括号里，干净利落：

```python
def first[T](items: list[T]) -> T:
    return items[0]

class Box[T]:
    def __init__(self, content: T):
        self.content = content

type UserId = int              # 类型别名，3.12 起的新写法
type Vector = list[float]
```

`first([1, 2, 3])` 的返回被推断为 `int`，`first(["a"])` 则是 `str`，不用再标注成 `Any` 糊弄过去。老代码里你会见到等价的旧写法：先 `T = TypeVar("T")` 再 `def first(items: list[T]) -> T`，别名则写成 `UserId = int` 这样的普通赋值——认得出来就行，新代码用方括号语法。

### Self：返回「我自己这一类」

链式调用的构建器、复制自身的方法，返回的应该是「调用者所属的那个类」，子类调用时返回的还得是子类。`Self`（Python 3.11 起）正是为此而生：

```python
from typing import Self

class Query:
    def where(self, condition: str) -> Self:
        ...  # 记录条件
        return self

class SortedQuery(Query):
    pass

q = SortedQuery().where("age > 18")  # q 被推断为 SortedQuery，而不是 Query
```

如果把返回值标注成 `Query`，子类一调用，类型信息就「降级」了，后面接子类独有的方法时检查工具就会报警。

### Literal：只许这几个值

参数只接受几个固定字符串时，与其在文档里写「mode 只能是 r 或 w」，不如让检查工具盯着：

```python
from typing import Literal

def open_data(mode: Literal["r", "w"]) -> None:
    ...

open_data("r")   # 没问题
open_data("x")   # 检查工具报错：不在允许的取值里
```

取值集合小、只在一处用，`Literal` 最顺手；取值多、要在多处流转，就该升级成[枚举](iterator#枚举)了。

### Annotated：给类型附加说明书

`Annotated` 在类型之外再挂一份元数据，检查工具只看前面的类型，运行时框架则读取后面的说明：

```python
from typing import Annotated
from pydantic import Field

Age = Annotated[int, Field(ge=0, le=150)]  # 整数，且在 0 到 150 之间
```

FastAPI 里用它声明查询参数的约束，Pydantic 里用它声明字段的校验规则，都是这个套路：类型归类型，规则归规则，写在同一处。

### overload：返回值随参数而变

有些函数的返回类型取决于传入的类型。`@overload` 允许你把几种组合分别写清楚，检查工具按实参挑对应的那一条：

```python
from typing import overload

@overload
def parse(raw: str) -> int: ...
@overload
def parse(raw: None) -> None: ...
def parse(raw: str | None) -> int | None:
    return int(raw) if raw is not None else None
```

前两条是给检查工具看的「签名菜单」，最后一条才是真正的实现。没有 overload 时只能把返回标注成 `int | None`，调用方每次都得判空，哪怕他传的明明是字符串。

### Final：这个名字不许再赋值

常量用全大写命名只是约定，`Final` 把约定变成检查工具能执行的规则：

```python
from typing import Final

MAX_RETRIES: Final = 3
MAX_RETRIES = 5  # 检查工具报错：Final 不可重新赋值
```

同样，它只约束静态检查，运行时硬要改，解释器不会拦你——这正是下一节要讲的界线。

## 注解不校验，但有人会读它

这是初学者最容易混淆的一点，值得单独拎出来说：**写了注解，不等于有了运行时校验。**

```python
def greet(name: str) -> str:
    return "Hello " + name

greet(123)  # 解释器不拦着，运行到拼接时才抛 TypeError
```

`dataclass` 也一样：它读取注解来生成 `__init__`，但不校验类型——假设用 dataclass 定义了 `id: int` 的 User 类，`User(id="3")` 会把字符串原样存进这个字段。真正做校验的是 Pydantic 这类库——它主动读取注解，并按注解检查、转换传入的数据：

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int

print(User(id="3"))    # 输出: id=3，字符串被转换成了整数
User(id="abc")         # 抛 ValidationError，转换不了就报错
```

FastAPI 的请求校验正是建立在 Pydantic 之上。所以看到「FastAPI 利用类型提示自动校验」时要明白：校验的功劳属于读取注解的框架，而不是注解本身。注解是写给人和工具看的契约；要不要在运行时执行这份契约，由读它的库决定。

## 静态类型检查：mypy、pyright 与 ty

既然解释器不强制执行注解，那如何确保写上去的注解是正确的？靠静态类型检查工具：它们在代码运行之前分析源码，找出类型不匹配的潜在 Bug。这一行现在有三位主要选手：

* **mypy**：老牌工具，生态最成熟，插件最多。`pip install mypy` 后运行 `mypy .` 即可；新项目可以从一开始就打开严格模式 `mypy --strict`，存量项目则逐步收紧。
* **pyright**：微软出品，VS Code 的 Pylance 语言服务就是它驱动的，速度快、推断能力强，同样有 strict 模式。
* **ty**：Ruff 的作者 Astral 推出的新一代检查工具，主打极速，1.0 已于 2026 年 12 月发布 stable 版；已经在用 Ruff 的项目顺手就能接上。

三者的配置都写在 `pyproject.toml` 里（分别是 `[tool.mypy]`、`[tool.pyright]`、`[tool.ty]` 一节），和 Ruff 的配置放在一起，项目标准一目了然。选哪个不必纠结太久：团队已经在用哪个就用哪个，新项目可以试试 ty 或 pyright；重要的是**只选一个**并在 CI 里跑起来，别让三个工具互相打架。

以 mypy 为例，假设我们有以下写错了类型的代码：

```python
# test_types.py
def greet(name: str) -> str:
    return "Hello " + name

# 错误：传入了整数而不是字符串
greeting = greet(123)
```

运行 `mypy test_types.py`，它会立即报错指出问题，而不需要真正运行代码：

```text
$ mypy test_types.py
test_types.py:6: error: Argument 1 to "greet" has incompatible type "int"; expected "str"
Found 1 error in 1 file (checked 1 source file)
```

## 结语

在现代 Python 协作开发中，类型提示已经成为了不可或缺的基础素养。无论是目前最火爆的 Web 框架 FastAPI（读取类型提示来校验请求、生成文档），还是著名的数据验证库 Pydantic，都建立在这一机制之上——记住，注解是契约，校验是读契约的库干的活。

养成写类型提示的习惯，不仅能让你的 IDE 补全变得如虎添翼，更是为你的队友（以及几个月后的自己）留下的最清晰的路标。
