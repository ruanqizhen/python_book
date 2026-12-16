# 魔法

只有魔法才能打败魔法啊。Python 这么强大，必须有点魔法来控制一下。

在编写自己的类的方法的时候，有些属性或方法的名字是不能随便用的，因为 Python 已经预定义了一些有特殊含义的名字，它们被称为魔法方法（Magic Methods）和魔法属性。在 Python 中，魔法方法和属性也被称为特殊方法和属性或者双下划线方法和属性。它们以双下划线为前后缀，例如，之前介绍过的 `__init__` 、 `__new__` 、 `__call__` 方法，`__name__`、 `__doc__` 属性等。

魔法方法和属性使得我们可以自定义对象的内部行为，这样就可以实现运算符重载（比如重新定义加减乘除的行为）、属性访问等高级功能。

## 构造、销毁、打印

我们通过一个简单的例子来了解这一些基本的魔法方法。假设我们要创建一个简单的 Point 类，表示二维平面上的一个点：

```python
class Point:
    # 初始化一个新创建的对象
    def __init__(self, x=0, y=0):
        self.x = x
        self.y = y
        print(f"创建点 ({self.x}, {self.y})")

    # 析构方法，当对象被销毁时调用
    def __del__(self):
        print(f"点 ({self.x}, {self.y}) 被销毁")

    # 返回一个“正式”的表示，通常可以用它来重新创建这个对象
    def __repr__(self):
        # 返回类名和参数，例如 "Point(1, 2)"
        return f"{self.__class__.__name__}({self.x}, {self.y})"

    # 返回一个“非正式”的表示，用于打印或日志
    def __str__(self):
        return f"({self.x}, {self.y})"
        
# 测试一下：
p = Point(1, 2)      # 输出: 创建点 (1, 2)
print(p)             # 输出: (1, 2)
print(repr(p))       # 输出: Point(1, 2)
del p                # 输出: 点 (1, 2) 被销毁
```
        
