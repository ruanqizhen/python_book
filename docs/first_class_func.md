# 一等公民

在 Python 中，函数是一等公民（first-class citizen），也就是地位非常高的意思。函数地位高体现在：函数可以作为参数传递、作为返回值返回、赋值给变量或存储在数据结构中。这样的特性提供了大量的灵活性和动态性，特别是在更高阶的函数编程中。等我们介绍了[面向对象编程](oop)的概念后，会再进一步讨论这个[“一等公民”的本质](objects#函数对象)。

## 函数作为参数

我们之前介绍过一个函数 [help()](function#函数文档)，它可以返回一个函数的帮助文档。这个 help() 函数接收的参数就是一个函数，比如 `help(print)` 就会打印出 print() 函数的帮助文档。

我们也可以自己定义一个函数，将其他函数作为参数：

```python
def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

def multiply(x, y):
    return x * y

def operate(func, x, y):
    return func(x, y)

# 使用 operate 函数和 add 函数计算 3 + 5
result1 = operate(add, 3, 5)
print(result1)  # 输出：8

# 使用 operate 函数和 subtract 函数计算 9 - 4
result2 = operate(subtract, 9, 4)
print(result2)  # 输出：5

# 使用 operate 函数和 multiply 函数计算 3 * 7
result3 = operate(multiply, 3, 7)
print(result3)  # 输出：21
```

上面的程序定义了三个简单函数： add, subtract 和 multiply，它们分别实现加法、减法和乘法操作。此外，还定义了一个名为 operate 的高阶函数，它接受一个函数作为其第一个参数和两个数字作为其余参数。这个函数调用传入的函数参数，并将其余的两个数字作为参数传递给该函数。最后，我们使用 operate 函数，传递先前定义的函数和一些数字作为参数。

这样实现的代码允许用户在不改变 operate 函数的内部逻辑的情况下，使用不同的操作或策略。这样可以避免重复的代码，因为所有的操作都使用了同一个 operate 函数。同时使代码更加清晰和可读，特别是当操作变得更加复杂时。

在面向对象的编程中，通常会利用类的多态特性，来实现这种调用同一个函数却表现出不同的行为的功能；在面向过程的编程中，只能依赖条件语句实现类似功能；而在函数式编程中，则采用把函数作为参数的方式来实现这种功能。


## 函数作为返回值

函数不但能够作为另一个函数的参数，也可以作为另一个函数的返回值。下面我们看一个简单的示例，其中一个函数返回了另一个函数：

```python
def get_function(power):
    def raise_to_power(x):
        return x ** power
    return raise_to_power

square = get_function(2)
cube = get_function(3)

print(square(4))  # 输出：16
print(cube(4))    # 输出：64
```

在上述示例中，get_function 接受一个参数 power（指数） 并返回了一个[内部函数](function#嵌套函数) raise_to_power。返回的函数在其内部保留了 power 的值，使我们能够创建并使用不同指数的函数，如平方 square 和立方 cube。

有时，我们可能希望根据某些条件动态创建并返回不同的函数。例如：

```python
def math_operation(operator):
    def add(x, y):
        return x + y
    
    def subtract(x, y):
        return x - y

    if operator == '+':
        return add
    else:
        return subtract

operation = math_operation('+')  # 返回加法函数
print(operation(5, 3))           # 输出：8

operation = math_operation('-')  # 返回减法函数
print(operation(5, 3))           # 输出：2
```

## 闭包

闭包（Closure）的核心思想是一个函数可以访问并操作其定义所在作用域的局部变量，即使该函数是在其定义作用域之外被调用的。比如：

```python
def outer_function(x):
    def inner_function(y):
        return x + y
    return inner_function

closure_instance = outer_function(10)
print(closure_instance(5))  # 输出：15
```

在上述代码中，outer_function 返回了 inner_function 的引用。当我们调用 closure_instance(5) 时，调用发生在 outer_function 之外。也就是说，在定义 inner_function 的域之外调用了 inner_function，但 inner_function 仍然可以访问在定义它的域之内的局部变量 x，其值为 10。

闭包涉及至少两个函数，外部函数和一个或多个内部函数。内部函数引用了外部函数的局部变量。内部函数保留了对外部函数局部变量的引用，这样当内部函数被调用时，即使外部函数已经完成执行，这些变量仍然是可用的。

闭包也可能会导致一些意外的行为，尤其是在循环中创建闭包时。因为闭包在其定义环境中捕获变量，所以必须确保捕获的变量的值是预期的那样，例如：

```python
def outer_function():
    functions = []
    for i in range(3):
        def func(x): 
            return x + i     # 捕获 i
        functions.append(func)
    return functions

functions = outer_function()
print(functions[0](10))  
print(functions[1](10)) 
print(functions[2](10)) 
```

上面的代码中，使用循环创建了三个内部函数，创建这三个内部函数的时候，i 的值分别是 0, 1, 2。因此，当 x= 10 的时候，我们期望这三个内部函数分别返回 10, 11, 12，也就是 x+i 的值。然而，执行这段程序，三个 print 语句的输出都是 12。

之所以输出都是 12，是因为 Python 的闭包是后期绑定（Late Binding）的。这意味着内部函数 func 在被定义时，并没有把 i 的当前值（0, 1, 2）复制进去，而是记住了 i 这个变量的引用。当循环结束时，变量 i 的值最终停留在了 2。等到我们后来调用 `functions[0](10)` 时，程序才去查找 i 的值，此时它读到的 i 已经是 2 了。因此，所有函数都使用了同一个最终的 i 值。

要解决这个问题，我们需要在函数定义时就将 i 的值固定下来。最常用的方法是使用函数的默认参数，因为默认参数的值是在函数定义时计算的：

```python
def outer_function():
    functions = []
    for i in range(3):
        def func(x, i=i):  # 注意这里我们使用了默认参数来捕获当前的i值
            return x + i
        functions.append(func)
    return functions

functions = outer_function()
print(functions[0](10))  # 输出：10
print(functions[1](10))  # 输出：11
print(functions[2](10))  # 输出：12
```

这样，程序运行结果就符合预期了。

闭包可以用于读数据和函数的[封装](class#封装)，因为，闭包可以用来隐藏数据，把外部函数中的局部变量隐藏起来。外部程序需要访问数据，只能通过定义好的函数进行访问。

闭包经常与[装饰器](decorator)一起使用，装饰器是修改其他函数或类的功能的强大工具。

## 函数柯里化

函数柯里化（Currying）是一种将一个多参数函数转换为一系列单参数函数的方法。这听起来可能是一个有趣但不实用的技巧，但在某些上下文中，柯里化可以非常有用。在一些更高级的功能中，比如创建高阶函数、装饰器等都需要使用到函数柯里化技术。

柯里化的一个经典例子是对于一个二元函数 f(x, y)，柯里化后，得到一个函数 g(x)，其返回值是另一个函数，这个返回的函数用于处理 y。比如，下面示例是一个简单的加法函数，它需要两个输入参数，但是我们可以把它做成一系列单参数函数：

```python
# 这是实现加法的单参数函数
def curried_add(x):
    def add_y(y):
        return x + y
    return add_y

# 计算 3 + 4 可以写成：
print(curried_add(3)(4))  # 输出: 7

# 也可以把其中某个参数固定下来
add_five = curried_add(5)
print(add_five(10))       # 输出: 15
```

## 偏函数

偏函数 (Partial Functions) 经常和柯里化放在一起讲，但两者不是一回事。柯里化是把一个多参数函数改造成一串单参数函数，参数要一个一个地喂；偏函数（更准确地说是“部分应用”，partial application）则是固定一个或多个参数的值，返回一个新函数，剩下的参数可以一次喂完。使用偏函数，可以固定一个或多个参数的值，并返回一个新函数。这个新函数可以使用剩余的参数调用原始函数。偏函数的主要用途是简化一些特别常用的函数的参数数量。

另一种应用场景是：需要调用一个库函数 foo，该函数要求传入一个单参数函数作为其参数 bar。但我们已有的函数通常含多个参数。此时，可以使用偏函数将多参数函数的其他参数固定，包装成一个单参数函数，从而满足参数 bar 的要求。

Python 的 functools.partial 可以用来创建偏函数。例如：

```python
from functools import partial

def multiply(x, y):
    return x * y

# 创建一个新的函数，预先设置 y 为 2
double = partial(multiply, y=2)

print(double(4))  # 输出: 8
print(double(7))  # 输出: 14
```


## 匿名函数

匿名函数就是没有函数名的函数。这些函数通过 lambda 关键字定义，因此也被称为 lambda 函数。lambda 这个词正是借用了函数式编程的鼻祖 [Lambda Calculus 编程语言](https://lv.qizhen.xyz/appendix_languages#lambda-calculus-编程语言)中的 Lambda。

### 基本用法

lambda 函数的基本语法是：

```python
lambda arguments: expression
```

lambda 函数可以有任意数量的参数，但只能有一个表达式，不能包含语句（赋值、return、循环等都写不进去）。表达式本身如果放在括号里，是可以跨多行书写的；不过真到了需要跨行的程度，通常就该改用 def 了。表达式的值在执行时返回。

比如：

```python
lambda x, y: x + y
```

在上面的示例中，我们定义了一个 lambda 函数，该函数接受两个参数 x 和 y 并返回它们的和。使用 lambda 函数与使用普通函数类似，在函数后面加上括号和参数，就可以调用运行一个函数：

```python
(lambda x, y: x + y) (2, 3) # 函数运行结果为 5
```

实际使用中，更多的是把 lambda 赋值给某个变量或参数，然后通过变量或参数在调用这个 lambda 函数。

```python
f = lambda x, y: x + y
print(f(2, 3))  # 输出: 5
```

在上面的示例中，我们将定义好的 lambda 函数分配给了变量 f，后续的程序可以使用变量 f 来调用这个 lambda 函数。f 作为指向一个函数的变量，它的功能与直接定义一个名为 f 的函数基本相同，比如：

```python
def f(x, y):
    return x + y
```

在 Python 中，`def f(x, y):` 这种写法本质上也是将一个函数对象赋值给了变量名 f。使用 lambda 和使用 def 的主要区别在于：
- 代码风格：lambda 适合编写那些“用完即扔”、逻辑简单的函数，不需要专门起个名字占位。
- 元数据：使用 def 定义的函数，其 [`__name__` 属性](module#导入时运行)是函数名本身，在调试和报错时更清晰；而 lambda 函数的 `__name__` 属性是 `<lambda>`，调试时不如普通函数直观。

在某些编程语言中（例如 JavaScript），程序员倾向于使用匿名函数实现所有功能，并通过变量而非函数名来引用它们。

### 嵌套 lambda 函数

虽然在 Python 中，lambda 函数只能有一个表达式，但我们可以通过嵌套调用来扩展 lambda 函数的功能。我们来看这样一个例子：

```python
h = lambda a, b: (lambda x: a(x) + b(x))
combined = h(lambda x: x * 2, lambda x: x * 3)

print(combined(4))  # 输出: (4*2) + (4*3) = 20
```

在上面的程序中， h 是一个 lambda 函数，它接受两个函数参数 a 和 b。作为参数的 a 和 b，本身也是函数。h 的返回值也是函数，是一个 lambda 函数，该函数接受一个参数 x ，然后计算并返回 a(x) + b(x) 的值。

combined 是一个函数，它就是调用 h 之后返回的 lambda 函数。在这里调用 h 函数时，传入了两个 lambda 函数作为参数传递给它：第一个 lambda 函数将其输入乘以 2，而第二个将其输入乘以 3。
所以，combined 这个新的 lambda 函数，当给它一个输入时，它会将该输入乘以 2，再将该输入乘以 3，然后将这两个结果相加返回。

嵌套定义的 lambda 函数与嵌套定义的普通函数一样支持闭包，也就是内部的 lambad 函数可以访问并操作外层函数的变量与参数。


### 精简代码

lambda 函数去掉了啰嗦的函数定义，很多时候可以帮助代码变得非常精简。我们再考虑一下，上文使用过的一个示例：

```python
def math_operation(operator):
    def add(x, y):
        return x + y
    
    def subtract(x, y):
        return x - y

    if operator == '+':
        return add
    else:
        return subtract

operation = math_operation('+')
print(operation(5, 3))  # 输出：8

operation = math_operation('-')
print(operation(5, 3))  # 输出：2
```

如果使用匿名函数实现完全相同的逻辑，可以让代码简洁的多，实际上一行代码即可：

```python
math_operation = lambda op: (lambda x, y: x - y, lambda x, y: x + y)[op == '+']

print(math_operation('+')(5, 3))  # 输出：8
print(math_operation('-')(5, 3))  # 输出：2
```

## 练习

编写**匿名函数**实现下列功能：

1. 平方计算：计算给定数字的平方。例如，输入 4，输出 16。
1. 偶数判断：判断一个数字是否为偶数。输入一个数字，返回 True 或 False。
1. 多参数运算：接受两个参数 x 和 y，返回 (x + y)^2 的结果。
1. 链式函数：使用匿名函数实现一个链式函数 (x -> x^2 -> x+1 -> x/2)，输入 x=4，输出结果为 8.5。
1. 编写一个函数 `apply_func(func, x, y)`，接受一个函数 func 和两个数 x、y，接受一个函数 func 和两个参数 x、y，返回 `func(x, y)` 的结果。例如，`apply_func(lambda a, b: a + b, 3, 5)` 应返回 8。
1. 编写一个函数 `make_multiplier(n)`，返回一个新的函数，该函数将输入乘以 n。
1. 编写一个高阶函数 `apply_n_times(func, x, n)`，接受一个函数 func、一个值 x 和一个正整数 n，返回将 func 对 x 应用 n 次的结果。例如：`apply_n_times(lambda x: x * 2, 2, 3)  # 输出: 8`
1. 编写一个函数 `choose_func(op)`，根据字符串参数 op 返回不同的函数。例如：`adder = choose_func("add")`
