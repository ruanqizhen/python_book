# 装饰器

装饰器能够在不修改现有代码的情况下增强或改变函数的功能。本质上，装饰器是一个接受函数作为参数的函数，并返回一个新的函数。返回一个新的函数，这个函数对输入函数的功能进行了修改或扩展。

## 基本用法

### 为函数运行计时

假设我们发现自己的程序运行很慢，想查看一下问题出在了哪里。最简单的办法是给有可能运行慢的函数都添加一个计时，看看每个函数到底运行了多少时间。比如，有一个函数，名为 my_slow_function()，它实现了某些功能，现在想给它加个计时，就这样写：

```python
import tempfile
import time

def my_slow_function():
    start_time = time.perf_counter()    # 记录开始时间
    
    # 这下面一段是原本函数中的代码，在一个临时文件中写入一些数据
    # 创建一个临时文件
    with tempfile.NamedTemporaryFile(delete=False, mode='wb') as temp_file:
        # 随便写入一些数据
        for i in range(1000):
            # 将字符串转换为字节对象并写入一个新行
            temp_file.write((str(i) + '\n').encode('utf-8')) 
            
        # 获取临时文件的路径以便稍后使用    
        temp_file_path = temp_file.name  
    # 原函数中的代码到此结束
    
    end_time = time.perf_counter()       # 记录结束时间
    print(end_time - start_time) # 打印函数运行的总时间
    
    # 下面是原函数的返回语句
    return temp_file_path
```

上面程序中，my_slow_function() 函数创建了一个临时文件，然后在里面写了一些数据。在函数开始和结束的地方，我们使用了 time.perf_counter() 函数来记录时刻。perf_counter 是单调时钟、精度高，专门用来测耗时；不要用 time.time() 计时——那是墙上时钟，会被系统校时（NTP）拨动，测出的间隔可能突然变大甚至为负。两个时刻之差，就是这个函数的运行时间。

### 通用的计时函数

程序调试结束后，还需要将插入的计时语句移除或恢复原状。这样的改动，对于单个函数还好，如果需要测量很多不同函数而耗时，那就比较麻烦了。我们可以做一些改进：编写一个通用的计时函数，它接收一个函数作为参数，在运行函数开始和结束时分别记录时刻，然后打印出函数的运行时间。这样，无论需要测量哪个函数的运行时间，都可以直接调用这个计时函数去测量，不必再分别去修改每一个函数了：

```python
import tempfile
import time

# 这是通用的计时函数
def timer(func):
    start_time = time.perf_counter()      # 记录开始时间
    result = func()               # 运行目标函数
    end_time = time.perf_counter()        # 记录结束时间
    print(end_time - start_time)  # 打印函数运行的总时间
    return result
    
def my_slow_function():
    # 创建一个临时文件
    with tempfile.NamedTemporaryFile(delete=False, mode='wb') as temp_file:
        # 随便写入一些数据
        for i in range(1000):
            # 将字符串转换为字节对象并写入一个新行
            temp_file.write((str(i) + '\n').encode('utf-8')) 
            
        # 获取临时文件的路径以便稍后使用    
        temp_file_path = temp_file.name  
    
    return temp_file_path # 返回临时文件的路径
    
# 试验一下： 下面的调用会打印出程序运行时间
print(timer(my_slow_function))
```

上面程序创建了一个通用的 timer() 函数，它接收另一个函数作为参数，它会运行输入的函数，并记录这个函数的运行时间。这个方法已经很好了，但它还是要对调用函数的方法做改变，要在每一个调用原来函数的地方，使用 timer() 把原来函数包装一下，才能使用。如果能自动完成这件事就更好了，而装饰器的作用正是如此，它可以自动对原函数进行封装。

### 计时装饰器

首先我们要把 timer() 函数改造一下，才能把它作为装饰器。装饰器需要返回一个函数，来替代原函数，所以我们需要让 timer() 返回函数，而不是原函数的运行结果。使用装饰器的方法是，把装饰器函数放在被装饰的函数的上一行，并在装饰器函数前面加一个 @ 符号。改进的代码如下：

