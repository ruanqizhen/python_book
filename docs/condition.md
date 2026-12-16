# 条件语句

条件语句用于根据条件控制程序执行流程，是实现决策逻辑的基本方式之一。

## if else 语句

if-else 结构是编程中最常见的条件结构。它允许基于一个或多个条件选择执行相应的代码块。

### 只有 if 的结构

最简单的条件结构是只有 `if` 的语句，如果条件为 True，则执行 `if` 下面的缩进代码块。使用方式如下：

```python
if condition:
    # 如果 condition 为 True，则执行这里的代码
```

与 C 语言等其他编程语言不同，Python 的 if-else 结构中，条件和代码块均无需括号包裹，而是用冒号和缩进表示。条件后接冒号，其下为统一缩进的代码块。比如：

```python
x = 5
if x > 0:
    print("条件满足了")  # x > 0 时执行
    print("x 是正数")   # 这两行有相同缩进，属于同一代码块
```

### 带有 else 的结构

有时候，要让程序在条件不满足的时候，执行另一段代码，这就需要 `if`、`else` 都用上了。使用方式如下：

```python
if condition:
    # 如果 condition 为 True，则执行这里的代码
else:
    # 如果 condition 为 False，则执行这里的代码
```

比如：

```python
x = -5
if x > 0:
    print("x 是正数")
else:
    print("x 是非正数")
```

需要注意的是，`if` 和 `else` 下的代码块不得为空。有时候调试代码，可能希望暂时把 `if` 分支的代码块都注释掉，这样会导致程序出错。如果什么都不需要执行，可以使用 `pass` 关键字，它是一个占位语句，实际上什么都不做，比如：

```python
x = -5
if x > 0:
    pass
    # print("x 是正数")  暂时不要执行
else:
    print("x 是非正数")
```

### 带有 elif 的结构

有时需检查多个条件，并在满足其一时执行对应代码块。我们可以嵌套的 `if` `else` 实现所需功能，比如：

```python
x = 0
if x > 0:
    print("x 是正数")
else: 
    if x < 0:
        print("x 是负数")
    else:
        print("x 是零")
```

这样的嵌套 `if` `else` 会导致程序缩进层次过多，降低可读性。为此，可以使用 `elif` 关键字简化嵌套结构。用法如下：

```python
if condition1:
    # 如果 condition1 为 True，则执行这里的代码
elif condition2:
    # 如果 condition1 为 False 且 condition2 为 True，则执行这里的代码
else:
    # 如果上述所有条件都为 False，则执行这里的代码
```

比如：

```python
x = 0
if x > 0:
    print("x 是正数")
elif x < 0:
    print("x 是负数")
else:
    print("x 是零")
```

### 多重条件

有时候，需要在多个条件都满足的情况下才做一件事，为了避免嵌套的 if else 语句，我们可以先使用逻辑运算符 (and, or, not) 组合多个条件，然后再使用 if else 结构，比如：

```python
age = 25
if age >= 18 and age <= 35:
    print("该年龄段的人是青年")

# 推荐的 Pythonic 写法：链式比较
if 18 <= age <= 35:
    print("该年龄段的人是青年")
```

## 条件表达式

条件表达式，也经常被称为三元运算符或三元表达式，因为它需要三个输入值，分别是选择条件、条件为真时返回的值、条件为假时返回的值。条件表达式是 if else 语句的简化形式，用于在单行中进行简单的条件评估。它的基本格式是：

```python
value_if_true if condition else value_if_false
```

当 condition 为真时，表达式的结果为 value_if_true；当条件为假时，结果为 value_if_false。

让我们通过几个例子来深入了解一下条件表达式的使用：


```python
# 判断数字的正负
num = 10
label = "负数" if num < 0 else "非负数"
print(label)  # 输出: 非负数

# 找出两个数中的较大值
a, b = 5, 8
max_value = a if a > b else b
print(max_value)  # 输出: 8


# 根据年龄判断是否成年
age = 20
status = "成年" if age >= 18 else "未成年"
print(status)  # 输出: 成年
```

有上面的例子可以看出，条件表达式能够在一行代码中就评估条件，这可以使代码更简洁。