在上面的程序中：
* 当一个新对象被创建后，`__init__` 方法就会立刻执行，用于初始化对象的状态。在这里，我们初始化了 x 和 y 两个属性。
* 当对象被销毁（例如，当它不再被引用时）时，`__del__` 方法会被调用。我们的例子中只是打印了一个简单的消息，但在实际的应用中，它可能会被用于释放资源，如关闭文件、断开网络连接等。
* repr() 函数会调用 `__repr__` 方法。它返回一个字符串，表示Python表达式，重新创建这个对象时可以用这个表达式。在我们的例子中，repr(point) 将返回像 Point(1, 2) 这样的字符串。在[打印自身的程序](miscellaneous#repr-函数)一节，有一个关于这个函数的比较有趣的应用。
* 当我们打印一个对象或将其转化为字符串时，`__str__` 方法会被调用。在我们的例子中，str(point)将返回(1, 2)。


如果有多个变量同时指向一个对象，那么要等到所有指向这个对象的变量都被删除后，才会真正调用 `__del__` 销毁对象，比如：

```python
class Point:
    def __init__(self, x=0, y=0):
        self.x = x
        self.y = y
        print(f"创建点 ({self.x}, {self.y})")

    def __del__(self):
        print(f"点 ({self.x}, {self.y}) 被销毁")

p = Point(1, 2)      # 构造函数被调用
print("=====分割线======")
q = p                # 新变量指向原有对象，构造函数不会被调用
del p                # 还有其它变量指向这个对象，析构函数不会被调用
print("=====分割线======")
del q                # 所有变量均被删除，调用析构函数销毁对象

# 输出：
# 创建点 (1, 2)
# =====分割线======
# =====分割线======
# 点 (1, 2) 被销毁
```

注意： 在 Python 中，尽量避免依赖 `__del__` 来自动释放资源（如关闭文件或网络连接）。因为 Python 的垃圾回收机制并不保证 `__del__` 会立刻执行，甚至在循环引用、解释器退出等情况下可能根本不执行。首选的做法是使用上下文管理器（with 语句），把释放时机写得明明白白。

如果实在需要“对象没了就顺手清理一下”这种兜底机制，也别用 `__del__`，用标准库的 `weakref.finalize` 更可靠：它登记一个回调函数，在对象被回收时（或解释器正常退出时）执行，而且不会像 `__del__` 那样因为对象复活、循环引用等问题出幺蛾子。

```python
import weakref

class Connection:
    def __init__(self, name):
        self.name = name
        # 登记清理回调。注意：回调不能引用 self 本身，
        # 否则对象永远不会被回收，回调也就永远不会触发。
        self._finalizer = weakref.finalize(self, print, f"关闭连接 {name}")

conn = Connection("db")
del conn   # 输出: 关闭连接 db
```

当然，`weakref.finalize` 也只是兜底：能用 with 明确管理生命周期的，就不要把清理押在垃圾回收的时机上。

## 运算符

### 算数运算符

算术魔法方法用于重新定义对象的算术运算符行为。最常用的方法包括：

* `__add__(self, other)`: 定义加法行为。当程序中，使用 + 符号计算加法时，调用的就是对象的这个方法。
* `__sub__(self, other)`: 定义减法行为。
* `__mul__(self, other)`: 定义乘法行为。
* `__truediv__(self, other)`: 定义实数除法行为（Python 3 中的 /）。
* `__floordiv__(self, other)`: 定义整数除法行为（Python 3 中的 //）。
* `__mod__(self, other)`: 定义模除法（取余）行为。
* `__pow__(self, power[, modulo])`: 定义乘方行为。


Python 标准库的 fractions 模块中有一个 Fraction 类，它用于表示数学上的分数（注意它不是内置类，使用前需要导入）。我们下面编写一个简化版的 Fraction 类，用它来演示算术魔法方法的实现与使用。Fraction 类有两个属性分别表示分子和分母。它的实现方法如下：

```python
from math import gcd

class Fraction:
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("分母不能为 0！")
        if denominator < 0:
            # 规范化符号：负号统一放到分子上，分母永远为正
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

# 测试代码
f1 = Fraction(3, 4)
f2 = Fraction(5, 6)

print(f"{f1} + {f2} = {f1 + f2}")       # 输出: 3/4 + 5/6 = 19/12
print(f"{f1} - {f2} = {f1 - f2}")       # 输出: 3/4 - 5/6 = -1/12
print(f"{f1} * {f2} = {f1 * f2}")       # 输出: 3/4 * 5/6 = 5/8
print(f"{f1} / {f2} = {f1 / f2}")       # 输出: 3/4 / 5/6 = 9/10
```

顺带说明一下上面 `__init__` 里的符号规范化：分母为 0 直接报错；分母为负时把分子分母同乘 -1，让负号统一归分子、分母永远为正。这样 `Fraction(1, -2)` 和 `Fraction(-1, 2)` 存下来的都是 -1/2，后面比较、判等时才不会因为写法不同而对不上。

需要注意的是，这几个常用的运算符都是二元运算符，是两个对象之间的运算。在运算时，程序调用的是第一个对象的对应方法。以加法为例，在运算 `f1 + f2` 时，它会调用对象 f1 的 `__add__(self, other)` 方法。并且传递给这个方法的参数中，self 是 f1，other 是 f2。

运算符两端的对象可以不是同类型的数据，只要第一个对象的 `__add__` 方法支持就行。比如，我们可以把这个 Fraction 类中的 `__add__` 方法改造一下，让它能够与一个整数相加：

```python
from math import gcd

class Fraction:
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("分母不能为 0！")
        if denominator < 0:
            # 规范化符号：负号统一放到分子上，分母永远为正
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
            raise TypeError("加法运算仅支持 Fraction 或整数类型")
        
        return Fraction(new_numerator, new_denominator)

    def __repr__(self):
        return f"{self.numerator}/{self.denominator}"
        
# 测试代码
frac1 = Fraction(1, 2)
frac2 = Fraction(3, 4)

result1 = frac1 + frac2  # Fraction 类实例相加
result2 = frac1 + 3      # Fraction 类实例与整数相加

print(result1)           # 输出:  5/4
print(result2)           # 输出:  7/2
```

在上面的程序中，`__add__` 方法中检查了 other 参数的数据类型，如果它是另一个分数，那么使用分数的算法；如果它是一个整数，则采用整数的算法。因此，我们可以计算 `frac1 + 3`，分数与整数相加。但是如果试图计算 `3 + frac1` 就会出错，因为 int 对象的 `__add__` 方法并没有实现对 Fraction 对象的支持。如果需要计算 `3 + frac1` 可以使用反向算术运算符 `__radd__`：

```python
    # 处理 3 + frac1 的情况
    def __radd__(self, other):
        # 加法满足交换律，直接调用 __add__ 即可
        return self.__add__(other)
```

### 比较运算符

顾名思义，比较魔法方法用于重新定义对象之间的比较行为，常见的比较魔法方法包括：

* `__eq__(self, other)`: 定义等于的行为，使用 `==`。
* `__ne__(self, other)`: 定义不等于的行为，使用 `!=`。
* `__lt__(self, other)`: 定义小于的行为，使用 `<`。
* `__le__(self, other)`: 定义小于或等于的行为，使用 `<=`。
* `__gt__(self, other)`: 定义大于的行为，使用 `>`。
* `__ge__(self, other)`: 定义大于或等于的行为，使用 `>=`。

我们可以继续使用简化的 Fraction 类，用比较魔法方法比较两个分数之间的大小。不过先说写法上的讲究：六个比较方法不用挨个手写。标准库的 `functools.total_ordering` 装饰器能从 `__eq__` 加任意一个排序方法（通常是 `__lt__`）推导出其余的比较方法，我们只写这两个就够了。还有一个规矩：遇到不认识的类型，不要硬算、也不要随手抛错，而是返回 `NotImplemented`——这是告诉 Python“这个我处理不了，你去问对方那个对象，或者按默认规则办”。比如 `Fraction(1, 2) == "hello"` 应该得到 False，而不是因为去读字符串的 numerator 属性而崩掉。

```python
from functools import total_ordering
from math import gcd

@total_ordering
class Fraction:
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("分母不能为 0！")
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
        # 两个分数a/b 和 c/d的比较，转化为a*d < c*b（分母已规范化为正，不等号方向不用翻）
        return self.numerator * other.denominator < other.numerator * self.denominator

    def __hash__(self):
        # 与 __eq__ 保持一致：相等的分数，哈希值必须相等
        return hash((self.numerator, self.denominator))

    def __repr__(self):
        return f"{self.numerator}/{self.denominator}"

# 测试
f1 = Fraction(1, 2)  # 1/2
f2 = Fraction(3, 4)  # 3/4

print(f1 == f2)  # False
print(f1 < f2)   # True
print(f1 <= f2)  # True（total_ordering 推导出来的）
print(f1 > f2)   # False（同上）
print(f1 >= f2)  # False（同上）
print(f1 != f2)  # True（__ne__ 默认由 __eq__ 取反得到）
print(f1 == "hello")  # False，而不是报错
```

这里还藏着一条 eq/hash 契约，必须讲清：一旦在类里定义了 `__eq__`，Python 就会把这个类的 `__hash__` 自动置为 None，实例随之变得不可哈希——不能放进 set，也不能作 dict 的键。这不是惩罚，而是保护：哈希的规矩是“相等的对象哈希值必须相等”，而默认的哈希是按对象身份算的，和我们新定义的相等规则对不上，索性先禁用。想让实例重新可哈希，就得像上面那样显式定义 `__hash__`，并且保证它与 `__eq__` 一致（这里因为分数已经约分且分母为正，相等的分数分子分母必然相同，按二者算哈希就没问题）。反过来，如果对象是可变的、相等与否会随时间变化，那就别定义 `__hash__`，让它老老实实不可哈希，免得放进 set 之后再也找不回来。

### 类型转换

类型转换魔法方法用于对象的数据类型转换， Python 内置类型转换函数会调用它们。常见的方法包括：

* `__int__(self)`: 使用 int(obj) 时调用。
* `__float__(self)`: 使用 float(obj) 时调用。
* `__bool__(self)`: 使用 bool(obj) 时调用。

我们仍然使用简化的 Fraction 类，用它演示类型转换方法，例如转换为整数、浮点数和布尔值。这里有个坑要先说清：`int()` 的语义是向零截断（直接扔掉小数部分），而 `//` 是向下取整（朝负无穷方向）。正数时两者一样，负数时就分家了：`int(-1.5)` 是 -1，而 `-3 // 2` 是 -2。所以 `__int__` 不能图省事写成 `self.numerator // self.denominator`，得按截断的规矩算。

```python
from math import gcd

class Fraction:
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("分母不能为 0！")
        if denominator < 0:
            # 规范化符号：负号统一放到分子上，分母永远为正
            numerator, denominator = -numerator, -denominator
        common = gcd(numerator, denominator)
        self.numerator = numerator // common
        self.denominator = denominator // common

    def __int__(self):
        # int() 是向零截断，不是向下取整：先对绝对值做整除，再把符号贴回去
        quotient = abs(self.numerator) // self.denominator
        return quotient if self.numerator >= 0 else -quotient

    def __float__(self):
        # 转换为浮点数
        return self.numerator / self.denominator

    def __bool__(self):
        # 如果分数不为 0，那么为 True，否则为 False
        return self.numerator != 0

    def __str__(self):
        return f"{self.numerator}/{self.denominator}"

# 测试
f = Fraction(3, 4)
print(int(f))     # 0
print(float(f))   # 0.75
print(bool(f))    # True, 因为 3/4 不是 0

print(int(Fraction(-3, 2)))  # -1，向零截断；若用 // 会得到 -2，那就错了
print(Fraction(3, -2))       # -3/2，分母的负号被规范化到了分子上

f_zero = Fraction(0, 1)
print(bool(f_zero))  # False, 因为分子是 0
```

`__bool__` 还有一条回退规则值得记住：如果一个类没有定义 `__bool__`，Python 会退而用 `__len__` 来判真假——长度非零为 True，长度为零为 False。所以下面一节的容器类哪怕不写 `__bool__`，空容器在 `if` 里也是假的。如果两个方法都没定义，那实例永远为 True。

## 数据结构

容器魔法方法用于定义自定义那种类似于 Python 容器（例如列表、字典）的对象。以下是一些常见的容器魔法方法：

* `__len__(self)`: 返回容器中的元素数。对应于内置函数 len()。
* `__getitem__(self, key)`: 用于访问容器中的元素。对应于 obj[key] 的行为。
* `__setitem__(self, key, value)`: 为容器中的某个元素分配值。对应于 obj[key] = value 的行为。
* `__delitem__(self, key)`: 删除容器中的某个元素。对应于 del obj[key] 的行为。
* `__contains__(self, item)`: 用于检查容器是否包含某个元素。对应于 item in obj 的行为。
* `__iter__(self)`: 返回容器的迭代器。对应于 iter(obj) 的行为。

假设我们要创建一个简单的排序序列类，该类的行为类似 Python 自带的列表的基本功能，独特之处在于它内部的数据总是按大小排序。为了简单起见，我们在其内部用普通列表来保存数据，虽然这样效率不高。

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

# 测试
lst = SortedList([3, 1, 2])
print(lst)           # [1, 2, 3]
lst.append(0)
print(lst)           # [0, 1, 2, 3]
lst[1] = 5           # 把第二个元素的值改为 5,之后，数据会重新排序
print(lst)           # [0, 2, 3, 5]
del lst[2]
print(lst)           # [0, 2, 5]
```


## 属性访问

属性访问魔法方法用于自定义属性的访问、设置、删除等行为。以下是一些常用的属性访问魔法方法：

* `__getattr__(self, name)`: 当尝试访问一个不存在的属性时调用此方法。
* `__setattr__(self, name, value)`: 设置一个属性的值时调用此方法。
* `__delattr__(self, name)`: 当尝试删除一个属性时调用此方法。
* `__getattribute__(self, name)`: 当尝试访问任何属性时都会调用此方法。

假设我们要创建一个类，该类在设置任何属性时都会存储历史记录，并且我们想要确保某些属性名称不能被设置。

```python
class HistoricalAttributes:
    def __init__(self):
        # 使用 super().__setattr__ 绕过自定义的逻辑，防止初始化崩溃
        super().__setattr__('_history', {})
        super().__setattr__('_forbidden_attributes', ["forbidden", "history"])

    def __setattr__(self, name, value):
        # 此时 self._history 已经安全存在了
        if hasattr(self, '_forbidden_attributes'):
            if name in self._forbidden_attributes:
                raise AttributeError(f"'{name}' 是一个只读属性。")
            
        # 记录历史
        if name not in self._history:
            self._history[name] = []
        self._history[name].append(value)
        
        super().__setattr__(name, value)

    def history_of(self, name):
        # 返回属性的历史记录
        return self._history.get(name, [])

# 测试
obj = HistoricalAttributes()
obj.x = 10
obj.x = 20
obj.y = 5
print(obj.history_of('x'))  # 输出：[10, 20]
print(obj.history_of('y'))  # 输出：[5]
# obj.forbidden = 99        # 抛出 AttributeError: 'forbidden' 是一个只读属性。
```



## 上下文管理

当使用with语句时，上下文管理器可以保证资源，如文件、网络连接或数据库连接，被正确地获取和释放，无论在上下文中是否出现了异常。两个与此相关的方法分别是：

* `__enter__(self)`： 当执行with语句时被调用。这个方法的返回值被 with 语句的目标（或as子句中的变量）所使用。常用于初始化和返回需要管理的资源。
* `__exit__(self, exc_type, exc_value, traceback)`： 当 with 块的代码执行完毕（或在执行过程中抛出异常时）被调用。如果在 with 块中没有发生异常，exc_type、 exc_value 和 traceback 将会是 None。如果这个方法返回 True，表示压制 with 块中抛出的异常，否则异常会继续传播。

假设， 我们需要编写一个计时器类，这个计时器会在 with 块的代码执行时开始计时，并在代码执行完成后停止计时，然后打印出执行时间。


计时要用对时钟：这里用 `time.perf_counter()`，它是单调时钟，只会向前走，专门用来量时间间隔。不要用 `time.time()` 计时——那是墙上时钟（日历时间），系统校时、手动改时间都可能让它往回跳，量出来的耗时甚至能是负数。

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self  # 这里的 self 会被 with 语句的 as 子句所使用

    def __exit__(self, exc_type, exc_value, traceback):
        self.end = time.perf_counter()
        print(f"耗时: {self.end - self.start:.2f} 秒")
        return False  # 如果发生异常，不要压制它

# 使用示例
with Timer() as t:
    for _ in range(1000000):
        pass

# 输出类似于:耗时: 0.13 秒
```

## 常用属性

* `__dict__`

这是一个字典，包含了对象的所有属性。当创建一个对象时，Python 通常会为其创建一个字典来保存所有属性，这样可以在运行时动态地向对象添加新的属性。

```python
class MyClass:
    def __init__(self, x, y):
        self.x = x
        self.y = y

obj = MyClass(1, 2)
print(obj.__dict__)  # 输出：{'x': 1, 'y': 2}

obj.value = 3        # 为对象添加一个新属性
print(obj.__dict__)  # 输出：{'x': 1, 'y': 2, 'value': 3}
```

* `__slots__`

使用字典保存对象的属性虽然灵活，但字典有额外的内存开销。如果我们已经知道对象只需要固定的几个属性，那么使用 `__slots__` 可以避免这种字典开销，从而更有效地使用内存。定义 `__slots__` 的方法是在类中创建一个名为 `__slots__` 的属性，并将期望的属性名作为字符串保存在一个元组或列表中。

```python
from math import gcd

class Fraction:
    __slots__ = ('numerator', 'denominator')
    
    def __init__(self, numerator, denominator=1):
        if denominator == 0:
            raise ValueError("分母不能为 0！")
        if denominator < 0:
            # 规范化符号：负号统一放到分子上，分母永远为正
            numerator, denominator = -numerator, -denominator

        common = gcd(numerator, denominator)
        self.numerator = numerator // common
        self.denominator = denominator // common

# 测试
f = Fraction(1, 2)  # 1/2

# 下面的代码会报错，因为 __slots__ 限制了只能有 'numerator' 和 'denominator' 这两个属性
# f.value = 3
```    
    
在上面的例子中，我们只能为 Fraction 的实例设置 numerator 和 denominator 这两个属性。尝试设置其他属性会抛出一个 AttributeError。

`__slots__` 有几个容易踩的坑，先一并交代清楚：

* 子类不写 `__slots__`，就会恢复 `__dict__`：子类实例又能随便加属性，省内存的效果也就没了。要保持效果，每个子类都得写自己的 `__slots__`（只写新增的属性名，不要重复父类的）。子类写了 `__slots__ = ()` 也是可以的，表示不新增槽位。
* 弱引用受限：默认情况下，带 `__slots__` 的实例不能被弱引用（`weakref.ref(obj)` 会报错），除非把 `'__weakref__'` 也加进 `__slots__` 里。同理，想要 `__dict__` 就把 `'__dict__'` 加进去——但那样省内存的初衷也就打折了。
* 多继承有布局冲突的限制：如果多个基类都带非空的 `__slots__`，子类的实例布局没法拼出来，Python 会直接报错（`TypeError: multiple bases have instance lay-out conflict`）。多继承时通常只能有一个基类带非空 slots，其余基类要么没有 slots，要么 slots 为空。
* 现代写法：如果是数据类，不必手写 `__slots__`，用 `@dataclass(slots=True)` 即可，字段声明和槽位一并搞定：

```python
from dataclasses import dataclass

@dataclass(slots=True)
class Point:
    x: float
    y: float

p = Point(1, 2)
# p.z = 3   # 抛出 AttributeError，没有这个槽位
```
        

* `__doc__`

这个属性返回类的文档。

```python
class MyClass:
    """This is a docstring for MyClass."""
    pass

print(MyClass.__doc__)  # 输出：This is a docstring for MyClass.
```

* `__name__`

对于类，这返回类的名称。对于模块，返回模块的名称。

```python
print(MyClass.__name__)  # 输出：MyClass
```

* `__module__`

这个属性保存了定义这个类或函数的模块名。

```python
print(MyClass.__module__)  # 通常输出：__main__
```

* `__bases__`

这个属性是一个包含所有基类的元组。

```python
class Parent:
    pass

class Child(Parent):
    pass

print(Child.__bases__)  # 输出：(<class '__main__.Parent'>,)
```

* `__class__`

它返回对象所属的类。

```python
obj = MyClass()
print(obj.__class__)  # 输出：<class '__main__.MyClass'>
```