```python
import time
import tempfile

# 通用的计时装饰器
def timer(func):
    """装饰器：测量并打印函数执行时间"""
    def wrapper(*args, **kwargs):
        start_time = time.perf_counter()        # 记录开始时间
        result = func(*args, **kwargs)  # 运行目标函数
        end_time = time.perf_counter()          # 记录结束时间
        print(f"{func.__name__} ran in: {end_time - start_time:.6f} seconds")
        return result
    return wrapper

@timer  # 使用 timer 装饰器
def my_slow_function():
    """在一个临时文件中写入数字 0 到 999 并返回其路径"""
    # 创建一个临时文件
    with tempfile.NamedTemporaryFile(delete=False, mode='wb') as temp_file:
        # 写入数据
        for i in range(1000):
            temp_file.write((str(i) + '\n').encode('utf-8'))  # 将字符串转换为字节对象并写入
        temp_file_path = temp_file.name  # 获取临时文件的路径
    return temp_file_path

# 试验一下：
print(my_slow_function())
```

在上面的程序中，timer() 是一个装饰器，他本身接收一个参数，也就是被装饰的函数。timer() 返回了其内部定义的 wrapper() 函数，在程序运行时，这个 wrapper() 函数将取代被装饰的函数。wrapper() 函数必须与被装饰的函数有相同的输入输出，为了更通用，我们让 wrapper() 接收不定数量的普通参数和关键字参数，从而支持所有可能的参数组合，并将它们完整地传递给被装饰的函数。

计时的功能还是一样的，但是在打印函数运行时间的时候，它调用了一个函数的属性 `__name__`，它可以返回函数的名称。这样打印出来的信息带有被装饰函数的名字，方便用户分析每个运行时间都是属于哪个函数的。

使用装饰器的时候，把 `@timer` 放在 `def my_slow_function():` 的上面，系统就会自动的在所有调用 my_slow_function() 的地方，把它们用装饰器的 wrapper 函数替代。 

```python
@timer
def my_slow_function():
    ...
```

就等效于：

```python
def my_slow_function():
    ...

my_slow_function = timer(my_slow_function)
```

虽然看起来还是运行被装饰的函数 print(my_slow_function())，但实际上，计时逻辑也会同时执行。程序运行结果大致如下，第一行表示程序运行时间，第二行是原函数自身的运行结果：

```
my_slow_function ran in: 0.001227 seconds
/tmp/tmp4kla830b
```

### 保持函数属性

这个装饰器的功能已经基本完善了。还有一点小瑕疵，就是运行程序的时候，被装饰的函数被 wrapper() 替代了，会造成函数属性与预期不符。比如，运行下面的代码：

```python
print(my_slow_function.__name__)
print(my_slow_function.__doc__)

# 输出：
# wrapper
# None
```

我们看到这些属性其实是属于 wrapper() 函数的。为了修改这个问题，我们需要借用一个 Python 内置的装饰器“functools.wraps”把 wrapper() 函数也修饰一下：


```python
import time
import tempfile
from functools import wraps

# 通用的计时装饰器
def timer(func):
    """装饰器：测量并打印函数执行时间"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.perf_counter()        # 记录开始时间
        result = func(*args, **kwargs)  # 运行目标函数
        end_time = time.perf_counter()          # 记录结束时间
        print(f"{func.__name__} ran in: {end_time - start_time:.6f} seconds")
        return result
    return wrapper

@timer  # 使用 timer 装饰器
def my_slow_function():
    """在一个临时文件中写入数字 0 到 999 并返回其路径"""
    # 创建一个临时文件
    with tempfile.NamedTemporaryFile(delete=False, mode='wb') as temp_file:
        # 写入数据
        for i in range(1000):
            temp_file.write((str(i) + '\n').encode('utf-8'))  # 将字符串转换为字节对象并写入
        temp_file_path = temp_file.name  # 获取临时文件的路径
    return temp_file_path

# 试验一下：
print(my_slow_function.__name__)
print(my_slow_function.__doc__)


# 输出：
# my_slow_function
# 在一个临时文件中写入数字 0 到 999 并返回其路径
```

`@wraps(func)` 会更新 wrapper 函数的相关属性，使其更接近 func。

## 带参数的装饰器