语句在 Python 中是一个完整的句子，它不能再成为其它语句或表达式的一部分了。if 语句是不可以在放在其它语句中的，但条件表达式是表达式，而非语句，因此它可以放在一些无法放置 if else 语句的地方。比如，可以把条件表达式放在[列表推导式](comprehension#列表推导式)中。

虽然条件表达式很有优势，但如果需要判断的条件太过复杂，可能会导致代码难以阅读，这时候使用普通的 if else 语句可能更有可读性。


## 模式匹配

“模式匹配”（Structural Pattern Matching）语句也称为 match 语句，它是 Python 3.10 版本引入的新特性。它按照预定的模式来匹配输入条件，并根据匹配结果执行相应的代码块。它可以看作是 if elif else 语句的加强版本。其基本语法如下：

```python
match expression:
    case pattern1:
        # do something
    case pattern2:
        # do something else
    ...
    case patternN:
        # do something else
    case _:
        # default case, similar to 'else'
```

### 匹配变量值

模式匹配最简单的用法是匹配某个变量的值，然后跳入相应分支，类似其它一些编程语言中的 switch case 语句：

```python
x = 5
match x:
    case 10:
        print("x 是 10")
    case 20:
        print("x 是 20")
    case _:
        print("x 是其它数")
```

同样，采用逻辑运算可以减少模式匹配结构的分支数量：

```python
color = "绿"
match color:
    case "红" | "绿" | "蓝":
        print("RGB 颜色")
    case _:
        print("未知颜色")
```

在这里，竖线 `|` 代表“或”（Or）的意思，表示只要满足其中任意一个值。

在匹配列表时候，可以配合列表拆包操作，匹配列表的具体长度和内容。需要注意，方括号和圆括号写法的序列模式并不区分列表和元组：`case [a, b]:` 同样能匹配元组 `(1, 2)`，`case (a, b):` 也同样能匹配列表 `[1, 2]`（字符串、字节串除外，它们不会被序列模式拆开匹配）：

```python
match some_list:
    case []:
        print("空列表")
    case [a]:
        print(f"只有一个元素： {a}")
    case [a, b]:
        print(f"两个元素： {a} 和 {b}")
    case [a, b, *rest, c]:
        print(f"前两个元素为： {a} 和 {b}, 最后一个元素为： {c}")
```

### 匹配系列数据

模式匹配不仅可以匹配单个的数据，也可以匹配一系列的数据，比如：

```python
point = (2, 3)
match point:
    case (0, 0):
        print("原点")
    case (0, y):
        print(f"数据位于 Y 轴上： {y}")
    case (x, 0):
        print(f"数据位于 X 轴上： {x}")
    case (x, y):
        print(f"数据位于平面上的点： ({x}, {y})")
    case _:
        print("非法数据")
```


### 匹配数据类型

还可以基于数据类型进行匹配，这在类型检查或类型转换中非常有用。

```python
value = "Hello, world!"
match value:
    case int():
        print("输入为整数")
    case str() as s:
        print(f"输入为字符串，长度为： {len(s)}")
    case _:
        print("输入不是整数或字符串")
```

这里还有一个顺序上的大坑：`bool` 是 `int` 的子类，所以 `True` 也会被 `case int():` 匹配。如果需要把布尔值和整数区分开，必须把 `case bool():` 写在 `case int():` 前面，顺序写反了，后面的分支永远轮不到。

### 守卫子句、字典模式与类模式

模式后面还可以跟一个 `if` 条件，称为守卫子句（guard）。模式先匹配成功，再检查守卫条件，两者都满足才进入这个分支：

```python
match x:
    case x if x > 0:
        print("正数")
    case x if x < 0:
        print("负数")
    case _:
        print("零")
```

字典也可以按结构匹配。字典模式只要求指定的键存在并匹配，多余的键会被忽略，这在处理 JSON 之类的数据时非常方便：

```python
event = {"type": "click", "x": 10, "y": 20}
match event:
    case {"type": "click", "x": x}:
        print(f"点击事件，横坐标为 {x}")  # y 等多余的键不影响匹配
    case {"type": "key", "key": key}:
        print(f"按键事件：{key}")
    case _:
        print("其它事件")
```

类模式则可以按对象的属性匹配。除了按位置写 `case Point(0, y):`（这要求类定义了 `__match_args__`，`dataclass` 会自动生成），更常用、也更清楚的是关键字形式，直接写属性名：

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

match Point(0, 5):
    case Point(x=0, y=y):
        print(f"点在 Y 轴上，y = {y}")
    case Point(x=x, y=y):
        print(f"平面上的点：({x}, {y})")
```

### 捕获模式与值模式：一个大坑

模式里单独写一个名字，比如 `case x:`，这不是在和变量 `x` 的值比较，而是捕获模式：它会把被匹配的数据绑定到名字 `x` 上，并且永远匹配成功。所以下面这样写是错的：

```python
RED = 1
color = 999
match color:
    case RED:            # 大坑：这不是比较，而是把 999 绑定到 RED，永远匹配
        print("红色")     # color 是什么都会打印这一句
```

想匹配某个常量的值，名字必须带点，写成属性形式，这叫值模式（value pattern）。比如用枚举时要写 `case Color.RED:`，Python 才会拿它和被匹配的数据做比较：

```python
from enum import Enum

class Color(Enum):
    RED = 1
    GREEN = 2

match Color.GREEN:
    case Color.RED:
        print("红色")
    case _:
        print("不是红色")  # 输出：不是红色
```

同理，`case _:` 中的下划线是通配模式，匹配任何数据但不绑定名字，所以常用来做兜底分支。记住一条原则：模式里裸露的名字是用来“接住”数据的，不是用来比较的；要比较，就用字面量，或带点的名字。

## 没有 if else 的选择

有些编程语言是没有 if else 语句的，它们同样可以实现选择功能，比如可以利用元组的索引来实现类似功能。下面是一个带有索引的元组：

```python
(a, b)[x]
```

上面程序的元组中有两个元素： a, b。当索引值 x 为 False 也就是 0 的时候，整个表达式返回元组的第 0 个元素，也就是 a；当索引值 x 为 True 也就是 1 的时候，整个表达式返回元组的第 1 个元素，也就是 b。

比如

```python
# 判断数字的正负
num = 10
label = ("非负数", "负数")[num < 0]
print(label)      # 输出: 非负数

# 找出两个数中的较大值
a, b = 5, 8
max_value = (b, a)[a > b]
print(max_value)  # 输出: 8


# 根据年龄判断是否成年
age = 20
status = ("未成年", "成年")[age >= 18]
print(status)     # 输出: 成年
```

如果索引是整数，或[枚举类型数据](iterator#枚举)，使用这种方式还可以代替简单的模式匹配语句，比如：

```python
red, green, blue = 0, 1, 2

color = green
print(("红", "绿", "蓝")[color])
```

但是，这种写法存在一个巨大的隐患：急切求值（Eager Evaluation）。与 if-else 或条件表达式不同，元组在创建时，其中的所有元素都会被立即计算。这意味着，无论条件是真还是假，元组里的两个数据（或函数调用）都会被执行。

请看下面的例子：

```Python
def action_a():
    print("A 被执行了")
    return "A"
def action_b():
    print("B 被执行了")
    return "B"

condition = True
```

使用条件表达式（推荐）：只有 action_b 会被执行

```python
result = action_b() if condition else action_a()

# 输出：B 被执行了
```

使用元组索引（不推荐）：A 和 B 都会被执行！

```python
result = (action_a(), action_b())[condition]

# 输出：
# A 被执行了
# B 被执行了
```

因此，除非元组中的元素是简单的常量（如字符串或数字），否则强烈不建议在实际编程中使用这种技巧。


## 练习

1. 计算收入税

某国家按照公民的收入来收取个人收入所得税，采用分段累进税率：收入中不超过 10 万元的部分按 10% 收取；超过 10 万元、不超过 50 万元的部分按 15% 收取；超过 50 万元的部分按 20% 收取。也就是说，高收入者并不是全部收入都按最高税率交税，而是每一档的收入只按该档的税率计算，最后把各档税金相加。例如收入 60 万元，应交税金为 10 万 × 10% + 40 万 × 15% + 10 万 × 20% = 9 万元。编写程序，输入一个人的收入值，计算打印应交税金。

2. 对三个数据排序

使用基础的条件语句编写一个函数，它的输入是三个实数，函数按照从小到大顺序打印出三个输入数据。


3. 判断三角形的三条边

输入三个正数，判断这三个数是否能够组成三角形的三条边（任意两边之和大于第三边）。

