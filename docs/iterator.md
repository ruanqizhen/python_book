# 数据容器

## 面向对象的迭代器

我们在前文已经多次提及迭代器了，并且介绍了使用[生成器](generator#生成器函数)创建迭代器的方法。这一节，我们深入讨论一下迭代器内部构造和工作原理，以及如何使用面向对象的编程方式实现迭代器。


### 迭代器协议

迭代器协议规定了两个特殊的方法：`__iter__()` 和 `__next__()`，这意味着实现了这两个方法的对象，就可以被当做迭代器。

* `__iter__()` 方法： 返回迭代器对象本身。针对迭代器运行 iter() 函数，或是在 for 循环中去迭代一个迭代器的时候，调用的就是这个方法。
* `__next__()` 方法： 返回迭代器中的下一个元素。针对迭代器运行 next() 函数时，调用的就是这个方法。如果没有更多元素可用，`__next__()` 应该抛出 StopIteration 异常。每次调用 `__next__()` 方法时，迭代器都会记住当前的状态，以便在下次调用时从上次离开的地方继续。

从协议中可以看出，迭代器是惰性求值的，它不会在一开始就计算出所有元素，而是在每次调用 next() 时才产生一个元素。这使得迭代器特别适用于处理大量或无限的数据集合。迭代器只能向前移动，不能回退到之前的元素，也不能复制迭代器的状态。

下面是一个自定义迭代器的示例，该迭代器能够返回一个递增的数列，直到达到一个上限：

```python
class CountUpTo:
    def __init__(self, max):
        self.max = max
        self.num = 0  # 初始化 self.num

    def __iter__(self):
        return self

    def __next__(self):
        if self.num < self.max:
            result = self.num
            self.num += 1
            return result
        else:
            raise StopIteration

# 创建迭代器
counter = CountUpTo(5)
# 测试
print(next(counter))     # 输出: 0
print(next(counter))     # 输出: 1
print(next(counter))     # 输出: 2
print(next(counter))     # 输出: 3
print(next(counter))     # 输出: 4
# print(next(counter))     # 已经到头，再调用 next 会产生 StopIteration 异常
```

上面程序实现的 CountUpTo 类与我们前文介绍的生成器函数 [count_up_to()](generator#生成器函数) 函数的功能是完全相同的。

### 通过可迭代对象实例化迭代器

程序中经常使用迭代器，很多都不是我们自己写的，而是从可迭代对象那里获得的。比如最常见的列表，使用 iter() 函数可以从可迭代对象那里获得一个迭代器：

```python
my_list = [1, 2, 3]
my_iter = iter(my_list)

print(next(my_iter))  # 输出 1
print(next(my_iter))  # 输出 2
```

在这个例子中，my_list 是一个可迭代对象，my_iter 是从 my_list 创建的迭代器。

### 可迭代对象与迭代器不是一回事

这里有个很容易踩的坑，值得单独说清楚。可迭代对象（iterable）和迭代器（iterator）是两个不同的角色：

* **可迭代对象**只需要实现 `__iter__()`，它的职责是「交出一个迭代器」。列表、元组、字符串、字典都是可迭代对象，但它们本身不是迭代器——列表没有 `__next__()`，你不能对列表直接调用 `next()`。
* **迭代器**同时实现 `__iter__()` 和 `__next__()`，其中 `__iter__()` 返回它自己。它内部记着「读到哪了」这个状态，只能向前走，读完就没了。

关键区别在**能不能反复遍历**。对列表调用两次 `iter()`，得到的是两个互不干扰的新迭代器，所以列表可以一遍又一遍地 for 循环，嵌套循环也不会互相影响。而上面写的 CountUpTo 把容器和迭代器合二为一：`__iter__()` 返回的是它自己，进度就存在 `self.num` 里。于是它只能迭代一次：

```python
counter = CountUpTo(3)
print(list(counter))  # 输出: [0, 1, 2]
print(list(counter))  # 输出: []，已经耗尽了，而且不报错

nums = [0, 1, 2]
print(list(nums))     # 输出: [0, 1, 2]
print(list(nums))     # 输出: [0, 1, 2]，想遍历几遍都行
```

第二次遍历拿到空结果、还不抛异常，是这类 bug 最阴险的地方：程序不崩，只是悄悄少了一批数据。生成器对象也是同样的「一次性」脾气，这一点在[生成器](generator)一节已经提过。

如果你的类在概念上是一个「集合」或「范围」，读者自然会期待它能反复遍历，那就应该把两个角色分开：容器只负责在 `__iter__()` 里**每次返回一个新的迭代器对象**。最省事的写法是让 `__iter__()` 成为生成器函数——函数体里带 `yield`，每次调用都会产生一个全新的生成器，进度各记各的：

```python
class CountUpTo:
    def __init__(self, max):
        self.max = max

    def __iter__(self):
        num = 0
        while num < self.max:
            yield num
            num += 1

counter = CountUpTo(3)
print(list(counter))  # 输出: [0, 1, 2]
print(list(counter))  # 输出: [0, 1, 2]，可以反复遍历了
```

（这个例子甚至可以直接 `return iter(range(self.max))`。）反过来，如果你的类表示的是一条数据流——读文件、收网络包——一次性反而是正确的语义，那就老老实实做成迭代器，并在文档里写明它只能消费一次。判断标准就一条：读者会不会理所当然地遍历第二遍。

## itertools 库

Python 在 itertools 标准库模块中提供了一系列的迭代器，可以帮助我们进行复杂的迭代操作，比如组合数据、过滤数据等。使用 itertools 可以使代码更加简洁、高效、易于阅读。其实我们在前面的内容中已经介绍过好几个 itertools 库中的迭代器了，这里再集中介绍几个最常用的迭代器。

### 无限迭代器

* count(start=0, step=1): 从 start 开始，无限地产生等差数列。
* cycle(iterable): 无限地重复给定的序列。
* repeat(object[, times]): 重复一个对象，无限次或指定次数。

在[生成素数序列](high_order#生成素数序列)时，我们曾经利用过这个 count 迭代器。

```python
from itertools import count, cycle, repeat

# 从 10 开始的无限等差数列，步长为 2
for num in count(10, 2):
    if num > 20:   # 为了避免无限循环，添加一个退出条件
        break
    print(num)

# 无限重复列表 [1, 2, 3]
counter = 0
for item in cycle([1, 2, 3]):
    if counter > 8:  # 为了避免无限循环，添加一个退出条件
        break
    print(item)
    counter += 1

# 重复字符串 "Hello" 5 次
for item in repeat("Hello", 5):
    print(item)
```

在使用这类可以无限产生元素的迭代器时，要小心避免造成[死循环](loop#死循环)。也要避免把无限迭代器作为参数传递给函数，比如 `print(*count())` 会尝试解包生成器能生成的所有的值，造成内存耗尽。

使用无限迭代器时，需要使用条件判断或限制迭代次数来避免死循环，内存耗尽等问题。

### 有限迭代器

有限迭代器种类繁多，我们使用示例分别介绍一下：

#### 累积结果

accumulate(iterable[, func, *, initial=None]): 返回累积总和或其他二元函数的累积结果。

```python
from itertools import accumulate
import operator

# 累加
data = [1, 2, 3, 4, 5]
result = list(accumulate(data))
print(result)  # 输出: [1, 3, 6, 10, 15]

# 累积乘积
result = list(accumulate(data, operator.mul))
print(result)  # 输出: [1, 2, 6, 24, 120]
```

accumulate 的功能与 [reduce()](high_order#reduce) 函数有些类似。最主要的区别在于 reduce() 函数只返回最终的累积结果，而 accumulate 会把中间累积运算的每一步过程都返回回来。

#### 连接

chain(*iterables): 连接多个迭代器为一个长序列。

```python
from itertools import chain

# 连接多个列表
result = list(chain([1, 2, 3], ['a', 'b', 'c']))
print(result)  # 输出: [1, 2, 3, 'a', 'b', 'c']
```

chain() 函数在效果上与 + 运算符非常类似，它们都可以将多个序列连接在一起。区别在于， chain() 函数可以接收任何迭代对象，返回的是一个迭代器；而 + 运算符要求操作的对象类型相同（例如两个列表或两个元组），其返回结果是与输入类型相同的一个新的完整序列，而不是迭代器。chain() 函数有更高的内存效率，适合处理大数据。

**Python 3.15 补充**：`[*a for a in iters]` 被官方文档列为 `itertools.chain()` 的直接替代写法。注意推导式会一次性生成完整列表，而 `chain()` 是惰性返回迭代器，处理大数据时仍应优先使用 `chain()`。

#### 过滤

接下来介绍的几个函数，都与过滤数据相关。与前文介绍的 [filter() 函数](high_order#filter)有相似功能。

* compress(data, selectors): 根据 selectors 中的布尔值筛选 data 中的元素。

```python
from itertools import compress

# 根据布尔值筛选元素
data = [1, 2, 3, 4, 5]
selectors = [True, False, True, False, True]
result = list(compress(data, selectors))
print(result)  # 输出: [1, 3, 5]
```

compress() 根据另一个布尔序列来筛选元素，而 filter() 函数根据一个函数的返回值来筛选元素。

* dropwhile(predicate, iterable): 当 predicate 为真时跳过元素，然后返回剩下的元素。

```python
from itertools import dropwhile

# 当元素小于 3 时跳过
result = list(dropwhile(lambda x: x < 3, [1, 2, 3, 4, 5, 2, 1]))
print(result)  # 输出: [3, 4, 5, 2, 1]
```

dropwhile() 和 filter() 函数的区别： dropwhile 只在序列的起始进行条件判断，一旦条件不满足就停止判断并包含剩余的所有元素。而 filter() 会对序列中的每个元素进行条件判断。

* takewhile(predicate, iterable): 当 predicate 为真时产生元素，一旦为假就停止。
与 dropwhile 相对应。

```python
from itertools import takewhile

# 当元素小于 3 时产生元素
result = list(takewhile(lambda x: x < 3, [1, 2, 3, 4, 5]))
print(result)  # 输出: [1, 2]
```

* filterfalse(predicate, iterable): 产生使得 predicate 返回假的元素。

```python
from itertools import filterfalse

# 产生使得 lambda 返回假的元素
result = list(filterfalse(lambda x: x % 2, [1, 2, 3, 4, 5]))
print(result)  # 输出: [2, 4]
```

filterfalse() 与 filter() 函数的筛选逻辑正相反： filter() 返回那些使测试函数为真的元素，而 filterfalse() 返回那些使测试函数为假的元素。

#### 分割

* islice(iterable, start, stop[, step]): 从序列中切片返回选定元素。

islice 在功能上相当于切片操作，但是切片操作只能应用于序列类型的数据，列表、元组、字符串，而 islice 应用于任何可迭代对象，并且它返回的是一个迭代器，而不是序列类型的数据。

```python
from itertools import islice

# 从序列中切片
result = islice(range(10), 2, 8, 2)
print(list(result))  # 输出: [2, 4, 6]
```

* groupby(iterable, key=None): 按照 key 函数的返回值对序列中相邻元素进行分组。

groupby 主要用于对复杂数据结构进行分组操作，特别是当想要根据某个特定的属性或条件对数据集进行分组时。

```python
from itertools import groupby

# 根据长度分组
data = ['abc', 'de', 'fgh', 'i', 'jk']
# groupby 之前必须先排序，否则只能合并相邻项
data.sort(key=len) 

for k, g in groupby(data, key=len):
    print(k, list(g)) 
    
# 排序后的输出:
# 1 ['i']
# 2 ['de', 'jk']
# 3 ['abc', 'fgh']
```

另一个示例，按班级对学生进行分组：

```python
from itertools import groupby

students = [
    {"name": "张三", "class": "A"},
    {"name": "李四", "class": "B"},
    {"name": "王五", "class": "A"},
    {"name": "赵六", "class": "B"}
]

# 首先按照班级排序
students.sort(key=lambda x: x["class"])

# 然后使用 groupby
for key, group in groupby(students, key=lambda x: x["class"]):
    print(key, list(group))
```

#### 打包、拆包

* starmap(function, iterable): 使用参数从 iterable 中解包得到，并将它们应用到 function。

与 [map() 函数](high_order#map)功能相同，但参数格式不同。如果每次操作的所有参数已经被组织成元组或列表，那么使用 starmap 更为合适；如果参数是分开的几个列表，或者每次操作只有一个参数，那么使用 map 更为方便。

```python
from itertools import starmap

# 使用参数解包应用函数
result = list(starmap(pow, [(2, 3), (3, 2)]))
print(result)  # 输出: [8, 9]
```

* zip_longest(*iterables, fillvalue=None): 与内置的 [zip() 函数](loop#zip-函数)类似，但以最长的可迭代对象为准。

```python
from itertools import zip_longest

# 以最长的可迭代对象为准的 zip
result = list(zip_longest('ABCD', 'xy', fillvalue='-'))
print(result)  # 输出: [('A', 'x'), ('B', 'y'), ('C', '-'), ('D', '-')]
```

#### 分批、相邻、复制

还有三个较新但非常实用的函数，值得单独认识一下。

* pairwise(iterable): 产生相邻元素组成的二元组（Python 3.10 新增）。算相邻差值、比较前后两项时用它，不必再写下标：

```python
from itertools import pairwise

readings = [10, 13, 17, 16]
diffs = [b - a for a, b in pairwise(readings)]
print(diffs)  # 输出: [3, 4, -1]
```

元素少于两个时，pairwise 不产生任何结果。

* batched(iterable, n): 把元素按每 n 个切成一批，每批是一个元组（Python 3.12 新增）。批量调 API、批量写数据库时很顺手：

```python
from itertools import batched

for batch in batched(range(7), 3):
    print(batch)
# 输出:
# (0, 1, 2)
# (3, 4, 5)
# (6,)
```

最后一批可以不足 n 个；如果业务上不允许出现残缺的批次，可以传 `strict=True`（Python 3.13 起支持），最后一批不满时它会抛出 ValueError，而不是悄悄放行。

* tee(iterable, n=2): 把一个迭代器复制成 n 个互不干扰的迭代器。当数据只能读一遍、却需要两个独立的消费者时用它：

```python
from itertools import tee

squares = (x * x for x in range(5))  # 生成器只能消费一次
for_sum, for_max = tee(squares)
print(sum(for_sum))  # 输出: 30
print(max(for_max))  # 输出: 16
```

tee 有两个注意点。其一，调用 tee 之后就不要再直接使用原来的迭代器了，否则复制出来的几份会漏数据。其二，tee 靠内部缓存来让几份迭代器各走各的进度，如果其中一份跑得太靠前，缓存会一直涨——所以源头若是列表这类可以反复遍历的容器，直接 `iter()` 两次更便宜，tee 只留给真正一次性的数据流。

### 排列组合

这一组函数，都是用来产生排列组合结果的。

* product(*iterables, repeat=1): 计算笛卡尔积（Cartesian product）。笛卡尔积是来自两个或多个集合的所有可能的有序对组合。它会从每个集合中取出一个元素，组合成所有可能的元组。

```python
from itertools import product

# 计算两个列表的笛卡尔积
result = list(product([1, 2], ['a', 'b']))
print(result)  # 输出: [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]
```


* permutations(iterable, r=None): 产生序列的所有可能排列。r 指定排列的长度，默认是全部元素。
```python
from itertools import permutations

# 产生所有可能的三元素排列
result = list(permutations([1, 2, 3], 3))
print(result)  # 输出: [(1, 2, 3), (1, 3, 2), (2, 1, 3), (2, 3, 1), (3, 1, 2), (3, 2, 1)]
```

* combinations(iterable, r): 产生序列的所有组合，不考虑元素的顺序。r 指定组合的长度。

```python
from itertools import combinations

# 产生所有可能的两元素组合
result = list(combinations([1, 2, 3], 2))
print(result)  # 输出: [(1, 2), (1, 3), (2, 3)]
```


* combinations_with_replacement(iterable, r): 产生序列的所有组合，允许元素重复。r 指定组合的长度。
```python
from itertools import combinations_with_replacement

# 产生所有可能的两元素组合，允许重复
result = list(combinations_with_replacement([1, 2, 3], 2))
print(result)  # 输出: [(1, 1), (1, 2), (1, 3), (2, 2), (2, 3), (3, 3)]
```

## 枚举

枚举在很多编程语言里都是基本的数据类型。在 Python 中，枚举不是基础数据类型，而是一个表示固定集合中元素的类。这些元素都是常量，不应该被更改。使用枚举可以为一组相关的[常量](variable#常量)提供有意义的名称，使代码更具可读性。

### 创建枚举

要在 Python 中创建枚举，需要使用 enum 模块中的 Enum 类：

```python
from enum import Enum

class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = 3
```

在这里，Color 是一个枚举，它有三个成员：RED、GREEN 和 BLUE。

枚举成员有名称和值，每个成员都是唯一的。枚举成员是不可变的，一旦定义就不能更改。

### 访问枚举成员

可以通过成员的名称或值来访问枚举成员：

```python
print(Color.RED)        # 输出: Color.RED
print(Color.RED.name)   # 输出: RED
print(Color.RED.value)  # 输出: 1
```

### 遍历枚举

可以遍历枚举的所有成员：

```python
for color in Color:
    print(color.name, color.value)
```

### 使用自动分配值

如果不为枚举成员指定值，它们会自动分配整数值，从 1 开始递增：

```python
from enum import auto, Enum

class Color(Enum):
    RED = auto()
    GREEN = auto()
    BLUE = auto()
```

此时，RED 的值为 1，GREEN 的值为 2，BLUE 的值为 3。

### StrEnum 与 IntEnum：和外部世界打交道

普通 Enum 有个不便之处：成员和它的值是两回事。`Color.RED == 1` 的结果是 False，把它塞给 `json.dumps()` 还会直接报错。可现实中枚举值经常要进 JSON、写配置文件、存数据库、拼 URL——这时就需要 Python 3.11 新增的两个「混血」枚举：

* **IntEnum** 的成员同时是 int：`Priority.HIGH == 3` 为 True，可以参与算术，序列化成 JSON 时就是一个普通数字。
* **StrEnum** 的成员同时是 str：`Status.PENDING == "pending"` 为 True，序列化成 JSON 时就是普通字符串，写进配置文件、环境变量也不用再手动取 `.value`。

```python
import json
from enum import IntEnum, StrEnum

class Status(StrEnum):
    PENDING = "pending"
    DONE = "done"

class Priority(IntEnum):
    LOW = 1
    HIGH = 3

print(Status.PENDING == "pending")            # 输出: True
print(json.dumps({"status": Status.DONE}))    # 输出: {"status": "done"}
print(Priority.HIGH == 3, Priority.HIGH + 1)  # 输出: True 4
print(Status("pending"))                      # 输出: Status.PENDING，从外部读回时这样还原
```

经验法则：枚举值只在程序内部流转，用普通 Enum，类型更严格，不会和裸数字、裸字符串混为一谈；一旦要跨出进程边界（JSON、配置、数据库、命令行参数），就用 StrEnum 或 IntEnum，省掉一层转换。

还有一个细节：`auto()` 在不同枚举类下取值规则不同。普通 Enum 和 IntEnum 里，`auto()` 从 1 开始递增，和前面讲的一样；但 StrEnum 里 `auto()` 取的是成员名的小写形式：

```python
from enum import auto, IntEnum, StrEnum

class Priority(IntEnum):
    LOW = auto()    # 1
    HIGH = auto()   # 2

class Status(StrEnum):
    PENDING = auto()     # "pending"
    IN_PROGRESS = auto() # "in_progress"
```

不过要提醒一句：如果枚举值会落盘存储（进数据库或配置文件），最好老老实实写死每个值，不要用 `auto()`。否则日后有人调整成员顺序、插入新成员，存量数据里的数字就全对不上了。

### 检查枚举成员

可以检查某个值或名称是否是枚举中的成员：

```python
print(Color(1))       # 输出: Color.RED
print(Color['RED'])   # 输出: Color.RED
```

### 枚举的比较

枚举成员不能进行大小比较，但可以进行身份和等值比较：

```python
print(Color.RED is Color.RED)   # 输出: True
print(Color.RED == Color.GREEN) # 输出: False
```

### 类型检查

在使用枚举数据的时候，可以进行类型检查，防止使用无效的值。比如：

```python
from enum import Enum

# 定义一个枚举类
class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = 3

def print_color(color):
    if not isinstance(color, Color):
        raise ValueError("不是一个有效的 Color 枚举成员")
    print("选中的颜色是:", color.name)

# 正确使用枚举
print_color(Color.RED)  # 输出: 选中的颜色是: RED

# 错误使用枚举
try:
    print_color(1)  # 尝试传入一个非枚举值
except ValueError as e:
    print(e)  # 输出: 不是一个有效的 Color 枚举成员
```

上面程序中的 print_color() 函数，对输入数据的类型进行了检查，看看输入参数是否是 Color 枚举类型，如果不是，它会抛出一个异常。


### 定义更复杂的枚举

枚举作为一个类，也可以具有一些方法。下面的程序为 Color 枚举类添加了打印描述的方法，和混合不同颜色的方法：

```python
from enum import Enum

class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = 3
    PURPLE = 4

    def describe(self):
        return f"颜色名：{self.name}；颜色值：{self.value}"

    # 混合颜色
    @classmethod
    def mix(cls, color1, color2, ratio=0.5):
        if color1 == cls.RED and color2 == cls.BLUE or color1 == cls.BLUE and color2 == cls.RED:
            if ratio == 0.5:  # 这里是一个简化的示例，假设只有 0.5 的比例是 PURPLE
                return cls.PURPLE
        return f"按照比例 {ratio} 混合 {color1.name} 和 {color2.name} 无法产生已定义的颜色"

print(Color.RED.describe())              # 输出: 颜色名：RED；颜色值：1

# 演示颜色组合
result = Color.mix(Color.RED, Color.BLUE)
if isinstance(result, Color):
    print(f"混合后的颜色是 {result.name}")   # 输出: 混合后的颜色是 PURPLE
else:
    print(result)

result = Color.mix(Color.RED, Color.BLUE, 0.3)
print(result)         # 输出: 按照比例 0.3 混合 RED 和 BLUE 无法产生已定义的颜色
```


## 命名元组 

Python 中可以给元组的元素命名，这样的元组就是命名元组（Namedtuples）。相比于普通的元组，命名元组可读性更好，它可以通过名称（而不是索引）获取元组的元素。Python 中使用 namedtuple 函数来创建命名元组。比如：

```python
from collections import namedtuple

# 定义一个命名元组
Person = namedtuple("Person", ["name", "age", "gender"])

# 创建一个Person对象
p1 = Person(name="阮奇桢", age=40, gender="男")

print(p1.name)         # 输出: 阮奇桢
print(p1.age)          # 输出: 40
print(p1.gender)       # 输出: 男

# 使用索引
print(p1[0])           # 输出: 阮奇桢

# 将命名元组转化为字典
print(p1._asdict())    # 输出: {'name': '阮奇桢', 'age': 40, 'gender': '男'}

# 替换命名元组的字段值
p2 = p1._replace(name="栓柱")
print(p2)              # 输出: Person(name='栓柱', age=40, gender='男')

# 获取所有字段名称
print(Person._fields)  # 输出: ('name', 'age', 'gender')
```

虽然命名元组提供了类似于类的功能，但它们仍然是元组，因此它们的值是不可变的。这意味着你不能更改已创建的命名元组的字段值，但可以使用 ._replace() 方法返回一个新的命名元组，其某些字段值已更改。

在 Python 3.6 之后，推荐使用 typing.NamedTuple，它支持类型提示，且语法更加清晰：

```python
from typing import NamedTuple

class Person(NamedTuple):
    name: str
    age: int
    gender: str

p1 = Person(name="阮奇桢", age=40, gender="男")
```

类式写法的好处不止类型提示：字段可以带默认值，还可以直接在类里定义方法（包括 property），和写普通类没什么两样：

```python
from typing import NamedTuple

class Person(NamedTuple):
    name: str
    age: int
    gender: str = "未注明"   # 有默认值的字段要排在没有默认值的字段后面

    def introduce(self):
        return f"我是{self.name}，今年{self.age}岁。"

p1 = Person(name="阮奇桢", age=40)
print(p1.gender)        # 输出: 未注明
print(p1.introduce())   # 输出: 我是阮奇桢，今年40岁。
```

默认值让构造更省事，方法则把「和这组数据绑在一起的逻辑」收回类里，而不是散落在各处的小函数中。别忘了它骨子里仍是元组：不可变、可以解包、可以用下标，`_replace()` 和 `_asdict()` 也都照常可用。