看上面示例中提到的 `@wraps(func)` 装饰器，这个装饰其本身也是带有参数的，因为它需要从被装饰的函数中获取信息，所以必须知道被装饰的是哪个函数。我们也可以实现这样带参数的装饰器，方法是先写一个带参数的函数，然后让这个函数返回真正的装饰器。假设我们需要写一个装饰器，把被装饰的函数重复运行多次，次数是作为装饰器的参数传入的。下面是实现这样一个装饰器的代码：

```python
from functools import wraps

def repeat(num_times):
    """
    装饰器接收一个参数 num_times，它决定了被装饰的函数要被调用的次数。
    """
    def decorator_repeat(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(num_times):
                value = func(*args, **kwargs)
            return value
        return wrapper
    return decorator_repeat

# 使用带参数的装饰器
@repeat(num_times=4)
def greet(name):
    print(f"Hello {name}")

# 调用
greet("Qizhen")  # 输出 "Hello Qizhen" 四次
```

在上面的代码中，我们首先定义了装饰器工厂函数 repeat(num_times)，它返回真正的装饰器函数 decorator_repeat。而 decorator_repeat 接收一个函数作为参数并返回一个新的函数 wrapper，这个 wrapper 函数会调用被装饰的函数 func 多次。


## 应用场合

上文用来记录函数运行时间的应用就是一个装饰器一个非常有用的地方。除了记录运行时间，装饰器还可以帮我们做很多其它工作。比如：

### 记录函数的调用信息

我们可以编写一个装饰器，记录函数的调用细节，包括函数名和传递给函数的参数。它可以帮助我们跟踪函数的使用情况或分析程序的性能问题。

```python
from functools import wraps
import logging

def log(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        logging.info(f"【调试】 调用函数 {func.__name__}；位置参数：{args}；关键字参数：{kwargs}")
        return func(*args, **kwargs)
    return wrapper
```

上面这个装饰器的 wrapper 函数在调用原始函数之前，使用 logging.info 记录了一个消息，包含原始函数的名称、位置参数和关键字参数。这就是用来帮助我们调试程序用的信息。我们可以按照如下方法使用这个装饰器：

```python
# 配置日志记录系统以在控制台打印消息
logging.basicConfig(level=logging.INFO)

@log   # 装饰器
def add(x, y):
    """加法函数，只是用来测试装饰器"""
    return x + y

# 调用测试函数并观察日志输出
print(f"测试函数结果： {add(5, y=7)}")
```

运行上面的测试程序，我们不但会看到程序本身打印的结果，还会看到高亮的日志打印结果：

```markdown {1}
INFO:root:【调试】 调用函数 add；位置参数：(5,)；关键字参数：{'y': 7}
测试函数结果： 12
```

### 缓存函数的结果

缓存（memoization）是装饰器最经典的用途之一：把函数的返回值按参数记下来，相同参数再次调用时直接返回，不再重算。实际写代码时，不需要自己实现——标准库 functools 提供了现成的两个：

- `@functools.cache`：无上限缓存，适合参数组合有限的场景（比如递归斐波纳契）；
- `@functools.lru_cache(maxsize=128)`：有上限，满了之后淘汰最久没用的结果，适合参数组合很多、怕内存涨爆的场景。maxsize 也可以设为 None 表示无上限。

```python
from functools import cache

@cache
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(100))   # 有了缓存，瞬间算完
print(fibonacci.cache_info())   # 可以查看命中率等统计
```

我们在介绍递归函数时介绍过[带缓存的递归](recursive#带缓存的递归)，有了 @cache，只需要在原函数上加一行装饰器，不必改动函数体。

为了理解原理，也可以手写一个简易版。注意 wrapper 必须同时接收 *args 和 **kwargs，否则被装饰函数用关键字参数调用时就会报错；缓存的键也要把两者都算进去（kwargs 要先转成可哈希的形式）：

```python
from functools import wraps

def memoize(func):
    cache_dict = {}
    @wraps(func)
    def wrapper(*args, **kwargs):
        key = (args, tuple(sorted(kwargs.items())))
        if key not in cache_dict:
            cache_dict[key] = func(*args, **kwargs)
        return cache_dict[key]
    return wrapper
```

手写版和标准库的差距也正是要注意的地方：它没有容量上限（参数组合多时会吃光内存）、不是线程安全的、没有 cache_info 这类统计。所以手写版只用来理解原理，真正写代码请用 functools.cache 或 lru_cache。

还要注意：缓存要求参数可哈希（Hashable），即参数不能包含列表或字典等可变对象；而且被缓存的函数应该是纯函数——同样的输入永远同样的输出、没有副作用。给一个会读文件、查数据库、依赖当前时间的函数加缓存，拿到的将是过期结果。

### 参数验证

在编写一个新的函数的时候，一种稳妥的做法是，首先检查每个输入参数的数据都是否有效。如果输入参数无效，则应该停止函数运行，启动错误处理机制。不过，给每个参数都编写一段检查代码，还是比较繁琐的。好在，我们可以使用装饰器，编写一些常用的检查逻辑，这样就可以大大简化函数中检查参数有效性的代码。比如，我们下面编写一个装饰器，它会检查函数的每个输入参数，如果有参数小于等于零，则抛出异常。

```python
from functools import wraps

def validate_positive(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        # 检查位置参数
        if any(arg <= 0 for arg in args):
            raise ValueError("位置参数必须为正数！")
        # 检查关键字参数
        if any(val <= 0 for val in kwargs.values()):
            raise ValueError("关键字参数必须为正数！")
        return func(*args, **kwargs)
    return wrapper
```

上面的装饰器中，wrapper 函数在调用原始函数之前，先检查所有位置参数是否都是正数。any() 函数来实现的。如果发现有非正数的参数，会引发 ValueError。如果所有参数都是正数，调用原始函数并返回结果。

any() 函数是 Python 中的一个内置函数，它用来检查可迭代对象（如列表、元组、集合、字典等）中的元素是否至少有一个为 True。如果可迭代对象中的任何一个元素的布尔值为 True，则 any 函数返回 True；否则，如果所有元素都为 False 或者可迭代对象为空，则返回 False。与之类似的还有一个 all() 函数，它在所有元素都是 True 时返回 True；否则返回 False。

下面的函数用于计算几个物品的总重量，当有输入物品的重量小于等于零，它将会报错：

```python
@validate_positive
def get_total_weight(*args):
    result = 0
    for weight in args:
        result += weight
    return result

# 测试
print(get_total_weight(1, 2, 3, 4, 5))

# 运行下面的代码会抛出一个 ValueError 异常，因为参数中有负数
# print(get_total_weight(1, 2, 3, 4, -5))
```


### 验证用户权限

有时候，出于保护隐私、法律、公司政策等原因，需要对某些函数的访问加以限制，只有取得许可的人员，才可以访问特定的函数。我们可以使用装饰器来实现这样的功能：

```python
from functools import wraps

def requires_permission(permission):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            # 尝试获取 user 对象
            user = None
            if args:
                user = args[0] # 假设第一个位置参数是 user
            elif 'user' in kwargs:
                user = kwargs['user'] # 或者通过关键字获取
            
            # 进行检查 (需要确保 user 存在且有 permissions 属性)
            if user and hasattr(user, 'permissions') and user.permissions.get(permission):
                return func(*args, **kwargs)
            
            error_msg = f"用户 {user.name} 没有 {permission} 的权限" if user and hasattr(user, 'name') else "权限不足或无法识别用户"
            raise PermissionError(error_msg)
        return wrapper
    return decorator
```

上面的装饰器中，wrapper 函数调用 user.permissions.get(permission) 来检查当前用户是否有相应权限，如果有权限，才会调用原函数 func()，否则会抛出 PermissionError 异常。函数  user.permissions.get(permission) 是我们假定的已经存在的一个用于检查用户权限的函数，为了演示上面的装饰器，我们实现了一个非常简易的查验机制：

```python
# 用于演示的 User 类，它简单的定义了每个用户是否有某项操作的权限
class User:
    def __init__(self, name, permissions):
        self.name = name
        self.permissions = permissions

# 假设两个用户，一个有文档编辑权限，一个没有：
editor = User("贾经理", {'编辑': True})
viewer = User("小明", {'编辑': False})

# 下面是一个需要检查访问权限的函数
@requires_permission('编辑')
def edit_document(user, document):
    return f"{user.name} 编辑了文档： {document}"


# 测试：
print(edit_document(editor, "项目计划2033"))     # 应该允许编辑

try:
    print(edit_document(viewer, "工资调整计划"))  # 应该引发异常
except PermissionError as e:
    print(e)  # 输出错误信息
```

运行上面的测试程序，可以看到如下输出：

```
贾经理 编辑了文档： 项目计划2033
用户 小明 没有 编辑 的权限
```


### 重试

有些函数在运行时出错概率是比较高的，比如链接某网页的函数，很可能因为偶发性的网络错误无法打开预设的网页。我们可以编写一个装饰器，让类似的函数在出错时，重复运行几次，直到运行成功为止：

```python
import time
from functools import wraps

def retry(attempts=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt < attempts - 1:
                        time.sleep(delay)
                        continue
                    else:
                        raise  # 直接 raise，保留完整的原始异常调用栈
        return wrapper
    return decorator
```

上面的装饰器中，wrapper 函数会尝试执行 func。如果执行过程中发生异常，并且当前尝试次数未达到 attempts 指定的次数，则在等待 delay 指定的秒数后，再一次尝试前。如果尝试次数达到上限，则重新抛出异常。我们可以编写一个有可能失败的函数来测试上面的装饰器。测试函数内会在 0 和 1 之间随机选取一个数，如果选 0 则表示函数运行失败； 1 表示成功。如果我们尝试运行这个有可能失败的函数 5 次，基本上总会碰上一次运行成功的：

```python
import random

@retry(attempts=5, delay=2)
def may_fail_func():
    """一个可能失败的函数"""
    if random.randint(0, 1) == 0:
        print("函数运行失败！")
        raise ValueError("多个随机数都是 0。")
    return "函数运行成功！"

try:
    result = may_fail_func()
    print(result)
except ValueError as e:
    print(f"多次尝试后，依然失败： {e}")
```

注意上面这个重试装饰器只是教学演示，真实代码里有几个坑要避开：它捕获所有 Exception，连参数写错、权限不足这类“重试多少次都不会好”的错误也一起重试，白白浪费时间——应该只重试预期的临时性错误（网络超时、连接重置等），并把要重试的异常类型做成参数；它每次等待固定时长，没有退避和随机抖动（jitter），大量客户端同时重试会把服务器再次冲垮，生产代码通常用指数退避；它也没有日志，重试了几次、为什么失败，事后无从查起。真要在项目里用重试，可以考虑 tenacity 这类成熟的库。

### 装饰异步函数

装饰器默认装饰的是同步函数。如果被装饰的是 async 函数，wrapper 也必须写成 async def，并在里面 await 原函数；用同步 wrapper 去包异步函数，计时、日志这些逻辑会在协程真正执行之前就跑完，测到的时间是错的：

```python
import time
from functools import wraps

def async_timer(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = await func(*args, **kwargs)
        print(f"{func.__name__} ran in {time.perf_counter() - start:.6f} seconds")
        return result
    return wrapper
```

### 其它常用装饰器

functools 里还有几个值得知道的装饰器。singledispatch 可以按第一个参数的类型分发到不同的实现，相当于轻量版的函数重载：

```python
from functools import singledispatch

@singledispatch
def describe(obj):
    return f"一个 {type(obj).__name__}"

@describe.register
def _(obj: list):
    return f"一个有 {len(obj)} 个元素的列表"

print(describe([1, 2, 3]))   # 一个有 3 个元素的列表
print(describe(42))          # 一个 int
```

cached_property 用在类里：把一个计算开销大的属性算一次、缓存起来，之后访问直接用缓存值。它和 property 的区别是只算一次，适合“对象创建后就不再变化”的派生数据：

```python
from functools import cached_property

class Report:
    def __init__(self, data):
        self.data = data

    @cached_property
    def summary(self):
        print("计算中……")   # 只会打印一次
        return sum(self.data)

r = Report([1, 2, 3])
print(r.summary)
print(r.summary)   # 直接用缓存，不再计算
```
